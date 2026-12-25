# DEP-05: Quorum and Collateral

## Abstract

This document specifies the quorum membership protocol and collateral mechanics. An operator's UTXO is split into reserves (deposit capacity) and collateral (security bond), both held in the same Taproot output controlled by the quorum's keys. If the operator is proven to have cheated, the quorum removes it and its collateral is forfeited.

## Quorum Membership

### Joining

An operator requests another operator to join their quorum. The request includes:

- The member's pubkey
- Fee limits the member imposes (minimum fees the operator must charge)

If the member accepts, the operator appends `QuorumAddMember` (disc 43) to their own ledger, and the member appends `QuorumJoin` (disc 46) to their own ledger. This creates a two-sided auditable record.

The operator a member consents to is the ledger's operator now: the one its `LedgerOpen` names, or, after a succession, the key of its latest `OperatorSeat` (DEP-23 §8). A member asked by any other key MUST refuse, and one whose replica has not reached the `OperatorSeat` MUST follow it before it answers.

The `QuorumJoin` goes on a ledger of the member's own that can take one. When the ledger it was asked through cannot (its quorum is past expiry, or it is vacant), the member records it on another it operates; it names the ledger it used as `member_ledger_id` in its signed response, and the operator records that one in `QuorumAddMember`.

**What a member writes for an asker** (member policy; it changes no validity). Anyone can open a ledger and ask, and a `QuorumJoin` takes a sequence of the member's own ledger and a round of its quorum's cosignatures. A member MUST take the request from the operator it names only (DEP-04 §Who may ask) and MUST bound what it writes:

- When its `QuorumJoin` for that operator and ledger already runs as long as asked, or at most 143 blocks less while at least 144 blocks remain, the member grants the consent on that record: it writes nothing, and answers with the expiry recorded.
- A ledger whose quorum seats the member is otherwise always served.
- For all other ledgers, the member counts the `QuorumJoin`s of the last 144 blocks on its own ledger, leaving out those for ledgers that seat it, and refuses when they are 8 for this operator, 32 in all if no vault of the asking ledger confirmed, or 128 in all. A vault confirmed when an output a `QuorumBegin` of the ledger names is in a block and pays its `reserves_id`. It decides before it stores a ledger it did not hold.

The refusal says to ask again later. Vector: `consent_bounds.json`.

The request is addressed to a ledger the member operates (its `l` tag), since that is where a member looks for requests and where it records its `QuorumJoin`: the `member_ledger_id` recorded for it in the quorum it last sat in, and when that one does not answer (it was closed, or lost), another ledger the operator holds or sees advertised as that member's. It is never the ledger the member is asked into. A request MAY also name the member's key (`p` tag). A member named in a request for a ledger it does not operate SHOULD answer with an error instead of silence, so the operator can ask elsewhere without waiting out its timeout; who operates a ledger is public, so the answer tells a stranger nothing. A request that neither names the member nor a ledger it operates is somebody else's and gets no answer.

Anyone can answer a request, whose id is public. The operator takes a consent that carries the member's consent signature, whoever sends it, and takes an error for the member's only when the member's key signed the response, or a key the response carries the member's delegation for ([dep-04](DEP-04.md) §Delegated responders, with the ledger asked at as `d`). Any other answer is dropped as if it never came: it neither ends the wait nor speaks for the member. Told that the member does not operate the ledger, or after no answer, the operator SHOULD ask at another of its ledgers; any other error is the member's refusal, whichever ledger it is asked at.

An operator asking several members at once need not wait for the rest once its quorum is filled. A consent that arrives after it stopped waiting MUST NOT be recorded in part: either its `QuorumAddMember` is on the ledger before the operator fixes the set it seats, or it is never recorded. The member's own `QuorumJoin` stands either way, as for any member not seated.

`QuorumAddMember` **stages** the key, as a member or as a standby (`role`, DEP-23 §2): they are appended to a pending list (`next_quorum_members` in the state model) and gain no voting power yet. A subsequent `QuorumBegin` promotes all staged members to active in a single atomic step (see below). This lets an operator add several members across separate ledger updates and activate them together.

