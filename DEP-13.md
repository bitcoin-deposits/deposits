# DEP-13: Couriers

## Abstract

This document specifies the protocol for couriers — automated services that hold deposits on multiple ledgers and carry transfers between them. Couriers advertise their capacity and fees via Nostr, accept delivery requests from wallets, and execute cross-ledger HTLC transfers autonomously.

## Problem

DEP-09 transfers move funds between deposits on the same ledger. A wallet with a deposit on Alice's ledger cannot send to a deposit on Bob's ledger — there is no on-ledger mechanism for cross-operator movement. Withdrawing to on-chain and re-depositing is slow and expensive.

## Solution

A courier holds deposits on multiple ledgers. When a wallet wants to move funds from ledger A to ledger B, the courier acts as an intermediary:

1. The wallet locks funds to the courier's deposit on ledger A (with a hash lock)
2. The courier locks funds from its deposit on ledger B to the wallet's deposit on ledger B (with the same hash lock)
3. The wallet reveals the preimage on ledger B, claiming the funds
4. The courier observes the preimage and completes the transfer on ledger A, claiming its funds

This is a standard HTLC (Hash Time-Locked Contract) pattern. The courier earns a fee for providing liquidity; no trust is required beyond the timeout guarantees already enforced by operators (DEP-11).

### Courier PTLC pattern

The HTLC pattern above leaks the payment hash on the relay: an observer who sees both legs can match the hashes and link them as the same in-flight payment, even without knowing the parties involved. The PTLC variant uses `pointlock(P)` (DEP-16) in place of `sha256(H)` and a blinding scalar to break the link.

Setup:

1. **Wallet** picks a base scalar `s` (32 random bytes) and computes `P = G·s`. `s` stays secret until the wallet (or the wallet-controlled receiver deposit) claims Leg 2.
2. **Wallet** sends `P` to the courier in the route request (see §"Route Request — PTLC variant" below).
3. **Courier** picks a blinding scalar `t` (32 random bytes), computes the **point** `T = G·t`, and returns `T` to the wallet in the route response. The courier keeps `t` secret — disclosing the scalar would let the wallet derive `s + t` from its own knowledge of `s` and front-run the courier's claim on Leg 1.
4. **Wallet** computes `P_b = P + T` locally and uses it to build the Leg 1 lock.

Locks:

- **Leg 1 (Sender → Courier)** uses `completion_script = "pointlock(P_b)"` — the courier completes it by revealing `s + t`.
- **Leg 2 (Courier → Receiver)** uses `completion_script = "pointlock(P)"` — the receiver completes it by revealing `s`.

Settlement:

1. **Receiver** reveals `s` on Leg 2, claiming the funds.
2. **Courier** observes `s`, computes `s + t` (mod n on secp256k1), reveals it on Leg 1, claiming its funds.

An observer on either relay sees two unrelated points (`P` and `P_b`) and two unrelated scalars (`s` and `s + t`). Without knowing `t`, they cannot conclude the legs belong to the same payment. The privacy property is the same one Lightning's PTLC migration provides.

**Capability requirement.** Courier-PTLC requires every hop's operator to advertise the `pointlock` capability (DEP-16 §capability). Wallets that need PTLC privacy MUST filter courier candidates by the capabilities of the operators on both legs; couriers SHOULD advertise both `htlc_routing` and `ptlc_routing` service tags (see §"Courier Advertisement") so wallets can pick. Operators that haven't enabled `pointlock` still serve HTLC hops; the privacy property is unavailable for those.

**Failure modes.** If the courier reveals `s + t` but Leg 2 never settles (receiver never reveals `s`), Leg 1 still settles correctly for the courier — the courier's claim is independent of Leg 2's outcome. If Leg 2 settles but Leg 1 times out, the courier learns `s` but loses their Leg 1 stake; standard HTLC timeout-vs-revelation logic applies with `timeout_height` from `TransferLock` (DEP-09).

## Courier Advertisement (Kind 39102)

Couriers advertise their services via NIP-33 replaceable events on the ledger relay.

**Kind**: 39102

**Tags**:

| Tag | Value | Description |
|---|---|---|
| `d` | courier pubkey (hex) | Stable identifier for NIP-33 replacement |
| `service` | `htlc_routing` | Hash-locked routing service (always present) |
| `service` | `ptlc_routing` | Point-locked routing service. Present when the courier's binary supports PTLC routing — a courier-side capability assertion independent of which operators it carries hops on. The wallet pre-flights per-hop operator support by checking each ledger's Kind 39100 `capabilities.obligations` for `pointlock` (DEP-04 §"Capabilities"); a route succeeds only when both the courier's `ptlc_routing` tag and both hop operators' `pointlock` capability are present. May appear alongside `htlc_routing` as a second `service` tag. |
| `n` | network name | `bitcoin`, `testnet`, `signet`, or `regtest` |

