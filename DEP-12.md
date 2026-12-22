# DEP-12: Delivery Escalation

## Abstract

This document specifies how wallets escalate unprocessed requests through quorum members, producing causally anchored evidence of delivery. When an operator ignores a wallet's request, the wallet can pay a quorum member to embed the request hash in their ledger, starting the `service_response_blocks` clock and creating evidence usable in a censorship proof.

## Problem

A wallet publishes a signed request (Kind 20101) to an operator's relay. The operator ignores it. The wallet cannot prove delivery — ephemeral Nostr events have no durability guarantee, no delivery receipt, and no causal ordering. The operator's defense is "I never saw it."

## Escalation Protocol

### Step 1: Direct Request

The wallet publishes a signed request (Kind 20101) to the operator's advertised relay(s). This is the normal flow defined in DEP-04. Most requests are processed here.

### Step 2: Quorum Member Delivery

The wallet sends the signed request to one or more quorum members via the standard Kind 20101 request kind defined in DEP-04, addressed to the member's pubkey rather than the operator's. The request body includes:

- The original signed request payload (whatever the operator was supposed to process)
- The wallet's payment commitment for the embedding (per-vbyte price the member advertised)

The member processes the request by:

1. Validating the request signature (proves it came from the deposit's descriptor owner)
2. Validating the payment commitment (typically a `TransferLock` or off-chain settlement against the wallet's deposit on the member's ledger)
3. Appending a `DeliveryEmbed` (disc 80) to their own ledger with the request hash
4. Returning a Kind 20102 response confirming the embed event id and ledger sequence

The `DeliveryEmbed` is a co-signed ledger update on the member's chain — broadcast to relays as a normal Kind 9100 ledger update. At the next co-signature the member provides to the operator's ledger, the member's `member_ledger_hash` will reference a state that includes the embedded request hash. The operator, by co-signing, proves they have seen a state that contains the delivery.

**Implementation status.** `LedgerOperation::DeliveryEmbed` (disc 80) and the operator/member-side `recovery embed-hash` CLI are wired today. The wallet → member request channel via Kind 20101 is the natural extension of the existing wallet → operator request flow but isn't yet plumbed end-to-end in the wallet code.

### What a member embeds (member policy)

Every embed is a cosigned update on the member's ledger, and a ledger nobody can read to its end protects nobody. Asked
for nothing in return, one stranger took a ledger to sequence 1,982 in minutes. So a member embeds, as its policy (none
of it is a ground for conviction, and the wire is unchanged), only what an honest wallet asks for:

1. **Of a ledger whose quorum it is in**, operated by `target_operator`. Else: `EmbedNotOurs`.
2. **The signed request comes along**, as `request` (the Kind 20101 event, as a JSON object). Its signature verifies,
   it is about `target_ledger_id` (its `l` tag), `request_hash` is the SHA-256 of its content's UTF-8 bytes, its action
   is a depositor's (`transfer_lock`, `transfer_complete`, `exit_request`, `exit_cancel`, `pay_invoice`), and its
   params carry the signed `operation` (base64, as a censorship proof needs it). Else: `EmbedRequest`.
3. **Its operator could serve it now**: the operation would conform at the member's tip on its replica of the target
   ledger, as one it would cosign. A request served meanwhile, or no longer servable as it stands (an expiry passed,
   a nonce taken, a balance spent), is refused with the reason: `EmbedNotConforming`. The wallet signs a fresh one.
4. **Once** per `request_hash` (`EmbedAgain`, naming the sequence it is at).
5. **Servable through the response window**: the operation's `expiry` (for a `transfer_complete`, its lock's
   `timeout_height`) is at least the member's tip plus the target ledger's `service_response_blocks` as its seated
   members declared them (DEP-05; 72 if none did), counted as at most 288 (DEP-05's cap: one member's declaration
   is no off switch for every escalation). A request that lapses sooner can be left to lapse unserved, and
   nothing would be owed for it. Else: `EmbedExpiry`, naming both blocks; the wallet signs a fresh one.
   *Whose request it is* decides the deposit every rule below charges (the budget, the floor, the first embed of the
   ceiling):

   | Action | Operation | Signed by, and charged to |
   |---|---|---|
   | `transfer_lock` | `TransferLock` | the payer: `source_deposit_id` |
   | `transfer_complete` | `TransferComplete` | the payee: the pending lock's `destination_deposit_id` (its script witness, not the payer, completes it) |
   | `exit_request` | `ExitRequest` | `deposit_id` |
   | `exit_cancel` | `ExitCancel` | `deposit_id` |
   | `pay_invoice` | `InvoiceLock` | the payer: `deposit_id` |

   (Review of 2026-12-22: a completion charged to the payer let a censor's empty sock, paid by the victim, spend the
   victim's room at every member by withholding its completions, and be paid afterwards.)
6. **Budgets**, counted from the member's own chain, a Batch's inner operations included (and a record of which
   deposit each embed was for, written and synced to disk before the embed is made), so that a restart does not
   reset them: at most 2 embeds for one source deposit in any 144 blocks. A refusal names the block from which there
   is room (`EmbedBudget: ... room from block H`, vector `request_budgets.json`). There is no budget per target
   ledger: one shared by its depositors is a pool its operator fills with requests of its own and so switches the
   feature off for the depositor it censors (review of 2026-12-22: twelve sock deposits of 1 sat filled every
   member's 24 and refilled them first the next window).
7. **The floor**: the source deposit held at least 1,000 sats (the member's to set) at every look the member took
   at it over the last 144 blocks. A member looks at every deposit of every ledger it cosigns at its tip, once a
   watch pass and again when asked to embed, and keeps on disk, with the floor, the height from which each held it
   (vector `embed_policy.json`, `aged_since` and `aged`). A look is a sample: the same sats are at one deposit at a
   time, so the deposits that held the floor through a window are funded by capital held that long, and the same
   1,000 sats moved from deposit to deposit age none of them. Else: `EmbedFloor`, naming the floor and, when the
   deposit holds it now, the block from which it will be old enough. A member that has just joined a quorum looks
   for a window before it embeds anything of its ledger.
8. **The ceiling**: the member's embeds stay at most 10% of its updates over the last 1,008 blocks, counting the one
   asked for (vector `embed_policy.json`, `ceiling`), except that a deposit's first embed of the 144 blocks is never
   refused for it. Else: `EmbedCeiling`. A depositor's first embed is therefore never crowded out: what refuses it
   is its own deposit's history (the floor, its 2) or the request's (served, lapsing, embedded already).

The wallet asks the next member on `EmbedBudget`, `EmbedCeiling` or `EmbedNotOurs`, whose budgets are its own.

**Who can cause each refusal, and at what cost** (an adversary's table; the operator O of the target ledger, a
depositor D, a stranger S, a member M). Checked row by row by the review of 2026-12-22 (`eb3-attack`): the rows marked
*open* are what it showed, and what this release does not prevent.

**In this release a censoring operator can keep a depositor's request from being embedded** (the open rows below), and
an embed convicts nobody either way: no proof type carries the censorship proof below (decision 55 in cl-deposits
docs/ADVERSARIAL.md). What the policy does keep is the cost of a stranger's growth of a member's ledger: no one embeds
without a signed, servable request of a deposit that held the floor.

| Refusal | Who can cause it for an honest depositor's request | Cost to them | What the depositor does |
|---|---|---|---|
| `EmbedNotOurs` | O, by a rotation that seats other members | a rotation | asks a member of the ledger's new quorum |
| `EmbedRequest` | nobody but D (a malformed request) | none | sends the signed request |
| `EmbedNotConforming` | O, by serving it (then it is served), or by D's own later request taking its nonce or balance | O serves: what D asked | signs afresh if it still wants it |
| `EmbedExpiry` | *open:* O, by recording a `max_op_expiry_blocks` under the counted terms (60 or 72 makes every request unembeddable; nothing floors that field); M cannot (the 288 cap) | a QuorumBegin its members cosign, visible to all | nothing in this release |
| `EmbedAgain` | nobody: D's own request embedded already | none | is embedded |
| `EmbedBudget` | *open:* O, with 10 msats and no aged deposit: it locks 1 msat to D twice behind its own secrets, withholds the completions and has them embedded itself; charged to D's deposit as the payee's, they spend D's 2 at every member | 2 msats | waits for the block named; nothing else in this release |
| `EmbedFloor` | D's deposit's history: under 1,000 sats at a look in the window; and, *open (read):* O, by a `FeeCollect` (operator-signed, within the accepted cadence and cap) that pushes a deposit just above the floor under it each period, so its age resets | the fees the deposit owes | funds the deposit well above the floor |
| `EmbedCeiling` | O with capital: its own embeds fill M's 10%; and, *open:* O's completions charged to D (the `EmbedBudget` row) take D's first of the window, so D's own is past the ceiling | 1,000 sats aged per embed, at every member; 2 msats for D's first | asks the next member; nothing else in this release |

The open rows are for a follow-up (branch `embed-rooms`: a once-only room per pending lock's completion, outside both
parties' counts, with the floor on the payer; members refusing a QuorumBegin whose `max_op_expiry_blocks` is below the
counted terms plus 144; the floor judged on the balance before fees), which goes with the ruling on decision 55.

**What this bounds, and what it does not.** An honest depositor needs a handful of embeds a day. What bounds the
growth of a member's ledger is the capital whoever asks holds, not any count: with every deposit's first embed of a
window exempt from the ceiling, an operator holding capital aged on its own ledger buys one embed a window for every
1,000 sats of it, at every member. One BTC so held is 100,000 updates a day on each member's ledger (about 36.5
million a year), and the operator must keep that BTC as reserves the whole time (DEP-02 §Reserve sufficiency).
Nothing else makes this cost the operator more than its capital's time: a request left unserved past the response
window convicts no one today (no proof type carries DEP-12's censorship proof, below), and an operator can drain a
sock's balance with a second request of its own before the deadline, so even such a proof would not reach it. Which
of a censorship proof type, an embedding fee (§Pricing) or a member's refusal to consent to that operator's next
rotation makes it cost more is open (cl-deposits docs/ADVERSARIAL.md, decision 55).

### Step 3: Clock Starts

The `service_response_blocks` clock begins at the `block_height` of the `DeliveryEmbed` update on the member's ledger. If the operator's ledger advances past `embed_block_height + service_response_blocks` without a corresponding operation, the censorship proof is complete.

## DeliveryEmbed Operation (disc 80)

| Type | Name | Size | Description |
|---|---|---|---|
| 0 | discriminant | 1 | 80 |
| 270 | request_hash | 32 | SHA256 of the wallet's signed request payload |
| 272 | target_ledger_id | 32 | Ledger ID where the request should be processed |
| 274 | target_operator | 33 | Operator pubkey of the target ledger |

The member's ledger records the embed; the member does not write to the operator's ledger. Causal entanglement occurs naturally through the co-signature protocol.

## Censorship Proof Construction

A censorship proof consists of:

1. **The signed request**: wallet's original request payload with descriptor witness
2. **The delivery embed**: the `DeliveryEmbed` update on the member's ledger, with its sequence number and block_height
3. **The causal link**: the co-signed update on the operator's ledger whose `member_ledger_hash` references a state at or after the delivery embed
4. **The deadline breach**: a co-signed update on the operator's ledger with `block_height >= embed_block_height + service_response_blocks` and no corresponding operation for the request

The proof demonstrates: the request exists and is authorized, a quorum member received and anchored it, the operator's chain causally proves awareness, and the operator chose not to act within the deadline.

## Pricing

Members set their own embedding prices, advertised in their Kind 39100 events or negotiated per-request. Pricing per vbyte of the embedded request is natural — the member is providing anchored storage on their ledger. The wallet shops across quorum members for the best rate.

## Incentives

The member's embedding fee is the small, guaranteed payoff. The large, contingent payoff is collateral confiscation: if the delivery reveals genuine censorship, the member can initiate a dispute and confiscate the operator's collateral on their ledger. Members do not need to evaluate whether the request is legitimate — they embed the hash, collect the fee, and monitor the outcome.

If no quorum member accepts the embedding, the wallet learns that the quorum is unanimously uncooperative — a strong signal to distribute funds elsewhere and publish the evidence to network health monitors.

## Public Record

The `DeliveryEmbed` ledger update is itself the durable public record. Once the member appends it to their ledger, the standard Kind 9100 broadcast and relay retention apply — anyone monitoring the member's ledger can observe the escalation. This obviates a separate standalone "escalation notice" event:

- The signed request hash is committed in the embed (with `request_hash`, `target_ledger_id`, `target_operator`)
- The embed is causally ordered on the member's chain (provable via the member's hash chain)
- Relays retain it as part of the member's ledger feed
- The operator's subsequent co-signature on the member's ledger advances `member_ledger_hash` past the embed, locking in causal awareness

For network health monitors and discovery markets, the embed is the canonical event to watch. No additional Nostr kind is needed.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (DeliveryEmbed operation fields, causal ordering via member_ledger_hash)
- [DEP-04](DEP-04.md): Peer messaging (Kind 20101 wallet → operator AND wallet → member requests; DeliveryEmbed rides Kind 9100 as a normal ledger update)
- [DEP-05](DEP-05.md): Quorum and collateral (service_response_blocks parameter, collateral confiscation)
- [DEP-06](DEP-06.md): Fraud proofs and recovery (censorship proof construction, dispute initiation)
- [DEP-08](DEP-08.md): Deposits (descriptor limits enforced at opening)
- [DEP-11](DEP-11.md): Time obligations (service_response_blocks deadline, provable censorship)