To serve as a quorum member, an operator must have at least `min_member_collateral` collateral at stake on their own ledger(s). This ensures quorum members have skin in the game — misbehavior as a quorum member (e.g., co-signing a non-conforming update) can result in slashing on their own ledger. The value is the operator's, read from the chain and not from an advertisement.

### Member Terms

When joining, each member specifies:

- **min_fee_bps**: minimum annualized fee rate (basis points) the operator must charge
- **min_fee_fixed**: minimum annualized fixed fee (msats/year)
- **max_fee_period**: maximum fee collection period (blocks)
- **membership_until**: block height until which the member commits to serving

The operator cannot open deposits with fees below the strictest member's minimums. This protects members from inheriting unprofitable obligations after a succession.

- **max_descriptor_bytes**: maximum serialized descriptor size (bytes) the member will accept on deposits they may inherit after a succession (DEP-23 §8)

Members also specify timing parameters that govern protocol obligations (see DEP-11):

- **dispute_response_blocks**: blocks a member has to enter a proof it can see (DEP-23 §5), and a vault key to sign a final record's move (DEP-23 §4)
- **service_response_blocks**: blocks before an unprocessed signed request becomes provable censorship (the largest a seated member declared governs; 72 when no member declared one)
- **max_transfer_timeout_blocks**: maximum `timeout_height` distance for `TransferLock`
- **inactivity_blocks**: blocks without a co-signed update before the quorum may remove the operator as inactive (DEP-23 §5)
- **cosign_response_blocks**: blocks to co-sign or refuse a visible proposal (DEP-19 §9)
- **exit_cutoff_margin_blocks**: latest a rotation's exit cutoff may sit before its block (DEP-20 §3)
- **dormancy_blocks**, **dormancy_amount_msats**, **dormancy_notice_blocks**: dormancy bucket parameters (DEP-20 §8)

The strictest (smallest) values across all members apply to the quorum. The operator cannot open deposits with descriptors exceeding the quorum's `max_descriptor_bytes` limit.

Members also specify compensation terms — the operator commits to pay each member a share of collected fees (see DEP-07) in exchange for co-signing:

- **compensation_bps**: basis points of collected fees that flow to this member (default 300 = 3%). With Q=7 members at the default, ~21% of fee revenue is distributed to cosigners.
- **compensation_deposit_id**: deposit on the operator's ledger where the member's share lands. The deposit MUST exist when `QuorumAddMember` is appended.
- **compensation_frequency_blocks**: cadence at which accrued compensation is paid out (default 2016 ≈ 2 weeks, mirroring the default fee-collection cycle).

These fields are per-member, not reduced to a quorum-wide minimum — different members can negotiate different rates. Omitting them means the member waived compensation.

### QuorumBegin (disc 12)

`QuorumBegin` does two things atomically:

