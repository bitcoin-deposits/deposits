# DEP-11: Time Obligations

## Abstract

This document describes the time-sensitive obligations of operators, quorum members, and wallets. Obligations are either slashable (failure is provable and triggers penalties) or advisory (failure has natural consequences but is not directly punishable).

All times are measured in block height against the base layer.

## Operator Obligations

### On-chain Offer Credit
When an operator signs a funding offer and a member cosigns it (see DEP-10), they commit to credit the deposit. The offer includes a `deadline_block`. The operator must append an `OnchainCredit` before signing any update with a `block_height` exceeding `deadline_block`.

Signing an update past the deadline without crediting is provable fraud: the signed and cosigned offer + the signed update with a later block_height constitute a complete fraud proof (see DEP-06).

### Lightning Invoice Credit
When an operator creates a cosigned invoice (see DEP-10), they commit to credit the deposit upon payment. If the payer provides the preimage to the wallet, and the operator has not credited the deposit, the wallet can construct a fraud proof.

Without the preimage, this obligation is not autonomously provable.

### Transfer Timeout
When a `TransferLock` is appended with a `timeout_height`, the operator must append `TransferFail` after the timeout block is reached if no `TransferComplete` has been provided. Signing updates past `timeout_height` while funds remain locked is provable non-conformance.

### Transfer and Exit-Request Processing
On-chain withdrawal is not an obligation (DEP-20 §1); the obligations here are ledger-internal requests and `ExitRequest` acceptance. When a wallet's signed request is not processed by the operator, the wallet may escalate through certified delivery (see DEP-12). A quorum member embeds the request hash in their own ledger via `DeliveryEmbed`. The `service_response_blocks` clock starts at the embed's `block_height`. If the operator's ledger advances past the deadline without a corresponding operation, the combination constitutes a censorship proof.

`service_response_blocks` is a per-quorum parameter recorded in `QuorumAddMember`. Which member's value governs is DEP-05 §Member Terms' rule.

Without this obligation, an operator could hold deposits hostage — refusing to process withdrawals without it being non-conforming. This is the provable service-level guarantee.

### Defence against manufactured lateness
Members who co-sign other updates while withholding the one that satisfies a clock (a credit, a `TransferFail`, an escalated request) can make an operator provably late. An operator SHOULD NOT sign any update whose `block_height` would complete a proof against them while the required operation is un-cosigned; stalling returns collateral (a removal for inactivity), signing forfeits it. The withheld co-signature is provable under DEP-19 §9.

### Fee Collection
Fee collection is at the operator's discretion within the `frequency_blocks` period. Skipping or delaying collection is not non-conforming — it reduces operator revenue but does not affect depositor funds. Quorum members may decline to co-sign for operators who do not collect fees, as uncollected fees create accounting discrepancies.

### Activity
An operator whose ledger has had no co-signed update for `inactivity_blocks` (DEP-19) may be removed by the vault's keys (DEP-23 §5, reason 2). Silence is not non-conforming and returns collateral, but it is not free of consequence: the ledger passes to a successor. The operator can always break silence with `FeeCollect`, a self-transfer, or an empty batch.

### Quorum Rotation
The operator should append a new `QuorumBegin` before `quorum_expiry`. Signing **value-moving** updates after `quorum_expiry` without a new `QuorumBegin` is non-conforming — the operator is operating without the bilateral agreement the protocol requires. This is provable: any co-signed value-moving update with `block_height >= quorum_expiry` on a ledger without a subsequent `QuorumBegin` constitutes evidence.

A post-expiry `QuorumBegin` itself is **not** non-conforming: it is the operator's self-rescue, signed by the vault's keys like any other (DEP-05 §Cosignature Threshold). Successfully appending such a `QuorumBegin` (and confirming the matching on-chain rotation TX) re-opens normal value-moving operation. Until it is recorded, the vault's keys may remove the operator as expired (DEP-23 §5, reason 3).

**Rotating without a silent member** (ruled 2026-11-10: "permissionless means letting people gfy"). A member's consent is needed only to seat it. No rule asks an operator to wait for a member it does not re-seat, and an operator MUST NOT let one silent member expire its whole quorum:

