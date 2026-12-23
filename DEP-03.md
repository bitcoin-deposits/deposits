# DEP-03: On-Chain Transactions

## Abstract

This document specifies the on-chain transaction formats used by Bitcoin Deposits: the reserves UTXO structure, tapscript multisig construction for quorum spending, reserves rotation transactions, and the lottery mechanism for contested custody transfers.

## Reserves UTXO

A ledger's funds are held in a single UTXO containing both reserves and collateral. The reserves portion (deposit capacity) must be greater than or equal to the ledger's total obligations. The collateral portion is the operator's security bond. The UTXO is spendable by tiered script paths — quorum members first, operator later, with increasing timelocks.

## Tapscript Construction

The reserves UTXO uses a Taproot output with a tapscript tree containing tiered spending paths. The internal key is an unspendable point (no key-path spend). All spending goes through script-path reveals.

### Spending Tiers

Each tier (other than the immediate quorum-majority path) is gated by an
absolute `OP_CLTV` timelock anchored to the ledger's recorded
`quorum_expiry`. The post-expiry cascade only opens once the quorum's
declared lifetime has elapsed; during the active period the only
on-chain spend path is the quorum-majority tier, which is what the
routine rotation TX uses. This means:

- The on-chain script's protection does **not** decay with UTXO age —
  it decays with `quorum_expiry`. Refreshing `quorum_expiry` (via a
  rotation that emits a new `QuorumBegin`) re-pins all post-expiry
  tiers to the new deadline.
- An operator who fails to rotate before `quorum_expiry` loses
  exclusive spending control on a fixed schedule, with the quorum
  members' recovery paths opening earlier than the operator's own.
- The operator's solo path is the absolute last resort, opening only
  after every quorum-driven path has had time to act.

For a quorum of n voters (the operator and its members, as the tapscript
counts them):

| Tier | Signers | Timelock | Purpose |
|---|---|---|---|
| 0 | Majority of quorum (no operator) | None — anytime | Normal operations: rotation, co-signed settlements |
| 1 | Minority of quorum, `ceil(n/2) - 1` signers (the complement of Tier 0's `floor(n/2) + 1`) | `quorum_expiry + 720` blocks (~5 days) | Degraded quorum recovery when members disappear |
| 2 | Single quorum member (no operator) | `quorum_expiry + 4032` blocks (~4 weeks) | Recovery when only one member remains active |
| 3 | Operator only | `quorum_expiry + 8064` blocks (~8 weeks) | Operator solo, last resort after all quorum paths failed |

The operator is deliberately excluded from Tiers 0–2 and only gets
Tier 3 after every quorum-driven path has been available for weeks.
Routine rotation flows through Tier 0 and so has no timelock — the
quorum-majority cosigns each rotation TX while the current quorum is
still active.

*As built (found 2026-12-17, open):* every ruleset up to `yield-evidence-v9` puts the operator's key in
the leaves of Tiers 0–2 among the `n` voters, in both implementations. So its signature counts there: at
Tier 0 as one of the majority, and alone wherever one signature is enough (`+ 720` with up to three
members, `+ 4032` with more). A spend it makes without the cosignatures its `QuorumBegin` needs is a
provable fault (DEP-06 proof 10), but the script allows it. The paragraph above and the table describe the
intent; changing the scripts needs a ruleset (DEP-18).

This on-chain tier schedule is mirrored off-chain by the cosignature
threshold for *establishment operations* (`QuorumAddMember`,
`QuorumRemoveMember`, `QuorumBegin`) — see DEP-05 §Lifecycle for the
full event table. The two layers share the same anchor and offsets, so
authority at the chain tip is identical whether you read it from the
tapscript leaves or from the off-chain cosign rule. Non-establishment
operations remain strictly Tier-0 cosignable and become uncosignable
past `quorum_expiry` until a fresh `QuorumBegin` resets the schedule.

For the simple 2-party case (n ≤ 2), the minority and single-member
tiers collapse (in a 2-of-2 quorum, one member IS both), so the
cascade is:

| Tier | Signers | Timelock |
|---|---|---|
| 0 | Both quorum members | None — anytime |
| 1 | Single quorum member | `quorum_expiry + 720` blocks (~5 days) |
| 2 | Operator only | `quorum_expiry + 8064` blocks (~8 weeks) |

Block heights are absolute, encoded as `OP_CLTV` (BIP-65) against
`nLockTime`. Spending a non-zero-tier path requires the spending TX
to set `nLockTime ≥ quorum_expiry + offset`.

## QuorumBegin (disc 12)

When a quorum is established or refreshed, the operator constructs a new Taproot output and broadcasts a transaction spending the old reserves to the new address. The `QuorumBegin` operation records:

- **reserves_id**: the new Taproot address
- **reserves_amount**: the reserves portion of the UTXO (deposit capacity, msats)
- **collateral_amount**: the collateral portion of the UTXO (security bond, msats)
- **spending_txid**: the txid spending the old reserves (rung 0 of its fee ladder, below)
- **new_outpoint_txid**: the txid of the new reserves output (rung 0)
- **new_outpoint_vout**: the vout index
- **rotation_rungs**: the txids of every rung of the rotation's fee ladder, rung 0 first (DEP-02 type
  358; §"Fee ladder"). The new vault is output 0 of whichever rung confirms.
- **quorum_members**: the pubkeys included in the new multisig. MUST match the set of members staged via prior `QuorumAddMember` operations (and not since removed by `QuorumRemoveMember`) — `QuorumBegin` promotes exactly that staged set to the new active quorum (see DEP-05 §QuorumBegin).
- **quorum_member_ledger_ids**: parallel array to `quorum_members` carrying each member's own ledger_id (the ledger holding their collateral, sourced from the matching `QuorumAddMember.member_ledger_id`). Lets fraud-proof verifiers and explorers identify the ledger backing each cosigner's `member_ledger_hash` without re-deriving the mapping from prior `QuorumAddMember` history. Older `QuorumBegin` events omit this field; consumers fall back to walking `QuorumAddMember` operations on the operator's ledger.
- **quorum_expiry**: block height when the quorum expires (shortest member commitment)
- **exit_cutoff_height**, **exit_outputs**, **splice_in_outpoint** / **splice_in_amount_msats**, **migration_manifest** / **migration_receiver** / **migration_vout**: settlement fields under DEP-20 (wire tags in DEP-02 §Ledger). Cosigners verify each exit and migration output against the recording update and the due-request set, and the splice input against the chain.

The on-chain UTXO value MUST equal `reserves_amount + collateral_amount`, less the confirmed rung's
extra fee when a rotation's higher rung confirms (§"Fee ladder"). A rotation MAY carry exit outputs and a splice-in input (DEP-20 §3–4); the new vault's value is then `old vault + splice_in − Σ exits − fee`, with `reserves_amount` reduced by `Σ exits` and obligations reduced by the same amount in the recording update. Cosigners MUST verify, against their own chain source, that the referenced outpoint (`new_outpoint_txid`, `new_outpoint_vout`):

1. exists on-chain,
2. is unspent,
3. carries a value (in sats) equal to `(reserves_amount + collateral_amount) / 1000`,
4. has at least a network-dependent minimum number of confirmations.

The per-network default confirmation thresholds used by an honest cosigner with no explicit override are: 6 for mainnet, 3 for testnet/signet, 1 for regtest. These are policy (not consensus) — a stricter cosigner is free to refuse a request a laxer cosigner would accept. A cosigner receiving a first `QuorumBegin` that fails any of the checks above MUST refuse to sign and MAY emit a diagnostic error; the operator's cosign collector then waits for another responder or times out.

After `QuorumBegin`, co-signatures become required for all subsequent updates. The *first* `QuorumBegin` itself must also carry cosignatures — see DEP-05 §QuorumBegin and DEP-02 §Cosignatures. A new `QuorumBegin` MUST be appended before `quorum_expiry` (see DEP-11).

### Rotation transaction

Cosigners rebuild the rotation transaction from the replica and the `QuorumBegin` they are asked to
sign, and sign only an identical one, so its shape and fee are rules:

- version 2; nLockTime the spending tier's CLTV (0 at Tier 0);
- input 0: the current vault outpoint, nSequence `0xfffffffd`; input 1, only with a splice-in
  (DEP-20 §4): `splice_in_outpoint`, nSequence `0xfffffffd`;
