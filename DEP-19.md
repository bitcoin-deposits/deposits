# DEP-19: Operator Inactivity and Proof Consolidation

Status: Draft

## Abstract

This document bounds depositor holds under operator silence by a negotiated block
count rather than by `quorum_expiry`; merges the two non-conformance proof types into
one whose accused may be any signer of a bad update; states the duty of a quorum's
keys to act on proofs wherever they arise; generalises the DEP-12 service clock to
causal visibility; and makes co-sign refusal provable. It does not change
the on-chain script.

## Motivation

The protocol's first goal is deposit stability. Its proofs cover misbehaviour but not
absence. When an operator stops publishing, depositors would otherwise wait for
`quorum_expiry`, the end of the rotation cycle, even when the vault's keys are live
and could move the vault at once. Modelled over a 2016-block cycle, that hold averages
about eight days and reaches two weeks at the 95th percentile regardless of member
reliability. With an inactivity trigger of 144 blocks and live keys, the same hold is
about two days (simulated over member liveness 60–95%).

Separately, DEP-05 promises that misbehaving as a co-signer is slashable on the
member's own ledger, but no DEP proof type names a co-signer as the accused, and no
DEP states a duty for the member's own quorum to act. The reference implementation
carries `NonConformingCosignature` and `Equivocation` types that the DEPs lack.

## Specification

### 1. Inactivity parameter

`QuorumAddMember` (DEP-02) gains a field:

| Type | Name | Size | Description |
|---|---|---|---|
| TBD | inactivity_blocks | 4 | Blocks without a co-signed update after which the quorum may remove the operator as inactive |

The strictest (smallest) value across active members applies, as for the other
timing parameters in DEP-05 §Member Terms. Suggested default: 144. `QuorumBegin`
records the effective value alongside `quorum_expiry`.

The operator can always break silence: `FeeCollect`, a self-transfer from any
deposit they control, or any establishment operation. A ledger whose operator holds
no deposit and has nothing to collect MAY append a no-op update (a `Batch` of zero
operations, DEP-02 disc 90) for this purpose. Silence is therefore unambiguously the
operator's choice.

> **Conflict with DEP-02, unresolved.** DEP-02 §Batch refuses a `Batch` of zero operations,
> and both implementations refuse to decode one, so the heartbeat above cannot be built today.
> Allowing it changes what deployed nodes decode. Until this draft settles on a heartbeat
> (an empty batch under a new ruleset, or an operation of its own), DEP-02 stands.

### 2. Removal for inactivity

Once the ledger has had no update co-signed to its requirement for `inactivity_blocks`,
the vault's keys MAY remove the operator: a `QuorumRemoval` with `vacate_reason` 2 and
`vacate_height` the `block_height` of the last co-signed update (DEP-23 §5, check 3).
Its move is built like any removal's (DEP-23 §6). The operator's stake returns to the
operator, the ledger is vacant, and a later block draws the member that operates it next
(DEP-23 §7–8). Nothing propagates cross-ledger: silence is not a fault.

### 3. Absence is attested, not proven

Absence is not provable from a chain alone. The `T` signatures on the removal are the
evidence: each signer states that its replica holds no update of the ledger, co-signed
to its requirement, above `vacate_height`. A signer MUST query at least two relays
before concluding absence. A false claim of inactivity needs `T` of the vault's keys,
which could already freeze the ledger by withholding their signatures.

The removal pays none of its signers and removes no key: `removed_keys` holds only
keys with a proof against them (DEP-23 §5). A key that is merely unreachable stays in
the vault.

### 4. Resumed activity

An operator who resumes before a removal is recorded simply continues: a co-signed
update above `vacate_height` makes check 3 fail, and no key signs the removal. Once a
removal is final, a key that signed it MUST NOT cosign an update of that ledger that
does not extend it (DEP-23 §4).

A key that signs a removal for inactivity while its own cosignature stands on an
update of that ledger above `vacate_height` has signed a record that fails check 3.
That is a punitive `NonConforming` proof (§5) against that key.


### 5. Consolidated non-conformance proof

`NonConformingUpdate` and the implementation's `NonConformingCosignature` are
replaced by a single punitive type, `NonConforming`, with evidence:

- `fault_ledger_id` and the offending signed update
- `accused_pubkey`, which MUST appear on the update as `operator_id` or in
  `cosignatures`
