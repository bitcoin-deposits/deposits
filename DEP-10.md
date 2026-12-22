# DEP-10: Payment Channels

## Abstract

This document specifies how deposits receive and send funds through on-chain transactions and lightning payments. On-chain funding offers are operator-signed and quorum-cosigned. Lightning connectivity is a peer-provided bridging service: any deposit holder with a Lightning node can bridge BOLT-11 payments to and from the ledger using standard transfer locks, atomically and without trust. A legacy operator-mediated receive path remains for permanently-offline wallets.

## On-chain Funding

### Offers

An operator creates a funding offer for a deposit: a bitcoin address where funds can be sent, with a deadline block and amount range. The operator signs it, and after quorum establishment a quorum member cosigns it, both BIP-340 over tagged hashes:

    tag = SHA256("deposits/offer/v2")
    offer_digest = SHA256(tag || tag || ledger_id || offer_id || deposit_id || len(address) || address
                          || deadline_block_le32 || min_sats_le64 || max_sats_le64)

    tag = SHA256("deposits/offer_cosign/v2")
    cosign_digest = SHA256(tag || tag || offer_digest || operator_x_only || operator_signature || member_ledger_hash)

where `ledger_id` is the 64-character lowercase hex text (ASCII), `offer_id` 32 raw bytes of the
operator's choosing, `deposit_id` the 16 raw bytes of
the deposit the offer funds (so the offer names its owner: a proven-uncredited payment is
owed to that deposit, DEP-06 §Confiscation obligations), `len(address)` one byte and `address` the
address text (ASCII). The member signs the operator's statement and its signature, so both name one
set of terms. Since a `deposit_id` is the hash of its descriptor,
uncredited-payment evidence carries the descriptor and verifiers check it hashes to the bound
`deposit_id`. Vector: `signed_offer.json`.

The request is `cosign_offer` with `offer_id`, `deposit_id` (hex), `operator_id`, `funding_address`,
`deadline_block`, `min_sats`, `max_sats` and `operator_signature` (hex); the member answers
`signature_hex`, `cosigner_pubkey` and `member_ledger_hash_hex`. The answer to `make_offer` is the
request's fields and, once there is a quorum, `cosigner_pubkey`, `cosigner_ledger_hash` and
`cosign_signature`.

*Whose signature.* The operator's is by the key that operates the ledger, the one its chain ends with
(DEP-02, DEP-03): no delegate (DEP-04) can make an offer. A leaked delegate key can answer wallets and
ask members, and so withhold or repeat an offer the operator did make; it cannot make one a member
cosigns or a wallet pays.

*An offer the operator did not sign is not its offer.* It is never evidence against it (DEP-06 §The
offer), whoever cosigned it.