1. **Promotes the staged membership.** The pending set (`next_quorum_members`, populated by `QuorumAddMember`) **replaces** the active set wholesale, members and standbys each by their staged `role`. Anything not in the staged set at `QuorumBegin` time is dropped. This means refreshing an existing quorum requires re-staging every member the operator wants to keep by issuing a fresh `QuorumAddMember` for each before the new `QuorumBegin`.
2. **Rotates the on-chain multisig.** The operator spends the old reserves UTXO into a new Taproot output whose script holds the keys of the new members and standbys (DEP-23 §3; the transaction is DEP-03's).

After `QuorumBegin`, every subsequent update MUST carry the cosignatures of §Cosignature Threshold: a strict majority of the members (`floor(Q/2) + 1`), and for a record of DEP-23 §4 the signatures of the vault's keys. The strict-majority rule prevents the operator from maintaining parallel chains — a majority of cosigners will have seen and validated the canonical chain before signing any new update. `QuorumBegin` also records the `quorum_expiry` (shortest membership duration), `collateral_amount_msats`, and a parallel `quorum_member_ledger_ids` array pairing each key, the members and then the standbys, with its own ledger_id (sourced from the corresponding `QuorumAddMember.member_ledger_id`). The pairing lets fraud-proof verifiers and other consumers tie a cosigner's `member_ledger_hash` (carried in the cosignatures field) back to a specific on-chain ledger without re-walking the operator's `QuorumAddMember` history.

**The first `QuorumBegin` (applied from `PreQuorum`) itself MUST carry signatures from `T` of the keys it seats**, members and standbys alike (`T = floor(N/2) + 1`, `N = len(next_quorum_members)` at apply time; DEP-23 §4). Without this rule the operator could unilaterally transition the ledger to Active with a fabricated member list or a reserves outpoint that doesn't exist on-chain — there is no active quorum yet to refuse a bad update, and post-transition the operator is trusted only because the active quorum attested the rotation. Validators MUST reject a first `QuorumBegin` that lacks them, and cosigners MUST verify the reserves UTXO exists, is unspent, pays the script of the `reserves_id` the `QuorumBegin` names, carries the declared value, and has a network-dependent minimum number of confirmations before signing (see DEP-03 §QuorumBegin for thresholds). The operator cannot issue a `QuorumBegin` against an empty staged set — it must have first issued one or more `QuorumAddMember` operations.

**The vault is the declared quorum's.** For every `QuorumBegin`, rotating or not, a cosigner MUST build the vault script itself, from the `QuorumBegin`'s `quorum_members`, `quorum_standbys` and `ledger_hash` (DEP-23 §3), and refuse unless `reserves_id` is that script's address. An address says nothing about who can spend it: one that is the operator's own key passes every check of existence and value. A member MUST refuse to sign the rungs of a rotation (DEP-03 §Rotation ordering) on the same ground. What a cosigner's chain view cannot tell it (a transaction it does not know, an output's script) refuses for now, with a retryable reason; it never skips the check. These are checks made when asked to sign. A replica replaying a recorded chain does not repeat them.

**Shape policy.** Validators reject any `QuorumBegin` that does not seat one of the shapes of DEP-23 §2: 3 members and 2 standbys, 5 and 4, or 7 and 4 (the operator is not counted and holds no key). The member count `Q` is odd so that update thresholds have a clean majority, ≥3 for redundancy, and ≤7 until production reliability data justifies going higher.

### Removing Members

`QuorumRemoveMember` (disc 44) takes effect **immediately** on the ledger — the named member is dropped from both the active set and the pending set on apply. No subsequent `QuorumBegin` is required for the member to lose its cosigning rights. However, the on-chain vault still holds the removed member's key until the next `QuorumBegin` rotates it: the key still counts toward the vault's `T` for records and moves, while update cosignatures use the shrunken set — operators follow a `QuorumRemoveMember` with a `QuorumBegin` to close the window. The quorum itself removes a convicted key by a `QuorumRemoval` (DEP-23 §5).

Unlike `QuorumAddMember` (staged) the remove is immediate because the point of removing a member is usually that they have misbehaved or gone silent; making the operator wait until the next rotation to strip voting rights would let a captured member keep vetoing updates in the meantime.

## Collateral

Collateral is a portion of the operator's own UTXO, held in the same Taproot output as reserves. The quorum's keys control both reserves and collateral. If the operator is proven to have cheated, the quorum's removal forfeits the collateral directly (DEP-23 §6) — no cross-ledger coordination required.

### Structure

The operator's UTXO is split into two portions:

    UTXO = reserves + collateral

- **Reserves**: the deposit capacity — wallets can deposit up to this amount
- **Collateral**: the security bond — cannot be used for deposits, at risk of slashing

Both live in the same Taproot output, controlled by the same quorum's keys (DEP-23 §3). Both `reserves_amount_msats` and `collateral_amount_msats` are declared in `LedgerOpen` and `QuorumBegin`. Co-signers MUST verify that `reserves_amount_msats + collateral_amount_msats` equals the on-chain UTXO value (in msats). `QuorumBegin` may update either value (e.g., to adjust the ratio), subject to quorum member agreement via co-signature.

### Collateral floor


Collateral is a floor on the vault's split, not a cap on credits. Each member MAY require a
minimum collateral share in its `QuorumAddMember` (`min_collateral_bps`, DEP-02 type 314); the
quorum's floor is

    c_min_bps = max(2000, min_collateral_bps of every member the QuorumBegin promotes)