- the rule violated, as a discriminant from DEP-05 §Co-Signer Obligations, DEP-11,
  or DEP-16 §fraud proofs

The proof MAY be presented against any ledger the accused operates. `ledger_id` in
the proof names the ledger whose quorum is asked to act, which need not be `fault_ledger_id`.
Presenting the proof on a ledger the accused merely co-signs for has no effect; the
accused's stake is on the ledgers they operate.

A separate punitive type, *unauthorised vault spend* (DEP-06 `UnauthorizedVaultSpend`, wire type 10), names every
witness signer of a vault spend that is not the move of a record on the spent ledger
(DEP-23 §4, §10). `NonConforming` covers signed ledger updates; `UnauthorizedVaultSpend`
covers on-chain spends. Both may be presented against any ledger the accused
operates.

`Equivocation` (two operator signatures at one sequence) is NOT a proof type. DEP-02
requires the operator to sign after collecting the threshold, so two canonical
updates at one sequence imply a member who co-signed both, which is a `NonConforming`
fault of that member. Two operator-signed updates without a majority are both
non-canonical and harm no one. Implementations MAY surface such pairs as a
reputational signal.

### 6. Duty to act on proofs (DEP-11 amendment)

DEP-11 §Proofs is amended. A member or standby is derelict if, within
`dispute_response_blocks` of a valid punitive proof becoming causally visible to
them, they have not recorded a `DisputeEnter` carrying it on their own declared
ledger (DEP-23 §5, "Where a proof is entered"). "Causally visible"
means the proof hash is embedded on a ledger whose state the member has since
referenced in a `member_ledger_hash`, on any ledger.

This applies equally when the accused is the operator of a ledger the member serves and the
fault occurred elsewhere (`fault_ledger_id ≠ ledger_id`). Cross-ledger contagion is
thereby a duty with the same dereliction proof as local evidence, not a permission.

**Disclosure and proof.** A key that holds a proof enters it: its `DisputeEnter`, on its own
declared ledger, carries the proof (`fraud_proof`, DEP-02). Its next cosignatures carry a tip
that reaches that update, which starts the same clock for every key that cosigns alongside it.
A co-member is provably derelict only if it cosigned an update of the defrauded ledger with a
`member_ledger_hash` that reaches the proof (so it had seen it), and then signed an update of
its own declared ledger at least its own `dispute_response_blocks` later, by that ledger's
heights, without a `DisputeEnter` of its own. The proof is DEP-06 `DisputeDereliction` as DEP-23
§10 reads it: the window is judged by what the accused's own signatures reach, never by a
height someone else wrote. When the original proof is of an uncredited migration, the window is longer by the
accused's own `service_response_blocks` (DEP-06 §The migration, *A late credit answers*; vector
`migration_dereliction.json`). A member that stops cosigning a defrauded ledger altogether cannot be
proven derelict this way, but it is then also not extending the fraud.

That the accused has not entered the proof is known only to whoever heard its `DisputeEnter`. So a node MUST
publish the updates it signs in events (Kind 9100) signed by its operator key (DEP-04 §Wallet trust path,
step 1), as it does its challenge answers, and before it reports a key, and before it accepts such a report, a
node MUST ask the relays for the updates of the accused's declared ledger published under the accused's key,
and know that they finished (DEP-04 §A ledger's updates on its relays, *A read that must be whole is by
name*: what the accused heaps on top hides only its own, and holds off no verdict). Until they have, it
reports nobody and the report has no verdict. It SHOULD ask for everyone else's as well, since anyone may have
published the accused's `DisputeEnter`; that read may be cut short, or any friend of the accused could hold
off every verdict. (Found 2026-12-17: a member that was away when another entered reported it, and a judge
that was away accepted that.)

**The window is the judge's own (2026-12-17; proposed decision 47).** That the accused saw the disclosure is
what the proof says: it cosigned an update dated after a height the discloser signed. An operator that signs a
second update beside an old one and shows it to one member, which signs a `DisputeEnter` on it dated back and
shows nobody, convicted every other member of the quorum of sitting it out, one that disputed the moment it heard
included. So a verifier that finds nothing else wrong with a dereliction proof has no verdict on it before a block
`T` of its own chain, as for a lapsed vault-spend proof (DEP-06 §Spend challenge, "The window is the judge's
own"):

- it publishes the original proof (Kind 9101) and the disclosure (Kind 9100) as soon as it has got that far,
  and `T` is its tip then plus the accused's window above (its own `dispute_response_blocks`, longer for an
  uncredited migration). If it could publish them nowhere, no window has begun, and it tries again;
