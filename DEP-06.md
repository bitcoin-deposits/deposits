# DEP-06: Fraud Proofs

## Abstract

This document specifies fraud proof construction, embedding, broadcast, and verification, and what a proof leads to.

## Fraud Proof Types

1. **Uncredited on-chain payment**: operator saw sufficient confirmations (proved by block_height in signed updates) but did not credit the deposit. Wallet constructs this autonomously.

2. **Uncredited lightning payment**: operator created a cosigned invoice, received payment (proved by preimage), but did not credit the deposit. Requires the payer to provide the preimage to the wallet.

3. **Stale co-signature**: a co-signer's `member_ledger_hash` in a signed update precedes their own later hash — proving they backdated their attestation.

4. **Dereliction**: a member held a proof against the operator or a key of a ledger it serves (its own signatures reach it) and did not enter it on its own ledger within its window (DEP-23 §5, §10).

5. **Non-conforming update**: the operator signed a ledger update that violates protocol rules (e.g., spending more than balance, invalid fee collection), including the header rules of DEP-02 §Block height and hash: a `block_height` below its predecessor's, or no `block_hash` (a hash not on the verifier's chain is never a fault). Every rule counts, those judged from the state before the update included (a fee against the deposit's schedule and last assessment, a completion's witness and a failure's balance against the lock it resolves, an upgrade against the ruleset and the members' declarations), and whoever searches a ledger for such an update (to find the ledger's last conforming update, §Acting on a proof) judges each one exactly as a verifier of a proof of it does. Vector: `fault_search.json`.

   On a one-vault ledger (DEP-23) a `QuorumRemoval` and an `OperatorSeat` are recorded by a key of the vault, not by the operator. One that carries its signatures and breaks a rule is a non-conforming update of its recorder: the proof is brought against the key that recorded it, and it convicts that key and every key that signed the record (§Proof Construction, *For `NonConformingUpdate`*; DEP-23 §10).

   An operator-signed update that extends nothing in the ledger's history (its `previous_hash` links to no update) is not itself fraud, even though v2 signatures make it attributable: it is provable only as `Equivocation` (it conflicts with another update at its sequence) or as a non-conforming update (if it is cosigned).

   An update whose operator signature does not verify is no one's: it is never one side of an `Equivocation`, and it is not grounds for anything. A member that receives one conflicting with an update it holds at that sequence MUST NOT act on it or publish an `Equivocation` built from it; it checks both operator signatures before it acts on a conflict it detects from its own replica, as a verifier of the proof would (§Verification). Vector: `equivocation_detect.json`.

6. **Unauthorised vault spend**: the vault was spent by a transaction that is not a move rebuilt from a record on its ledger (DEP-23 §4, §10). It is proven in one of two forms, never on a search that found nothing: **unanchored**, the spend carries no anchor (DEP-03 §On-Chain State Anchor), which no authorised spend lacks; or **lapsed**, the spend's anchor was challenged and no answer came within the ledger's service window (§Spend challenge). Every key whose signature appears in the witness is an accused, and the proof is presented on each accused's own ledgers.

7. **Vault signature refusal**: a key of a vault left a final record's move unsigned while it went on signing elsewhere (DEP-23 §10).

## Proof Construction

A fraud proof is a hashable evidence document:

    tag = SHA256("deposits/fraud_proof")
    proof_hash = SHA256(tag || tag || proof_type_byte || accused_pubkey || ledger_id || evidence_bytes)

The `evidence_bytes` are canonical and vary by proof type.

**The accused is a party, not 33 bytes.** `accused_pubkey` identifies a party by x (DEP-02, *Keys are compared by x*). A proof that names the accused with the other parity byte, or that carries an update as a parity copy, is a proof of the same fault against the same party: it verifies exactly as the proof as made does, and it is the same proof for every purpose except its hash. So its `proof_hash` differs, and nothing else may: whoever acts on a proof (enters it, records or signs a removal that carries it, looks for the ledgers the accused operates and the vaults it sits in, refuses to act against itself, leaves the accused out of a removal's signers and its stake outputs) finds the accused by x, and whatever counts, keeps or deduplicates proofs takes all the forms of one proof as one. One fault earns one entry, one window and one place in any bounded store, whoever sends it, however often and in whichever forms; the form that arrives second neither adds to the first nor puts it out. The key two such proofs share is

    same_fault = proof_hash of the proof with accused_pubkey written as 02 || x, and every update its
                 evidence carries (also inside a proof it carries) encoded with its operator_id as 02 || x
                 and every cosigner key as 02 || x if that leaves the cosignatures' order as it was
                 (all of them, or else none); hex in lower case

and two proofs with different `same_fault` are different proofs. A `QuorumRemoval` counts its `removal_proofs` by `same_fault`: two forms of one proof are one proof, and a payment both show is credited once (DEP-23 §§5 to 6). Vector: `accused_form.json`.

**Hex in a proof is lower-case.** A proof is JSON, and its `proof_hash` and `same_fault` are over its text: the same bytes written with a digit in upper case would be another proof of the same fault, under another hash. So the rule is on the JSON, before anything is read from it: every string in a proof that consists of hex digits and nothing else (`accused_pubkey`, `ledger_id`, every field of its evidence, every element of an array there, and the same inside a proof it carries) has no digit in upper case, or it is no proof. Every verifier refuses it and so does every door that takes a proof (a broadcast, a `DisputeEnter`'s carried proof, a `QuorumRemoval`'s `removal_proofs`); nothing lower-cases it and goes on (review 2026-12-23: one implementation verified such proofs, with `ledger_id`, a member's key, an `original_fraud_hash` or a txid in capitals, under another `same_fault`; the other read the field by its bytes and took the proof for the lower-case one). Vector: `proof_hex_case.json`.

The list above is descriptive; `proof_type_byte` is the wire discriminant:

| byte | proof type | | byte | proof type |
|---|---|---|---|---|
| 1 | `UncreditedOnchainPayment` (list 1) | | 8 | `Equivocation` |
| 2 | `UncreditedLightningPayment` (list 2) | | 9 | `NonConformingCosignature` |
| 3 | `StaleCosignature` (list 3) | | 10 | `UnauthorizedVaultSpend` (list 6) |
| 4 | `DisputeDereliction` (list 4) | | 12 | `VaultSignatureRefusal` (list 7; DEP-23 §10) |
| 5 | `NonConformingUpdate` (list 5) | | | |

Bytes 6, 7 and 11 are not assigned.

For `DisputeDereliction` (DEP-23 §10), `accused_pubkey` is the derelict member, `ledger_id` the
ledger it is convicted on (one it operates), and

    evidence_bytes = ascii_hex(original_fraud_hash) || ascii_hex(disclosure_update)
                  || ascii_hex(quorum_begin_update) || ascii_hex(visibility_update)
                  || ascii_hex(member_ledger_id) || ascii_hex(member_pubkey) || u64_le(member_active_sequence)
                  || u64_le(link_sequence) || ascii_hex(path_1) || … || ascii_hex(path_n)

where every update is a signed update in its DEP-02 encoding. The evidence also carries
`original_proof`, the whole proof the member ignored; `original_fraud_hash` must be its proof hash, so
the hash commits to it. What the accused saw is what its own signatures reach (DEP-19 §8), and the
evidence shows each step of that reach:

- `disclosure_update`: a co-member's `DisputeEnter` carrying the proof, on that co-member's declared
  ledger;
- `path_1 … path_n` (the **record path**, possibly empty): the updates that follow the disclosure
  on that ledger, each extending the one before, up to the one a cosignature cites;
- `link_sequence`: an update of the accused's declared ledger `member_ledger_id`, signed by the
  accused as its operator, carrying a cosignature whose `member_ledger_hash` is the last update of
  the record path (the disclosure itself when the path is empty). The accused signed over that
  cosignature (DEP-02 §Operator), so from here it holds the proof;
- `visibility_update`: an update of the defrauded ledger signed by the operator `original_proof`
  accuses and carrying the accused's cosignature, whose
  `member_ledger_hash` is its declared ledger at or past `link_sequence`. The accused extended the
  defrauded ledger with the proof in hand, and its window opens at this update's signed height
  (for a lapsed vault-spend proof, at the end of the accused's own challenge window where that is
  later: DEP-23 §10);
- `member_active_sequence`: an update the accused signed on its declared ledger after the window
  closed.

The reach is one hop: the discloser's cosignature on the accused's own ledger. A member that learns
of a proof by any other road is not convicted by this proof, so a key that wants its co-keys held
to their duty sits on their quorums (DEP-23 §12).

A verifier requires, with D = `original_proof.ledger_id` the defrauded ledger:

1. `original_proof` is not itself a `DisputeDereliction`, and it verifies against D from the updates
   of D before `visibility_update` alone, using the verifier's own copy of D. A verifier that holds
   none of D, or cannot verify that proof type, rejects.
2. `disclosure_update` is a signed `DisputeEnter` whose `fraud_proof` (DEP-02 TLV 345) is
   `original_proof` and whose `fraud_proof_hash` (TLV 344) is `original_fraud_hash`, recorded by a
   key other than the accused.
3. `quorum_begin_update` is the record of D, in D's chain, whose vault governs at
   `visibility_update`. It seats both the discloser and the accused, and the ledger it lists for the
   accused (`quorum_member_ledger_ids`) is `member_ledger_id`.
4. The record path chains from the disclosure, the update at `link_sequence` is in the verifier's
   copy of `member_ledger_id`, is signed by the accused, and carries a valid cosignature, by the
   key that recorded the disclosure, citing the path's last update.
5. `visibility_update` is on D's chain after `quorum_begin_update`, is signed by the operator
   `original_proof` accuses (a record by a vault key, such as the removal itself, opens no window),
   and its cosignature by the
   accused verifies and cites an update of `member_ledger_id` at or past `link_sequence`, on the chain
   the update at `member_active_sequence` extends.
6. The verifier's copy of `ledger_id` holds an update the accused signed as its operator. The
   update at `member_active_sequence` is signed by the accused on `member_ledger_id`, is not a
   `QuorumAddMember`, `QuorumRemoveMember` or `QuorumBegin`, and its signed height is at least the
   accused's `dispute_response_blocks` above `visibility_update`'s. The window is the accused's own,
   from its latest `QuorumAddMember` on D at or before that record (DEP-11's default, 144, if
   absent). No window value is carried. When `original_proof` is an `UnauthorizedVaultSpend` in the
   lapsed form, the accused could not act on it before the end of its own window for that spend
   (§Spend challenge, *The window is the judge's own*): the count starts there where that is later
   than `visibility_update`'s height. That window runs from the `QuorumChallenge` of the spend the
   accused recorded on `member_ledger_id`; where it recorded none, the count starts at
   `visibility_update`'s height as for any other proof. A verifier that cannot tell the spent
   ledger's window reaches no verdict (DEP-23 §10).
7. No `DisputeEnter` carrying the proof is recorded by the accused on `member_ledger_id` after the
   update `visibility_update` cites and at or before `member_active_sequence`. Such an update rebuts
   the proof, whoever presents it. One recorded before the accused cosigned D again is no answer: a
   key that holds a proof against an operator signs nothing more of that operator's (DEP-23 §4).

Every update is dated by its signed `block_height` alone; its `block_hash` is never resolved
(DEP-02 §Block height and hash). No height written by anyone but the accused opens or closes the
window, so a disclosure nobody showed the accused convicts nobody, and a `DisputeEnter` dated back
acquits nobody. The proof is self-evident and needs no embedding.

For `UncreditedOnchainPayment` with offer evidence (JSON variant `UncreditedOnchain`):

    evidence_bytes = ascii_hex(offer_id) || ascii_hex(deposit_id) || u32_le(deadline_block) || ascii_hex(txid) || u32_le(vout) || u64_le(amount_sats) || confirmed_at_block_hash
                     || u64_le(min_sats) || u64_le(max_sats) || ascii_hex(operator_signature)

The evidence's JSON ends with `min_sats` and `max_sats` (integers) and `operator_signature` (hex), the
terms and the signature of the operator's offer (DEP-10). A field
that is absent, or null, adds no bytes, and evidence without `operator_signature` convicts nobody (§The offer). Present, it must be what it says: an empty `operator_signature` is a bad one.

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

For `NonConformingUpdate`, `accused_pubkey` is the key whose `operator_signature` is on the fault update, `ledger_id` is that update's ledger, and

    evidence_bytes = u64_le(fault_sequence) || ascii_hex(fault_update)

The accused is the ledger's operator at that sequence, by the chain the fault update extends. On a one-vault ledger it may instead be the key of the vault that recorded a `QuorumRemoval` or an `OperatorSeat` (DEP-23 §5, §8.4). Such a record is judged on the chain its `previous_hash` fixes, in this order:

1. A record short of the signatures DEP-23 §4 asks of it is a draft. The proof is rejected, and nobody is accused.
2. A record that follows an update of the ledger at other than the previous sequence, or that breaks the header rules of DEP-02, is proven.
3. A record that breaks a rule read from the ledger before it and from its own bytes is proven. Those rules are: who may record it; the keys it removes and the keys it leaves; its `vacate_reason`, and its `vacate_height` and `block_height` against the ledger's heights; which proofs `removal_proofs` must hold and whom they convict, as far as the proofs themselves say it; `uncredited`; the splice-in fields and the amounts; a removal of a seated winner (DEP-23 §5); a seat on a ledger that has its operator, by a key that is not of the vault, or signed at or past the end of its round (DEP-23 §8.1).
4. A `QuorumRemoval` that passes 3 is proven by a proof it carries in two cases only. It carries a `NonConformingUpdate` or an `Equivocation` on its own ledger whose updates each follow an update of the chain the record extends, and that proof does not verify on that chain. Or it carries a lapsed vault-spend proof (below) and its `block_height` is below the signed `block_height` of that proof's challenge plus `w` (DEP-23 §5 check 1). A verifier that cannot tell `w` (it does not hold the spent ledger from its `LedgerOpen` to the record the proof names) reaches no verdict, and so does one for which a carried proof rests on a rule it cannot evaluate.

Nothing else convicts the signers of a record. Whether any other proof it carries verifies, what a chain held, what relays held or answered, whether the operator had had its chance (DEP-23 §5 check 2), whether a move confirmed, and whether the deciding block drew the recorder of a seat (DEP-23 §8.4) all rest on what a verifier may not hold. This proof judges none of them, and a record that is at fault only there is not proven by it. A record that a verifier refuses because it cannot read it (a `removal_proofs` it does not parse as proofs, a reason it does not implement) convicts nobody either. A removal signed on a lapsed proof after the window ended is conforming whatever is published later (§Spend challenge, *An answer that comes late*).

A proven proof convicts the recorder and every key whose cosignature on the record verifies, each found by x. A `NonConformingCosignature` against one of those keys, presented on a ledger that key operates, is judged by the same rules. The keys that signed a non-conforming record are `T` of the vault's keys, so no removal on that vault can gather `T` signatures without them: they are removed from the other vaults they sit in and from the ledgers they operate (DEP-23 §5).

For `UnauthorizedVaultSpend`, `accused_pubkey` is one witness signer, `ledger_id` is a ledger that signer operates (the one the proof is presented on), and

    evidence_bytes = ascii_hex(spent_ledger_id) || u64_le(governing_quorumbegin_seq) || ascii_hex(spend_tx) || spend_block_hash
                  [ || ascii_hex(challenge_update) || lapse_block_hash ]          ; lapsed form only

where `spend_block_hash` is the 32 raw bytes of the confirming block. The proof also carries each spent input's prevout (`sats:script_pubkey_hex`, needed for the BIP-341 sighash); these are not hashed, since the transaction commits to them. A verifier rebuilds the vault from the record (a `QuorumBegin` or a `QuorumRemoval`) at `governing_quorumbegin_seq`, finds the input spending it (output 0 of any rung that record names, DEP-03 §Fee ladder), matches the witness leaf and control block to the vault's signing leaf (DEP-23 §3), verifies the witness signatures, and requires the accused among the signers and the spend in the named block on its own chain. It reads the transaction there itself, as it reads a payment (§The payment): that the block is on its chain says nothing of what the block holds. The spend's height, wherever these rules use it (the start of a challenge's window), is that block's, so a prover never chooses when the spend happened. A block on the verifier's chain that does not hold the spend rejects the proof. The block is a confirmation, not a date: a verifier that cannot find it (reorganised out, or not yet seen) neither accepts the proof nor holds anything against anyone, and a watcher whose spend's block is reorganised out re-checks the spend and proves it again from the block that confirms it. A verifier whose chain did not answer (the lookup failed, or it reads no transactions) reaches no verdict: it keeps the proof and judges it again later, and counts it neither for nor against anyone meanwhile. A verifier judges what the accused signed (the witness, the ruleset, the accused among the signers) before it asks its chain, so a proof that fails there is rejected whatever the chain says. (Found 2026-12: both implementations asked only whether the named block was on the chain, so a signed rung that never confirmed could be proven in any block.) Vector: `vault_spend_anchor.txt` (`chain` lines). Then, by form:

- **Unanchored** (no challenge fields): the spend's last output is not an anchor, a zero-value
  output whose script is exactly `6a20` followed by 32 bytes. Nothing else is needed: the rules
  give every authorised spend an anchor (DEP-03), and an honest member signs only those (DEP-03
  §Rotation ordering, DEP-23 §4), so the witness alone convicts its signers.
- **Lapsed**: the spend's anchor is `H`; `challenge_update` is a signed update, by the operator of
  the ledger it is on, whose message is a `QuorumChallenge` (DEP-02) naming `spent_ledger_id`, the
  spend's txid and `H`; and `lapse_block_hash` is a block on the verifier's chain at height at
  least `start + w`, where `start` is the larger of the challenge's signed `block_height` and the
  spend's confirming height, and `w` is the spent ledger's `service_response_blocks` (the largest
  a seated member of the governing quorum declared, 72 if none). A verifier that knows an
  answer to the challenge (§Spend challenge), found anywhere and at any time, rejects the proof:
  it enters it nowhere and signs no removal that carries it.
  A verifier that finds none accepts it only if it could read every place answers go
  (§Spend challenge, "A lapse is judged where answers are read"); otherwise it reaches no verdict.
  An answer is positive evidence, so whoever holds one can always rebut a proof that has not been
  acted on. The window bounds how long silence is tolerated, and what was signed in that silence
  after it is not undone (§Spend challenge, *An answer that comes late*).

A verifier that does not hold the spent ledger from its `LedgerOpen` to the record the proof names reaches no verdict (§Judging a proof), wherever it judges the proof: as a received one, or as one a `DisputeEnter` or a `QuorumRemoval` carries.

Vectors: `vault_spend_anchor.txt` (both forms, answers and decoys), `spent_ledger_held.txt` (the spent ledger held to each length). A watcher keeps the previous vault watched too until a rung of its rotation confirms, and treats each theft as owed until its proofs are published to every ledger its signers operate: a relay error, a restart or a later advertisement must not silence it. The proof is self-evident and needs no embedding.

### What a signature covers

A verdict rests only on what the accused signed. An operator's signature (DEP-02 §Operator) covers
the update's content and the bytes of its cosignatures, but not the `member_ledger_hash` or the
pubkey beside each, though `content_hash` and `chain_hash` cover the `member_ledger_hash`. So anyone
can alter those fields in a copy of an honest update, and the operator's signature still verifies on
the copy. A verifier, and a node judging what it receives, therefore holds to the following.

- **Two updates are an `Equivocation` only when their operator digests differ.** Two with one digest
  are one statement, whatever their `content_hash`es say. Signing the same operation again over other
  cosignatures is a second statement, as before.
- **An `Equivocation` convicts a cosigner only across two parents.** A member cosigns every draft
  that chains onto the tip of its copy, and an operator may ask for more than one at a sequence
  (DEP-05 §Cosign Rounds). Its cosignatures on two updates that extend one update therefore say
  nothing against it. Its copy holds one update at a sequence, so its verified cosignatures on the
  two updates of an `Equivocation` whose `previous_hash`es differ convict it with the operator.
- A cosignature is its cosigner's only if it verifies, over the `member_ledger_hash` it carries and
  under the pubkey it carries. One that does not verify accuses nobody: not the cosigner it names,
  not the operator (it is no violation of the update it is on). The same holds for a hash it declares: a causal link (§Embedding) requires the
  cosignature carrying its `member_ledger_hash` to verify.
- A `StaleCosignature` accuses the member that declared the hash, and requires the cosignature
  carrying that hash to verify under the key that signed the member's own update of that hash. It is
  never proof against the operator of the ledger the update is on, which did not sign the hash and
  cannot know the member's tip.
- A transaction's witness is not covered by its txid. A key signed a spend only if its signature in
  the witness verifies over the script-path sighash with the prevouts the proof carries; 64 bytes in
  its slot do not say so.
- An update whose `previous_hash` names nothing in the verifier's history is no fault (§Fraud Proof
  Types, 5). An honest child of an update the verifier holds only an altered copy of is such a one.

Vector: `equivocation_detect.json` (copies with a hash and with a pubkey altered, a genuine cosigned
pair).

### The offer

Offer evidence convicts only on an offer the accused made: `operator_signature` MUST verify under
`accused_operator_pubkey` over DEP-10's offer digest, rebuilt from the evidence. Without it the proof is
invalid, and never *no verdict*. The same goes wherever an offer is read: the proof a `DisputeEnter` or a `QuorumRemoval` carries, what a
removal credits as `uncredited` (DEP-23 §6), and what a member holds an operator to.

Evidence that shows only that a seated member cosigned the offer is not enough: one member could
cosign an offer the operator never made, naming an address that one stranger happened to pay another.
An unsigned offer is evidence of nothing; the operator still owes the payment (DEP-10
§Completion), and a wallet asks for another offer.

### The cosigner

The offer (type 1) or
invoice (type 2) is a debt of the accused's only because a member of its quorum cosigned it, so a
verifier requires, from the ledger's own chain from sequence 0 to `proof_sequence`:

- `ledger_id` names this ledger, as DEP-10's digest has it (lowercase hex), and `accused_pubkey` is the
  operator the offer names (`accused_operator_pubkey`);
- the accused operated the ledger at `proof_sequence` and signed that update. The operator is the key
  that opened the ledger, then the recorder of each `OperatorSeat` (DEP-23 §8). An offer of an
  earlier operator accuses no later one;
- `cosigner_pubkey` was seated in a quorum of the accused's: one of the `quorum_members` of a
  `QuorumBegin` it recorded as operator. A quorum since replaced counts, since an offer outlives
  the quorum that cosigned it; a member only an earlier operator seated does not. For an offer, a
  `QuorumBegin` the accused recorded counts only if its signed `block_height` is at or below the
  payment's confirming height;
- the cosignature verifies over the DEP-10 digest under that key; an offer's `descriptor` hashes to its
  `deposit_id`, and its `funding_address` is a segwit address in lowercase (`bc1`, `tb1`, `bcrt1`).

A key with no seat proves nothing: anyone can make a key, an offer, and a payment to itself. A verifier
that does not hold the ledger's chain from sequence 0 reaches no verdict. A verifier SHOULD make these
checks before it asks its chain anything.

A seated member can still name a payment hash of its own in the operator's name (DEP-10): an
invoice carries no signature of the operator's, so the evidence does not show that the operator made it. This
is a known limit. An operator and a member together can make any offer; that is the operator's own doing.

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
  migration's confirmation, which is judged by the terms alone (DEP-20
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
- a key MUST NOT enter it on its own ledger, nor record or sign a removal that carries it
  (DEP-23 §5).

Vector: `offer_evidence.json` (a history, a chain's answer and the verdict, each case).

### The migration

A signed `DormancyNotice` and `QuorumBegin` show by themselves only that somebody signed them: anyone
can open a ledger and sign both, over any amounts, naming any transaction. They show a migration that
paid an accept when all of this holds. Everyone who acts on such a pair applies this one rule: the
verifier of migration evidence, whether it is received, entered or carried by a `QuorumRemoval`, and the
members asked to cosign a `MigrationCredit` (DEP-20 §8.3).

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
9. Output `new_outpoint_vout` of the same transaction pays the vault that `QuorumBegin` declares
   (DEP-23 §3). So nobody else's signature re-describes a real migration with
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
could judge an uncredited migration for the first time at height `h` MUST NOT enter it (DEP-23 §5)
before `h + w`, `w` the receiver's governing `service_response_blocks` at the accept; it then judges the
proof again, and enters if it still stands. It keeps `h` across a restart.
One migration (one source notice and `QuorumBegin`, against one receiver) has one `h`, whichever update of the
receiver's a proof of it names: the receiver signs new ones all the time, and none starts the wait again. A receiver shown the proof
SHOULD publish the source updates it carries and credit the migration.

*What ends the wait.* Once it waits, the proof held is all that decides: the wait ends when the migration has
been credited, or when that proof is itself judged false, and otherwise in its entry. Nothing that arrives
meanwhile touches it. In particular the refusal of another proof with the same hash says nothing of the one
held: the hash does not cover the source chain a proof carries, so anyone, the accused included, can send a
copy that has the hash and is false. A verifier that cannot judge the proof when its window closes (it was
down, its chain does not answer) holds it until it can, however long that takes.

A key's dereliction (DEP-19 §6) on such a proof is measured from `w` blocks later than on any other.

Vectors: `migration_evidence.json` (the rule: each case's accept, pair and chain answers, the verdict and
why), `stranger_custody.json` (a source's chain among a stranger's updates),
`offer_evidence.json` (the proof, a migration credited later among its cases), `migration_dereliction.json`.

### Spend challenge

An anchored spend of a vault names, by its anchor `H`, the one place in the ledger that must answer
for it. A judge (a watcher before it proves a spend, a verifier before it accepts a proof) looks for
an **answer**, among every update it can find of the spent ledger (its replica, the relay, and
Challenge Answer events, Kind 9112), in any order and on any fork:

1. **A rotation**: a `QuorumBegin` on the spent ledger whose `previous_hash` is `H`, signed by the
   ledger's operator at that update and final under DEP-23 §4, from which the judge rebuilds a rung
   (DEP-03 §Rotation transaction, §Fee ladder) that is, byte for byte without its witnesses, the
   spend. A record that only names the spend's txid excuses nothing. Whether that `QuorumBegin`
   itself conforms is judged as for any update (`NonConformingUpdate`, `NonConformingCosignature`),
   not as a vault spend.
2. **A removal**: a `QuorumRemoval` on the spent ledger whose `previous_hash` is `H`, recorded by a
   key of the spent vault and final under DEP-23 §4, from which the judge rebuilds a rung (DEP-23 §6)
   that is, byte for byte without its witnesses, the spend.

A node never presents a proof against its own key: its own signature in a witness is evidence of its
own conduct, and a judgement that calls it theft is a fault in the judge. Nor does it challenge such a
spend, prove it against any other signer, or take a lapsed proof over it from anyone: it signed the
spend as the byte-identical rebuild from a final record (below, *Why this cannot frame an honest
signer*), so it knows that the spend has an answer whatever its judge finds now, and a proof over it
would be one it knows to be false. It MUST say so loudly, and it answers a challenge of the spend
with the record as any holder does. The keys that did not sign the spend judge it as they judge any
spend. A removal that stands on a lapsed proof (*An answer that comes late*) stands for this node too.

A spend with an answer is excused. A spend without an anchor is proven at once (unanchored form). For
an anchored spend without an answer, the judge does not prove anything. It records a challenge: it
appends a **`QuorumChallenge`** (DEP-02 disc 47: `challenged_ledger_id`, `challenged_txid`,
`challenged_anchor`) to its own ledger, cosigned as any update, and publishes it as a Spend Challenge
event (Kind 9111, DEP-04) tagged with the spent ledger. An open challenge is grounds for nothing.
Any node holding an answer, not only the accused, publishes it as a Challenge Answer (Kind 9112)
tagged with the spent ledger: the spent ledger's operator and the vault's keys watch for challenges to it.
When a block at `start + w` (above) is on the judge's chain and it still knows no answer, the
challenge has lapsed and the judge proves the spend in the lapsed form; that proof, like an
unanchored one, is what a removal may carry (DEP-23 §5). A judge challenges a spend once.

**A lapse is judged where answers are read.** A lapse asserts that no answer exists, which only a
judge that can read where answers go may say. At the moment it publishes a lapsed proof, or acts
on one, a node MUST have re-read every place this section says answers go (the relays it
reads: the spent ledger's updates and the Challenge Answer events published to it; and its own
store) and found no answer. A node that cannot read them (no relay answers it, or none holds the
spent ledger) reaches no verdict: it publishes nothing, keeps the challenge owed and judges it again
later, as a judge that cannot read the relay does for any spend. Nor does it lapse while the judge's
chain did not answer for an output the rebuild reads: an unanswered
question is never "no such output", and is asked again. A verifier receiving a lapsed proof
does the same before accepting it. A judge rebuilds from its own copy of the spent ledger's chain
plus the answer. What an input of the move other than the vault held (a splice-in: DEP-20 §4,
DEP-23 §6) it reads from the spend itself, whose signatures commit to the amount and the script of
every input, or from the transaction that made that output; never from the unspent outputs, where a
move that has confirmed no longer shows its own splice-in (signet rehearsal, 2026-12-30: every
rotation with a splice-in was challenged by every key once it was in a block, its signers among
them, and where the run outlasted the window they were proven). A spend that does not spend the
splice-in its record names is not rebuilt from that record. Vector: `vault_spend_anchor.txt`
(`judge` lines).

**The window is the judge's own (2026-12-17; proposed decision 45).** A lapsed proof says that a challenge went
unanswered. Only its challenger says that the challenge was ever published, and it carries whatever height its
challenger signed: one signature by anybody, dated back to the spend and shown to nobody, convicted every
signer of an honest rotation whose `QuorumBegin` the judges had not seen. So a verifier that finds nothing else
wrong with a lapsed proof has no verdict on it before a block `T` of its own chain:

- it challenged the spend itself: `T` is the end of its own challenge's window (`start + w`, above);
- otherwise, as soon as it has got that far, it challenges the spend itself as above: it appends a
  `QuorumChallenge` to a ledger of its own whose quorum is active, cosigned, and publishes it (Kind 9111). `T` is
  that update's `block_height` plus `w` (decision 45, as ruled). If it could not record or publish it, no window
  has begun, and it tries again;
- a verifier that operates no ledger with an active quorum publishes the challenge the proof carries instead, and
  `T` is its tip then plus `w`. It can judge, but signs no `QuorumRemoval` that carries the proof.

At `T` it reads the answers again and judges the proof afresh. There is one `T` for a spend, whichever proof,
challenge or accused signer brought it up, set once and kept across a restart: neither a copy nor another
challenge starts it again, and none shortens it. Meanwhile the verifier MUST NOT record a `DisputeEnter` that
carries the proof, or sign a `QuorumRemoval` that carries it (DEP-23 §5); in a `DisputeEnter` or a removal of
someone else's it is a proof the verifier cannot judge yet. Its own time to enter the proof (DEP-23 §5) is
counted from `T`, not from the block at which the proof reached it, and its dereliction on such a proof is
judged from there (DEP-23 §10). Judges that heard of a spend at different blocks reach
`T` at different blocks and the same verdict; one that comes later signs the removal then. A theft's signers
are removed one window later by the keys that had not challenged it themselves. Whoever holds the
answer needs to do nothing new: it answers the published challenge. Vector: `answer_by.json`.

**An answer that comes late.** The window is the time an answer has. A key that reaches the end of its own
window, has read where answers go and knows none, acts on the proof, and what it signs then is rightly signed.
A `QuorumRemoval` that keys signed on a lapsed proof after the window had ended is conforming whatever is
published afterwards: an answer that appears later does not make its signers provable, and the removal stands
(DEP-23 §5). What a late answer still does is stop what has not been signed. A key that comes to know it rejects
the proof from then on: it enters it nowhere and signs no removal that carries it, so a removal still short of
its signatures stays a draft (DEP-23 §4). What it cannot do is reach back to a signature given before it was
known. Whoever signed an authorised spend holds its answer from the day it signed, and its remedy is to answer
in time; there is no other. An answer is an event on the relays, and no ledger records one.

**A cosigner publishes the challenge it signs (decision 48).** A member that cosigns a `QuorumChallenge` MUST
publish it as a Spend Challenge event (Kind 9111) tagged with the spent ledger when it signs, with the
cosign_data it signed as the event's `update` (DEP-04). Its operator could keep the final update off the relays,
and a challenge that only its cosigners saw is no challenge the spend's signers could answer.

**A read cut short found nothing out.** Anyone can publish large events under a ledger's tag, and so can the
accused. A judge MUST ask for the answers of each key the spent ledger has seated or been operated by under
that key's name, apart from everyone else's, and know that the relay finished (DEP-04 §A ledger's updates on
its relays). It learns whose those are from
the ledger's own chain, as its replica and the relays hold it: a judge that looked only in its replica, and had
none, knew nobody to ask for, and 32 answers by anybody left it without a verdict for good (vector:
`answer_parties.json`). Only where neither gives it the chain does it have to read everyone's. Where the relay did not finish, the judge
cannot read where answers go, and reaches no verdict. It MAY bound what it reads of one key's answers **to
the spend it judges**: newest first, until it holds 64 of them or 16 MB, whichever comes first. It MAY also
stop where a read is cut short and the key has published one larger than 250 kB there. What a key publishes past that is its own loss, and holds off no verdict on it. A bound over all the key's
answers for the ledger is not enough: anyone can challenge an honest signer over 70 old spends, and its 70
honest answers would bury the one that matters. An answer therefore carries the spend's `txid`, as its
content writes it, in a tag `x`, and a judge asks for those by key and `x`; it also reads the key's newest
64 without regard to the tag, for an answer published before this rule. A node
SHOULD NOT answer a challenge of a spend again with nothing new to say, whatever anchor or fault the new one
names; what it does publish again SHOULD hold all that its earlier answer to that spend held, so that the
newest is the one that matters. What a judge keeps of answers it counts by who **published** them, not by
who signed the updates in them: anyone can publish an honest signer's own old updates. Answers by anyone
else it SHOULD read as well; that read may be cut short without holding off a verdict, or any stranger could
hold off every one. An honest signer's answer is published under its own key. (Found 2026-12-17: 32 large
answers by a stranger hid an honest signer's from both implementations.)

The tag only helps to find an answer: what an answer says is its content, whose `txid` is the one that
counts. One without the tag, or with a wrong one, is worth the same once the second read has found it; a
signer that tags its answers right never depends on that. Each part of an answer sent in parts is an answer
and carries the tag. Vector: `challenge_answer_tags.json`.

**A relay that is gone.** A judge reads the relays that are there and acts on what they give. But an answer that only a relay now gone holds is not seen, and that nobody answered, or that a key did not enter a proof, is known only where every relay has been asked. So a verdict that rests on somebody's silence (a lapsed challenge; a `DisputeDereliction`), whether the node is about to publish it, accept it or act on it, is no verdict while one of the relays the node is set to use is not connected. The node MUST say which relay it waits for. It does not wait for good, or one dead relay would protect every thief. With `P` half (rounded down) of the fewest `dispute_response_blocks` the node has declared on any ledger it serves, at most 144 and 144 where it declared none:

- it waits for a relay that has been gone for fewer than `P` blocks, and not for one that has been gone longer;
- it waits with one verdict for fewer than `P` blocks in all, counted from its first judgement of it, whichever relays come and go meanwhile.

Both are counted in blocks by the node's own tip, and kept across a restart. After that the verdict is reached on what the others give. Since the node's own time to enter a proof is at least `2P`, at least half of it is left then. A node SHOULD try a relay that was not there when it started again at intervals, and say which one has been gone for longer than `P`. A relay that is connected and does not finish a read is the case above, not this one. Vector: `relays_gone.json`.

**A challenge nobody could hear.** The window of a challenge is the time others have to answer it. A judge that published one SHOULD NOT prove its lapse before `w` blocks have passed since a relay confirmed the challenge to it (DEP-04 §What is sent once).

**A challenge is read to the end as well.** A signer that misses a challenge does not answer it, and stands
accused when it lapses. It SHOULD read every challenge of the ledgers it follows, those published while it was
away too, whatever a stranger heaps on top of them.

**A chain view that is not today's.** A chain backend that is syncing, or stuck, answers every question
without an error and knows none of the recent blocks. A node MUST hold back from judging a proof, entering
one, recording or signing a record, and signing a move, while its backend reports headers more than one block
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

What an answer is not. A child of `H` from which the spend cannot be rebuilt proves nothing about
the spend's signers: it is what an equivocating operator leaves beside a real rotation, and such an
equivocation is proven as `Equivocation` against the operator, who signs no spend. Nor is the absence
of an answer on a replica: a replica may lag (Signet soak, 2026-10-21: a member whose replica missed
three updates before a rotation's `QuorumBegin` proved all five signers of an honest rotation;
members that did not follow the ledger accepted the proofs).

Why this cannot frame an honest signer: a key signs a rung only for a final record that names it,
and only as the byte-identical rebuild from its own replica (DEP-03 §Rotation ordering, DEP-23 §4).
Whoever signed an authorised spend therefore holds its answer, and the window gives it `w` blocks to
publish one that is already on the relay.

## Embedding

The 32-byte `proof_hash` is embedded into a ledger chain as wallet-controlled data — typically as the `nonce` field (type 210) in a self-transfer (see DEP-09). Once the operator signs an update containing this hash, the evidence is causally ordered.

Embedding is for evidence that is not itself cryptographic proof of non-conformity, and whose proof depends on when something was known: an uncredited lightning payment (type 2), whose preimage says nothing on its own about when the payment settled, and censorship (DEP-11, DEP-12). A proof whose evidence already is cryptographic proof of non-conformity needs no embedding and no causal chain, and verifiers MUST NOT require one: an uncredited on-chain payment (type 1), a stale or non-conforming co-signature (type 3), a dereliction (type 4, which carries its disclosed original proof and the member's own later signed update), a non-conforming update (type 5), an equivocation (two signed updates at one sequence), an unauthorised vault spend (wire type 10), and a vault signature refusal (wire type 12). Its evidence verifies on its own, and a quorum member reporting its own operator after the fraud could not embed it anyway: the accused chain now contains the fraud, honest members never co-sign past it, so no causal link to the accused ledger can form.

An uncredited on-chain payment dates itself: the payment's confirming block is on the chain, and the proof update is signed by the accused and dated by its own signed `block_height` at least the ledger's `service_response_blocks` later (§The payment), with no credit of the payment at or before it. That is the ordering an embedding would give. Migration evidence (DEP-20 §8.3) is self-evident for the same reason.

**Acting on a proof.** A key acts on a proof by entering it on its own ledger, and by recording or signing a removal that carries it (DEP-23 §5). It MAY do so on a proof it holds whose evidence verifies (§Verification, which includes the embedding and causal chain only for a type that needs them), after verifying it as §Verify before publishing requires. It MUST NOT refuse one for a missing or placeholder embedding when the type needs none, and a publisher SHOULD omit the embedding of such a proof. A `DisputeEnter` carries the proof (DEP-02 TLV 345), so the grounds it was entered on are judged by the same evidence. A node MUST NOT act on a proof that accuses its own key, and an operator never acts on a proof against a ledger it operates. *What a removal extends.* A removal extends the ledger's last conforming update (DEP-23 §5). For a non-conforming update that a copy took, that is the update before the fault; a faulty update no copy took (one signed onto an old update or over a gap, provable with no cosignature) undoes nothing, and the last conforming update is the tip. For an equivocation the cosignatures decide (*Two updates at one sequence*, below). For a proof of an omission (an uncredited on-chain or lightning payment, a dereliction, a refusal) it is the tip: the update the proof cites as evidence is valid and stays in the ledger's history. It is never below the record that made the ledger's current vault or the `OperatorSeat` that seated its operator: a fault before either was answered, or belongs to another operator. A key whose copy of the ledger runs past the last conforming update steps its copy back to it, and from then on applies nothing more that the accused operator signs. It keeps what that operator signed past that update beside the ledger, as evidence: a `DisputeDereliction` cites one such update (`visibility_update`), and its verifier reads the original proof against the updates that one extends. A key that receives a removal which does not extend its tip judges the proofs the removal carries as it would any proof it receives, and steps back if they verify. A published removal that is valid on the ledger as it stood at the update it extends (recorded by a key of that vault, signed by its threshold) is the ledger's from that update on: a copy that holds anything else past it, the removed operator's own included, steps back and takes it.

*Two updates at one sequence.* The operator signed two updates at sequence `n`. What followed each is read from everything the key holds: its copy, the updates carried by the proofs it holds, and the operator's updates on the relays. A version **was built on** when it follows the ledger's update at `n − 1`, is cosigned to the ledger's requirement and conforms, and an update that follows it is cosigned to the requirement and conforms too. Cosignatures on the version alone do not count: a member signs a draft before it knows which one the operator will publish, so the operator alone can hold two versions each cosigned by a majority. A cosignature on what follows a version does count: the member's copy held that version.

- **Exactly one version was built on.** Its branch stands, update by update for as long as each is cosigned to the requirement and conforms; where the operator signed two again, this same rule decides. The last conforming update is the tip of that branch. The other version is evidence only, and its cosigners are not at fault. A key whose copy holds the other version, or stops below the fault, takes the standing branch from the relays. A key whose copy is on it applies nothing more that the operator signs, except the updates up to the one a removal it is asked to sign extends.
- **No version was built on** (neither is cosigned to the requirement, or the fault is at the tip). The last conforming update is the one at `n − 1`.
- **Two were built on.** Neither stands, and the last conforming update is the one at `n − 1`. The two updates that follow the versions are themselves an `Equivocation`, at `n + 1`, of updates that extend different updates: it convicts every key that cosigned both (§What a signature covers). A key that finds the two publishes that proof, and a removal carries it after the proof of the two versions, which a verifier needs to read it: an update of an `Equivocation` is bound to the ledger when it follows an update of the ledger's chain, or an update that an `Equivocation` the verifier has verified shows the operator signed there. A key that cannot read an `Equivocation` yet keeps it, and judges it again when another verifies.

Keys that hold different evidence can find different last conforming updates. The removal settles it: it names the update it extends and carries its proofs, and a key signs it only when it extends the last conforming update by what the key holds after judging those proofs. Evidence that arrives after a removal is recorded moves nothing below it, since the removal made the current vault; a key that evidence convicts is removed by a further removal. (The first removal's move has by then split the operator's stake, that key's share included, so the further removal's move needs a splice-in: DEP-23 §6, Limits.)

Embedding targets (in order of preference):
- **Direct**: on the accused operator's ledger
- **One hop**: on a quorum member's ledger, entangled at next co-signature
- **Further**: any ledger in the web, waiting for causal propagation

## Broadcast

A fraud broadcast (Kind 9101 Nostr event) contains:

- **proof**: the hashable evidence (proof type, accused, ledger_id, evidence)
- **embedding**: where the hash was placed (ledger_id, sequence, update_hash, field name) — omitted for a proof that is itself cryptographic evidence (see Embedding)
- **causal_chain**: ordered list of co-signed updates linking the embedding to the accused ledger — omitted with the embedding

Each `CausalLink` is a co-signed update on ledger X whose `member_ledger_hash` comes from ledger Y, proving X happened after Y.

Direct embedding: empty chain. One hop: one link. Longer paths: multiple links.

**Verify before publishing.** A node MUST NOT publish a proof, nor act on one, that it has not verified as any verifier would (§Verification): from the history, never from the replica state that refused the update. A replica's state can be wrong, for example an update applied twice by two writers; a replay that accepts the update means the fault is the replica's, and the node repairs its replica and accuses no one. Only the published proof is ever judged, so a proof its own author cannot verify is the false accusation every other rule here exists to prevent. (Signet soak, 2026-10-30: a cl replica caught up one ledger from three threads, applied a transfer twice, refused the operator's next balance commitment, and published a NonConformingUpdate and four cosignature proofs that every verifier, including its own a few seconds later, rejected.) *Informative.* The replay starts from a checkpoint the node itself replayed, never from its live state: every N updates (1024 in both implementations) a node replays the segment since its previous checkpoint from that checkpoint and compares the result with the state it keeps up to date update by update. A difference is the node's own fault; it replaces its live state with the replay, logs it, and accuses no one. Verifying a proof then replays only from the newest such checkpoint at or before the fault's predecessor, so its cost does not grow with the ledger. There is deliberately no retraction. A node that publishes a false proof has shown that its verdicts cannot be trusted; its standing refusal to cosign that ledger keeps it out of that ledger's quorum, which is the right outcome, and a later message saying otherwise would change nothing about that. DEP-22 (draft, parked) describes proofs judged only from signed evidence; it is motivated by verification cost and light verifiers, and is not needed for correctness.

**JSON form.** A broadcast proof is the JSON object `{proof_type, accused, ledger_id, evidence:
{<variant>: {...}}}`, where `<variant>` is the proof type's name. The one exception is an
`UncreditedOnchainPayment` with migration evidence, whose variant is `UncreditedMigration`. Every
byte-string field in the evidence (block hashes, txids) is lowercase hex. A reader also accepts
the earlier array of byte values. A proof that does not parse is logged and dropped, never
silently ignored. Vector: `proof_json.txt`.

## Verification

A verifier always checks the proof's own evidence. For a proof that needs embedding (see Embedding), it also:

1. Hashes the proof, confirms it matches the nonce at `embedding.sequence`
2. Walks the causal chain: each link's `source_ledger_id` matches the previous link's `ledger_id`
3. Confirms the last link reaches the accused ledger
4. Fetches and verifies signatures on each referenced update

**Judging a proof: missing history is not invalidity.** A proof rests on history: a fault update at sequence N follows the update at N-1 at the latest, so it binds to the ledger only through a replica that holds that predecessor; an omission rests on the accused's update at its proof sequence (`proof_sequence`, or the sequence of its `proof_update`); a non-conforming-cosignature, vault-spend, stale-cosignature, dereliction or refusal proof rests on the named ledger at the named sequence; a type that needs an embedding also rests on the embedding's update. These are the proof's *history needs*. A member whose replica of a ledger the proof rests on has not reached the needed sequence (or that holds no replica of it) cannot judge the proof yet. Such a member MUST NOT treat the proof as invalid; it SHOULD hold the proof, catch that ledger up, and judge it once caught up, and only a proof that fails verification with every need met is invalid. The needs are an upper bound (a fault that skips, signed at T+2 onto T, rests on T), so a member SHOULD also judge a held proof again when its replica advances. Holding is bounded: a member SHOULD hold at most 32 proofs per accused ledger, preferring those nearest to judgeable when full, SHOULD drop a proof held for an hour unjudged (one that waits for a chain that does not answer is not late), and SHOULD NOT wait on the catch-up while handling other traffic. A proof's hash does not cover all it is judged by (a cosignature, a `proof_sequence`, the chain it carries), so proofs held are told apart by all their fields and not by the hash: the verdict on one, or its presence, MUST NOT end or prevent the wait of another that has its hash. Anyone can make any number of such copies, so those of one hash count as one of the 32, a member SHOULD hold at most 4 of them, and a copy MUST NOT displace any proof. Otherwise delivering a proof ahead of the updates it rests on would keep a briefly lagging member from ever acting on it, and a flood of proofs that reach far ahead would be a way to grow its memory. (Regtest, 2026-11-20T08:02:51Z: deposits-rust ref7, about 3 s behind ledger `7341c3d1` at seq 4, received four NonConformingUpdate proofs of a seq-9 fault, refused each for good as "follows an update that is not in this ledger's history", caught up milliseconds later and never judged them again.) Vector: `proof_history_needs.json` (`needs` per evidence type; `verdicts`: `judge`, `park` or `refuse` for given replica tips and verification results).

## On-chain vs Lightning Evidence

**On-chain** (autonomous): the wallet has all evidence — the offer, signed and cosigned, block height proving confirmations, absence of credit on the ledger. The fraud proof is constructed and embedded without interaction.

**Lightning** (interactive): the wallet has the cosigned invoice but NOT the preimage. The payer must provide the preimage (their receipt of payment). Only then can the wallet verify `SHA256(preimage) == payment_hash` and construct the proof. Without the preimage, the wallet can only flag the invoice as outstanding.

## What a proof leads to

A proof moves no money by itself. What follows from one is DEP-23's:

- **It is entered.** A member or standby that holds a proof against the operator or a key of a ledger
  it serves records a `DisputeEnter` (disc 54) carrying it on its own declared ledger, within its
  `dispute_response_blocks` (DEP-23 §5). The accused ledger is not forked. Not entering it is itself
  provable (`DisputeDereliction`).
- **The convicted are removed.** A key with a proof against it is removed from every vault it sits
  in, and an operator from its ledgers, by a `QuorumRemoval` that carries the proof and that the
  vault's keys check and sign (DEP-23 §5). The removal's move pays what the proofs show is owed,
  then splits a convicted operator's stake among the keys not convicted (DEP-23 §6).
- **The ledger goes on.** The vault stays with the keys left. If the operator was removed, a later
  block draws which member operates next (DEP-23 §§7 to 8).

An operator that lapses or disappears is removed the same way with no proof (DEP-23 §5, reasons 2
and 3). Absence is attested by the vault's keys, pays none of them, and removes no key.

**The accused never acts against itself.** A node MUST NOT enter, record or sign anything on a proof
that accuses its own key, whatever the proof's type and whichever path reached it (a received proof,
its own watch, a restart).

### Recovery

Wallets continue addressing the same ledger by its `ledger_id`, accepting only replies co-signed by
the quorum. When co-signatures stop or fail verification, the wallet should:

1. Replay the ledger's updates to its last conforming one.
2. Look for a `QuorumRemoval` extending it, signed by `T` keys of the vault, and for its move on
   chain (DEP-23 §§4 to 6).
3. If the removal vacated the ledger, wait for an `OperatorSeat` signed by `T` keys of the vault and
   for the new operator's first `QuorumBegin` (DEP-23 §8).
4. Verify the new quorum and begin accepting its co-signed updates.

A wallet MUST NOT accept an update that extends a removal before the removal's move has reached
`final_depth` (DEP-23 §1).

## Limits

- **Liveness of a recorded move.** Keys sign a move's rungs after its record is final (DEP-03
  §Rotation ordering). Keys of the spent vault that then refuse are provable
  (`VaultSignatureRefusal`), but no proof moves a vault without `T` signatures (DEP-23 §Limits).
- **Answers need a relay.** A challenge lapses only if no answer reaches the judge in `w` blocks. A
  relay that censors answers for that long, while every honest holder of the answer is cut off from
  every relay the judge reads, convicts honest signers. A later answer still rebuts the proof for
  every verifier that has not yet acted on it, and undoes no removal signed before it was seen
  (§Spend challenge, *An answer that comes late*).

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (DisputeEnter, QuorumRemoval, QuorumChallenge fields)
- [DEP-03](DEP-03.md): On-chain transactions (rotation, fee ladder, anchor)
- [DEP-04](DEP-04.md): Peer messaging (Kind 9101 fraud proof, Kinds 9111 and 9112 challenge and answer)
- [DEP-05](DEP-05.md): Quorum and collateral
- [DEP-09](DEP-09.md): Transfers (nonce field used for proof embedding)
- [DEP-10](DEP-10.md): Payment channels (cosigned offers/invoices as evidence)
- [DEP-19](DEP-19.md): Causal visibility
- [DEP-23](DEP-23.md): Removal, succession, and how each proof reads
