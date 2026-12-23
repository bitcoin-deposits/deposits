# DEP-04: Peer Messaging

## Abstract

This document specifies the Nostr-based peer messaging protocol. All communication between wallets and operators, and between operators, uses Nostr events with specific Kind numbers, tags, and content formats.

## Relay Architecture

The protocol uses two types of relays:

- **Operator relays**: handle ephemeral request/response traffic. Each operator monitors one or more relays for incoming requests.
- **Ledger relay**: stores durable events (ledger updates, disputes, fraud proofs). Any relay that retains Kind 9100 events can serve as a ledger relay.

Wallets connect to both: operator relays for requests, ledger relays for reading history and advertisements.

### A ledger's updates on its relays

A reader without a replica stops at the first update it cannot get, whatever comes after it (DEP-02 §Co-signing, A reader without a replica). Whoever operates a ledger is therefore answerable for its relays having all of it:

- An update is published to a relay once that relay has said so (the `OK` of NIP-01). Until then the operator SHOULD keep it and send the same event again, after growing waits. The same event, because a relay that had it after all then still has it once.
- The operator SHOULD compare its ledgers with what each of its relays holds, when it starts and again from time to time, and publish what is missing: every update of the ledger's chain, those from before it took the ledger over too.
- A member the ledger seats (its quorum, or the next one) SHOULD do the same, but publish what is missing only once it has been missing for 1,800 seconds, and 600 more for each member seated before it, by x-only key, lowest first; and only if it is missing still when it looks again. An operator that is gone, or leaves a gap on purpose, or a relay that drops an update after its `OK`, would otherwise leave every reader without a replica stopped at that gap for good, and a judge with no verdict on the ledger (DEP-06). The waits leave the operator its turn and each member the one before it, so n members add one copy, not n. A member publishes another's update labelled re-sent (DEP-03, A re-sent update is labelled).
- A member takes an update for missing also when the relay holds it only as a copy that no read by name gives (2026-12-23). The read is by the update's signer (x-only key) with the update's own `t`, then by each key the ledger seats or is operated by with the re-sent `t`, each for 64 events at most; a read that comes back full gives nothing, and one that did not finish is no answer. A `DisputeEnter` or `DisputeArmed` is asked for as a judge of who acted asks (DEP-03, Who reads a dispute): by name and `t` alone. Any other update is asked for at its sequence (`n`) as well: asked without it, every update past the 64th of its kind is never given, and each member in turn would publish the whole ledger again. So when a member that filled a gap then heaps events under its own key over its copy, the next seated publishes its own at its turn.
- A member asks again, every 3,600 seconds, whether the newest 64 `DisputeEnter`s and `DisputeArmed`s of the ledger's chain are still given to a read by name, and treats one that is not as newly missing. A heap made over a copy after every member had found it readable is therefore found at most 3,600 seconds and one pass (300 seconds) later, and the first honest member publishes its own after its wait and one more pass: 6,000 seconds, and 600 more for each member seated before it, from the heap. Vector: `member_fill_read.json`.
- **A dispute under way** (2026-12-23). A `DisputeEnter` and a `DisputeArmed` of a dispute that has not concluded are on their signer's fork, not on the ledger's chain, and the rules above do not reach them. Their signer MUST ask for each by name, as a judge of who acted asks (DEP-03, Who reads a dispute), every 3,600 seconds for as long as it holds the fork, and publish again, under its own name and label, one that no such read gives: a relay's confirmation ends nothing. A node seated in or operating the ledger MUST keep the `DisputeEnter`s and `DisputeArmed`s it reads of the ledger's other parties (as they arrive, and whenever it reads who acted), and do the same for them after its turn (1,800 seconds, and 600 for each member seated before it; the operator after every member), its copy labelled re-sent. It keeps only what authenticates, is of the ledger, is signed by a key the ledger seats or has seated or is operated by, and is of the dispute under way; each in the form the ledger seats its signer in (a copy under the other parity byte of the signer's key is rewritten to the seated key if it is then authentic with the same chain hash, else dropped), one of each sequence number and chain hash, never by encoding; of one signer at most its 4 newest `DisputeEnter`s and its 16 newest `DisputeArmed`s by sequence number. No arm displaces an entry: the entry is what a judge of dereliction needs. Two acts of one signer at one sequence number (two forks) are both kept, asked for and sent. What is sent, and what is asked for, is the seated form: a copy under the other parity byte on a relay is not the act. One not kept by the relay is sent again after 600 seconds, doubling to 6 hours. Without this a relay that lost a member's entry after confirming it left that member reported and convicted for sitting the dispute out, with no program sending the entry again. (cl-deposits keeps these as replicas of the other members' forks; deposits-rust, which holds no such replica, in a store of its own.) The bound: its signer's copy is back at most 3,900 seconds after the loss; with the signer gone, the copy of the member of rank r at most 6,000 + 600 r seconds after it. **Reveals are passed on the same way** (2026-12-23). A node that holds a lottery reveal (Kind 9106) of a lottery not yet claimed MUST pass it on: (a) when it refuses a `lottery_subset_attest` whose subset omits a reveal it holds, it publishes that reveal at once, so that whoever asked holds it and claims the leaf that is right; (b) a relay that does not give the reveal, asked by its armer's name and by the node's own, is sent it: by its armer at once, by another member after 1,800 s and 600 s for each member seated before it, then again after 600 s doubling to 6 h. What another sends is a **copy**: the armer's content (its signature over the ledger and the preimage) under the sender's key, tagged `t` = `r9106`; a preimage alone MAY also be handed over as a `lottery_reveal` request. A reader takes a reveal on its merits, whoever carried it: the preimage opens the commitment of its armer's `DisputeArmed`, and where the content is signed the signature is its armer's. Run without it (both implementations, three honest armers, one reveal that reached one fellow and no relay): when the draw over all three picked the member that lacked it, that member could not claim the full-set leaf, its claim over the two it held was refused by the others, who held all three, and round 1 went unclaimed to a re-arm. With it: the refusal brings the reveal and the lottery is claimed over all three; where nobody asks anybody, the relay is sent the reveal (by its armer, or as a fellow's copy when the armer is gone) and the same follows. Not covered: an armer that reveals to nobody but itself until after the deadline has not revealed.
- **A read that must be whole is by name** (2026-12-23). The rule is stated once, in this bullet as the `receive-bound` branch of this specification has it (what relays support, capped per author, a read that did not finish is no answer, never asking from past one's own clock); whichever of the two branches merges second takes that text. What this branch adds to it: `CustodyLotteryReveal`s (Kind 9106) are read by each disputant (whoever signed a `DisputeEnter` or `DisputeArmed` of the dispute), then of everyone as far as it goes. A reveal is authored by its armer's own key, so nobody else can put one there and the read of an armer by name decides for it alone (`vectors/reveals_read.json`, the same in both implementations): read to the end with no reveal, the armer did not reveal, whatever anyone dated into one second under the ledger's tag, and the read of everyone's decides nothing; the read by name takes the armer's newest **64** reveal-kind events for each of the ledger's two tags (`d`, `l`), newest first as a relay gives them (by `created_at`, of one second the lower id first), and about 16 MB of them at most; when the armer has more, or more in one second than a relay gives, what lies below is not read: that is what it heaped under its own key and its own loss, and unless a reveal of its is in hand it did not reveal (a reveal dated before the deadline and buried under its author's own later events is lost the same way in both implementations: a relay gives the newest first, dates are the author's to choose, and nobody else can publish under its key, so no other order would protect it from itself; `by_name_cap` in the vector has a case on each side of 64). The most reveals on record of one key on one ledger are 7 (regtest) and 2 (signet); when the relay did not answer the read by name, the armer is **unheard**: a node MUST NOT count it as not having revealed, and MUST NOT claim, or attest a claim, over a subset of the revealers; it reads again. An armer whose reveal is in hand, from any read (by name within the cap, everyone's, heard live, a fellow's copy), has revealed however the reads ended and whatever else it published, and a read of everyone's that reached the end answers for every armer. *The one exception*, under a ruleset without `reveals-by-name` (none carries it yet; a quorum moves to one that does when every member declares it, that is when all its nodes publish their reveal under their own key, and a dispute judged under the earlier ruleset keeps the exception until it ends): deposits-rust published its reveal under its messaging key, which no record binds, and such a reveal is found only by the read of everyone's. There an armer with no reveal in hand (a reveal being its armer's when its preimage opens the commitment of that armer's `DisputeArmed`, whoever carried it) is unheard for as long as the read of everyone's has not reached the end, also when its own read did. The price of the exception: anyone can hold such a ledger's claim with one second of junk for as long as a relay keeps it. Runs (2026-12-23, cl-deposits gate `hidden-reveal`, 1,200 events in one second on a relay that gives 500): a reveal under its armer's own key behind the burst: read by name, claimed over both, nobody held, under either ruleset; an armer that withheld, behind the burst: under `reveals-by-name` claimed over the revealers past the deadline, nobody held; under the exception held until the relay let the burst go; an armer's own 1,200 under its own key: under `reveals-by-name` it did not reveal; a reveal under a key that is no party's, behind the burst: under the exception unheard, held, and the draw over both once it is read (before the rule cl-deposits claimed over the others and cut that armer out, while deposits-rust gave no answer); under `reveals-by-name` not read for.
- An update is missing from a relay only if the relay finished an answer (its `EOSE`) without it. An answer that was cut short, a subscription the relay closed, and one with as many events as the relay gives at most, say nothing about what is not in them.
- A reader that holds updates from past a gap SHOULD say that the ledger goes on and which sequences are missing. Only an update by the ledger's operator, or one cosigned by a majority of its quorum, says so: one member can sign anything at any sequence. What it sees before the gap is the ledger's, but whether a lock pending there still is, or something it does not see is there, is not known, and it MUST NOT pay against either. It SHOULD ask for the missing sequences by their `n` tag, not for the whole ledger again.

### What is sent once

Nobody finds a proof, a challenge, an answer, a reveal or an entry into a dispute missing, and somebody may be convicted for want of it: a member whose `DisputeEnter` one relay refused once was proven derelict (found 2026-12-17). Whoever publishes one:

- SHOULD keep it until each of its relays has confirmed it, also one that is not connected, and across a restart, and send it again after growing waits, at most 5 minutes for what has a deadline. It writes it down before it first sends it.
- SHOULD send what has a deadline before what has none, and both before ordinary updates waiting for the same relay.
- SHOULD date it anew when it is sent again more than 5 minutes after its date, or a reader that asks for what came since it last read does not find it. A Challenge Answer keeps its date: it is asked for by key and spend.
- SHOULD NOT publish the same content to a relay while an event that says the same still waits for it.

| Kind | Deadline | Until when it is sent again |
|---|---|---|
| 9100 `DisputeEnter`, `DisputeArmed` | yes | until confirmed: however late, it rebuts a `DisputeDereliction` |
| 9101 Fraud Proof | no | until confirmed; a `QuorumExpired` one until the quorum is renewed |
| 9103 Dispute, 9104 Recovery Agreement | no | until confirmed |
| 9106 Custody Lottery Reveal | yes | until the publisher's part in the lottery is over |
| 9107 Rotation Transaction | no | until the transaction is in a block, or a later `QuorumBegin` follows |
| 9111 Spend Challenge | yes | until the spend is settled |
| 9112 Challenge Answer, arm manifest | yes | until confirmed: however late, it excuses; a manifest is published again whenever a relay no longer has it (DEP-03 §Arm manifests) |

## Event Kinds

### Ledger Protocol (operator ↔ wallet, operator ↔ operator)

| Kind | Name | Persistence | Service | Description |
|---|---|---|---|---|
| 9100 | Ledger Update | Durable | deposits-node | Signed ledger update (base64 TLV, see DEP-02) |
| 9101 | Fraud Proof | Durable | deposits-node | Fraud proof broadcast (JSON, see DEP-06) |
| 9103 | Dispute | Durable | deposits-node | Custody dispute notification (JSON): a lead, never a ground (DEP-03 §Grounded arms), and ignored unless a member of the ledger's quorum signed it |
| 9104 | Recovery Agreement | Durable | deposits-node | Quorum member recovery agreement (JSON) |
| 9110 | Dormancy Offer | Durable | deposits-node | A dormancy bucket offered to a receiver (JSON, DEP-20 §8.3): `{ledger_id, manifest, manifest_hash, total_msats, premium_msats}` |
| 9107 | Rotation Transaction | Durable | deposits-node | One signed rung of the rotation a `QuorumBegin` names: `{ledger_id, sequence, rung, tx}` (JSON, see DEP-03 §Rotation ordering, §Fee ladder) |
| 9111 | Spend Challenge | Durable | deposits-node | A `QuorumChallenge` update, tagged `l` = the challenged (spent) ledger: `{challenged_ledger_id, txid, anchor, update}` (JSON; `update` the challenger's signed update, base64 TLV; DEP-06 §Spend challenge) |
| 9112 | Challenge Answer | Durable | deposits-node | An answer to a spend challenge, tagged `l` = the spent ledger and `x` = the spend's `txid`: `{challenged_ledger_id, txid, anchor, updates}` (JSON; `updates` the answering signed updates, base64 TLV; DEP-06 §Spend challenge). An arm manifest adds `round` and `arms`, `[{armer, seq, digest}]` (DEP-03 §Arm manifests). Signed by the publisher's operator key |
| 9108 | Update Proposal | Durable | deposits-node | An operator's signed proposal of an update, before cosigning (DEP-19) |
| 9109 | Cosign Refusal | Durable | deposits-node | A signed refusal over a proposal hash (DEP-19) |
| 9113 | Identity Handoff | Durable | signer | An enclave-held identity moving to a new image (DEP-21 §8, draft) |
| 9115 | Responder Delegation | Not published | deposits-node | The operator's signed statement that a key answers for a ledger; carried inside that key's responses (§Wallet trust path, Delegated responders) |
| 9114 | Inactivity Attestation | Durable | deposits-node | `deposits/inactivity` attestations (DEP-19) |
| 9106 | Custody Lottery Reveal | Durable | deposits-node | Disputant's preimage reveal during the on-chain lottery (JSON, see DEP-06 §Phase 3) |
| 20101 | Request | Ephemeral | deposits-node, wallet | Wallet-to-operator request (JSON) |
| 20102 | Response | Ephemeral | deposits-node | Operator-to-wallet response (JSON) |

### Discovery and Pricing (operator → relay → wallet)

| Kind | Name | Persistence | Service | Description |
|---|---|---|---|---|
| 39100 | Advertisement | Replaceable | deposits-node | Operator terms, fees, reserves (JSON, NIP-33, `d`=ledger ID) |
| 39101 | Price Oracle | Replaceable | deposits-node | BTC/USD price (JSON, NIP-33, `d`=`btcusd`) |
| 39102 | Courier Advertisement | Replaceable | deposits-node | Cross-ledger routing capacity and fees (JSON, NIP-33, see DEP-13) |
| 39103 | Swap Advertisement | Replaceable | any deposit holder | An offer to swap a deposit for one on another ledger (JSON, NIP-33, see DEP-13, proposed) |
| 39104 | Bridge Advertisement | Replaceable | any deposit holder with an LN node | Lightning ↔ ledger bridging capacity and fees (JSON, NIP-33, see DEP-10) |
| 39106 | Image Endorsement | Replaceable | trust root | A trust root's endorsement of a signer measurement (DEP-21 §3, draft) |

### Identity Verification (wallet ↔ lightning-verifier ↔ operator)

| Kind | Name | Persistence | Service | Description |
|---|---|---|---|---|
| 25500 | Verify Request | Ephemeral | wallet | Wallet-to-verifier verification request (JSON) |
| 25501 | Verify Response | Ephemeral | lightning-verifier | Verifier-to-wallet response: invoice, challenge, or result (JSON) |
| 55502 | Domain Attestation | Durable | lightning-verifier | Published attestation linking npub to lightning address (JSON) |

### Wallet Infrastructure (wallet → relay → wallet)

| Kind | Name | Persistence | Service | Description |
|---|---|---|---|---|
| 10301 | Subkey Management | Replaceable | *reserved* | Subkey attestation/revocation list (JSON) |
| 30078 | Wallet State | Replaceable | wallet | NIP-04 encrypted state backup to self (NIP-78, `d`=`deposits-wallet/state`) |

## Event Tags

| Tag | Usage | Description |
|---|---|---|
| `d` | Kind 9100 | Ledger ID prefix (16 hex chars, truncated for relay filtering). |
| `d` | Kind 39100 | Ledger ID (64 hex chars). Enables NIP-33 replacement. |
| `seq` | Kind 9100 | Sequence number (for relay-side ordering) |
| `prev` | Kind 9100 | Previous chain hash (hex) |
| `hash` | Kind 9100 | Current hash (hex) |
| `t` | Kind 9100 | Operation discriminant number (for relay-side filtering) |
| `i` | Kind 9100 | Affected deposit IDs (for per-deposit filtering) |
| `l` | Kind 20101, 20102 | Ledger ID (for relay-side request routing) |
| `action` | Kind 20101 | Request action name |
| `d` | Kind 39102 | Courier pubkey (hex). Enables NIP-33 replacement per courier. |
| `service` | Kind 39102 | Service type (e.g., `htlc_routing`) |
| `n` | Kind 39102 | Network name |
| `p` | Kind 20101 | Courier pubkey (for courier-addressed requests, see DEP-13) |
| `p` | Kind 9101 | Accused operator pubkey |
| `l` | Kind 9106 | Ledger ID (hex) — disputed ledger this reveal applies to |
| `member` | Kind 9106 | Revealing disputant's pubkey (hex) |
| `d` | Kind 30078 | App namespace (`deposits-wallet/state`). Enables NIP-78 replacement. |
| `p` | Kind 25500 | Verifier pubkey (hex) |
| `e` | Kind 25501 | Request event ID (for response matching) |
| `p` | Kind 55502 | Verified user pubkey (hex) |

## Request/Response Protocol

Wallets send ephemeral Kind 20101 events to operator relays. The content is JSON with an `action` field and operation-specific parameters. The operator processes the request and responds with a Kind 20102 event tagged with the request's event ID.

### Request Actions

| Action | Description | See |
|---|---|---|
| deposit_open | Open a new deposit | DEP-08 |
| make_offer | Create on-chain funding offer | DEP-10 |
| make_invoice | Create lightning invoice | DEP-10 |
| pay_invoice | Pay lightning invoice from deposit | DEP-10 |
| withdraw | On-chain withdrawal | DEP-10 |
| transfer_lock | Lock funds for transfer | DEP-09 |
| transfer_complete | Complete a transfer | DEP-09 |
| balance_query | Query deposit balance | DEP-08 |
| cosign_update | Request co-signature on update | DEP-02 |
| cosign_offer | Request co-signature on offer | DEP-10 |
| cosign_invoice | Request co-signature on invoice | DEP-10 |
| partner_add | Add quorum member | DEP-05 |
| partner_join | Record quorum join | DEP-05 |
| request_route | Request cross-ledger route from courier | DEP-13 |
| confiscation_sign | Request co-signatures on every rung of a confiscation (dispute): `unsigned_rungs`, and `arms`, the manifest it was built from, `entries`, the entries it counts, and `attached`, updates a voter lacks (DEP-03 §Arm manifests), answered by `rung_signatures` (DEP-03 §Confiscation ladder), or refused with `lacks` or `attached` in the `result` | DEP-06 |
| forfeit_sweep_sign | Request co-signature on a forfeit-sweep TX (arm-and-reveal forfeiture) | DEP-06 |
| lottery_subset_attest | Request a recovery voter's signature on a revealer-subset lottery claim: params `unsigned_tx`, `sighash`, `subset` (participant pubkeys); the voter signs only the subset of reveals it observed, for that subset's winner | DEP-06 |
| issue_hold_invoice | Ask a bridge for a hold invoice against a wallet-supplied hash | DEP-10 |
| quote_invoice | Ask a bridge for a per-invoice pay quote | DEP-10 |
| ledger_history | Ask a member for a ledger's update history from a sequence | DEP-11 |
| exit_request | Submit a signed `ExitRequest` for rotation exit | DEP-20 |
| exit_cancel | Cancel a pending `ExitRequest` before the cutoff | DEP-20 |

### Response Format

```json
{
  "success": true,
  "result": { ... },
  "error": null
}
```

A request delivered twice, or retried, carrying an operation the operator has already accepted gets the original result, not an error (DEP-17 §duplicate delivery).

## Advertisements (Kind 39100)

Operators publish NIP-33 replaceable events advertising their terms. The `d` tag is the ledger_id, ensuring only the latest advertisement per ledger is retained. Content includes:

- `operator_pubkey` — the operator's protocol-level secp256k1 pubkey (33-byte compressed hex). This is the trust anchor: slashing, ledger updates' `operator_signature`, and on-chain custody all flow from this identity. Wallets MUST verify the advertisement's outer Nostr event signature against this key.
- `delegate_pubkey` — *(optional, since 2026-05)* the daemon's per-host **delegate Nostr key** (33-byte compressed hex). When non-empty, this is the pubkey wallets address Nostr-layer messaging to (NIP-04 DM recipient). The operator's protocol-level key never leaves the signer; the delegate handles everything else. Empty (`""`) on advertisements published by daemons that haven't been moved off the "operator key for everything" model — wallets MUST then fall back to `operator_pubkey` for messaging. See §Operator → Delegate Delegation below.
- Reserves amount (the deposit-capacity portion of the on-chain UTXO)
- Collateral amount (the security-bond portion; mirrors `collateral_amount_msats` from the ledger's most recent `LedgerOpen` / `QuorumBegin`)
- Fee schedules (periodic and transfer)
- Deposit limits (min/max)
- Access-control flags (whether `deposit_open` requires an attestation; allowed lightning-address domains)
- Relay URL
- Operator's observed Bitcoin chain tip at publish time (informational; clients that need a fresh tip SHOULD prefer the Kind 39101 price-oracle stream — see §Price Oracle below)
- `guarantees` — *(optional)* a machine-readable guarantee matrix that wallets route on. See §Guarantee Matrix below.
- `capabilities` — *(optional)* the operator's advertised DEP-16 capability set. See §Capabilities below.

Earlier drafts also carried `total_obligations` and `available_headroom`. Both were dropped — the operator can trivially inflate them with self-paid Lightning invoices, so they're not reliable trust signals. Wallets that need capacity information should either discover a courier already holding funds on this ledger, or trust the protocol invariant `reserves ≥ obligations` enforced by the quorum's co-signers.

Wallets discover operators by fetching Kind 39100 events from ledger relays.

### Guarantee Matrix

A guarantee matrix is a list of `(regime, amount-range, shape, honesty, time-profile)` rows. Wallets pick the row that matches the operation they're about to perform and route accordingly: an "online receive" path may demand `settlement_atomic`, falling back to `deterrence` only when nothing stronger is offered for the amount.

```jsonc
"guarantees": [
  {
    "regime": "transfer_internal",
    "min_msats": 0,
    "max_msats": 18446744073709551615,
    "shape": "settlement_atomic",
    "honesty": "operator_and_quorum",
    "time_profile": { "happy_path_blocks": 1, "worst_case_blocks": 6 }
  },
  {
    "regime": "invoice_receive",
    "min_msats": 0,
    "max_msats": 18446744073709551615,
    "shape": "deterrence",
    "honesty": "operator_and_quorum_and_ln",
    "time_profile": { "happy_path_blocks": 1, "worst_case_blocks": 720 }
  }
]
```

**Canonical regime names** (controlled vocabulary, open-ended for forward compatibility):

| Regime | Meaning |
|---|---|
| `onchain_credit` | Wallet sends bitcoin on-chain; operator credits the deposit after confirmations. |
| `onchain_withdraw` | Legacy operator-broadcast withdrawal (DEP-10 §Withdrawal): operator locks, pays from its own funds, appends a fulfil. No hash lock and no cosigner check of the paying txid. `shape: deterrence`, `honesty: operator_only`. Deprecated; not an obligation under DEP-20 and not slashable if refused. Wallets MUST NOT treat it as an exit guarantee. |
| `onchain_swap` | Wallet exits to an on-chain address by hash-locked swap (on-chain HTLC or PTLC) against a courier's external liquidity (DEP-20 §2). `shape: settlement_atomic`, `honesty: bridge_only`. The row carries the courier's advertised capacity. Absence means no fast on-chain exit; rotation exit (DEP-20 §3) is always available. |
| `invoice_receive` | Wallet receives a Lightning payment via the HTLC-bridge model (DEP-10 §Receive). The wallet picks any bridge offering this service (the operator itself, or any third-party deposit holder with an LN node), generates the preimage, hands the bridge only the hash. The bridge issues a hold invoice; the on-ledger `TransferLock` is structurally bound to the upstream HTLC. Always `shape: settlement_atomic`, `honesty: bridge_only` — the bridge cannot claim upstream without the preimage appearing in a cosigned ledger record. The operator advertising this row asserts that their ledger supports the bridge mechanic (when-supplied BOLT-11 aux verification in the cosignature flow — DEP-10 §"Bridge cosigner rules"); it does NOT mean the operator itself is the bridge. |
| `invoice_receive_legacy_deterrence` | Wallet receives a Lightning payment via the operator-held-preimage path (DEP-10 §"Offline receive"): operator's LN node holds the preimage and commits `InvoiceCredit` unilaterally. `shape: deterrence`, `honesty: operator_only`. Provided for offline-receive use cases (LNURL gateways, permanent-cold-storage deposits) where the wallet cannot come online during the HTLC window. Wallets seeking the atomic path MUST refuse operators that only advertise this row. |
| `invoice_pay` | Wallet pays a Lightning invoice via a bridge (DEP-10 §Pay). The wallet locks the (invoice amount + bridge service fee) to the bridge's deposit via a standard `TransferLock`; the bridge pays the invoice via LDK and `TransferCompletes` revealing the preimage. `shape: settlement_atomic` for the locking step; actual payment outcome still subject to LN reachability (lock times out and refunds if the bridge fails to route). Bridges set their own service fees per invoice or per published schedule; this DEP-04 row asserts the operator's ledger supports the bridge mechanic, not that the operator itself runs a bridge. |
| `transfer_internal` | Transfer between two deposits on the same ledger. |
| `transfer_courier` | Cross-ledger transfer via an HTLC/PTLC courier. |

**Shape** is one of:

- `settlement_atomic` — a quorum cosignature is required before the operator's commit; the credit and the receipt are tied together in a single signed update. Fraud requires a quorum collusion.
- `deterrence` — the operator commits unilaterally and the wallet's recourse is the fraud proof; uncredited-payment evidence triggers slashing post-hoc. One confirmed theft costs the operator their entire collateral, so the upside of stealing a single payment is bounded by what the payment alone produced.
- `advisory` — no protocol-level enforcement; reputation only. Used for operations the protocol doesn't otherwise gate (e.g. routing-policy choices on outbound Lightning payments).

**Honesty** is one of `operator_only`, `operator_and_quorum`, `operator_and_quorum_and_ln`, `operator_and_courier`, `bridge_only`. The `bridge_only` value (used by the HTLC-bridge `invoice_receive` row) means the only party whose honesty matters is the bridge the wallet selected — and even the bridge cannot steal, only refuse service, since its upstream claim is gated on the wallet's on-ledger reveal.

**Time profile** carries `happy_path_blocks` (expected wait under normal conditions) and `worst_case_blocks` (bounded wait under the degraded conditions this regime tolerates).

**Defaults and forward compatibility.** Operators MAY publish multiple rows for the same regime over disjoint amount ranges (e.g., `settlement_atomic` up to 1 BTC, `deterrence` above). Wallets MUST treat absence of the `guarantees` field as *"no commitment"* rather than *"no protection"* — older daemons published advertisements before this field existed. A wallet that doesn't recognize a regime name SHOULD skip the row and continue rather than abort. Adding new regime names is a non-breaking codec change.

**Trust path.** The matrix is signed by the operator's Nostr event signature, so a wallet who trusts `operator_pubkey` for the advertisement trusts the matrix. The matrix is a *promise*, not a *proof* — the protocol-level guarantees come from the deposit script, the quorum, and the slashing economics. A misadvertised matrix that an operator then fails to honor is itself a reputational signal but not directly slashable.

### Capabilities

The `capabilities` field projects the operator's DEP-16 capability set (see DEP-16 §capability) to three flat lists, so wallets can filter operators by the descriptor primitives they implement without reaching for the calculus directly.

```jsonc
"capabilities": {
  "obligations":  ["pk", "pk_h", "pk_any", "pk_threshold", "hashlock", "pointlock", "attest"],
  "state_preds":  ["older", "after", "amount_at_most", "destination_is", "balance_at_least", ...],
  "value_fns":    ["add", "sub", "mul", "div", "min", "max", "pct", "bps", "deposit_balance", ...]
}
```

Names use the canonical lowercase spec spelling — `pk_threshold` for the n-of-m signature obligation, `pointlock` for the PTLC primitive, `hashlock` for the four-hash HTLC obligation. Wallets compare with `contains`.

**Default semantics.** An empty `capabilities` (or its absence) means *"operator did not publish capabilities"*. Wallets MUST then assume only the protocol-mandated minimum (`pk`, `pk_h`, `hashlock`, `older`, `after`), in line with `CapabilitySet::minimum()` in the calculus. Wallets that need an extended primitive — most notably `pointlock` for PTLC courier routes (DEP-13 §"Courier PTLC pattern") — MUST verify the capability is advertised by every operator on the route before constructing descriptors that use it. An operator MUST NOT advertise a primitive that its request interface does not carry through: a `pointlock` that its `transfer_complete` (DEP-13) cannot open gives the recipient's secret away and pays nobody. Operators that don't advertise the capability refuse such descriptors at admission, so probing without checking burns capital on doomed locks.

**Trust path.** Same as `guarantees`: the operator's Nostr event signature attests the capability list. A misadvertised capability that the operator then rejects at admission is a wallet-side error that recovers gracefully (the wallet falls back to HTLC, or picks a different operator); the protocol-level safety isn't at risk.

## Operator → Delegate Delegation

A two-key model separates the operator's *protocol-level identity* from the daemon's *Nostr-layer identity*.

**The operator key** (`operator_pubkey`) is the trust anchor. It signs:
- The advertisement's outer Nostr event signature (Kind 39100)
- The `operator_signature` inside every `SignedLedgerUpdate` (Kind 9100 content), and the outer Nostr event signature of the node's own updates, challenge answers and arm manifests (Kind 9112; §Wallet trust path, step 1)
- Cosignatures on other operators' ledgers (when this operator is a quorum member)
- Invoice cosignatures (the operator's half of a co-signed BOLT11 attestation)
- DEP-04 subkey attestations

In a deployment running `deposits-signer` (out-of-process signer holding the operator seed), this key never leaves the signer. The daemon talks to the signer over a local Unix socket and receives BIP-340 signatures back over the wire.

**The delegate key** (`delegate_pubkey`) is the daemon's per-host Nostr identity. It signs:
- Kind 9100 events that carry another operator's update, when the daemon passes one on (outer Nostr event signature only)
- All Nostr-layer DM envelopes (NIP-04 / NIP-44 encrypt + decrypt; the daemon decrypts inbound DMs to its delegate npub)
- Gift-wrap envelopes (Kind 1059 outer)

The delegate key is held in process by the daemon and persisted under the daemon's data directory. Compromise of the daemon's host leaks the delegate key but **not** the operator key — slashing-equivalent fraud is structurally unavailable to an attacker who has only the delegate.

**Who sent a request.** A request's sender is the key that signed its event. For a gift-wrapped one it is the key that signed the seal (Kind 13), and a receiver MUST refuse a rumor whose `pubkey` is another: the rumor is unsigned, so that field is whatever the sender wrote (NIP-59). An operator MUST take requests that change a ledger's quorum (its members, its `QuorumBegin`, its ruleset) only from its own key or an admin it has authorised.

**Who may ask.** Every action a node answers has a class, and a node MUST refuse an action it has not classified.

- *The operator's word.* Actions that credit a deposit without evidence of a payment, change the quorum, open, drop or advertise a ledger, or move the operator's funds: only the operator's key or an admin it has authorised. Anyone can send a signed event again, so a node MUST act on one such request (one event id) at most once, across restarts, and MUST refuse one signed more than a bounded time ago (deposits-rust: 600 seconds, either way). cl-deposits takes none of these from the relay.
- *The ledger's operator, asking its quorum.* `cosign_update` and `cosign_invoice` carry nothing the operator signed (the operator signs an update over its cosignatures, after it has them), `cosign_offer` the operator's signature on the offer, which the member verifies too and no delegate can make (DEP-10). A cosigned offer or invoice is evidence of the operator's debt (DEP-06, DEP-10); a member that cosigned a stranger's update at the ledger's next sequence may have no signature left for the operator's own there (DEP-05 §Lifecycle), and the ledger stands still. A member MUST answer only the ledger's current operator: the sender is its key, or the request carries `["v", <operator's x-only key>]` and `["va", <sig>]`, where `sig` is the operator key's BIP-340 signature of `SHA256("nostr301:" || sender's x-only hex)`, the attestation of §Subkeys. A daemon that sends with a delegate key attaches both. The current operator is the one of the chain the member's replica holds once it has taken the request's `previous_updates` and caught up: after a custody change, the custodian. A `consent_request` is taken on the same terms from the operator it names (`operator_pubkey`), since a consent is written on the member's own ledger (DEP-05 §Joining).
- *A depositor.* Operations that spend or move a deposit carry its witness, bound to one use (DEP-17), whoever sends them.
- *Anyone, on evidence.* A member asked to sign a transaction rebuilds it from the ledger's history and signs only its own rebuild. It MUST NOT sign a digest it did not compute.
- *Anyone.* Reads, and the ways to open and fund a deposit.

Vector: `request_auth.json` (which requests a member takes from the operator only, and whose word a request is).

### Wallet trust path

A wallet holds a ledger id, which is derived from the `LedgerOpen` of the operator that opened the ledger (its key, its reserves address and its genesis block) and so commits to it. To interact with that ledger:

1. Build the ledger's chain from the Kind 9100 events under its tag (DEP-02 §Co-signing, A reader without a replica). Its operator is the one the chain ends with: the opener, or the custodian a `DisputeAcquire` on it names. The outer Nostr signature of a Kind 9100 event proves nothing about the ledger and need not be the operator's or its delegate's (anyone may republish an update); the update's own signatures are what is checked. A node MUST publish the updates it signs itself, whatever their type, in events signed by its operator key all the same: a reader that a flood keeps from reading to the end asks for a member's updates by that key (DEP-19 §6, DEP-06 "A read cut short found nothing out"), and knows no other. One that published under another key before MUST publish again, once, every `DisputeEnter` and `DisputeArmed` it signed, whatever became of the dispute (nothing ends the time in which a member can be reported for sitting it out), also where it has since dropped the fork because it won the custody, and SHOULD the newest `QuorumBegin` of each ledger it operates. It need not send one beside which it signed another update of that ledger at the same sequence, or one it signed while it operated the ledger: the first proves an equivocation, and neither was ever a dispute (DEP-06 §Enter).
2. Fetch the advertisement: `kind=39100, author=operator_pubkey, #d=<ledger_id>`, and take only one the operator's key signed. Anyone can publish an advertisement under a ledger's tag, naming any operator, delegate, fee or block height, and the newest is not the operator's.
3. Read `delegate_pubkey` from that advertisement. If empty, the operator's key is the messaging key (legacy fallback).
4. For NIP-04/44 DMs: encrypt to `delegate_pubkey`. Decrypt inbound DMs from the operator with `delegate_pubkey` as the sender.
5. A response (Kind 20102) counts only if it is signed by the operator's key, by that delegate, or by a key the response itself carries the operator's delegation for (below) (for a gift-wrapped response, the seal). A response is matched to its request by the request's event id, which is public the moment the request is: without this check anyone on the relay answers for the operator. A response from any other key MUST be dropped as if it never came, and MUST NOT end the wait for the operator's. A request addressed to an agent (a courier, a bridge: a `p` tag) is answered by that key alone.

**Delegated responders.** An advertisement is the wrong place for a wallet to depend on: a ledger just opened, imported or acquired has none until its operator publishes one, an operator may choose not to advertise a ledger, and a relay may have lost the advertisement or withhold it. In each case every wallet dropped the node's answers (step 5), and before 2026-12 reported a timeout. So a node that answers with a key other than the ledger's operator key MUST carry, in each response, the operator's word for that key: the response's JSON has a member `delegation`, a Nostr event of kind 9115 signed by the ledger's operator key, with tags `d` = the ledger id (64 hex), `p` = the responding key (x-only hex) and `expiration` = a unix time (decimal), and empty content. It is valid from its `created_at` to its `expiration`. A node issues it for one hour and issues a new one once half of that has gone. A wallet takes a response signed by key K when the `delegation` it carries is a valid event of that kind, signed by the operator the wallet's own reading of the chain ends with (step 1), whose `d` is the ledger it asked about, whose `p` is K, and which is valid by the wallet's clock: it carries an `expiration`, at most 24 hours after its `created_at` (a longer one is refused whole), and the wallet's time lies between the two, allowing 300 seconds either way. Nothing else about the event is read. The event is not published: it says only what the responding node proves by answering, it does not advertise the ledger, and since it is checked against the chain's operator it follows a custody change (a custodian's node signs its own; the ousted operator's word no longer counts) and a new delegate key (the node signs a new one). It expires, because the operator's node is the only thing that renews it: a delegate key that leaked and was replaced answers for the operator for at most the rest of the hour its last delegation had (a wallet with a slow clock: five minutes more), and never again once the node signs for the new key only. A wallet that has no proven operator (below) takes no delegation.

**When the advertisement and a delegation name different keys.** Both are the operator's word, and a wallet takes an answer signed by either key: the delegate its advertisement names (step 3), and the key a valid delegation in the answer names. They differ honestly when a node has just changed its delegate key and its advertisement on the relay is the old one, or the relay returned an old advertisement. The two do not age alike. A delegation dies at its expiration. An advertisement does not: a wallet takes the newest one the operator signed that its relays return, so a relay that withholds the newer advertisement keeps an old delegate alive for that wallet. An operator that replaces a delegate key because it leaked MUST therefore publish a new advertisement at once, and a wallet SHOULD ask more than one relay for it. The delegate key in an advertisement also remains the key a wallet encrypts a request to (step 4); a wallet that took an answer on a delegation naming another key MAY encrypt its next request for that ledger to that key instead.

**An answer not taken is not a timeout.** When a wallet's wait ends and the only answers it saw were signed by keys it does not take (not the operator's, not a delegate the operator's advertisement names, no valid delegation carried), it MUST say that an answer came and why it did not count, naming the key, and not report a timeout. This tells the user nothing an observer of the relay does not see. Vector: `delegated_response.json`.

A wallet that cannot build the chain does not know the operator. It MAY still ask what changes nothing (a balance, a quote) of whoever the newest advertisement names, and MUST show the answer as unverified; it MUST NOT send a request that moves value.

### Why this isn't NIP-26 / DEP-04 subkey attestation

NIP-26 delegated event signing and the existing DEP-04 subkey-attestation pattern (Kind 10301) are *wallet-side* mechanisms — a user delegates from a long-lived account key to ephemeral subkeys. The operator → delegate split here is *operator-side* and uses the advertisement itself as the delegation document: the operator's signature on the advertisement carries the delegate pubkey in the content, so the trust path is "wallet trusts operator → operator endorses delegate." A separate Kind 10301 attestation event would be redundant.

### Backwards compatibility

Older wallets that don't read `delegate_pubkey` will treat the advertisement's event author as the operator's messaging identity. This works as long as the daemon's `self.keys` is the operator key (operator-key-for-everything mode). Once the daemon switches to delegate-key-for-Nostr (this commit's follow-up), the advertisement still authors as `operator_pubkey` (signed by signer), but Kind 9100 events author as `delegate_pubkey`. Older wallets filtering Kind 9100 by `author=operator_pubkey` will miss them and need to follow the delegation. Operators rolling forward should publish a transition advertisement with both keys' addresses available before flipping.

## Bridge Advertisements (Kind 39104)

Lightning ↔ ledger bridges advertise via NIP-33 replaceable events on the ledger relay, mirroring the courier advertisement pattern (Kind 39102). The `d` tag is the bridge's pubkey, enabling per-bridge replacement.

```json
{
  "bridge_pubkey": "<hex>",
  "network": "bitcoin",
  "ledgers": [
    {
      "ledger_id": "<64 hex>",
      "deposit_id": "<32 hex>",
      "balance_msats": 500000000,
      "lock_type": ["htlc", "ptlc"],
      "receive": {
        "fee_fixed_msats": 100,
        "fee_rate_bps": 30,
        "min_amount_msats": 10000,
        "max_amount_msats": 100000000,
        "hold_window_blocks": 120
      },
      "pay": {
        "fee_fixed_msats": 200,
        "fee_rate_bps": 50,
        "quote_endpoint": "<optional Nostr DM action>"
      }
    }
  ]
}
```

- `ledgers` — one entry per ledger the bridge can service. The bridge holds a deposit on each.
- `receive` — pricing for inbound bridging on that ledger (wallet receives via bridge's BOLT-11 → bridge's TransferLock). `fee_*` is the bridge's service margin, captured via the BOLT-11 spread; published as a flat schedule for amounts in `[min_amount_msats, max_amount_msats]`. `hold_window_blocks` is the bridge's typical hold window — how long the wallet has to reveal the preimage on-ledger before the parked HTLCs (and the bridge's TransferLock) time out. Set by the bridge's LN implementation (DEP-10 §"Hold windows": LND/CLN bridges ~120+, LDK bridges ~18); wallets MUST pick a bridge whose window comfortably exceeds their expected reveal latency.
- `pay` — pricing for outbound bridging on that ledger (wallet TransferLocks to bridge → bridge pays the BOLT-11). `fee_*` is the bridge's published baseline. If the bridge prefers per-invoice quoting (because routing variance is high), `quote_endpoint` names a Nostr-DM action wallets can hit to request a fresh quote per BOLT-11 — analogous to `request_route` for couriers (DEP-13).
- `lock_type` — `htlc` always; `ptlc` only when both the bridge's deposit operator and the wallet's operator advertise the `pointlock` capability in Kind 39100. Wallets that need PTLC privacy MUST verify the capability on both ledgers before selecting a `ptlc`-advertising bridge.

The protocol does NOT enforce that a bridge's published `receive`/`pay` schedule is honored — bridges are peer services, not protocol-attested ones. A bridge that publishes one price and quotes another loses business, but the wallet's only protocol-level recourse is the timeout-and-refund failure mode of any unanswered `TransferLock`. Wallets SHOULD prefer bridges with consistent published schedules over those that always per-invoice-quote (lower trust friction), and SHOULD aggregate reputation signals across multiple bridges per ledger.

The cosigning quorum's role on bridge ops is structural (standard TransferLock conformance always; timeout-ordering and completion-script binding when the submitter attaches the BOLT-11 as aux data in the cosignature request — see DEP-10 §"Bridge cosigner rules") — they do NOT verify the bridge's published prices against the lock, since prices are market-set and not part of the protocol fee surface.

### Bridge request envelopes

Bridges are addressed the same way couriers are: Kind 20101 requests with a `p` tag carrying the bridge's pubkey, answered by Kind 20102 tagged with the request event ID. Two actions:

**`issue_hold_invoice`** (wallet → bridge, receive direction — DEP-10 §Receive step 1):

```json
{
  "ledger_id": "<64 hex>",
  "deposit_id": "<32 hex>",          // wallet's deposit to credit
  "amount_msats": 250000,            // X — what the wallet wants to receive
  "lock_type": "htlc",               // or "ptlc"
  "payment_hash": "<64 hex>"         // H = sha256(r); wallet keeps r
}
```

For `lock_type: "ptlc"`, `payment_point` (66 hex, compressed) replaces `payment_hash`. Response:

```json
{
  "success": true,
  "result": {
    "bolt11": "<invoice for X + service_fee + transfer_fee>",
    "service_fee_msats": 1300,
    "transfer_fee_msats": 600,
    "hold_window_blocks": 120        // measured/typical; informational
  }
}
```

The wallet checks the amount math against the bridge's advertised schedule before handing the BOLT-11 to the payer. The bridge MUST refuse hashes it has seen before (re-using `H` across invoices would let an old on-ledger reveal settle a new HTLC). The same request again (the same ledger, deposit and amount) while its invoice is unpaid is no re-use: the bridge MAY answer it with the invoice it has, so that a wallet whose answer was lost can go on.

**`quote_invoice`** (wallet → bridge, pay direction — DEP-10 §Pay step 1):

```json
{
  "ledger_id": "<64 hex>",
  "bolt11": "<the external invoice the wallet wants paid>"
}
```

Response:

```json
{
  "success": true,
  "result": {
    "bridge_deposit_id": "<32 hex>",   // lock destination
    "service_fee_msats": 2100,          // bridge margin incl. expected routing
    "quote_expiry_secs": 120,
    "min_lock_window_blocks": 119       // bridge ignores locks with shorter T_ledger (DEP-10 §Pay)
  }
}
```

The quote is advisory (the bridge's signature is not on it — see DEP-10 §Pay: the bridge's risk is its own routing exposure, and a wallet that locks a different total simply won't be served). Carrying the BOLT-11 in the request is what later lets the bridge recognize the lock: it indexes pending quotes by the invoice's payment hash and matches the arriving `TransferLock.completion_script` against it.

**Operator-led variant.** The same `quote_invoice` request, addressed to the **operator** (`#l =` the wallet's own ledger) rather than a bridge, pre-flights an operator-direct pay (DEP-10 §"Operator-direct pay"). The operator runs a real routing-fee estimate against its own LN node (LND `estimateroutefee`, CLN `getroute`, LDK `find_route` over its graph — no HTLCs sent) and breaks the response out so the wallet can fund a precise `InvoiceLock.fee`:

```json
{
  "success": true,
  "result": {
    "invoice_amount_msats": 200000,
    "routing_estimate_msats": 850,     // real estimate (no send); flat 1% fallback if unavailable
    "margin_msats": 400,               // operator's invoice_fee_bps × amount
    "total_fee_msats": 1250,           // routing_estimate + margin
    "estimation": "real",              // "real" | "heuristic" (estimator unavailable)
    "quote_expiry_unix": 1700000000
  }
}
```

`estimation: "heuristic"` signals the backend couldn't produce a real estimate (e.g. an LDK sidecar without the route-estimate endpoint), so `routing_estimate_msats` is a flat 1%-of-amount fallback and the wallet SHOULD buffer more. The wallet funds `InvoiceLock.fee = total_fee_msats` plus a safety buffer (the graph estimate is optimistic vs live liquidity) and signs it into the dep-16 preimage. As with the bridge variant the quote is advisory — the operator's routing cap on pay (= the locked `fee`) is what actually bounds the spend, and an under-funded route just fails and refunds.

## Price Oracle (Kind 39101)

Operators publish a NIP-33 replaceable event (`d`=`btcusd`, kind `39101`) carrying the BTC/USD spot price and the publisher's observed chain tip:

```json
{
  "pair": "BTCUSD",
  "price": 67234.50,
  "block_height": 901234,
  "timestamp": 1746547200
}
```

- `pair` — currency pair. Reserved for future expansion; only `BTCUSD` is currently published.
- `price` — BTC/USD spot price the operator observed (operators MAY source this from any oracle of their choice; clients SHOULD aggregate across operators rather than trust a single publisher).
- `block_height` — *(since 2026-05)* the publishing operator's observed Bitcoin chain tip at the moment of publication. `0` means the publisher didn't include one (older daemons). Wallets ignore `0` and pick the highest non-zero value across all observed publishers.
- `timestamp` — the operator's wall clock at publish (UNIX seconds). Non-load-bearing — Nostr's `created_at` is the canonical event time.

The chain-tip piggyback lets light clients (browser wallets, gateways, explorers) learn the current Bitcoin height without running a node or polling an external block explorer. It is *not* a consensus-critical feed — clients use it for liveness checks (quorum-freshness, lock-timeout sanity) where being a few blocks stale is harmless. Anything that needs a tamper-evident height (e.g. fraud-proof verification) MUST anchor against an actual block hash, not this field.

Wallets sample multiple recent events (typical limit: 5–10) and use the highest `block_height` seen, breaking ties by `created_at`. A single bad publisher cannot drag the tip backwards because `block_height` only ratchets up.

## Wallet Pre-Open Quorum-Freshness Check

A deposit opened against an operator whose quorum has lapsed is unrecoverable through the normal cosign path — the operator can no longer assemble a majority cosignature, and the wallet has no protocol-level recourse short of dispute. Wallets MUST therefore refuse to open new deposits on an operator whose quorum has expired, and SHOULD warn when expiry is imminent.

The check uses two pieces of data already on the wire — no new operator-published field is required:

1. **Quorum expiry block** — the `quorum_expiry` field (TLV type 86, see DEP-02 §TLV Field Tags) of the most recent `QuorumBegin` (op discriminant 12, see DEP-02 §LedgerOperation discriminants) in the target ledger's Kind 9100 stream. If the ledger has no `QuorumBegin` on record, the operator hasn't activated a quorum yet and the wallet MUST refuse: there is no cosign path at all.

2. **Chain tip** — the highest `block_height` observed on a recent Kind 39101 price-oracle event (see §Price Oracle above).

Decision rule:

| Condition | Wallet action |
|---|---|
| no `QuorumBegin` on the ledger | refuse to open |
| `tip ≥ quorum_expiry` | refuse to open (operator's quorum is past the expiry block) |
| `quorum_expiry - tip < 144` blocks | warn but allow (≈ 1 day of headroom remaining) |
| `quorum_expiry - tip ≥ 144` blocks | proceed |
| `tip == 0` (no price feed observed) | skip the chain-tip half of the check; the QuorumBegin presence check still applies |

Both inputs are fetched independently of the operator's own Kind 39100 advertisement. The advertisement's `current_block` and `quorum_state` fields are operator-self-reported and replaceable — they remain in the ad for at-a-glance debugging but wallets MUST NOT use them for the freshness gate. The Kind 9100 `QuorumBegin` is co-signed by a quorum majority and the Kind 39101 tip is corroborated across the publishing operator set, so neither can be unilaterally forged stale-true by a single operator.

Explorer UIs that surface "quorum status" badges SHOULD use the same derivation so the operator's self-reported `quorum_state` cannot mask an actually-expired quorum.

## Conforming Wallet Checks

The protocol's guarantees to a depositor hold only if the wallet performs the following. A wallet that omits any of them can be defrauded without any protocol participant misbehaving provably.

1. Accept a ledger reply only with a strict-majority cosignature (DEP-05), verified against the active member set of the latest `QuorumBegin`.
2. Walk the ledger's hash chain from at least two relays and treat a gap as unknown, not as absence.
3. Apply the pre-open quorum-freshness check above, and refuse a ledger whose latest establishment update is non-conforming (DEP-19 §10).
4. Retain cosigned offers until credited or expired (DEP-11).
5. After a dispute, accept a new custodian only once the lottery claim transaction is confirmed (DEP-06 §Recovery).
6. Withdraw on any of: quorum size below that at opening, a `QuorumBegin` past `quorum_expiry`, an inactivity or expiry dispute, or a custody change to a quorum the wallet has not evaluated (DEP-19 §7).
7. Compare `created_at` on replaceable events against the last known version before honouring a subkey or advertisement change.
8. On return after absence, check the ledger for a `DormancyNotice` or `LedgerWindDown` naming the wallet's deposits; if migrated, locate the receiver ledger from the manifest, verify the credit under the same descriptor, and update the wallet's deposit list (DEP-20 §8–9).

These are requirements on wallet software; depositors are not expected to perform them.

## Wallet Identity and NIP-07

Wallets derive a Nostr keypair from their BIP-39 seed at derivation path `m/84'/0'/0'/0/0`. This key signs requests (Kind 20101) and verification events (Kind 25500).

Alternatively, wallets MAY delegate identity to a NIP-07 browser extension (`window.nostr`). When NIP-07 mode is active:

- Verification requests (Kind 25500) are signed by the extension
- The wallet key is retained for deposit operations (Kind 20101), which require the derived key
- Subkey attestation (Kind 10301) is disabled, since the wallet does not control the signing key
- The extension's relay list (`window.nostr.getRelays()`) is used for state sync

The choice between wallet key and NIP-07 is stored in wallet state and can be toggled in settings.

## Wallet State Sync (Kind 30078)

Wallets persist operational state (deposits, relays, key index) to Nostr relays using NIP-78 application-specific data events. The `d` tag is `deposits-wallet/state`, making it a parameterized replaceable event — only the latest version is retained.

Content is NIP-04 encrypted to the wallet's own pubkey (encrypt-to-self). In NIP-07 mode, `window.nostr.nip04.encrypt` is used; otherwise, the wallet implements NIP-04 directly (ECDH shared secret + AES-256-CBC).

The encrypted payload contains:

```json
{
  "network": "bitcoin",
  "relays": ["ws://..."],
  "ledgerRelay": "wss://...",
  "deposits": [...],
  "keyIndex": 3,
  "useNip07": false
}
```

The seed and mnemonic are never included — they are the key itself.

State is synced to both operator relays and identity relays (from NIP-07) with a 5-second debounce after local saves. On wallet import, state is restored from relays automatically.

## Domain Attestation (Kind 55502)

An external verification service publishes Kind 55502 events attesting that a Nostr pubkey controls a specific lightning address. The operator queries for these events during deposit access control (see DEP-08).

```json
{
  "npub": "npub1...",
  "lightning_address": "user@domain.com",
  "verified_at": "2026-01-15T12:00:00+00:00",
  "method": "nip05"
}
```

The event is authored by the verifier and tagged `#p` with the verified pubkey. Verification methods:

- **`nip05`**: The domain's `.well-known/nostr.json` maps the user to this pubkey. Free.
- **`challenge`**: The verifier paid random amounts to the lightning address and the user reported them correctly. Requires payment.

The verifier communicates with wallets via Kind 25500 (request) and Kind 25501 (response) ephemeral events. The wallet sends a verification request; the verifier responds with an invoice, challenge, or attestation result.

## Subkey Attestation (Kind 10301)

A root keypair signs attestations authorizing independent subkeys to act on its behalf. The attestation message is `SHA256("nostr301:<hex-subkey-pubkey>")`, signed with BIP-340 Schnorr.

Events signed by a subkey include:
- `["v", "<hex-account-pubkey>"]` — the account this subkey acts for
- `["va", "<hex-attestation-signature>"]` — proof of authorization

Kind 10301 (replaceable) manages the subkey set:

```json
{
  "inbox_keys": ["<hex-subkey1>", "<hex-subkey2>"],
  "revoked_subkeys": ["<hex-subkey3>"]
}
```

Revocation is a policy check — the attestation signature remains cryptographically valid, but verifiers MUST check the Kind 10301 event for revocations before trusting a subkey.

## Relay Tag Truncation

Kind 9100 events use a truncated 16-character prefix of the ledger ID in the `d` tag for relay-side filtering efficiency. The full 64-character ledger ID is encoded in the TLV content (tag 2, LEDGER_ID). Wallets and operators MUST use the full ledger ID from TLV when constructing requests — not the truncated tag value.

Kind 20101 request events carry the full ledger ID in the `l` tag.

## Offline Operation

Wallets need no persistent connections. They can go offline indefinitely and catch up by fetching Kind 9100 events from any relay that has them. The hash chain provides integrity verification — a wallet replays events and validates the chain regardless of when they were fetched.

## Related DEPs

- [DEP-02](DEP-02.md): Ledger update wire format (Kind 9100 content)
- [DEP-06](DEP-06.md): Fraud proof broadcast format (Kind 9101 content)
- [DEP-12](DEP-12.md): Certified delivery (Kind 20101 wallet → member request, durable record via DeliveryEmbed on Kind 9100)

## References

- [NIP-01](https://github.com/nostr-protocol/nips/blob/master/01.md) -- Nostr event structure
- [NIP-04](https://github.com/nostr-protocol/nips/blob/master/04.md) -- Encrypted direct messages
- [NIP-07](https://github.com/nostr-protocol/nips/blob/master/07.md) -- Browser extension signing (`window.nostr`)
- [NIP-33](https://github.com/nostr-protocol/nips/blob/master/33.md) -- Parameterized replaceable events
- [NIP-78](https://github.com/nostr-protocol/nips/blob/master/78.md) -- Application-specific data