- there is one `T` for an accused member and an original proof, whichever copy of the dereliction proof, or
  whichever disclosure, brought it up: set once and kept across a restart;
- meanwhile it MUST NOT enter a dispute, arm or sign a confiscation on the dereliction proof.

At `T` it asks again who acted and judges the proof afresh. A `DisputeEnter` or `DisputeArmed` of the accused in
the dispute answers it **at whatever height it was signed**, as long as no confiscation of the accused's vault has
confirmed: judges that heard of the proof at different blocks then reach the same verdict, and one that has
entered already sees its dispute come to nothing. A member that is accused of not disputing SHOULD send again
what it signed in that dispute, since an accusation is how it learns that its entry was lost, and if it signed
nothing, judge the original proof then. A truly idle member that disputes once accused is cleared: that is the
price of judges that agree. Vectors: `answer_by.json`, whose cases hold for this window as for the spend's, and
`dereliction_late.json`, read beside `dereliction.json`.

**Scope.** A derelict member is removed on every ledger it operates, as contagion removes a
signer (§5): one proof per ledger, each carried by a `QuorumRemoval` of that ledger's own quorum,
which forfeits that vault's stake (DEP-23 §5–6). Dereliction is the same breach of duty wherever
the member's collateral sits, and the deterrent the protocol relies on (an exposed key loses
every stake it runs) is the same.


### 7. Wallet exit triggers

Wallets SHOULD withdraw on any of: a quorum seated in a smaller shape than at deposit
opening; a `QuorumBegin` past `quorum_expiry`; a removal of the operator, whatever its
`vacate_reason`; an `OperatorSeat` by a successor whose new quorum the wallet has not
evaluated.

### 8. Causal visibility and the service clock (DEP-12 amendment)

DEP-12 starts `service_response_blocks` at the `DeliveryEmbed` block. The DEP-06
"further" fallback, embedding on an unrelated ledger and waiting for propagation,
therefore never starts a clock. This section replaces the start rule.

A hash is **causally visible** to a pubkey at the first update, on any ledger, that
the pubkey signed (as operator or co-signer) and whose causal chain (DEP-06
§Broadcast) reaches the embed. For a `DeliveryEmbed` on a member's ledger this is
the target operator's next co-signed update carrying that member's advanced
`member_ledger_hash`, as today. For an embed elsewhere it is whenever the chain
arrives.

`service_response_blocks` starts at the `block_height` of the update that made the
request hash causally visible to the target operator, not at the embed. The
censorship proof (DEP-12 §Censorship Proof Construction) cites that update as the
causal link and a later operator-signed update past the deadline as the breach.

Consequences: a wallet may embed on any ledger it can reach; a member's refusal to
embed (DEP-12 §Incentives) is no longer a hard block, only a delay proportional to
the path length; and the same definition serves §6 and §9 below.

### 9. Provable co-sign refusal (DEP-05 / DEP-11 amendment)

