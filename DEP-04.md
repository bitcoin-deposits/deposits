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
- The operator SHOULD compare its ledgers with what each of its relays holds, when it starts and again from time to time, and publish what is missing: every update of the ledger's chain, those from before it took the ledger over too. Only the operator does, or every member would add a copy.
- **A read that must be whole is by name** (2026-12-23). A relay gives its stored events newest first, a bounded number at once (500 on most relays; beacon 500 by default, 5,000 at most), and a reader goes on by time (`until`). NIP-01 has no cursor within one second, and NIP-45 `COUNT` can tell that a page was cut but not page past it; NIP-77 (negentropy) can list every id, but beacon and many public relays do not offer it, so nothing here needs it. Anyone can date events as it likes. So a read whose completeness decides something is made by author, once for each author whose events decide (the parties of the ledger, the disputants of the dispute), and capped per author: a full or crowded answer then hides only that author's own, at its own loss. What anyone can publish under a tag is read as far as it goes, is best effort, and never makes a read "not whole"; nothing waits for it. A read that did not finish is no answer, never "nothing there". A whole read asks with a limit, and an answer with as many events as the relay may give at once says more may exist. A relay a node reads MUST give at least 20 events per answer to any filter (decision 72; deposits-rust `RELAY_GIVES_AT_LEAST`, cl-deposits `*least-cap*`); a read that sees a relay give fewer, where more existed, is not whole (that read: an event dated in the past that arrives mid-read, or one its author deletes, looks the same, and anyone can send one, so no mark outlives the read). Beyond that nothing is assumed, nor the same cap for every filter or every time: a page shorter than asked and than 20 is all the relay holds there; one of 20 or more shorter than asked is followed by its oldest second asked for alone, and if that second holds 20 or more and no fewer than the relay gave this filter in one answer of this read, it may hold more than is seen and the read is not whole; what is older is read on, to an empty page (vector `relay_gives_at_least.json`; tests `read_whole_does_not_assume_a_relay_cap` at caps 1, 19, 20, 21, 99, 100, 500, `a_relay_cap_that_changes_or_differs_per_filter_is_not_trusted`, `fewer_than_a_relay_must_give_is_all_there_is`). Each named author is read by itself: one author's volume buries only its own. A replaceable event (one per author, or per author and `d`) read by its author is whole with the relay's `EOSE`: no cap cuts it. A reader never asks from past its own clock: a relay event's date is capped at now before it becomes a cursor. (Tests: deposits-rust `cut_read_tests` — `a_one_second_flood_leaves_the_update_walks_as_merge9_left_them`, `a_page_a_relay_capped_is_not_whole`, `reveals_by_author_first_and_no_answer_from_an_unheard_source`, `no_fault_from_a_dispute_read_that_did_not_finish`; armers `an_event_dated_ahead_does_not_move_the_next_fetch_past_now`, `a_republished_update_dated_ahead_hides_no_later_arm`.)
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
| 9111 | Spend Challenge | Durable | deposits-node | A `QuorumChallenge` update, tagged `l` = the challenged (spent) ledger: `{challenged_ledger_id, txid, anchor, update}` (JSON; `update` the challenger's signed update, base64 TLV, or, from a member that cosigned it, the cosign_data it signed (DEP-06 §Spend challenge); DEP-06 §Spend challenge) |
| 9112 | Challenge Answer | Durable | deposits-node | An answer to a spend challenge, tagged `l` = the spent ledger and `x` = the spend's `txid`: `{challenged_ledger_id, txid, anchor, updates}` (JSON; `updates` the answering signed updates, base64 TLV; DEP-06 §Spend challenge). An arm manifest adds `round` and `arms`, `[{armer, seq, digest}]` (DEP-03 §Arm manifests). An answer's signer adds `record`, its `QuorumChallengeAnswer` update (base64 TLV, DEP-06 §Spend challenge, decision 48); a member that cosigns one publishes its `updates` as an answer. Signed by the publisher's operator key |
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
| confiscation_sign | Request co-signatures on every rung of a confiscation (dispute): `unsigned_rungs`, and `arms`, the manifest it was built from (DEP-03 §Arm manifests), answered by `rung_signatures` (DEP-03 §Confiscation ladder) | DEP-06 |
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
- Operator's observed Bitcoin chain tip at publish time (informational; what a client does with it: §"The height a wallet goes by" below)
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

### Reading a long ledger (PROPOSED)

*Proposed, awaiting a ruling. Until then a wallet reads the whole chain (§Wallet trust path).*

To name a ledger's operator a wallet verifies its chain from the `LedgerOpen`. That grows with every payment the ledger ever made: on a ledger of 795,000 updates it took ten to fifteen minutes and gigabytes of memory, where the updates that decide whose the ledger is were 107. A wallet MAY instead read only those.

**What it reads**, by the tags of kind 9100 (`d` the ledger, `t` the operation, `n` the sequence):

1. The custody updates: `t` in 1, 12, 43, 44, 45, 46, 54, 55, 56, 57, 60, 106, page by page to the end. An update by a key that no update read so far seated (in a `QuorumAddMember` or `QuorumBegin`), and that is not the ledger's opener, is dropped before its signatures are checked.
2. The newest 100 updates of its opener and of each author of a `DisputeAcquire`, asked for by the nostr keys that sent that author's custody updates, each key apart. An update need not be sent by its author's own key.
3. The update a dispute stands on, by its sequence, where it is none of these.

Relays cap an answer. When one second holds more than a relay hands out, which anyone can bring about, the wallet asks again for what the keys already known to send this ledger's updates sent, and gives up if that is cut short too. What several relays return is taken together: a relay can add to a reading or leave something out of it, and only together can they hide an update.

**What it makes of them.** From the `LedgerOpen` that derives the ledger's id, it folds the custody updates in order on a state without balances. Each must be authentic, by whoever may write it there, and cosigned at its tier by the quorum in force before it, exactly as on the whole chain. Two at neighbouring sequences must link by `previous_hash`. So must everything written without cosigners: a dispute fork, and a custodian's updates up to its first `QuorumBegin`. A dispute counts when it reaches a `DisputeAcquire` and stands on an update of the operator's that the quorum cosigned. Where several do, they rank as on the whole chain: the one with an acquire, then the one that reaches higher.

There is **no reading**, and the ledger is unverified, when:

- two different custody updates at one sequence are both cosigned;
- the newest of its operator's updates is signed by a key the quorum read does not seat, or by a majority of that quorum after its term. A copy of an update with a key's parity byte flipped is not such an update: it verifies and has the update's hashes, and it is that update (DEP-02, "Keys are compared by x"). A reader restores each key to its party's one form before it judges, and compares authors by x when it chooses what to fetch, so a relay that holds only the copies shows the same ledger;
- a member that is not the operator read began a quorum on this ledger, and its acquire or what its dispute stands on is not shown;
- the relays did not finish answering.

**A transfer** is read by its id: the `TransferLock` (`t` 70, the wallet's deposit in tag `i`) and any `TransferComplete` or `TransferFail` (71, 72) since it, each by the operator and cosigned by the quorum in force at its sequence. A lock with no settlement shown is pending. A wallet that cannot read all of the settlements since the lock MUST NOT call it pending, and "no such lock shown" is not "never made".

**What this does not prove**, and the whole chain does:

- That a payment is on the chain (found 2026-12-24; to be settled before this reading is ruled on). A payment is judged by the quorum in force at the sequence it claims, and nothing links it to the chain. At a sequence before the first `QuorumBegin`, or after a `DisputeAcquire` and before the winner has seated a quorum, that takes no cosigner: the operator alone makes up a `TransferLock` there, and a wallet that takes it for the other leg of its payment gives its secret for nothing. A quorum since replaced can sign one at a sequence of its own time. And a payment this reading does not find may still have been made. So a wallet MUST NOT reveal a secret, or sign a payment again, on this reading alone.
- That the payments are good. A `TransferLock` whose source had no funds, or whose depositor never signed, breaks a rule, and a reader of the whole chain takes it for absent. Here it counts if a majority of the quorum cosigned it. That majority can as well cosign a false balance or confiscate the vault, and what it signed is evidence against each of them (DEP-06).
- That no custody update is missing between two that are not neighbours. The later one's cosigners vouch for it. One that nobody shows is noticed by the rules above when the ledger went on after it, and not otherwise. A renewal that keeps the same members is noticed once they sign past the term they had.

Neither reading helps against a relay that hides everything since some moment: it shows the ledger as it was then. A wallet asks more than one relay.

A wallet SHOULD offer the whole-chain reading as well, where its user can wait for it and has the memory, and MAY keep what it came to. Vector: `vectors/custody_read.json`.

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
- `block_height` — *(since 2026-05)* the publishing operator's observed Bitcoin chain tip at the moment of publication, `0` when it gave none. Anyone can publish this event, so a wallet MUST NOT sign, or decide anything, by this height (§"The height a wallet goes by").
- `timestamp` — the operator's wall clock at publish (UNIX seconds). Non-load-bearing — Nostr's `created_at` is the canonical event time.

## Wallet Pre-Open Quorum-Freshness Check

A deposit opened against an operator whose quorum has lapsed is unrecoverable through the normal cosign path — the operator can no longer assemble a majority cosignature, and the wallet has no protocol-level recourse short of dispute. Wallets MUST therefore refuse to open new deposits on an operator whose quorum has expired, and SHOULD warn when expiry is imminent.

The check uses two pieces of data already on the wire — no new operator-published field is required:

1. **Quorum expiry block** — the `quorum_expiry` field (TLV type 86, see DEP-02 §TLV Field Tags) of the most recent `QuorumBegin` (op discriminant 12, see DEP-02 §LedgerOperation discriminants) in the target ledger's Kind 9100 stream. If the ledger has no `QuorumBegin` on record, the operator hasn't activated a quorum yet and the wallet MUST refuse: there is no cosign path at all.

2. **Chain tip** — the height the wallet goes by (§"The height a wallet goes by" below).

Decision rule:

| Condition | Wallet action |
|---|---|
| no `QuorumBegin` on the ledger | refuse to open |
| `tip ≥ quorum_expiry` | refuse to open (operator's quorum is past the expiry block) |
| `quorum_expiry - tip < 144` blocks | warn but allow (≈ 1 day of headroom remaining) |
| `quorum_expiry - tip ≥ 144` blocks | proceed |
| the tip rests on the operator's word alone | proceed as above, and say that the operator says so: its word can show that the quorum ended, never that it has not |

The `QuorumBegin` is co-signed by a quorum majority. The advertisement's `quorum_state` is the operator's own word and replaceable: wallets MUST NOT use it here.

### The height a wallet goes by

A wallet needs the chain's height for the `expiry` of what it signs (DEP-05 §Operation expiry window), for the `timeout_height` of a lock, and for the check above. A false one does more than have a request refused. An operation whose `expiry` is far off is taken as soon as the quorum's window comes to reach it, or at once by a quorum that recorded no window; so whoever kept the request of a payment that "failed" can have it carried out months later, after the depositor has paid another way.

- **Floor:** the `block_height` of the newest update on the ledger's verified chain. Its quorum signed it, within a few blocks of the tip.
- **Past the floor:** an explorer or node the user configured; where there is none, the ledger's own operator: its signed answer to a `balance_query` of the wallet's own, with a random `ask` (DEP-08), else its advertisement's `current_block` if the advertisement's `created_at` is within 20 minutes of the wallet's clock either way. A relay can serve an old advertisement, really signed, and its block is old: an advertisement never outweighs the answer, and an older one tells nothing. Where the height a wallet goes by only an advertisement told, a lock must have 12 blocks left past it, not 6, before the wallet gives up its secret to go on with it (§What is sent once): the height is up to 20 minutes old, and the blocks mined since come on top. A refusal names who told the height and how to give a better one (a height the user gives, or an explorer). A relay that withholds the operator's answer then costs a refusal at worst. What is left: 20 minutes that bring more than 6 blocks, which is rare, leave less than the 6 to land. Never another publisher's word, and never another ledger's operator's.
- **Ceiling:** no `expiry` is signed past the `quorum_expiry` in force. Past that height the quorum signs nothing but a new quorum (DEP-05), so nothing is signed for the ledger either.
- **None known:** nothing is signed. An `expiry` of `u32::MAX` is never signed.

**A lock to reveal against.** A wallet that gives up a secret for a lock first finds the lock on the ledger's verified chain: to its own deposit, behind its own hash or point, for at least the agreed amount. The lock must still be open when the completion lands, so its `timeout_height` must be at least 6 blocks past the height the wallet goes by. Two things bound that height:

- The newest update of the chain may be days old on a quiet ledger, and says only that it is *at least* that height.
- The ledger's operator gains by a reveal that comes too late: it returns the lock and has the secret. Its word may raise the height here, never be the proof that there is time.

So the wallet asks an explorer or node the user configured. Without one it may reveal only a secret it made itself within the last hour, by its own clock, since no lock for a secret is older than the secret; the `timeout_height` must then be 12 blocks past the highest height known (6 to land, 6 that members tolerate, §Block height and hash of DEP-02), and one more for every ten minutes since the secret was made. Otherwise it does not reveal, says so, and asks for an explorer. Keeping the secret costs a wait until the lock is returned; giving it up too late costs the payment.

Where a party holds a lock on one ledger for a lock of its own on another, it compares the two `timeout_height`s with each other: they count the same blocks.

**A request nobody answered** is not a payment that failed. Whether it was paid, the wallet says off the verified chain. That it was not, it says in three cases:

- the chain shows it returned;
- the chain shows every update up to past the operation's `expiry`, and not the operation;
- it is a lock that only the wallet's own secret completes, and the wallet has told nobody the secret. Nobody can take the money then, whatever becomes of the lock. The lock can still land until the operation's `expiry`, and then holds the money until its `timeout_height`: the wallet says both heights.

**Trying again.** One secret opens every lock behind its hash, so a second lock for the same payment hash is a second payment, whoever asked for it. A wallet signs one only when the first has come to nothing: the chain shows it returned, or shows every update up to past its `expiry` and not the lock. An operator's or a bridge's word that the payment failed is not that. Until then a further try sends the request that was signed the first time; the ledger takes it once. The wallet therefore stores the signed request before it sends it, and when it has no record (it was restored) it looks for such a lock on the paying ledger's verified chain.

- *Other terms.* A further try may need another fee, amount or route. As long as the ledger has not taken the first request, the new one takes its place: from the same deposit, with the same `nonce`, the same `expiry` and, for a transfer, the same `transfer_id`. A ledger takes one of the two, because it refuses the second operation with a nonce it has accepted (DEP-17 §nonce and expiry), and an operator that commits both, with the members that sign for it, is convicted by the two. A nonce or an expiry of its own would make it a second payment.
- *A list that was lost, and a chain cut short.* A relay may serve a chain that ends before the first lock, and a restored wallet cannot see that. So it asks the operator how far the ledger goes (`balance_query`, DEP-08), and signs nothing new unless the chain it verified reaches there. And it takes the nonce from the payment itself, so that the same wallet signs for the same payment with the same nonce, list or no list: the first 8 bytes, big-endian, shifted right by one bit, of HMAC-SHA256 under the deposit's private key (the one of the two whose public key has an even Y) of `"deposits/wallet-nonce/v1" ‖ network ‖ 0x00 ‖ ledger_id ‖ n (u32, big-endian) ‖ pays`. `pays` is `hash <payment hash, hex>`, `withdraw <msats> <address>` or `exit <msats> <scriptPubKey, hex>`, and `n` counts from 0 to the first nonce that neither the chain nor a kept request that is still open has. The key is secret, so nobody else can tell a nonce or use it up. Vector: `wallet_nonce.json`.
- *A secret the wallet makes up.* A transfer to a deposit has no hash until the wallet makes up its secret, and a secret made at random for each try makes each try a second payment. So the secret comes from the payment too: HMAC-SHA256 under the paying deposit's private key (the one of the two whose public key has an even Y) of `"deposits/wallet-secret/v1" ‖ network ‖ 0x00 ‖ ledger_id ‖ destination deposit_id (16 bytes) ‖ amount in msats (u64, big-endian) ‖ n (u32, big-endian)`. Its hash is the payment hash, and the rules above apply to it: the same transfer asked for again is that payment, list or no list, and once it is paid, its secret is out and nothing is locked behind it again. `n` is 0 for the first payment of this amount to this deposit; another is made when the user says so, and numbered by the user (the wallets' `--again N`), not by the wallet's list, so that it too is the same payment when it is asked for again and the list is lost. The payee learns the secret of each payment it is paid, and from those it can tell nothing of another's: that takes the deposit's private key. The secret is therefore made from nothing but that key and the payment's terms, never from anything the payee or a relay sees. Vector: `wallet_secret.json`.
- *What has no hash.* A withdrawal or an exit for the same amount to the same address as one that is open may be the same payment or a second one, and only the user knows. The wallet refuses it, and makes another when the user says so.
- *How long a lock holds the money.* A lock of the wallet's holds the money for at most 288 blocks (about two days) past the tip, unless the user allows more, whoever asked for the lock.

**A key for each ledger.** Before ruleset v10 what a deposit signs does not name the ledger. Ledgers are public, so an operation signed for one is valid on every other ledger where the same key has a deposit, and anybody can take it there. A wallet uses a key on one ledger only, and one seed or key file on one network only. One that finds a key of its own on two ledgers says so before it signs with it.

**What a payment may cost.** A courier, a bridge and a maker name their own price. The wallet signs nothing that costs, with the ledger's own fee, more than the user allowed; where the user said nothing, more than 5% of the payment or 10 sats, whichever is more. Vector: `fee_limit.json`.

**Advertisements.** What a ledger can do and what it charges a wallet takes only from an advertisement signed by the operator the verified chain names. Anyone can publish one under any ledger's tag.

Explorer UIs that surface "quorum status" badges SHOULD use the same derivation so the operator's self-reported `quorum_state` cannot mask an actually-expired quorum.

### What a wallet warns of in a quorum

Nothing in a ledger's validity says whom a `QuorumBegin` may seat, beyond the cosignatures it carries (decisions 59, 60 and 62 are open). A wallet SHOULD say, before anything that moves or shows money on the ledger, what the quorums on its verified chain give cause to think about. It refuses nothing for them, and the ledger is as it reads. For each `QuorumBegin`, in sequence order:

- **One party seated twice** (`seated_twice`): two of its members share an x-only key (02x and 03x). The vault's script counts one signature in both slots, so that party holds two votes and may meet a tier alone.
- **The custodian's own key** (`custodian_seated`): a member has the x-only key of the `QuorumBegin`'s author. The custodian votes in its own quorum.
- **A seat nobody can show was agreed to** (`unconsented`): a member that is not of the quorum before it, by x-only key, whose latest `QuorumAddMember` since that quorum, by the same author, lacks a consent and a member-response that verify: the consent (46) under the member's x-only key over SHA256("COLLATERAL_CONSENT" ‖ the author's 33-byte key ‖ the ledger id as ASCII hex), and the member-response (288) naming the member, the author and the ledger, its signature (290) under the member's key over its tagged hash `deposits/quorum-member-response/v1`. Its node may not know it is seated, or the key may be the author's own.
- **A winner's strangers** (`winner_strangers`): on a custodian's first `QuorumBegin` after a `DisputeAcquire`, more than half of its members are keys no earlier `QuorumBegin` of the ledger seated and no operator of it held.

- **A custodian alone** (`custodian_alone`): the chain ends in a `DisputeAcquire` no `QuorumBegin` followed. The wallet says "this ledger's custodian has not formed a quorum since block N, M blocks ago: your balance is held by one key", N the acquire's block and M counted at the height it goes by.

The wallet reads these off the chain it holds, its custody reading (§Reading a long ledger) or the whole, and reaches the same warnings in any order. They cost nothing to compute and need no ruling. They do not make a ledger safe: keys an author holds can carry consents that verify, and a winner's quorum of outsiders who consented is honest. What a warned depositor can do is §Withdraw (Conforming Wallet Checks, 6): only at the next rotation, which the warned quorum signs. Whether a wallet also refuses to pay into a quorum carrying the first three is a ruling not yet made; the wallets carry it as a switch that is off. Vectors: `seat_warnings.json`, `seat_consent_check.json`.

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
