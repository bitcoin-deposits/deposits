# DEP-03: On-Chain Transactions

## Abstract

This document specifies the on-chain transactions of Bitcoin Deposits: the reserves UTXO, the rotation transaction that moves it to the next quorum's vault, its fee ladder, the order in which a rotation is recorded and signed, and the anchor every spend of a vault carries. The vault's script, and the move that removes a key or an operator, are DEP-23's.

## Reserves UTXO

A ledger's funds are held in a single UTXO, the **vault**, containing both reserves and collateral. The reserves portion (deposit capacity) must be greater than or equal to the ledger's total obligations. The collateral portion is the operator's security bond.

## The vault

The vault is a Taproot output with an unspendable internal key and one signing leaf: `T` of the `N` keys of the quorum's members and standbys, with no timelock. The operator holds none of them. The script, its witness and the commitment leaf are DEP-23 §3.

Every authorised spend of a vault is a **move** built from one record on the vault's ledger (DEP-23 §4): a rotation, recorded by a `QuorumBegin` and specified here, or a removal, recorded by a `QuorumRemoval` (DEP-23 §§5 to 6). The transaction shape, fee ladder, ordering and anchor below are shared by both; DEP-23 §6 gives what a removal's move pays.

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
- **quorum_members**, **quorum_standbys**: the pubkeys of the new quorum's members and standbys (DEP-23 §2); together they are the new vault's keys. MUST match the set of members staged via prior `QuorumAddMember` operations (and not since removed by `QuorumRemoveMember`) — `QuorumBegin` promotes exactly that staged set to the new active quorum (see DEP-05 §QuorumBegin).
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

- version 2; nLockTime 0;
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
which is spent through the same leaf as input 0: each signing key returns a signature
for each such input (`rotation_sign`: `signature` for input 0, `splice_signature` for input 1).

where `voters` counts the keys of the vault being spent (members and standbys), the sum runs over
every output including the new vault and the anchor (each exit output already bears its own
share, DEP-20 §3; the anchor's is `9 + 34 = 43` vB: 8 value, 1 length, 34 script), and `feerate` is
the rung's feerate (§"Fee ladder"), from `reference_feerate_sat_vb` in the `QuorumBegin` governing the
spent vault, or 2 sat/vB when none is recorded. The new vault is valued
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

A rotation that pays a migration output (DEP-20 §8.3) has one rung: receivers name that output by the rotation's `new_outpoint_txid`, which must not depend on which rung confirms.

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
and a fall back to rung 0's recorded amounts rebuilds the next move of a bumped vault `1000 × Δ_i`
msats off, so the judge challenges an authorised spend.

Every move of a vault is built from the rung that made it. With `Δ` the extra fee of the rung that
confirmed (`0` for rung 0), the vault holds `(reserves_amount + collateral_amount) / 1000 − Δ` sats,
and that is the value its next move spends and signs for: the next rotation's `old vault`, and the
`V` of a removal (DEP-23 §6). The reserves are the record's. The collateral is the record's less
`1000 × Δ`: the next record's `collateral_amount` states it again, exactly, so a vault's books are
off by a rung's fee only between a higher rung's confirmation and the next record.

A ledger's reader that sees no chain cannot tell which rung confirmed, and a record does not name
the outpoint it spends. It does not need to: the extra fees are fixed by the ledger and the
record. With each vault the fold keeps the **rung fees** of the move that made it, `Δ_0 = 0, Δ_1, …`,
one per rung the record names:

- a rotating `QuorumBegin`: `Δ_i = (2^i − 1) × fee_0`, `fee_0 = m × rotation_vsize` over the outputs
  the rotation pays (the new vault, the due exits and spin-outs in recorded order, the anchor) and
  its splice term, all read from the ledger as it stood before the record. The splice term is the
  vault's own script's for a credited migration output (DEP-20 §8.3) and a key's otherwise;
- a `QuorumRemoval` with the operator in place: `Δ_i = fee_i − fee_0` of its own move (DEP-23 §6);
- any other record that makes a vault (a first `QuorumBegin`, a removal whose stake outputs bear
  the fee, a removal with one rung): `Δ_0 = 0` alone.

A rule that needs the vault's value without a chain reads it as the books less one of these (DEP-23
§6 says which). A node with a chain reads the rung there, and refuses to build on a vault whose
value is the books less none of them.

### Reference feerate