**Upgrading an operator** (2026-12-16). An offer or invoice made before operators signed theirs is still owed
and still credited, but it is evidence of nothing, so whoever pays one after the judges have upgraded has only
the operator's word. On any network with real money an operator therefore drains first: it stops making offers and
invoices, keeps running until every open one is credited, expired or past its deadline (an offer's is at most
1008 blocks away, an invoice's an hour), and only then do it and its members upgrade. On a test network it may
upgrade at once.

A member MUST sign an offer, and likewise an invoice (`cosign_invoice`), only for the ledger's current
operator (DEP-04 §Who may ask), in that operator's name and while it is in good standing. It MUST verify the operator's signature on an
offer first, whoever sends the request, and refuse one whose `min_sats` is above its `max_sats`; an invoice's it verifies likewise (§Offline receive). Its signature
proves a debt of the operator's: given to anyone who asks, it lets a stranger name an address or a
payment hash of its own and accuse an honest operator of not crediting it.

**Before it pays.** A wallet MUST NOT pay an offer's address, nor show it to be paid, unless

- `operator_id` is the operator that the ledger's verified chain ends with, and `operator_signature` is
  that key's over the offer: this ledger, this address, and the deposit it asked the offer for;
- the range covers what it asked: `min_sats` no more than its minimum, `max_sats` no less than its maximum.
  What it pays below the minimum, or in excess of the maximum, it may lose;
- `deadline_block` is above the signed height of the ledger's latest update;
- where the ledger has a quorum, a seated member's cosignature over the same offer verifies. Without a quorum
  there is nobody to cosign: the offer is its operator's word, and the wallet says so.

**Completion.** A wallet (or anyone) names the payment with `complete_offer` (`offer_id`, `txid`,
`vout`). The operator MUST credit it if output `vout` of `txid` pays the offer's `funding_address`
and confirms at a height ≤ `deadline_block`, and need not credit it otherwise. The credit is an
`OnchainCredit` naming that `txid` (internal byte order) and `vout`, for the output's value × 1000 msat (capped at the
offer's maximum; below its minimum it is not credited). An output confirmed by the deadline that is
not credited is the uncredited-payment evidence of DEP-06, whenever the completion arrives.

*Every payment, told or not.* That evidence is the cosigned offer and the output on the chain; it does
not show that a completion was sent, nor what the operator has since made of the offer. So:

- Every output that pays the offer's address and confirms by its deadline is owed its own credit, once:
  a second payment to the address, and a second output of one transaction, as the first. The
  operator tells a payment it has credited by the `OnchainCredit` on its ledger, not by the offer's
  state.
- The operator MUST credit such an output whether or not anyone names it: once it is deep (*Depth*),
  and within the ledger's `service_response_blocks` of its confirming block, or `D + 6` blocks where
  those terms are shorter (DEP-06 §The payment). It therefore watches the address of every offer it has
  signed, and keeps the offer across restarts, from before its signature leaves it until the deadline has
  passed and its chain can show no further payment confirmed by it. Whether a member answered does not
  matter: any member it ever seats can cosign an offer whose signature it has seen.
- An offer the operator holds completed, expired or cancelled still owes a payment that confirmed by
  its deadline. Only the deadline ends an offer.
- Once means once however the payment reaches the operator. A named completion, the watch and any
  other path that credits decide and commit as one step: "is this output credited?" is read from
  the history the credit extends, updates still being cosigned included, and all of it: an operator or a member that keeps only its newest updates at hand still answers for what the older ones credited. Two `OnchainCredit`s
  naming one output are not a rule break (no verifier rejects a repeated outpoint, and recorded
  ledgers hold them); a member MAY refuse to cosign an `OnchainCredit` that names a funding address
  when the history it holds already credits that output to that address. That refusal is policy
  and is never evidence.
- A payment is owed its credit whether or not its output has since been spent: the evidence names
  the output in its block, not a coin. The set of unspent outputs does not show a payment spent
  before the operator looked, so the watch reads the blocks themselves: each block once, when it is `D` deep, its
  outputs matched against the address of every watched offer, from the height the offer was made
  at. It keeps its place across restarts, and after a reorganisation reads again from the fork.

**Depth** (ruled 2026-12-16). Money from the chain is credited once it has `D` confirmations: DEP-03's
default for a vault, 6 on mainnet, 3 on testnet and signet, 1 on regtest. A payment confirmed at
height `C` has them when the tip is at `C + D − 1`. This is policy, as DEP-03's is, and never judged:
whether an update conforms cannot hang on how deep a chain was when someone looked, so a credit made
too early stays a conforming update, and replays as one.

- The operator appends nothing for a payment before then, the `DepositOpen` its credit would need
  included. A payment that a reorganisation of fewer than `D` blocks removes leaves nothing behind;
  confirmed again in another block, it is credited once, `D` deep in that block, and is owed if that
  block is at or below the deadline. A completion that names a payment too early is answered with an
  error that says "not yet" and the confirmations it has.
- A member MUST NOT cosign an `OnchainCredit` that names a `funding_address` until its own chain shows
  that output paying that address, worth at least the credited amount, with `D` confirmations; nor
  a `MigrationCredit` of an accept the ledger's operator made (DEP-20 §8.3) until the migration output
  has them. It answers "not yet", and the operator asks again at a later block. An accept taken over
  with custody (DEP-06 *Residue*) waits for nothing, and neither does evidence that credits nothing. An
  `OnchainCredit` that names no address is the operator's own word, as before.
- `D` is the network's, the same for everyone. An operator that waits longer than that does so in its own
  time: it is still due by the block DEP-06 counts.
- *What an operator signs meanwhile.* The proof that a payment was left out is the next update the
  operator signs past the payment's due block, whatever it is for. So it MUST NOT sign an update whose
  `block_height` is at or past the due block of a payment it has not credited, or of one that may be in a
  block its watch has not read while an offer still runs at that block. It credits first, then signs. The
  quorum's own operations (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`) are let through, since past
  `quorum_expiry` no credit can be cosigned until a `QuorumBegin` is. Refusing to credit so buys an
  operator nothing: its ledger stops, or it is proved.
- The offer keeps its room (§Obligation Limits) until the watch has read through the deadline, `D − 1`
  blocks behind the tip, so a payment in the offer's last block still has it when it is credited.
- A `make_offer` answer SHOULD carry `credit_confirmations`, the `D` above, so a wallet can say what it is
  waiting for. It is information, not a term: nothing is judged by it.

(Found 2026-12: deposits-rust credited the first payment it found and then held the offer completed,
refused a completion of an offer it had marked expired, and credited only the first of two outputs of
one transaction; cl-deposits kept offers in memory, so after a restart a completion met an unknown
offer, and watched no address. In each case an honest operator left a real payment uncredited and the
proof of it was true.)

The wallet retains the offer, both signatures, and the co-signer pubkey as evidence. If the operator does not credit the deposit by the block it is due (DEP-06 §The payment), this evidence is used to construct a fraud proof (see DEP-06). It keeps every offer it was given, not the last alone: a payment to an earlier one is owed the same.

**The depositor's proof.** The wallet makes the type 1 proof of DEP-06 from the offer as it was answered, the payment (the transaction, output, amount and confirming block, from an explorer or the user) and the operator's newest update on the ledger's verified chain, whose sequence is `proof_sequence`. It SHOULD judge the proof first by the rules a member does, and send none that would count for nothing: while the operator's newest update is dated before the credit is due it says from which block to try again, and for an offer its operator did not sign, or no member cosigned, it says that there is nothing to prove the payment with. It publishes the proof as a Kind 9101 broadcast under the ledger's tag, with no embedding, to every relay it uses, and says it is sent only once a relay has taken it. Every member reads it there, so it is sent to no member by name. (Found 2026-12-17: no wallet made this proof, and the one that claimed to have sent one broadcast what no node could read.) Vector: `wallet_proof.json`.

**Whom an offer may name.** An offer is a debt once a payment to it confirms, and its first credit needs the
deposit. So an operator MUST NOT sign an offer, nor an invoice, for a deposit that is not open and whose
`DepositOpen` a member would refuse: the descriptor is valid (DEP-16 §Descriptor validity, the test a member
puts to the `DepositOpen` itself; `descriptor_validity.json`) and no longer than the quorum takes, nor than
8192 bytes where no member declared less. A payment to such an offer could never be credited, so that a
stranger's 330 sats convicted the operator (DEP-06), or stopped the ledger of one that signs nothing past the
block a credit is due. The offer outlives the quorum it was signed under: an operator does not seat a member whose
`max_descriptor_bytes` is below what it promises credits under.

### Credit (disc 35)

When a payment to the funding address has the confirmations §Depth asks, the operator appends `OnchainCredit` with the txid, vout, amount, and funding address.

### Withdrawal

Under DEP-20, on-chain exit is not an operator obligation; the guaranteed exit is the rotation exit (DEP-20 §3) and the atomic fast exit is an on-chain hash-locked swap (`onchain_swap`, DEP-04 §Guarantee Matrix). The legacy flow below is operator-broadcast and unverified by cosigners; it is advertised as `onchain_withdraw` with `shape: deterrence`, `honesty: operator_only`, is deprecated, and failure to process it is a service failure, not censorship.

A wallet requests withdrawal by providing a destination address, amount, and witness satisfying the deposit's descriptor. The operator:

1. Appends `OnchainLock` with withdrawal_id, amount, destination, and fee
2. Constructs and broadcasts the bitcoin transaction
3. On confirmation: appends `OnchainFulfill` with the txid
4. On failure: appends `OnchainFail` (releases the locked `amount + miner_fee` and charges the deposit's fixed transfer fee — see DEP-07 §"Fee on Failure")

## Lightning

Lightning connectivity is a peer-provided bridging service, not an operator privilege. Any deposit holder with a Lightning node can run a bridge: a deposit on the ledger plus the LN-side infrastructure to receive or pay BOLT-11 invoices. The on-ledger primitives — `TransferLock`/`TransferComplete` — are exactly the same as for intra-ledger transfers and cross-ledger courier hops. The cross-domain HTLC pattern stays the same; only one leg lives on BOLT-11 instead of on another deposit.

This separates two distinct fees:

- The **ledger transfer fee** (`TransferFeeSchedule` from DEP-07) is paid by the bridge to `fees_accumulated` on every `TransferLock`, like any other transfer. Quorum members get their cosigning compensation through this channel regardless of who runs the bridge.
- The **bridge service fee** is the bridge's own margin, captured externally via the difference between the BOLT-11 amount and the on-ledger transfer amount. It never touches the ledger's fee surface — it's market-priced, the bridge sets it competitively, and a wallet picks the bridge it likes. The operator may run a bridge from a self-deposit (and many will, since they already have LN infrastructure), but they're competing on price with anyone else holding a deposit on the ledger.

Bridges advertise themselves on Nostr the same way couriers do (DEP-04 §"Bridge Advertisements" — see also DEP-13). The operator-LN-sidecar with `InvoiceCredit`-based deterrence stays as the legacy fallback for permanently-offline wallets that cannot reveal preimages within HTLC windows — see §Offline receive below.

### Receive

The flow is a standard cross-domain HTLC with the deposits ledger as the final hop of the Lightning route. The "bridge" below is whichever deposit holder the wallet chose; nothing about the protocol distinguishes operator-run bridges from third-party bridges.

1. **Invoice issuance.** Wallet generates a 32-byte preimage `r` locally, computes `H = sha256(r)`, sends `H` (and the desired receive amount `X`) to the bridge over the existing peer-messaging channel (`issue_hold_invoice` — DEP-04). Bridge's LN node issues a BOLT-11 *hold invoice* with `payment_hash = H` and amount `X + service_fee + transfer_fee`, where `service_fee` is the bridge's own margin and `transfer_fee` is what the bridge will pay on the upcoming on-ledger `TransferLock`. The bridge returns the BOLT-11 to the wallet, which checks the amount math before handing it to the payer. **Only the wallet knows `r`**; bridge and payer know only `H`.
2. **HTLC arrival.** Payer routes a Lightning payment to the bridge's node with `payment_hash = H`, amount `X + service_fee + transfer_fee`, CLTV expiry `T_ln`. The bridge's node **holds** the HTLC — it cannot settle without `r`. The upstream funds are parked, claimable by no one.
3. **Hash-locked credit.** Once the HTLC is parked, the bridge reads the held HTLC's actual CLTV expiry from its LN node (the **measured hold window** — see §"Hold windows" below) and appends `TransferLock` from its own deposit to the wallet's deposit, with:
    - `amount = X`
    - `fee = transfer_fee` — the standard `TransferFeeSchedule` cost paid to `fees_accumulated`
    - `completion_script = "sha256(H_hex)"`
    - `timeout_height = T_ledger = htlc_expiry_height − Δ`, where `htlc_expiry_height` is the height at which the bridge's node lets the HTLCs go (their earliest CLTV expiry less what the node keeps for itself, see §"Hold windows") and Δ is the bridge's scrape-reveal-and-settle margin (default 6 blocks). The operation's own `expiry` is no later than `T_ledger`: an operator that held the lock back and recorded it once the HTLC was gone would have it completed at the bridge's cost
   The bridge attaches the BOLT-11 and the observed `htlc_expiry_height` as auxiliary data in the cosignature request, so cosigners can verify the timeout ordering on its behalf alongside the standard `TransferLock` conformance rules (see §"Bridge cosigner rules" below).
   **One lock per hash.** The one preimage opens every lock behind `H`, so a second lock for the same HTLC is a second payment. The bridge writes the signed `TransferLock` to disk before it sends it, and when no answer comes sends that same operation again (DEP-17: an operator that has it answers as it did), never a new one under a new `transfer_id`.
4. **Claim.** Wallet observes the cosigned `TransferLock` on the relay, verifies the timeout margin and the script, appends `TransferComplete` with a script witness revealing `r`. Cosigned, applied; balance credited to the wallet's deposit (`X`). The preimage is now public on the relay, inside a quorum-attested record.
5. **Upstream settlement.** Bridge's daemon reads `r` off the ledger's verified chain, writes it to disk, hands it to its LN node, settles the inbound HTLC, claims `X + service_fee + transfer_fee`. The `Δ` margin guarantees the bridge has time to do so even if the wallet revealed `r` at the last block of `T_ledger` — same CLTV-delta discipline as any LN routing hop. The bridge has now exchanged its on-ledger deposit balance of `X + transfer_fee` (debited from its deposit at TransferLock time) for `X + service_fee + transfer_fee` on Lightning, netting `service_fee` minus its LN-side routing costs.
6. **Timeout.** If the wallet does not reveal, the operator appends `TransferFail` at `T_ledger` and the bridge, seeing it on the ledger's verified chain, cancels the hold invoice, returning the HTLC to its payer. The bridge cancels on the `TransferFail`, not on the height: a `TransferComplete` is valid until the fail is appended (DEP-09), and a bridge that cancelled first would pay a late completion on the ledger with nothing from Lightning. Until then it keeps the HTLC and settles on a late reveal; at the HTLC's own expiry its node releases it regardless. A settle that fails is retried until it lands or the node no longer holds the HTLC.

**Why this is atomic.** The bridge's only path to the upstream money runs through a cosigned, claimable credit existing on the ledger first. The bridge cannot collect upstream without `r` being public, and `r` cannot become public except through a quorum-cosigned credit to the wallet's deposit. The order of operations is enforced by the hash, not by deterrence. The wallet's recourse for theft is structural ("the bridge can't claim without crediting me") rather than evidentiary ("they claimed but didn't credit, here's the preimage"). The `Uncredited Lightning` fraud proof remains in the codec for legacy InvoiceCredit-based receives but the bridge flow doesn't produce them.

**PTLC variant.** Substitute `r` with a scalar `s` and `H` with `P = G·s`; the BOLT-11 becomes a PTLC-style hold (subject to LN-side PTLC availability — separate spec), and the on-ledger lock becomes `pointlock(P)`. Same flow, no on-ledger relay leak of `r` correlatable with the LN leg. The descriptor calculus supports `pointlock(P)` today (DEP-16 §capability, DEP-13 §"Courier PTLC pattern"); operators advertise the capability per DEP-04's capability set, and wallets filter bridges by whether both the bridge's operator and the wallet's operator advertise it.

### Hold windows

The hold window — how long parked HTLCs stay claimable, and therefore how long the wallet has to reveal `r` on-ledger — is set by the LN side, not by the bridge or the ledger. The bridge MUST treat it as **measured, not assumed**: read the held HTLC's actual CLTV expiry after acceptance and derive `T_ledger` from it. Live-measured windows across the implementations the reference backends drive (regtest, defaults):

| Bridge's LN node | Typical window (blocks) | Window configurable? |
|---|---|---|
| LND (`invoicesrpc`) | ~125 | Yes — `AddHoldInvoice.cltv_expiry` |
| CLN + BoltzExchange/hold | ~124 | Via the plugin's gRPC interface only |
| LDK (ldk-node `receive_for_hash`) | **~18** | No — fixed `min_final_cltv_expiry_delta` (24) minus LDK's internal fail-back buffer (6) |

Consequences:

- **The wallet's reveal window is short** — minutes to hours, not days. An LDK-backed bridge gives roughly 18 blocks (~3 hours). This is acceptable *because the HTLC-bridge premise is an online receive*: the wallet initiated the flow and is waiting to reveal. Permanently-offline receive stays on the legacy path (§"Offline receive").
- **Bridges SHOULD advertise their typical hold window** (`receive.hold_window_blocks` in the Kind 39104 ad — DEP-04) so wallets can pick a bridge whose window matches their reveal latency. A wallet on a slow connection should prefer an LND/CLN bridge over an LDK one.
- **A node lets go before the HTLC expires.** LND cancels an accepted hold invoice `invoices.holdexpirydelta` blocks before its HTLC's expiry (12 by default, 18 from v0.21), CLN's hold plugin `hold-expiry-deadline` blocks before (3 by default); LDK's `claim_deadline` already allows for it. A reveal after that height is on the ledger and settles nothing, so `T_ledger` is counted back from that height and not from the CLTV expiry. A bridge whose node does not say until when it holds an HTLC makes no lock; nor does one that finds too few blocks left for the wallet to reveal in (default 6): it returns the HTLC.
- **Δ is small.** The bridge's margin between `T_ledger` and the height its node lets the HTLC go only needs to cover scraping `r` off the relay and submitting the LN-side settle — single-digit blocks. Default 6. It is NOT the courier's 144-block `timeout_margin_blocks`: a courier sets both legs' timeouts and pays for safety with wall-clock; a bridge inherits LN's hold physics, and a 144-block margin would leave a negative lock window on every measured backend.

### Pay

A wallet hands a bridge an external BOLT-11 to pay. The bridge takes on the LN routing-fee variance as its own business risk — that's why bridges quote service fees per-invoice (or publish ledger-wide schedules) rather than absorbing routing costs silently.

1. **Bridge selection and quote.** Wallet inspects bridge advertisements (DEP-04 §"Bridge Advertisements") and either (a) computes the cost from a bridge's published schedule, or (b) sends a `quote_invoice` peer message with the BOLT-11 and asks for a per-invoice quote. The bridge responds with a price (`service_fee` for this particular invoice — covers its expected routing cost plus its margin). The wallet picks a bridge and proceeds.
2. **Lock.** Wallet emits a standard `TransferLock` from its own deposit to the bridge's deposit:
    - `amount = invoice_amount + service_fee`
    - `fee = transfer_fee` — the standard `TransferFeeSchedule` cost
    - `completion_script = "sha256(H_hex)"` where `H` is the BOLT-11's `payment_hash`
    - `timeout_height = T_ledger`, chosen by the wallet to give the bridge a reasonable pay-and-claim window (bridges advertise their minimum window in the Kind 39104 ad; a bridge SHOULD ignore locks whose window is shorter). The invoice itself sets no ledger-height bound (its `min_final_cltv_expiry` is a relative final-hop delta, its expiry a wall-clock time), but the bridge's own outgoing HTLC does: a payee can hold it for as long as the route's timelocks run, and if it settles after `T_ledger` the wallet is refunded AND the payee was paid, the loss entirely the bridge's. A payee that is the wallet (a hold invoice) can do that at will. So the bridge MUST send the payment with the route's total timelock ending before `T_ledger` less a margin (default 18 blocks; LND `cltv_limit`, CLN `maxdelay`), so that the preimage or the failure is known while the lock can still be claimed. (An HTLC unresolved at its expiry is resolved on chain, and until the commitment and the timeout transaction have both confirmed the payee can still take it: BOLT 2 allows 2 blocks of grace, 12 for a confirmation and 2 for a reorganisation.) It MUST NOT pay through a backend that cannot bound the timelock, or into a window that leaves a route no room; the bridge therefore asks, in the quote's `min_lock_window_blocks`, for a window that fits the invoice (default: the invoice's final delta + 3, 80 for the route, and the margin), and wallets size `T_ledger` by it.
   No new fields. The wallet's authorization signature satisfies the wallet's deposit descriptor (standard TransferLock witness).
3. **Pay and reveal.** Bridge's daemon hands the BOLT-11 to its Lightning node with the timelock bound of step 2 and a routing-fee cap no higher than its `service_fee` (a node's own default may be far above it, 5% of the amount on LND, and a payee with a channel in the route collects the difference), then follows the payment on the node's own record until it gives the preimage `r` or a definitive failure: its own request timing out, or any elapsed time, ends nothing. With `r` it claims, and retries the claim until the ledger's chain shows the lock completed or refunded. The bridge appends `TransferComplete` with the script witness revealing `r`. The lock resolves; the bridge's deposit receives `invoice_amount + service_fee` (less `transfer_fee` which goes to `fees_accumulated`). The bridge's net: `service_fee − actual_routing_fee_msats` retained on the deposit ledger side.
4. **Failure paths.**
    - **No route fits.** Bridge gives up before revealing, never produces a TransferComplete. The lock times out at `T_ledger` and resolves via `TransferFail`; per DEP-07 §"Fee on Failure" the wallet's deposit recovers `amount` plus the proportional fee portion, with only the fixed portion (`fixed_msats`) staying with the operator. The bridge ate the routing-probe work for no margin; wallets SHOULD deprioritize bridges with high failure rates.
    - **Bridge griefs.** Bridge reveals a preimage that doesn't match `H` (impossible to satisfy the `sha256(H)` lock), or accepts the lock and never attempts the payment. Same outcome as "no route fits" — lock times out, wallet recovers, bridge wasted its own deposit liquidity and reputation. Repeated grief is the bridge's market exit.