- output 0: the new vault (the next quorum's reserves, `new_outpoint_vout` = 0); then one output per
  `exit_outputs` entry in recorded order, valued `floor(amount_msats / 1000)`, to the exit's address
  (DEP-20 §3); then, with a migration (DEP-20 §8.3), one output of the manifest's total to the
  receiver's funding address; last, the **anchor**: a zero-value output whose script is
  `OP_RETURN <previous_hash>` (`6a20` followed by the 32 bytes), where `previous_hash` is that of the
  `QuorumBegin` recording the rotation, the chain hash of the update it extends (§"On-Chain State
  Anchor"). No other outputs.

    rotation_vsize = 46 + 30 × voters + Σ_outputs (9 + len(script_pubkey)) + splice_vsize
    rotation_fee   = feerate × rotation_vsize   sats

`splice_vsize` is 0 without a splice-in, 68 for a key-path or P2WPKH splice-in, and
`41 + 30 × voters` for a splice-in at the vault's own script (a DEP-20 §8.3 migration output),
which is spent through the same tier and leaf as input 0: each signing member returns a signature
for each such input (`rotation_sign`: `signature` for input 0, `splice_signature` for input 1).

where `voters` counts the keys of the vault being spent (members and operator), the sum runs over
every output including the new vault and the anchor (each exit output already bears its own
share, DEP-20 §3; the anchor's is `9 + 34 = 43` vB: 8 value, 1 length, 34 script), and `feerate` is
the rung's feerate (§"Fee ladder"), from `reference_feerate_sat_vb` in the `QuorumBegin` governing the
spent vault, or 2 sat/vB when none is recorded (as for the confiscation fee). The new vault is valued
`old vault + splice_in − Σ exit and migration outputs − rotation_fee`; a rotation leaving rung 0's
new vault below 330 sats is invalid. Cosigners MUST refuse a proposal that differs in any byte from
the one they build. Implementations agree byte for byte on the shared vector `rotation_tx.txt`
(plain, with exits, with splice-in, with a vault-script splice-in, with migration, and every rung of
each).

### Fee ladder

A rotation is signed at `k = 4` feerates, so it can be bumped by replacement (BIP-125) without
signing anything new. With `m` the feerate above (the governing `reference_feerate_sat_vb`, or 2):

    rung i (i = 0 … 3):   feerate_i = m × 2^i     fee_i = feerate_i × rotation_vsize

Every rung has the same inputs, nLockTime, nSequences and outputs, the anchor included, except output
0, the new vault, which is `old vault + splice_in − Σ exit and migration outputs − fee_i`. Rungs
share one vsize, so each pays twice its predecessor's fee and feerate: a replacement's extra fee
`fee_{i+1} − fee_i = feerate_i × vsize` is at least the default incremental relay fee (1 sat/vB ×
vsize) because `m ≥ 1`, it pays a higher feerate, spends the same inputs, and replaces one
transaction; Bitcoin Core relays each rung as a replacement of the one below.

A rotation that pays a migration output (DEP-20 §8.3) has one rung: receivers and obligation records
name that output by the rotation's `new_outpoint_txid`, which must not depend on which rung confirms.

The ladder stops early: rung i > 0 exists only while its new vault is at least 330 sats and its extra
fee `Δ_i = fee_i − fee_0` (sats) satisfies `1000 × Δ_i ≤ collateral_amount` of the recording
`QuorumBegin`. The
extra fee is borne by the collateral, never the reserves: when rung i confirms, the vault holds
`reserves_amount + collateral_amount − 1000 × Δ_i` msats and every rule that reads the vault's
collateral reads `collateral_amount − 1000 × Δ_i`. The `QuorumBegin`'s amounts are rung 0's. Exits
and migration outputs pay their share at rung 0's feerate (DEP-20 §3) whichever rung confirms.

The ledger's vault is output 0 of the rung that confirmed. Every implementation determines it from
the chain the same way: the rung whose output 0 exists on its chain (unspent, or spent by a later
confirmed transaction). Only one can confirm, since all spend the same outpoint; before one confirms
the vault is pending at all of them. A spend of the vault names its outpoint, so a judge of a later
spend reads the rung from the spending input without a chain lookup, and the vault's value from that
input's prevout (BIP-341 signatures commit to every input's amount), which is rung i's output 0. A
judge MUST NOT read the rung from the unspent output set: once the vault is spent it holds no rung,
and a fall back to rung 0's recorded amounts rebuilds a confiscation of a bumped vault `1000 × Δ_i`
msats off, so the judge challenges an authorised spend (signet soak, 2026-11-08: ledger G, `Δ = 6076`
sats; its lapse convicted the three members that signed the confiscation). This only ever excuses
(a rebuild that matches), so it holds under every ruleset (DEP-18).

### Reference feerate

A rotating `QuorumBegin` records `reference_feerate_sat_vb` (DEP-02 type 292); it governs the next
rotation, confiscation and claim of the vault it creates, and the dormancy floor (DEP-20 §8). With
`h` the `QuorumBegin`'s `block_height`, cosigners compute

    block_feerate(b) = floor(4 × Σ fee / Σ weight) over b's non-coinbase transactions, 0 if none
                       (Bitcoin Core's getblockstats `avgfeerate`)
    m = floor((s₃ + s₄) / 2), s₁ ≤ … ≤ s₆ the block_feerates of the blocks at heights h−6 … h−1

and MUST refuse a recorded feerate outside `[max(1, floor(m / 2)), max(2, 2 × m)]`. Every input is
block data, so every cosigner computes the same bounds. A `QuorumBegin` that records none governs
at 2 sat/vB.

### Rotation ordering

(A lottery winner's first `QuorumBegin` rotates no vault; its order is the reverse, on chain first:
DEP-06 §Phase 4, "The acquirer's rotation".)

A rotation is recorded before anyone signs it, so every signature on a spend of the vault is given
for a `QuorumBegin` that already names it:

1. The operator builds every rung (above). A txid does not depend on the witness, so each rung's
   txid is known from the unsigned transaction.
2. The operator appends the `QuorumBegin` with `spending_txid` = `new_outpoint_txid` = rung 0's
   txid, `new_outpoint_vout` = 0 and `rotation_rungs` the rungs' txids. Its cosign request carries
   the unsigned rungs as `rotation_rungs_tx` (hex, rung order). Instead of the on-chain outpoint
   check, a cosigner MUST verify that the rungs are, byte for byte, the ladder it builds; that their
   txids are `rotation_rungs` in order, rung 0's also `new_outpoint_txid`; that they spend the
   replica's current vault; and that rung 0 pays output 0 `(reserves_amount + collateral_amount) /
   1000` sats to `reserves_id`. A `QuorumBegin` with no current vault (the first, or the first after
   a `DisputeAcquire`) keeps the on-chain check.
3. Once the `QuorumBegin` is final (operator-signed, cosigned to its requirement, published), the
   operator gathers the spending tier's signatures on every rung from the members of the spent vault:
   a `rotation_sign` request carrying `quorum_begin` (the final update, base64), `unsigned_rungs`
   (hex, rung order) and `tier_index`. A member signs only for a final `QuorumBegin` that extends its
   replica as it stood before it, whose rungs are the ladder it rebuilds from that replica at the
   `QuorumBegin`'s signed height; it MUST NOT sign a vault spend that no final `QuorumBegin` names. The
   rungs' nLockTime names the tier (any tier open at that height). It answers `signatures` (one per
   rung, hex) and, with a vault-script splice-in, `splice_signatures` (one per rung for input 1).
4. The operator assembles every rung, broadcasts rung 0, and publishes each rung as a **Rotation
   Transaction** event (Kind 9107, DEP-04: `{ledger_id, sequence, rung, tx}`), so any member or
   watcher can broadcast it. Every holder of the rungs (the operator, the cosigners, any watcher) MUST
   keep broadcasting while no rung has confirmed, and broadcasts rung `min(k − 1, ⌊(tip − h) / 6⌋)`,
   `h` the `QuorumBegin`'s signed height: rung i once the `QuorumBegin` is 6·i blocks old, a BIP-125
   replacement of the one below. Every holder computes the same schedule, so all push the same rung
   (policy, not consensus).
5. If the old vault is spent by any other transaction, that spend is an `UnauthorizedVaultSpend`
   (DEP-06).

Signing after recording is what makes a challenge answerable (DEP-06 §Spend challenge): an honest
signer of any rung holds the `QuorumBegin` that names it. The order trades liveness for that: a
`QuorumBegin` whose rungs the spent vault's members then refuse to sign records a rotation that never
happens, as a quorum refusing to cosign stalls a ledger; it is not a fault any proof reaches.

A vault watch authorises a spend that answers its anchor (DEP-06 §Spend challenge): the judgement
waits for the spend to be 3 blocks deep (DEP-06).

### On-Chain State Anchor

Every authorised spend of a vault carries, as its last output, a zero-value anchor:

    OP_RETURN <H (32 bytes)>          script 6a20 ‖ H

- a rotation: `H` is the recording `QuorumBegin`'s `previous_hash`, the chain hash of the update it
  extends. It cannot be the `QuorumBegin`'s own chain hash, which commits to `new_outpoint_txid`;
  the update before it exists before the rotation is built, so there is no circularity, and the
  `QuorumBegin` is the unique child of `H` on the operator's chain;
- a confiscation: `H = tagged_hash("deposits/fork-point", cosign_data)` of the disputed ledger's
  update at the dispute's fork point (§"Where a dispute starts" below; which `DisputeEnter`s are
  the dispute's: §"The dispute"). `cosign_data` (DEP-02 §Signing) leaves out every signature, so every variant of
  that update gives the same `H`. Its chain hash would not do: replicas hold the tip with different
  cosignature sets, and the fork point is a tip (regtest 2026-10-21: one disputant's `DisputeEnter`
  extended another variant of the fork-point update than the proposer's, and it never recognised the
  confiscation).

The anchor is what a spend is judged by: a vault spend without one is theft on its face, and one with
one names the single place in the ledger that must answer for it (DEP-06 §Spend challenge). It also
gives wallets an on-chain checkpoint of the ledger's state at each rotation, without trusting any
relay. It costs 43 vB per spend.

## Custody Lottery

When a ledger becomes contested (dispute), the eligible armers compete for custody via an on-chain
Tapscript lottery. Selection is enforced by Bitcoin script: only the drawn participant's signature
satisfies a claim leaf. Off-chain agreement on the outcome is not required, except that a draw over
fewer than all participants (some withheld their reveal) needs the recovery voters to attest which
participants revealed. The full construction is DEP-06 §Lottery; this section summarises it.

### Flow

1. Each disputing member publishes `DisputeArmed` with `commitment_hash = HASH160(preimage)`, where
   `preimage` is 17 to 76 bytes; `contribution = LEN(preimage) − 16` lies in `1..=60`.
2. After the eligibility cut (§"Replacement collateral declaration"), the recovery quorum cosigns a
   confiscation transaction spending the disputed reserves UTXO into the **lottery output**, built
   for the k eligible participants.
3. Each participant publishes its preimage (`CustodyLotteryReveal`, Kind 9106) within 72 blocks of
   the confiscation's confirmation (whichever rung confirmed, §"Confiscation ladder").
4. If all revealed, the winner `(Σ contribution) mod k` claims through the full-set leaf. Otherwise,
   after 72 blocks, the winner over the revealers R, `(Σ_{R} contribution) mod |R|`, claims through
   R's subset leaf with the recovery voters' attestation.
5. The winner appends `DisputeAcquire { new_custodian, claim_txid, new_reserves_address }` to their
   fork. Losers append `DisputeYield`.

### Lottery Output Tapscript Tree

- **Full-set leaf**: all k preimages, `sum mod k` dispatch, no timelock.
- **Revealer-subset leaves**: one per nonempty proper subset (`2^k − 2`), CSV 72, a threshold of
  recovery-voter signatures attesting the subset, then that subset's preimages and `sum mod |S|`
  dispatch.
- **Long-tail recovery cascade** at CSV 144 / 1008 / 4032 with thresholds T / T-1 / T-2, and the
  **timeout-recovery escape hatch** at CSV 8064 with threshold 1. Honest voters spend these only into
  a re-arm round's lottery output (DEP-06 Phase 4), never to the accused operator.
- A sole eligible participant (k = 1) gets a plain signature leaf in place of the claim leaves.

Each preimage check enforces `17 ≤ LEN ≤ 76` (`OP_SIZE OP_DUP <17> OP_GREATERTHANOREQUAL OP_VERIFY
OP_DUP <76> OP_LESSTHANOREQUAL OP_VERIFY` after the hash check), so a committer who hashed an
out-of-range preimage can only fail its own reveal, never shift the draw. The leaf order, scripts and
depths are specified in DEP-06 Phase 2. The internal key is the BIP-341 NUMS point.

### Witness Construction

Full-set leaf: `[signature, preimage_{k-1}, …, preimage_0, leaf_script, control_block]`, signature
at the bottom.

Subset leaf for S = (s_0 … s_{m-1}): `[signature, preimage_{s_{m-1}}, …, preimage_{s_0},
voter_sig_{r-1}, …, voter_sig_0, leaf_script, control_block]` with empty pushes for absent voter
signatures, and the spending input's `nSequence ≥ 72`.

Recovery leaves: `K` of `N` signature slots filled (empty pushes for the rest), `nSequence ≥ csv`.

### Pre-release policy cap

At most `MAX_LOTTERY_PARTICIPANTS = 7` participants (`VALID_QUORUM_SIZES = {3, 5, 7}`, `Q` excludes
the operator, who cannot dispute its own ledger). The subset tree has `2^k − 1` claim leaves, so a
larger cap needs a different claim construction.

### Fraud-proof classification: Respectful vs Punitive

Every dispute is initiated by a fraud proof — quorum members don't dispute on
"vibes." The proof's *type* determines whether the dispute is respectful or
punitive, which in turn shapes both the confiscation tx and cross-ledger
propagation:

| Fraud proof type      | Class       | Trigger condition                                                                  |
|-----------------------|-------------|------------------------------------------------------------------------------------|
| `QuorumExpired`       | Respectful  | Operator failed to rotate before `quorum_expiry`                                   |
| `UncreditedOnchainPayment` | Punitive   | Operator received on-chain payment, didn't credit despite signing past confs       |
| `UncreditedLightningPayment` | Punitive | Operator received Lightning payment, didn't credit despite preimage release        |
| `StaleCosignature`    | Punitive    | Cosigner backdated their `member_ledger_hash` (signed against an outdated state)   |
| `DisputeDereliction`  | Punitive    | Cosigner was online but failed to act on a prior fraud proof within the window     |
| `NonConformingUpdate` | Punitive    | Operator signed a ledger update that violates protocol rules                       |
| `WinnerCollateralDeviation` | Punitive | Lottery winner's broadcast claim TX deviates from their `DisputeArmed` collateral declaration (missing input, smaller commit, or extra drain) |

Punitive shape is available at every tier once a valid punitive proof exists (DEP-06 §Respectful vs Punitive); the tiers gate who may spend, not which shape they may build.

### Respectful custody (QuorumExpired only)

When the operator fails to rotate before `quorum_expiry`, respectful
custody transfer becomes available — but it now races against the
operator's own re-establishment path under the same lifecycle tiers
(see DEP-05 §Lifecycle and DEP-06 §"Race: Re-establishment vs
Confiscation"). If the operator self-rescues first with a degraded
`QuorumBegin`, no custody transfer occurs.

- The fraud proof is `QuorumExpired`. Evidence is just an anchor block hash
  whose height in the verifier's chain exceeds the ledger's `quorum_expiry`.
- Cosigners enforce the deadline at the cosign edge: past `quorum_expiry`,
  they refuse to cosign *value-moving* operations. They WILL still cosign
  *establishment* operations (`QuorumAddMember`, `QuorumRemoveMember`,
  `QuorumBegin`) at the threshold required for the current lifecycle
  tier — see DEP-05 §Lifecycle. Missing `quorum_expiry` is therefore
  not fatal; it opens both the confiscation path (this section) and
  the operator's degraded re-establishment path concurrently.
- Confiscation tx is bifurcated:
  - `obligations` worth of reserves → lottery winner
  - `(reserves − obligations) + full collateral` → operator's pubkey (change)
- The fraud proof does **not** propagate cross-ledger. Other ledgers the
  operator runs are unaffected.

### Punitive custody (proven non-conformance)

When proof of provable misbehaviour is presented:

- The full UTXO (reserves + collateral) goes to the confiscation tx.
  - `obligations` worth of reserves → lottery winner (becomes the new
    backing for inherited deposits).
  - The remainder, `(reserves − obligations) + collateral`, less the fee and any
    obligation splice-outs (§Confiscation ladder), goes to the same lottery
    output: the confiscation pays one lottery output, and a single winner
    claims it and takes the ledger. (Earlier drafts split the remainder among
    the cosigners; no implementation builds that shape, and the single winner
    is what makes one operator liable for the ledger.) The accused are never
    paid: they cannot be participants (§The accused never win).
- The lottery winner takes over the ledger, inheriting deposit obligations
  and the lottery output.
- **The winner provides replacement collateral** as a fresh input when
  claiming the lottery output. The replacement amount + the inherited
  `obligations` reserves form the new operating UTXO. Operating a ledger
  is a service commitment, not a windfall; the winner pays the cost of
  fresh collateral to take the role.
- The same fraud proof can be presented to the operator's *other* quorums,
  triggering punitive disputes there as well. Cross-ledger contagion is
  the protocol's mechanism for ensuring an operator with multiple ledgers
  can't insulate one from misbehaviour on another.

### Replacement collateral declaration

Operating a ledger requires backing reserves with a collateral ratio `r`
(see DEP-05). The lottery output by itself only covers the inherited
`obligations` — it does not carry the collateral-ratio padding. To take
custody, the winner must commit *fresh collateral* alongside the lottery
output when constructing the claim transaction.

For both respectful and punitive disputes, every disputant MUST declare
in `DisputeArmed` a **replacement collateral UTXO** they would commit if
they win:

- `replacement_collateral_outpoint`: txid + vout of an unspent UTXO they
  control
- `replacement_collateral_amount`: the value (in sats) they pledge to the
  new vault from that UTXO

A UTXO pledged in one live `DisputeArmed` MUST NOT be pledged in another dispute's: the first
claim to land spends it, and every other claim built on it is then invalid, so the armer can
never claim those lotteries (regtest, 2026-11-19: a member pledged one coin to several disputes
and lost a won round-2 claim to `bad-txns-inputs-missingorspent`). An armer re-arming the same
dispute keeps its earlier pledge while it is unspent and no live `DisputeArmed` of its in another
dispute pledges it: a yield frees the pledge (§"When a pledge is live"), another dispute may pledge
the coin meanwhile, and the later round's arm then pledges a different coin. A later round's arm that
declares a coin holds it from that arm, so no other dispute may pledge it (regtest 1209, `rearm`: a
member yielded round 1 of b18ea614, pledged the freed coin to c9009227, then re-armed b18ea614 and
won round 2; the two disputes' claims needed one coin). Vector `pledge_pick.json` (its `this` cases).

**When a pledge is live.** A pledge is live from the `DisputeArmed` that declares it until the
dispute ends for its armer, which is the first of:

- a `DisputeYield` on the armer's fork after that arm: a stand-down, or the yield of a lottery's
  loser (the fork is then Tombstoned, DEP-06 §"Where a yield is valid"). A yield ends the round;
  an arm for a later round (DEP-06 Phase 4) declares a pledge afresh, live again from that arm.
  Under `yield-evidence-v9` only a yield whose reason checks ends it (DEP-06 §"What a yield must
  say"); a void yield ends nothing. A yield's release is never undone: a later binding claim by
  the yielder of the same round (DEP-06 §"A claim after the claimant's own yield") makes it the
  custodian, and its claim's output 0 is custody (below), but the pledge was free from the yield;
- a binding `DisputeAcquire` by the armer (DEP-06 §"An acquire binds once its claim confirms"):
  its claim spent the winner's pledge, or left it free. An acquire that does not bind yet ends
  nothing, since its claim may still confirm and spend the pledge;
- a binding `DisputeAcquire` by **another** participant of the same dispute whose claim closes the
  arm's round or a later one: the claim spent that round's lottery output, so the round is over
  for every armer in it, whether or not the armer yielded. "The same dispute" means judged by
  DEP-06 §"An acquire binds once its claim confirms" against the vault the armer's `DisputeEnter`
  forked from; the round a binding claim closes is 1 when its input 0 spends the confiscation's
  output 0, plus one for each re-arm spend the judge follows back. An acquire that does not bind
  ends nothing, and one closing an earlier round ends nothing for an arm of a later round. A
  member that reads such an acquire SHOULD append its own `DisputeYield` as the round's loser
  (once: a yield of its already published at that sequence is adopted, never signed again, DEP-02);
  the pledge is free whether or not it does (regtest 1121-next4c: 12 of a reference member's 25
  holding forks were disputes another member had won and claimed, with no yield of the member's);
- the armer's retiring the fork as void (DEP-06 §"The accused never disputes itself": a fork of a
  ledger the armer operates is no dispute). Concluded, a fork is retired by one of the three ends
  above, which already freed its pledges; retiring it frees nothing more.

**Superseding ends no pledge** (ruled 2026-11-24). A later `DisputeEnter` of the armer's that
supersedes its fork for the scope (§"The dispute") is not the end of that fork's dispute for its
pledges, and neither is anything that follows only from it: the arm leaving the scope, a member
taking the new entry over the fork, the armer dropping or replacing its record of the fork (one
key, one fork per ledger, in an implementation that keeps it so), or the new fork's own arms,
yields and outcome. A pledge on a superseded fork stays held until one of:

- its own valid `DisputeYield` on that fork (the first bullet; a yield void when the new entry
  arrives counts from when its reason checks, such as the claim a `lost_to` names confirming);
- a binding `DisputeAcquire` for its round or a later one, by the armer on that fork, or by
  **anyone** in the same dispute (the second and third bullets, judged against the vault the
  superseded fork's `DisputeEnter` forked from);
- the fork's retirement as void (the bullet above).

The conditions that retire a fork without a re-entry are exactly these: a valid yield, a binding
claim (its own, or anyone's for its round or later), and voidness. A tip height, a later
`QuorumBegin` alone, a re-arm of the new fork, and a `superseded_by` yield on a fork that armed
(invalid, DEP-06 reason 4) end nothing. The superseding fork may declare the same coin again: it
stays one pledge, held while either fork holds it. Vector `enter_after_yield.txt` (its pledge
cases), shared by deposits-rust and cl-deposits.

A member MUST treat a pledge as taken while it is live and MUST NOT treat it as taken once its
dispute has ended for it. Counting every pledge ever declared is not conservative, it is a slow
loss of the ability to arm: every dispute a member joins takes a coin for good, and a long-lived
member ends with a wallet of coins none of which it may pledge (regtest, 2026-11-20: a reference
member held 31 UTXOs and could arm on no new dispute, 30 of them taken by disputes that had long
ended). A `DisputeEnter` declares no pledge, so a fork that has entered and not armed holds none on
the ledger; a member that reserves a coin before arming holds that reservation while the dispute is
live, under the same rule.

Output 0 of a lottery claim pays the winner's own address but is the ledger's custody (including a claim the winner made after its own yield, DEP-06 §"A claim after the claimant's own yield"): a member
MUST NOT pledge any coin that is a lottery claim's output 0 while it is unspent, whatever its own
records say. Its records are not enough: a member that claims a lottery and records its
`DisputeAcquire` on the wrong fork, or never records it, or later appends a `DisputeArmed` to the
fork that recorded it, holds a coin no acquire of its names, and pledging it lets an unrelated
dispute's claim spend a ledger's reserves (regtest 1121-next4c: a reference member claimed one
ledger's lottery output as another's, recorded the acquire on the other's fork, and pledged the
claim's output on a third ledger's dispute; 14 of its 31 coins were claim outputs and 7 were
pledged, because a claim's output is often the smallest coin that covers a pledge). Identify the
coin on chain: the transaction that created it has one output, and its input 0 spends output 0 of
its prevout through a taproot script path (the witness ends in a control block) with nSequence
`0xfffffffd` or `LOTTERY_REVEAL_CSV`. A member that cannot read the creating transaction does not
pledge the coin on that pass. Vector: `custody_coin.json` (real transactions). A participant whose declared pledge
is such a coin MUST NOT claim with it, and MUST NOT claim with another coin instead (§Claim
transaction: input 1 is the declared collateral, anything else is a `WinnerCollateralDeviation`): while
the dispute's vault is unspent it re-arms with a fresh pledge (a re-arm replaces the declaration,
§Eligibility snapshot), and once the vault is confiscated it arms the next round with one.

*Informative:* both implementations pick the smallest confirmed UTXO that covers the requirement and
is not taken, ties to the smaller `txid:vout`. Vector: `pledge_pick.json` (its `forks` cases fold a
member's forks into what they still hold, an `others` list carrying the rounds of other participants'
acquires and whether each binds); `acquire_binding.json` gives each case's `round`.

*Informative, local policy and not protocol:* both implementations keep a reserve for new disputes.
A re-arm (round 2 or later) of an old dispute pledges a new coin only while more than the reserve's
count of free coins cover its requirement (default 2; deposits-rust `DEPOSITS_REARM_PLEDGE_RESERVE`,
cl-deposits `CLD_REARM_PLEDGE_RESERVE`), and logs when it skips; a new dispute's round-1 arm may take
the last coins, since not arming a new dispute is what dereliction is judged on.

Which armers take part in the lottery (and, in a punitive dispute, receive a slashing share) is a
deterministic function of the ledger and the confirmed chain, so every cosigner computes the same
set and no single declaration can stall the dispute.

**The dispute.** A disputant may hold an older `DisputeEnter` on a vault the ledger has since rotated
away (a dispute that went dormant, or was entered on a proof that did not verify); it is no part of
the current dispute. Let Q be the sequence of the original operator's latest `QuorumBegin` at or
below the highest `last_valid_sequence` any `DisputeEnter` names: the `QuorumBegin` that created the
vault being confiscated. Only a `QuorumBegin` of the disputed chain counts ("Which `QuorumBegin`
governs", below). A disputant takes part only through its **counted** `DisputeEnter` and the updates on the chain
that entry is on, after the entry's fork point (its arms, its `ObligationRecord`s): the chain is
the disputant's own updates linked by `previous_hash` (each the chain hash of the one before),
from the first of them (the `DisputeEnter` that forked from the ledger) through every update
chained after it, so a continuation shares its fork's chain. Its other `DisputeEnter`s (below Q, superseded, or not superseding) and every
update on another of its forks take no part: they name no fork point, their grounds are not
counted, and an arm on a superseded fork is no arm of the dispute even above the counted fork
point. A disputant with no `DisputeEnter` whose `last_valid_sequence` is at or above Q takes no
part. A reader that rebuilds the dispute from what a relay holds MUST therefore hold every update on
the counted chain, not only the arms: an update it did not fetch between a `DisputeEnter` and an arm
(a `QuorumAddMember`, an `ObligationRecord`) breaks the chain, and the arm is then on no counted
chain. (Regtest, 2026-12-12: deposits-rust fetched the dispute's updates by operation type, arms but
not the updates before them, so it found none of its own arms and neither claimed nor yielded a
lottery it had won. Vector `dispute_scope.txt`, `withheld-link-drops-the-arm`.)

**Which `QuorumBegin` governs** (every ruleset; found 2026-12-16). An operator can sign any update it
likes, at any sequence, at any time. Read by signer and sequence alone, one `QuorumBegin` the accused
signed after its confiscation, seating keys of its own, governed the dispute: a key of its own entered on
it, the honest confiscation no longer rebuilt, and the lapsed challenge convicted its signers. So the
governing `QuorumBegin`, and everything read of the operator's chain past it, is found so:

1. **Past a `QuorumBegin`, an update of the operator's is on the ledger's chain only if the quorum in
   force cosigned it**, and "cosigned" means one thing wherever this document asks it: the threshold
   DEP-05 §Lifecycle sets for that operation at that height, of that `QuorumBegin`'s members.
   - The height is the update's `block_height`, or the tip if that is lower, or the spend's block once
     there is one. The threshold falls as the height rises, to none at the last tier, and the height is
     the signer's own word.
   - A value-moving operation past `quorum_expiry` has no threshold that is enough: it is not cosigned,
     whoever signed it.
   - Members are counted by verified cosignatures, each once, by x-only key: the parity byte of a key on
     an update is under no signature, and anyone can publish a copy with it flipped.
   - An update that anyone but a member cosigned as well is not cosigned. A replica refuses it, so a
     judge that took it would put every honest member on a chain it cannot enter on. (At the last tier no
     signature is asked for, and none is looked at.)

   The first `QuorumBegin` of an operator or a custodian is on the chain only if a majority of the
   members it seats cosigned it. The quorum in force is that of the `QuorumBegin` before it by hash
   links, or where a link is not held, of the latest below it that is on the chain; a custodian's first
   follows none of an earlier operator's. Vector `cosigned.json`: every kind of operation, tier and count.
2. A later `QuorumBegin` beside which more members of the quorum in force entered than on it is not on
   the disputed chain, whoever cosigned it. **Only an entry that chains to the update it names says which
   branch its signer stands on**: its `previous_hash` is an update of the operator's at exactly its
   `last_valid_sequence`. It stands on the `QuorumBegin` when its hash links pass it, and beside it when
   they pass another update at that sequence that the quorum in force cosigned as 1. asks. Any other entry
   is neither on it nor beside it: one appended to its signer's own fork (how both implementations entered
   again until 2026-12-16), one whose update is not held, one on an update that is the signer's own, that
   the operator did not sign, or that the quorum did not cosign. Each member counts once on each side, by
   its x-only key. (Read as beside, an entry of a member whose node was behind dropped the very
   `QuorumBegin` it named wherever no more had entered on it; and the accused could drop one itself, with
   an update nobody cosigned and more members than had entered. Vector `entry_chains.txt`. Such an entry
   is still its signer's counted entry: vector `confiscation_appended_entry.txt`, regtest ledger b19e890e.)
3. An update not on the chain, and every `DisputeEnter` and later update chained to one, takes no part:
   it seats nobody, governs nothing and names no fork point.
4. An operator can sign two whole chains before its first quorum, each with a first `QuorumBegin` that its
   own members cosigned. **A spend of the vault settles which**: the `QuorumBegin` that declares the
   outpoint spent and whose vault script the witness opens (the leaf and its control block), and among
   several of those the one most of its own members cosigned, then entered on. A node that holds the
   ledger reads its own replica's. With neither, the one most of its own members entered on governs, then
   the later, then the one of lower chain hash.

A reader of any list of updates applies this, whether there is a spend yet or not: a builder, a voter, a
member about to enter, and a judge. When no `QuorumBegin` in the list is cosigned as 1. asks, nothing is
dropped. This drops only what no honest quorum signed, and no recorded confiscation changes by it. What
the operator signed beside the chain is still evidence against it (DEP-06). Vector
`confiscation_strange_quorum.txt`.

The counted entry is a function of the **set** of the ledger's updates, never of the order a
member received them in (ruled 2026-11-24; two honest members receive them in different orders).
Take the disputant's `DisputeEnter`s whose `last_valid_sequence` is at or above Q in the
**canonical order**: by sequence; at one sequence a punitive entry (any reason but
`quorum_expired`) before a `quorum_expired` one; then by `content_hash`, ascending as bytes. The
first counts, and each later one at a higher sequence replaces it (latest counts: whatever the
replaced fork's `DisputeYield` says, or whether it yielded at all, DEP-06 "A yield binds only its
author"), except that a fork carrying its author's `DisputeAcquire` anywhere in the set is never
superseded (its author is the custodian, and its later entries take no part). So at one sequence
the first in the canonical order counts: a punitive entry over a `quorum_expired` one (DEP-06
reason 4), and between two of the same kind the lower `content_hash`. An entry signed onto its
own fork's tip (a continuation) is later, so it counts, from its own fork point. A member that
takes a new entry over a fork it holds MUST reach the same counted entry whatever the order it
received the updates in: it keeps every update of the disputant it has not placed on the counted
fork (a superseded fork's, or one whose entry it has not yet seen) until it is no longer needed,
and recomputes from what it holds. Superseding ends no pledge (§"When a pledge is live").
The fork point, the anchor, the shape (respectful or punitive), the armers and the obligations
are all read from the dispute so reduced, by every builder, cosigner, watch and verifier alike, and
so are the lottery's recovery voters (DEP-06 Phase 3: Q's members less the operator), every
re-arm round's arms and the four-arm bound (DEP-06 Phase 4) and the arms a manifest may name
(§Arm manifests). A fork that takes no part arms no round: its arms are no arms, in any round and
against no bound, and its holder MUST NOT arm a later round on it (it may enter the current
dispute afresh, at or above Q). (Regtest, 2026-11-20/21: cld364 entered 8082521c and four other
ledgers at their first QuorumBegin and yielded when the next re-established the quorum; deposits-rust
then read the voters over its stale DisputeEnter, from the old QuorumBegin, and never found the
lotteries the confiscations paid, while cl-deposits re-armed round 2 on the stale fork on every
pass of every window, since its own arms, rightly uncounted, never showed in the checks meant to
stop it. Vector `rearm_round_agree.json`.)
(Signet soak, 2026-11-02: one disputant's stale `DisputeEnter` moved a watch's fork point below the
builders', so the watch's anchor missed the real confiscation; its challenge lapsed into contagion
proofs against three honest cosigners.) A judge also excuses a confiscation built under the reading
before this rule, over every `DisputeEnter` a disputant ever made: that only excuses more, never
convicts more, so it holds under every ruleset (DEP-18). Vector: `dispute_scope.txt`.

**Where a dispute starts (2026-12-16; every ruleset).** The dispute's **fork point** is the highest
`last_valid_sequence` a counted `DisputeEnter` names on a chain its quorum stands behind. What the
ledger owes there is what the dispute's winner will owe.

*A chain its quorum stands behind.* The entry's `previous_hash` is the chain hash of the operator's
update at the sequence it names, and hash links lead back from there to the `LedgerOpen`. Every
update on that chain from its governing `QuorumBegin` through the named one conforms, and carries
the cosignatures its lifecycle tier asks (DEP-05 §Lifecycle). An entry on any other chain names no
fork point. The same entries decide as before: those of members the `QuorumBegin` seats, and others'
only when no member has entered. So neither of these moves the fork point back: one member naming an
old sequence, or an operator signing a second version of an old update that its quorum did not
cosign. A `DisputeEnter` appended to a fork its signer already has (how both implementations entered
again until 2026-12-16) chains to the signer's own last update, so it names a sequence and not which
update: it counts for any supported chain that has that sequence and the operator's update its fork
starts from. (Before this rule it was the lowest sequence named, and either of them took every deposit
cosigned since out of the ledger.)

*Who may win.* An arm counts only if its fork owes what the ledger owes at the fork point: its entry
is on that chain, at or below the fork point, and every update between the two (for an appended entry,
between where its fork starts and the fork point) seats, unseats or begins a quorum (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`). Those move nobody's money,
so a member does not lose its place to a quorum changed after it entered. A member whose entry is
further back fetches the chain, MAY enter again at the fork point on the same grounds, and arms
there; its earlier entry is then superseded (§"The dispute") and the same coin may back the new arm
(§"When a pledge is live"). A member that enters SHOULD publish any update of the operator's that
its entry rests on and the relays lack: an entry on an update nobody else holds names nothing.

*What builders and voters refuse.* A voter MUST NOT sign a confiscation that forks from anywhere but
the highest such entry it holds, its own copy of the chain included. Neither may anyone build or
sign from a fork point below an update that moves value, that its quorum stands behind, and that one
of those who named the fork point cosigned itself: it promised that deposit, and enters above it.

*Nothing dated above the tip (2026-12-17).* A judge counts no `DisputeEnter` and no `DisputeArmed`
dated above the block the spend confirmed in (§When the set is final). Until there is a spend, a
builder and a voter MUST read the dispute as of their own tip: nothing dated above it counts yet, and
it counts once the chain is there. One member whose arm was dated ahead of the chain was otherwise in
a lottery that no judge could rebuild, and the honest signers were convicted at the lapse. A voter
whose tip is a block or two behind the builder's refuses for now, and is asked again. The block a
spend confirms in lies above the tip it was built at, and an entry dated between the two does count
for a judge. So nobody builds or signs while a `DisputeEnter` dated at most 6 blocks above its tip
would change the fork point, the shape or the accused. Only a member's *first* `DisputeEnter` of the
dispute is waited for. Its latest is the one that counts, so it could otherwise enter high, then low,
then high again, each time a few blocks ahead, and hold everybody up until one signature is enough.
A member that has an entry dated at or below the tip has had its wait; a stranger's entry, and one
that adds nothing, are not waited for. Vector: `entry_ahead.json`. What stays possible is
a reorganisation deep enough to confirm the spend below the height of an arm it counted.

*Everything a member signed is read (2026-12-17).* A judge reads every authentic update of the dispute,
whatever a replica would make of it: also a `DisputeEnter` dated below the update it follows, which is
non-conforming (DEP-02) and which a replica may refuse. A builder and a voter MUST read the same: what
their replica refused, and what a member signed on an earlier fork of its own. Otherwise one such entry
has two implementations start the dispute at different updates, and neither signs what the other
proposes. It counts for the fork point as any entry does; whether its arm is in the lottery is a matter
of its ground (§Grounded arms). Vectors: `confiscation_backdated_entry.json` and
`confiscation_backdated_entry_cl.json`.

*Time to enter again.* A voter whose own entry is left behind SHOULD NOT sign until
`dispute_arm_blocks` have passed since it first saw that fork point. It counts from what it saw, not
from any entry's date, since an entry's signer chooses its date; and from when it saw it, not from when
it is first asked to sign, which is after the arm window has closed. Otherwise an operator could keep a
finished update back until the arm window had closed, have one member enter there, and that member
would win alone by the others' signatures. A voter waits at most twice in one dispute, and keeps
what it has waited for across a restart. Twice is enough: every update the operator can hold back
needs a cosigner that holds the one before it, so while colluders are short of the threshold the
honest members together are at most one behind. It is a voter's policy and changes no verdict.

*Two branches its quorum cosigned.* If the threshold really cosigned two versions of a sequence, each
is a chain its quorum stands behind. Builders and voters take the one with the higher entry, and
between equals the one whose fork point has the lower chain hash. A judge excuses a confiscation
built from either. Deposits that are only on the other branch are not owed by the winner. Every
member that cosigned both is convicted by the pair (DEP-06, `Equivocation`).

*A judge also accepts the reading before this rule*, the lowest sequence a counted entry names, so a
confiscation made by it stays excused. Until a later ruleset ends that, an operator and a
confiscation threshold acting together can still choose a lower fork point, and the deposits
cosigned above it are lost to their depositors.

Vectors: `fork_support.json`, `confiscation_respectful_spread.txt`, `confiscation_proposal.json`,
`confiscation_proposal_cl.json`, `confiscation_proposal_before.json`.

**Only a member's entry counts** (found 2026-12-16; DEP-06 "Only a member enters a dispute"). Anybody can sign
a `DisputeEnter` and publish it under a ledger's tag. One by a key the `QuorumBegin` governing at the
dispute's fork point does not seat gives the dispute neither its shape nor an accused. A key is seated as
that `QuorumBegin` lists it, its parity byte included: the same update under the other parity still verifies,
and anybody can publish it; such a copy counts for nobody and takes nobody's place. Not seated are a member
added after that `QuorumBegin`, one it left out, an earlier operator, and the operator it accuses. With no
`QuorumBegin` at the fork point there is nobody to seat and no vault, and every entry counts. Who may arm
is not changed here, but an arm on such an entry whose grounds cannot be judged yet is excluded, and stops no
cut. (One stranger's entry, on a proof about a ledger nobody holds, can never be judged. Published before the
confiscation it stopped every member that read it from building one; published at any time it left an honest,
confirmed confiscation without a judge to excuse it, and the lapsed challenge convicted its signers.) A judge
applies this from `strict-lottery-v8` on; under an earlier ruleset every entry counts, as it did. Vectors
`confiscation_unjudgeable.txt`, `dispute_entrants.txt`.

*Participation is open, winning is grounded (informative).* Anyone may arm, for any motive: a member may copy another's valid grounds into its own `DisputeEnter` simply because joining looks worthwhile, and motive is never examined. But the winner's fork becomes the ledger's canonical history, so under `grounded-arms-v7` (DEP-18) only an arm whose fork's `DisputeEnter` has grounds counts in the cut (§Grounded arms below). Cosigners therefore never sign a lottery that could make a `DisputeEnter` without grounds canonical. (Signet soak, 2026-11-02: an arm on cld1's fork, whose `DisputeEnter` cited a proof every verifier had rejected, was a participant in F's lottery.)

**Grounded arms (`grounded-arms-v7`).** When the ruleset in force at the dispute's fork point
(the `protocol_version` of the latest `QuorumBegin` or `QuorumUpgrade` at or below it, else the
`LedgerOpen`'s) is `grounded-arms-v7`, an arm counts only if its fork's `DisputeEnter` in the
current dispute (§The dispute) is **grounded**; any other arm is disregarded before the snapshot,
as if never made: it neither moves E nor becomes a participant. A `DisputeEnter` is grounded by:

- *an expiry ground*: it is a `quorum_expired` dispute (DEP-05 §The ground of a dispute) and its
  signed `block_height` is above the `quorum_expiry` in force at its `last_valid_sequence`; or
- *a proven ground*: it carries `fraud_proof` (DEP-02 TLV 345), the DEP-06 JSON form of the
  broadcast proof it acts on; the proof's hash equals its `fraud_proof_hash` (TLV 344); the proof
  accuses the operator of the update at its `last_valid_sequence`; and the proof's evidence
  verifies (DEP-06 §Verification, the per-type check), a lapsed spend challenge included. No
  embedding is asked for: the `DisputeEnter` that carries the proof is itself a signed, dated
  update on a fork of the accused ledger, which is what an embedding gives. A member that joins
  another's dispute cites the same grounds by carrying that proof in its own `DisputeEnter`.

The grounds travel on the fork itself, so the cut needs no lookup by hash. A member that cannot
judge a proven ground yet (evidence on another ledger it has not fetched) reaches no cut: it
neither proposes nor cosigns, and a judge of a confiscation reaches no verdict (DEP-06), until it
can. It never treats an unjudged ground as grounded or as ungrounded. What a ground rests on is judged
as for a received proof: history that is not held, or held short of what the proof needs, is no
verdict, never an invalid proof (DEP-06 §Judging a proof).

*What an unjudged ground can hide.* A judge of a spend reaches no verdict only where the unjudged
grounds decide it: it supposes each of them grounded, and ungrounded, and where the rules build the
spend under none of those suppositions, the spend is no confiscation and is proven as any other. So a
signer cannot hide a theft behind an entry whose evidence it keeps back; what stays undecided, until
the evidence is found, is a spend that is the confiscation under one of them. However many entries there
are, only a few outcomes differ: the shape, and which members of the quorum they accuse, at most
2 x 2^7 = 256 for the largest quorum (DEP-05 §Quorum size). A judge tries each outcome once, every
entry that adds nothing to it taken as grounded, and sets no limit on the entries: one would let those
who can sign enough of them hide a theft for good. Vector: `unjudged_outcomes.txt`.

A `DisputeEnter` without grounds also plays no part in the confiscation's shape (DEP-06 §Respectful vs punitive): the shape is respectful iff every grounded `DisputeEnter` is for a lapsed quorum, so an accusation without grounds cannot turn a respectful confiscation punitive. Vector: `grounded_arms.txt`.

**The accused never win (every ruleset).** A key the dispute's own grounds convict is not a
participant. The operator was always excluded ("it cannot dispute its own ledger"), and a member
that signed the fault is complicit in it (DEP-05 §Co-signing), so neither may take custody of the
ledger whose fault it signed. `Accused(grounds)` is the operator of the update at the dispute's
`last_valid_sequence`, plus, for each `DisputeEnter` counted in the current dispute (under
`grounded-arms-v7`, each grounded one; once the confiscation confirms, none signed above its block:
§When the set is final), the keys its carried proof (TLV 345) convicts from its own
evidence:

| Ground | Keys it convicts |
|---|---|
| `NonConformingUpdate`, `NonConformingCosignature` | its accused, and every key that signed the faulty update (operator, and each cosigner whose cosignature verifies) |
| `Equivocation` | its accused, and every key that signed both updates (its cosignature verifies on both) |
| `UnauthorizedVaultSpend` (either form) | its accused, and every key whose signature in the spend's witness verifies (DEP-06 §What a signature covers) |
| any other (an omission, an expiry) | its accused only |

Only this dispute's grounds count: a key convicted on another ledger is not excluded here. An
armer whose key is in `Accused(grounds)` is disregarded before the snapshot, as an ungrounded arm
is: it neither moves E nor becomes a participant. If no armer remains, nobody is eligible and the
window reopens as below. Builders propose, and cosigners sign, only the lottery this yields. A
confiscation whose lottery includes an accused key, built before this rule was written down, is
still authorised (DEP-06 §Authorised confiscation: the lottery may be over the cut of any subset
of the arms, and the clarified set is one such subset), so the rule never convicts anyone and holds
under every ruleset (DEP-18). Under `strict-lottery-v8` (DEP-18, judged at the fork point) that
leniency ends: a confiscation whose lottery includes an accused key is not authorised (DEP-06), so
a guilty majority cannot confiscate a ledger into a lottery of its own colluders and leave it
unclaimed. Vector: `lottery_accused.txt` (its `judge` cases for the strict lottery). (Signet soak, 2026-11-04: colluder
cld26 cosigned an invalid credit, was proven for it, armed the dispute and won custody.)

**Eligibility snapshot.** For each armer take its latest `DisputeArmed` (highest sequence on its
fork; a re-arm replaces the declaration). Let `E` be the highest signed-header `block_height` among
those updates. An armer chooses the height of its own arm, and
nobody checks it against the chain when it signs; so a builder and a voter count no arm dated above
their own tip (§"Nothing dated above the tip"), and E is never in the future of a confiscation they
build. Backdating its own arm lowers E only if it is the latest armer,
and an honest armer's pledge, confirmed before it arms, is still created at or below E.
An armer is a **participant** iff all of:

1. `replacement_collateral_amount ≥ obligations × collateral_ratio + claim_fee_floor`, where
   `obligations` is the total deposit value owed at `last_valid_sequence` (the lottery output
   covers exactly this amount, so only the ratio padding and fee come from the replacement);
2. the outpoint was confirmed in a block at height ≤ E;
3. the outpoint was unspent as of the end of block E (spent in a block > E, or not at all); and
4. its value is ≥ `replacement_collateral_amount`.

Only the confirmed chain counts: mempool state is never consulted, so the verdict is stable once
E is buried, including after the winner spends its pledge into the claim. `claim_fee_floor` is
`reference_feerate_sat_vb` from the governing `QuorumBegin` (DEP-20 §8) × 200 vB, the multi-input
claim's size, or 5,000 sats when no feerate is recorded. It is a rule, not a policy, because cosigners must
agree on it.

An armer that is not a participant is excluded: it is not in the lottery script, receives nothing, and counts as a non-arming member for the recovery quorum (it may cosign the
confiscation). Cosigners MUST refuse a confiscation whose participant set differs from the one
this rule yields, and MUST NOT refuse one because an armer was excluded.

**When the set is final.** The rule is deterministic over the arms a member has seen, but arms
travel by relay: an arm whose header height is at or below the current E can reach one member
before another and join the set without moving E. Two members may therefore compute different
sets for a while; each refuses the other's proposal (its sighash differs), and they converge as
the relay delivers the remaining arms. The set is **final once a confiscation confirms**: it is
exactly the set whose lottery output the confiscation pays, and arms seen afterwards do not change
it. Every later step (reveal, claim, attestation, armer shares, sweeps) uses that set, recovered
from the confirmed output (members try their current cut first, then the subsets of all armers).
Concretely, once the confiscation confirms in block C:

- An arm whose signed header is above C does not count, for E or for the set. Each armer's latest
  arm at or below C is its arm.
- A member neither enters nor arms a dispute whose vault is already spent on the confirmed chain. A
  restart, or a fork DisputeEnter replayed by the relay, does not reopen it.
- A member looking for the landed confiscation starts its search at the dispute's first arm, not at
  E. Arms published after C would otherwise lift the search past the confiscation it is looking for.
- A `DisputeEnter` whose signed header is above C takes no part in the dispute, as an arm above C
  does not. (Vector `confiscation_entered_after.txt`.) It names no fork point (§"The dispute"), its grounds are not counted (so the keys its
  proof convicts are not in `Accused(grounds)`, and the recovery voters do not change), and it admits
  its author to no later re-arm round. Each disputant's part is through its latest `DisputeEnter` at
  or below C whose `last_valid_sequence` is at or above Q, if it has one, and Q itself is read over
  the `DisputeEnter`s at or below C: C is the block the spend of that Q's vault confirmed in, so a
  later `DisputeEnter` naming a higher fork point cannot move Q, the vault or C. A restarted member
  knows C from the chain before it judges anything by it. Otherwise a proof re-sent after the
  confiscation, verified and entered on by a member that missed this rule, could convict a
  participant of a later round and cut its arm, or change the voters of a lottery already on chain (regtest 12bc96d2, 2026-11-21: a
  `NonConformingCosignature` entered at block 34763, against a confiscation at 23996, convicted
  c30c1b29 and emptied round 2). Vector: `rearm_round_agree.json`, the `late_enter` cases (the
  12bc96d2 data, and two repeat entries on it: one below Q, one naming a higher fork point).

Vector: `armer_eligibility.json`, the case with a `confiscation_height`.

**Arm manifests (`strict-lottery-v8`; ruled 2026-11-15, option A).** A `DisputeArmed` is an update
on the armer's own fork. Nobody cosigns it, so DEP-02's six-block bound on a header's height never
applies. Its height need only not decrease along that fork. An armer can therefore sign an arm with
a height at or below C, or inside a re-arm window that has closed, and publish it after the spend
confirmed. "Each armer's latest arm at or below C" then names a different arm for a judge that reads
it later. That judge sees a different E, a different pledge cut and a different lottery, and can no
longer rebuild the spend that confirmed. (cl-deposits `docs/ADVERSARIAL.md` §Backdated arms.)
Under `strict-lottery-v8`, "latest" is therefore never used to judge a spend that exists:

1. *The manifest.* Every signer of a confiscation, and of a re-arm spend (DEP-06 Phase 4),
   publishes the arm set it built that spend from, before the spend can be broadcast. The set names
   one arm per participant, as (armer key, sequence, operator digest). The operator digest (DEP-02
   §Signing) says which of the armer's arms at that sequence is meant: it can sign another there
   afterwards. A set from before the digest names the arm the dispute's counted entries give, else
   the one at that sequence with the lowest digest. It travels as a Challenge Answer (DEP-06 §Spend challenge, Kind 9112),
   with fields `round` and `arms` (`[{armer, seq, digest}]`), signed by the publisher's operator key.
   `confiscation_sign` carries the same `arms`. Publishing one is permissionless. Any node that holds a
   reproducing set may publish it: a watcher, an armer or any voter, signer or not. A judge accepts
   a manifest whoever published it, because its validity and the rebuild are checked from public
   state alone.
   A signer MUST keep its manifest on disk from before its signature leaves it, and SHOULD publish it
   again, the same event, when a relay no longer has it and when the spend is challenged: after a later
   arm nothing else shows that the spend was honest.
2. *Validity.* A manifest is a valid arm set for round r's window `(o, c]` iff:
   - every entry names a `DisputeArmed` on the dispute's forks;
   - no armer is named twice;
   - each named arm chains by `previous_hash`, through its author's updates, to a `DisputeEnter` of
     its author's, and all those entries fall under one `QuorumBegin`;
   - each named arm is among the first four arms on that chain past the entry (every round counts).
     An arm signed beside the chain is not counted, so it cannot push a named arm past the bound;
   - each named arm carries `rearm_round = r` (round 1: none);
   - each named arm's signed height lies in `(o, c]`.

   Round 1's window is `(−1, C]`.
3. *The judge is existential.* The spend is honest iff some valid manifest, with E, the pledge
   cut, grounded arms and the accused exclusion applied to exactly the arms it names, rebuilds the
   spend byte for byte. Arms it does not name play no part: a backdated arm published later changes
   nothing, and neither does a newcomer's arm or a ninth armer. The judge does not search subsets
   of the latest arms first; it MAY do so as a fallback, and a match excuses the spend, since the
   arms that search uses are a valid set.
   *The dispute is the one the named arms belong to (2026-12-16; every ruleset).* With a manifest,
   the `DisputeEnter`s its arms chain to are the only ones read for the fork point, and so for the
   governing `QuorumBegin`, the anchor, what is owed, the pledge each armer needs and the chain
   that is replayed. An entry signed later moves none of these, whatever height and sequence its
   author gives it. The shape (respectful or punitive) and the accused are read from every counted
   entry of that `QuorumBegin` as well: a manifest chooses its arms, never whose proofs count, or a
   guilty majority would leave out the proof against itself. Vectors: `confiscation_entries.txt`,
   `confiscation_newcomer.txt`.
4. *Omission is policy, not a fault.* A manifest that leaves out an armer is still valid. Honest
   signers include every armer they saw by the window's close. Leaving one out is no longer
   provable. It becomes a choice the recovery threshold makes, as signing any spend is. **Where the
   threshold is one, that is one member's choice:** from `quorum_expiry + 720` for a quorum of up to
   four, and from + 4032 for any, a member may confiscate over its own arm alone and so win. No judge
   refuses it. It can't leave out a proof (3). Members that dispute a lapsed quorum at once have until
   then to confiscate by majority with every armer in; a fix needs a new rule (v10).
   Before a node proposes or signs a confiscation, a re-arm spend or a subset claim, it MUST have read
   the dispute from its relays, and MUST NOT take a read they did not finish for the whole. One
   party to a dispute cannot hold up the others by publishing without end: a builder or voter reads
   at most 10,000 events or 32,000,000 bytes of one key's updates of a dispute. **The flooder rule:**
   past that limit the reader stops reading that key, and the limit takes no arm away. What it did read
   of the key counts as anybody's, and so does what it already holds of it (heard live, or read
   before); an arm counts only with its whole chain from its `DisputeEnter`, whoever published the
   pieces. A key's re-sent updates (below) are read apart from its own acts, to the same limit; past
   it the reading of its re-sends ends, and nothing else changes. A member that was deaf to the
   flooder's arm and one that heard it cut the same arms wherever the deaf one reaches the arm by
   another read (a fork's next sequence numbers, or another key's re-send); where it does not, builder
   and voter stop at different points of the flood, and the exchange below settles it.
   (Until 2026-12-17 a key past the limit had no arm at all. A member that published its flood between
   two reads then had an arm for one and none for the other, and nobody confiscated.)
5. *A judge without a manifest* never proves anything from a failed rebuild. It challenges, and a
   lapse proves the spend, as for any anchored spend (DEP-06 §Spend challenge). A published manifest
   that does not reproduce the spend is no answer.
   A judge with no manifest reads the dispute from every counted entry, as before.
6. *The set after confirmation* is the confirmed output's: the participants of the valid manifest
   whose lottery pays it. Reveals, claims, attestations, shares and the next re-arm round all use
   that set. Members try published manifests first, then their cut, then the subsets of all armers.

7. *What is read.* Anyone may publish an answer, and a relay returns only its newest few hundred. A
   reader therefore asks for the answers of each key the ledger's chain has seated or been operated
   by, by author, and bounds each on its own (64 here); everyone else shares one bound (32). Nobody
   can then push out an honest signer's manifest, or the updates it answered with. A node publishes
   its own whatever others have published for that spend, and passes on another's only when that set
   rebuilds the challenged spend.

Before confirmation, a voter rebuilds from the proposer's `arms` and signs only a spend that is
byte-identical to that rebuild. A proposal without `arms` is judged by the voter's own view. A late
backdated arm can at most delay a spend until views converge. It cannot undo a spend that confirmed.
Vectors: `arm_manifest.json`, `confiscation_proposal.json` (one implementation's request, which the
other signs and builds byte for byte).

**When builder and voter hold different arms** (2026-12-17). A relay may keep an arm from one of them,
and a member may show each another arm, or flood the relays between their reads. Where every member's
signature is needed, that stopped the confiscation until one signature was enough. So they tell each
other what is missing. A voter answers a proposed set with the first of these that applies:

1. **Not yet**, while the arm window is open by its own chain. Two blocks are allowed for tips that
   differ: it refuses while `tip + 2 < closes`. An arm may be dated back until then.
2. **It lacks** arms the set names: it says which, in the refusal's `result.lacks`, a list like `arms`.
3. **Not yet**, when the set names an arm signed above its tip.
4. **No**, when the set names an arm its own cut does not take.
5. **One is left out**: an armer the set does not name has an arm that *stands*. The voter attaches that
   arm's chain, from its `DisputeEnter`, in `result.attached`: base64 updates as in Kind 9100, one armer's,
   the lowest key's, its latest arm.
6. **It signs.**

An arm **stands** when the voter's cut takes it, it is signed at or below the voter's tip, its pledge
confirmed at or below the arm's own height and is unspent now, and its chain is held whole and is no more
than 40,000 bytes. Every builder that holds such an arm has it in its cut, whatever else it holds. A voter
MUST NOT insist on any other: an armer that spends its pledge, or whose pledge counts only by another arm's
date, could otherwise have every proposal refused. Two arms of one armer do for each other, and so a set is
refused over a missing *armer*, never over which of its arms is named. Two armers that pledge one coin both
stand; that is open.

Where the arms agree and the rebuild still differs, builder and voter count different entries. The request
names the builder's in `entries`, also a list like `arms`, and the voter answers `lacks` with those it does
not hold, or else attaches one the builder does not count.

The builder attaches what a voter lacks to its next request (`attached`), at most 40,000 bytes of updates, in
the order of `arms`, leaving out what does not fit. It takes in what a voter attached. After either it
SHOULD propose again at once and not wait for the last request to lapse, up to 12 times in two minutes. An
arm that is asked for and fits in no request is left out of its next sets. It heeds each voter once per
request, and only the vault's voters or who answers for them (DEP-04 §Delegated responders).

An attachment is measured before it is decoded: more than 40,000 bytes of updates, or 128 of them, and it is
ignored. Each update in it MUST be of this ledger and signed by its author, as one from a relay. It is kept
in a bounded store for each signer. Who names an arm that came attached, that it attached, or whose author
floods the relays, publishes that arm's chain itself before it proposes, or a judge might not find it.
It publishes each update once: one that every relay already holds under its key is not sent again, so
neither a restart nor a voter asking again and again makes more copies.

**A re-sent update is labelled** (2026-12-22). An update published under a key that is not its signer's
carries in its `t` tag `r` and the operation's number (`r54`, `r57`), never the number alone. That holds
on every path that publishes another's update: the arms exchange, the operator's comparing its relays
with its ledgers and a member's filling in what they lack (DEP-04), an answer to an accusation, and a
restart publishing again what it missed. Whether the key is the signer's is decided by the x-only key:
a copy of an update whose operator key has the other parity (`02` for `03`) still verifies, and is its
signer's own (vector `resent_update_tags.json`, `paths`). A read
of a member's own acts by its key then finds only that member's own, and what it re-sent cannot push
its own entry out of a judge's bound (review 2026-12-22: 300 re-sent arms left a judge none of the
member's own, and it would have taken the member for idle). A reader asks for re-sent updates by their
labels, under each key apart from that key's own acts, and of each update it reads, by any reader,
counts only its signer's signature. An older build asks for the numbers alone: in its reads by type
and by author it sees no re-sent update, and each member's own acts unmixed; where it reads a ledger's
updates whatever their type, it sees them, and takes each, as it always did, as an update of its
signer. Vector: `resent_update_tags.json`.

**Who reads a dispute, and where each stops.** Each reader's bound is its own; at the bound it does
what the last column says, never "nobody published it".

| Reader | What it reads | Bound | At the bound |
|---|---|---|---|
| Builder and voter (a confiscation, a re-arm spend, a subset claim) | the ledger's updates, then the dispute's types, then each key the chain seated or that operated it: its own acts, then its re-sent updates | 50 pages of all (cl: 20 of everyone), then 10,000 events or 32,000,000 bytes of each key's own, and as many of its re-sent | the flooder rule (§Arm manifests 4); a read the relays did not finish: it proposes nothing and signs nothing until they do |
| Judge of a spend | the dispute as the builder reads it, and the arm manifests and answers of each key the chain seated or that operated it (7) | 64 answers of each such key, 32 of everyone else's | a read not finished is no verdict on the spend; a key's own answers too large to read are at its own loss |
| The vault watch | the spent vault's ledger and the answers to its spend challenge | as the judge | it holds the spend and judges it again next pass; the spend is not settled |
| Dereliction (who entered and armed, before a member is reported or convicted for sitting a dispute out) | each such member's own `DisputeEnter`s and its own `DisputeArmed`s, each kind on its own filter by its key, only those it signed, read past another's authentic updates published under its key (an operator republishing its ledger's chain does so, older builds included) to 2,000; and everyone's, re-sent ones too | 64 events or 16 MB of each kind of the member's own; a few hundred of everyone's | a bound reached under the member's own key is its own doing (an honest member enters once a dispute and arms once a round, and one act is enough): the verdict is reached on what was read. A read a relay did not give, or none connected: no verdict |

**A member's act held only as another's copy** (2026-12-23). A relay may hold a member's `DisputeEnter` or
`DisputeArmed` only as a copy that another seated key published, labelled re-sent (DEP-04: a seated member
fills what a relay lacks). Before a member is reported or convicted for sitting a dispute out, each key the
ledger's chain has seated or been operated by (by x-only key) is therefore read by name for the re-sent
labels of the two acts, 64 events at most, and what the accused signed among them counts as its act. The
keys come from the ledger's own chain, not from its dispute forks, which name nobody.

- A stranger's events under the ledger's tag, whatever their label and number, are in none of these reads.
- Such a read that did not finish, or that comes back full, is no answer: no verdict, and the judge asks
  again. A full read is what a key that heaps events over its own copy leaves.
- The accused's own key is not read this way for itself: its copies hold others' acts, never its own, and
  what it heaps under its own key holds off no verdict on it (ruled 2026-12-22).
- The read of everyone's is best effort. Nothing rests an absence on it, and its bound holds no verdict off.

Vector: `member_fill_read.json` (the reads, and the verdict on a member that acted and on one that did not,
by a judge that holds the ledger and no copy of the act).

Old builds send no `entries` and read no `result`. With one in the quorum a confiscation goes on as before:
where they hold the same arms it is signed, otherwise it waits until the relays have given both the same.

The same holds for a re-arm spend (DEP-06 Phase 4): `lottery_rearm_sign` names the round's arms in `arms`,
all of one closed window, and the voter's cut is that round's in that window. Vector: `arms_exchange.json`
(`answers`, `attaches`).

**One participant** takes custody without a draw: the lottery's primary leaf is
`<participant_xonly> OP_CHECKSIG` (no preimage is revealed; the recovery leaves are unchanged).
A floor of two would hand the veto back to a colluder: one honest armer plus one colluder with a
spent pledge would stall. A sole participant is safe because the recovery quorum still cosigns
the confiscation against the proof.

**No participant**: no confiscation is built. An armer whose pledge fails the cut MAY re-arm with a
fresh one (same commitment); its latest arm counts and moves E. The arm window does not reopen: it is counted from the first
`DisputeEnter`, and the confiscation waits for whichever pass finds a participant. Only an
armer's first four `DisputeArmed` (the arm and three re-arms) count, so no one can keep moving E.
The fold enforces the shape of a re-arm on an armer's fork: it MUST repeat the prior arm's
`commitment_hash`, and it MUST declare replacement collateral. Collateral after collateral, a fresh
pledge, is a valid re-arm; the four-arm bound belongs to the eligibility cut, not to the fold.
Vector: `dispute_rearm.json`.
If every armer has exhausted its arms and none is a participant, the dispute does not confiscate:
custody of the vault falls to its post-expiry tiers (DEP-05 §Lifecycle), as for a quorum that
never disputed.

A participant whose pledge is spent after E, or who otherwise deviates from its declaration when
claiming, is caught at claim time as a `WinnerCollateralDeviation` (below and DEP-06), not here.

### Confiscation fee

Cosigners rebuild the confiscation transaction from public state and sign only an identical one,
so its fee is a rule, not a proposer's choice:

    confiscation_fee = feerate × (163 + 30 × voters + Σ_swept (41 + 30 × voters))   sats

where `voters` is the number of keys in the vault (the quorum members and the operator) and
`feerate` is `reference_feerate_sat_vb` from the governing `QuorumBegin` (DEP-20 §8), or 2 sat/vB
when none is recorded. `120 + 30 × voters` vB bounds the confiscation's size at any tier (one
input, at most two outputs, a witness of at most one signature per voter plus the tier leaf and
control block); 43 vB more pay for the anchor (§"On-Chain State Anchor"). Every output value then follows: the punitive shape pays `vault − fee` to the
lottery output; the respectful shape pays `max(obligations, 330)` to it and `vault − that − fee`
to the operator's P2WPKH, or collapses to the punitive shape if that change is below 294 sats.
The transaction is version 2, nLockTime the tier's CLTV; input 0 the vault and inputs 1.. the
swept migration outputs (DEP-06 §Confiscation obligations), each at nSequence `0xfffffffd` and
each spent through the same tier (a signer returns one signature per input). Output 0 is the
lottery output, then the operator's change (respectful), then the obligation splice-outs, then the
anchor (`OP_RETURN <the fork point's anchor>`, §"On-Chain State Anchor"). With
obligations the lottery value is: punitive, `inputs − fee − Σ splice-outs`; respectful,
`max(obligations + residue, 330)` (the ledger's obligations plus the owed entries not spliced out).
Cosigners MUST refuse a proposal that differs in any byte from the one they build. That
transaction is rung 0 of the confiscation's fee ladder (below).

### Confiscation ladder

A confiscation is signed at `k = 4` fees, so a stuck one can be bumped by replacement (BIP-125)
without signing anything new, as a rotation is (§"Fee ladder"):

    rung i (i = 0 … 3):   fee_i = 2^i × confiscation_fee        Δ_i = fee_i − fee_0

Every rung has rung 0's inputs, nLockTime, nSequences and outputs, the anchor included, except one
output, which pays `Δ_i` less: in the punitive shape output 0, the lottery; in the respectful shape
output 1, the operator's change. The swept inputs and the obligation splice-outs are the same in
every rung, so depositors never pay a higher rung's fee, and the respectful lottery output keeps
`max(obligations + residue, 330)`. Rungs share one vsize, so each pays twice its predecessor's fee
and feerate and is a valid replacement of the one below (the argument of §"Fee ladder", with
`feerate ≥ 1`).

The shape is rung 0's (punitive or respectful, after the collapse to punitive when the change is
below 294 sats). Rung i > 0 exists only while it keeps rung 0's outputs, the output that pays for it
stays at or above its floor (330 sats for the lottery, 294 for the change), and
`1000 × Δ_i ≤ collateral_amount` of the governing `QuorumBegin` (the one that created the confiscated
vault, whose `reference_feerate_sat_vb` sets the fee): the ladder stops at the first rung that fails. The extra fee is the slashed operator's, never the depositors'.

**Which rung confirmed.** Only one can, since all spend the vault. The confiscation is the rung
whose output 0 exists on the chain (unspent, or spent by a later confirmed transaction), and every
later step uses it: the reveal deadline counts from its confirmation, the lottery claim and every
recovery spend spend its output 0 at its value, the recovery voters attest a claim on it, and a
`DisputeAcquire`'s `confiscation_txid`, a `MigrationCredit`'s `confiscation_tx` and proof 11's
`confiscation_tx` name it. None of these is signed before the confiscation confirms (a claim waits
for the reveals, DEP-06 Phase 3–4), so nothing is signed per rung but the confiscation itself.

**Signing.** A recovery voter signs a confiscation only for a dispute it holds (its own
`DisputeEnter`, armed or not: ruling 50; vector `confiscation_unarmed_voter.json`), after the arm window closes, and only as the byte-identical rebuild (above). It counts
the window from the entries it holds, and not as closed before its own entry's window has passed: an
entry's signer chooses its date, so a backdated one would close it early (it may sign two blocks before
the close, for a builder a block or two ahead of it). A builder's own wait does not stand in for this:
one that does not wait had members that had not yet armed sign a lottery without them. The
`confiscation_sign` request carries every rung unsigned as `unsigned_rungs` (hex, rung order; rung 0
is also `unsigned_tx`). A signer rebuilds the ladder and refuses unless every rung is byte for byte
its rung i; it then answers one signature per rung for input 0 as `rung_signatures` (and, with swept
inputs, one list per rung as `rung_sweep_signatures`), besides rung 0's `signature` and
`sweep_signatures`. So every signature a voter gives is on a rung of the rebuild, which is exactly
what answers a challenge of the spend (DEP-06 §Spend challenge).

**Broadcast.** The proposer assembles every rung it has a threshold of signatures for, broadcasts
rung 0, and keeps broadcasting while none has confirmed: rung `min(k − 1, ⌊(tip − h_c) / 6⌋)`, where
`h_c` is the height at which it first broadcast the confiscation; `tip` and `h_c` are both read
from the node's current view of the chain's tip, never a wallet's last sync, whose lag makes a rung
look overdue (signet soak, 2026-11-04: rung 1 went out 24 s after rung 0). Any holder of the assembled rungs
does the same from its own first broadcast (policy, not consensus: no chain fact marks when a
confiscation became possible, since the arm window, the cut and the tier can each be long past when
the proposal is made). A proposer that disappears is replaced by any recovery voter proposing again:
it rebuilds the same ladder.

**When one signature is enough (policy; a race, not a defence).** From `quorum_expiry + 720` one
signature opens the vault of a quorum of up to three members, and from `+ 4032` any vault. A member may
then confiscate alone and leave out those that armed: omission is policy, not a fault (§Arm manifests,
4), so no judge faults it. Members that armed cannot always act sooner. In a quorum of three the
majority is three of four voters, and one silent member withholds it. So at that tier:

- A member that armed builds and signs its confiscation there, over every arm it counts, up to 6 blocks
  before the tier opens, and broadcasts it with the block that opens it.
- It starts at the highest rung whose extra fee over rung 0 is at most a twentieth of what rung 0 pays
  out, since whoever sends a higher rung replaces a lower one. Vector: `confiscation_first_rung.json`.
  The extra comes from the output that pays for rungs (above): the operator's change, or the lottery in
  the punitive shape. Never the depositors.
- It does not replace another kind of spend of the vault, the operator's late rotation first of all. A
  spend it cannot read counts as one.

This takes from the silent member the certainty of winning, not the chance. Two highest rungs pay the
same fee, so the one a miner saw first stands; a lone participant can raise its own with a child
transaction, as its lottery output is its to spend at once; and a vault too small for the highest rung
under the twentieth can be outbid.

Vector: `confiscation_ladder.json` (every rung of punitive, respectful and obligations
confiscations, ladders cut short by the collateral and by the change floor, a respectful shape
collapsed at rung 0, decoys no ladder contains, and the claim of a higher rung).

The lottery claim's fee is `claim_fee_floor` (above), so a participant's declared replacement
collateral always covers it. Its shape is fixed too: version 2, nLockTime 0; input 0 the lottery
output with nSequence `LOTTERY_REVEAL_CSV = 72` when spent through a revealer-subset leaf, else
`0xfffffffd`; input 1 the declared replacement collateral at its declared value, `0xfffffffd`
(absent only for a sole participant that declared none); one output to `target_reserves` of
`lottery + collateral − claim_fee_floor`. The declaration is the claimant's arm for the round whose
lottery output input 0 spends: of its first four arms (every round counted, §Eligibility snapshot),
the latest of that round. An earlier round's pledge is never it, unless that arm declares the same
coin again: a yield freed the earlier pledge and another dispute may hold it, and a claim that spends it
is a `WinnerCollateralDeviation` (regtest 1209, `rearm`: a round-2 claim spent the round-1 pledge,
and another dispute's claim that needed that coin was refused 140 times). Vector
`claim_collateral.json`.

### Claim transaction (multi-input)

The winner's claim TX has two inputs and one output:

- **Input 0**: lottery output (script-path spend through the full-set or a
  revealer-subset leaf — see §"Witness Construction")
- **Input 1**: the disputant's declared replacement collateral UTXO,
  signed natively for whatever script controls it (typically wpkh from
  the disputant's wallet)
- **Output 0**: the new reserves vault at the winner's `target_reserves`
  address, valued at `(input_sum − fee)`

If the winner broadcasts a claim TX whose shape deviates from their
declared commitment — single-input (skipping the replacement), pointing
at a different replacement UTXO, committing a smaller amount than
declared, or adding change outputs that drain replacement value — the
deviation is observable on-chain by comparing the broadcast TX against
the stored `DisputeArmed`. This deviation is a `WinnerCollateralDeviation`
fraud proof: punitive, attributed to the winner's new operator pubkey on
whatever ledger they're operating after takeover. Cross-ledger contagion
applies as for any other punitive proof.

Because Bitcoin script can't gate cross-input requirements atomically,
the constraint is enforced at two edges: cosigner-attested arm-time
verification (refuse to sign confiscation if the declaration is
insufficient) and after-the-fact fraud proof (slash the winner if they
broadcast a non-conforming claim).

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (QuorumBegin, DisputeAcquire, DisputeYield, DisputeArmed fields)
- [DEP-05](DEP-05.md): Quorum membership determines multisig participants
- [DEP-06](DEP-06.md): Dispute lifecycle triggers the lottery