**Content** (JSON):

```json
{
  "courier_pubkey": "<hex>",
  "service": "htlc_routing",
  "network": "bitcoin",
  "ledgers": [
    {
      "ledger_id": "<64 hex>",
      "deposit_id": "<32 hex>",
      "balance_msats": 500000000,
      "fee_in_fixed_msats": 100,
      "fee_in_rate_bps": 10,
      "fee_out_fixed_msats": 102,
      "fee_out_rate_bps": 30
    }
  ]
}
```

Each entry in `ledgers` describes a deposit the courier holds and the directional fees for that ledger:

- **fee_in**: the cost for the courier to *receive* on this ledger (courier's margin)
- **fee_out**: the cost for the courier to *send* from this ledger (operator transfer fee + courier's margin)

### Route Cost Estimation

A wallet estimating the cost of a transfer from ledger A to ledger B through a courier computes:

    route_fee = fee_out(A) + fee_in(B)

where `fee_out(A)` is evaluated at the transfer amount and `fee_in(B)` is evaluated at the transfer amount:

    fee = fixed_msats + (amount_msats * rate_bps / 10000)

The sender pays `amount`; the recipient receives `amount - route_fee`. The courier keeps `route_fee - operator_transfer_fee(A)` as profit.

## Route Request Protocol

Before initiating a transfer, the wallet requests a route from the courier via Nostr. This registers the destination with the courier so it knows where to forward funds.

### Step 1: Wallet Sends Route Request

The wallet sends a Kind 20101 event addressed to the courier:

**Tags**:

| Tag | Value | Description |
|---|---|---|
| `p` | courier pubkey | Identifies the target courier |
| `action` | `request_route` | Request type |

**Content** (JSON, HTLC variant — default):

```json
{
  "source_ledger": "<64 hex>",
  "dest_ledger": "<64 hex>",
  "dest_deposit_id": "<32 hex>",
  "amount_msats": 1000000,
  "lock_type": "htlc",
  "hash": "<64 hex>"
}
```

`lock_type` defaults to `"htlc"` when absent. The wallet generates the preimage and its `sha256` hash before sending the route request; the hash will be used in both transfer locks' `completion_script`.

**Content** (JSON, PTLC variant):

```json
{
  "source_ledger": "<64 hex>",
  "dest_ledger": "<64 hex>",
  "dest_deposit_id": "<32 hex>",
  "amount_msats": 1000000,
  "lock_type": "ptlc",
  "point_p": "<66 hex>"
}
```

`point_p` is the sender's payment point `P = G·s`, serialized as a 33-byte compressed secp256k1 point (66 hex chars). The wallet keeps `s` secret. The courier MUST reject a PTLC request whose `point_p` does not deserialize as a valid compressed point on the curve, or whose source/destination ledger advertisements do not include the `pointlock` capability.

### Step 2: Courier Responds

The courier validates the request, stores the pending route keyed by hash, and responds with Kind 20102:

**Tags**:

| Tag | Value | Description |
|---|---|---|
| `e` | request event ID | Links response to request |

**Content** (JSON, HTLC variant):

```json
{
  "success": true,
  "result": {
    "courier_deposit_id": "<32 hex>",
    "lock_type": "htlc",
    "hash": "<64 hex>",
    "fee_msats": 4202,
    "forward_amount_msats": 995798
  }
}
```

**Content** (JSON, PTLC variant):

```json
{
  "success": true,
  "result": {
    "courier_deposit_id": "<32 hex>",
    "lock_type": "ptlc",
    "point_p": "<66 hex>",
    "blinding_point": "<66 hex>",
    "fee_msats": 4202,
    "forward_amount_msats": 995798
  }
}
```

Common fields:

- **courier_deposit_id**: the courier's deposit on the source ledger (wallet locks to this)
- **fee_msats**: total route fee (fee_in + fee_out)
- **forward_amount_msats**: amount the courier will lock on the destination ledger
- **lock_type**: echoed from the request

The advertisement is an estimate; `forward_amount_msats` is the offer. A wallet MUST judge it before
it locks anything (it names the courier's fee), and MUST judge leg 2 by it afterwards.

PTLC-only fields:

- **point_p**: the sender's `P` echoed back (lets the wallet detect server-side substitution before locking)
- **blinding_point**: `T = G·t` as a 33-byte compressed secp256k1 point (66 hex). The wallet computes `P_b = P + T` locally and uses `pointlock(P_b)` for the Leg 1 lock. The courier MUST never disclose the scalar `t` itself.

Pending routes expire after 10 minutes if no matching inbound lock arrives.

The request is public, and so is its hash. A courier:

- MUST answer a repeated request in the same terms with the same route (for PTLC, the same `T`);
- MUST refuse a request that names a hash it already has a route for in any other terms, or whose route
  has run: the first would redirect somebody else's payment, the second would be opened with a preimage
  that is public. It remembers a hash it has paid for as long as members may refuse its second leg to it
  (DEP-09 §"One lock for a hash"), so that a sender hears it before it locks leg 1: deposits-rust and
  cl-deposits keep a finished route for 28 days;
- SHOULD refuse a route it cannot pay now, and one whose destination operator's transfer fee exceeds
  its own;
- MUST have the route in durable storage before it answers.

Somebody who reads a request can ask for the same hash first. The sender is then refused before it has
locked anything, and asks again with a new secret.

## Transfer Execution

### Step 3: Wallet Locks to Courier

The wallet initiates a `transfer_lock` (DEP-09) on the source ledger:

- **source_deposit_id**: wallet's deposit
- **destination_deposit_id**: courier's deposit (from route response)
- **amount**: the full transfer amount
- **completion_script**:
  - HTLC: `sha256(<hash>)` (the hash from step 1)
  - PTLC: `pointlock(<P_b>)` where `P_b = P + T`, computed locally by the wallet from the response's `blinding_point`
- **timeout_height**: current block + safety margin (e.g., 288 blocks)

The wallet SHOULD show its user, before it signs, the amount, the fees and the height the lock ends at.
If the route fails, the funds come back at that height and not sooner: nothing but the completion or the
timeout ends a lock (DEP-09).

### Step 4: Courier Forwards

Leg 2 is the courier's own money. Anyone can publish a Kind 9100 event under a ledger's tag and a Kind
20102 answer to a public request id, so the courier MUST act only on each ledger's verified chain
(DEP-04 §Wallet trust path): a leg 1 counts when it is pending there, and a leg is completed or failed
when the chain says so. An answer decides nothing. When the chain of the source ledger holds an inbound lock:

1. Looks up the route in its pending routes (keyed by `hash` for HTLC, by `point_p` for PTLC) to find the destination
2. If no pending route exists, does nothing: there is no one to forward to, and the lock goes back to its sender at its timeout. It also does nothing for a lock of less than the route's amount, or one whose timeout leaves leg 2 fewer than 12 blocks. Several locks may carry the hash (it is public); any one that meets the route's terms serves
3. For PTLC: verifies the inbound lock's `completion_script` is `pointlock(P_b)` where `P_b == P + T` for the route's stored `P` and `t`. Rejects the route on mismatch.
4. Initiates a `transfer_lock` on the destination ledger:
   - **source_deposit_id**: courier's deposit on destination ledger
   - **destination_deposit_id**: wallet's deposit on destination ledger (from pending route)
   - **amount**: `forward_amount_msats` (inbound amount minus route fee)
   - **completion_script**:
     - HTLC: `sha256(<hash>)` (same hash)
     - PTLC: `pointlock(<P>)` (the sender's unblinded point — receiver claims by revealing `s`)
   - **timeout_height**: inbound timeout minus `timeout_margin_blocks` (e.g., 144 blocks)
   - **expiry** (DEP-17): a few blocks from now (the implementations use 6), so that a lock held back by the destination operator cannot land once the receiver has gone

The courier signs one leg 2 per route. It MUST have it in durable storage before sending it, and after a lost answer or a restart it sends the same operation again, never a second one.

The timeout margin ensures the courier can always claim the inbound side after learning `s` (or the preimage) from the outbound side.

### Step 5: Wallet Completes

The wallet follows the destination ledger's verified chain for a pending TransferLock to its deposit. It MUST NOT reveal anything unless that lock carries at least `forward_amount_msats` behind the agreed script, with enough blocks left for the completion to land, and no later than its own lock's timeout. When found, the wallet sends a `transfer_complete` (Kind 20101 to the destination operator) carrying:

- **transfer_id**: from the outbound TransferLock
- For HTLC: **preimage** (32-byte hex) — the preimage of the lock's `sha256(H)`
- For PTLC: **scalar** (32-byte hex) — `s`, the scalar satisfying the lock's `pointlock(P)` (i.e., `G·s == P`)

The wallet supplies whichever field matches the lock's `completion_script` obligation; sending both is a protocol error.

### Step 6: Courier Completes

The courier follows the verified chains of its ledgers. When leg 2 is completed there:

1. Matches the outbound transfer_id to an active route
2. Builds the inbound-side `transfer_complete` witness:
   - HTLC: reuses the observed `preimage` verbatim
   - PTLC: extracts the observed scalar `s` from the Leg 2 witness, computes `s' = (s + t) mod n` on secp256k1 (where `t` is the courier's stored blinding scalar for this route), and uses `s'` as the scalar witness
3. Sends `transfer_complete` on the inbound ledger, and again until that ledger's chain shows leg 1 completed or refunded. It does not stop at leg 1's timeout: until the operator refunds it, a completion can still land

Both transfers are now settled. The wallet's funds moved from ledger A to ledger B; the courier earned the route fee. For PTLC, an observer correlating the two `completion_script` values (`pointlock(P)` on Leg 2 vs `pointlock(P + T)` on Leg 1) sees two unrelated curve points; correlating the two revealed scalars (`s` vs `s + t`) also sees two unrelated 32-byte values.

## Swaps Between Two Depositors (Kinds 39103, 20103, 20104)

**Status: Proposed.** The messages are those deposits-rust sends (`swap-advertise`, `swap-request`,
`swap-listen`); no second implementation has met them yet.

A depositor (the *maker*) offers to pay out of its deposit on one ledger for a payment to it on
another. Whoever answers the offer (the *taker*) picks the preimage. A swap is a route: the maker is the
courier, the taker's lock is leg 1 and the maker's is leg 2, and everything said of them above holds. Only
the messages that agree the route differ. They are ordinary Nostr events with JSON content, in the clear;
amounts are in millisatoshis, ids and hashes in lowercase hex. A reader MUST ignore fields it does not know.

### Swap advertisement (Kind 39103, replaceable)

Signed by the maker. Tags: `d` = `source_deposit_id`, `l` = `source_ledger`. So a maker has one
advertisement for each deposit, and a new one replaces it.

| Field | Type | |
|---|---|---|
| `maker_pubkey` | 64 hex | The maker's Nostr key, x-only. MUST be the event's author; a reader MUST ignore an advertisement where it is not |
| `network` | string | `bitcoin`, `testnet`, `signet` or `regtest` |
| `source_ledger` | 64 hex | The ledger the maker pays on |
| `source_deposit_id` | 32 hex | The maker's deposit there |
| `available_msats` | integer | The most it pays out, over all swaps of this advertisement |
| `desired_ledgers` | array of 64 hex | Where it would rather be paid. A hint, not a limit. Absent: no preference |
| `fee_fixed_msats`, `fee_rate_bps` | integer | Its fee, see below. Absent: 0 |
| `min_swap_msats`, `max_swap_msats` | integer | Bounds on `amount_msats`. Absent or 0: none |
| `relay_url` | string | Where it listens for requests. May be absent |
| `expires_at` | integer | Unix time after which the advertisement is void. Absent or 0: never |
| `note` | string | For people. May be absent |

For `amount_msats` received on `source_ledger` the taker pays, on its own ledger, `amount_msats` and

    fee = fee_fixed_msats + floor(amount_msats * fee_rate_bps / 10000)

Each side also pays the transfer fee its own operator charges for its own lock (DEP-07).

### Swap request (Kind 20103, ephemeral)

Signed by the taker. Tag: `p` = the maker's key.

| Field | Type | |
|---|---|---|
| `swap_ad_event_id` | 64 hex | The event id of the advertisement it answers |
| `amount_msats` | integer | What the taker is to receive on the advertisement's `source_ledger` |
| `hash_hex` | 64 hex | SHA-256 of a 32-byte preimage the taker picked. It MUST be a new one for each swap |
| `taker_source_ledger` | 64 hex | The ledger the taker pays on. It MUST differ from `source_ledger` |
| `taker_source_deposit_id` | 32 hex | The deposit it pays from |
| `taker_dest_deposit_id` | 32 hex | The deposit it receives on, on `source_ledger` |
| `relay_url` | string | Where it listens for the response |

Relays do not store it, nor the response: each side subscribes before the other can send.

### Swap response (Kind 20104, ephemeral)

Signed by the maker. Tags: `p` = the taker's key, `e` = the request's event id.

| Field | Type | |
|---|---|---|
| `request_event_id` | 64 hex | The request's event id |
| `accepted` | boolean | |
| `reason` | string | For people. Only when not accepted |
| `maker_dest_deposit_id` | 32 hex | The maker's deposit on `taker_source_ledger`, where it is to be paid. Present if, and only if, accepted |
| `timeout_right_blocks` | integer | How many blocks from now the taker's lock is to end (the implementation asks 288) |
| `timeout_left_blocks` | integer | How many of them the maker's own lock has; it ends `timeout_right_blocks - timeout_left_blocks` before the taker's (the implementation answers 144) |
| `fee_msats` | integer | The fee. It MUST NOT exceed what the advertisement says |

### What each side does

1. The maker refuses a request that names no current advertisement of its own, is outside its bounds, is
   more than is left of `available_msats`, or is one it cannot pay now; and one whose hash it already has
   a route for in other terms, or whose route has run (Step 2). The same terms asked again get the same
   answer. What was only asked for uses up none of `available_msats`: asking is free. The route MUST be in
   durable storage before the answer is sent.
2. The taker takes an answer only from the advertisement's author and to its own request: the request's id
   is public, and anyone can answer it. It MUST NOT lock if the fee exceeds the advertisement's, if it cannot
   verify both ledgers' chains, or if its user's limits on fee and lock time are not met.
3. **The taker locks first**: `amount_msats + fee_msats` on `taker_source_ledger` to
   `maker_dest_deposit_id`, under `sha256(<hash_hex>)`, ending `timeout_right_blocks` from now. It holds the
   preimage, so a maker that locked first could be claimed from and never paid.
4. The maker locks once that lock is pending on the verified chain, as a courier does in Step 4:
   `amount_msats` on `source_ledger` to `taker_dest_deposit_id`, under the same hash.
5. The taker judges the maker's lock by Step 5 before it reveals the preimage, and the maker claims with it
   by Step 6. If the maker never locks, the taker reveals nothing, and its lock goes back at its timeout.

## Timeout Safety

The courier sets its outbound timeout strictly earlier than the inbound timeout:

    outbound_timeout = inbound_timeout - timeout_margin_blocks

This guarantees that if the outbound times out (wallet never reveals preimage), the inbound will also time out — the courier does not lose funds. If the wallet reveals the preimage on the outbound side, the courier has `timeout_margin_blocks` to observe it and complete the inbound side.

A typical margin is 144 blocks (~1 day). The wallet should set its inbound timeout to at least `2 * timeout_margin_blocks` to give the courier room.

## Fee Model

Couriers set a base margin and compute per-ledger directional fees:

- **fee_in** = courier margin (receiving costs nothing; this is pure profit)
- **fee_out** = operator transfer fee + courier margin (courier pays the operator to send)

The operator transfer fee is read from the operator's Kind 39100 advertisement (`transfer_fee_fixed_msats` and `transfer_fee_rate_bps`).

Couriers may vary fees per ledger based on available liquidity, demand, or operator pricing. Higher fees on scarce liquidity naturally rebalance the courier's positions.

## Discovery

Wallets discover couriers by fetching Kind 39102 events from the ledger relay, filtered by network. The advertisement contains all information needed to estimate costs and choose a courier:

- Which ledgers the courier bridges
- Available balance per ledger
- Directional fees per ledger

Wallets can compare multiple couriers and select based on fee, liquidity, or coverage.

## Security Considerations

- **No counterparty risk**: the HTLC/PTLC pattern ensures atomicity. Either both transfers complete (witness revealed) or both time out. Neither party can steal funds. For PTLC, the courier MUST keep the blinding scalar `t` secret — disclosing it would let the wallet derive `s + t` from its own knowledge of `s` and front-run the courier on Leg 1.
- **Who locks first**: whoever holds the preimage. A swap between two depositors (one holds the preimage, the other sells) is a route in which the seller is the courier: the seller MUST see the buyer's lock on its verified chain before it locks, or the buyer claims the seller's lock and never makes its own.
- **Timeout ordering**: the courier MUST set outbound timeout earlier than inbound. Violating this allows the wallet to claim outbound funds while the inbound lock expires, draining the courier.
- **Pending route expiry**: routes expire after 10 minutes to prevent hash collision attacks where a stale pending route redirects a legitimate transfer.
- **Courier liveness**: if the courier goes offline after locking outbound funds, the wallet can still complete by revealing the preimage. The courier has until the inbound lock's timeout to come back and claim; past it the inbound funds may return to the wallet, at the courier's cost.

## Related DEPs

- [DEP-04](DEP-04.md): Peer messaging (Kind 20101/20102 request/response, Kind 39102 advertisement)
- [DEP-07](DEP-07.md): Fee schedules (operator transfer fees read from advertisements)
- [DEP-09](DEP-09.md): Transfers (TransferLock/TransferComplete mechanics, completion scripts)
- [DEP-11](DEP-11.md): Time obligations (timeout enforcement, transfer fail deadlines)
