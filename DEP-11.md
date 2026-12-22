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

`service_response_blocks` is a per-quorum parameter recorded in `QuorumAddMember`. Which member's value governs is DEP-05 §Member Terms' rule. The same clock bounds a lottery winner's rotation into a new quorum (DEP-06 §Phase 4, "The acquirer's rotation").

Without this obligation, an operator could hold deposits hostage — refusing to process withdrawals without it being non-conforming. This is the provable service-level guarantee.

### Defence against manufactured lateness
Members who co-sign other updates while withholding the one that satisfies a clock (a credit, a `TransferFail`, an escalated request) can make an operator provably late. An operator SHOULD NOT sign any update whose `block_height` would complete a proof against them while the required operation is un-cosigned; stalling is respectful and returns collateral, signing is punitive. The withheld co-signature is provable under DEP-19 §9.

### Fee Collection
Fee collection is at the operator's discretion within the `frequency_blocks` period. Skipping or delaying collection is not non-conforming — it reduces operator revenue but does not affect depositor funds. Quorum members may decline to co-sign for operators who do not collect fees, as uncollected fees create accounting discrepancies.

### Activity
An operator whose ledger has had no co-signed update for `inactivity_blocks` (DEP-19) may have custody moved by a quorum majority through the respectful path. Silence is not non-conforming and returns collateral, but it is not free of consequence: the ledger is reassigned. The operator can always break silence with `FeeCollect`, a self-transfer, or an empty batch.

### Quorum Rotation
The operator should append a new `QuorumBegin` before `quorum_expiry` to keep the full strict-majority cosign protection active. Signing **value-moving** updates after `quorum_expiry` without a new `QuorumBegin` is non-conforming — the operator is operating without the bilateral agreement the protocol requires. This is provable: any co-signed value-moving update with `block_height >= quorum_expiry` on a ledger without a subsequent `QuorumBegin` constitutes evidence.

A post-expiry `QuorumBegin` itself is **not** non-conforming: it is the operator's degraded self-rescue path, valid at the tier-keyed cosignature threshold in DEP-05 §Lifecycle. Successfully appending such a `QuorumBegin` (and confirming the matching on-chain rotation TX) resets the lifecycle and re-opens normal value-moving operation.

**Rotating without a silent member** (every ruleset; it judges nothing; ruled 2026-11-10: "permissionless means letting people gfy"). A member's consent is needed only to seat it. No rule asks an operator to wait for a member it does not re-seat, and an operator MUST NOT let one silent member expire its whole quorum:

- **Who chooses:** the operator. The new quorum is exactly the set its `QuorumBegin` seats. Members do not compute it; they validate that `QuorumBegin` as any other (DEP-05: its size, its cosignature threshold under the *current* quorum, each seated member's `QuorumAddMember`, the expiry bound). Nothing requires a member of the old quorum to appear in the new one, and a validator MUST NOT refuse a `QuorumBegin` for leaving one out.
- **When:** an operator asks every member it means to re-seat for a fresh `QuorumAddMember` from its rotation margin on (local policy). From `drop_margin` blocks before `quorum_expiry` (local policy; the suggested default is half the rotation margin, and at least 72 blocks), it stops waiting: it rotates with the members whose consent it holds, and it drops a member whose consent has not arrived. A drop needs no fault: silence is not non-conforming (§Co-signing), it only costs the member its seat.
- **Size:** the new quorum is the largest valid size (DEP-05 §Size policy: 3, 5 or 7) the consenting members allow. With more consents than that size, the operator keeps the members already seated first (continuity), then candidates in the order they consented, and removes the rest from the staged set (`QuorumRemoveMember`). It MAY recruit replacements (candidates that consent) to reach a larger size.
- **Minimum:** fewer than three consenting members seat no quorum. The ledger then runs into the expiry cascade (DEP-05 §Lifecycle), where the degraded tiers let the remaining members rotate, or confiscate respectfully.

(Signet soak, 2026-11-07: every rotation of ledger A waited on cld2's consent, which never arrived in time, for five hours; A's quorum expired, and so did ten others behind it.)

## Quorum Member Obligations

### Co-signing
Co-signing timeliness is not protocol-enforced. A slow or unresponsive member will not be selected for the next quorum. The degraded spending path in the reserves tapscript (see DEP-03) allows the remaining members to rotate without the missing member.

### Dispute Participation
When valid fraud evidence is embedded in the causal chain and a quorum member's ledger has updates after the evidence block, the member must initiate a dispute. Failure to act while remaining active is provable: the fraud proof hash was embedded at block N, the member's ledger has updates after block N + `dispute_response_blocks`, and no dispute was initiated.

`dispute_response_blocks` is a per-quorum parameter recorded in `QuorumAddMember`, so all parties agree on the obligation at join time. Shorter values increase responsiveness requirements; longer values are more forgiving but delay recovery.

### History Service
A member MUST retain the full update history of every ledger it co-signs for and MUST serve it on request (DEP-04 §Request Actions, `ledger_history`). Relays are a cache, not the record. Refusal is not slashable but is observable and is the same signal as a refused embed (DEP-12).

### Collateral Maintenance
The collateral portion of the operator's UTXO must be preserved through `quorum_expiry`. Co-signers MUST reject any operation that would reduce the UTXO value below `reserves_amount_msats + collateral_amount_msats`, except a `QuorumBegin` whose exit outputs reduce reserves and obligations by the same amount (DEP-20 §3). If the UTXO is spent by any script path to outputs that are not a recorded rotation or a proof-backed confiscation, every signer in the witness is accused under DEP-06 proof type 7 (wire type 10). This covers every script path, the operator's solo path included, and a quorum majority spending to itself alike.

## Wallet Obligations

### Evidence Retention
Wallets should retain cosigned offers and invoices until the corresponding credit appears or the deadline expires. This is not a protocol obligation — it is in the wallet's self-interest. Without evidence, the wallet cannot prove fraud.

### Dispute Detection
Wallets should periodically verify co-signatures on ledger updates. When co-signatures are absent or invalid, the wallet should query for dispute events and replay history to identify custody changes.

### Fund Distribution
Wallets should distribute funds across operators with non-overlapping quorum members. A deposit is only as available as its operator, and the protocol bounds a hold only by `inactivity_blocks` (majority live) or the expiry tiers (fewer live). Distribution is the depositor's defence against unavailability; it is advice, and it does not help against members who fail together.

## Timeline Summary

| Event | Deadline | Provable? |
|---|---|---|
| On-chain credit | Operator signs past `deadline_block` without credit | Yes (autonomous) |
| Lightning credit | Preimage exists, no credit | Yes (with preimage) |
| Transfer timeout | Operator signs past `timeout_height` with funds locked | Yes |
| Transfer / exit-request processing | Operator signs past `DeliveryEmbed block_height + service_response_blocks` without processing embedded request | Yes |
| Exit inclusion | Rotation omits an `ExitRequest` due under its cutoff (DEP-20 §3) | Yes (`NonConforming` against signers) |
| Quorum rotation | Operator signs a value-moving update past `quorum_expiry` without a subsequent `QuorumBegin` | Yes |
| Activity | No co-signed update for `inactivity_blocks` | Attested by quorum majority (respectful) |
| Dispute response | Member active after `evidence_block + dispute_response_blocks` | Yes |
| Collateral maintenance | UTXO reduced below reserves + collateral | Yes |
| Fee collection | Within `frequency_blocks` | No (advisory) |
| Co-sign response | Timely | No (advisory) |
| Evidence retention | Until credit or expiry | No (self-interest) |

## Per-Quorum Parameters

The following timing parameters are recorded in `QuorumAddMember` so that all parties agree on obligations at join time:

| Parameter | Description | Suggested Default |
|---|---|---|
| `dispute_response_blocks` | Blocks before a member must respond to embedded fraud evidence | 144 (~1 day) |
| `dispute_arm_blocks` | Blocks after `DisputeEnter` during which members must arm | 144 (~1 day) |
| `service_response_blocks` | Blocks before an unprocessed signed request becomes provable censorship | 72 (~12 hours) |
| `max_transfer_timeout_blocks` | Maximum `timeout_height` distance for `TransferLock` | 1008 (~1 week) |
| `inactivity_blocks` | Blocks without a co-signed update before a majority may attest inactivity (DEP-19) | 144 (~1 day) |
| `cosign_response_blocks` | Blocks to co-sign or refuse a causally visible proposal (DEP-19 §9) | 72 (~12 hours) |
| `exit_cutoff_margin_blocks` | Latest an exit cutoff may sit before its rotation block (DEP-20 §3) | 144 (~1 day) |
| `dormancy_blocks` | Inactivity before a deposit enters the dormancy bucket (DEP-20 §8) | 26280 (~6 months) |
| `dormancy_amount_msats` | Bucket split between on-chain spin-out and migration (DEP-20 §8) | 10 × 34 vB × `reference_feerate_sat_vb` from the last `QuorumBegin` |
| `dormancy_notice_blocks` | Notice before a dormancy rotation (DEP-20 §8) | 2016 (~2 weeks) |

## Parameters of the `one-vault-v1` family

Fixed by the ruleset, not negotiated per quorum (DEP-23 §1). `dispute_arm_blocks` is unused there.

| Parameter | Description | Value |
|---|---|---|
| `final_depth` | Confirmations after which a move or a deciding block is final | 6 (mainnet), 3 (testnet, signet), 1 (regtest) |
| `succession_blocks` | One round of succession: a drawn key seats itself and stages a quorum within it | 144 (~1 day) |
| `key_notice_blocks` | A new key's `QuorumAddMember` precedes the exit cutoff of the rotation that seats it by at least this | 144 (~1 day) |

Under that family: a vault key answers a signing request for a final record within
`dispute_response_blocks` (DEP-23 §4); a key that holds a proof enters it on its own declared ledger
within `dispute_response_blocks` (DEP-23 §5); a drawn successor has the deadlines of DEP-23 §8.

## Related DEPs

- [DEP-03](DEP-03.md): On-chain transactions (tapscript tiers, degraded quorum path)
- [DEP-05](DEP-05.md): Quorum and collateral (membership duration, collateral locks)
- [DEP-06](DEP-06.md): Fraud proofs and recovery (dispute initiation, inactive member proof)
- [DEP-07](DEP-07.md): Fee schedules (collection period)
- [DEP-09](DEP-09.md): Transfers (timeout mechanics)
- [DEP-10](DEP-10.md): Payment channels (offer deadlines, invoice credit)
- [DEP-12](DEP-12.md): Certified delivery (escalation protocol, DeliveryEmbed, censorship proof construction)
- [DEP-13](DEP-13.md): Couriers (timeout margin safety for cross-ledger HTLC routing)