- **Who chooses:** the operator. The new quorum is exactly the set its `QuorumBegin` seats. Members do not compute it; they validate that `QuorumBegin` as any other (DEP-05: its shape, the signatures of the *current* vault's keys, each seated key's `QuorumAddMember`, the expiry bound). Nothing requires a member of the old quorum to appear in the new one, and a validator MUST NOT refuse a `QuorumBegin` for leaving one out.
- **When:** an operator asks every member it means to re-seat for a fresh `QuorumAddMember` from its rotation margin on (local policy). From `drop_margin` blocks before `quorum_expiry` (local policy; the suggested default is half the rotation margin, and at least 72 blocks), it stops waiting: it rotates with the members whose consent it holds, and it drops a member whose consent has not arrived. A drop needs no fault: silence is not non-conforming (§Co-signing), it only costs the member its seat.
- **Size:** the new quorum is the largest shape (DEP-23 §2: 3 members and 2 standbys, 5 and 4, or 7 and 4) the consenting keys allow. With more consents than that shape, the operator keeps the keys already seated first (continuity), then candidates in the order they consented, and removes the rest from the staged set (`QuorumRemoveMember`). It MAY recruit replacements (candidates that consent) to reach a larger shape; a key the vault does not have needs notice and one more signature (DEP-23 §4).
- **Minimum:** fewer than five consenting keys seat no quorum. The ledger then runs to `quorum_expiry`, from which the vault's keys may remove the operator as expired (DEP-23 §5).

(Signet soak, 2026-11-07: every rotation of ledger A waited on cld2's consent, which never arrived in time, for five hours; A's quorum expired, and so did ten others behind it.)

## Quorum Member Obligations

### Co-signing
Co-signing timeliness is not protocol-enforced. A slow or unresponsive member will not be selected for the next quorum. A vault's records and moves need `T` of its keys (DEP-23 §4), so the remaining keys rotate without the missing member.

### Proofs
When a valid proof against the operator or a key of a ledger a member serves becomes causally visible to the member, it must record a `DisputeEnter` carrying the proof on its own declared ledger (DEP-23 §5). Failure to act while remaining active is provable: the member cosigned with a tip that reaches the proof, its own ledger has updates more than `dispute_response_blocks` later, and none of them is its `DisputeEnter` (DEP-19 §6).

A key of a vault must also sign the move of a final record that passes its checks within `dispute_response_blocks` (DEP-23 §4). Not answering while remaining active is provable (DEP-23 §10, `VaultSignatureRefusal`).

`dispute_response_blocks` is a per-quorum parameter recorded in `QuorumAddMember`, so all parties agree on the obligation at join time. Shorter values increase responsiveness requirements; longer values are more forgiving but delay recovery.

### History Service
A member MUST retain the full update history of every ledger it co-signs for and MUST serve it on request (DEP-04 §Request Actions, `ledger_history`). Relays are a cache, not the record. Refusal is not slashable but is observable and is the same signal as a refused embed (DEP-12).

### Collateral Maintenance
The collateral portion of the operator's UTXO must be preserved through `quorum_expiry`. Co-signers MUST reject any operation that would reduce the UTXO value below `reserves_amount_msats + collateral_amount_msats`, except a `QuorumBegin` whose exit outputs reduce reserves and obligations by the same amount (DEP-20 §3). If the UTXO is spent by anything but the move of a record on its ledger (DEP-23 §4), every signer in the witness is accused of `UnauthorizedVaultSpend` (DEP-06, wire type 10). A quorum majority spending to itself is covered alike.

## Wallet Obligations

### Evidence Retention
Wallets should retain cosigned offers and invoices until the corresponding credit appears or the deadline expires. This is not a protocol obligation — it is in the wallet's self-interest. Without evidence, the wallet cannot prove fraud.

### Removal Detection
Wallets should periodically verify co-signatures on ledger updates. When co-signatures are absent or invalid, the wallet should query for the ledger's `QuorumRemoval` and `OperatorSeat` records and replay history to identify a change of operator.

### Fund Distribution
Wallets should distribute funds across operators with non-overlapping quorum members. A deposit is only as available as its operator, and the protocol bounds a hold only by `inactivity_blocks`, and only while `T` of the vault's keys are live. Distribution is the depositor's defence against unavailability; it is advice, and it does not help against members who fail together.

## Timeline Summary

