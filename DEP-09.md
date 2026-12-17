# DEP-09: Transfers

## Abstract

This document specifies the two-phase transfer protocol between deposits on the same ledger. A transfer locks funds with a miniscript spending condition; if the condition is satisfied before a timeout, funds move to the recipient minus the operator's fee. If the timeout is reached, funds are returned to the sender minus a smaller fee.

## Transfer Protocol

### Phase 1: Lock (disc 70)

The sender requests a `TransferLock` with:

- **nonce**: 32 random bytes (also used for fraud proof embedding -- see DEP-06)
- **source_deposit_id**: the sender's deposit
- **destination_deposit_id**: the recipient's deposit
- **amount**: amount to transfer (msats)
- **fee**: operator's transfer fee (msats, must match the deposit's TransferFeeSchedule)
- **completion_script**: miniscript condition the recipient must satisfy
- **timeout_height**: block height after which the transfer can be failed. Must not exceed `block_height + max_transfer_timeout_blocks` (see below)
- **transfer_id**: 32-byte identifier (derived from the signing message hash)
- **witness**: satisfies the sender's deposit descriptor, authorizing the lock

The operator verifies the sender's witness, checks sufficient balance, validates the fee, and appends the operation. The source deposit's `locked_balance` is increased by `amount + fee`, earmarking that portion of `balance` for the pending transfer. The `balance` itself is unchanged until the transfer is settled (see DEP-05 for the balance accounting model).

If the destination deposit has `receive_requires_sig`, the request must also include a `receive_signature` from the destination descriptor.

### Phase 2a: Complete (disc 71)

The recipient (or anyone who can satisfy the completion_script) provides a `TransferComplete` with:

- **transfer_id**: matches the lock
- **script_witness**: satisfies the `completion_script` from the lock

**Enforcement.** Verifiers (cosigners and replayers) evaluate `script_witness` against the lock's `completion_script` through the dep-16 evaluator: the witness stack's entries are bound to the descriptor's obligations by content — 64-byte entries tried as ECDSA signatures over the dep-17 operation preimage, any-length entries tried as hash preimages (re-hashed against each `hashlock` target), 32-byte entries tried as scalars (curve-checked against each `pointlock` target). A `TransferComplete` whose witness fails evaluation is non-conforming; cosigners refuse it and replayers flag it. This is a hard validity rule — a release with a wrong preimage or scalar cannot commit.

A `TransferComplete` naming no pending transfer is likewise non-conforming (a second completion of the same transfer included). No depositor signs these settlements, so these rules are what stops the operator deciding them alone: every member and replica checks them.

On success: `amount` is credited to the destination deposit, `fee` is credited to the operator, and the transfer is removed from pending.

### Phase 2b: Fail (disc 72)

If the timeout is reached without completion, the operator appends `TransferFail` with:

- **transfer_id**: matches the lock
- **block_hash**: the block hash at timeout height
- **reason**: failure reason (1 = timeout, 0 = reserved)

A `TransferFail` is conforming only for a pending transfer and only in an update whose `block_height` is at or past the lock's `timeout_height`: failing a transfer earlier would let the operator refund the source while the destination holds a valid completion. Members and replicas check it.

On failure: the lock on the source (`amount + fee`) is released; the source recovers `amount + proportional_portion_of_fee`, and the **fixed** portion of the fee (`fixed_msats` from the source's `TransferFeeSchedule`) is charged to the source's balance and credited to the operator. The transfer is removed from pending. See DEP-07 §"Fee on Failure" for the full model.

## Completion Scripts

The `completion_script` is a dep-16 descriptor (see DEP-16 for the full language) that determines how the transfer can be completed. Common patterns:

- **HTLC**: `sha256(H)` — recipient provides the preimage. This is the basis for cross-ledger and lightning-compatible transfers.
- **PTLC**: `pointlock(P)` — recipient provides a scalar `s` with `G·s == P`. The privacy-preserving variant used by the courier protocol's PTLC pattern (DEP-13 §"Courier PTLC pattern"). Requires the operator to advertise `pointlock` in their capability set (DEP-16 §capability) — operators that don't refuse such descriptors at admission.
- **Signature**: `pk(recipient_key)` — recipient signs the transfer_id.
- **Timelock**: `and(pk(key), after(N))` — key + minimum block height.
- **Multi-party**: `multi(2, key1, key2)` — requires multiple signers.

Any descriptor admitted by the operator's capability set is supported. The witness must discharge every proof obligation in the script.

## Fee Validation

The transfer fee must exactly match the source deposit's `TransferFeeSchedule`:

    expected_fee = fixed_msats + (amount_msats * rate_bps / 10000)

The operator rejects transfers with mismatched fees.

## Transfer ID

The transfer_id is derived deterministically from the lock signing message:

    signing_message = transfer_lock_signing_message(nonce, src, dst, amount, fee, script, timeout)
    transfer_id = SHA256(signing_message)

This allows the sender to compute the transfer_id before submitting. No implementation checks it: whatever the sender signed is the lock's id, so it does not ensure that ids differ.

**One lock for an id.** A pending `TransferLock`, `InvoiceLock`, `OnchainLock` or `ExitRequest` is known by one id alone: `transfer_id`, `payment_id`, `withdrawal_id`, or the hash of the request. The first three are whatever the depositor signed, and every reader of the ledger sees them. An operator MUST NOT build, and a member MUST NOT cosign, an operation that opens such an entry under an id that an entry of the same kind holds at that moment, whoever signed either; in a `Batch`, each operation is judged after those before it. The refusal reads `PendingIdTaken: <id field> <id> is pending already, locked from deposit <deposit_id>`, hex in lowercase, so that a wallet can tell its own earlier request (its own deposit: it went through) from somebody else's lock (pick another id). An id whose entry has ended may be used again. No ruleset up to v9 makes such an update non-conforming: where the operator and enough of its members sign one, the later entry replaces the earlier, and what the earlier one locked stays locked. (Found 2026-12-17: anyone could do that to anyone's pending lock, for 1 msat.) Nor may an `InvoiceLock` name a payment hash that was paid already: DEP-10 §Operator-direct pay. Vector for both: `pending_ids.json`.

