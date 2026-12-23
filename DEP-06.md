# DEP-06: Fraud Proofs and Recovery

## Abstract

This document specifies fraud proof construction, embedding, broadcast, and verification, as well as the dispute and recovery protocol.

## Fraud Proof Types

1. **Uncredited on-chain payment**: operator saw sufficient confirmations (proved by block_height in signed updates) but did not credit the deposit. Wallet constructs this autonomously.

2. **Uncredited lightning payment**: operator signed an invoice, which a member cosigned, received payment (proved by preimage), but did not credit the deposit. Requires the payer to provide the preimage to the wallet.

3. **Stale co-signature**: a co-signer's `member_ledger_hash` in a signed update precedes their own later hash — proving they backdated their attestation.

4. **Inactive quorum member**: a member was active (their ledger has updates after the fraud) but did not initiate a dispute within the required block window.

5. **Non-conforming update**: the operator signed a ledger update that violates protocol rules (e.g., spending more than balance, invalid fee collection), including the header rules of DEP-02 §Block height and hash: a `block_height` below its predecessor's, or no `block_hash` (a hash not on the verifier's chain is never a fault). Every rule counts, those judged from the state before the update included (a fee against the deposit's schedule and last assessment, a completion's witness and a failure's balance against the lock it resolves, an upgrade against the ruleset and the members' declarations), and whoever searches a ledger for such an update (to find where a dispute forks, or the grounds of a confiscation that came without a proof) judges each one exactly as a verifier of a proof of it does. Vector: `fault_search.json`.

   An operator-signed update that extends nothing in the ledger's history (its `previous_hash` links to no update) is not itself fraud, even though v2 signatures make it attributable: it is provable only as `Equivocation` (it conflicts with another update at its sequence) or as a non-conforming update (if it is cosigned).

   An update whose operator signature does not verify is no one's: it is never one side of an `Equivocation`, and it is not grounds for anything. A member that receives one conflicting with an update it holds at that sequence MUST NOT enter a dispute on it, publish an `Equivocation` built from it, or arm; it checks both operator signatures before it acts on a conflict it detects from its own replica, as a verifier of the proof would (§Verification). (Regtest 1213-200635, scenario `invalid-branch`: a stranger published a branch under the operator's key with a random signature; deposits-rust took its first update for double-signing, both reference members entered and armed a dispute of the honest ledger, and refused to cosign it from then on. cl-deposits verified the signature first and ignored it.) Vector: `equivocation_detect.json`.

6. **Winner collateral deviation**: the lottery winner's broadcast claim TX deviates from the replacement collateral they committed to in `DisputeArmed` — missing the second input, pointing at a different UTXO, committing less than declared, or adding change outputs that drain the pledged amount. Verifiable on-chain by inspecting the claim TX against the disputant's stored `DisputeArmed` declaration.

7. **Unauthorised vault spend** (a rule of `anchor-ladder-v5`, judged under the ruleset of the vault's governing `QuorumBegin`, DEP-18; a vault created under an earlier ruleset is never proven against): the reserves UTXO was spent by any script path (Tier 0–3) by a transaction that is neither a rotation named by a `QuorumBegin` nor an authorised confiscation. It is proven in one of two forms, never on a search that found nothing: **unanchored**, the spend carries no anchor (DEP-03 §On-Chain State Anchor), which no authorised spend lacks; or **lapsed**, the spend's anchor was challenged and no answer came within the ledger's service window (§Spend challenge). Every key whose signature appears in the witness is an accused; the proof is punitive and is presented on each accused's own ledgers.

## Proof Construction

A fraud proof is a hashable evidence document:

    tag = SHA256("deposits/fraud_proof")
    proof_hash = SHA256(tag || tag || proof_type_byte || accused_pubkey || ledger_id || evidence_bytes)

The `evidence_bytes` are canonical and vary by proof type.

The list above is descriptive; `proof_type_byte` is the wire discriminant:

| byte | proof type | | byte | proof type |
|---|---|---|---|---|
| 1 | `UncreditedOnchainPayment` (list 1) | | 6 | `QuorumExpired` |
| 2 | `UncreditedLightningPayment` (list 2) | | 7 | `WinnerCollateralDeviation` (list 6) |
| 3 | `StaleCosignature` (list 3) | | 8 | `Equivocation` |
| 4 | `DisputeDereliction` (list 4) | | 9 | `NonConformingCosignature` |
| 5 | `NonConformingUpdate` (list 5) | | 10 | `UnauthorizedVaultSpend` (list 7) |
| | | | 11 | `UnhonouredObligation` (§Confiscation obligations) |

For `DisputeDereliction` (DEP-19 §6), `accused_pubkey` is the derelict member, `ledger_id` the
ledger it is slashed on (one it operates), and

    evidence_bytes = ascii_hex(original_fraud_hash) || ascii_hex(disclosure_update)
                  || ascii_hex(quorum_begin_update) || ascii_hex(visibility_update)
                  || ascii_hex(member_ledger_id) || ascii_hex(member_pubkey) || u64_le(member_active_sequence)

where the three updates are signed updates in their DEP-02 encoding. The evidence also carries
`original_proof`, the whole proof the member ignored; `original_fraud_hash` must be its proof hash, so
the hash commits to it. A verifier requires:

1. `original_proof` is punitive (not `QuorumExpired` or `DisputeDereliction`) and verifies against the
   defrauded ledger D = `original_proof.ledger_id`, using the verifier's own copy of D (operator
   chain). A verifier that holds none of D, or cannot verify that proof type, rejects.
2. `disclosure_update` is a signed `DisputeEnter` on D whose `fraud_proof_hash` (DEP-02 TLV 344) is
   `original_fraud_hash`. Its signed block is the anchor; it is not a free choice of the prover.
3. `quorum_begin_update` is D's `QuorumBegin`, in D's chain, governing at the disclosure's
   `last_valid_sequence`, and it seats both the discloser and the accused, who are different keys.
4. `visibility_update` is an update of D at or after the anchor carrying a valid cosignature by the
   accused: it had seen the ledger since the disclosure.
5. `member_active_sequence` names an update the accused signed on `ledger_id` at least its own
   `dispute_response_blocks` after `visibility_update`. The window is the accused's own, from its
   latest `QuorumAddMember` on D at or before that `QuorumBegin` (DEP-11's default, 144, if absent).
   No window value is carried, and any carried one is ignored.
6. No `DisputeEnter` (other than for expiry) or `DisputeArmed` signed by the accused on D, at a block
   no later than that deadline, is known to the verifier (on D or any fork of it). Such an update
   rebuts the proof, whoever presents it.

Every update is dated by its signed `block_height` alone; its `block_hash` is never resolved
(DEP-02 §Block height and hash). The proof is
self-evident and needs no embedding.

For `UncreditedOnchainPayment` with offer evidence (JSON variant `UncreditedOnchain`):

    evidence_bytes = ascii_hex(offer_id) || ascii_hex(deposit_id) || u32_le(deadline_block) || ascii_hex(txid) || u32_le(vout) || u64_le(amount_sats) || confirmed_at_block_hash
                     || u64_le(min_sats) || u64_le(max_sats) || ascii_hex(operator_signature)

The evidence's JSON ends with `min_sats` and `max_sats` (integers) and `operator_signature` (hex), the
terms and the signature of the operator's offer (DEP-10). Evidence recorded before December 2026 has none of them: a field
that is absent, or null, adds no bytes. Present, it must be what it says: an empty `operator_signature` is a bad one.

`deposit_id` is the deposit the offer names (DEP-10 digest), so the proof names the
payment's owner; the evidence also carries the deposit's `descriptor` (not hashed: verifiers check it
hashes to `deposit_id`), which gives the owner's address. The deadline is **never carried**: a
verifier ignores the evidence's `required_confirmations` and requires the operator's update at
`proof_sequence` to be signed at a `block_height` at least `W` after the payment's confirming block: the
ledger's governing `service_response_blocks` (as for migration evidence: the largest a seated member of
the `QuorumBegin` governing `proof_sequence` declared, 72 if none), or the time a credit takes where
that is longer (§The payment). What else a verifier requires: §The cosigner and
§The payment.

For `UncreditedOnchainPayment` with DEP-20 §8.3 migration evidence (JSON variant
`UncreditedMigration`), `accused_pubkey` is the receiver, `ledger_id` its ledger, and

    evidence_bytes = ascii_hex(source_notice_update) || ascii_hex(source_qb_update) || ascii_hex(proof_update) || confirmed_at_block_hash

The two source updates are the source's signed `DormancyNotice` (carrying the receiver's signed
`DormancyAccept` and the offered manifest) and its signed `QuorumBegin` that paid the migration;
`proof_update` is the receiver's own signed update whose signed header dates the failure. The
deadline is **never carried**: it is the receiver's governing `service_response_blocks` at the
accept — the largest value declared (`QuorumAddMember`) by a member of the `QuorumBegin` governing
the accept's sequence, 72 if none — read from the receiver's history; a verifier ignores any
deadline a proof carries. A verifier requires: both source updates the same operator's on one
ledger, the notice first; the accept the accused's on `ledger_id`, in its history, and naming its
source (`source_ledger_id`, 354): one that names none is evidence against nobody (2026-12-16); the
`QuorumBegin`'s `migration_receiver` the accused; that the two show a migration that paid that accept
(§The migration), confirmed in the named block; that both are on the source ledger's own chain (§The
migration, *The source's chain*); `proof_update` signed by the accused on `ledger_id`,
present in its history, its signed `block_height` at least the deadline after the confirming
block's height; and no `MigrationCredit` (DEP-20 §8.3) anywhere in
the receiver's history whose source `QuorumBegin` names the same rotation
(`new_outpoint_txid`) and `migration_vout` (§The migration, *A late credit*). It needs no embedding. Its JSON MAY carry `source_chain`, an
array of the source ledger's updates (hex of their TLV encodings, at most 10,000), for a verifier that
does not hold that ledger; it is no part of `evidence_bytes`. Whoever produces the proof SHOULD attach it
where the event stays within what relays take, and otherwise see that the source's updates are on a relay
the ledger's members read (anyone may publish an update). Any node holding the source ledger may produce it; a
receiver whose next rotating `QuorumBegin` omits the splice is instead caught by
`NonConformingUpdate`.

For `UnauthorizedVaultSpend`, `accused_pubkey` is one witness signer, `ledger_id` is a ledger that signer operates (the one the proof is presented on), and

    evidence_bytes = ascii_hex(spent_ledger_id) || u64_le(governing_quorumbegin_seq) || ascii_hex(spend_tx) || spend_block_hash
                  [ || ascii_hex(challenge_update) || lapse_block_hash ]          ; lapsed form only

where `spend_block_hash` is the 32 raw bytes of the confirming block. The proof also carries each spent input's prevout (`sats:script_pubkey_hex`, needed for the BIP-341 sighash); these are not hashed, since the transaction commits to them. A verifier rebuilds the reserves from the spent ledger's operator and the `QuorumBegin` at `governing_quorumbegin_seq`, finds the input spending its vault (output 0 of any rung that `QuorumBegin` names, DEP-03 §Fee ladder), matches the witness leaf and control block to a tier, verifies the witness signatures to that tier's threshold, and requires the accused among the signers and the spend in the named block on its own chain. It reads the transaction there itself, as it reads a payment (§The payment): that the block is on its chain says nothing of what the block holds. The spend's height, wherever these rules use it (the start of a challenge's window, the eligibility cut of a confiscation answer), is that block's, so a prover never chooses when the spend happened. A block on the verifier's chain that does not hold the spend rejects the proof. The block is a confirmation, not a date: a verifier that cannot find it (reorganised out, or not yet seen) neither accepts the proof nor holds anything against anyone, and a watcher whose spend's block is reorganised out re-checks the spend and proves it again from the block that confirms it. A verifier whose chain did not answer (the lookup failed, or it reads no transactions) reaches no verdict: it keeps the proof and judges it again later, and counts it neither as grounds nor against them meanwhile. A verifier judges what the accused signed (the witness, the ruleset, the accused among the signers) before it asks its chain, so a proof that fails there is rejected whatever the chain says. (Found 2026-12: both implementations asked only whether the named block was on the chain. A copy of a real confiscation's proof naming a block from before its arms rebuilt no lottery, found no answer, and convicted the confiscation's honest signers on a challenge the accuser had signed itself; a signed rung that never confirmed could be proven in any block.) Vector: `vault_spend_anchor.txt` (`chain` lines). Then, by form:

- **Unanchored** (no challenge fields): the spend's last output is not an anchor, a zero-value
  output whose script is exactly `6a20` followed by 32 bytes. Nothing else is needed: the rules
  give every authorised spend an anchor (DEP-03), and an honest member signs only those (DEP-03
  §Rotation ordering, §Confiscation fee), so the witness alone convicts its signers.
- **Lapsed**: the spend's anchor is `H`; `challenge_update` is a signed update, by the operator of
  the ledger it is on, whose message is a `QuorumChallenge` (DEP-02) naming `spent_ledger_id`, the
  spend's txid and `H`; and `lapse_block_hash` is a block on the verifier's chain at height at
  least `start + w`, where `start` is the larger of the challenge's signed `block_height` and the
  spend's confirming height, and `w` is the spent ledger's `service_response_blocks` (the largest
  a seated member of the governing `QuorumBegin` declared, 72 if none). A verifier that knows an
  answer to the challenge (§Spend challenge), found anywhere and at any time, rejects the proof.
  A verifier that finds none accepts it only if it could read every place answers go
  (§Spend challenge, "A lapse is judged where answers are read"); otherwise it reaches no verdict.
  Nor does it while whether the spend is the confiscation turns on a ground it cannot judge yet
  (DEP-03 §Grounded arms).
  An answer is positive evidence, so whoever holds one can always rebut; the window only bounds how
  long silence is tolerated.

A verifier that does not hold the spent ledger from its `LedgerOpen` to the `QuorumBegin` the proof names reaches no verdict (§Judging a proof), wherever it judges the proof: as a received one, or as the ground of a `DisputeEnter`.

Vectors: `vault_spend_anchor.txt` (both forms, answers and decoys), `spent_ledger_held.txt` (the spent ledger held to each length), `authorised_confiscation.txt`. A watcher keeps the previous vault watched too until a rung of its rotation confirms, and treats each theft as owed until its proofs are published to every ledger its signers operate: a relay error, a restart or a later advertisement must not silence it. The proof is self-evident and needs no embedding.

### What a signature covers

A verdict rests only on what the accused signed. An operator's signature (DEP-02 §Operator) covers
the update's content and the bytes of its cosignatures, but not the `member_ledger_hash` or the
pubkey beside each, though `content_hash` and `chain_hash` cover the `member_ledger_hash`. So anyone
can alter those fields in a copy of an honest update, and the operator's signature still verifies on
the copy. A verifier, and a node judging what it receives, therefore holds to the following.

- **Two updates are an `Equivocation` only when their operator digests differ.** Two with one digest
  are one statement, whatever their `content_hash`es say. Signing the same operation again over other
  cosignatures is a second statement, as before.
- A cosignature is its cosigner's only if it verifies, over the `member_ledger_hash` it carries and
  under the pubkey it carries. One that does not verify accuses nobody: not the cosigner it names,
  not the operator (it is no violation of the update it is on), and nobody in `Accused(grounds)`
  (DEP-03). The same holds for a hash it declares: a causal link (§Embedding) requires the
  cosignature carrying its `member_ledger_hash` to verify.
- A `StaleCosignature` accuses the member that declared the hash, and requires the cosignature
  carrying that hash to verify under the key that signed the member's own update of that hash. It is
  never proof against the operator of the ledger the update is on, which did not sign the hash and
  cannot know the member's tip.
- A `WinnerCollateralDeviation` accuses the key that made both the arm and the claim: the arm's
  signature verifies under the accused, and the claim is the accused's own (the claimant its witness
  names, §Phase 4). An arm in someone's name, or an armer's real arm beside another winner's claim,
  proves nothing. Nor does the accused's own arm of another lottery: the declaration a claim answers
  to is the arm its lottery was built from (DEP-03 §Claim transaction), and the claim shows which
  that is, its leaf holding for the claimant's key that arm's `commitment_hash`. An arm with any
  other `commitment_hash` (of another ledger's dispute, or another round) is rejected, however the
  claim differs from what it declares. A sole participant's leaf holds a key and no commitment, so
  this evidence ties its claim to no arm and convicts no one. The claim is read in the block
  `claim_block_hash` of the verifier's own chain, as a vault spend is (§`UnauthorizedVaultSpend`
  above): absent from it the proof is rejected, and a chain that did not answer is no verdict.
  (Found 2026-12: the reference bound the claim to no arm and read no block, so an honest winner's
  older arm beside its claim of another lottery, or a claim it signed and never confirmed, read as
  a deviation.)
- A transaction's witness is not covered by its txid. A key signed a spend only if its signature in
  the witness verifies over the script-path sighash with the prevouts the proof carries; 64 bytes in
  its slot do not say so.
- An update whose `previous_hash` names nothing in the verifier's history is no fault (§Fraud Proof
  Types, 5). An honest child of an update the verifier holds only an altered copy of is such a one.

Vectors: `equivocation_detect.json` (copies with a hash and with a pubkey altered, a genuine cosigned
pair), and `lottery_accused.txt` (DEP-03: a cosigner renamed, a witness slot filled by another).

### The offer

Offer evidence convicts only on an offer the accused made: `operator_signature` MUST verify under
`accused_operator_pubkey` over DEP-10's offer digest, rebuilt from the evidence. Without it the proof is
invalid, and never *no verdict*. The same goes wherever an offer is read: the grounds of a `DisputeEnter`, what
a confiscation pays, the residue, and what a member holds an operator to.