**What a bridge acts on.** The same as a wallet (DEP-02 "A reader without a replica"): the ledger's verified chain. A `TransferLock`, `TransferComplete` or `TransferFail` under the ledger's tag that is not on that chain is absent to it, and the answer to its own request decides nothing (DEP-04: anyone can answer under a public id). A bridge that paid against a lock a stranger signed, or cancelled a hold invoice on a stranger's `TransferFail`, paid for nothing.

**One pay per hash.** A quote serves one lock. While a payment for `H` is out, or was made, the bridge quotes no invoice and takes up no lock for `H`, and it claims no lock with the preimage of a payment it did not make for that lock. It writes down that a payment may be out before it sends it, and sends none it cannot write down. A wallet does not lock twice for one invoice while its first lock is open: the preimage that claims one claims both.

The wallet's commitment is the locked `amount`; the bridge's risk is its own routing exposure. There's no on-ledger quote signature, no operator-mediated cosigner rule for the spread — the bridge sets a price, the wallet either accepts it or picks a different bridge.

### Self-Pay

When the payer and payee are deposits on the same operator, no bridge is needed: the operator (or the wallet, or anyone) can issue a TransferLock between the two deposits directly. Lightning is bypassed entirely. Fees fall back to the operator's published intra-ledger `TransferFeeSchedule` (DEP-07).