**Under `confirmed-vault-v10`** (draft, waits for its ruling: cl-deposits `docs/RULINGS.md`, decision 41) two rules hold, judged under the ledger's active ruleset before the carrying update, so nothing recorded under an earlier ruleset is judged by them. An update that breaks one is a `NonConformingUpdate` (DEP-06) once committed, whoever signed it, and in a `Batch` each operation is judged on the state the ones before it left.

1. *One lock for an id* (`PendingIdTaken`): an operation does not open a pending entry under an id that an entry of the same kind holds.
2. *The id is the hash of the lock's terms* (`LockIdMismatch`): the `transfer_id` of a `TransferLock` and the `withdrawal_id` of an `OnchainLock` equal

       lock_id = tagged_hash("dep17/lock-id", preimage)

   where `preimage` is the operation's ledger-bound preimage (DEP-17, version `0x02`) with the argument that carries the id itself (`transfer_id`, `withdrawal_id`) left out, and the argument count one lower. So it hashes the ledger id, the deposit, the depositor's `nonce` and `expiry`, and every other argument: for a transfer `amount`, `completion_script`, `destination_deposit_id`, `fee`, `kind`, `timeout_height` and `transfer_nonce`; for a withdrawal `amount`, `destination`, `fee` and `kind`. Vector: `lock_ids.json`.

With ids that anyone may choose, rule 1 alone lets a stranger who reads a request on a relay lock its id first, and the depositor's own lock is then refused. Under rule 2 that id belongs to the depositor's lock and to no other. Two equal payments differ in their nonce (DEP-17 §nonce: a deposit does not use one twice while it is live, and after that the expiry differs), so they have two ids. A lock accepted before its ledger moved to this ruleset keeps the id it had; signed again afterwards it would have another, and is refused as a replay of its nonce, so a wallet that missed the answer looks for its nonce on the chain instead. An `InvoiceLock`'s `payment_id` stays the invoice's payment hash, which the payee chose; DEP-10 §Operator-direct pay says who gets it. That a payment hash was *paid* before (`PaymentIdPaid`) stays a ground to refuse a cosignature, not to convict: the ledger's state does not keep paid hashes.

## State Machine

```
Lock → [pending_transfers]
  ├─ Complete → funds to recipient, fee to operator
  └─ Fail (timeout) → funds to sender (minus timeout fee)
```

A pending transfer occupies `locked_balance` on the source deposit until resolved.

## Transfer Timeout Limits

The `timeout_height` must not be more than `max_transfer_timeout_blocks` beyond the `block_height` of the update that carries the lock. This prevents an attacker from locking funds with an unreasonably distant timeout, effectively freezing the sender's balance.

- **The cap.** `max_transfer_timeout_blocks` is declared per member in `QuorumAddMember`. The quorum's cap is the least value any seated member declared, or 1008 blocks (~1 week) when none declared one.
- **What it covers.** Every lock that names a timeout: a `TransferLock`, and an `InvoiceLock` that carries `timeout_height`. In a `Batch`, each of them.
- **Who applies it.** The operator rejects a request for a lock past the cap and does not build the update. A member asked to cosign such an update refuses. Both measure from the update's `block_height` (whose freshness a cosigner checks separately, DEP-02), so every member reaches the same answer whatever its own tip.
- **Not conformance.** It is grounds to refuse, never to convict: a lock past the cap that a majority cosigned anyway stands, and fails at its `timeout_height` like any other.

Test vector: [`vectors/lock_timeout_cap.json`](vectors/lock_timeout_cap.json).

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (TransferLock, TransferComplete, TransferFail fields)
- [DEP-07](DEP-07.md): Fee schedules (TransferFeeSchedule)
- [DEP-08](DEP-08.md): Deposits (descriptor witnesses, receive_requires_sig)
- [DEP-13](DEP-13.md): Couriers (cross-ledger transfers via HTLC or PTLC intermediaries)
- [DEP-16](DEP-16.md): Descriptor language (the grammar `completion_script` is written in)