and every `QuorumBegin` MUST satisfy `collateral_amount × 10000 ≥ c_min_bps × (reserves_amount +
collateral_amount)`. The spec-wide lower bound of 2000 bps (20%, so the deposits' share R ≤ 0.8)
follows the collateral-ratio analysis (cl-deposits docs/TRUST-MODEL.md §2h), beyond which the
collusion tolerance falls below a quarter of operators in every seating; quorums attested under
DEP-21 might later justify a lower bound. A cosigned `QuorumBegin` below the floor is
`NonConforming` (DEP-19 §5).

### Slashing

When the operator is proven non-conforming (see DEP-06), the quorum removes it (DEP-23 §5) and its stake is forfeited. The next vault holds what the ledger owes; the stake, everything beyond that, first credits the payments proven uncredited and is then split equally among the vault's keys that are not convicted (DEP-23 §6). The collateral portion is the operator's real loss — deposits are owed back to depositors, and reserves not covering obligations are the operator's own funds (an operator may hold deposits on their own ledger, so excess reserves are not a dependable penalty). Every key that is not convicted has an equal share, so every honest key is incentivized to act on a proof; a convicted key has none. The member that operates the ledger next is drawn by a later block (DEP-23 §8), brings its own collateral, and gains only the job. An operator removed without a proof (inactive, expired, resigned) loses the ledger and gets its stake back.

If the operator misbehaves as a **quorum member** on another operator's ledger (e.g., co-signs a non-conforming update), the proof is ground for removing it wherever its key sits: as operator of its own ledgers, where its stake is forfeited, and as member or standby of any vault (DEP-23 §5).

### Multi-Ledger Operators

Operators SHOULD run multiple ledgers (recommended: 3-5) with **independent quorums** per ledger. This provides:

1. **Contagion**: misbehaviour proven on one ledger is punishable on every other ledger the operator runs whose quorum holds an honest majority (DEP-19 §5–6), so the operator's total collateral is at stake, not one ledger's. How much this bounds a coalition depends on quorum composition, not on the count of ledgers alone (see §Security Model).
2. **Capital efficiency**: the same total UTXO is split across ledgers, each with independent security.

The UTXO is split evenly: each ledger gets UTXO/L in reserves and UTXO/L in collateral (for L ledgers).

## Obligation Limits

A ledger's total obligations — the sum of every deposit's `balance` — must not exceed the reserves amount (`reserves_amount_msats`, from LedgerOpen and then each QuorumBegin). Collateral is not a cap on obligations.

The rule is judged on the state an operation leaves, at three points:

- **A credit.** After an `OnchainCredit` or an `InvoiceCredit` (alone or in a `Batch`, each inner credit against the state the ones before it left), obligations must not exceed reserves. The two are held to the same rule: how the value arrived changes nothing. While a `DormancyAccept` is outstanding (DEP-20 §8.3) its `accepted_total_msats` is held back too: a credit of `amount` is valid only if obligations + `amount` + `accepted_total_msats` ≤ reserves.
- **A QuorumBegin.** It sets the reserves; its `amount` must be at least the obligations it leaves (after its exits, spin-outs and migration are debited).
- **A promise.** An operator does not make a funding offer or an invoice it could not credit (DEP-10 §Obligation Limits).

A ledger that has begun a quorum is always held to the rule, whatever reserves it declared: one whose QuorumBegin declared none can owe nothing. Whether the rule binds a ledger *before* its first QuorumBegin that declared no reserves at LedgerOpen is **not yet decided** (such a ledger has no vault, no bond and no cosigner; cl-deposits does not hold it to the rule, the reference's conformance check does).

A credit or a QuorumBegin that breaks the rule is refused by every cosigner and, once committed, is a `NonConformingUpdate` (DEP-06). No other operation is judged by this rule: the rest move value inside the ledger or take it out and never raise obligations. That includes a `TransferComplete` (ruled 2026-12-16): it pays the recipient out of what the payer had locked, so it completes on a ledger that is over its reserves as on any other. (It was judged on the state it leaves, which refused it only on a ledger already over: the recipient had shown its preimage, and the lock timed out back to the payer.) A `MigrationCredit` is not judged by it either: its accept reserved the room when it was cosigned, the credit is owed (DEP-20 §8.3 *Proof*), and the migration output it records backs it until the next rotation splices it into the vault.

Test vector: [`vectors/reserve_rules.json`](vectors/reserve_rules.json) (credits and QuorumBegins at and one msat past the edge, in and out of a `Batch`; a transfer completed, and credits refused, on a ledger over its reserves; and what an operator may promise).

### Balance Accounting Model

Each deposit has two fields:

- **`balance`**: the total obligation the operator owes for this deposit (msats). This is the authoritative figure counted toward the ledger's obligations.
- **`locked_balance`**: a subset of `balance` that is currently earmarked for in-flight operations (pending transfers, invoice locks). It is not a separate bucket of funds and is not additive with `balance`.

Per-deposit spendable funds are `available_balance = balance - locked_balance`. Locking funds for an in-flight operation does not change the deposit's `balance` or the ledger's total obligation — the funds were already counted. Only settlement (credit/debit/fulfill) changes `balance`.

### Security Model

The vault's keys are the quorum's, without the operator (DEP-23 §3). This is what makes removal possible, and it means `T` of those keys custody the operator's entire vault. The arithmetic below bounds what a coalition gains from *ledgers it operates*; it does not bound theft of honest operators' vaults by a coalition holding `T` keys of a vault, nor the case where the signing keys hold no slashable collateral. Those are bounded by quorum composition (DEP-23 §12) rather than by collateral. The simulation results assume wallets deposit only on honest operators and that colluding operators expose every key.

Consider an operator with UTXO = U, reserves fraction R, collateral fraction C = 1-R:

- **Per ledger**: reserves = U×R/L, collateral = U×C/L (for L ledgers)
- **Attack gain**: at most U×R/L per compromised ledger (stolen deposits)
- **Attack cost**: U×C/L per ledger where quorum retains honest majority (collateral slashed)

With R=40%, C=60%, L=5: each compromised ledger yields 0.08U in stolen deposits, but each slashed ledger costs the attacker 0.12U. The attacker must compromise more ledgers than they lose — which requires controlling majority of most quorums simultaneously.

Simulation results (N=50 operators, Q=5, 500 trials, sybil-optimal attacker):

| Reserves | Collateral | L | Max safe sybil% |
|:---:|:---:|:---:|:---:|
| 50% | 50% | 1 | 29% |
| 50% | 50% | 3 | 35% |
| 50% | 50% | 5 | 39% |
| 40% | 60% | 5 | 49% |
| 33% | 67% | 3 | 49% |

See PROPOSAL.md for full simulation methodology and parameter sweep.

## Co-Signer Obligations

Quorum members must maintain a full state replica of any ledger they co-sign for. Before co-signing an update, the member MUST verify:

1. **Chain continuity**: the update's `previous_hash` matches the member's last validated `chain_hash`
2. **State validity**: the operation can be applied to the member's local state replica without error (deposit exists, sufficient balance, valid fees, etc.)
3. **Obligation limits**: the running total of obligations does not exceed reserves. This is the only limit on credits: collateral is not a cap on obligations
4. **Collateral preservation**: operations do not reduce the collateral portion below `collateral_amount_msats`; reserves fall only through rotation exits that reduce obligations equally (DEP-20 §3)
5. **Collateral floor** (for a `QuorumBegin`): `collateral_amount × 10000 ≥ c_min_bps × (reserves_amount + collateral_amount)`, below
6. **An operator to sign for**: the ledger is not vacant, the update is its operator's, and it leaves
   no removal the member signed (below)

**No operator to sign for.** A member MUST refuse to co-sign an update of a ledger:

- **while the ledger is vacant**: a `QuorumRemoval` with a `vacate_reason` is recorded and no `OperatorSeat` follows it. A vacant ledger takes only `QuorumRemoval` and `OperatorSeat` (DEP-23 §5, §7);
- **from any key but its operator**: the key its `LedgerOpen` names or, after a succession, the key of its latest `OperatorSeat` (DEP-23 §8). A removed operator's updates extend nothing;
- **that leaves a removal the member signed**: a key that signed a `QuorumRemoval` MUST NOT cosign an update of that ledger that does not extend it, until another authorised move of the vault has reached `final_depth` (DEP-23 §4);
- **while it holds a valid proof against the ledger's operator**: it signs the removal, and nothing of the operator's until the removal's move confirms (DEP-23 §4);
- **past `quorum_expiry`**, when the update moves value (§Cosignature Threshold).

An expiry freezes nothing else: the operator's re-establishment (`QuorumBegin`, §Cosignature Threshold) is exactly the record the vault's keys must still be able to sign.


If any check fails, the member MUST refuse to co-sign. The chain continuity check (1) is the primary defense against parallel chains — if the operator has published a non-conforming update that the member rejected, subsequent updates will have a different `previous_hash` and the member will refuse.

### Operation expiry window

A `QuorumBegin` MAY carry `max_op_expiry_blocks` (DEP-02 TLV 375, odd, optional): the quorum's
window for the `expiry` of the depositor-signed operations it cosigns (DEP-17 §nonce and expiry).
The operator records it when it forms or rotates a quorum; it governs until the next
`QuorumBegin`. The suggested default is 1008 blocks.

- **Within the window a member MUST cosign.** An operation whose `expiry` is at most the carrying
  update's `block_height` plus `max_op_expiry_blocks` is no ground for refusal: a member cosigns
  it if it passes every other check above, and an operator accepts the request that carries it. A
  `CosignRefusal` that cites the window for such an operation is an unfounded refusal (DEP-19 §9).
- **Past the window a member MAY refuse.** It is not obliged to cosign, and the operator is not
  obliged to accept the request. If the quorum cosigns such an operation anyway, it folds and
  conforms like any other.
- **No conformance rule reads the window.** The fold and every conformance check accept any
  `expiry`; only DEP-17's two rules judge it (an `expiry` below the update's `block_height`, and
  nonce uniqueness). A quorum whose `QuorumBegin` carries no window, every quorum seated before
  this field existed included, obliges its members to cosign whatever `expiry` an otherwise valid
  operation carries, as before.

A wallet signs an `expiry` within the window of the quorum it is addressing; its default is its
chain tip (DEP-04 §"The height a wallet goes by") plus 144 blocks, capped at that window. The height is the one DEP-17's expiry rule
reads: the carrying update's `block_height`, which DEP-02 §Block height and hash bounds to the
operator's tip. Vector: `cosign_expiry_window.json` (the decision); the TLV encoding is in
`quorum_begin_expiry_window.json`.

(Signet soak, 2026-12-08: the reference clients signed `expiry = u32::MAX` on every operation, so
no accepted nonce ever expired. One deposit on ref4 held 68,672 of them, and the operator's
cost per operation grew with that set until its nodes used two to five cores at constant
traffic.)

### Cosignature Threshold

Every update requires cosignatures from `floor(Q/2) + 1` distinct members, `Q` being the number of members; standbys do not cosign updates. This ensures a majority of the members has validated every update. Each cosigner verifies chain continuity from its own tip, and its copy holds one update at a sequence, so the operator cannot obtain a majority for updates that follow two different updates at one sequence: a member of both majorities would have cosigned on top of both, which convicts it (DEP-06 §What a signature covers). Two drafts at one sequence that follow the same update can each gather a majority (§Cosign Rounds), so a version's own cosignatures settle nothing between them; an update that follows one does (DEP-06 §Acting on a proof, *Two updates at one sequence*).

The records of DEP-23 §4 (`QuorumBegin`, `QuorumRemoval`, `OperatorSeat`) need instead the signatures of `T` distinct keys of the ledger's vault, members and standbys alike, and `T + 1` when a `QuorumBegin` seats a key the vault does not have.

Past `quorum_expiry`, value-moving operations are not cosigned. `QuorumAddMember`, `QuorumRemoveMember` and the records of DEP-23 §4 can still be signed, at the numbers above: no threshold changes with the height.

**A rotation past expiry is allowed, never owed** (ruled 2026-11-14: "we can allow it, but we can't require members to sign"). An operator that missed its deadline MAY re-establish: a `QuorumBegin` past `quorum_expiry` is valid as any other, and once recorded it answers the expiry (DEP-23 §5, check 4). Until then the quorum may remove the operator as expired, and of two final records for one vault the one whose move confirms is the ledger's (DEP-23 §4). Expiry released the members from their commitment, so none is obliged to take part:

- A key MAY sign the rotation's `QuorumAddMember`s and its `QuorumBegin`, and consent to a seat in the new quorum (DEP-11), exactly as it would before expiry. It MAY equally refuse any of them, by its own policy.
- A refusal is never a fault. No proof is grounded on it, and it is not silence that counts against the key in any liveness or penalty sense. Its only consequence is DEP-11's: a member whose consent has not arrived is not seated. Once the `QuorumBegin` is final, signing its rungs is owed as for any record (DEP-23 §4, duty to sign).
- The new quorum is validated as any `QuorumBegin` is (its shape, its signatures, each seated key's `QuorumAddMember`, the expiry bound). It is the set of keys that consented; nothing requires one of the expired quorum to appear in it.

An implementation SHOULD sign a post-expiry rotation by default when it would have signed the same rotation before expiry, and let its operator turn that off: re-establishment rescues an honest operator whose rotation was held up by others.


### Cosign Rounds

A cosignature signs `cosign_data || member_ledger_hash` (DEP-02 §Co-signing). It is bound to that
update and to nothing about when it arrived. A cosignature that reaches the operator after it stopped
waiting is still valid for that `cosign_data`.

- **Keep late cosignatures.** An operator MUST NOT discard a cosignature only because it arrived late.
  It keeps every cosignature that verifies over a `cosign_data` it requested, one per member. A retry
  of the same update (identical `cosign_data`) starts from those, and asks the members only for the
  rest. Once the operator signs a different update at that sequence, the kept cosignatures are dead.
  It never attaches them to other bytes, and it may drop them.
- **Only the quorum's.** An operator MUST ignore a cosignature by a key outside the set the update is
  judged against (the members; for a record of DEP-23 §4 the vault's keys; for a first `QuorumBegin` the keys it seats), valid or not:
  anyone can answer a request on the relays, and an update carrying such a signature is refused.
- **`cosign_response_seconds`** (advisory, default 30): the time a member has to answer a cosign
  request, and so the least an operator waits before calling a round short. A member SHOULD answer
  within it, and SHOULD answer cosign requests ahead of other relay traffic. Wall-clock time is not on
  chain, so a late answer is not provable and is not a fault. The provable obligations stay
  block-based (`service_response_blocks`, DEP-11).

Without this rule a member that answers in 12 s, behind a burst of relay traffic, is never counted
against a 10 s deadline. Each retry is a new request, which arrives as late as the one before it.

- **Catching up to answer.** A cosign request for sequence `s` is not authenticated until the member
  has checked the update it carries, and anyone can publish one. A member whose replica is at `h` MAY
  fetch the missing updates from the relays before answering, but only when `1 <= s - 1 - h <= 4`, no
  fetch of that ledger is already running, and at least 2 s have passed since the last one it started
  for that ledger. Otherwise it answers from its replica as it stands (a refusal, if it is behind),
  and leaves a wider gap to its ordinary resync. It MUST NOT wait for its own chain tip to reach the
  request's `block_height` when that height is more than 6 blocks above it (DEP-02 §Co-signing). Vector:
  `catchup_gate.json`. The same holds for a consent request (§Joining): anyone can name any ledger
  in one, so a member reads the relays for a ledger on that account at most once in 10 s, and
  otherwise answers that the request may be retried.

Without that bound every request ahead of a member was a relay fetch on the member's one cosign lane,
whoever sent it (red team, 2026-12: deposits-rust fetched on every such request, and cl-deposits
fetched any gap and waited up to 10 s for a far-future `block_height` first).

### Conformance

Co-signing without state validation is non-conforming — a member who co-signs an update that violates obligation limits is complicit in the violation, is provable as such (DEP-06 `NonConformingCosignature`), and is removed wherever its key sits (DEP-23 §5).

### Membership Duration

Quorum membership duration is limited by `quorum_expiry` — the shortest member's `membership_until`. Before this block, the operator should refresh the quorum via a new `QuorumBegin`. Missing the deadline is **not** fatal: a rotation past expiry is allowed (§Cosignature Threshold). But from `quorum_expiry` on the quorum may remove the operator as expired (DEP-23 §5).

**Quorum expiry.** A `QuorumBegin`'s `quorum_expiry` MUST NOT exceed the shortest `membership_until` among the members it seats, as recorded in their `QuorumAddMember`s. Members that declared no `membership_until` impose no bound. The operator may shorten a member's commitment, never extend it. A `QuorumBegin` past the bound is non-conforming (`quorum_expiry_exceeds_commitment`), and every validator refuses it. An operator proposes `min(current_block + its own window, that bound)`. Its window is local policy; the suggested default is 4320 blocks. Vector: `quorum_expiry.json`. (Signet soak, 2026-10-24: the reference operator proposed `current_block + 4320` regardless of the members' commitments, so every rotation was refused and its ledgers ran into expiry. cl-deposits proposed the bound but did not check it as a validator.)

**Born expired.** A `QuorumBegin` whose `quorum_expiry` is at or below its own `block_height` is non-conforming (`quorum_expiry_not_after_block`), and every validator refuses it: the quorum it seats would be past expiry from its first update, so the rotation buys nothing and spends the vault's fee. An operator whose members' commitments are at or below the current block collects fresh consents (new `QuorumAddMember`s with a later `membership_until`) before it rotates. Vector: `quorum_expiry.json` (cases `born_expired`, `expiry_at_block`). (Signet soak, 2026-10-28: a reference operator rotated at height 9341 to `quorum_expiry` 7181 from members' stale commitments, and immediately tried again.)

### Lifecycle

| Event | Block | What holds |
|---|---|---|
| begin | the `QuorumBegin`'s block | the record is signed by `T` of the keys it seats (a first `QuorumBegin`) or of the vault it spends (DEP-23 §4) |
| active | `< quorum_expiry` | the members cosign every update at their majority; the operator is expected to rotate |
| expiry | `quorum_expiry` | value-moving updates are no longer cosigned; the operator MAY still rotate (§Cosignature Threshold); the quorum MAY remove it as expired (DEP-23 §5, reason 3) |
| inactivity | last cosigned update `+ inactivity_blocks` | the quorum MAY remove the operator as inactive (DEP-23 §5, reason 2) |
| removal | the removal's move confirms | the ledger is vacant; a later block draws the member that operates it next (DEP-23 §7–8) |

Nothing else changes with the height. The vault has one script and no timelock (DEP-23 §3), and every record needs the same signatures before and after `quorum_expiry`. A `QuorumBegin` spends the vault into a new one and records a fresh `quorum_expiry`.

### Removal

The quorum removes an operator by a `QuorumRemoval` (DEP-23 §5–6): one proven non-conforming (see DEP-06), one that stopped operating, and one whose quorum expired. With a proof the operator's stake is forfeited and split among the keys that are not convicted; without one it returns to the operator. The deposits stay in the vault, and the obligations pass to the member the draw seats (DEP-23 §8), which brings its own collateral. Forfeiture is the primary economic deterrent against operator misbehavior.


## Related DEPs

- [DEP-02](DEP-02.md): Wire format (QuorumAddMember, QuorumRemoveMember, QuorumJoin, QuorumBegin fields)
- [DEP-03](DEP-03.md): On-chain transactions (reserves rotation, collateral in UTXO)
- [DEP-06](DEP-06.md): Fraud proofs
- [DEP-07](DEP-07.md): Fee schedules (fee limits negotiated by quorum members)
- [DEP-10](DEP-10.md): Payment channels (obligation limits enforced at offer/invoice creation)
- [DEP-11](DEP-11.md): Time obligations (quorum rotation)
- [DEP-12](DEP-12.md): Certified delivery (service_response_blocks enforcement)
- [DEP-23](DEP-23.md): The vault, its records and moves, removal and succession