### Operator-direct pay

A depositor can also ask its own operator to pay an external BOLT-11 directly — the operator runs the LN node and acts as the bridge for its own depositors. This uses the `InvoiceLock` → `InvoiceFulfill`/`InvoiceFail` ops (DEP-02) rather than a `TransferLock`, but the economics are the bridge model's keep-the-spread, just settled on-ledger:

0. **Quote (pre-flight).** The wallet SHOULD first send `quote_invoice` to the operator (DEP-04 §"quote_invoice" — Operator-led variant) with the BOLT-11. The operator runs a real routing-fee estimate against its LN node (no HTLCs sent) and returns `routing_estimate + margin`. The wallet sizes the `fee` budget from `total_fee_msats` plus a safety buffer. The quote is advisory; if it's skipped or unanswered the wallet falls back to a heuristic budget (the cap in step 3 still bounds the spend).
1. **Fund.** The wallet emits an `InvoiceLock` carrying `amount = invoice_amount` and a `fee` budget (DEP-02 tag 221) on top — the LN routing reserve plus the operator's margin. The wallet signs `fee` into the dep-16 operation preimage so the operator cannot inflate it (a legacy lock with no `fee` is the pre-fee amount-only behavior). The lock reserves `amount + fee` from the deposit.
2. **Validate.** The operator MUST reject the request if the deposit can't cover `amount + fee`, or if `fee` is below the operator's advertised minimum (`invoice_fee_bps × amount`, DEP-04). The wallet is thus *required* to include more than the invoice amount — a bare-amount request is refused.
3. **Pay under cap.** The operator pays the BOLT-11 with its LN routing fee capped at `fee`, and, where its node can bound a payment's timelock, with the route's total timelock ending before the lock's `timeout_height` less a margin (default 6 blocks), so that a held payment does not keep the depositor's funds locked past it. Such an operator sets `timeout_height` far enough out to leave a route room (default: the invoice's expiry plus 432 blocks, within the quorum's cap). Because the cap equals the depositor's budget, the operator never spends more routing than was locked: a payment that can't route under the cap simply fails.
4. **Resolve.** `InvoiceFulfill` and `InvoiceFail` must name an open `InvoiceLock` of the same deposit (by `payment_id`); a fulfil must carry that lock's exact `amount` and a `preimage` whose SHA256 is the `payment_id`. Members and replicas check both, since no depositor signs them. On success the operator commits `InvoiceFulfill`; the deposit is debited `amount + fee`, the `amount` having left over Lightning and the `fee` landing in `fees_accumulated`. The operator's net is `fee − actual_routing_fee` (keep-the-spread). On failure (`InvoiceFail`) the full `amount + fee` is released and only `fixed_msats` (the dust fee) is kept — the depositor is made whole minus dust (DEP-07 §"Fee on Failure").
5. **When the lock is released.** The operator commits `InvoiceFail` only on a definitive failure of that payment hash on its Lightning node's record: the node reports the payment failed, with nothing still out. None of these is a failure, and none of them releases the lock:
    - the operator's own request to its node timing out or erroring (a pay call blocks for as long as the payee holds the HTLC, and a dropped connection says nothing of what the node did);
    - a status the operator cannot read, or a node it cannot reach;
    - a payment the node lists with several attempts of which one is still out (a failed part beside a pending one);
    - the lock's `timeout_height`, or any other height or elapsed time.

    A payee can hold an HTLC for as long as the route's timelocks allow, and settle it at the end. An operator that refunds meanwhile has paid the depositor twice: once back on the ledger, once over Lightning. A depositor that is its own payee (a hold invoice) can do this at will, so this is the operator's own safety rule, not a courtesy. While the payment is out the depositor is answered "pending", the lock stays, and a repeat of the request is answered the same way; no rule lets the depositor or a member force the release, and none convicts the operator for a lock held past its `timeout_height`.

    *Never sent.* A lock whose payment never left may be released without a failure on record in two cases only: the node itself answered the pay request with an error and holds no record of the hash; or the node can be asked, holds no record of the hash, the operator never saw one (it keeps note, since a node may prune old payments: forgotten is not never sent), and the lock's `timeout_height` has passed. The operator sets `timeout_height` past the invoice's own expiry, so by then no node would begin paying it. `timeout_height` on an `InvoiceLock` means this and no more: a lock whose payment is out does not fail at it.

    *One payment per hash.* A Lightning node pays a payment hash once. The operator therefore refuses, before anything is locked, a pay request for a hash that has a lock open on any of its ledgers, or that its node already holds as in flight or paid: the node would decline to send, and its record of the other payment would then settle the new lock, a second debit for the one payment. It also refuses while its node cannot be asked. The ledger keeps one open lock per `payment_id`, and up to v9 the state machine lets a second take the first one's place (DEP-09 §Transfer ID, "One lock for an id"), so members refuse one too: a lock for a hash that has one open on that ledger, or that an `InvoiceFulfill` in the history they hold has paid (`PaymentIdPaid: payment_id <id> was paid already, from deposit <deposit_id>`).

    *Who gets the hash.* The first lock does. Two depositors who want to pay one invoice: the second is refused, and the invoice is paid. Anybody who knows a payment hash can make an invoice of its own with it, lock for that and hold the payment at its own node: until that payment ends, no later than the timelock bound of step 3 allows, this operator cannot pay the real invoice. That is so without any rule here, because its Lightning node pays a hash once, and it does not stop another operator's. A wallet that is refused over a deposit that is not its own asks the payee for a new invoice, or pays from elsewhere; it does not wait. A lock that failed frees the hash.

    *An invoice of the operator's own.* An operator that settles such a payment between two deposits of its ledger, with nothing over Lightning, MUST refuse a lock whose amount is not that invoice's. Anybody can make an invoice with the same hash for 1 msat, and the settlement reveals the real one's preimage.

    *An invoice of the operator's own.* When the BOLT-11 is one the operator issued for a deposit of the same ledger, nothing goes over Lightning: the operator settles both sides in one update, a `Batch` (DEP-02) of the payer's `InvoiceFulfill`, carrying the invoice's real preimage, and the payee's `InvoiceCredit`. Never as two updates: a failure between them debits the payer without crediting the payee. An operator that cannot settle it so (the invoice is for another ledger, or its node does not give out the preimage of an unpaid invoice) refuses the request before locking; such a lock is never decided by what the node lists for the hash, which is the invoice and not a payment.

