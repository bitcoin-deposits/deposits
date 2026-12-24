# DEP-08: Deposits

## Abstract

This document specifies the deposit lifecycle: how accounts are created, controlled, and closed on a Bitcoin Deposits ledger. A deposit is a balance controlled by a miniscript descriptor. The operator maintains the balance; the descriptor owner authorizes operations by providing a satisfying witness.

## Deposit Identity

A deposit is identified by a 16-byte `deposit_id`, derived from its descriptor:

    deposit_id = SHA256(descriptor)[0..16]

The descriptor is a miniscript policy string. The most common case is `pk(<compressed_pubkey_hex>)` for single-key deposits, but any valid miniscript is supported: `multi(k, key1, key2, ...)`, `and(pk(A), after(N))`, `or(pk(A), and(pk(B), sha256(H)))`, etc.

## Lifecycle

### Open (disc 20)

A deposit is created with `DepositOpen`, which establishes:

- **descriptor**: the miniscript spending policy
- **fees**: periodic custody fee schedule (see DEP-07)
- **transfer_fees**: per-transfer fee schedule (see DEP-07)
- **receive_requires_sig**: if true, incoming transfers, offers, and invoices require a witness from the deposit's descriptor
- **fee_change_after_blocks**: blocks after opening before fees can change (see DEP-07)
- **fee_change_notice_blocks**: blocks of notice before a fee change takes effect
- **fee_change_limit_bps**: maximum fee change per adjustment

The serialized descriptor must not exceed the quorum's `max_descriptor_bytes` limit (see DEP-05). If no quorum is established, the operator's own advertised limit applies. Operators advertise their descriptor size limit in their Kind 39100 advertisement.

The deposit starts with zero balance. Funds are added via on-chain offers, lightning invoices, or transfers from other deposits (see DEP-10, DEP-09).

### Close (disc 21)

`DepositClose` removes the deposit. The deposit must have zero `balance` and no in-flight operations (`locked_balance == 0`).

### Key Rotation (disc 23)

`DepositKeyRotate` changes the deposit's descriptor while preserving its `deposit_id`. The request must include a witness satisfying the current descriptor, proving the current owner authorized the rotation. The `new_descriptor` replaces the current one.

## Witness Verification

All deposit operations are authorized by providing a `DescriptorWitness` — a keyed bundle of signatures, preimages, scalars, and attestations that discharges the deposit descriptor's proof obligations against the operation's canonical signing message (DEP-17).

For `pk()` descriptors, the witness is a single 64-byte Schnorr signature. Richer descriptors discharge multiple obligations: `hashlock` consumes a preimage, `pointlock` (DEP-16 §obligations, used by the PTLC courier pattern in DEP-13) consumes a 32-byte scalar `s` with `G·s == P`, `attest` consumes an oracle attestation. See DEP-16 §evaluation for the full evaluator semantics.

Verification:
1. If the descriptor is `pk(<hex>)`, fast path: verify the single Schnorr signature against the pubkey.
2. Otherwise, evaluate the descriptor under DEP-16: each proof obligation is discharged by the witness entry under the appropriate key. Operators that haven't advertised a given obligation kind in their capability set refuse such descriptors at admission rather than at spend time.

The message hash varies by operation:
- **Transfer lock**: `transfer_lock_signing_message(nonce, src, dst, amount, fee, script, timeout)`
- **Withdrawal**: `withdrawal_signing_message(nonce, deposit_id, address, amount, fee)`
- **Key rotation**: `SHA256(new_descriptor)`
- **Receive authorization**: the DEP-17 operation `receive` of the zero-padded `deposit_id`, naming the ledger, the network and the one request it admits (§Receive Authorization)

## Receive Authorization

When `receive_requires_sig` is true, the operator must verify a witness from the destination deposit's descriptor before:
- Creating an on-chain funding offer (`make_offer`)
- Creating a lightning invoice (`make_invoice`)
- Accepting an incoming transfer (a `transfer_lock` whose `destination_deposit_id` is the deposit)

This prevents unsolicited crediting and gives the deposit owner control over what enters the account. An operator's `deposit_open` keeps the `receive_requires_sig` the request asks for (JSON `true`; absent or anything else is false).

**The witness.** The request carries it as `receive_witness`, a JSON object:

```
{ "nonce": u64, "expiry": u32, "signatures": { "<33-byte compressed key, hex>": "<64-byte compact ECDSA signature, hex>", … } }
```

Each signature is over the DEP-17 `operation_sighash` of the operation

