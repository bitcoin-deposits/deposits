# DEP-02: Ledger State Model

## Abstract

This document specifies the wire format, hash chain structure, and signing protocol for Bitcoin Deposits ledger updates. A ledger is an append-only chain of signed updates, cooperatively maintained by an operator and a quorum of co-signing members.

## Notation

- All multi-byte integers are big-endian unless stated otherwise
- `||` denotes concatenation
- `SHA256()` is the SHA-256 hash function
- `[N]` denotes a fixed-length byte array of N bytes
- Amounts are in millisatoshis unless stated otherwise

## TLV Encoding

All structures use Type-Length-Value encoding with BigSize varints, compatible with the Lightning Network TLV format (BOLT #1).

### BigSize

| Value Range | Encoding |
|---|---|
| 0x00..0xfc | 1 byte |
| 0xfd..0xffff | 0xfd followed by 2 bytes |
| 0x10000..0xffffffff | 0xfe followed by 4 bytes |
| 0x100000000..0xffffffffffffffff | 0xff followed by 8 bytes |

### TLV Record

    [BigSize: type] [BigSize: length] [length bytes: value]

Records are ordered by type number. All current field types are even. Odd types are reserved for future forward-compatible extensions that unknown implementations may safely ignore.

## Signed Ledger Update

The event content is a base64-encoded TLV stream:

| Type | Name | Size | Description |
|---|---|---|---|
| 0 | operator_id | 33 | Operator's compressed secp256k1 pubkey |
| 2 | ledger_id | 32 | Ledger identifier hash |
| 4 | sequence_number | 8 | Monotonically increasing sequence (u64 BE), at most 2^64 - 2 (below) |
| 6 | previous_hash | 32 | Chain hash of the previous update |
| 8 | message | variable | Inner operation (TLV-encoded) |
| 10 | block_height | 4 | Block height at creation (omitted when 0) |
| 12 | block_hash | 32 | Block hash at creation (omitted when all zero) |
| 20 | operator_signature | 64 | Schnorr signature from operator |
| 22 | cosignatures | variable | Majority cosignature list (see Cosignatures below) |

`current_hash` is derived by the receiver (see Hash Chain).

Every field except the signatures is signed (see Signing): `ledger_id`, `block_height` and
`block_hash` are part of `cosign_data`, so no one can move an update to another ledger or
another height without invalidating its signatures. An absent `block_height` or `block_hash` is
signed and hashed as zero; encoders MUST omit a zero value and decoders MUST reject an explicit
zero, so that every update has exactly one encoding. Types 14, 16 and 18 (the pre-majority
single-cosignature format) are retired; decoders MUST reject them.

The highest `sequence_number` is 2^64 - 2: decoders MUST reject an update at 2^64 - 1, whoever signed
it. No update can follow one there, and a reader that computes the next sequence would leave the
range (2026-12-17). The same holds where an operation names a sequence: decoders MUST reject one whose
`last_valid_sequence` (DisputeEnter) or `sequence_number` (InvoiceCredit, InvoiceLock, InvoiceFail,
InvoiceFulfill) is 2^64 - 1, since no update stands there. A request whose `ledger_sequence` is not a
number from 0 to 2^64 - 2 MUST be refused (`consent_request`, `acquisition_sign`): "ledger_sequence is no
sequence". Nothing a reader does may take work in proportion to a `sequence_number`: anyone
signs an update at any of them. Vector: `sequence_bounds.json`.

### Block height and hash

*Rules of `anchor-ladder-v5` (DEP-18): under an earlier ruleset, or before a ledger has one, neither a decreasing height nor a missing block hash is non-conforming.*

An update is dated by its signed `block_height` alone. Along a ledger's chain heights are
non-decreasing: an update whose `block_height` is below its predecessor's is a
`NonConformingUpdate` (DEP-06); an equal height is fine, since many updates share a block. Every
update carries a `block_hash`, 32 bytes and not all zero, naming the block its operator saw at
that height; an update without one is a `NonConformingUpdate` too. The hash is **never judged
against any node's chain**: a block reorganised out is not a fault, no conformance rule reads it,
and no deadline or proof resolves it to a height. Every deadline and every proof that dates an
update (DEP-06) reads its signed `block_height`.

An operator never signs a `block_height` above the best tip it has seen. After a reorganisation
lowers its tip below its last update's height, it keeps signing at that height (and that update's
hash) until its tip passes it.

Without the first rule an operator could date an update in the past (a lower height) to dodge a
deadline; without the second it could omit the hash, which a verifier once needed to date the
update. Vector: `header_conformance.txt`.

### Cosignatures (Tag 22)

Tag 22 contains one or more cosignature entries concatenated as length-prefixed records. Each entry is:

    [u16 BE: entry_length] [entry_length bytes: cosig_entry]

Each `cosig_entry` is:

| Offset | Size | Field |
|---|---|---|
| 0 | 33 | cosigner_pubkey (compressed secp256k1) |
| 33 | 64 | cosign_signature (Schnorr BIP-340) |
| 97 | 32 | member_ledger_hash (cosigner's ledger tip) |

Total entry size: 129 bytes. Entries MUST be sorted by cosigner_pubkey (lexicographic on serialized bytes). Each cosigner MUST appear once, by x: an update with two entries whose keys have the same x-coordinate, be they the same 33 bytes or the two parity forms, is not authentic and is refused before anything is read from it (review 2026-12-23: one implementation held such an update and the other did not; vector `cosigner_twice.json`). This ensures deterministic hashing. Decoders MUST either reject unsorted input or canonicalize it before verifying `current_hash` and the operator signature — otherwise a malicious sender can reorder entries to produce a distinct but otherwise-valid hash for the same logical cosignature set, enabling signature malleability.

After `QuorumBegin`, updates MUST carry the cosignature threshold specified in DEP-05 §Lifecycle for the operation's class and the lifecycle tier at the update's `block_height`. Within the active period (`block_height < quorum_expiry`) this resolves to `floor(n/2) + 1` cosignatures from distinct quorum members (where n is the quorum size) — strict majority — for every operation. Past `quorum_expiry`, only establishment operations (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`) remain cosignable and their required threshold cascades through the tiers in DEP-05 §Lifecycle; updates carrying any other op type past `quorum_expiry` are non-conforming regardless of cosignature count.

## Hash Chain

    current_hash = tagged_hash("deposits/update/v2",
        cosign_data
        || n (2 bytes LE)
        || for each cosig entry (sorted by pubkey): member_ledger_hash || cosign_signature)

    chain_hash = SHA256(current_hash (32 bytes) || operator_signature (64 bytes))

with `cosign_data`, `tagged_hash` and `n` (the number of cosignature entries) as in Signing.

The operator signs the content and all co-signatures (see Signing). Their signature is folded into `chain_hash`, which becomes the next update's `previous_hash`. All signatures are committed to the chain without circularity.

After `QuorumBegin`, the cosig entries are mandatory at whatever threshold DEP-05 §Lifecycle prescribes for the operation type and tier — omitting them entirely, or providing fewer than the prescribed count, leaves the update without effect: a replica MUST NOT apply it, a cosigner MUST NOT build on it, and a reader MUST NOT act on it (§Co-signing, What a replica takes). It is refused, not accused. Falling short of the threshold is not a `ConformanceViolation`, and an update that only falls short is not a `NonConformingUpdate`: it changed no one's state, and the count that is short depends on the tier at the update's `block_height`, which an operator near a tier boundary can honestly misjudge. It is evidence against the operator only together with another update the operator signed for the same sequence (`Equivocation`, DEP-06), or if the operation it carries itself breaks a rule. Before quorum establishment, cosig entries are omitted on all updates **except the first `QuorumBegin`**, which MUST carry cosignatures from `floor(n/2) + 1` of the members staged via prior `QuorumAddMember` operations (n = `len(next_quorum_members)` at the point the update is applied). Decoders MUST reject a first `QuorumBegin` that lacks this majority. Without the rule, the operator could unilaterally transition to Active with a fabricated member list or a reserves outpoint that doesn't actually exist on-chain. See DEP-05 §QuorumBegin for the full rule and DEP-03 §QuorumBegin for the on-chain verification obligation cosigners must discharge before signing.

The first update (sequence 0) has `previous_hash` = `[0; 32]`.

**Sequence.** Every update's `sequence` MUST be its predecessor's plus one. An operator-signed update
whose `previous_hash` is the chain hash of the update at sequence k but whose `sequence` is not k + 1
(a *skip*, or a *rewind*) is a `NonConformingUpdate` (DEP-06), provable from the update and the
ledger's chain without cosignatures; a replica that receives one MUST treat it as that fault and
dispute, not as a gap to backfill. An update whose `previous_hash` names no update the replica holds
is a *gap*: the replica fetches the missing updates, and the update is not by itself fraud (DEP-06 §5).

**Publication.** The operator MUST publish every update to its relays (DEP-04), including `LedgerOpen`
(sequence 0): members identify the ledger's original operator from it, and a dispute cannot be
confiscated without it.

## Signing

All protocol signatures use Schnorr (BIP-340). On-chain transaction signatures follow bitcoin consensus rules separately.

    tagged_hash(tag, data) = SHA256(SHA256(tag) || SHA256(tag) || data)

    cosign_data = sequence_number (8 LE)
               || ledger_id (32)
               || block_height (4 LE)
               || block_hash (32)
               || previous_hash (32)
               || len(message) (4 LE)
               || message

`block_hash` is in Bitcoin's internal byte order, as it appears in a block header: the reverse
of the hex that `bitcoind` displays.

`cosign_data` covers every field of the update except the signatures. An update's
`ledger_id` is otherwise signed by no one, and one key may operate several ledgers: were it
outside the signature, anyone could republish an operator's update from one of its ledgers as
an update of another, where it would look like equivocation or a chain break. `block_height`
decides the lifecycle tier and so the cosignature threshold (DEP-05 §Lifecycle); were it outside
the signature, anyone could move an honest update past `quorum_expiry`. The length prefix keeps
the end of `message` from being read as the start of what follows it.

Every rule that reads a height reads the update's signed `block_height`, never the judge's own
tip: the lifecycle tier and threshold (DEP-05), exit settlement and its cutoff window (DEP-20
§3), expiry releases, dormancy and migration deadlines, and each operation's `expiry` and nonce
window. A cosigner checks a proposed update there, a replica folds it there, and a verifier
judges a `NonConformingUpdate` there. The judge's tip enters only as a bound: a cosigner
refuses a `block_height` more than 6 blocks below its own tip, below the ledger's latest, or more
than 6 above its tip; one up to 6 above its tip it waits for (its own view catching up) rather
than refusing. It never checks the `block_hash` against its chain (§Block height and hash).
A replica that folds at its own tip judges a different update from the one the quorum signed.
Its tip may lag or lead the update, so it would accuse an honest quorum (a cutoff "outside the
window", or an exit that has "expired") whose update every other replica accepts. Vector:
`exit_settlement.txt` case `judge_height`.

### Co-signing

Each quorum member independently signs the update content and their own ledger's tip:

    digest = tagged_hash("deposits/cosign/v2", cosign_data || member_ledger_hash)

`current_hash` is not signed directly — it incorporates the co-signatures themselves, so it cannot be known at signing time.

The operator collects the threshold of co-signatures specified in DEP-05 §Lifecycle (within the active period this is `floor(n/2) + 1`; past `quorum_expiry` it cascades through the tier schedule and only authorizes establishment operations) before finalizing the update. Each cosigner independently validates the operation against their local state replica and verifies chain continuity from their validated tip before signing.

**What a replica takes.** Anyone can publish under a ledger's tag. Before an update changes a replica's state, its stored history or a dispute decision, whichever way it came (the live subscription, a relay fetch, a catch-up, an import, `previous_updates`), the replica MUST check that its hash is its own, that the operator's signature verifies, that every cosignature it carries verifies, and that enough distinct members of the quorum signed for DEP-05 §Lifecycle at the update's `block_height` (a member's `DisputeEnter` and its own fork need none). The cosignatures are checked each, not only counted: the operator does not sign their `member_ledger_hash`, so a copy altered there keeps a valid operator signature under another `chain_hash`. An update that fails is passed over: it accuses no one, and it MUST NOT stop the replica from taking the genuine update at the same sequence. One the operator did sign, refused only for want of cosignatures, is still its word: with another it signed for that sequence it is an `Equivocation` (DEP-06), whichever came first and whether or not the replica could apply either. Vector: `update_acceptance.json`.

**A reader without a replica.** A wallet, a gateway or a tool that reads a ledger off a relay holds no validated tip to judge an update against, and a relay returns whatever anyone published under the ledger's tag (and ignores an author filter if it likes). Such a reader MUST build the chain before it takes anything from it: the `LedgerOpen` whose fields derive the ledger id, then, update by update, the one whose `previous_hash` is the last one's `chain_hash` and that a replica holding the chain so far would take (above), that was written by whoever could write it (the operator; a member that may dispute, for a `DisputeEnter`; a fork's author, on its fork; the custodian a `DisputeAcquire` names, after it), and that applies and breaks no rule. Where two updates qualify at a fork it follows the branch that carries a `DisputeAcquire`, else the longer (a branch is everything that continues it, so an acquire anywhere on it counts, whatever anyone published beside its updates below the acquire: one stranger's `DisputeEnter` there MUST NOT hide it; and only what qualifies counts towards a branch, so an acquire its signer could not have written there, or with no armed dispute below it, draws nobody, and no number of refused updates may end the search early), and steps around an update that fails as a replica passes it over. What is not on that chain is absent to the reader: it MUST NOT show it as the ledger's, and MUST NOT act on it (reveal a preimage against a lock, release goods against a credit, count a member as seated). The ledger's operator is the one that chain ends with. A node with a chain view takes a `DisputeAcquire` only when its own chain upholds it (DEP-06 "An acquire binds once its claim confirms"): a `DisputeEnter`, a `DisputeAcquire` and a `QuorumBegin` are one key's word, and anybody has a key. Vector: `stranger_custody.json`. A reader that cannot build the chain (the relay returns no `LedgerOpen` for the id, or not all of the chain) has proven only that each update was signed by the key it names; it MUST say that the ledger is unverified wherever it shows anything about it, and MUST NOT send a request that moves value on what an unverified ledger's responder says. Vector: `verified_chain.json`.

**What a tool may say of a ledger.** "Valid", "solvent", "undisputed" and the name of a custodian are statements a person acts on. A tool makes them from the chain above and from nothing read beside it: not from the highest sequence under the tag, from updates that merely link, from an advertisement, or from answers to a request, which anybody can send in any member's name. It MUST make none of them when the chain has an open end: the relay did not finish giving what it holds, or the ledger's operator signed an update that is not on the chain (a later one, or a second one at a sequence on it). Balances and solvency need every update; no shorter reading supports them. A dispute counts when the ledger's quorum seats its author. A relay can withhold an update that nothing it shows links to, so a tool says that no dispute *was shown*, and MUST NOT say from what relays return that it is safe to deposit. Every reading of a ledger names the same custodian, or none. Vector: `custodian.json`.

**A set anyone can add to.** The two rules above hold for every piece of code that reads a ledger's operator, vault, quorum, fork point or custody out of updates it did not validate one by one against a state, a judge of a confiscation included. Two things about such a set are easy to get wrong. *Sequence 0 is not the origin.* Anyone can sign an update at sequence 0 under any ledger's id; the ledger's first operator is the signer of the `LedgerOpen` whose fields derive the id (and who is the `operator_id` it names), and nothing may be picked out of the set by sequence, type or order of arrival before it is known to be on that operator's chain or its custodians'. *A hash does not name one update.* The parity byte of an update's `operator_id` is covered by no hash and no signature (BIP-340 signs for the x-only key), so a copy with it flipped has the same `content_hash` and `chain_hash`, and its signatures verify, yet it names a key nobody seated and every rule that asks who signed refuses it. A cosigner key's parity byte is covered only through the order of the cosignatures, which are sorted by the whole 33-byte key before `content_hash` and the operator's digest are taken: a copy with one flipped has the same hashes, and verifies, exactly where the flip leaves that order as it was (always for the only cosignature, never when the flipped key changes places with another), and otherwise it is no update at all. An implementation MUST NOT let such a copy stand in for the update: what it deduplicates, keeps or bans it identifies by the whole encoding, a refusal of one update at a `chain_hash` is not a refusal of another with the same hash, and no bound on how many updates it holds or steps around may be reachable with copies. A replica that holds the ledger SHOULD drop, on arrival, an update that names a seated key with the other parity byte. **Keys are compared by x.** Wherever parties are compared (who signed an update or a cosignature, an accused key, an armer, a voter, a seat, a manifest's entry, a custodian), two keys with the same x-coordinate are one party, whatever their parity bytes: a copy differing from an update only in a key's parity byte is the update it copies, by the same party, and never a second author, a second update or a second disputant. A reader keeps one of a set of such copies before anything reads the set, the one whose keys are in the form the ledger's own records give them (the `LedgerOpen`'s `operator_id`, the keys its operations seat), so no reader can pick the copy. A key that none of those records names is given its even form, and only in a set that holds the ledger's `LedgerOpen`: a part of a ledger (a window of sequences, a page, one update at a door) read with no record in hand that names a key leaves that key as it is written, since the part cannot know that the ledger names it in the odd form, and an update rewritten to the even form falls off an odd-keyed operator's chain (review 2026-12-23: a recorded ledger whose opener signs with an odd key, read three sequences at a time, lost all but its first update, and 18 recorded spends had no verdict); a copy in such a part stays a copy until a reading that holds the `LedgerOpen` restores it. The reader then judges in any order, and with any number of copies on the relay, exactly as without them (review 2026-12-22: one copy beside each recorded update changed recorded verdicts in both implementations). A fraud proof's `accused` is such a key: it identifies a party by x, and a proof that names it in the other form is the same proof for every purpose except its hash (DEP-06, *The accused is a party, not 33 bytes*). The form a reading gives a header key says whose the update is and nothing else: a key that goes into a script by its 33 bytes (the respectful confiscation's change is P2WPKH of the operator's key) is the one the ledger's operations name under their hash and signature, the `operator_id` of the `LedgerOpen`, then the `new_custodian` of the latest `DisputeAcquire` below the vault's `QuorumBegin`, as written there. A winner the ledger seats nowhere whose key is odd is read back under its even form, and it is custodian by x (a `DisputeAcquire`'s `new_custodian` and its signer are compared by x); its change is paid to the odd key its acquire names, read whole or in part (review 2026-12-23: one implementation took that winner's acquire as no custody change, the other took the custodian's key from the restored header and paid a different script). Nor may anything rest on which form that is. The records that name a key include updates nobody cosigned, so any one member, or an accused operator, can have every reader restore an honest party's header key to its other form; restoring only makes the copies of an update one, and a header key is still compared by x with every key an operation, a manifest or a proof names, the seats of a quorum and the cosigners counted against its threshold included, each party once (review 2026-12-23: one member's uncosigned `QuorumAddMember` naming the others in their other form cut every reader off at the ledger's first cosigned update, and with a late entry convicted an honest signer of a confirmed confiscation). Vectors: `reader_poison.json`, `key_forms.json`, `named_form.json`, `accused_form.json`, `acquirer_form.json`.

**A node and its own key.** Whoever writes a `QuorumAddMember`, a `QuorumBegin` or a `new_custodian` chooses the parity byte it names a party with, and the vault's scripts hold the x-only key: a party named in the parity its node does not use is seated all the same. A node therefore MUST recognise its own key by x wherever it looks for itself: among a quorum's members, a vault's keys, the armers, the reveals, as a fork's signer, a custodian or an accused. And because other rules count 33 bytes (a cosignature's key against the quorum's members, `new_custodian` against the disputant, a reveal against its armer), a node MUST write its key in the form the ledger names it: the first key with its x-coordinate among the ledger's operator, the members of its quorum in their order, then those staged for the next; its own key when none has it. That form is the key of its cosignature entry, the `operator_id` of what it signs on its dispute fork and its `new_custodian`, the `member_pubkey` of its lottery reveal, the `signer` of a vault signature it gives, and, once it is custodian, the operator key of its requests, offers and invoices. The secret is one and the same for a Schnorr signature. For ECDSA and for P2WPKH it is not: a payment to P2WPKH of the form the node was not started with (the change of a respectful confiscation, to a custodian so named) is spent with that 33-byte key in the witness and a signature by the secret negated, and a node MUST look for and sign such coins under both forms of its key. Vector `self_key_form.json`.

### Operator

    digest = tagged_hash("deposits/operator-update/v2",
        cosign_data
        || n (2 bytes LE)
        || for each cosig entry (sorted by pubkey): cosign_signature)

where `n` is the number of cosignature entries (0 before `QuorumBegin`). The operator signs after collecting the required majority of co-signatures. This seals the multilateral agreement — the operator's signature covers the content and all co-signatures.

**Implementer note.** A node SHOULD durably store an update it signs before publishing it, and MUST NOT sign a different update at a (ledger, sequence) it has already signed: one that publishes first and stores after can lose a published update in a crash and, on retry, sign another at that sequence under a later header, which is an equivocation (DEP-06). The same holds for every path that publishes, a retry of an earlier publication included: what a node sends is what it has stored, never an update held in memory alone.

### Versions

These are the v2 digests. Earlier digests (`deposits/cosign`, `deposits/cosign/v1`,
`deposits/operator-update/v1` and the untagged operator forms) left `ledger_id`, `block_height`
and `block_hash` unsigned. They are retired, not accepted alongside v2: a verifier that accepted
them would accept a relabelled or re-dated copy of any update they signed.

### Test vector

See `vectors/dep02-signing-v2.json`.

## Operations

The `message` field contains a TLV-encoded operation. Type 0 is always a 1-byte discriminant. Deposit operations authorize via the dep-16 descriptor language — `pk()` is the common case, but the calculus generalizes miniscript with state predicates, proof obligations, and operation-type routing. See DEP-16 for the full grammar and admission rules; DEP-17 for the canonical encodings the fraud-proof system replays against.

### Discriminants

| Disc | Operation | Category |
|---|---|---|
| 1 | LedgerOpen | Lifecycle |
| 60 | LedgerClose | Lifecycle |
| 12 | QuorumBegin | Quorum |
| 43 | QuorumAddMember | Quorum |
| 44 | QuorumRemoveMember | Quorum |
| 46 | QuorumJoin | Quorum |
| 47 | QuorumChallenge | Quorum (DEP-06 §Spend challenge) |
| 48 | QuorumChallengeAnswer | Quorum (DEP-06 §Spend challenge, decision 48: an answerer's dated record of its answer) |
| 48 | QuorumRemoval | Quorum (DEP-23 §5; `one-vault-v1` family only) |
| 49 | OperatorSeat | Quorum (DEP-23 §8; `one-vault-v1` family only) |
| 20 | DepositOpen | Deposits |
| 21 | DepositClose | Deposits |
| 23 | DepositKeyRotate | Deposits |
| 22 | FeeChange | Fees |
| 50 | FeeCollect | Fees |
| 30 | InvoiceCredit | Lightning |
| 31 | InvoiceLock | Lightning |
| 32 | InvoiceFail | Lightning |
| 33 | InvoiceFulfill | Lightning |
| 35 | OnchainCredit | On-chain |
| 36 | OnchainLock | On-chain |
| 37 | OnchainFail | On-chain |
| 38 | OnchainFulfill | On-chain |
| 70 | TransferLock | Transfers |
| 71 | TransferComplete | Transfers |
| 72 | TransferFail | Transfers |
| 54 | DisputeEnter | Dispute |
| 55 | DisputeAcquire | Dispute |
| 56 | DisputeYield | Dispute |
| 57 | DisputeArmed | Dispute |
| 80 | DeliveryEmbed | Delivery |
| 90 | Batch | Batch |
| 100 | ExitRequest | Settlement (DEP-20) |
| 101 | ExitCancel | Settlement (DEP-20) |
| 102 | DormancyNotice | Settlement (DEP-20) |
| 103 | DormancyAccept | Settlement (DEP-20) |
| 104 | LedgerWindDown | Settlement (DEP-20) |
| 105 | MigrationCredit | Settlement (DEP-20 §8.3) |
| 106 | ObligationRecord | Dispute (DEP-06 §Confiscation obligations) |

### Operation TLV Fields

#### Common

| Type | Name | Size |
|---|---|---|
| 0 | discriminant | 1 |
| 2 | amount | 8 |
| 36 | block_height | 4 |

#### Ledger

| Type | Name | Size | Used by |
|---|---|---|---|
| 56 | operator_id | 33 | LedgerOpen |
| 58 | reserves_id | variable | LedgerOpen, QuorumBegin, QuorumJoin |
| 62 | reserves_amount_msats | 8 | LedgerOpen, QuorumBegin (deposit capacity) |
| 82 | membership_expires | 4 | QuorumJoin |
| 84 | new_outpoint_txid | 32 | QuorumBegin |
| 86 | quorum_expiry | 4 | QuorumBegin (shortest member membership_until) |
| 42 | ledger_hash | 32 | QuorumBegin (tip hash committed at rotation) |
| 88 | collateral_amount_msats | 8 | LedgerOpen, QuorumBegin (security bond) |
| 90 | spending_txid | 32 | QuorumBegin |
| 92 | new_outpoint_vout | 4 | QuorumBegin |
| 96 | genesis_block | 4 | LedgerOpen |
| 6 | quorum_members | N*33 | QuorumBegin (concatenated 33-byte compressed pubkeys) |
| 276 | quorum_member_ledger_ids | variable | QuorumBegin (parallel to type 6, each entry `u8 len ‖ ledger_id_bytes`) |
| 278 | exit_cutoff_height | 4 | QuorumBegin (DEP-20 §3) |
| 280 | exit_outputs | variable | QuorumBegin (DEP-20 §3; repeated `deposit_id(16) ‖ amount_msats(8) ‖ vout(4)`) |
| 282 | splice_in_outpoint | 36 | QuorumBegin (DEP-20 §4; txid ‖ vout) |
| 284 | splice_in_amount_msats | 8 | QuorumBegin (DEP-20 §4) |
| 286 | protocol_version | variable | QuorumBegin (ruleset name, DEP-18), QuorumUpgrade, LedgerOpen (optional: the ruleset in force before the first QuorumBegin) |
| 316 | migration_manifest | variable | QuorumBegin (DEP-20 §8.3; repeated `deposit_id(16) ‖ amount_msats(8) ‖ annualized_msats(8) ‖ annualized_bps(2) ‖ frequency_blocks(4) ‖ u16 len ‖ descriptor`) |
| 288 | migration_receiver | 33 | QuorumBegin (DEP-20 §8.3; receiver operator pubkey) |
| 290 | migration_vout | 4 | QuorumBegin (DEP-20 §8.3) |
| 292 | reference_feerate_sat_vb | 4 | QuorumBegin (DEP-20 §8; sets `dormancy_amount_msats` for the next bucket) |

#### Settlement (DEP-20)

| Type | Name | Size | Used by |
|---|---|---|---|
| 200 | deposit_id | 16 | ExitRequest, ExitCancel |
| 2 | amount | 8 | ExitRequest |
| 300 | exit_address | variable | ExitRequest (scriptPubKey bytes) |
| 302 | expires_at_height | 4 | ExitRequest (optional) |
| 288 | nonce | 8 | ExitRequest, ExitCancel (DEP-17 replay protection) |
| 290 | expiry | 4 | ExitRequest, ExitCancel (DEP-17 signature expiry height) |
| 204 | witness | variable | ExitRequest, ExitCancel (descriptor satisfaction) |
| 304 | exit_request_id | 32 | ExitCancel (SHA256 of the ExitRequest operation's TLV bytes, DEP-20 §3) |
| 306 | rotation_height | 4 | DormancyNotice, LedgerWindDown |
| 308 | manifest_hash | 32 | DormancyNotice, DormancyAccept |
| 288 | migration_receiver | 33 | DormancyNotice |
| 338 | dormancy_accept | variable | DormancyNotice (the receiver's signed `DormancyAccept` update, DEP-20 §8.3) |
| 316 | migration_manifest | variable | DormancyNotice (the offered manifest; its SHA256 is `manifest_hash`) |
| 340 | premium_msats | 8 | DormancyNotice (DEP-20 §8.3; a multiple of 1000) |
| 342 | receiver_quorum_begin | variable | DormancyNotice (DEP-20 §8.3; the receiver's signed governing QuorumBegin update) |
| 344 | consumed_notice | 32 | QuorumBegin (DEP-20 §8.3; SHA256 of the consumed DormancyNotice's operation encoding) |
| 346 | source_notice_update | variable | MigrationCredit (DEP-20 §8.3), ObligationRecord (DEP-06) |
| 348 | source_qb_update | variable | MigrationCredit (DEP-20 §8.3), ObligationRecord (DEP-06) |
| 350 | confiscation_tx | variable | MigrationCredit (for an accept made before a custody change: the confiscation, DEP-06) |
| 352 | confiscation_txid | 32 | DisputeAcquire (optional; the confiscation the custody change follows) |
| 354 | source_ledger_id | 32 | DormancyAccept (optional in the encoding, required of a new one since 2026-12-16: DEP-20 §8.3; the source ledger, so members can find its notice) |
| 356 | uncredited_proof | variable | ObligationRecord (DEP-06; the UncreditedOnchainPayment proof JSON, payment form) |
| 358 | rotation_rungs | variable | QuorumBegin (DEP-03 §Fee ladder; repeated txid(32), rung 0 first, internal byte order) |
| 375 | max_op_expiry_blocks | 4 | QuorumBegin (odd, optional; DEP-05 §Operation expiry window: the most blocks past an update's `block_height` its depositor-signed operation's `expiry` may reach and still oblige a member to cosign. Absent: no window) |
| 360 | challenged_ledger_id | 32 | QuorumChallenge (the ledger whose vault was spent) |
| 362 | challenged_txid | 32 | QuorumChallenge (the spend, internal byte order) |
| 364 | challenged_anchor | 32 | QuorumChallenge (the spend's anchor `H`, DEP-03 §On-Chain State Anchor) |
| 360, 362, 364 | as QuorumChallenge | 32 each | QuorumChallengeAnswer (the challenged spend) |
| 376 | challenge_answer | variable | QuorumChallengeAnswer (repeated u32 BE length then the answering update's TLV, in order. At least one and at most 64 updates, and at most 250000 bytes of them together: checked at decode and in the fold, and a record outside them is refused. 64 is what a judge reads of one key's answers to a spend; 250 kB is where a judge may stop at one answer, the largest on record being 98 kB (DEP-06 §Spend challenge). Vector `answer_excuse.json`) |
| 310 | offer_event_id | 32 | DormancyAccept (Kind 9110 event id) |
| 312 | accepted_total_msats | 8 | DormancyAccept |
| 300 | exit_address | variable | DormancyAccept (the receiver's funding scriptPubKey) |
| 302 | expires_at_height | 4 | DormancyAccept |
| 200 | deposit_id | 16 | DormancyAccept (optional: the receiver's deposit credited the premium) |
| 314 | min_collateral_bps | 2 | QuorumAddMember (DEP-05 §"Collateral floor"; optional, basis points of the vault) |
| 318 | dormancy_blocks | 4 | QuorumAddMember (DEP-20 §8; optional, the largest staged value applies, default 26280) |
| 332 | dormancy_notice_blocks | 4 | QuorumAddMember (DEP-20 §8; optional, the largest staged value applies, default 2016) |
| 336 | dormancy_outputs | variable | QuorumBegin (DEP-20 §8.2; repeated `deposit_id(16) ‖ amount_msats(8) ‖ vout(4)`) |

#### Deposits

| Type | Name | Size | Used by |
|---|---|---|---|
| 16 | invoice | variable | DepositOpen (BOLT11 string, optional) |
| 18 | cosigner_sig | 64 | DepositOpen (co-signer guarantee, optional) |
| 24 | deposit_pubkey | 33 | DepositOpen |
| 200 | deposit_id | 16 | DepositOpen, DepositClose, FeeChange, DepositKeyRotate, FeeCollect |
| 202 | descriptor | variable | DepositOpen (a DEP-16 descriptor; must be valid, DEP-16 §descriptor validity) |
| 204 | witness | variable | TransferLock, DepositKeyRotate (nested) |
| 208 | new_descriptor | variable | DepositKeyRotate (must be valid, DEP-16 §descriptor validity) |
| 232 | receive_requires_sig | 1 | DepositOpen |

#### Fees

| Type | Name | Size | Used by |
|---|---|---|---|
| 12 | fees | variable | DepositOpen (nested FeeStructure) |
| 20 | new_fees | variable | FeeChange (nested FeeStructure) |
| 226 | transfer_fees | variable | DepositOpen (nested TransferFeeSchedule; absent = DEP-07's default, 2 msat + 20 bps) |
| 244 | fee_change_after_blocks | 4 | DepositOpen |
| 246 | fee_change_notice_blocks | 4 | DepositOpen |
| 248 | fee_change_limit_bps | 2 | DepositOpen |
| 250 | effective_block | 4 | FeeChange |

#### Transfers

| Type | Name | Size | Used by |
|---|---|---|---|
| 210 | nonce | 32 | TransferLock |
| 212 | source_deposit_id | 16 | TransferLock |
| 214 | destination_deposit_id | 16 | TransferLock |
| 216 | completion_script | variable | TransferLock (miniscript) |
| 218 | timeout_height | 4 | TransferLock |
| 220 | transfer_id | 32 | TransferLock, TransferComplete, TransferFail |
| 222 | block_hash | 32 | TransferLock |
| 224 | script_witness | variable | TransferComplete (nested) |
| 228 | fail_reason | 1 | TransferFail (1=timeout, 0=reserved) |

#### Lightning

| Type | Name | Size | Used by |
|---|---|---|---|
| 14 | payment_hash | 32 | InvoiceCredit, InvoiceLock, InvoiceFulfill |
| 26 | invoice_id | variable | InvoiceCredit |
| 28 | sequence_number | 8 | InvoiceCredit, InvoiceLock, InvoiceFulfill |
| 30 | payment_id | 32 | InvoiceCredit, InvoiceLock, InvoiceFulfill |
| 34 | preimage | 32 | InvoiceFulfill |
| 221 | fee | 8 | InvoiceLock (optional, odd tag) |

The InvoiceLock `fee` (tag 221, odd → optional) is the operator's fee budget in
msats charged on top of `amount` for paying the invoice — the LN routing reserve
plus the operator's service margin. When present it is bound into the dep-16
operation preimage (an extra `fee` arg on the spend op — see DEP-16/DEP-17) so the
depositor authorizes it and the operator cannot inflate it. Absent (legacy locks)
the preimage is byte-identical to a pre-fee InvoiceLock, so existing signatures
stay valid. See DEP-10 §"Operator-direct pay" for the settlement model.

#### On-chain

| Type | Name | Size | Used by |
|---|---|---|---|
| 66 | txid | 32 (an OnchainCredit's: internal byte order) | OnchainCredit, OnchainFulfill |
| 68 | vout | 4 | OnchainCredit |
| 70 | destination_address | variable | OnchainLock, OnchainFulfill |
| 72 | withdrawal_id | 32 | OnchainLock, OnchainFail, OnchainFulfill |
| 74 | funding_address | variable | OnchainCredit |

#### Quorum

| Type | Name | Size | Used by |
|---|---|---|---|
| 44 | quorum_member | 33 | QuorumAddMember, QuorumRemoveMember |
| 46 | quorum_member_sig | 64 | QuorumBegin |
| 48 | operator_sig | 64 | QuorumBegin |
| 114 | member_ledger_id | variable | QuorumAddMember, QuorumJoin |
| 234 | min_fee_bps | 2 | QuorumAddMember |
| 236 | min_fee_fixed | 8 | QuorumAddMember |
| 238 | max_fee_period | 4 | QuorumAddMember |
| 242 | membership_until | 4 | QuorumAddMember |
| 252 | dispute_response_blocks | 4 | QuorumAddMember |
| 254 | dispute_arm_blocks | 4 | QuorumAddMember |
| 256 | service_response_blocks | 4 | QuorumAddMember |
| 258 | max_transfer_timeout_blocks | 4 | QuorumAddMember |
| 262 | max_descriptor_bytes | 4 | QuorumAddMember |
| 264 | compensation_bps | 2 | QuorumAddMember |
| 266 | compensation_deposit_id | 16 | QuorumAddMember |
| 268 | compensation_frequency_blocks | 4 | QuorumAddMember |
| 376 | role | 1 | QuorumAddMember (DEP-23 §2: 0 member, 1 standby; required under `one-vault-v10`) |
| 377 | collateral_return | variable | QuorumBegin (odd, optional; DEP-23 §6: the script an absent operator's stake is returned to) |
| 378 | succession_max_msats | 8 | QuorumAddMember (DEP-23 §8.2: the most collateral the key will bring as successor; required under `one-vault-v10`) |
| 380 | removed_keys | N*33 | QuorumRemoval (concatenated 33-byte pubkeys, ascending; may be empty) |
| 382 | removal_proofs | variable | QuorumRemoval (a JSON array of DEP-06 proofs in their JSON form, UTF-8) |
| 384 | vacate_reason | 1 | QuorumRemoval (present when the operator is removed: 1 fraud, 2 inactive, 3 expired, 4 resigned) |
| 386 | vacate_height | 4 | QuorumRemoval (with 384, reasons 2 to 4) |
| 388 | uncredited | variable | QuorumRemoval (with reason 1; repeated `deposit_id(16) ‖ amount_msats(8)`) |
| 390 | quorum_standbys | N*33 | QuorumBegin, QuorumRemoval (the standbys, in the order they fill member seats; type 276 runs over type 6 and then this) |
| 394 | removal_hash | 32 | OperatorSeat (content hash of the vacating `QuorumRemoval`) |
| 396 | deciding_block_hash | 32 | OperatorSeat (header byte order) |
| 398 | deciding_block_height | 4 | OperatorSeat |

A `QuorumRemoval` also carries types 6, 42, 58, 62, 84, 88, 90, 92, 276 and 358 with their
`QuorumBegin` meanings, and MAY carry 282 and 284 (DEP-23 §§5 to 6). Its update's `operator_id` and
`operator_signature` are the recording vault key's, and an `OperatorSeat`'s are the drawn key's.
Cosignatures on a `QuorumBegin`, `QuorumRemoval` or `OperatorSeat` of the `one-vault-v1` family are by
vault keys, standbys included (DEP-23 §4).

#### Dispute

| Type | Name | Size | Used by |
|---|---|---|---|
| 100 | reason | variable | DisputeEnter |
| 102 | last_valid_sequence | 8 | DisputeEnter |
| 292 | anchor_block_hash | 32 | DisputeEnter (optional; `QuorumExpired` evidence) |
| 294 | anchor_block_height | 4 | DisputeEnter (optional; with 292) |
| 344 | fraud_proof_hash | 32 | DisputeEnter (optional; the DEP-06 proof hash the dispute acts on — DEP-19 §6 disclosure) |
| 345 | fraud_proof | variable | DisputeEnter (odd, optional; the DEP-06 JSON form of the broadcast proof whose hash is TLV 344, UTF-8. A disputant on a ledger under `grounded-arms-v7` MUST carry it with every punitive `DisputeEnter`, a member joining another's dispute the proof it cites: an arm counts only with grounds, DEP-03 §Eligibility) |
| 108 | new_custodian | 33 | DisputeAcquire |
| 110 | claim_txid | 32 | DisputeAcquire |
| 118 | armed_block | 4 | DisputeArmed |
| 120 | new_reserves_address | variable | DisputeAcquire |
| 112 | commitment_hash | 20 | DisputeArmed (HASH160) |
| 122 | target_reserves | variable | DisputeArmed |
| 366 | rearm_round | 4 | DisputeArmed (u32; DEP-06 Phase 4 re-arm round, absent = 1; strict-lottery-v8, provisional) |
| 367 | lost_to | 32 | DisputeYield (odd, optional; the txid of another participant's binding claim the yielder lost to. `yield-evidence-v9`: one of 367/369/371 is required, DEP-06 §"What a yield must say") |
| 369 | reestablished | 32 | DisputeYield (odd, optional; the `content_hash` of the `QuorumBegin` that re-established the quorum after the fork point) |
| 371 | excluded_by | 32 | DisputeYield (odd, optional; the txid of the confiscation or re-arm spend whose lottery the yielder armed for and is not in) |
| 373 | superseded_by | 32 | DisputeYield (odd, optional; the content_hash of the yielder's own later DisputeEnter of the same ledger, on a fork that never armed) |

Field IDs 106 (entropy_block_hash) and 116 (entropy_block_height) were used by an earlier entropy-block-based DisputeAcquire shape and are now retired. Selection moved to an on-chain Tapscript lottery (see DEP-03 §"Custody Lottery"); `claim_txid` records the on-chain spend that proves the script-determined winner.

#### Delivery

| Type | Name | Size | Used by |
|---|---|---|---|
| 270 | request_hash | 32 | DeliveryEmbed |
| 272 | target_ledger_id | 32 | DeliveryEmbed |
| 274 | target_operator | 33 | DeliveryEmbed |

#### Balance commitments (odd tags → optional)

| Type | Name | Size | Used by |
|---|---|---|---|
| 223 | balance_after | 8 | Every balance-touching op (see §Balance Commitments) — post-op `balance` of the op's primary deposit |
| 225 | locked_after | 8 | Same ops as 223 — post-op `locked_balance` of the op's primary deposit |
| 227 | dest_balance_after | 8 | TransferComplete — post-op `balance` of the destination deposit |
| 229 | dest_locked_after | 8 | TransferComplete — post-op `locked_balance` of the destination deposit |

All four are odd tags: unknown implementations skip them, and their absence
leaves the operation byte-identical to the pre-commitment encoding, so existing
signatures and hashes are unaffected. Semantics, the conformance rule, and the
`balance-commit-v4` activation gate are specified in §Balance Commitments below.

### Nested TLV: FeeStructure

| Type | Name | Size |
|---|---|---|
| 0 | annualized_msats | 8 |
| 2 | annualized_bps | 2 |
| 4 | frequency_blocks | 4 |

### Nested TLV: TransferFeeSchedule

| Type | Name | Size |
|---|---|---|
| 0 | fixed_msats | 8 |
| 2 | rate_bps | 2 |

## Batch (disc 90)

A single signed update can carry up to `MAX_BATCH_OPS = 64` inner operations via the `Batch` op type. The batch is **transactional**: all inner ops apply or none do. If any inner op fails validation or state-application, the entire batch is rejected and the ledger is left unchanged.

Wire format: the `Batch` op's TLV body carries a single `BATCH_OPS` field (tag 298) whose payload is

    u16 BE: inner-op count
    repeated: u32 BE inner-op length-prefix, inner-op TLV bytes

Each inner op is encoded as a standalone TLV-LedgerOperation; the outer Batch's TLV simply concatenates them with framing.

**Admission gates** (enforced at TLV decode, so an update whose batch breaks one carries no operation at all and no replica takes it):

- **Non-empty.** A batch with zero inner ops is rejected.
- **Bounded.** A batch with more than `MAX_BATCH_OPS` inner ops is rejected. The cap bounds both per-update validation cost and fraud-proof scanner cost — even though Batch nesting is forbidden, a single deep batch could pathologically inflate scan time.
- **Flat.** A `Batch` inside a `Batch` is rejected. Nesting would require a recursive guard everywhere a fraud scanner walks the history; the flat-only rule keeps the recursion at most one level deep.

**Every inner operation is judged alone.** A batch changes how many operations one update carries and nothing about what any of them needs. Each inner operation is judged exactly as it would be as the only operation of an update at the batch's `block_height`: by the state machine, by every conformance rule (the depositor's witness, nonce and expiry, the preimage of a fulfill, the reserves a credit needs, its own balance commitment), and by whatever a member may refuse a bare operation for (an expiry past the quorum's window, a lock held longer than its members agreed, an invalid descriptor). They are judged in order, each against the state the inner operations before it left, so two inner operations cannot spend the same balance, reuse one nonce, credit one payment or fulfill one lock twice; neither can an inner operation and a bare one, or two batches. A batch in which any inner operation fails any of these is refused by a cosigner and, once committed, is a `NonConformingUpdate` (DEP-06) like the bare operation would be. This holds under every ruleset: the sentence above ("if any inner op fails validation") always said so, and an implementation that judged only the outer `Batch` was wrong. Vector: `vectors/batch_rules.json`.

**What a batch may carry (ruled 2026-12-16).** Only `DepositOpen`, `InvoiceCredit`, `InvoiceLock` and `InvoiceFulfill`. A batch carrying any other operation is refused by the state machine. Nodes check more about an update than the state machine and conformance do (a member looks on chain for the vault a `QuorumBegin` names, an exit or dispute operation starts clocks), and those checks read the update's operation; an operation joins this list when every such check in both implementations looks inside a batch for it.

**Fraud-proof semantics.** Scanners that look for a credit on a payment_hash or `(txid, vout)` (DEP-06 §"Uncredited") recurse into Batch contents: a `Batch` containing an `InvoiceCredit` for the disputed payment counts the same as a bare `InvoiceCredit`. This preserves the fraud-proof invariant that the operator can't hide a credit inside a batch to defeat detection.

**Cosignature semantics.** Batched updates carry exactly one set of cosignatures over the outer signed update (which encodes the Batch op in `message`). Cosigners validate by replaying the batch transactionally; on success they sign the same single SignedLedgerUpdate. This is the whole point — N operations cost one cosignature round.

**When to batch.** Agent commerce workloads where one wallet performs many micro-operations (e.g. a settlement service running hundreds of transfers per minute) benefit most. Single-operation updates remain valid and are still the right choice for high-value or one-shot operations where atomic-across-N is irrelevant.

## Balance Commitments (balance-commit-v4)

### Motivation

Every balance-moving operation is a *relative* delta (`amount`). The only way
to learn a deposit's balance is to replay the entire chain from genesis into
ledger state. Two consequences:

1. **Catastrophic-recovery opacity.** If the early chain becomes unavailable
   (relay loss, disk loss during a dispute), the surviving suffix of cosigned
   updates cannot answer "what does this deposit hold, and how much of it is
   locked against which in-flight payments?" — precisely the questions a
   recovery custodian must answer.
2. **Expensive reads.** Auditors, explorers, and fraud verifiers all pay a
   full replay for a single balance.

Balance commitments make every balance-touching update carry the operator's
signed, quorum-cosigned declaration of the resulting absolute state, so any
update is self-describing and any chain suffix carries usable balances.

### Semantics

A **balance-touching operation** is any operation that mutates a deposit's
`(balance, locked_balance)` pair:

| Operation | primary deposit (tags 223/225) | destination (tags 227/229) |
|---|---|---|
| DepositOpen | the opened deposit (0, 0 today) | — |
| DepositClose | the closed deposit (0, 0 after drain) | — |
| FeeCollect | `deposit_id` | — |
| InvoiceCredit / OnchainCredit | `deposit_id` | — |
| InvoiceLock / OnchainLock | `deposit_id` | — |
| InvoiceFail / OnchainFail | `deposit_id` | — |
| InvoiceFulfill / OnchainFulfill | `deposit_id` | — |
| TransferLock | `source_deposit_id` | — |
| TransferFail | source of the pending `transfer_id` | — |
| TransferComplete | `source_deposit_id` | `destination_deposit_id` |

`balance_after` / `locked_after` (and the `dest_*` pair where applicable) are
the deposit's `balance` and `locked_balance` in millisatoshis **after** the
update is applied: after its operation, and after the exit requests that the
update's `block_height` releases before the operation (DEP-20 §3 Expiry). A
deposit the operation removes (DepositClose) declares `(0, 0)`. The table is
exhaustive: other operations carry no commitment fields, including those that
move a deposit's pair under DEP-20 (ExitRequest, ExitCancel, MigrationCredit);
on them tags 223–229 are unknown odd tags. The pair MUST always appear together: a single update
then states the deposit's complete fund state, which is the recovery property
this section exists for. **A decoder MUST reject a half-present pair** (one of
223/225 present without the other, or 227/229) as a malformed operation — this
makes an ambiguous commitment unrepresentable on the wire, not merely
discouraged. Operations that do not touch a pair (DepositKeyRotate, FeeChange,
quorum/dispute/delivery ops) carry no commitment fields.

Inside a `Batch`, commitments ride the inner operations and are evaluated
sequentially against the transactional replay: each inner op's declared pair is
the state immediately after that inner op.

**Locking clarity.** For lock-class operations the triple
(`amount`, `balance_after`, `locked_after`) is deliberately redundant: it
states "this deposit holds X, of which Y is now locked, Z of that for this
payment" in one signed artifact. Combined with the fulfill/fail commitment
that later resolves the lock, an observer can track every in-flight
obligation's lifecycle without state reconstruction.

### Not part of the depositor authorization

Commitment fields are the **operator's assertion, verified by cosigners**.
They are NOT bound into the dep-16 operation preimage (DEP-16/DEP-17): the
depositor continues to sign exactly the fields they sign today. Binding a
racing quantity (balance changes under fee assessment and concurrent ops
between wallet-sign time and apply time) into the depositor signature would
couple authorization to state the wallet cannot know; verification belongs to
the parties that replay state — the quorum.

### Conformance

Two rules, split by ruleset (DEP-18):

- **Intrinsic (every ruleset):** if commitment fields are
  present on an operation, they MUST equal the replayed post-state. A cosigner
  applies the operation and compares; any mismatch is
  `ConformanceViolation::BalanceCommitmentMismatch` and the update MUST NOT be
  cosigned. This is safe to enforce unconditionally: pre-commitment updates
  contain no such fields (odd tags), so no historical update can retroactively
  fault.
- **Under `balance-commit-v4` and `balance-anchor-v6`:** every balance-touching operation MUST carry
  its commitment pair(s). A missing pair is
  `ConformanceViolation::MissingBalanceCommitment`. `cltv-offset-v2`,
  `fee-cap-v3` and `anchor-ladder-v5` ledgers accept commitment-less operations indefinitely.
  Vector: `balance_commitments.txt` (an operator's declarations step by step, an exit
  release among them, and the verdicts under each ruleset).

A cosigned update whose commitments are wrong is fraud under the existing
DEP-06 machinery — `NonConformingCosignature` (the quorum signed a
non-conforming update) or `NonConformingUpdate` (operator-only signature) —
and grounds confiscation. No new fraud-proof type is required.

**Operator population is unconditional.** A conforming operator emits the
commitment on every balance-touching op it builds, regardless of the ledger's
active ruleset — a *correct* commitment is conforming everywhere, so this is
safe to ship ahead of any `balance-commit-v4` upgrade (DEP-18 §"second example:
dep-02 balance commitments"). Because `content_hash` is computed over the raw
`message` bytes, a cosigner running pre-commitment code re-derives the identical
`content_hash` while skipping the (odd) commitment tags — so mixed old/new
fleets cosign the same update without divergence. Emitting always also means the
require-presence rule is already satisfied the moment a ledger upgrades.

### Ruleset

`balance-commit-v4` is a named ruleset in the `cltv-offset-v2`
reserves-cascade family (no on-chain script change): its rules are
`fee-cap-v3`'s plus the commitment requirement above. Because the family is
unchanged, a fleet activates it with per-ledger `QuorumUpgrade` sweeps or at
the next `QuorumBegin.protocol_version` — no reserves rotation. Members that
do not advertise `balance-commit-v4` in `supported_rulesets` block the upgrade
per DEP-18 admission.

### Recovery guarantee: bounded staleness, not suffix-sufficiency

Losing genesis is still not fully covered. A deposit's balance is only as
fresh as its most recent balance-touching update, and an **idle** deposit has
none. What bounds the gap is fee collection: `FeeCollect` touches every
fee-bearing deposit on its `frequency_blocks` cadence (DEP-07) and carries a
commitment, so:

- a surviving suffix spanning at least one full fee-assessment period contains
  a committed balance for every deposit on a fee schedule;
- deposits with no fee cadence have unbounded staleness. Operators SHOULD give
  every deposit a `frequency_blocks` even at zero fee rates — a zero-amount
  `FeeCollect` after the window is conforming (`0 ≤` any assessment cap) and
  serves as a balance heartbeat.

This changes the catastrophic posture from "obligations unknowable without
genesis" to "obligations readable from the recent cosigned tail, at worst one
fee period stale, plus any in-flight locks visible in the same tail."

## Related DEPs

- [DEP-03](DEP-03.md): On-chain transactions
- [DEP-04](DEP-04.md): Peer messaging
- [DEP-05](DEP-05.md): Quorum and collateral
- [DEP-06](DEP-06.md): Fraud proofs and recovery
- [DEP-07](DEP-07.md): Fee schedules
- [DEP-08](DEP-08.md): Deposits
- [DEP-09](DEP-09.md): Transfers
- [DEP-10](DEP-10.md): Payment channels
- [DEP-16](DEP-16.md): Self-modifying ledger-aware descriptors (the calculus deposit operations authorize against)
- [DEP-17](DEP-17.md): Canonical encodings (operation preimage, descriptor commitment, witness encoding)

## References

- [BOLT #1](https://github.com/lightning/bolts/blob/master/01-messaging.md) -- TLV encoding
- [BIP-340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki) -- Schnorr signatures, tagged hashing