Routing variance is the operator's business risk, bounded by the cap; like the bridge model there is no on-ledger quote signature — the wallet either funds enough budget or the payment fails and refunds.

### Bridge cosigner rules

A bridge `TransferLock` is, on the wire, indistinguishable from any other hash-locked transfer — courier hops (DEP-13) use the same `sha256(H)` completion scripts. Cosigners therefore CANNOT require a correlated BOLT-11 for every hash-locked transfer; the bridge checks below apply only when the lock's submitter supplies the BOLT-11.

**Mandatory for every TransferLock (bridge or not):**

- **Standard TransferLock conformance.** Source has sufficient balance, `fee` matches the deposit's `TransferFeeSchedule`, witness satisfies the source descriptor, nonce/expiry valid.

**When-supplied BOLT-11 checks.** The lock's submitter MAY attach the corresponding BOLT-11 string as auxiliary data in the cosignature-request envelope (DEP-04 — it is NOT a field on the ledger operation; the wire format is unchanged). When present, cosigners decode it and enforce:

- **Completion-script binding.** `TransferLock.completion_script` is `sha256(H_hex)` or `pointlock(P_hex)` where `H` (resp. `P`) matches the BOLT-11's `payment_hash` (resp. `payment_point`). A mismatch is non-conforming.
- **Timeout-ordering rule (receive only).** `TransferLock.timeout_height + Δ ≤` the inbound HTLC's CLTV height as stated in the aux data, where Δ is the cosigner's local minimum margin (default 6 blocks — see §"Hold windows" for why this is NOT the courier's 144-block margin). The cosigner additionally sanity-checks the stated HTLC expiry against the BOLT-11's `min_final_cltv_expiry` + current tip (the floor the payer's HTLC must clear); a stated expiry below that floor is non-conforming aux data.
- **Receive-side amount bound.** `TransferLock.amount + TransferLock.fee ≤ BOLT-11.amount`. The bridge MAY retain a spread (the service fee), but a lock exceeding what the BOLT-11 pays the bridge is a self-inflicted loss the cosigner flags.

**Who these rules protect.** Walk the receive flow: every check above protects the *bridge from its own mistakes*, not the wallet. The wallet's safety is structural — it does not reveal `r` until a cosigned `TransferLock` paying it `X` exists on the relay, and if the lock is missing, mis-scripted, or mis-timed, the wallet stays silent, both sides time out, and the payer is refunded. This is why when-supplied enforcement is sound: a bridge that skips the aux data only endangers its own funds. Bridges SHOULD always supply it; cosigner enforcement converts bridge-side bugs into refused locks instead of lost liquidity.

For pay, the same logic holds in mirror: the wallet chose `T_ledger` and verified the BOLT-11's `payment_hash` itself before locking, so it needs no cosigner help; a bridge that accepts a short-window lock or pays a mismatched invoice loses its own money.

### Offline receive

The HTLC-bridge model requires the wallet to come online and reveal `r` within the BOLT-11's CLTV window. For wallets that are permanently offline (LNURL gateways, scheduled-payout addresses), three options:

1. **Hot-key proxy.** A dedicated agent holds the preimage chain for the wallet's deposit and reveals on demand. Structurally equivalent to how LNURL servers operate today on any LN node — the proxy IS the receiving "LN node" from the network's perspective; the deposits ledger is just the final settlement layer.
2. **Legacy custodial path.** The operator holds the preimage and the only proof of payment sits with the payer, who has no protocol role; the wallet cannot trigger the deterrent on its own. This path is custodial in effect and is retained for use cases that accept that. Operators MAY continue offering the InvoiceCredit-based receive for ledgers and use cases that need it. The wire format (`InvoiceCredit` discriminant 30) remains valid and the `Uncredited Lightning` fraud proof remains the recourse, exactly as in earlier protocol versions. Operators MUST advertise this regime separately in Kind 39100 — see DEP-04 §"Guarantee Matrix" — so wallets that don't use it can refuse operators that only offer it (and vice versa for offline-only deposits).

   On this path the operator creates the BOLT-11 through their own LN node (holding the preimage) and signs the terms it will credit; a quorum member then signs the operator's signature. Both are BIP-340 signatures:

       tag = SHA256("deposits/invoice/v2")
       invoice_digest = SHA256(tag || tag || ledger_id || payment_hash || deposit_id || amount_msat_le64)

       tag = SHA256("deposits/invoice_cosign/v2")
       cosign_digest = SHA256(tag || tag || invoice_digest || operator_x_only || operator_signature || member_ledger_hash)

   where `ledger_id` is the 64-character lowercase hex text (ASCII) and the rest raw bytes. As for an offer, the operator's signature is by the key that operates the ledger and by no delegate, and an invoice it did not sign is not its invoice, whoever cosigned it: a member could name a payment hash of its own, or one that two strangers settled between them. Vector: `signed_invoice.json`.

   The request is `cosign_invoice` with `payment_hash`, `deposit_id`, `amount_msat`, `invoice` (the BOLT-11) and `operator_signature` (hex). A member MUST verify that signature before it signs, whoever asks. It answers `cosigner_pubkey`, `cosigner_ledger_hash` and `cosign_signature`, and the operator passes on only an answer that verifies. The answer to `make_invoice` is `invoice`, `payment_hash`, `deposit_id`, `amount_msat`, `operator_pubkey`, `operator_signature` and, once there is a quorum, those three.

   **Before it is paid.** A wallet, and a gateway that hands out invoices for one, MUST NOT show an invoice to a payer, nor pay it, unless

   - the BOLT-11 itself asks for the amount the wallet asked for, under the answer's `payment_hash`: a payment to another hash is evidence of nothing;
   - `operator_signature` is the operator's, the one the ledger's verified chain ends with, over this ledger, that hash, the deposit it asked for and that amount;
   - where the ledger has a quorum, a seated member's cosignature over the same verifies. Without one the invoice is its operator's word, and the wallet says so.

   **After it is paid.** The depositor, once the payer gives it the preimage, has the evidence's hash embedded on this ledger at once (DEP-06 §Uncredited Lightning payments): the operator's time to credit is counted from there.

   An invoice made before this rule (2026-12-16) carries no such signature. It is credited as before and is evidence of nothing; it expires within the hour.

   The wallet retains the invoice, both signatures, and the co-signer pubkey; if a payer later proves payment (provides the preimage) and no `InvoiceCredit` appears, this evidence backs the fraud proof (DEP-06). When the operator's LN node receives payment, they append `InvoiceCredit` with the payment_hash, deposit_id, amount, invoice_id, and sequence_number.

   **Keeping the invoice.** Since paid and uncredited convicts, the operator must not lose an invoice it issued:
   - It decides the credit on its node's record *of the invoice* (LND `LookupInvoice`, CLN `listinvoices`), and only when at least the invoiced amount arrived. A node's list of payments is what the node itself paid on LND and CLN; an invoice paid from outside never appears there.
   - It keeps the invoice, on disk, across restarts, until that record says it is settled (and the credit is on the ledger), or that it can no longer be paid: cancelled, or expired with no payment held for it. Its own clock alone, a node it cannot reach, or a status it cannot read never drops one.
   - It credits a payment once (`InvoiceCredit` is refused for a `payment_hash` already credited), deciding and committing as one step so that two passes do not both find it uncredited.
3. **Watchtower.** A future spec for a third-party agent that holds preimages and reveals them on agreed schedules, with its own slashable bond for failure-to-reveal. Out of scope here.

Wallets SHOULD prefer the HTLC-bridge model when they can be online during receive windows. The deterrence path is for the LNURL-shaped operational reality, not for security-sensitive amounts.

## Evidence Retention

Wallets retain signed and co-signed offers and (legacy-deterrence-mode) invoices until the corresponding credit appears on the ledger or the deadline expires. Without this evidence, fraud cannot be proven for the paths that rely on evidence:

- **On-chain**: if a payment confirmed by the offer's deadline is not credited by the block it is due (DEP-06 §The payment), the wallet constructs a fraud proof autonomously (see DEP-06).
- **Lightning, HTLC-bridge mode**: no evidence retention required. The bridge is atomic by construction — if the operator received an upstream HTLC matching a wallet-held preimage and the on-ledger `TransferLock` never appeared, the operator's upstream HTLC simply times out and the payer is refunded. There's nothing to prove because there's no theft path.
- **Lightning, legacy deterrence mode**: the wallet retains the signed and co-signed invoice. If a payer provides the preimage proving payment, and no `InvoiceCredit` appears on the ledger, the wallet constructs an `Uncredited Lightning` fraud proof with the preimage as evidence.

## Lightning Trust Boundaries

Two distinct trust regimes, depending on which Lightning path a deposit uses:

**HTLC-bridge (default, receive and pay).** No on-ledger trust boundary. Receive is atomic by construction (§Receive above); pay is bounded by the bridge's own routing risk — the wallet's commitment is the locked amount, the bridge sets its service fee high enough to cover expected routing variance (§Pay above). The bridge's LN node is still a Lightning peer that can fail in Lightning-typical ways (forwarding failures, channel force-closes, fee-bump races) — those failure modes affect *whether* a payment routes, not whether the bridge can steal it.

**Legacy deterrence (receive only, opt-in).** The original trust boundary still applies for this path: the operator's lightning node knows whether the preimage was received, but the wallet does not, and the wallet's recourse is the `Uncredited Lightning` fraud proof which depends on the payer surfacing the preimage. Operators offering this path SHOULD declare it explicitly in their guarantee matrix; wallets that route through it SHOULD apply the same hygiene that earlier protocol versions assumed:

- limit outstanding uncredited invoices per operator
- prefer on-chain funding or HTLC-bridge receive for amounts exceeding their risk tolerance
- for high-value legacy invoices, arrange for the payer to share proof-of-payment out-of-band

## Obligation Limits

Creating offers and (legacy-path) invoices increases the ledger's potential obligations: each is a promise to credit. Once it is paid the credit is owed (DEP-06, uncredited payments), and a credit that takes obligations above reserves is invalid (DEP-05 §Obligation Limits). An operator caught between the two has no honest move, so the room is checked when the promise is made, never after the payer has paid.

The operator MUST NOT create an offer or an invoice for `amount` unless

    obligations + promised + amount ≤ reserves

where `obligations` is the sum of every deposit's `balance`, `reserves` is the reserves amount (from LedgerOpen/QuorumBegin), and `promised` is everything the ledger may still have to credit:

- every invoice it issued that is neither credited nor expired, at its amount;
- every funding offer whose deadline has not passed, at its `max_amount_sats`, whatever the operator holds it as: completed (a second payment is owed as the first), expired or cancelled. Only the deadline ends an offer (§Completion), so only the deadline frees its room: once the deadline is behind the tip and the operator's watch has read through it. A payment it has read by then and not yet credited still counts, at its credit;
- the `accepted_total_msats` of an outstanding `DormancyAccept` (DEP-20 §8.3).

The operator's own credits (a control command, a buffer fill) are held to the same sum: they must not take room it has promised.

An offer bounds one payment, not how many: every output that pays its address by the deadline is owed a credit (§Completion), so a payer who pays an offer twice can be owed more than the offer's maximum held. The payer parts with real coins to do it; the rule above does not cover that case.

Left there, that case convicts an honest operator: one offer, paid until its credits fill the reserves and then once more, leaves a payment the operator cannot credit, and DEP-06 convicts it on that payment. **Open, for a ruling:** what an offer is owed in total (see deposits' register, "An offer paid again and again"). Until it is ruled, an operator answers such a payment within what is judged today, which is that an `OnchainCredit` names the output and not its amount (DEP-06 §The payment): a payment its room cannot hold in full is credited what the room holds, and one it cannot hold at all is credited 1 msat, out of a slack that its promises and its own credits leave free (**Slack** below; `promised + amount` is held to `reserves` less that). The rest of such a payment stays with the operator on the chain and is owed back to its payer; nothing judges that return. This is operator policy: a verifier reads none of it. It does not extend to what a confiscation left unpaid: an operator that took custody credits that whole (DEP-06 §Confiscation obligations, "Residue"), sizes its reserves for it and for the slack beside it, and holds its room until then; a payment to an offer of its own that is older than its custody waits for that.

Collateral is not a cap on obligations (DEP-05). `promised` is the operator's own bookkeeping and is not in the ledger: a member asked to cosign an offer or an invoice checks `obligations + amount ≤ reserves` against the ledger it replicates, and the credit itself is judged by DEP-05 when it is cosigned.

Test vector: [`vectors/reserve_rules.json`](vectors/reserve_rules.json) (`promises`).

**Operator policy.** `make_offer` and `make_invoice` are anyone's to ask, cost nothing, and a promise holds room until it lapses. Unbounded, one request for all of a ledger's room with a distant deadline stops every deposit and invoice on it, and can be repeated for nothing. An operator MAY therefore refuse an offer or an invoice that the rule above would allow, on grounds of its own. These are policy, not protocol: nothing here is judged, a refusal is never evidence, and a wallet that is refused asks again later, for less, or elsewhere. Both implementations ship the same defaults:

- **Lifetime.** An offer is open for at most 1008 blocks, about a week (`blocks_valid` above that is refused): long enough for an exit that pays the offer to wait for its source's next rotation (DEP-20 §10). An invoice expires within an hour.
- **Backed and unbacked promises.** A promise is *backed*, up to its deposit's current balance, when the request for it came from a key of that deposit's descriptor (the request's sender, or the account it is attested for, DEP-04 §Subkeys). Everything else is unbacked: a promise to a deposit that does not exist or is empty, one asked by another key, and the part of an owner's promises above its balance. Unbacked promises together may hold at most half of the free room (reserves − obligations − an outstanding accept); a request that would add to them past that is refused.

- **Slack.** 1,000,000 msat of the reserves stay free of promises and of the operator's own credits, for the 1 msat credits above. The slack is the number of payments past its room an operator can answer: after the last one, a payment is owed that cannot be credited, and the operator can sign nothing more from that payment's due block on (DEP-06 §The payment). Each is an output of at least 330 sats (or the offer's minimum, if that is more) and its fees, and the operator keeps it, so using up the default costs an attacker 330,000,000 sats or more; it costs the operator 1000 sats of room. It is a setting (`CLD_REPEAT_CREDIT_SLACK_MSAT` in cl-deposits, `DEPOSITS_REPEAT_CREDIT_SLACK_MSAT` in deposits-rust; a whole number of msat, and anything else is the default). A ledger whose reserves are no more than the slack can promise nothing. The first payment to an offer was promised, so it is credited whole even where that takes slack, which happens when the setting was raised, or reserves were lost, after the promise. An operator SHOULD be told when half its slack is gone, since somebody is then using it up: both write `SLACK RUNNING OUT` to the log at half, and again each time what is left has halved.

So strangers, under any number of keys, hold at most half the free room, and no promise outlives its week (an offer) or its hour (an invoice) unless it is asked for again; a depositor that holds a balance can always be promised as much again as it holds, whatever strangers ask. What this leaves open: the unbacked half can still be taken for nothing and taken again when it lapses, which keeps out a *new* depositor's first on-chain or Lightning funding of that ledger (it can still be paid by transfer, which needs no room); and to hold backed room an attacker must hold that much balance on the ledger, so shutting out the depositors too costs it deposits worth a third of the room.

Refusal texts, in the order they are tried: `<offer|invoice> refused: open for N blocks, the most is 1008`; `… refused: would exceed reserves: A owed + B promised + C > R msat`; `… refused: U msat would be held for deposits that do not hold as much, the most is M`.

Test vector: [`vectors/promise_policy.json`](vectors/promise_policy.json).

**HTLC-bridge receive creates no new obligations.** A bridge receive moves existing ledger balance from the bridge's deposit to the wallet's — total deposits are unchanged, so the reserves invariant is untouched by bridge volume. New value enters the ledger only through `OnchainCredit` and the legacy `InvoiceCredit` path. A bridge replenishes its on-ledger balance the same way couriers manage liquidity: on-chain funding, buying balance from other deposits, or running flow in both directions and letting pay-side inflows offset receive-side outflows.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (Invoice/Onchain operation fields). No new fields for the bridge — both directions reuse standard `TransferLock`/`TransferComplete`.
- [DEP-04](DEP-04.md): Peer messaging (bridge advertisements, optional `quote_invoice` for per-invoice pricing), guarantee matrix rows for `invoice_receive` / `invoice_pay` / `invoice_receive_legacy_deterrence`
- [DEP-05](DEP-05.md): Quorum and collateral (obligation limits, cosigning requirements, bridge cosigner rules)
- [DEP-06](DEP-06.md): Fraud proofs (uncredited on-chain payment, `Uncredited Lightning` for legacy-deterrence-mode receive only)
- [DEP-07](DEP-07.md): Fee schedules (standard `TransferFeeSchedule` applies to bridge `TransferLock` ops; bridge service fees are market-priced and out of scope)
- [DEP-08](DEP-08.md): Deposits (descriptor witnesses, `receive_requires_sig` — still relevant for the legacy deterrence path)
- [DEP-13](DEP-13.md): Couriers (HTLC/PTLC patterns; the Lightning bridge is the same pattern with one leg on BOLT-11 instead of a sister ledger)
- [DEP-16](DEP-16.md): Descriptor calculus (`pointlock` capability gates the PTLC variant of the bridge)