```
deposit_id = the deposit's id, zero-padded to 32 bytes
op_type    = receive
args       = (ledger_id, bytes)       the ledger's 32-byte id
             (network, symbol)        mainnet, testnet, testnet4, signet or regtest
             (kind, symbol)           invoice, offer or transfer
             and what is asked:
               invoice:  (amount_msats, int): amount_msats, or amount_sats × 1000
               offer:    (max_sats, int), (min_sats, int), (blocks_valid, int) as asked,
                         and (descriptor, bytes): the request's descriptor
               transfer: (transfer_id, bytes)
nonce, expiry as in the witness
```

**One witness, one request.** A witness admits the request it names on the ledger and network it names, and nothing else: not another amount, other terms, another transfer, another kind, ledger or network. What the operator chooses after the request (an invoice's payment hash, an offer's id, address and deadline) is not known to the wallet when it signs, and is not bound; instead the operator takes each witness once. It keeps the nonce of every witness it has accepted, for that ledger and deposit, until 6 blocks past the witness's `expiry`, and refuses a second request with it, whatever that request is; the nonce is kept durably (on disk, synced) before the operator acts on the request, so a restart refuses it too. A witness refused for any reason spends nothing. The wallet chooses a fresh nonce for each witness.

A request sent again unchanged is the same signed event, with the same id: the operator handles an event once and the wallet fetches the same answer (the same invoice or offer), and no second one is made. If the same request reaches the operator again past its memory of the events it has handled, its witness's nonce is spent and it is refused. A second request with the same witness is refused whatever it asks.

**One operator instance, one store.** The store of spent nonces belongs to the operator instance that keeps it. An implementation runs one operator process per data directory, holding a lock on it, and reads the store under a lock before each check. Instances that share no store each take a witness once: hot-spare daemons with data directories of their own, a new custodian after a `DisputeAcquire`, and an operator restored from an older backup. Across them, the bound is the witness's expiry, which a wallet keeps short (144 blocks). What the ledger keeps of each request: a transfer's witness admits one `TransferLock` for its `transfer_id`, which is on the ledger, so any instance reading it refuses that lock again; an offer and an invoice leave nothing on the ledger until they are paid (an offer's cosignatures are held by the members, DEP-10, and its credit, like an invoice's, names only the payment). So each such instance can make one offer or one invoice from one witness, on the terms the depositor signed, until the witness expires. Nothing pays it but a payer.

**A store a crash left.** The store is kept so that a crash never takes a witness twice and never stops the operator. An append interrupted before it was synced leaves a last line with no newline: its request was never acted on, so that line is dropped, and cut off the store (synced) before the next append. Otherwise the next spend lands on the fragment, and the line it makes either never reads again or, after a whole entry, holds two entries of which a reader may see one. Any other line that is not exactly one entry makes the store unreadable. That is never a fresh start, which would take every witness again, and never a node that will not start: every receive is refused, saying the store does not read, until it is repaired. A spent nonce on record refuses its witness whether its entry is live or not. An entry is dropped from the store only when it is dead (its expiry + 6 below the tip) at both this spend's tip and the previous one's, so that one reading of a tip too high purges nothing. Vector: `receive_nonce_file.json`.

**Expiry.** A wallet signs `expiry` = its tip + 144. The operator refuses an `expiry` below its tip + 6, and one past its tip + the active quorum's `max_op_expiry_blocks` (DEP-05; 1008 when none is recorded): it keeps a spent nonce until 6 blocks past the expiry, and keeps none for ever. The two margins of 6 (DEP-02's confirmation depth) mean a reorganisation that lowers the tip by up to 12 blocks finds every witness it could take again still spent.