Until 2026-12-16 the evidence showed only that a seated member had cosigned the offer. One member could
cosign an offer the operator never made, naming an address that one stranger happened to pay another, and the
quorum confiscated an honest operator's vault and paid that member out of it.

*Recorded offers.* The offers that convicted an operator before that are history, and are judged as they
were: without `operator_signature`, the cosignature over

    tag = SHA256("deposits/offer_cosign")
    digest = SHA256(tag || tag || ledger_id || offer_id || deposit_id || operator_x_only || len(address) || address
                    || deadline_block_le32 || member_ledger_hash)

They are these eleven, by that digest, all on regtest, and no other unsigned offer is evidence:

    f35c645c52cba39a13138a11ed2dc6abe19d66773a782a9a7bac8ab1ea6db31b
    af828903ae5003480cfd083ab7db87acbdd76de8691b0dfb5de97c120ca0511c
    1ec5fdb192c75fb3f280ae9f84587af028ba3cd49d4052de7a38d8d42e274501
    caeb8e6e19f59f3e29060b17f521af67db9f8916b16d89c81459d196edd60e8e
    94d1cf865af4ca20acc618f6890a9da574c24e3d4503d135b3ab5e76eed43d1a
    626476dcebadf9294a441d72fb4190b5ad0cd95d23713968c157feaebd31bb9f
    577cee55219b89f14d03f9509c09fc5aff6c9ad0f47009997b4ecf7c743b47cf
    39f6b27957b3964021e156ecf91380f2aa31e9ec15d5ae89c7ffb0bf2de48229
    e2b04bdd8990b571fc66208be2e86a1beca06ed0157dbb033b3ddf1bcbbff5b5
    6f7769b49abf28c9aeb6175b455af11c3d1f17bbd90ea530f3c6fbee4e409104
    8c74b25162aedb70fd7f281c74d4c9166f0384ad3cdc8f063cbea898a4e1cc2c

Vector: `recorded_offers.json` (the ledgers, the proofs and what each payment was). An unsigned offer still open
when its operator or a judge takes this rule is evidence of nothing; the operator still owes the payment (DEP-10
§Completion), and a wallet asks for another offer.

### The cosigner

The offer (type 1) or
invoice (type 2) is a debt of the accused's only because a member of its quorum cosigned it, so a
verifier requires, from the ledger's own chain from sequence 0 to `proof_sequence`:

- `ledger_id` names this ledger, as DEP-10's digest has it (lowercase hex), and `accused_pubkey` is the
  operator the offer names (`accused_operator_pubkey`);
- the accused operated the ledger at `proof_sequence` and signed that update. The operator is the key
  that opened the ledger, then the `new_custodian` of each `DisputeAcquire`. An offer of an earlier
  operator accuses no later one, and no one once custody has moved on past it;
- `cosigner_pubkey` was seated in a quorum of the accused's: one of the `quorum_members` of a
  `QuorumBegin` it recorded as operator, or of the last `QuorumBegin` before the `DisputeAcquire` that
  made it operator (the quorum it inherits). A quorum since replaced counts, since an offer outlives
  the quorum that cosigned it; a member only an earlier operator seated does not. For an offer, a
  `QuorumBegin` the accused recorded counts only if its signed `block_height` is at or below the
  payment's confirming height;
- the cosignature verifies over the DEP-10 digest under that key; an offer's `descriptor` hashes to its
  `deposit_id`, and its `funding_address` is a segwit address in lowercase (`bc1`, `tb1`, `bcrt1`).

A key with no seat proves nothing: anyone can make a key, an offer, and a payment to itself. A verifier
that does not hold the ledger's chain from sequence 0 reaches no verdict. A verifier SHOULD make these
checks before it asks its chain anything.

An operator and a member together can make any offer or invoice; that is the operator's own doing.

### Uncredited Lightning payments (proposed)

*Proposed 2026-12-16, awaiting a ruling.* Both implementations judge a type 2 proof by this section: to enter
a dispute on it, as the grounds of a `DisputeEnter`, and in the confiscation.

**The invoice.** The evidence carries the invoice's `payment_hash`, `deposit_id`, `amount_msat`, `cosigner_pubkey`,
`cosigner_ledger_hash` and `cosign_signature`, the `preimage`, and `operator_signature` (hex). Besides
§The cosigner, a verifier requires that the preimage hashes to `payment_hash`; that `operator_signature` is
`accused_pubkey`'s over DEP-10's `invoice_digest`; and that the cosignature is over DEP-10's `cosign_digest` of
that signature. An absent `operator_signature`, or an empty one, makes the proof invalid, never undecided. When
present it ends the evidence's bytes in the proof hash, as its hex text.

Before 2026-12-16 the evidence showed only that a seated member had cosigned the invoice. One member
could cosign one the operator never made, with a preimage of its own or one that a payment between two
strangers gave it, and the other members disputed an honest operator.

**When the payment was known.** A preimage does not say when it was learned, and whoever pays an invoice
learns it. So the proof's hash, which holds the preimage, must be in an update that

- is in this ledger's history, at a sequence below `proof_sequence`, signed by the accused;
- holds the hash as a `TransferLock`'s `transfer_nonce` or a `DeliveryEmbed`'s `request_hash`;
- has a signed `block_height` at least `W` below that of the update at `proof_sequence`, where
  `W = max(service_response_blocks, D + 6)`, the one window for every payment (§The payment). `D`, the depth a
  credit waits for, is 0 here: a payment on the chain can still be undone until it is deep, so its operator waits,
  and one over Lightning is final when its preimage is out. What is left is the 6 blocks that a cosigner's tip may
  be from the operator's (DEP-02).

The verifier finds that update in the history itself, the lowest signed height if there are several. The
broadcast does not have to name it, and a broadcast's word for where it is counts for nothing. An
embedding on another ledger does not count: no rule ties the link from there to a time after it.

Before 2026-12-16 nothing tied the cited update to the payment. Whoever had paid an invoice that the
operator credited could cite an update from before the credit, and convict it.

**The credit.** The proof fails if an update at or below `proof_sequence` holds an `InvoiceCredit`, alone or in
a `Batch`, of that `payment_hash`, to the invoice's `deposit_id`, of at least `amount_msat`. Nothing else
answers it: not a credit to another deposit nor a smaller one, and not an `InvoiceFulfill`, which debits the
payer of an invoice of the same ledger.

**One judgement.** A member enters a dispute on such a proof, judges a `DisputeEnter` that carries one, and
builds the confiscation by this same verdict. (Before, a broadcast of the proof had to name an embedding and a
`DisputeEnter` carrying it did not; cl-deposits entered on none and took any as grounds.)

**What is not repaid.** Only on-chain payments are recorded as owed (§Confiscation obligations). A confiscation
on a Lightning proof punishes the operator and pays the depositor nothing. Open.

Vector: `offer_evidence.json` (the `invoice` histories).

### The payment

The payment is read from the verifier's own chain, never from the evidence. A verifier of offer evidence
finds output `vout` of `txid` in the block `confirmed_at_block_hash` of its best chain, and requires that
it

- pays the scriptPubKey of `funding_address`, and exactly `amount_sats`, which is no less than the offer's
  `min_sats` (DEP-10: a smaller payment is not credited). The maximum excuses nothing: a payment above it is owed whole;
- confirmed at or below the offer's `deadline_block` (DEP-10: a later payment need not be credited);
- confirmed at least `W` below the signed height of the update at `proof_sequence`, where
  `W = max(service_response_blocks, D + 6)`. The first is the ledger's governing terms; `D` is the
  depth a credit waits for (DEP-10 §Depth), read from the human-readable part of `funding_address`: 6 for
  `bc`, 3 for `tb`, 1 for `bcrt`; and 6 is how far a cosigner's tip may be from the operator's (DEP-02).
  Both are counted from the payment's confirming block, so the wait comes out of the operator's terms and
  not on top of them; only terms shorter than the wait are read as the wait. The difference is signed: a
  payment that confirmed above that height was not left out by that update, whatever the terms, a
  member's declared terms of 0 included (`offer_evidence.json`, "terms of none"). The same holds for a
  migration's confirmation and a custody change's height, which are judged by the terms alone (DEP-20
  §8.3 says what a receiver with short terms does).

`txid` in the evidence is in internal byte order. The payment is credited, and the proof rejected, if an
`OnchainCredit` at or before `proof_sequence`, alone or in a `Batch`, names its `txid` and `vout`. A
credit's `txid` counts in either byte order: DEP-02's is internal, and deposits-rust recorded the
displayed one before 2026-12.

A verifier of migration evidence likewise finds the source's rotation in the named block (§The
migration).

*No verdict.* A verifier whose chain does not answer (its node is down, the block is pruned), or that has
no chain, MUST NOT treat the proof as valid or as invalid. Nor may it when the named block is not on its
best chain while its tip is below `L`, the signed height of the proof's update less `W` (for migration
evidence, less the governing `service_response_blocks`): a payment must confirm at or below `L` to convict, so the block may yet
arrive. At a tip of `L` or above, an unknown block makes the proof invalid: naming a block that never was
must not leave a verdict open. A block that holds no such transaction or output makes it invalid.

Without a verdict:

- a member that received the proof holds it as in §Verification, "Judging a proof", and SHOULD judge it
  again every minute until it has a verdict or drops it;
- a member MUST NOT enter or arm on it. One that entered on it before (a restart) arms once it can read
  the payment, so that its fork records the debt;
- the grounds of a `DisputeEnter` that carries it are unknown (DEP-03 §Grounded arms);
- no one builds, cosigns or judges a confiscation over an `ObligationRecord` that carries it: a
  transaction built without the debt would not be the one others build.

Vector: `offer_evidence.json` (a history, a chain's answer and the verdict, each case).

### The migration

A signed `DormancyNotice` and `QuorumBegin` show by themselves only that somebody signed them: anyone
can open a ledger and sign both, over any amounts, naming any transaction. They show a migration that
paid an accept when all of this holds. Everyone who acts on such a pair applies this one rule: the
verifier of migration evidence and of proof 11's, whoever builds, signs or judges a confiscation
(§Confiscation obligations), the new operator that credits residue, and the members asked to cosign a
`MigrationCredit` (DEP-20 §8.3).

1. The `QuorumBegin` migrates at least one entry and names a `migration_vout`.
2. If the accept names its source (`source_ledger_id`, 354), both updates are of that ledger.
3. The notice carries the offered manifest; its hash is the notice's and the accept's `manifest_hash`.
4. Every migrated entry is one the manifest offers: same deposit id, same descriptor. (Its fee schedule
   may have changed since the offer, and is not compared.)
5. The migrated entries are in strictly ascending deposit id: none twice.
6. The migrated amounts and the notice's premium together do not exceed the `accepted_total`.
7. The `QuorumBegin`'s block height is below the accept's `expires_at_height`.
8. Output `migration_vout` of `new_outpoint_txid` is confirmed and pays the accept's `exit_address`
   exactly `floor((sum of the migrated amounts + premium) / 1000)` sats.
9. Output `new_outpoint_vout` of the same transaction pays the vault that `QuorumBegin` declares, its
   signer as the operator (DEP-03). So nobody else's signature re-describes a real migration with
   other amounts: whoever signed the pair moved its own vault in the transaction that paid.

Where the verifier's chain does not answer, there is no verdict (§The payment, *No verdict*), and a
pair is then neither taken nor passed over.

*The source's chain.* A conviction needs more: the two updates are on the chain of the ledger they
name, as the verifier holds it or builds it (DEP-02 §A reader without a replica), from its replica, the
relays, and the updates the proof carries in `source_chain`. On a chain that reaches their sequences and
holds others there, the proof is invalid. With no chain that reaches them there is no verdict, and the
verifier judges again when it can read more: a source ledger withheld from the relays convicts nobody,
and does not let a receiver off either, because whoever holds it can bring it. Carried updates are judged
like any others, from the `LedgerOpen` the id derives from, every cosignature checked. Only the source's
operator and its quorum together can make one that passes, and what it shows still has to have been
paid, to the receiver's vault, by a transaction that moved that quorum's own vault.

*A late credit answers (2026-12-16).* A receiver credits a migration from the source's `QuorumBegin`,
so a source that pays one and keeps that update to itself until the deadline has passed leaves its
receiver no way to meet it. A `MigrationCredit` at any sequence therefore answers the proof. A verifier that
could judge an uncredited migration for the first time at height `h` MUST NOT enter a dispute on it
before `h + w`, `w` the receiver's governing `service_response_blocks` at the accept; it then judges the
proof again, and enters if it still stands. It keeps `h` across a restart.
One migration (one source notice and `QuorumBegin`, against one receiver) has one `h`, whichever update of the
receiver's a proof of it names: the receiver signs new ones all the time, and none starts the wait again. A receiver shown the proof
SHOULD publish the source updates it carries and credit the migration.

*What ends the wait.* Once it waits, the proof held is all that decides: the wait ends when the migration has
been credited, or when that proof is itself judged false, and otherwise in a dispute. Nothing that arrives
meanwhile touches it. In particular the refusal of another proof with the same hash says nothing of the one
held: the hash does not cover the source chain a proof carries, so anyone, the accused included, can send a
copy that has the hash and is false. A verifier that cannot judge the proof when its window closes (it was
down, its chain does not answer) holds it until it can, however long that takes.

Two readings do not wait. The grounds of a `DisputeEnter` (DEP-03 §Grounded arms) are judged on the chain
it forked from: a `MigrationCredit` above its `last_valid_sequence` answers nothing, so what is signed after
an entry cannot undo it. And a member's dereliction (DEP-19 §6) on such a proof is measured from `w`
blocks later than on any other.

Vectors: `migration_evidence.json` (the rule: each case's accept, pair and chain answers, the verdict and
why), `stranger_custody.json` (a source's chain among a stranger's updates),
`offer_evidence.json` (the proof, a migration credited later among its cases), `migration_dereliction.json`.

### Spend challenge

*Only for a vault whose governing `QuorumBegin` names `anchor-ladder-v5` (DEP-18).*

An anchored spend of a vault names, by its anchor `H`, the one place in the ledger that must answer
for it. A judge (a watcher before it proves a spend, a verifier before it accepts a proof) looks for
an **answer**, among every update it can find of the spent ledger (its replica, the relay, and
Challenge Answer events, Kind 9112), in any order and on any fork:

1. **A rotation**: a `QuorumBegin` on the spent ledger whose `previous_hash` is `H`, signed by the
   spent ledger's operator (its `LedgerOpen`'s `operator_id`), whose `rotation_rungs` (or, with
   none recorded, `new_outpoint_txid`) include the spend's txid, and whose signatures by keys of the
   tier the spend's witness uses reach that tier's threshold: valid cosignatures over the update, and
   the operator's own signature on it when the operator's key is one of the tier's (the tiers count
   every voter, the operator included, so a `QuorumBegin` cosigned to its own requirement, DEP-05
   §Lifecycle, reaches the threshold of the tier that mirrors it, but only when its rungs spend that tier: rungs planned before a tier opened and recorded after it spend the earlier tier, whose threshold DEP-05 §Cosignature Threshold's answer floor obliges the operator and members to meet). The txid commits to the whole spend, so nothing about it is rebuilt here;
   whether that `QuorumBegin` itself conforms is judged as for any update (`NonConformingUpdate`,
   `NonConformingCosignature`), not as a vault spend.