| Event | Deadline | Provable? |
|---|---|---|
| On-chain credit | Operator signs past `deadline_block` without credit | Yes (autonomous) |
| Lightning credit | Preimage exists, no credit | Yes (with preimage) |
| Transfer timeout | Operator signs past `timeout_height` with funds locked | Yes |
| Transfer / exit-request processing | Operator signs past `DeliveryEmbed block_height + service_response_blocks` without processing embedded request | Yes |
| Exit inclusion | Rotation omits an `ExitRequest` due under its cutoff (DEP-20 §3) | Yes (`NonConforming` against signers) |
| Quorum rotation | Operator signs a value-moving update past `quorum_expiry` without a subsequent `QuorumBegin` | Yes |
| Activity | No co-signed update for `inactivity_blocks` | Attested by the vault's keys (removal, stake returned) |
| Proof entry | Member active past `dispute_response_blocks` after a proof became visible to it, with no `DisputeEnter` of its own | Yes |
| Move signature | Vault key active past `dispute_response_blocks` after a final record became visible to it, its rungs unsigned | Yes |
| Collateral maintenance | UTXO reduced below reserves + collateral | Yes |
| Fee collection | Within `frequency_blocks` | No (advisory) |
| Co-sign response | Timely | No (advisory) |
| Evidence retention | Until credit or expiry | No (self-interest) |

## Per-Quorum Parameters

The following timing parameters are recorded in `QuorumAddMember` so that all parties agree on obligations at join time:

| Parameter | Description | Suggested Default |
|---|---|---|
| `dispute_response_blocks` | Blocks a member has to enter a proof it can see, and a vault key to sign a final record's move | 144 (~1 day) |
| `service_response_blocks` | Blocks before an unprocessed signed request becomes provable censorship | 72 (~12 hours) |
| `max_transfer_timeout_blocks` | Maximum `timeout_height` distance for `TransferLock` | 1008 (~1 week) |
| `inactivity_blocks` | Blocks without a co-signed update before the quorum may remove the operator as inactive (DEP-19) | 144 (~1 day) |
| `cosign_response_blocks` | Blocks to co-sign or refuse a causally visible proposal (DEP-19 §9) | 72 (~12 hours) |
| `exit_cutoff_margin_blocks` | Latest an exit cutoff may sit before its rotation block (DEP-20 §3) | 144 (~1 day) |
| `dormancy_blocks` | Inactivity before a deposit enters the dormancy bucket (DEP-20 §8) | 26280 (~6 months) |
| `dormancy_amount_msats` | Bucket split between on-chain spin-out and migration (DEP-20 §8) | 10 × 34 vB × `reference_feerate_sat_vb` from the last `QuorumBegin` |
| `dormancy_notice_blocks` | Notice before a dormancy rotation (DEP-20 §8) | 2016 (~2 weeks) |

## Fixed Parameters

Fixed by the ruleset, not negotiated per quorum (DEP-23 §1).

| Parameter | Description | Value |
|---|---|---|
| `final_depth` | Confirmations after which a move or a deciding block is final | 6 (mainnet), 3 (testnet, signet), 1 (regtest) |
| `succession_blocks` | One round of succession: a drawn key seats itself and stages a quorum within it | 144 (~1 day) |
| `key_notice_blocks` | A new key's `QuorumAddMember` precedes the exit cutoff of the rotation that seats it by at least this | 144 (~1 day) |

A drawn successor has the deadlines of DEP-23 §8.

## Related DEPs

- [DEP-03](DEP-03.md): On-chain transactions (rotation)
- [DEP-05](DEP-05.md): Quorum and collateral (membership duration, collateral locks)
- [DEP-06](DEP-06.md): Fraud proofs
- [DEP-07](DEP-07.md): Fee schedules (collection period)
- [DEP-09](DEP-09.md): Transfers (timeout mechanics)
- [DEP-10](DEP-10.md): Payment channels (offer deadlines, invoice credit)
- [DEP-12](DEP-12.md): Certified delivery (escalation protocol, DeliveryEmbed, censorship proof construction)
- [DEP-13](DEP-13.md): Couriers (timeout margin safety for cross-ledger HTLC routing)
- [DEP-23](DEP-23.md): The vault, removal and succession (fixed parameters, duties of a vault key)
