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
- **fee**: the most the transfer may cost its sender (msats; §Fee Validation)
- **completion_script**: miniscript condition the recipient must satisfy
- **timeout_height**: block height after which the transfer can be failed. Must not exceed `block_height + max_transfer_timeout_blocks` (see below)
- **transfer_id**: 32-byte identifier (derived from the signing message hash)
- **witness**: satisfies the sender's deposit descriptor, authorizing the lock

The operator verifies the sender's witness, checks sufficient balance, holds the fee against its schedule (§Fee Validation), and appends the operation. The source deposit's `locked_balance` is increased by `amount + fee`, earmarking that portion of `balance` for the pending transfer. The `balance` itself is unchanged until the transfer is settled (see DEP-05 for the balance accounting model).

If the destination deposit has `receive_requires_sig`, the request must also include a `receive_signature` from the destination descriptor.

### Phase 2a: Complete (disc 71)

The recipient (or anyone who can satisfy the completion_script) provides a `TransferComplete` with:

- **transfer_id**: matches the lock
- **script_witness**: satisfies the `completion_script` from the lock
- **fee** (optional): the fee collected (msats), at most the lock's `fee`. Without it the whole declared fee is collected (§Fee Validation)

**At the lock.** The `completion_script` must be a valid descriptor (DEP-16 §Descriptor validity, rules 1 to 6, 8 and 9): an operator does not propose, and a member refuses to cosign, a `TransferLock` whose script is not. This is a refusal, not a fraud ground.

**Enforcement.** Verifiers (cosigners and replayers) evaluate `script_witness` against the lock's `completion_script`, any dep-16 descriptor, through the dep-16 evaluator. The stack is bound as DEP-16 §The stack says. A signature in it signs the release: the operation `transfer_release` with the one argument `transfer_id`, the deposit id being the transfer's id too, nonce 0 and expiry 2³²−1. Of the ledger's state a completion script may read only the height; any other reading can't be evaluated, and authorizes nothing. A `TransferComplete` whose witness fails evaluation is non-conforming; cosigners refuse it and replayers flag it. This is a hard validity rule — a release with a wrong preimage or scalar cannot commit.

A `TransferComplete` naming no pending transfer is likewise non-conforming (a second completion of the same transfer included). No depositor signs these settlements, so these rules are what stops the operator deciding them alone: every member and replica checks them.

On success: `amount` is credited to the destination deposit, the fee collected is credited to the operator, the rest of the lock is released to the source, and the transfer is removed from pending.

### Phase 2b: Fail (disc 72)

If the timeout is reached without completion, the operator appends `TransferFail` with:

- **transfer_id**: matches the lock
- **block_hash**: the block hash at timeout height
- **reason**: failure reason (1 = timeout, 0 = reserved)

A `TransferFail` is conforming only for a pending transfer and only in an update whose `block_height` is at or past the lock's `timeout_height`: failing a transfer earlier would let the operator refund the source while the destination holds a valid completion. Members and replicas check it.

On failure: the lock on the source (`amount + fee`) is released; the source recovers `amount + proportional_portion_of_fee`, and the **fixed** portion of the fee (`fixed_msats` from the source's `TransferFeeSchedule`, and no more than the lock's `fee`) is charged to the source's balance and credited to the operator. The transfer is removed from pending. See DEP-07 §"Fee on Failure" for the full model.

## Completion Scripts

The `completion_script` is a dep-16 descriptor (see DEP-16 for the full language) that determines how the transfer can be completed. Common patterns:

- **HTLC**: `sha256(H)` — recipient provides the preimage. This is the basis for cross-ledger and lightning-compatible transfers.
- **PTLC**: `pointlock(P)` — recipient provides a scalar `s` with `G·s == P`. The privacy-preserving variant used by the courier protocol's PTLC pattern (DEP-13 §"Courier PTLC pattern"). Requires the operator to advertise `pointlock` in their capability set (DEP-16 §capability) — operators that don't refuse such descriptors at admission.
- **Signature**: `pk(recipient_key)` — recipient signs the transfer_id.
- **Timelock**: `and(pk(key), after(N))` — key + minimum block height.
- **Multi-party**: `multi(2, key1, key2)` — requires multiple signers.

Any descriptor admitted by the operator's capability set is supported. The witness must discharge every proof obligation in the script.

## Fee Validation