The operator refuses the request when the witness is missing, is not of that shape (a key that is not 33 bytes or not a point, a signature that is not 64 bytes, a field of the wrong type; fields it does not name are ignored), has `expiry` below the operator's tip + 6 or past the window, has a nonce it has spent on that ledger and deposit, or does not satisfy the deposit's descriptor, evaluated (DEP-16) on that operation with those signatures as a keyed witness and reading the deposit as it stands at the tip. Vector: `receive_witness.json` (its `cases` judge a witness; its `sequences` run one operator's spent nonces across requests and a restart).

**An operator's rule.** No member sees the witness: it is not part of any ledger operation, so a member cosigns a credit to a flagged deposit without one, and no judge convicts an operator that credited without one. The flag is the depositor's instruction to its operator, and protects it only as far as that operator keeps it.

**What the flag cannot stop.** It gates the requests above, not credits that need no request. These arrive whatever the flag, including after the ledger changes hands (a lottery winner or new custodian refuses new requests, but honours what its predecessor authorized):
- an on-chain payment to the address of an offer made before (the offer was authorized when it was made);
- the `TransferComplete` of a transfer locked before;
- the `InvoiceCredit` of an invoice issued before;
- a `MigrationCredit`, which is the depositor's own money arriving from another ledger, and the migration's premium it credits to the receiver's deposit.

**A migration, and a confiscation's residue, open a deposit without the flag.** Two credits open the deposit they credit when it is not open on the ledger, and open it without `receive_requires_sig`:
- a dormancy migration (DEP-20 §8.3): the `MigrationCredit` opens each migrated deposit that is new on the receiving ledger, from the manifest (`migration_manifest`, type 316), which has no place for the flag;
- a confiscation's residue (DEP-06 §Residue): the new operator opens with an ordinary `DepositOpen`, without the flag, the deposit of a payment its predecessor left uncredited, and a migration's residue is a `MigrationCredit` as above.

No operation sets the flag on a deposit that exists, so a deposit opened this way takes credits on request ever after. Both credit a deposit that is already open as it stands, flag included. **What a depositor does:** a depositor who relies on the flag opens the same descriptor, flagged, on the receiving ledger before the money arrives: before the migration's credit on the receiver, or, for a payment left uncredited, on the ledger itself while its operator still serves it. One who did not moves its money to a deposit opened with the flag; a wallet that sees its deposit opened by a `MigrationCredit` or a residue credit should tell it so. (Whether the manifest should carry the flag is open, a wire-format change.) Run in both implementations: cl-deposits `inspect/swept-migration-test.lisp` and `inspect/winner-residue-test.lisp`, deposits-rust `a_migration_keeps_the_flag_of_a_deposit_opened_first` and `a_residue_credit_keeps_the_flag_of_a_deposit_opened_first`.

## Access Control

Operators MAY restrict which pubkeys can open deposits. When enabled, deposit_open requests are evaluated in order:

1. **Denylist**: always checked. Matching pubkeys are rejected unconditionally.
2. **Pubkey allowlist**: if the sender's pubkey is listed, the deposit is allowed.
3. **Domain attestation**: the operator queries relays for a Kind 55502 attestation (see DEP-04) from a trusted verifier, tagged with the sender's pubkey. If found, the lightning address domain is checked against an allowed domains list.

If none of the above permit the deposit, the operator responds with an error containing:

```json
{
  "code": "attestation_required",
  "verifier_pubkey": "<hex>",
  "allowed_domains": ["domain1.com", "domain2.com"]
}
```

The wallet then initiates verification with the indicated verifier (Kind 25500/25501 exchange).

The operator's verifier pubkey (`ATTESTATION_VERIFIER_PUBKEY`) accepts both hex and npub bech32 formats; it is normalized to hex at load time.

## Deposit Recovery

Wallets can recover deposits from relays using only their seed. The procedure:

1. Derive compressed pubkeys at key indices 0 through N (at least 20).
2. Compute `deposit_id = SHA256("pk(<compressed_pubkey_hex>)")[0..16]` for each.
3. Query relays for Kind 9100 events with matching `#i` tags.
4. For each match, decode the TLV content and extract the full 64-character ledger ID from field tag 2 (LEDGER_ID).
5. Look up the operator name from the Kind 39100 advertisement for that ledger.
6. Add the deposit to local state and fetch its balance via `balance_query`.

This allows wallet restoration from seed alone, without requiring a remote state backup.

## Balance Query

`balance_query` names a deposit by its `deposit_id`; the answer gives `balance_msats`, `locked_msats` and `block_height`. Two more fields, both optional, say where the ledger is at that moment:

| Field | Meaning |
|---|---|
| `sequence` | the sequence number of the ledger's newest update |
| `chain_hash` | that update's chain hash, hex |

A wallet compares them with the chain it verified: if the chain does not have that update, the relays it asked are behind, and the wallet does not sign a payment on it (DEP-04 §Trying again). An answer without them is accepted; the wallet then compares the two balances instead. To be sure that the answer is not an earlier one, the wallet puts a random `ask` into the parameters, which makes the request a new event; the operator ignores it. The answer is the operator's signed word to one client, and convicts nobody.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (DepositOpen, DepositClose, DepositKeyRotate fields)
- [DEP-04](DEP-04.md): Peer messaging (domain attestation, subkey management, verification protocol)
- [DEP-05](DEP-05.md): Quorum and collateral (collateral declared at LedgerOpen, obligation limits)
- [DEP-07](DEP-07.md): Fee schedules (periodic and transfer fees, fee changes)
- [DEP-09](DEP-09.md): Transfers (two-phase transfer protocol)
- [DEP-10](DEP-10.md): Payment channels (on-chain and lightning funding)
- [DEP-12](DEP-12.md): Certified delivery (escalation for unprocessed deposit operations)
- [DEP-16](DEP-16.md): Descriptor language (the calculus deposit witnesses discharge)
- [DEP-17](DEP-17.md): Canonical encodings (operation preimage, descriptor commitment, witness encoding)