A rotating `QuorumBegin` records `reference_feerate_sat_vb` (DEP-02 type 292); it governs the next
move of the vault it creates, and the dormancy floor (DEP-20 §8). With
`h` the `QuorumBegin`'s `block_height`, cosigners compute

    block_feerate(b) = floor(4 × Σ fee / Σ weight) over b's non-coinbase transactions, 0 if none
                       (Bitcoin Core's getblockstats `avgfeerate`)
    m = floor((s₃ + s₄) / 2), s₁ ≤ … ≤ s₆ the block_feerates of the blocks at heights h−6 … h−1

and MUST refuse a recorded feerate outside `[max(1, floor(m / 2)), max(2, 2 × m)]`. Every input is
block data, so every cosigner computes the same bounds. A `QuorumBegin` that records none governs
at 2 sat/vB.

### Rotation ordering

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
   1000` sats to `reserves_id`. With a splice-in at the operator's own key the request also carries
   the operator's witness for input 1 of every rung as `splice_witnesses`, which the cosigner MUST
   verify before it signs (DEP-20 §4). A ledger's first `QuorumBegin`, which has no vault before it, keeps the on-chain check.
3. Once the `QuorumBegin` is final (operator-signed, cosigned to its requirement, published), the
   operator gathers signatures on every rung from the keys of the spent vault (DEP-23 §4):
   a `rotation_sign` request carrying `quorum_begin` (the final update, base64), `unsigned_rungs`
   (hex, rung order). A key signs only for a final `QuorumBegin` that extends its
   replica as it stood before it, whose rungs are the ladder it rebuilds from that replica at the
   `QuorumBegin`'s signed height; it MUST NOT sign a vault spend that no final record names. It answers `signatures` (one per
   rung, hex) and, with a vault-script splice-in, `splice_signatures` (one per rung for input 1).
4. The operator assembles every rung, broadcasts rung 0, and publishes each rung as a **Rotation
   Transaction** event (Kind 9107, DEP-04: `{ledger_id, sequence, rung, tx}`), so any member or
   watcher can broadcast it. Every holder of the rungs (the operator, the cosigners, any watcher) MUST
   keep broadcasting while no rung has confirmed. It broadcasts rung 0 first, whatever the age of the
   record. It broadcasts rung `i + 1`, a BIP-125 replacement of rung `i`, only once rung `i` has been
   broadcast (by itself, or by another holder: its own mempool shows it) and 6 blocks have been mined
   since the holder first broadcast or saw it, with no rung confirmed. Until then it keeps
   broadcasting the highest rung broadcast so far. The clock is each rung's own and never the
   record's: a move whose signatures came late, or whose holders were down when it was recorded,
   starts at rung 0 and pays rung 0's fee. A holder that does not know whether a rung was broadcast
   (it restarted, say) takes it as not broadcast, and begins from the highest rung its mempool shows,
   or from rung 0. Holders that see the same mempool move up together; one that lags broadcasts a
   lower rung, which the network refuses as a replacement and which costs nothing (policy, not
   consensus).
5. If the old vault is spent by any other transaction, that spend is an `UnauthorizedVaultSpend`
   (DEP-06).

Signing after recording is what makes a challenge answerable (DEP-06 §Spend challenge): an honest
signer of any rung holds the `QuorumBegin` that names it. The order trades liveness for that: a
`QuorumBegin` whose rungs the spent vault's keys then refuse to sign records a rotation that never
happens. A key that refuses is provable (`VaultSignatureRefusal`, DEP-23 §10).

A vault watch authorises a spend that answers its anchor (DEP-06 §Spend challenge): the judgement
waits for the spend to be 3 blocks deep (DEP-06).

### On-Chain State Anchor

Every authorised spend of a vault carries, as its last output, a zero-value anchor:

    OP_RETURN <H (32 bytes)>          script 6a20 ‖ H

- a rotation: `H` is the recording `QuorumBegin`'s `previous_hash`, the chain hash of the update it
  extends. It cannot be the `QuorumBegin`'s own chain hash, which commits to `new_outpoint_txid`;
  the update before it exists before the rotation is built, so there is no circularity, and the
  `QuorumBegin` is the unique child of `H` on the operator's chain;
- a removal: `H` is the recording `QuorumRemoval`'s `previous_hash`, for the same reason.

The anchor is what a spend is judged by: a vault spend without one is theft on its face, and one with
one names the single place in the ledger that must answer for it (DEP-06 §Spend challenge). It also
gives wallets an on-chain checkpoint of the ledger's state at each rotation, without trusting any
relay. It costs 43 vB per spend.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (QuorumBegin and QuorumRemoval fields)
- [DEP-05](DEP-05.md): Quorum membership determines the vault's keys
- [DEP-06](DEP-06.md): Fraud proofs; the spend challenge
- [DEP-20](DEP-20.md): Exits, splice-in and migration outputs of a rotation
- [DEP-23](DEP-23.md): The vault's script, records and moves, removal and succession