Withholding co-signatures is not observable today (DEP-11 §Co-signing: "not
protocol-enforced"). A majority that withholds freezes a healthy ledger without
evidence. This section makes *active* withholding provable; fully
silent members are handled by §1–4 on their own ledgers.

**Proposal signature.** Before collecting co-signatures, the operator signs the
update as a proposal:

    tag = SHA256("deposits/propose")
    digest = SHA256(tag || tag || cosign_data)

with `cosign_data` as in DEP-02 §Signing. The proposal is published as a Kind
9108 event. It carries no `member_ledger_hash` and is not an update; it commits the
operator to the content at that sequence.

**Embedding.** The operator, or anyone, may embed `SHA256(proposal)` on any ledger
(§9). For a member `M`, visibility is normally achieved by embedding on a ledger
operated by one of `M`'s own quorum members: `M`'s next update as operator carries
that member's hash and `M`'s signature.

**`cosign_response_blocks`.** A new `QuorumAddMember` field, strictest wins,
suggested default 72. Within that many blocks of a proposal becoming causally
visible to `M`, `M` MUST do one of:

- co-sign the proposal (the update then proceeds normally), or
- publish a signed `CosignRefusal` (Kind 9109) over the proposal hash citing a
  rule discriminant from DEP-05 §Co-Signer Obligations, DEP-11, or DEP-16.

**Proofs.** Two new punitive proofs, both under `NonConforming` (§5) with the
member as accused:

- *Silent withholding*: the proposal was causally visible to `M` at block `v`; `M`
  signed some update at `block_height ≥ v + cosign_response_blocks`; no
  co-signature by `M` on that sequence and no `CosignRefusal` exist. Verifier queries
  at least two relays before concluding absence.
- *Unfounded refusal*: `M`'s `CosignRefusal` cites a rule that the proposal does
  not violate when applied to the public ledger state at `previous_hash`.
  Validity is deterministic, so any verifier can check it.

A refusal citing a rule the proposal *does* violate is conforming and is also the
operator's fault, provable as `NonConforming` against the operator if the proposal
was published (the operator proposed a bad update). Operators therefore SHOULD
propose only what they expect to pass.

**Limits.** A member who signs nothing anywhere is not "active" and cannot be
derelict; such a member is losing their own ledgers under §1–4 at
`inactivity_blocks`. A majority that both withholds here and lets their own
ledgers lapse pays with every ledger they operate, which is the collateral web
working as intended. The freeze itself still lasts until the inactivity trigger
(§1) lets the vault's keys remove the operator (§2), which pays none of them.

### 10. Quorum composition

Trust cannot be specified, and no proof rests on who is seated. How an operator
SHOULD choose its members and standbys, what a key SHOULD check before it signs a
rotation, and what a wallet SHOULD read from a quorum are DEP-23 §12.


### 11. Parameters summary

| Parameter | Where | Default |
|---|---|---|
| `inactivity_blocks` | QuorumAddMember, QuorumBegin | 144 |
| `cosign_response_blocks` | QuorumAddMember, QuorumBegin | 72 |
| Proposal kind | Nostr | 9108 |
| CosignRefusal kind | Nostr | 9109 |
| `NonConforming` discriminant | FraudProofType, replaces two | TBD |

## Rationale

Sections 8 and 9 reuse one idea: a hash becomes binding on a pubkey when that
pubkey signs anything downstream of it. DEP-12 already relies on this for operators;
extending it to members costs one proposal signature per update and one optional
refusal message, and turns the only unobservable majority attack into a provable
one for any member who remains active anywhere.

The inactivity path adds no on-chain surface: an inactive operator is removed by the
same record and the same move as any other (DEP-23 §5–6). Its cost is one new
operation field. Its benefit is that the depositor hold under silence becomes a
negotiated parameter, and the rotation interval can be lengthened to save on-chain
fees without lengthening holds.

Consolidating the non-conformance types makes the accused a free field rather than
a property of which ledger the update sits on, which is what cross-ledger removal
needs. Dropping equivocation removes a trigger that punishes an act with no victim.

Section 6 turns the "web of collateral" from a description into a rule: every
punishable party is punished by a quorum that has both a reward and a duty.

## Related DEPs

- DEP-02 (QuorumAddMember field), DEP-05 (member terms, lifecycle), DEP-06 (proof types),
  DEP-11 (obligations), DEP-12 (causal visibility via embeds), DEP-23 (removal).

## Open questions

1. Should `inactivity_blocks` be allowed below `service_response_blocks`? A censored
   wallet's proof needs the operator to keep signing; an operator who goes silent to
   dodge a censorship proof should hit the inactivity trigger no later than the
   censorship deadline. Suggest requiring `inactivity_blocks ≤ service_response_blocks`.
2. Whether the no-op `Batch` heartbeat should be fee-free for co-signers or count as
   an operator action for compensation purposes.
3. §9 makes proposals public before they are canonical. Wallets MUST ignore
   proposals for balance purposes; relays will carry more traffic. Whether proposals
   should be gift-wrapped to members and only the *hash* published is a privacy vs.
   verifiability trade-off left open.
4. §9 lets an operator generate dereliction pressure by proposing at a high rate.
   `cosign_response_blocks` bounds the response time, not the count; a per-block
   proposal cap or a fee to the member per proposal may be needed.