Under `one-vault-v10` (DEP-23 §11, rule 3) the `fee` a `TransferLock` carries is the most the transfer may cost its sender. A `TransferComplete` collects at most that: the `fee` it names, or the whole declared fee when it names none. What is collected leaves the sender's balance, and the rest of the lock is released. A `TransferComplete` that collects more than its lock declared is non-conforming.

That is all a replica or a cosigner checks of a transfer's fee: collected ≤ declared. Neither holds the declared fee against a schedule, and a lock whose fee is above or below the schedule is conforming.

Whether a fee is high enough is the operator's policy. The source deposit's `TransferFeeSchedule` gives

    schedule_fee = fixed_msats + (amount_msats * rate_bps / 10000)

and an operator refuses a lock whose `fee` is below it. This is a refusal, not a fraud ground.

## Transfer ID

The transfer_id is derived deterministically from the lock signing message:

    signing_message = transfer_lock_signing_message(nonce, src, dst, amount, fee, script, timeout)
    transfer_id = SHA256(signing_message)

This allows the sender to compute the transfer_id before submitting. No implementation checks it: whatever the sender signed is the lock's id, so it does not ensure that ids differ.

**One lock for an id.** A pending `TransferLock`, `InvoiceLock`, `OnchainLock` or `ExitRequest` is known by one id alone: `transfer_id`, `payment_id`, `withdrawal_id`, or the hash of the request. The first three are whatever the depositor signed, and every reader of the ledger sees them. An operator MUST NOT build, and a member MUST NOT cosign, an operation that opens such an entry under an id that an entry of the same kind holds at that moment, whoever signed either; in a `Batch`, each operation is judged after those before it. The refusal reads `PendingIdTaken: <id field> <id> is pending already, locked from deposit <deposit_id>`, hex in lowercase, so that a wallet can tell its own earlier request (its own deposit: it went through) from somebody else's lock (pick another id). An id whose entry has ended may be used again. A lock whose id names an open lock is also non-conforming under `one-vault-v10` (DEP-23 §11, rule 6), so one that the operator and enough of its members sign all the same is provable. (Found 2026-12-17: anyone could replace anyone's pending lock, for 1 msat.) Nor may an `InvoiceLock` name a payment hash that was paid already: DEP-10 §Operator-direct pay. Vector for both: `pending_ids.json`.

**One lock for a hash.** One preimage opens every lock to its hash. A wallet that asks for a payment again because the first answer was lost, with a new id, pays twice. An operator MUST NOT build, and a member SHOULD NOT cosign, a `TransferLock` whose `completion_script` is `sha256(H)`, or an `InvoiceLock` whose `payment_id` is `H`, if the same source deposit

- has a lock of either kind to `H` pending: `HashLockedAgain: deposit <deposit_id> has a lock to sha256 <H> pending already, <transfer_id|payment_id> <id>`; or
- has paid for the preimage of `H` already, with a `TransferComplete` or an `InvoiceFulfill`: `HashLockedAgain: deposit <deposit_id> has paid for the preimage of sha256 <H> already`.

After a lock has failed or timed out, the hash is free again. Another deposit's lock to the same hash is no ground to refuse: the second leg of a route and both sides of a swap lock to one hash, and if a stranger's lock counted, anyone who reads a hash could keep somebody from paying. One deposit therefore cannot pay one hash in several parts. This is policy, like the rule before it, and no ruleset makes such a lock non-conforming.

A completed transfer is looked for in the last 1008 blocks (the default cap on a lock's timeout) and only as far back as the member has its updates at hand. **Members may remember less, so a wallet MUST NOT rely on being refused:** it keeps the request it has signed, sends that one again, and looks on the ledger for its lock before it signs another. Vector: `hash_locks.json`.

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
- **Not conformance.** It is grounds to refuse, never to convict: a lock past the cap that a majority cosigned anyway stands. (A `TransferLock` fails at its `timeout_height`; an `InvoiceLock` whose payment is out does not, DEP-10 §Operator-direct pay step 5.)

Test vector: [`vectors/lock_timeout_cap.json`](vectors/lock_timeout_cap.json).

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (TransferLock, TransferComplete, TransferFail fields)
- [DEP-07](DEP-07.md): Fee schedules (TransferFeeSchedule)
- [DEP-08](DEP-08.md): Deposits (descriptor witnesses, receive_requires_sig)
- [DEP-13](DEP-13.md): Couriers (cross-ledger transfers via HTLC or PTLC intermediaries)
- [DEP-16](DEP-16.md): Descriptor language (the grammar `completion_script` is written in)