2. **A confiscation**: the spend is an authorised confiscation (below), whose anchor is its dispute's
   fork-point anchor (DEP-03 §On-Chain State Anchor). Its Challenge Answer carries the dispute's
   disputant updates (every `DisputeEnter`, `DisputeArmed` and later update by an operator other
   than the ledger's, in the current dispute), so a judge that missed some rebuilds the same rung.
   Any node that holds the dispute and rebuilds the spend as a rung of it answers, signer or not.
   Under `strict-lottery-v8` the answer also carries the arm manifest it rebuilds from (`round`,
   `arms`; DEP-03 §Arm manifests). A manifest that does not reproduce the spend answers nothing.
   (Signet soak, 2026-11-04: the reference answered only rotation challenges, so a confiscation
   challenge lapsed unanswered and its proofs reached an honest member.)

**Recorded-threshold answer** (`strict-lottery-v8`, ruled 2026-11-19; judged under the ruleset the answering `QuorumBegin` names). A rotating `QuorumBegin` that names `strict-lottery-v8` also answers a challenge of its rungs, though its cosignatures by the spent tier's keys fall short of item 1's threshold, when its valid cosignatures by the members of the quorum governing the spent vault reach what the ledger itself required of it where it was recorded: DEP-05 §Lifecycle's requirement for an establishment in the lifecycle tier of its `block_height`, against the governing `QuorumBegin`'s `quorum_expiry` and quorum size (a majority until tier 1 opens, then the minority, then one, then none). The other conditions of item 1 are unchanged: `previous_hash` is the anchor, the operator signed it, its rungs include the spend's txid. A `QuorumBegin` with no `block_height` gets no tier and answers only by item 1.

Why it is safe. The count it asks is exactly the count without which the ledger would not have accepted the `QuorumBegin` at all: a minority below that threshold could never make it final, and naming `strict-lottery-v8` lowers nothing. It relaxes only the gap DEP-05 §Cosignature Threshold's answer floor now closes at recording time, between a quorum that was final under the ledger's own rule and a rung that spent an earlier vault tier. The floor stays: an operator still MUST NOT record below it and a member still MUST NOT sign rungs below it. What changes is that a rotation recorded below it before the floor existed stops drawing proofs against the members who signed its rung (signet soak, ledger C: the rescue `QuorumBegin` at 8287, tier 1 of a 7-member quorum whose expiry was 7565, carries the 3 cosignatures the ledger asked; its rung 2653505d spent tier 0, whose floor is 4). One cosignature short of the recorded threshold it still answers nothing. Vector: `rotation_answer_floor.json` (`answers` on the signet updates, and `synthetic`: the same operations re-signed with test keys, answering with the 3 cosignatures the ledger required and not with 2).

A node never presents a proof against its own key: its own signature in a witness is evidence of its own conduct, and a judgement that calls it theft is a fault in the judge (signet soak, 2026-11-19: C's operator proved itself and its four co-signers over its own honest rescue). It SHOULD say so loudly and judge the other signers on.

A spend with an answer is excused. A spend without an anchor is proven at once (unanchored form). For
an anchored spend without an answer, the judge does not prove anything. It records a challenge: it
appends a **`QuorumChallenge`** (DEP-02 disc 47: `challenged_ledger_id`, `challenged_txid`,
`challenged_anchor`) to its own ledger, cosigned as any update, and publishes it as a Spend Challenge
event (Kind 9111, DEP-04) tagged with the spent ledger. An open challenge starts no dispute and no
arm. Any node holding an answer, not only the accused, publishes it as a Challenge Answer (Kind 9112)
tagged with the spent ledger: the spent ledger's operator and members watch for challenges to it.
When a block at `start + w` (above) is on the judge's chain and it still knows no answer, the
challenge has lapsed and the judge proves the spend in the lapsed form; that proof, like an
unanchored one, is what may start disputes (DEP-19 §6). A judge challenges a spend once.

**A lapse is judged where answers are read.** A lapse asserts that no answer exists, which only a
judge that can read where answers go may say. At the moment it publishes a lapsed proof, or enters
or arms on one, a node MUST have re-read every place this section says answers go (the relays it
reads: the spent ledger's updates and the Challenge Answer events published to it; and its own
store) and found no answer. A node that cannot read them (no relay answers it, or none holds the
spent ledger) reaches no verdict: it publishes nothing, keeps the challenge owed and judges it again
later, as a judge that cannot read the relay does for any spend. Nor does it lapse while the judge
has no verdict on whether the spend is the confiscation: a ground it cannot judge decides it (DEP-03
§Grounded arms), or its chain did not answer for a pledge or an output the rebuild reads. Where a judge
needs time to try what grounds it cannot judge may come to, it MUST answer on what was published when it
was first asked, and what is published since MAY only excuse the spend: otherwise each new entry would
put the verdict off. An unanswered
question is never "no such output", and is asked again. A verifier receiving a lapsed proof
does the same before accepting it. This holds under every ruleset (DEP-18): it only narrows what
convicts. (Regtest `confiscation-answer`, 2026-11-04: a judge that followed the base ledger but read
nothing of it on the relay challenged a confiscation, could not rebuild it from the answer, which
carries only the dispute's updates, without the base chain, and proved an honest lottery participant
when the window closed. Both implementations now rebuild from the judge's own base chain plus the
answer.) Vector: `vault_spend_anchor.txt` (`judge` lines).

**A read cut short found nothing out.** Anyone can publish large events under a ledger's tag, and so can the
accused. A judge MUST ask for the answers of each key the spent ledger has seated or been operated by under
that key's name, apart from everyone else's, and know that the relay finished. It learns whose those are from
the ledger's own chain, as its replica and the relays hold it: a judge that looked only in its replica, and had
none, knew nobody to ask for, and 32 answers by anybody left it without a verdict for good (vector:
`answer_parties.json`). Only where neither gives it the chain does it have to read everyone's. Where the relay did not finish, the judge
cannot read where answers go, and reaches no verdict. It MAY bound what it reads of one key's answers **to
the spend it judges**: newest first, until it holds 64 of them or 16 MB, whichever comes first. It MAY also
stop where a read is cut short and the key has published one larger than 250 kB there (the largest answer on
record is 98 kB). What a key publishes past that is its own loss, and holds off no verdict on it. A bound over all the key's
answers for the ledger is not enough: anyone can challenge an honest signer over 70 old spends, and its 70
honest answers would bury the one that matters. An answer therefore carries the spend's `txid`, as its
content writes it, in a tag `x`, and a judge asks for those by key and `x`; it also reads the key's newest
64 without regard to the tag, for an answer published before this rule. A node
SHOULD NOT answer a challenge of a spend again with nothing new to say, whatever anchor or fault the new one
names; what it does publish again SHOULD hold all that its earlier answer to that spend held, so that the
newest is the one that matters. Of the arm manifests that rebuild a spend (DEP-03 §Arm manifests) it SHOULD
publish one: a set that also names arms the cut drops rebuilds the same spend, so a disputant with a few such
arms can make any number of them, and they would push the signer's own updates out. What a judge keeps of answers it counts by who **published** them, not by
who signed the updates in them: anyone can publish an honest signer's own old updates. Answers by anyone
else it SHOULD read as well; that read may be cut short without holding off a verdict, or any stranger could
hold off every one. An honest signer's answer is published under its own key. (Found 2026-12-17: 32 large
answers by a stranger hid an honest signer's from both implementations.)

The tag only helps to find an answer: what an answer says is its content, whose `txid` is the one that
counts. One without the tag, or with a wrong one, is worth the same once the second read has found it; a
signer that tags its answers right never depends on that. Each part of an answer sent in parts is an answer
and carries the tag. Vector: `challenge_answer_tags.json`.

**A judge reads the ledger below the dispute to the end, or reaches no verdict.** A confiscation is rebuilt
from every update of the ledger up to the dispute's fork point, and from what each disputant signed between its
`DisputeEnter` and its arm. With one of those missing it does not rebuild. "No confiscation" then accuses its
honest signers, and no other check catches it. So a judge MUST NOT find a spend to be no confiscation while it
knows that it lacks one of them, whatever kept it: a relay that gave a page of its newest events, that timed out,
failed or closed the request, or the judge's own limit on what it reads. It has no verdict (§Judging a proof, *No
verdict*), judges the spend again later, and SHOULD go on reading where it stopped: a limit on one call is no
limit on the ledger. A spend that does rebuild from what it has is excused all the same. What it lacks:

- With no replica of the ledger, any sequence of its chain (each custodian's part of it) from 0 up to the higher
  of two: the one at which custody last moved, and the highest `last_valid_sequence` named in the dispute by a
  seated member's `DisputeEnter`. An entry does not count here when the judge holds the update it chains to and
  that update is not on the ledger's chain. An entry of anyone else does not count: anyone can name a sequence that is not there.
- With a replica, any sequence below the last one it has of that chain. Past it the chain ends once the relays have
  finished and have nothing of a custodian's there: else one member could hold off every verdict by naming a number.
- The parent of an update of a fork that is not a `DisputeEnter`, until the relays have finished and do not have
  it: the sequences from the highest of the same signer's below it that the judge has, that one included, up to
  the one below it. A fork holds operations of any kind there (its disputant seats a quorum of its own), so a read
  by operation misses them. It is the parent that is lacking, not a number: a disputant that yielded and entered
  again signed two branches, two updates at the same sequences, and a read of the sequences missing between two
  of its updates finds none missing. (Found 2026-12-22 on regtest's record, ledger 023f5078: a `DisputeYield` and
  a `QuorumAddMember` at 23, the arm at 28 on the second branch; 59 honest confiscations were found to be none.)
  Vector: `fork_branches.json`.
- The same for an update of the chain whose parent it lacks while another update stands at the sequence below:
  which updates are the chain's is told by what the judge has, and an acquire whose own fork it cannot chain
  back to the entry takes its author's updates from that entry up for the chain's, another branch's among them.
  (Found 2026-12-22 on regtest's record, ledger 0f8ead80: the first branch's arm and yield at 16 and 17 stood for
  the chain's `QuorumAddMember`s there, which nobody asked for, and the confiscation at 34554 was found to be
  none.) Vector: `acquire_branches.json`.
- What one signer has at a sequence says nothing of another's there, nor does who published either: a judge asking
  for the sequences a gap spans asks until it has, at each, an update of every signer whose gap spans it, whoever
  published them, or the relays have given all they hold there. (Found 2026-12-23 on regtest's record, ledger
  1445c7f2: one disputant's `QuorumAddMember`s at 14..22 were published only under another key, beside the other
  disputant's, whose copies filled every page of the read by number; the judge took the sequences as read once the
  other's came, its arm at 23 reached no entry, and five spends had no verdict.) Vector: `judge_read_publishers.json`.
- A sequence read alone and not to the end (the relay gave pages of copies, or the reader its page limit) where a
  signer whose gap spans it still has no update is not all the relays hold there: the read says so, and no gap is
  taken as read from it.
- A judge's reading that runs out of time keeps where each of its walks got to, with what it read, and the next goes on
  from there: down from where it stopped, or, past the end, only what is newer than the newest it saw. A stranger's
  copies in front of what is read are so read once, not on every reading. A place is never kept without what was read
  before it.
- What is kept of the ledgers judged is let go, for room, never by the ledger's own reading and complete readings
  before unfinished ones, the one asked for longest ago first. An unfinished reading let go, or longer alone than all
  that is kept, is said to be in the judge's no verdict: its next reading starts again.
- Any update an arm stands on: once the relays have finished, a judge MUST check that every `DisputeArmed` of a
  member that entered, off the ledger's chain, chains back through what it has to a `DisputeEnter` of its own
  author's. One that does not leaves no verdict, whatever the relays said they had: a branch they withheld
  must never become a rebuild without that arm. Vector: `fork_branches.json` (`unreached`).

Everyone's updates stand under one ledger tag, so a judge SHOULD ask for the dispute's own operations first (`t`),
then for the rest by sequence (`n`), the custodians' and the disputants' by name before anybody else's, and for
fewer sequences at once where strangers crowd the answer. It SHOULD log the first sequence it lacks. A node SHOULD
NOT take an update's absence from such a read for the end of the chain because strangers' updates are there, nor
its presence from anyone but a custodian. Vector: `judge_lacks.json`. (Found 2026-12-17 on regtest's record, read
500 events at a time as real relays give them: of ten honest confiscations on long ledgers both implementations
found six to be none, and had no verdict on four.)

**How long a ledger can be, and who can still judge it.** Rebuilding a confiscation replays the ledger from its
start, so the work grows with its length and no read makes it shorter. A member keeps the whole ledger on disk,
and MUST build, sign and judge from that and not from what it keeps in memory or from what a relay still has. A
judge without a replica has to read all of it first. Where the ledger is longer than it reads and rebuilds within
the time it gives a proof, it has no verdict, and that is the right answer: it neither enters nor arms on the
proof, accuses nobody and excuses nobody. It SHOULD say so with the length it read. The theft is still judged by
the ledger's own members. What is lost is the disputes that judges without a replica would open on the signers'
other ledgers, so an operator of a very long ledger is held by its own quorum and by less beyond it.

**A relay that is gone.** A judge reads the relays that are there and acts on what they give. But an answer that only a relay now gone holds is not seen, and that nobody answered, or that a member did not enter a dispute, is known only where every relay has been asked. So a verdict that rests on somebody's silence (a lapsed challenge; a `DisputeDereliction`), whether the node is about to publish it, accept it or judge it as the ground of an entry, is no verdict while one of the relays the node is set to use is not connected. The node MUST say which relay it waits for. It does not wait for good, or one dead relay would protect every thief. With `P` half (rounded down) of the fewest `dispute_response_blocks` the node has declared on any ledger it is a member of, at most 144 and 144 where it declared none:

- it waits for a relay that has been gone for fewer than `P` blocks, and not for one that has been gone longer;
- it waits with one verdict for fewer than `P` blocks in all, counted from its first judgement of it, whichever relays come and go meanwhile.

Both are counted in blocks by the node's own tip, and kept across a restart. After that the verdict is reached on what the others give. Since the node's own time to enter a dispute is at least `2P`, at least half of it is left then. A node SHOULD try a relay that was not there when it started again at intervals, and say which one has been gone for longer than `P`. A relay that is connected and does not finish a read is the case above, not this one. Vector: `relays_gone.json`.

**A challenge nobody could hear.** The window of a challenge is the time others have to answer it. A judge that published one SHOULD NOT prove its lapse before `w` blocks have passed since a relay confirmed the challenge to it (DEP-04 §What is sent once).

**A challenge is read to the end as well.** A signer that misses a challenge does not answer it, and stands
accused when it lapses. It SHOULD read every challenge of the ledgers it follows, those published while it was
away too, whatever a stranger heaps on top of them.

**A chain view that is not today's.** A chain backend that is syncing, or stuck, answers every question
without an error and knows none of the recent blocks. A node MUST hold back from judging, entering,
arming, confiscating and signing a confiscation while its backend reports headers more than one block
past its blocks, reports its first sync, has not answered for 2 minutes, or has a newest block more
than 3 hours old, or 2 hours ahead, by the node's clock. While it lacks blocks it has headers of, or does
not answer, the node MUST also refuse to cosign; in the other cases the height rule of DEP-02 suffices.
(On regtest, where blocks come when
someone makes them, the first sync and the age of a block say nothing.) What it would have judged has no
verdict, and is judged once the view is in order. A node SHOULD tell its operator at once, and SHOULD
list what has no verdict, since when and why.

**A block that cannot be read.** A watch that scans blocks for spends of vaults MUST NOT pass a block its
backend did not give, and MUST judge the spends it found in the blocks after it. A pruned backend never
gives an old one: past 288 blocks below the tip the watch goes on, and SHOULD tell its operator which
block it has not seen. When the backend does not give the tip's block either, it waits at any depth.
(2026-12-16.)

What an answer is not. A child of `H` that is not a rotation naming the spend proves nothing about
the spend's signers: it is exactly what an honest confiscation looks like (the operator's own next
update, past the fork point), and what an equivocating operator leaves beside a real rotation; such
an equivocation is proven as `Equivocation` against the operator, who does not sign a Tier-0 spend.
Nor is the absence of an answer on a replica: a replica may lag (Signet soak, 2026-10-21: a member
whose replica missed three updates before a rotation's `QuorumBegin` proved all five signers of an
honest rotation; members that did not follow the ledger accepted the proofs).

Why this cannot frame an honest signer: a member signs a rung only for a final `QuorumBegin` that
names it (DEP-03 §Rotation ordering), and a confiscation only as the byte-identical rebuild of a
dispute it holds. Whoever signed an authorised spend therefore holds its answer, and the window gives
it `w` blocks to publish one that is already on the relay.

**Authorised confiscation.** A spend of the vault is a confiscation, and excused, iff it is byte-identical (without its witnesses) to a rung of the confiscation ladder (DEP-03 §Confiscation ladder) the rules build from public state: the ledger's history (its operator's chain up to the dispute's fork point, found from the dispute: the update at that sequence that the `DisputeEnter` naming it chains to by its `previous_hash`, and back from it by hash links to the `LedgerOpen` that derives the ledger's id. Nothing else the operator signed is read: not its updates after the fork point, the fault among them, so a fault that does not replay never stops the rebuild; and not an update beside that chain at any sequence, whenever it was signed, so an operator cannot unmake a confiscation by signing a second update below the fork point afterwards. Vector `confiscation_sibling.txt`. **Which entries count, and for what.** An entry counts toward the fork point when its signer is seated: a member of the `QuorumBegin` governing the sequence the entry names. An entry of anyone else counts only when no seated member has entered (anyone can sign a `DisputeEnter`; a stranger's naming a lower sequence must move nothing). **The dispute's fork point** is the highest `last_valid_sequence` a counted entry names on a chain its quorum stands behind (DEP-03 §"Where a dispute starts"): the anchor is that update's, the governing `QuorumBegin` is the latest at or below it on the disputed chain, which the vault the spend opens selects (DEP-03 "Which `QuorumBegin` governs"; vector `confiscation_strange_quorum.txt`), and the obligations are the state there. That state, never the builder's own fork's nor one at a sequence a proposer names, gives a respectful confiscation's lottery output (vector `confiscation_respectful_spread.txt`). The replayed chain ends at the fork point. **Different branches:** a confiscation is excused if it rebuilds from any branch a counted entry chains to, provided every update on that branch conforms and carries its cosignatures at the threshold; so a branch the operator writes alone, to make a theft rebuild, excuses nothing. A judge also excuses what rebuilds from the lowest sequence a counted entry names, the fork point before 2026-12-16. Vectors `confiscation_entries.txt` (a member's latest entry is the one that counts, DEP-03 §The dispute), `fork_support.json`. An update whose signatures do not verify is no part of the public state), the public `DisputeArmed` updates on the disputants' forks, the DEP-03 eligibility cut as of the spend's block (arms above it do not count), the confiscation obligations, the fee rule, the anchor (the fork point's, DEP-03 §On-Chain State Anchor), the shape the dispute's grounds give (respectful iff every `DisputeEnter` is for a lapsed quorum), and the tier its nLockTime names (a confiscation tier, never the tie-breaker). Its lottery may be over the set the cut yields for any subset of the arms, a proposer having seen fewer late arms, with that subset's snapshot for the obligations. Anything else, a lottery the cut never yields, another amount or an extra output, is not a confiscation answer. Nothing is excused because the verifier built, cosigned or saw it, and a verifier that missed the dispute rebuilds it from the relay and reaches the same verdict. Vectors: `authorised_confiscation.txt`, and `confiscation_past_fault.txt` (signet soak ledger 6056fb38, 2026-11-04: the operator's chain carried on past the fork point with a colluding majority's invalid credit, a judge that replayed it could not rebuild the honest rung 1 that confirmed, and its challenge lapsed into contagion against an honest participant). Also `confiscation_rule_break_pending.txt` and `confiscation_rule_break_later.txt`: the fault is a cosigned `TransferLock` whose balance commitment is off, with a transfer pending at the fork point, and in the second with two updates the operator built on the fault; what is confiscated is the state before the fault, whatever a replica did with it. Under `grounded-arms-v7` the cut disregards arms without grounds (DEP-03 §Grounded arms): a lottery over an arm whose `DisputeEnter` has no grounds is not a confiscation answer. Under `strict-lottery-v8` (DEP-18) a lottery that includes a key in `Accused(grounds)` (DEP-03 §The accused never win: the operator at the fork point, and the keys the grounded proofs convict) is not a confiscation answer either; under an earlier ruleset it is still the cut of a subset of the arms. Vector: the `judge` cases of `lottery_accused.txt`. A judge that cannot yet judge an arm's proven ground reaches no verdict on the spend (it neither accepts it as answered nor challenges it) until it can, so missing evidence never becomes an accusation. Vector: `grounded_arms.txt`. Under `strict-lottery-v8` the arms are those of a published arm manifest (DEP-03 §Arm manifests): a spend is a confiscation answer iff some valid manifest rebuilds it, never through each armer's latest arm.

## Embedding

The 32-byte `proof_hash` is embedded into a ledger chain as wallet-controlled data — typically as the `nonce` field (type 210) in a self-transfer (see DEP-09). Once the operator signs an update containing this hash, the evidence is causally ordered.

Embedding is for evidence that is not itself cryptographic proof of non-conformity, and whose proof depends on when something was known: an uncredited lightning payment (type 2), whose preimage says nothing on its own about when the payment settled, and censorship (DEP-11, DEP-12). A type 2 proof's embedding is part of its evidence and found by its verifier, on the accused's ledger only (§Uncredited Lightning payments, proposed), so no broadcast has to carry one. A proof whose evidence already is cryptographic proof of non-conformity needs no embedding and no causal chain, and verifiers MUST NOT require one: an uncredited on-chain payment (type 1), a stale or non-conforming co-signature (type 3), a dereliction (type 4, which carries its disclosed original proof and the member's own later signed update), a non-conforming update (type 5), a winner collateral deviation (type 6), an equivocation (two signed updates at one sequence), an unauthorised vault spend (list item 7, wire type 10), an unhonoured obligation (type 11), and an expired quorum (block-anchored). Its evidence verifies on its own, and a quorum member reporting its own operator after the fraud could not embed it anyway: the accused chain now contains the fraud, honest members never co-sign past it, so no causal link to the accused ledger can form.

An uncredited on-chain payment dates itself: the payment's confirming block is on the chain, and the proof update is signed by the accused and dated by its own signed `block_height` at least the ledger's `service_response_blocks` later (§The payment), with no credit of the payment at or before it. That is the ordering an embedding would give. (Before 2026-11-04 the reference required an embedding for it and cl-deposits did not, so cl members entered disputes on offer proofs that Rust members refused; the rule below closes that.) Migration evidence (DEP-20 §8.3) is self-evident for the same reason.

**Entering a dispute.** A member MAY enter a dispute, and arm it, on a proof it holds whose evidence verifies (§Verification), after verifying it as §Verify before publishing requires. It MUST NOT refuse one for a missing or placeholder embedding, and a publisher SHOULD omit the embedding. Under `grounded-arms-v7` the `DisputeEnter` carries the proof (DEP-02 TLV 345, DEP-03 §Grounded arms), so the grounds it was entered on are judged by the same evidence. Entering is a member's action, never the operator's (§Enter, "The accused never disputes itself"), not a verdict on anyone: this rule holds under every ruleset (DEP-18 §intrinsic changes of october 2026). *Where it forks.* A proof of a faulty update on the disputed ledger forks from the update before the fault: `last_valid_sequence` is the fault's sequence minus one. An equivocation is a fault of the version its quorum did not cosign (2026-12-16): a member whose own chain has the sequence signed twice, and every update through its tip cosigned at the threshold, forks from its tip, so the operator takes no deposit out of the ledger by signing a second version of an old update. Only a member that holds no such chain forks before the sequence signed twice. A proof of an omission (an uncredited on-chain or lightning payment, an unhonoured obligation, a dereliction) or of a lapse (an expired quorum) forks from the disputant's tip: the update it cites as evidence is valid, stays in the disputed history, and the proof must verify from the fork itself (the payment is then recorded as owed, §Confiscation obligations). Which of a dispute's entries gives its fork point: DEP-03 §"Where a dispute starts". (Regtest, 2026-11-04: the reference forked offer-proof disputes before the evidence update, so its own fork could not verify the proof and the payment it disputed over was never recorded as owed.) Vector: `dispute_entry.txt`.

The embedding is on the accused operator's own ledger. (Earlier drafts also took a quorum member's ledger, entangled at its next co-signature, and any ledger further off. Nothing in a causal link says that it was made after the embedding.)

## Broadcast

A fraud broadcast (Kind 9101 Nostr event) contains:

- **proof**: the hashable evidence (proof type, accused, ledger_id, evidence)
- **embedding** and **causal_chain**: optional, and ignored, whatever they hold. Earlier drafts named there where the hash was placed and the co-signed updates that led from it to the accused ledger.

**Verify before publishing.** A node MUST NOT publish a proof, nor enter or arm a dispute on one, that it has not verified as any verifier would (§Verification): from the history, never from the replica state that refused the update. A replica's state can be wrong, for example an update applied twice by two writers; a replay that accepts the update means the fault is the replica's, and the node repairs its replica and accuses no one. Only the published proof is ever judged, so a proof its own author cannot verify is the false accusation every other rule here exists to prevent. (Signet soak, 2026-10-30: a cl replica caught up one ledger from three threads, applied a transfer twice, refused the operator's next balance commitment, and published a NonConformingUpdate and four contagion proofs that every verifier, including its own a few seconds later, rejected.) *Informative.* The replay starts from a checkpoint the node itself replayed, never from its live state: every N updates (1024 in both implementations) a node replays the segment since its previous checkpoint from that checkpoint and compares the result with the state it keeps up to date update by update. A difference is the node's own fault; it replaces its live state with the replay, logs it, and accuses no one. Verifying a proof then replays only from the newest such checkpoint at or before the fault's predecessor, so its cost does not grow with the ledger. There is deliberately no retraction. A node that publishes a false proof has shown that its verdicts cannot be trusted; its standing refusal to cosign that ledger ("we disputed it") keeps it out of that ledger's quorum, which is the right outcome, and a later message saying otherwise would change nothing about that. DEP-22 (draft, parked) describes proofs judged only from signed evidence; it is motivated by verification cost and light verifiers, and is not needed for correctness.

**JSON form.** A broadcast proof is the JSON object `{proof_type, accused, ledger_id, evidence:
{<variant>: {...}}}`, where `<variant>` is the proof type's name. The one exception is an
`UncreditedOnchainPayment` with migration evidence, whose variant is `UncreditedMigration`. Every
byte-string field in the evidence (block hashes, txids) is lowercase hex. A reader also accepts
the earlier array of byte values. A proof that does not parse is logged and dropped, never
silently ignored. Vector: `proof_json.txt`.

*One reading.* A text is one proof, or it is none, for every reader: in a broadcast, in a `DisputeEnter`, in
the evidence of an `ObligationRecord` (which the fold reads, so that two readings would be two ledgers), and in a
proof another proof contains. It is none if

- it is not UTF-8, or an escape in it names half of a character, or it nests more than 127 arrays and objects, its
  own included, even where what nests is ignored;
- a number in it, even one that is ignored, is not a whole number from 0 to 2^64-1 written in digits alone (readers
  round, overflow and underflow the others each in their own way);
- any object in it names a key twice, after escapes, even where the key is ignored;
- `proof_type`, `accused`, `ledger_id` or `evidence` is absent, or the evidence is not an object with exactly one
  variant, one that this section gives the proof's type;
- a field of the variant is absent, or is not of its kind: text; a whole number written without a point or
  exponent, in range (heights, `vout`, confirmations and expiries below 2^32, the rest below 2^64); a hash or a
  DEP-06 type 2 `deposit_id` of the right length; an array of texts.

Optional fields may be absent or `null`: an offer's `min_sats`, `max_sats` and `operator_signature`, an invoice's
`operator_signature`, a migration's `source_chain`, a vault spend's `challenge_update` and `lapse_block_hash`. An absent `deposit_id` or
`descriptor` of an offer, and an absent `source_notice_update`, `source_qb_update` or `uncredited_proof` of an
unhonoured obligation, reads as empty text. A field the variant does not have is ignored. Hex, wherever it is
judged, is an even number of hex digits and nothing else, and a public key is a compressed point of the curve. A text
is hashed as its UTF-8, whether it was written in escapes or not. An offer whose `funding_address` is longer than 255 bytes is
no evidence, since what is signed holds its length in one byte. Vector: `proof_reading.json`.

*Copies.* `proof_hash` does not cover the cosignature, the block or the proof update, so a copy that is refused may have
the hash of a proof that is true. A verifier MUST NOT drop or refuse a proof because another with its hash failed. One that
keeps only so many proofs it cannot judge yet MUST NOT lose a true one to a crowd of false ones: whenever it had no room,
it SHOULD read the ledger's proofs from the relays again, to the end and not only a relay's first answer, until it can judge them.

*Room.* Anybody can make a key, open a ledger and publish a proof that names it, so what a member keeps MUST be bounded by
the ledgers it cosigns, in bytes as well as in number, and not by the ledgers others name. A member keeps a proof only if, true, it would
have the member dispute a ledger it cosigns, and counts it against that ledger. It keeps no other: when it comes to cosign a ledger, it
SHOULD read that ledger's proofs from the relays, to the end. A ledger it fetched only to judge a proof SHOULD be dropped again
when others take its place, and fetched anew if a proof needs it.

## Verification

A verifier checks the proof's own evidence, and nothing else of a broadcast.

**Judging a proof: missing history is not invalidity.** A proof rests on history: a fault update at sequence N follows the update at N-1 at the latest, so it binds to the ledger only through a replica that holds that predecessor; an omission rests on the accused's update at its proof sequence (`proof_sequence`, or the sequence of its `proof_update`); a contagion, vault-spend, stale-cosignature or dereliction proof rests on the named ledger at the named sequence; QuorumExpired and WinnerCollateralDeviation rest on no ledger sequence. These are the proof's *history needs*. A member whose replica of a ledger the proof rests on has not reached the needed sequence (or that holds no replica of it) cannot judge the proof yet. Such a member MUST NOT treat the proof as invalid; it SHOULD hold the proof, catch that ledger up, and judge it once caught up, and only a proof that fails verification with every need met is invalid. The needs are an upper bound (a fault that skips, signed at T+2 onto T, rests on T), so a member SHOULD also judge a held proof again when its replica advances. A member that holds no replica of a ledger the proof rests on reads that ledger on the relays, where no tip of its own advances; it SHOULD judge a held proof again periodically (every 60 seconds in both implementations), within the same bound. Otherwise one that could not read while a relay refused never judges it again once the relay answers. Holding is bounded: a member SHOULD hold at most 32 proofs, and at most 256 KiB of them, per ledger it cosigns, preferring those nearest to judgeable when full, SHOULD drop a proof held for two hours unjudged (one that waits for a chain that does not answer is not late), and SHOULD NOT wait on the catch-up while handling other traffic. A proof's hash does not cover all it is judged by (a cosignature, a `proof_sequence`, the chain it carries), so proofs held are told apart by all their fields and not by the hash: the verdict on one, or its presence, MUST NOT end or prevent the wait of another that has its hash. Anyone can make any number of such copies, so those of one hash count as one of the 32, a member SHOULD hold at most 4 of them, and a copy MUST NOT displace any proof. What finds no room is on the relays still: a member SHOULD read the ledger's proofs there again, all of them, within a minute or so of the first that found none, whatever comes in between. Anyone can send any number of proofs under any number of keys, so a member SHOULD bound the share of its time that judging takes and not the number it takes from a sender, SHOULD check what costs little first, and MUST NOT treat a proof as invalid, or drop it, because it takes long to judge. A member asked whether a ledger has a verified proof (the cosigner of a confiscation) that has not read every proof about it MUST answer that it has no verdict, never that there is none. Otherwise delivering a proof ahead of the updates it rests on would strip a briefly lagging member of its standing in the dispute, and a flood of proofs that reach far ahead would be a way to grow its memory. (Regtest, 2026-11-20T08:02:51Z: deposits-rust ref7, about 3 s behind ledger `7341c3d1` at seq 4, received four NonConformingUpdate proofs of a seq-9 fault, refused each for good as "follows an update that is not in this ledger's history", caught up milliseconds later and never judged them again: it never forked, armed or proposed.) Vector: `proof_history_needs.json` (`needs` per evidence type; `verdicts`: `judge`, `park` or `refuse` for given replica tips and verification results).

## On-chain vs Lightning Evidence

**On-chain** (autonomous): the wallet has all evidence — the offer, signed and cosigned, block height proving confirmations, absence of credit on the ledger. The fraud proof is constructed and embedded without interaction.

**Lightning** (interactive): the wallet has the invoice, signed and cosigned, but NOT the preimage. The payer must provide the preimage (their receipt of payment). Only then can the wallet verify `SHA256(preimage) == payment_hash` and construct the proof. Without the preimage, the wallet can only flag the invoice as outstanding.

## Dispute Lifecycle

### Enter (disc 54)

When a quorum member detects fraud (via Kind 9101 broadcast or direct observation), they (never the ledger's own operator, below):

1. Create a fork of the disputed ledger from the last valid sequence
2. Append `DisputeEnter` with the reason and last valid sequence
3. Append `DisputeArmed` with a commitment hash (HASH160 of a secret preimage) and target reserves address

A member signs at most one `DisputeEnter` on a proof for all the faults that lie under one `QuorumBegin`, however often a proof arrives. Its fork from such an entry carries every other proof while no `QuorumBegin` later than its fork point is in effect. Once one is, it carries every proof whose `last_valid_sequence` is below that `QuorumBegin`, the same proof again included. Only a fault at or past the `QuorumBegin` in effect opens a new fork. (A custody change ends this: faults of the new custodian are disputed afresh.) (A member whose entry the dispute's fork point has left behind enters again there, DEP-03 §"Where a dispute starts".) Anyone can send a proof again. Signet 5effb9e8, 2026-11-20: four members signed 6 to 9 entries each at one sequence, with an arm behind nearly every one, one for each copy. Vector: `expiry_dispute_ends.json`, its `punitive_fork_reuse` cases.

**What a member entered on, the others judge.** A member that receives another seated member's `DisputeEnter` carrying a proof about that ledger (DEP-02 TLV 345) SHOULD judge that proof as if it had come as a Kind 9101 event, and enter or not by its own verdict. Anyone can publish events of Kind 9101 under a ledger's tag, and a relay gives only its newest few hundred of any one second, so false proofs can hide a true one from a member that did not hear it when it was published. A `DisputeEnter` is signed by the member: nobody else can make one in its name, so one member that heard the proof is enough to tell the rest.

**The accused never disputes itself.** Only a member enters a dispute, and the ledger's operator is not one. A node MUST NOT enter a dispute, or sign a `DisputeEnter`, on a ledger it operates (its key is the ledger's current operator, the custodian after any `DisputeAcquire`), and MUST NOT act on a proof that accuses its own key, whatever the proof's type, ruleset or grounds, and whichever path reached it (a received proof, its own expiry or conformance watch, a restart). Each fork it opened would put a second update under the operator's key at the fork's first sequence, next to the one its own chain carries or will carry, so the fork is an Equivocation proof against itself (§Fraud Proof Types) that any member holding both may publish. A fork a node opened on a ledger it operates is **void**: it is not a dispute and carries no grounds, its holder MUST NOT publish, republish, arm or yield it (a `DisputeYield` is one more update under the same key) and SHOULD discard it, and a member judges the ledger by its chain alone. It does not excuse an equivocation already published: the two updates are still signed, and still a proof against the operator. (Signet soak, 2026-11-19/20: deposits-rust ref4, operator of `5effb9e8`, received a QuorumExpired proof against itself, forked its own ledger at 432509 and signed a `DisputeEnter` at 432510; half an hour later it signed its main chain's 432510. A restart the next morning republished the fork, and four members proved Equivocation.) Vector: `self_dispute.json` (`proof_cases`: an operator that receives a proof against itself opens no fork and signs nothing; `fork_cases`: what a node does at startup with a fork it holds).

### Lottery

The lottery determines which quorum member takes custody of the disputed ledger. Selection happens *on chain*, enforced by a Tapscript that only lets the script-determined winner spend the lottery output. Off-chain agreement on the outcome is not required. DEP-03 §"Custody Lottery" summarises the flow; the construction is specified here.

#### Phase 1: Commitment (DisputeArmed)

Each participating quorum member appends `DisputeArmed` to their fork with:

- **commitment_hash**: `HASH160(preimage)` where `preimage` is a 17-to-76-byte random value chosen by the member, independent of how many others arm. The preimage MUST be fresh per dispute and per round: a member MUST NOT commit, in a dispute or a re-arm round, a preimage it committed in another, including another dispute of the same ledger. A preimage revealed in one dispute is public, so reusing it lets anyone compute that participant's contribution before the next draw's arms close, and the lottery script commits to nothing but the participants' keys and hashes (not the ledger, the dispute or the round), so nothing on chain stops the reuse. A member that derives its preimage deterministically (to recover it after a restart) MUST bind the dispute's identity and the round into the derivation: at least the fork's `last_valid_sequence`, and it SHOULD also bind the chain hash of the update at the fork point (two disputes of one ledger can fork at one sequence on different branches). (cl-deposits before 2026-11-20 derived it from the node key and the ledger id alone, so every dispute of one ledger reused one preimage; deposits-rust binds `last_valid_sequence` and the round.) The preimage's *length* contributes the entropy: `contribution = LEN(preimage) - 16` lies in `1..=60` (`LOTTERY_CONTRIBUTION_RANGE = 60`; 76 bytes stays within the 80-byte standard tapscript stack item).
- **target_reserves**: the bitcoin address where the member wants their winnings sent if they win
- **armed_block**: the block height at time of arming
- **replacement_collateral_outpoint**: txid + vout of an unspent UTXO the disputant controls and pledges to commit to the new vault if they win (see DEP-03 §"Replacement collateral declaration")
- **replacement_collateral_amount**: the value (in sats) they pledge to commit from that UTXO; must satisfy `≥ obligations × collateral_ratio + claim_fee_estimate` where `obligations` is the total deposits owed at `last_valid_sequence`

Members must arm within `dispute_arm_blocks` after `DisputeEnter`, for a member that enters again after its later one. Late entries are excluded. Of the armers within the window, only those whose replacement collateral passes the eligibility snapshot in DEP-03 §"Replacement collateral declaration" are lottery participants; a failing declaration excludes that armer and never stalls the dispute. A single participant takes custody without a draw. `dispute_arm_blocks` is recorded in `QuorumAddMember` so all parties agree on the obligation at join time.

The participant ordering (canonical, derived from sorted `quorum_pubkey`) and the committed hashes go into the lottery script that the confiscation transaction will lock funds into.

#### Phase 2: Confiscation

After the arm window closes, the recovery quorum (quorum members minus the disputants — the disputed operator + non-arming members) cosigns a confiscation transaction that spends the disputed reserves UTXO to a new Taproot output: the **lottery output**. The required recovery-quorum threshold for the confiscation cosignature follows the lifecycle schedule in DEP-05 §Lifecycle: a strict majority of the recovery quorum at Tier 0 (immediately past `quorum_expiry`), a minority at Tier 1 (`quorum_expiry + 720`), a single recovery-quorum member at Tier 2 (`quorum_expiry + 4032`). The confiscation transaction's on-chain spend witness uses the matching on-chain tier from DEP-03 §Spending Tiers, so on-chain and off-chain authority always agree at the chain tip when the confiscation TX is signed.

Its tapscript tree (internal key: the NUMS point) contains, for the k eligible participants in
canonical order (sorted x-only pubkey), `2 ≤ k ≤ MAX_LOTTERY_PARTICIPANTS = 7`:

- **Full-set leaf** (no timelock): verifies every participant's preimage and lets only the
  `(Σ contribution) mod k`-th participant spend.
- **Revealer-subset leaves**: one per nonempty proper subset S of the participants (`2^k − 2`
  leaves), each behind `<LOTTERY_REVEAL_CSV = 72> OP_CSV OP_DROP`. A subset leaf requires a
  threshold of recovery-voter signatures attesting S (below), verifies the preimages of exactly
  the members of S, and lets only the `(Σ_{i∈S} contribution_i) mod |S|`-th member of S spend.
- **Recovery cascade** at CSV 144 / 1008 / 4032 with thresholds T / T-1 / T-2, and the
  timeout-recovery escape hatch at CSV 8064 with threshold 1, as before.

A sole eligible participant (k = 1) gets a plain signature leaf instead of the first two kinds:
it takes custody without a draw.

**Leaf scripts.** For a member list S = (s_0 … s_{m-1}) in canonical order:

    [ <72> OP_CSV OP_DROP                                      ; subset leaves only
      <v_0> OP_CHECKSIG <v_1> OP_CHECKSIGADD … <v_{r-1}> OP_CHECKSIGADD
      <T> OP_GREATERTHANOREQUAL OP_VERIFY ]                     ; subset leaves only
    for each i in 0..m:  OP_DUP OP_HASH160 <h_{s_i}> OP_EQUALVERIFY
                         OP_SIZE OP_DUP <17> OP_GREATERTHANOREQUAL OP_VERIFY
                         OP_DUP <76> OP_LESSTHANOREQUAL OP_VERIFY
                         OP_SWAP OP_DROP <16> OP_SUB  [OP_TOALTSTACK unless i = m-1]
    (m-1) × (OP_FROMALTSTACK OP_ADD)
    m = 1:  OP_DROP <pk_{s_0}> OP_CHECKSIG
    m ≥ 2:  for b in 5,4,3,2,1,0:  OP_DUP <m·2^b> OP_GREATERTHANOREQUAL OP_IF <m·2^b> OP_SUB OP_ENDIF
            for i in 0..m:  OP_DUP <i> OP_EQUAL OP_IF OP_DROP <pk_{s_i}> OP_CHECKSIG OP_ELSE
            OP_DROP OP_0  m × OP_ENDIF

`v_0 … v_{r-1}` are the recovery voters sorted by x-only key and T the recovery threshold. **The recovery voters** are the members, other than the original operator (the author of sequence 0), of the `QuorumBegin` governing the confiscated vault: the latest `QuorumBegin` authored by the original operator at a sequence ≤ the dispute's fork point (DEP-03 §"Where a dispute starts"). That `QuorumBegin` is always Q, the one that created the vault being confiscated: a stale `DisputeEnter` below Q (a dispute of a vault since rotated away, yielded or not) names no fork point, and reading the lowest over every `DisputeEnter` took the voters to a `QuorumBegin` whose vault is gone (regtest 8082521c, 2026-11-20: a stale yielded expiry dispute at sequence 4 under a confiscation of QuorumBegin 8's vault; vector case `stale_enter_below_q_takes_no_part`). Later `QuorumBegin`s (past the fork point, or on any fork) do not count. T = ⌊r/2⌋ + 1. *Under `strict-lottery-v8` (provisional, review):* the recovery voters are those members minus every
key in Accused(grounds) (DEP-03 §The accused never win), and r, T and every tier threshold are
computed over that reduced set by the same rules (T = ⌊r/2⌋ + 1; tiers T, T−1, T−2, 1, each at least
1). If no voter remains, the whole quorum is accused: the lottery has only its full-set leaf (or the
sole participant's signature leaf), so only the all-revealed claim works and any other outcome
strands. That is accepted, since no honest voter exists to attest a subset or move the output.
Vector `lottery_voters_accused.txt`. Every implementation derives the lottery address from this set (vector `lottery_recovery_voters.txt`); the
sum is below 64·m, so six conditional subtractions reduce it mod m. Witness, bottom to top:
`winner_sig, preimage_{s_{m-1}} … preimage_{s_0}, [voter_sig_{r-1} … voter_sig_0], leaf, control`
(an absent voter signature is the empty push).

**Leaf order** (it fixes the tree, and so the address): the full-set leaf; then the subset
leaves by decreasing |S|, and within a size in lexicographic order of member indices (the order
`combinations(range(k), m)` yields); then the four recovery leaves. Depths follow the existing
balanced layout (DEP-03): for M leaves with `2^(d-1) < M ≤ 2^d`, the first `2(M − 2^(d-1))` at
depth d and the rest at d-1. At k = 7 that is 131 leaves, depth 8, a 289-byte control block.

#### Phase 3: Reveal (CustodyLotteryReveal)

Once a rung of the confiscation confirms (DEP-03 §Confiscation ladder), each participant publishes a `CustodyLotteryReveal`
event (Nostr Kind 9106) carrying their preimage, within `LOTTERY_REVEAL_CSV = 72` blocks of the
confiscation's confirmation (the reveal deadline). The signature on the reveal binds
`(ledger_id, preimage)` to the participant's identity. A participant MUST NOT reveal while no rung
has confirmed (a rung in the mempool is not a confirmation): two proposers may race confiscations
over different cuts of the arms (any subset counted as of the confiscation's block is valid), and a
preimage published before one confirms lets a proposer choose the cut that makes it win. It SHOULD
wait a few confirmations (deposits-rust and cl-deposits wait 3) so a reorg cannot swap in a competing
cut either; the deadline leaves room for that (signet soak, 2026-11-08: four confiscations revealed
from the mempool never confirmed). Another participant's reveal, or a
request from anyone, is no reason to publish one's own sooner.

#### Phase 4: Claim and Settlement (DisputeAcquire)

**Everyone revealed:** the winner is `Σ(LEN(preimage_i) − 16) mod k` over all participants in
canonical order; it spends the full-set leaf at once.

**Some withheld:** after the deadline, let R be the set of participants whose valid reveals
(hashing to their commitment) a recovery voter has observed. The winner is the
`(Σ_{i∈R} contribution_i) mod |R|`-th member of R. It builds the claim, and asks the recovery
voters (`lottery_subset_attest`, DEP-04) to sign its sighash for the R leaf. An honest voter
signs only if: the confiscation has `LOTTERY_REVEAL_CSV` confirmations; R is exactly the set of
participants whose valid reveals it has observed; the requester is R's winner; and the claim
pays as in this section (the lottery output to the winner's `target_reserves`, with the winner's
replacement collateral as the second input, DEP-03). Withholding never helps the withholder: it
is not in R and cannot win. Custody always goes to exactly one participant.

The winner then:

1. Broadcasts the claim TX
2. Appends `DisputeAcquire` to their fork carrying `claim_txid` (the claim TX's hash), `new_custodian`, and `new_reserves_address`
3. Rotates the claimed output into a new quorum's vault, by the deadline below, and serves the ledger as its new operator

Losers append `DisputeYield` to their forks, transitioning them to Tombstoned state. Only the winner's fork continues as the canonical ledger.

**The acquirer's rotation** (ruled 2026-12-16: the winner rotates; the ruling set no deadline, and the one below is this document's choice). Until it rotates, the winner holds the reserves alone, under one key, on a ledger with no quorum. So a custodian MUST record the `QuorumBegin` that moves its claim output into a new quorum's vault within `service_response_blocks` of its `DisputeAcquire`: at a `block_height` no later than the acquire's plus the value governing at the acquire ([dep-05](DEP-05.md), the clock the confiscation residue already runs on). The duty does not lapse with the deadline, and does not depend on the inherited `quorum_expiry`, however long past. No proof or dispute ground yet covers a custodian that misses it. In particular the inherited `quorum_expiry` is no ground: it is the expiry of the quorum the dispute ended, and the custodian has no quorum of its own to lapse. A former member MUST NOT enter a `quorum_expired` dispute against a custodian that has not yet begun a quorum, nor join one a peer entered, nor enter one on a `QuorumExpired` proof; such a `DisputeEnter` is ungrounded (DEP-03 §Grounded arms) and can never arm. A member that holds one of its own, un-armed, drops it without signing anything more, and it does not stand in the way of a consent or a cosignature the member gives the custodian. Misconduct the custodian can be proven to have committed is disputed by the former members as before (proof 11). Vector: `acquisition_quorum.json` (`expiry_ground`).

The order is fixed, and is what keeps a vault that does not exist off the ledger:

1. It gathers consents (`QuorumAddMember`, DEP-05) for a quorum of valid size, under "Whom it seats" below. It never seats itself or an operator the ledger was taken from. A consent counts while its `membership_until` is more than 432 blocks past the tip.
2. It spends output 0 of its claim, whole but for the fee, into the new quorum's vault (DEP-03), keeping what it needs to repeat or replace that transaction across a restart. One claim funds one vault. It checks before it spends that the vault can be recorded ("What the vault holds").
3. Once the vault has the confirmations cosigners require, it records the `QuorumBegin` naming it, cosigned by the members it seats. It MUST NOT record one for a vault that is unfunded or unconfirmed. This `QuorumBegin` has no vault to rotate, so it carries no rungs and settles no exits (DEP-20 §3), and reserves and collateral keep the ledger's proportion, with reserves at least what it owes and collateral at least the floor.
4. It credits what the confiscation left unpaid, the residue (§Confiscation obligations), cosigned by that quorum. It MUST NOT credit any of it between its `DisputeAcquire` and its `QuorumBegin`: nobody cosigns there, and its members refuse the `QuorumBegin` of a chain that moved value without them.
5. Exits due when it took custody are paid by its next rotation, which it begins at once (DEP-20 §3), the residue first.

Each step is decided from the ledger and the chain alone, and taken again until it is done, so that a winner that stops at any point goes on from there.

*Whom it seats.* The vault will hold every depositor's funds, and an operator from outside the old quorum is a stranger: a key and an advertisement cost nothing.

- Former members first, those of the quorum the dispute ended. Three or more that consent seat a quorum by themselves, of the largest valid size. They are asked before any outsider, and no outsider is asked while one of them may still answer, so that a quick stranger does not take a former member's seat. The winner need not wait for the others once those that consented fill the largest valid quorum the former members could seat.
- With one or two, outsiders fill exactly the seats missing to the smallest valid quorum (3), never more.
- Outsiders alone MUST NOT reach the new vault's tier-0 threshold. With no former member consenting they would, so the winner seats nobody, logs why and tries again.
- An outsider MUST have `min_member_collateral` (DEP-05) at stake on ledgers of its own. The winner verifies it on the chain: for the newest `QuorumBegin` of each, the vault script rebuilt under the outsider's key is paid by a confirmed, unspent output, and what that output holds beyond the declared reserves, at most the declared collateral, counts. That `QuorumBegin` MUST be on the ledger's chain, verified from its `LedgerOpen`: the operator's signature alone proves nothing of what the vault owes, since it can copy a vault's `QuorumBegin` into ledgers that do not exist and call its depositors' reserves its own. An output counts once, however many ledgers name it, at the least any of them shows (2026-12-17). The default is a third of the claim output.
- The order in which outsiders are asked MUST be unpredictable to them (drawn at random by the winner), never the order of their keys, their advertisements or anything else they choose. Within that, the winner SHOULD ask operators of ledgers it already holds before those it knows from an advertisement alone, each group in random order: which ledgers it holds is its own choice, and a relay may carry any number of advertisements from operators long gone.

(What remains: from 720 blocks past the new `quorum_expiry` a later tier of a quorum of three takes one signature (DEP-03), an outsider's as well as another's, so such a quorum should be rotated, and widened, in good time. And an outsider's collateral may sit in a vault its own friends control; the rule makes a seat cost capital, not honesty.)

*What the vault holds.* Of a vault of V, collateral is V × collateral / (reserves + collateral) as the ledger had them, but no more than V less what the ledger *owes*, and no less than the floor the staged members ask (DEP-05); the rest is reserves. What it owes is its obligations and the residue it must credit (§Confiscation obligations). Beside that the reserves SHOULD leave free, where V has room, the slack an operator keeps for payments it has no room for (DEP-10 §Obligation Limits, "Slack"; 1,000,000 msat unless it is set otherwise), so that those credits are never taken from the residue's room, and what else the winner means to credit. A vault that cannot hold both what is owed and the floor cannot be recorded, so a winner MUST NOT spend its claim into one. The slack is wanted and not owed: a winner without a coin to pay for it sizes the vault without it. One spend may take at most 2% of what it moves, or 500 sats if that is more, as its fee. When the claim output cannot spare the fee, or is itself short, the winner adds a coin of its own, for the residue as for the obligations: what it owes is never less for what the claim holds. (The confiscation sized the lottery output for both, DEP-03, and the claim adds the winner's collateral, so only the fees and the floor can be short.) the source is then input 0 and the vault output 0, the coin input 1 and its change output 1. A replacement at a higher fee keeps all of this.

*What the claim should have paid (proposed 2026-12-17).* The vault also holds no less than the lottery output the claim spent plus the pledge the winner's arm declared, less the claim's fee, and then less the fee of each spend on the way. A member MUST refuse a `QuorumBegin` over less, and MUST NOT sign the move of a lapsed vault into less. A winner whose claim kept something back otherwise got its quorum all the same, at the floor: of 49,000,000 sats it could keep 46,490,000, and the depositors' cover fell from 60% to 20%. Nobody proves a `WinnerCollateralDeviation` today. This needs no proof: the winner makes the difference up with a coin of its own, or has no quorum. An honest claim always meets it.

- The arm is the one that counts for the claim's round (DEP-03 §Claim transaction), among those dated at or below the block the lottery output confirmed in. The declared amount counts as no less than what DEP-03 §Eligibility snapshot asked of every participant: what the ledger owes, × collateral / reserves of the disputed vault, plus 5,000 sats. So a smaller arm dated back saves the winner nothing that was promised.
- The claim's fee is what its inputs hold beyond its outputs. Only 2% of the sum counts, or 5,000 sats if that is more.
- It stands beside what the ledger owes and is not added to it: the vault holds the larger of the two. A residue that turns up later raises what is owed. It is paid for out of the cover as long as the floor allows, and beyond that by a coin of the winner's.

Vector: `acquisition_quorum.json` (`due`, `values`).

A payment on record that the winner's chain view cannot judge yet is waited for, while the first half of `service_response_blocks` from the acquire has not passed; then the winner goes on without it, and credits it later if its reserves have room. A record nobody can read stops no rotation. Vector: `winner_residue.json` (`amounts`; `slack`).

*What its members check.* Beside DEP-05's checks of any `QuorumBegin` with no vault to rotate, a member asked to cosign an acquirer's first one MUST refuse unless:

- the ledger's latest `DisputeAcquire` binds (§"An acquire binds once its claim confirms"): the claim is the custodian's own. A vault that descends from it does not show that, since a winner may pay its claim to another member's address;
- the vault is output 0 of a transaction whose input 0 is output 0 of the `claim_txid` of the ledger's latest `DisputeAcquire`, or output 0 of a transaction whose input 0 is, and so on back through at most 8 transactions;
- it holds at least the claim output less, for each of those transactions, the fee one spend may take;
- `amount` is at least the ledger's obligations and the residue on record on the winner's own chain (every member that holds that chain reads the same; a payment or a confiscation the member's chain view does not show yet is a refusal for now, not for good); and
- every update since that `DisputeAcquire` is a `QuorumAddMember`, a `QuorumRemoveMember` or a `QuorumJoin`, or credits residue as below. Nobody cosigns there, so anything else was moved by the custodian alone, and a member that cosigned the `QuorumBegin` would be accepting it.

Releases before December 2026 credited residue right after the acquire, and then no member cosigned their `QuorumBegin`: one payment of 300 sats, which an accused operator can leave on purpose, froze the ledger with its claim already spent into the vault. What such a chain credited was owed, so a member accepts there: a `DepositOpen`, which moves nothing; a `MigrationCredit` whose migration output the confiscation swept or the chain holds confirmed; and an `OnchainCredit` of a payment on record the confiscation did not pay, whole, to its own deposit, once. Vector: `winner_residue.json` (`early`: the operations since the acquire, the payments `owed`, whether the migration reached the ledger (false when absent), and the position of the first operation refused, or null).

The last condition is a member's refusal and not a rule of validity: a replica that replays such a chain accepts it.

*A vault whose quorum lapses first.* When the `quorum_expiry` a vault was built for passes before its `QuorumBegin` is recorded, that `QuorumBegin` can no longer be (it would be born expired, DEP-05). If the spend never confirmed, the winner replaces it with one into the vault of a quorum it seats afresh. If it did, the winner seats a fresh quorum and moves the vault into that quorum's, through the open tier of the lapsed one that takes the fewest signatures. It asks the lapsed vault's members for theirs with an `acquisition_sign` request (Kind 20101, the ledger's id as `l`):

| Parameter | |
|---|---|
| `unsigned_tx` | the spend, hex |
| `tier_index` | the tier of the lapsed vault it goes through |
| `ledger_sequence` | the winner's tip; a member behind it catches up first |
| `vault`, `next_vault` | `{members, quorum_expiry, ledger_hash, protocol_version}` of each: the 33-byte keys in hex, the hash in hex |

A member answers `{signer, signature}`: its 33-byte key and its BIP-340 signature of input 0's tapscript sighash (SIGHASH_DEFAULT), in hex. It MUST refuse unless the ledger's latest acquire binds and has no `QuorumBegin` after it; only the operations above follow that acquire; it is itself a member of `vault`; input 0 spends output 0 paying the script it builds for `vault`, which descends from the claim as above; that vault's `quorum_expiry` is not above the tip; `nLockTime` is the tier's and not above the tip; output 0 pays the script it builds for `next_vault`, whose members are exactly the ones staged and whose `quorum_expiry` is above the tip and within their commitments; and output 0 holds at least the vault less one fee, and at least the least vault that can be recorded. The sender is not checked: the ledger and the chain fix the transaction, whoever asks.

It SHOULD NOT record the `QuorumBegin` without the cosignatures of a majority of the members it seats, even at a tier that asks for fewer (DEP-05 §Lifecycle). Between the acquire and that `QuorumBegin` its custodian records only what establishes its quorum, and a `QuorumJoin` (DEP-05 §Joining); the custodian answers other requests with a retryable error.

From the acquire the deposed operator's quorum cosigns nothing, and members it had staged are no longer staged, from the fork's `DisputeEnter`. The members the custodian stages cosign its `QuorumBegin`, as they do a ledger's first. The quorum the dispute ended keeps one power until then: its members may dispute the custodian. Vector: `acquisition_quorum.json` (`cases`; `seats`, `outsider_collateral`, `amounts`, `descent`, `values` and `before_quorum` pin the rules above).

From that `QuorumBegin` the custodian is the operator in every rule that names the ledger's operator: the vault's script, the accused of a later dispute, and the voters of its confiscation read the custodian in force when the vault's quorum began, not the key `LedgerOpen` names. Between its acquire and that `QuorumBegin` the ledger has no quorum-gated vault, so a dispute of the custodian then has nothing to confiscate and no voters. A later dispute is the disputes forking off the chain at or past the latest acquire that moved custody: the winner's own `DisputeEnter`, arm and grounds from the dispute it won are the ledger's history, not part of it. Evidence about an earlier operator is still judged against that operator: a vault's spend, against the custodian whose `QuorumBegin` created the vault, whatever custody changes have followed. Vectors: `second_dispute.json`, and `custodian_cycle.json`, whose custodian rotated again and then equivocated.

Members and replicas follow the winner's chain from its binding acquire, and a wallet that asks for the ledger by id is served by the custodian from its `QuorumBegin` on. (Signet, 2026-12: no winner's implementation rotated, and seven ledgers stood frozen in their winners' custody, one for 13,000 blocks.)

**Where a yield is valid.** A `DisputeYield` is valid on a fork in the Disputed state (it entered and has not armed) and on one in the Armed state (any round, after any collateral upgrade), and on no other: a fork that never entered a dispute, one already Tombstoned, and one whose `DisputeAcquire` stands (back in the Normal state) MUST refuse it, and every member replaying a fork MUST accept and refuse exactly these. A yield ends the fork's round; a later round's arm (Phase 4) can follow it. (Signet, 2026-11-20: deposits-rust refused an un-armed yield and cl-deposits accepted a yield in every state, so a Rust member's un-armed expiry dispute of ledger 5effb9e8 could not stand down after the quorum was re-established, and it then absorbed that member's punitive dispute of the same ledger.) Vector: `dispute_yield_states.json` (every state, armed and un-armed: `accept` or `reject`).

**What a yield must say** (`yield-evidence-v9`, DEP-18; ruled 2026-11-23). Under `yield-evidence-v9`, judged under the ruleset in force at the dispute's fork point (the fork's own), a `DisputeYield` MUST carry exactly one **reason**, each a 32-byte hash (DEP-02 TLVs 367, 369, 371, 373), and every member replaying a fork MUST refuse a yield that carries none or more than one. A yield ends a round only because something ended it, and the reason names that thing so any judge can check it:

1. `lost_to`: the txid of **another participant's claim** that binds (§"An acquire binds once its claim confirms") for a round at or after the yielder's latest arm on the fork before the yield. The claim MUST be confirmed at or below the yield's signed `block_height` (the yielder had seen it bind when it signed). It MUST NOT be the yielder's own claim: a claim whose output 0 pays a `target_reserves` the yielder declared in this dispute, or whose input 1 spends a replacement collateral the yielder declared, is the yielder's and makes the yield invalid.
2. `reestablished`: the hash (`content_hash`) of the **re-establishing `QuorumBegin`**: an update on the operator's chain after the dispute's fork point (its sequence above the `last_valid_sequence` of the fork's latest `DisputeEnter`), on a fork whose `DisputeEnter` is for a lapsed quorum, with its spend of the vault confirmed (DEP-05 §When a `quorum_expired` dispute ends, the `strict-lottery-v8` rule, which this ruleset carries). This is the existing expiry-ends judgment, with the answer named. An un-armed disputant's mandatory yield is this case.
3. `excluded_by`: the txid of the **confiscation, or the re-arm recovery spend, that created a lottery the yielder armed for and is not in**: confirmed at or below the yield's `block_height`; the transaction that spends the dispute's vault (round 1) or a re-arm spend in the chain of re-arm spends leading back to it (round 1 + the spends followed), of a round at or after the yielder's latest arm; and the yielder's x-only key absent from the participant set the judge rebuilds for that lottery (DEP-03 §Eligibility snapshot, the arm manifests of DEP-03 §Arm manifests for a later round): it armed after the cut, was accused, or was otherwise excluded.
4. `superseded_by` (ruled 2026-11-24): the hash (`content_hash`) of the **yielder's own later `DisputeEnter` that supersedes the fork**. It is valid only on a fork that **never armed** (no `DisputeArmed` on it, so no pledge and no arm manifest names it), and only if the named update is a `DisputeEnter` signed by the same disputant, of the same ledger, on the ledger (its disputant's chain of that ledger holds it), and later: a punitive `DisputeEnter` (any reason other than `quorum_expired`) at a sequence not below the yielded fork's own `DisputeEnter`, or any `DisputeEnter` at a higher sequence. Anything else makes the yield invalid, so void. This is the stand-down of an un-armed dispute for a punitive one of the same ledger (§"Where a yield is valid", signet 5effb9e8): the expiry ground is not answered, but the dispute is replaced, and the replacement is what the yield names. A builder signs the superseding `DisputeEnter` first, so the yield can name its hash, and publishes the yield before it; a judge that has not yet seen the named `DisputeEnter` reaches no verdict yet.

There is no reason based on the chain tip or a timeout. A height proves nothing about who won, and a tip-based reason is exactly what lets a yield come early. A re-arm needs no yield (a later round's arm reopens the fork, Phase 4), and a draw the yielder has merely computed as lost is not yet a reason: the yielder waits until the winner's claim confirms and names it (`lost_to`). Until then its pledge stays live (DEP-03 §"When a pledge is live"). These four reasons are every way a round or a dispute ends for a yielder: someone else won it, its ground was answered, it was never in the lottery, or the yielder replaced the dispute itself. A case that seems to need a fifth reason means the model is wrong, not that the list is short.

*Judging.* A judge reads the named transaction or update as it reads an acquire's claim. It reaches **no verdict yet** while it cannot see the named transaction, or any transaction on the way back to the vault, or the named `QuorumBegin`, or while what it names is unconfirmed (a re-establishment's rotation spend, a claim, a confiscation). Any other answer is final. **A named claim later reorganised out** gets no verdict while it is unconfirmed, as an acquire's would, and is judged again when it confirms. If it confirms again above the yield's `block_height`, the yield was early and is invalid. A builder therefore signs only once the named transaction is confirmed (the depth an acquire needs to bind), and SHOULD wait some confirmations beyond that, so that a short reorganisation cannot re-mine it above the yield.

*An invalid yield is void.* A yield whose reason does not check is treated as absent: it ends no round, frees no pledge, and stands in for no loss. It is a defect of its author, but no proof type exists for it. A yield still pending (the transaction it names unconfirmed) is absent too until it is judged: in particular a yielder MUST NOT count its own pledge free while the claim or lottery its yield names is unconfirmed. Under every earlier ruleset a yield carries no reason, or one that is ignored, and is judged exactly as before (the reason TLVs are odd, so an implementation that does not know them skips them). Vector: `yield_evidence.json`, shared by deposits-rust and cl-deposits. Its cases cover each reason valid and each one broken (`lost_to` naming the yielder's own claim, a non-binding claim, a claim for an earlier round than the yielder's arm, `reestablished` at or below the fork point, `excluded_by` naming a lottery the yielder is in, `superseded_by` on a fork that armed, naming another disputant's or another ledger's `DisputeEnter`, one at a lower sequence, or one not on the ledger), plus a missing reason and two reasons under `yield-evidence-v9` (refused) and a missing reason under `strict-lottery-v8` (accepted).

*A yield binds only its author* (ruled 2026-11-24, "latest counts"). No other member's voters, accused set, lottery set, tier or re-arm rounds read a yield, no member cosigns one, and no member judges one before acting on the yielder's next entry: a later `DisputeEnter` of the yielder's **supersedes its earlier fork for the scope** (DEP-03 §"The dispute": the voters, the accused set and the arms are read through the disputant's latest `DisputeEnter`), whatever that fork's yield says, whether it is valid, invalid or pending, and whether the fork yielded at all. A member takes the new entry as soon as it holds it. **Superseding never ends a pledge** (DEP-03 §"When a pledge is live"): a pledge declared on the superseded fork stays held until its own valid yield, a binding claim for its round or a later one, or the fork's retirement as void, and a yield that is void when the new entry arrives frees that pledge only once its reason checks. So the scope is the yielder's latest word, and its coins answer for every arm it signed. A builder MUST judge its own yield before signing it (the four reasons above: `superseded_by` from the updates alone, the fork never armed and the named `DisputeEnter` held, the same disputant's on the same ledger, later, and chained onto the ledger at its fork point; `lost_to` and `excluded_by` against the chain, the named transaction confirmed at or below the yield's block height; `reestablished` an operator's `QuorumBegin` after the fork point whose rotation confirmed). It never signs or broadcasts a yield it judges invalid, and waits on one it judges pending. Vector: `enter_after_yield.txt` (its scope cases: every new entry taken; its pledge cases: a superseded armed fork keeps its pledge until its own valid yield or a binding claim), shared by deposits-rust and cl-deposits.

*Consequences.*
- **A yield cannot be early.** ref7's yield of c8b9b7b1 at seq 27 (below) would be invalid under this ruleset. It could have named no `lost_to`, since the only round-2 claim was its own, which had not happened yet. It could name no `reestablished` (a punitive dispute). And no `excluded_by` (ref7 was in round 2's lottery), nor `superseded_by` (its fork had armed).
- **A valid yield and a binding claim of the same round cannot coexist.** A valid `lost_to` means another claim spent the round's lottery outpoint, which can be spent once. A valid `reestablished` means the vault went to a rotation, so there is no lottery. A valid `excluded_by` means the yielder holds no claim leaf. A valid `superseded_by` means the fork never armed, so it has no lottery of its own to claim. So under `yield-evidence-v9` a yield followed by the yielder's binding claim of its round is only ever a void yield, and the acquire is judged as if the yield were absent. The rule below (the advantage rule) is therefore a rule for forks whose yield is under an earlier ruleset.

**A claim after the claimant's own yield: the claimant is custodian** (ruled 2026-11-23, "the advantage rule"). Whoever spends the funds is the de facto custodian. A `DisputeAcquire` on a fork after that fork's own `DisputeYield` is valid there when:

- it is the **fork author's own** (its `new_custodian` is the disputant whose `DisputeEnter` opened the fork); another participant's acquire on the yielder's fork is refused, as any update on a Tombstoned fork is;
- the fork **armed** before the yield (an un-armed fork never held a claim leaf); and
- it **binds** (§"An acquire binds once its claim confirms") for a round at or after the round of the fork's latest `DisputeArmed` before the yield: a round the acquirer armed, or a later one.

The fold takes such an acquire from the Tombstoned state, structurally, as it takes any acquire from the Armed state. Whether it moves custody is the binding judgment, plus the round bound, and every member reaches it from public state alone. An acquire that does not bind is treated as absent, as any non-binding acquire is: the claim was an unauthorised spend of the lottery output, not a custody move. So is one whose claim binds an earlier round than the arm the yield followed.

When it binds:

- **The claimant becomes custodian**, and the ledger records it. From then on it carries every custodian obligation, and any later misbehaviour is judged by the normal rules.
- **The yield's pledge release stands.** It is not undone retroactively: the pledge was free from the yield (DEP-03 §"When a pledge is live"). The claim still had to spend the DECLARED collateral as input 1 (DEP-03 §Claim transaction), and a claim that did not is a `WinnerCollateralDeviation`, judged as for any winner.
- **The contradiction is not a fault.** The yield followed by the claim draws no proof: no proof type covers it, and the funds went where the lottery put them.

Implementations SHOULD still never produce this. Both refuse to broadcast a claim on a fork that has yielded the claim's round (the acquire's slot is decided before the claim is broadcast), and the rule exists so that custody already orphaned this way has a custodian of record.

*Why.* The soccer philosophy, the advantage rule: a referee does not stop play to punish a foul when stopping it would hurt the side that was fouled. Refusing the acquire punishes no one who can be punished. The claimant still holds the coins, as the script put them in its address, while the depositors' ledger loses its custodian of record: its balances have no operator to co-sign and no vault to confiscate again, since the lottery output is spent. Accepting it puts the funds and the obligations in one place. *(Regtest rearm-rust, 2026-11-21, ledger c8b9b7b1, deposits-rust ref7 = `02c1e295f385acd7`. ref7 armed round 2 only, at seq 26. A since-fixed bug judged that arm against round 1's lottery and yielded at seq 27. ref7 then won round 2 and its claim `aec5e398…` confirmed. The fold refused any acquire after the yield, so the coins sat in ref7's claim output with no custodian recorded anywhere. Fixture: deposits-rust `deposits-node/tests/vectors/ref7_rearm_yielded_fork.jsonl`.)* Vector: `claim_after_yield.json` (shared by deposits-rust and cl-deposits).

*Abuse cases.*
- **Yield to free the pledge, then claim anyway.** The yield frees the pledge, but the claim must still spend the declared collateral as input 1 (DEP-03 §Claim transaction; anything else is a `WinnerCollateralDeviation`, punitive and contagious). If the yielder re-pledged that coin elsewhere and another claim spent it, or spent it any other way, the conforming claim cannot be built. Its choices are then no claim (the output stays unspent and the round re-arms, Phase 4 *Unclaimed with revealers*) or a deviating claim (custody moves, and it is proven against as any deviating winner is). If the coin is unspent, the claim spends it and the claimant posts the collateral it declared, so the yield bought it nothing. Re-pledging the freed coin while still able to win is a gamble against its own claim, not against anyone else's funds: the other dispute's claim is the one that fails, exactly as for a coin pledged twice (DEP-03).
- **A yield used to dodge the loser's obligations.** A loser owes nothing to the lottery but its reveal (an armer that withholds can only lose, §Influence and bias). The yield releases no obligation a winner has. The claimant becomes custodian and carries every custodian obligation; the yield excuses none of them. Under `yield-evidence-v9` a yield without a reason that checks is void, so it cannot even release the pledge early.
- **Two claimants.** One lottery outpoint can be spent once, so at most one claim of a round binds. Every acquire that names another transaction is non-binding and absent. A yielder's acquire and another participant's acquire cannot both bind the same round. If they name different rounds, the later round's binding claim is the custody: an earlier round's output was spent into the re-arm and could not have been claimed too.
- **Only binding claims qualify.** A non-binding claim after a yield (unconfirmed, a different dispute's lottery, a re-arm spend, an earlier round) moves nothing. A spend of the lottery output that is not a valid claim is the unauthorised spend it would be without the yield.

**An acquire binds once its claim confirms** (`strict-lottery-v8`, DEP-18; ruled 2026-11-10). A
`DisputeAcquire` is a statement about the chain: its `claim_txid` spent the lottery output. A
`DisputeAcquire` MUST be treated as binding only if its `claim_txid` is a confirmed transaction AND
that transaction's input 0 spends the dispute's current lottery outpoint: output 0 of the
confiscation that spent the dispute's vault (any rung of the governing `QuorumBegin`'s fee ladder,
DEP-03), or, after a re-arm, output 0 of the latest recovery spend in the chain of re-arm spends
that leads back to that confiscation. Confirmation alone is not enough. Two disputes can lock
lotteries at the same script and value (the script commits only to the participants' keys and
hashes), so a confirmed claim of one dispute's lottery says nothing about another's, and any
confirmed transaction at all could be named. (Regtest rearm-rust 1120-090836: a606a4ca's acquire
named 21910507, a confirmed claim of 70b0abb3's round-2 output `46a66b12…:0`, while a606a4ca's own
round-2 output `1d89bd45…:0` stayed unspent; every node read a606a4ca's custody as moved.) A judge
finds this from the chain alone, walking back from the claim: the claim is not itself re-arm shaped
(one input, one output, the input's nSequence a recovery tier's CSV, 144, 1008, 4032 or 8064, since
such a transaction moved an older round's output on and claims nothing); its input 0 spends output
0 of a transaction that either spends the vault, or is a confirmed re-arm spend whose input is in
turn followed (at most 8 rounds). On a consistent chain this is the same answer as walking forward
from the confiscation through each round. A judge that cannot see a transaction on the way, or
sees the claim unconfirmed, reaches no verdict yet and asks again; any other answer is final.
The claim MUST also be the acquire author's own: the claim's input-0 witness names its claimant, the
sole participant's key or, by the revealed leaf and the preimages beside it, the key the draw
selects, and the acquire binds only if its author and its `new_custodian` are both that key; a spend
through no claim leaf has no claimant, and no declared `target_reserves` or collateral counts, since
a loser's later arm can copy the winner's (vector `acquire_author.json`).
**A non-binding acquire is treated as absent**: it moves no custody, freezes no co-signing as
"custody moved", is not adopted as the ledger's chain, does not end the lottery, and is not by
itself evidence against its author (an acquire whose claim confirmed for some other dispute is
false, but a judge has no proof type for it; the fork is simply not the winner's). Vector
`acquire_binding.json` (shared by deposits-rust and cl-deposits, including the 1120-090836 case
judged for both disputes). Until a binding claim exists, the acquire moves nothing: no member reads custody as moved
(DEP-05 §Deposed operator), no loser yields to it, and the lottery is still live, so its reveals,
claims and re-arm rounds go on as if the acquire were absent. Once another participant's acquire binds for the
round an armer armed in (or a later one), the lottery is over for that armer: it SHOULD append its
`DisputeYield` as the loser, once, and its pledge is free whether or not it does (DEP-03 §"When a
pledge is live"). A member that reads only "an unspent output pays our set" never sees this case,
since the claim spent the output. A winner appends its acquire after
broadcasting, as above, and others judge it when the claim confirms. One whose claim never
confirms (a restart, a double spend by a later claim or a re-arm) binds nothing, however long it
stays on the fork. Literal means confirmed, as for every spend a member judges: a transaction in the
mempool can still be replaced. (Signet soak, 2026-11-07: cld7's fork of
751e6951 carried a `DisputeAcquire` for a claim that never reached the chain, and its fellows read
it as the dispute's end.)

Whoever builds, signs or judges a confiscation reads the ledger with custody settled by this rule first (2026-12-17). An
acquire that does not bind, its author's `QuorumBegin` past it and the disputes forking off them are no part of that
reading: otherwise one member of the quorum could sign an acquire of a claim that never existed and no other member would
find an arm to confiscate by.

**Nobody revealed** (R empty at the deadline): no claim leaf is satisfiable. The recovery quorum
spends the lottery output through the CSV-144 recovery leaf (or a later tier if fewer sign) into
a **new lottery output for a fresh arm round** over the same ledger: a new `DisputeArmed` round
under the DEP-03 eligibility rule and its re-arm bound, after which the same claim rules apply.
Honest voters MUST NOT sign a recovery spend that pays the accused operator, or that pays any
destination other than the re-arm round's lottery output; such a spend is an unauthorised spend
of disputed funds. *(Implementation status, 2026-11-14: cl-deposits orchestrates the round (arming, the voters'
`lottery_rearm_sign`, the spend, reveal and claim). deposits-rust folds round-tagged arms (TLV 366,
vectors `dispute_rearm.json` and `dispute_armed_round.json`) and, as a recovery voter, answers
`lottery_rearm_sign`: it follows the lottery from the confiscation through each re-arm spend,
rebuilds the next round's lottery and the spend, and signs only a byte-identical one through an
open tier. It also arms a later round, proposes its spend, reveals and claims in it, unless
`DEPOSITS_REARM_DRIVE=0` (2026-12-17). Each implementation signs the other's spend and the one drawn
makes the same claim in either: vectors `rearm_request.json` and `rearm_request_cl.json`.)*

**The re-arm round, deterministically (draft, 2026-11-05).** Every honest voter must rebuild the
same recovery spend byte for byte, so the round is fixed by public state alone:

1. *When.* Let `L` be the unspent lottery output, confirmed at height `h_L` (the confiscation's
   block for round 1, the previous recovery spend's for a later round), and `h_D = h_L + 72` its
   reveal deadline. The round opens at `h_D` iff no participant's valid reveal (hashing to its
   commitment) is on the relay or in a claim witness. A voter that cannot read the relay reaches no
   verdict, as for a lapse (§Spend challenge).
2. *Its arms.* The `DisputeArmed` updates on the current dispute's forks (DEP-03 §"The dispute": a fork whose latest `DisputeEnter` is below Q takes no part, and its holder MUST NOT arm a round on it) that carry `rearm_round = r` (TLV
   366, DEP-02; round 1's arms carry none) and whose signed `block_height` lies in
   `(h_D, h_D + dispute_arm_blocks]`, each armer's latest one there, counted against the same
   four-arm bound as round 1 (DEP-03 §Eligibility snapshot), which spans every round: precisely,
   the latest by sequence of the armer's first four arms in the current dispute (every round, every
   height) that is of round r and signed inside the window; an arm outside the window or of another
   round counts against the bound but never displaces one inside it (vectors
   `rearm_window_arms.json`, `rearm_round_agree.json`). An armer that
   arms in a round MUST commit a fresh preimage (Phase 2: fresh per dispute and per round); the eligibility snapshot, its `E`, the pledge floor,
   grounded arms and the accused exclusion (DEP-03 §The accused never win) apply to these arms
   exactly as to round 1's.

   *The fold (provisional, review; vector `dispute_rearm.json`).* A `DisputeArmed` whose
   `rearm_round` is above the fork's last arm's round starts that round: it is valid on a fork that
   is disputed, armed or yielded, with a new `commitment_hash`, since a `DisputeYield` ends a round,
   not the dispute. A `DisputeArmed` for a lower round than the fork's last is non-conforming. Within
   a round the DEP-03 re-arm rule holds unchanged: the commitment repeats, and a yielded fork takes no
   further arm of that round. A fork whose `DisputeAcquire` stands takes none. Under
   `strict-lottery-v8` (`acquire-on-confirm`, ruled 2026-11-10) a `DisputeAcquire` binds only once its
   claim confirms. A confirmed claim spent the lottery output, so no later round could exist. A fork
   that armed and then published a `DisputeAcquire` therefore takes a later round's arm: the fold
   treats it as yielded. The acquire's claim never landed, or there would be no round to arm. Under
   earlier rulesets the acquire closes the fork as before. (Signet soak, 2026-11-11: cld7's
   unconfirmed acquire on 751e6951 kept round 2 from ever arming.)
3. *Its lottery.* `L'` is built as round 1's lottery is, over the round's cut, with the same recovery
   voters and threshold. If the cut is empty, the round's window reopens once as in DEP-03
   §"No participant".

   *Recurring windows (strict-lottery-v8, ruled 2026-11-07).* While `L` is unspent, a round's arm
   windows recur. With `o` the round's opening height (`h_D` above), `w` its `dispute_arm_blocks`,
   and the period `k = 144·⌈(2w + 1)/144⌉` (the least multiple of 144 above `2w`; 144 for any
   `w ≤ 71`), window `j` is:

   - `j = 0`: `(o, o + w]` (the scheduled window);
   - `j = 1`: `(o + w, o + 2w]` (its one reopening);
   - `j ≥ 2`: `(o + (j − 1)·k, o + (j − 1)·k + w]`.

   The round's window is the first `j`, in order, whose cut (step 2, evaluated over that window
   alone) is non-empty. The recovery spend is due once that window has closed. Arms signed between
   windows belong to none, but still count against the four-arm bound, which spans every window and
   every round. Every voter derives `o`, `w`, `k` and each window's cut from public state (the
   lottery output's block, the relay's reveals and arms, and chain state at each window's close), so
   all of them agree on `j` without coordinating.

   *Why this `k`.* The first recurring window opens at `o + k ≥ h_L + 72 + 144`. That is after the
   reveal deadline (`h_L + 72`) and after the CSV-144 recovery leaf opens (`h_L + 144`, the claim
   window for revealers in the unclaimed case below). So a recurring window never runs while a reveal
   is pending, and the spend can follow its close at once. `k > 2w` keeps every recurring window
   clear of the scheduled window and its reopening, and of the next recurring window. A multiple of
   144 keeps windows on the CSV-144 cadence.

   A lottery is therefore never stranded for want of a window: it stays unspent only while no armer
   has an arm left within the bound, which is the residual risk of a dispute every member abandons.
   That risk ends at the vault's post-expiry tiers (DEP-05 §Lifecycle). A lottery that stranded
   before this rule was deployed re-arms at its next recurring window.
   Vector: `rearm_windows.json`.
4. *The spend.* Version 2, nLockTime 0, one input (`L` through the recovery leaf of tier t, with
   nSequence that tier's CSV: 144, 1008, 4032 or 8064), one output (`L'`'s scriptPubKey) worth `L`'s
   value less the fee. No anchor and no change. The proposer names t, the lowest tier whose CSV has
   elapsed at its height; voters sign only this transaction, rebuilt from their own view.
   *Fee:* the reference feerate of the confiscated vault's governing `QuorumBegin` (as the
   confiscation's, DEP-03 §Confiscation fee; 2 sat/vB when none is recorded) times the vsize
   ⌈(4·94 + W)/4⌉, where W counts the witness exactly as signed by the tier's threshold `th` of `r`
   voters: 2 (marker, flag) + 1 (item count) + the signature items (`th` = 1: one 65-byte item;
   otherwise `r` items, `th` of them 65 bytes and the rest the 1-byte empty push) + the leaf and the
   control block, each with its compact-size length prefix. 94 is the transaction's non-witness size
   with one P2TR output. Vector: `rearm_spend.txt`.
5. *Then* reveals and the claim run against `L'` as in Phase 3 and above, with `h_L` the recovery
   spend's block. Under `strict-lottery-v8`, `L'` is the output the confirmed spend pays. Its set is
   the one named by a valid published arm manifest for round r whose lottery pays that output (DEP-03
   §Arm manifests). The window cut is not re-derived, so an arm backdated into the window after the
   spend cannot change the round that follows. Every voter of the spend publishes its manifest. A round whose participants again all withhold opens the next round the same way.

The armer share slices follow `L` into `L'` (§Sweep recipients).

*Unclaimed with revealers (provisional, review).* A lottery whose revealers R are non-empty but
whose output is still unspent when the CSV-144 recovery leaf becomes spendable (`h_L + 144`) also
opens a re-arm round, by the steps above with `h_D` replaced by `h_L + 144`. Otherwise a winner that
never claims, or that yielded by mistake (soak, 2026-11-04: ledger 30ea46ac's sole participant
yielded its own custody), strands the ledger with its depositors' balances. Recorded for review in
cl-deposits `docs/REVIEW.md`.

Vector: `rearm_spend.txt` (the recovery spend's bytes and fee).

**Influence and bias.**
- *Last revealer:* a participant can still choose between revealing (draw over R) and withholding
  (draw over R without it), one bit of influence per withholder; it can never steer the draw to
  itself by withholding. A withholder that privately shares its preimage with a partner gives the
  partner the same one bit (the full-set leaf, or the attested R), not a choice of subsets: the
  voter attestation pins R.
- *Late reveals:* a reveal published after voters attested R also enables the full-set leaf, so the
  R winner and the full-set winner may race; the R winner should broadcast as soon as it has the
  attestations.
- *Modulo bias:* a uniform contribution over 1..60 is exactly uniform mod m for every m ∈ 1..6
  (60 = lcm(1..6)). For m = 7, residues 1–4 occur with probability 9/60 and 5, 6, 0 with 8/60, so a
  participant's chance is between 13.3% and 15.0% rather than 14.3%. A wider range would need
  preimages beyond the 80-byte standard stack item.

#### Pre-release policy cap

`MAX_LOTTERY_PARTICIPANTS = 7`, matching `VALID_QUORUM_SIZES = {3, 5, 7}` and
`MAX_QUORUM_SIZE_POLICY = 7` (`Q` excludes the operator, who cannot dispute its own ledger, so
participants ≤ Q). The subset tree has `2^k − 1` claim leaves, which bounds k: raising the cap
needs a different claim construction, not a constant change.

#### Respectful vs Punitive

**Respectful** (unavailability without proven fraud, `QuorumExpired`):
- Only the amount covering the ledger's obligations goes to the winner
- Change (including collateral) is returned to the original operator's pubkey
- Past `quorum_expiry`, this path races against the operator's own
  re-establishment under the same lifecycle tiers — see §Race below
  and DEP-05 §Lifecycle. The recovery-quorum cosignature threshold
  for the confiscation TX cascades through the same tiers, so a
  minority of cosigners can drive a respectful confiscation at
  Tier 1, a single cosigner at Tier 2.

**Punitive** (proven non-conformance):
- The amount covering the ledger's obligations goes to the lottery output (the winner inherits those obligations against that backing)
- The remainder (excess reserves + full collateral), less the fee and any obligation splice-outs, goes to the same lottery output, which the single winner claims (DEP-03 §Punitive custody). Arming is the gate to being a participant, revealing is the gate to staying one (see §"Arm-and-reveal forfeiture" below), and a key the dispute's grounds convict is never a participant (DEP-03 §The accused never win).
- If the operator runs multiple ledgers, proof of non-conformance on one ledger can be presented to the other ledgers' quorums, triggering slashing there as well
- Punitive disputes operate at strict majority in Tier 0. Past
  `quorum_expiry`, a valid punitive proof MAY be executed by whichever
  subset the current tier admits (minority at Tier 1, single member at
  Tier 2) using the punitive transaction shape. The proof is verifiable
  by anyone, so a smaller signer set does not weaken it; what the tiers
  gate is authority to spend, not the classification. A tier-path
  spend with punitive shape and no valid proof is itself an
  unauthorised vault spend (list item 7, wire type 10). Without this, a majority
  that is complicit or absent converts every punitive outcome into a
  respectful one by waiting.

##### Arm-and-reveal forfeiture

Each armer's slashing-share output is a P2TR with two tapscript leaves:

- **Reveal-claim** (`OP_HASH160 <commitment_hash> OP_EQUALVERIFY <armer_xonly> OP_CHECKSIG`): the armer spends by revealing the same preimage they committed to in their `DisputeArmed` plus a Schnorr signature. Spending this leaf publishes the preimage on-chain — if the armer somehow missed the Nostr reveal window, the on-chain spend doubles as a reveal that other observers can use.

- **Sweep** (`<ARMER_SHARE_SWEEP_CSV_BLOCKS> OP_CSV OP_DROP` + recovery-voter threshold CHECKSIGADD pattern): after `ARMER_SHARE_SWEEP_CSV_BLOCKS = 144` blocks (~1 day, matching the lottery's recovery long-tail floor), the recovery quorum (= quorum minus original operator) can sweep the slice as forfeited.

The internal key is the standard NUMS point so the key path is unspendable. The recovery_voters set for the sweep leaf matches the main lottery's recovery_voters — same set, same threshold — so the two outputs' sweep semantics are in lockstep. An armer remains in the recovery set that can sweep their own slice, but the threshold requires cooperation from other cosigners, which a non-revealing armer is unlikely to get.

The "abort option" — armer arms (so the dispute proceeds and the confiscation TX names them in the per-armer outputs), then withholds their reveal — now carries a real cost: their slice falls to the sweep after the CSV expires. See `tapscript_reserves::build_armer_share_output` for the implementation and the `armer_*` tests in `lottery_script_execution.rs` for the witness paths.

##### Sweep recipients: pro-rata to revealers

The sweep leaf permits the recovery quorum to spend the slice; the leaf does NOT constrain where the funds go (tapscript has no general output-commitment opcode). The protocol-defined contract for honest sweepers is:

> **The sweep TX MUST pay the slice (less fee) pro-rata to the set of revealers, split into one P2TR output per revealer keyed by `armer.pubkey`.**

A *revealer* is an armer whose preimage appears in the lottery output's claim TX witness OR in a published `CustodyLotteryReveal` event before the sweep TX is constructed. Equivalently: an armer whose preimage appears in the full-set or a revealer-subset claim, or who signed a Kind 9106 reveal that the sweepers can verify against the on-chain `commitment_hash`. The set of revealers is derivable from public evidence (chain + relay) at sweep time; sweepers are expected to compute it deterministically and agree on the resulting recipient list before cosigning the sweep TX.

##### Sweep orchestration

The reference flow is `deposits-node recovery forfeit-sweep <ledger_id>`: the initiating recovery-quorum member rebuilds the armer set and recovery voters from the ledger's public history, locates the lottery claim TX on-chain, extracts the revealer set from its witness, identifies the share outputs that are both unspent and past `ARMER_SHARE_SWEEP_CSV_BLOCKS`, constructs the deterministic sweep TX per forfeited share, signs, and collects the remaining threshold cosignatures via a `forfeit_sweep_sign` peer request (DEP-04 §"Request Actions").

The cosigner's defense is determinism: before signing, each cosigner independently recomputes the expected sweep TX byte-for-byte from the request's claimed revealer set and fee, rebuilds the share output from its own local view of the armers, and recomputes the sighash. A sweep request that pays anyone other than the revealers — or mis-states the revealer set — cannot reproduce the bytes and is refused. Where the cosigner has independently observed the claim TX, it also cross-checks the claimed revealers against that witness directly.

Math for a single sweep:
```
slice_value = <per-armer share from the confiscation TX>
fee         = <sweep TX fee estimate>
per_revealer = (slice_value - fee) / N_revealers
dust         = (slice_value - fee) - (per_revealer * N_revealers)   // absorbed as additional fee
```
Order recipients by sorted `armer.pubkey` so the constructed TX is deterministic and reproducible by every honest signer.

Edge case — `N_revealers == 0`: no one revealed at all, so the lottery output itself goes to the
re-arm round (Phase 4). The share slices follow it: sweepers MUST pay them into the re-arm round's
lottery output, never to the accused operator. Until that round exists the slices stay unswept.

Honest-sweeper enforcement: a sweep TX whose outputs deviate from this pro-rata-to-revealers contract is publicly observable. Sweepers who construct a deviating TX are themselves cosigners of the same ledger, and the deviation is a form of provable misbehavior. A `MaliciousSweep` fraud-proof type may be added later; for now the contract is enforced by recovery-quorum honesty and the social/reputational cost of public deviation. This is no stronger an honesty assumption than the recovery-quorum already requires for the lottery's own recovery long-tail.

### Confiscation obligations (DEP-20 §8.3)

A confiscated receiver may owe migrated deposits it never credited. They are settled from the
vault, not left to the winner's goodwill.

- **Recording.** Before arming, a disputing member MAY append `ObligationRecord` (op 106) to its
  fork, in one of two forms. *Migration:* `source_notice_update` (346) and `source_qb_update`
  (348), a source's signed `DormancyNotice` carrying an accept of the disputed ledger and the source
  `QuorumBegin` that consumed it (`consumed_notice`); the fork's fold requires both operator-signed
  by one operator on one ledger, the `QuorumBegin` later and naming the notice, the accept on this
  ledger. *Payment:* `uncredited_proof` (356), an `UncreditedOnchainPayment` proof with offer
  evidence (JSON, as broadcast) against this ledger; the fold requires its `descriptor` to hash to
  its `deposit_id` and its offer's signatures valid (DEP-10), the cosignature by a member of the ledger's quorum at the fork
  point: the quorum the `DisputeEnter` forked from, whatever a fork's own state
  keeps of it. The fold reads a record whose offer carries no `operator_signature`, its cosignature valid over the
  earlier digest (§The offer), since forks recorded before December 2026 hold some; it adds nothing below unless it is
  a recorded offer.
  *Before the arm, not after it.* What is not on a fork below its arm is not owed by the confiscation. A member
  therefore reads the Kind 9101 broadcasts under the ledger's tag to their end before it arms, and records each
  payment they prove. A read that failed, was cut short, or left a proof that its chain cannot judge yet is not
  "no proofs": the member does not arm on it, and reads again. A silent relay or a crowd of proofs MUST NOT keep it
  from arming, though: once no more than a third of the arm window (DEP-03) is left, rounded down but at least 2
  blocks and at most 6, it arms with what it has, and its operator is told. This is a member's conduct; no judge
  looks at it. (Found 2026-12-17: both implementations took an unanswered read for an empty one and armed at once.)
  *The same holds for the source of a migration.* What a migration credited is recorded from the source's ledger,
  which the accused picked when it accepted, and which is as long as the accused likes. A member that has not yet read
  it to its end does not arm without it before that last third, and MUST NOT let the reading hold up its other duties.
- **Dangling set.** Over the participants of the eligibility cut, the distinct source
  `QuorumBegin`s (by `new_outpoint_txid`, `migration_vout`) recorded on their forks below their
  `DisputeArmed` that show a migration which paid the accept outstanding at the fork point (§The
  migration), whose `exit_address` is the disputed vault's own script, whose rotation output is
  confirmed by the snapshot E and unspent through E, and
  which the ledger's history up to the fork point does not resolve with a `MigrationCredit`. Every
  entry of each is owed. Likewise every distinct payment (`txid`, `vout`) of a recorded
  `uncredited_proof` that verifies against the ledger's history (§The offer, §The cosigner, §The payment), with
  no `OnchainCredit` of it up to the fork point either, is owed to its `deposit_id`: the output's
  value on the chain × 1000 msat under the evidence's `descriptor`. It is owed whether or not the
  ledger ever accepted a migration. A record is one member's word, and
  one that fails adds nothing: it is passed over, and the confiscation is built, signed and judged as
  without it (a chain view that does not answer is *not yet*, not a failure: no confiscation is built
  or signed on it). Of several records of one rotation output the first that shows the migration
  counts, participants in the order of the eligibility cut. A payment sits at the operator's offer address, not the vault, so
  it is not swept: its splice-out is paid from the vault.
- **Swept inputs.** The confiscation spends, after the vault and in ascending (txid, vout), the
  migration outputs of the dangling set and any outpoint a `MigrationCredit` recorded and no
  `QuorumBegin` spliced (up to the fork point), of those only what pays the disputed vault's own script
  (its `reserves_id` at the fork point): an input of any other script would leave a spend nobody can
  sign. They pay it (the receiver may
  not rotate while an accept is outstanding), so they are spent through the confiscation's tier.
- **Splice-outs.** After the lottery output (and the respectful change), ascending by deposit id,
  then by value, each owed entry whose descriptor is `pk(K)` and whose `floor(amount_msats / 1000) − feerate ×
  (9 + 34)` is at least 330 is paid that to the key-path P2TR of K (as a dormancy spin-out). Every
  other owed entry is **residue**.
- **Residue.** `DisputeAcquire` records `confiscation_txid` (352). The new operator credits each
  residue entry: a migration's with `MigrationCredit` carrying `confiscation_tx` (350) — for an
  accept made before the `DisputeAcquire` the fold credits only the migrated entries no output of
  that transaction paid (by script and value; DEP-20 §8.3 *After a custody change*) — and a payment's with an ordinary `OnchainCredit` naming its `txid`, `vout`
  (opening the deposit with its descriptor first if it is not open).
  It does so after its first `QuorumBegin` since the acquire, cosigned by the quorum that begins
  (§Phase 4 "The acquirer's rotation"), each entry whole. A record is a member's claim, not a
  verdict: before crediting, the new operator verifies a payment as above, and that a migration's
  output was swept by the confiscation or is confirmed on its chain. It credits neither on a record
  alone. A chain view that could not be read has said nothing: what it was asked about is *not
  yet* decided, never *not owed*, for a migration as for a payment, and the step is taken again.
  Only an answer that the output does not exist, or is not confirmed, leaves a migration
  uncredited.
  - *Due.* At the later of the acquire's block height plus the ledger's governing
    `service_response_blocks`, and that `QuorumBegin`'s block height plus half of that, rounded up.
    A quorum that took most of the time to form so never convicts a winner that rotated in time,
    and one that never rotates owes its rotation, not yet the residue: no proof 11 stands against it.
  - *What it MUST credit.* A migration the confiscation swept, and a payment **on record** before
    the acquire: named by an `ObligationRecord` on the new operator's own chain since the
    `QuorumBegin` whose vault was confiscated, or beneath an arm that the lottery it claimed drew
    among (ruled 2026-12-16). The claim fixes those arms: they are the keys and commitments its
    revealed leaf names (DEP-03), whether the full set's or a subset's. A sole participant's leaf
    names none, so there only the new operator's own chain counts. A record is *beneath* an arm when
    `previous_hash` leads from that `DisputeArmed`, by the same key and with that commitment, back to
    the record and on to a `DisputeEnter` that forks off from that `QuorumBegin` on and before the
    acquire, each update signed by the key, a member of the quorum that `QuorumBegin` seated. An arm
    whose chain breaks off before such an entry has nothing beneath it. Where a key signed several
    arms with that commitment, a record counts only if it is beneath each of them: the chain cannot say
    which was drawn, only the key's owner can bring that about, and a second fork signed later so adds
    nothing. A verifier looks for them on the relays too, and while its chain does not show the claim it
    has no verdict (§Judging a proof). Any other fork's record shows nothing the winner had cause to
    read; anyone may date one back. The record is the proof itself: proof 11's
    `uncredited_proof` MUST be one on record byte for byte. Another record of the same payment, under an
    offer nobody signed or with another amount, showed the winner nothing it owed, and whoever recorded it could
    keep the true proof back until the residue was due. Arming members record what is owed (above), so this is what the
    winner could know of.
  - *Beneath the other arms.* The records beneath the arms its claim names bind the new operator: it MUST
    credit those. An arm that did not reveal is not named by a subset's leaf, nor any other arm by a sole
    participant's, and the chain then shows no judge that the winner owes what is beneath it. The new
    operator SHOULD credit that too, of every arm of that lottery it holds: whoever made such a payment did
    nothing wrong. Left, it convicts nobody.
  - *Proven later.* A payment on no such record and that is proven to the new operator all the
    same, before its rotation or after, SHOULD be credited while its reserves have room. Left, it
    convicts nobody.
  - *Room.* Until the residue is credited the new operator keeps room for it: it promises that room
    to nobody (DEP-10 §Obligation Limits), and appends no `DormancyAccept`. An operator that credits a payment
    past its room in part (DEP-10 §Obligation Limits) MUST NOT do so with residue: a payment older than its
    custody is credited as residue, whole, or not yet. While its chain view cannot say how much is owed, it
    promises nothing new: for a record nobody can read, until the residue is due.
  - Vector: `winner_residue.json` (`due`: the acquire's and the `QuorumBegin`'s heights, the terms,
    and the block the residue is due at, null while there is no `QuorumBegin`).

  Vector: `offer_confiscation.json` (the whole confiscation).
- **`UnhonouredObligation` (11).** Against the new operator, on its ledger:

      evidence_bytes = ascii_hex(source_notice_update) || ascii_hex(source_qb_update) || uncredited_proof || ascii_hex(acquire_update) || ascii_hex(confiscation_tx) || ascii_hex(proof_update)

  with either the two source updates (a migration; `uncredited_proof` empty) or `uncredited_proof`
  (a payment, its JSON text; the source updates empty).

  A verifier requires: `acquire_update` in the accused's history, a `DisputeAcquire` naming the
  accused as `new_custodian` and `confiscation_txid` the txid of `confiscation_tx`, whose input 0
  spends the ledger's vault; the source evidence valid as for `MigrationCredit`, migrating to the
  ledger's operator before the acquire and showing a migration that paid its accept (§The migration),
  its output spent by an input of `confiscation_tx` (that is
  what put it in the dangling set, and what shows there was a migration), unresolved by a
  `MigrationCredit` before it — or the
  `uncredited_proof` valid against the ledger's history before the acquire; at least one residue
  entry (unpaid by `confiscation_tx`); `proof_update` the accused's, in its history, after the
  accused's first `QuorumBegin` since the acquire, its signed `block_height` at or past the block
  the residue is due at; no credit after the acquire at or before `proof_update` (a
  `MigrationCredit` for that migration, or an `OnchainCredit` naming the payment, of its whole
  value: the new reserves were held to it, so a credit of less, which answers the evidence of
  §The payment against an operator paid past its room, does not answer this); and a payment on
  record as above. A payment on no record the verifier holds is no verdict yet, not a rejection:
  the fork that carries it may still arrive, and a verifier SHOULD read the relays for the forks of
  that dispute before it says so. The proof needs no embedding. It is judged by the members of the
  ledger's quorum in effect, as any other fraud of its operator: the one the new operator's
  `QuorumBegin` seated, or a later one. (None is due before that `QuorumBegin`, so the quorum the
  dispute ended never has one to judge.)
  Vector: `unhonoured_obligation.txt`, whose `json` lines are proof 11 as broadcast.

### Race: Re-establishment vs Confiscation

Past `quorum_expiry`, two paths compete for the same on-chain
reserves UTXO at every lifecycle tier (see DEP-05 §Lifecycle for the
full schedule):

- **Re-establishment** — the operator initiates a fresh `QuorumBegin`
  with whatever cosigners they can still reach, spending the reserves
  UTXO into a new vault. The off-chain cosignature threshold and the
  on-chain script-path threshold both come from the current tier.
- **Confiscation** — a sufficient quorum-member subset files a
  `QuorumExpired` dispute (respectful only — see §"Respectful vs
  Punitive" above), arms, and cosigns a confiscation TX. Same
  tier-keyed threshold on both layers.

Because both paths consume the same on-chain UTXO, the tiebreaker is
which spending transaction confirms on-chain first. The losing path's
TX, if broadcast at all, becomes a double-spend and is dropped from
mempools. Off-chain ledger state follows: the prevailing TX is either
the `new_outpoint` of a fresh `QuorumBegin` (re-establishment won) or
the input of a confiscation lottery output (confiscation won).
Wallets verifying ledger continuity reconcile against whichever
appears on-chain.

**Confirmed decides; pledges lapse with the loser** (ruled 2026-11-14). The race is judged on
*confirmed* spends only, as every spend a member judges is: a confiscation in the mempool does not
make a re-establishment invalid, and a rotation in the mempool does not end a dispute.

- *Re-establishment confirmed first.* Its `QuorumBegin` (after the dispute's fork point) ends every
  `quorum_expired` dispute on the ledger (DEP-05 §When a `quorum_expired` dispute ends; under
  `strict-lottery-v8` only once its spend confirms, so a recorded but unspent one leaves the race
  open). Each
  disputant MUST yield, armed or not (§"Where a yield is valid"), and every pledge and arm made for the dispute lapses: no
  confiscation, no lottery, no claim, and no loss to the pledger, whose replacement collateral is
  free again. A confiscation transaction for it, if any was signed, double-spends a spent vault and
  never confirms.
- *Confiscation confirmed first.* The vault is gone, so no rotation of it can be spent, and a member
  MUST NOT cosign a `QuorumBegin` that names it as its predecessor. The dispute runs on through its
  lottery (§Phase 4).

Members are never obliged to take part in a re-establishment (DEP-05 §A rotation past expiry is
allowed, never owed), so a re-establishment that gathers too few consents or cosignatures is simply
not formed, and the confiscation path stays open. Vector: `post_expiry_rotation.json`.

The cascade is not "first to act in a tier wins"; it is "first tier
opens, both options simultaneously become valid." At Tier 1
(`quorum_expiry + 720`), the operator and a minority of cosigners can
re-establish, AND a minority of cosigners can confiscate — the
on-chain UTXO contention resolves the race. The operator's incentive
to win is preserving reputation and other ledger commitments; the
cosigners' incentive to win is the slashing reward (punitive) or the
operator-fee takeover (respectful).

Tier 3 has no confiscation pair — only the operator can sign Tier 3
on-chain, so only re-establishment is available there. By the time
the chain tip reaches `quorum_expiry + 8064`, every cosigner-driven
path has been available for ~8 weeks; the choice is the operator's
reputation against the unconditional Tier-3 spend.

### Recovery

Wallets continue addressing the same ledger by its `ledger_id`, accepting only replies co-signed by the quorum. When co-signatures stop or fail verification, the wallet should:

1. Query the network for dispute events (Kind 9103) on the ledger
2. Replay ledger updates to identify the last valid sequence
3. Look for `DisputeAcquire` events to identify the new operator and the `claim_txid`
4. Wait for the lottery output's claim transaction to confirm on-chain and verify that the `DisputeAcquire`'s `claim_txid` matches a confirmed transaction that spends the dispute's current lottery outpoint (§Phase 4, "An acquire binds once its claim confirms"; see DEP-03). A claim that spends any other outpoint, even one at the same address, does not move custody
5. Verify the new operator's quorum and begin accepting their co-signed updates

Wallets must not accept post-dispute updates until the on-chain claim transaction is confirmed. The claim transaction's witness satisfies the lottery script's `(sum mod N)`-th-disputant rule, so Bitcoin itself proves the new custodian is the script-selected winner. This prevents an attacker from publishing fake `DisputeAcquire` events claiming custody before the lottery resolves.

## Limits

- **Liveness of a recorded rotation.** Members sign a rotation's rungs after its `QuorumBegin` is
  final (DEP-03 §Rotation ordering). A majority of the spent vault's members that then refuses
  leaves the rotation recorded but unspent; no proof reaches that, as none reaches a refusal to
  cosign. Under `strict-lottery-v8` that no longer stalls a lapsed ledger: a recorded but unspent
  `QuorumBegin` does not end an expiry dispute (DEP-05 §When a `quorum_expired` dispute ends), so
  its members can still confiscate the vault. Before v8 it ends the dispute, and the vault waits on
  the operator's later tiers.
- **Answers need a relay.** A challenge lapses only if no answer reaches the judge in `w` blocks. A
  relay that censors answers for that long, while every honest holder of the answer is cut off from
  every relay the judge reads, convicts honest signers; a later answer still rebuts the proof for
  every verifier that sees it.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (DisputeEnter, DisputeAcquire, DisputeYield, DisputeArmed fields)
- [DEP-03](DEP-03.md): On-chain transactions (lottery construction, respectful custody)
- [DEP-04](DEP-04.md): Peer messaging (Kind 9101 fraud proof, Kind 9103 dispute events)
- [DEP-05](DEP-05.md): Quorum and collateral (quorum members initiate disputes, collateral confiscation)
- [DEP-09](DEP-09.md): Transfers (nonce field used for proof embedding)
- [DEP-10](DEP-10.md): Payment channels (cosigned offers/invoices as evidence)
