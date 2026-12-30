# DEP-23: One Vault, One Move

Status: Draft

## Abstract

This document specifies the vault of Bitcoin Deposits and how it changes hands. A vault is one
multisig of the quorum's keys with no timelock, and the operator holds none of them. The only
authorised spend is a **move**: a transaction to the next vault that every signer rebuilds, byte for
byte, from one ledger record. A rotation is a move, and so is the removal of a convicted key or of an
operator that cheated, disappeared or resigned. When the operator is removed the vault stays with the
quorum, and a later block's hash picks which member operates next. Nothing but `T` of its keys opens
a vault.

## Specification

### 1. Ruleset

These are rules of the `one-vault-v10` ruleset (DEP-18 §one-vault-v10), whose reserves family is
`one-vault-v1`. Every key a `QuorumBegin` seats MUST have declared it (DEP-18 §version negotiation).
A spend of a vault is judged by the ruleset of the record that created the vault (DEP-18 §which
ruleset judges what).

Parameters fixed by the ruleset:

| Parameter | Value | Meaning |
|---|---|---|
| `final_depth` | 6 (mainnet), 3 (testnet, signet), 1 (regtest) | confirmations after which a move or a deciding block is final |
| `succession_blocks` | 144 | length of one round of succession (§8) |
| `key_notice_blocks` | 144 | notice before a new key can hold a vault (§4) |

### 2. The quorum

A quorum has `Q` **members** and `S` **standbys**. Both are operators with collateral on ledgers of
their own, staged by `QuorumAddMember` with a `role` (DEP-02 type 420: 0 member, 1 standby) and
promoted by `QuorumBegin`. A `QuorumBegin` MUST seat one of these shapes:

| Q | S | N = Q + S | T = floor(N / 2) + 1 |
|---|---|---|---|
| 3 | 2 | 5 | 3 |
| 5 | 4 | 9 | 5 |
| 7 | 4 | 11 | 6 |

- Members cosign every update, at the majority of the members (`floor(Q / 2) + 1`), as in DEP-05.
- Standbys follow the ledger and hold a vault key. They sign only the records and moves of §4.
- `quorum_members` (DEP-02 type 6) lists the members and `quorum_standbys` (type 434) the standbys.
  `quorum_member_ledger_ids` (type 276) runs parallel to the members and then the standbys.
- The operator's key MUST NOT be among them. No two keys share an x-only key.
- A key's cosignature carries the tip of the one ledger it declared when it joined
  (`member_ledger_id`). A cosignature that cites any other ledger MUST be refused.

A removal (§5) can leave a vault with other counts until the next rotation. For any vault,
`T = floor(N / 2) + 1` over the keys it has.

`quorum_expiry` remains a ledger rule. Past it, value-moving updates are not cosigned, and the quorum
may remove the operator as expired (§5). There is no threshold schedule after expiry: every record
of §4 needs the same signatures at any height.

### 3. The vault

The vault is a P2TR output.

- **Internal key:** the BIP-341 NUMS point
  `50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0`.
- **Signing leaf** (leaf version `0xc0`), with `k_0 < k_1 < … < k_{N−1}` the x-only keys of the
  members and standbys in ascending byte order:

      <k_0> OP_CHECKSIG <k_1> OP_CHECKSIGADD … <k_{N−1}> OP_CHECKSIGADD <T> OP_GREATERTHANOREQUAL

  `T` is pushed as `OP_1` … `OP_16`.
- **Commitment leaf** (leaf version `0xc0`): `<ledger_hash> OP_DROP OP_0`, with `ledger_hash` the
  creating record's (DEP-02 type 42). It cannot be spent.
- **Tree:** the two leaves at depth 1. The output key is the BIP-341 tweak of the internal key by
  the root.

There is no other leaf. The witness of a spend is, for `k_{N−1}` down to `k_0`, a 64-byte BIP-340
signature (`SIGHASH_DEFAULT`) or an empty item, then the leaf script and its 65-byte control block.
A spender SHOULD supply exactly `T` signatures.

DEP-05's rule that **the vault is the declared quorum's** holds: a key builds this script itself
from the record's keys and `ledger_hash`, and refuses unless `reserves_id` is its address.

### 4. Records and moves

Every authorised spend of a vault is a **move** built from one **record** on the vault's ledger:

- a `QuorumBegin` (disc 12), recorded by the operator: a rotation (DEP-03 §QuorumBegin); or
- a `QuorumRemoval` (disc 120), recorded by a vault key (§5).

`OperatorSeat` (disc 121, §8) is a record that moves nothing.

**Signatures on a record.** Each record needs signatures by `T` distinct keys of the ledger's
current vault, members and standbys alike. They are carried as cosignatures (DEP-02 tag 22), and
the recorder's own signature counts when its key is a vault key. Keys are counted by verified
signatures, each once, by x-only key (DEP-02 §Cosignatures; §Co-signing, *Keys are compared by x*):
an update that names one x twice among its cosigners, or carries a cosignature by a key outside the
set it is judged against, is refused (DEP-05 §Cosign Rounds, *Only the quorum's*).

- A `QuorumBegin` that seats a key the current vault does not have needs `T + 1`.
- A ledger's first `QuorumBegin` has no vault before it. `T` of the keys it seats sign it.
- A key named in a `QuorumRemoval`'s `removed_keys` counts toward neither that record nor anything
  after it. Until the removal's move confirms, `T` is still that of the vault being spent.
- A key that holds a valid proof (DEP-06) against another key MUST NOT sign a record, or a move,
  that reaches its number only with that key's signature.
- A key that holds a valid proof against a ledger's operator MUST NOT cosign another update of
  that operator's on that ledger. It signs the removal, and nothing of the operator's until the
  removal's move confirms.

An update of any other kind is cosigned by the members (§2, DEP-05). A record that falls short of
these signatures is not a record: it is refused, nobody signs its move, and it authorises nothing.
It is a draft, and drafts circulate while signatures are gathered. Nobody is accused by one,
whatever else it breaks: neither its recorder nor a key that signed it (§10).

**Notice for new keys.** Each key a `QuorumBegin` seats that the current vault does not have MUST
have been staged by a `QuorumAddMember` whose `block_height` is at least `key_notice_blocks` below
the `QuorumBegin`'s `exit_cutoff_height` (or, with none recorded, below its `block_height` less
`exit_cutoff_margin_blocks`). A key the vault already has needs none. Every exit requested by the cutoff is paid by that rotation
(DEP-20 §3), so a depositor that does not accept the new keys leaves under the old ones. A ledger's
first `QuorumBegin` is exempt. A `QuorumBegin` that carries the signatures above and seats a key
short of its notice is non-conforming, and its signers are provable (§10).

**The move.** A rotation's transaction, fee ladder, reference feerate, ordering and anchor are
DEP-03's:

- `voters`, in `rotation_vsize`, is the number of keys of the vault being spent;
- every rung is signed by keys of the vault being spent, `T` of them on chain, whatever the record
  needed;
- a key signs the rungs of a record only once the record is final, and only if they are, byte for
  byte, the rungs it builds itself from the record and its replica as it stood before the record.

A removal's move is §6. `rotation_sign` and the Rotation Transaction event (DEP-04, Kind 9107) carry
either kind of record in the place of the `QuorumBegin`.

**Duty to sign.** A key of the spent vault MUST answer a `rotation_sign` request for a final record
that passes its checks within `dispute_response_blocks`. Not answering is provable (§10, refusal).

**Two records for one vault.** A `QuorumBegin` and a `QuorumRemoval`, or two removals, can both be
final for the same vault. The one whose move confirms is the ledger's, and the ledger continues from
it. A key that signed a `QuorumRemoval` MUST NOT cosign an update of that ledger that does not extend
it, until another authorised move of the vault has reached `final_depth`.

### 5. Removal

A `QuorumRemoval` is an update of the ledger whose `operator_id` (DEP-02 type 0) and
`operator_signature` are those of the vault key that records it. The recorder MUST NOT be among the
keys it removes. It extends the ledger's last conforming update (DEP-06 §Acting on a proof: the
update before a faulty one that a copy took; after an equivocation, the tip of the one version
that was built on, or the update before the fault when none or two were; never below the record
that made the current vault or seated the operator; a key whose copy runs past it steps back) and
carries:

| Field (DEP-02) | Content |
|---|---|
| `removed_keys` (424) | the vault keys removed; may be empty |
| `vacate_reason` (428) | present when the operator is removed: 1 fraud, 2 inactive, 3 expired, 4 resigned |
| `vacate_height` (430) | reason 2: the `block_height` of the last cosigned update. Reason 3: `quorum_expiry`. Reason 4: the wind-down's final rotation height |
| `removal_proofs` (426) | a JSON array of DEP-06 proofs: at least one against each removed key, and with reason 1 at least one against the operator |
| `uncredited` (432) | with reason 1: `deposit_id(16) ‖ amount_msats(8)` for each payment a proof of type 1 or 2 in `removal_proofs` shows the operator received and never credited |
| `quorum_members` (6), `quorum_standbys` (434), `quorum_member_ledger_ids` (276) | the keys left, after standbys fill empty member seats (below) |
| `reserves_id`, `reserves_amount_msats`, `collateral_amount_msats`, `ledger_hash`, `spending_txid`, `new_outpoint_txid`, `new_outpoint_vout`, `rotation_rungs` | as in `QuorumBegin`, for the vault §6 builds |
| `splice_in_outpoint`, `splice_in_amount_msats` | optional (§6) |

It seats no key, and it does not change `quorum_expiry`, the ruleset or the reference feerate.

**Checks.** A key MUST verify all of these before it signs the record, and a replica before it
takes it. A `QuorumRemoval` that carries its signatures (§4) and fails one is non-conforming, and
its signers are provable as such: its recorder, and every key that signed it, by a
`NonConformingUpdate` brought against the recorder (§10). One short of its signatures is a draft:
it is refused, and nobody is accused (§4).

1. Every proof verifies, and it convicts the key or operator it is brought against: its accused,
   or a key its evidence convicts (DEP-06). A removal that carries a proof that a spend challenge
   lapsed has a `block_height` at or past the end of the window that proof states: the signed
   `block_height` of the proof's challenge plus `w`, the spent ledger's window (DEP-06 §Proof
   Construction). A removal whose `block_height` is below it fails this check.
2. With no `vacate_reason`: the ledger is vacant, or the operator has had its chance. That is, an
   update of the ledger carries a cosignature whose `member_ledger_hash` reaches a `DisputeEnter`
   carrying the proof (DEP-19 §8), the record's `block_height` is at least `dispute_response_blocks`
   above that update's, and no `QuorumBegin` since has left the key out.
3. Reason 2: the replica holds no update of the ledger, cosigned to its requirement, with a
   `block_height` above `vacate_height`, and the record's `block_height` is at least
   `vacate_height + inactivity_blocks`.
4. Reason 3: the record's `block_height` is at or above `quorum_expiry`, and no `QuorumBegin` of the
   ledger has a later expiry.
5. Reason 4: the operator recorded a `LedgerWindDown` (DEP-20 §9), its final rotation height has
   passed, and no receiver took the remaining deposits. The removal ends the wind-down of DEP-20 §9.
6. The keys left, the amounts and the rungs are those §5 and §6 give.

Proofs are read as DEP-06 reads any proof: the accused is found by x, two forms of one proof (one
`same_fault`) are one proof and show a payment once, and a proof with an upper-case hex digit is no
proof (DEP-06 §Proof Construction).

A proof that a spend challenge lapsed passes check 1 for a key whose own window has ended (§10) and
that knows no answer when it signs. A removal so signed is conforming whatever is published
afterwards: an answer that appears later does not make its signers provable, the removal stands,
and a replica takes it though it knows the answer by then. A key that knows an answer before it
signs does not sign (DEP-06 §Spend challenge, *An answer that comes late*).

Absence (reasons 2 and 3) is attested, not proven: the `T` signatures are the evidence. It pays none
of the signers (§6), and **it never removes a key**: `removed_keys` holds only keys with a proof
against them. A key that is merely unreachable stays in the vault.

**The keys left.** Removed keys leave. Each member seat they empty is filled by the first standby
left, in `quorum_standbys` order of the record that created the spent vault. The next vault's script
is §3 over the keys left. The operator SHOULD rotate to a full shape (§2) promptly, and its next
`QuorumBegin` MUST seat one.

**Effects**, once the removal's move confirms:

| Case | Operator | Its stake (§6) |
|---|---|---|
| no `vacate_reason` | stays | untouched |
| reason 1 | removed; the ledger is **vacant** | uncredited payments first, then split among the keys not convicted. A seated winner has none (below) |
| reasons 2, 3, 4 | removed; the ledger is vacant | returned to the operator |

A vacant ledger takes no operation but `QuorumRemoval` and `OperatorSeat`.

**A convicted key is removed wherever it sits.** A proof against a key is ground for removing it as
operator of its own ledgers (reason 1) and as member or standby of any vault.

**A seated winner convicted before it is passed over.** From its `OperatorSeat` a winner is the
ledger's operator (8.4), and until its first rotation it still holds a key of the vault. A proof
against it while it is seated and not yet passed over (8.1) is ground for an ordinary removal for
fraud: `vacate_reason` is 1, and `removed_keys` MUST hold the winner's key. A removal that removes
that key with no `vacate_reason`, or one with reason 1 that leaves it in the vault, is
non-conforming. Check 2 does not apply to it, and the proof against the key is the proof against
the operator. The winner has brought no collateral yet (8.5), so there is no stake to split: the
amounts are those of a ledger that is already vacant (§6), and `uncredited` MUST be empty. Once the
removal's move confirms the ledger is vacant again, and succession starts again from that
confirmation, as after any removal that vacates a ledger (§8, with `h` that confirmation's
height). A winner that has been passed over is the operator no longer: its key leaves as any key
does, with no `vacate_reason`, and a removal for fraud then finds no operator to remove.

**The operator normally acts first.** An operator that holds a proof against one of its keys SHOULD
rotate it out. Check 2 lets the quorum remove the key only when it has not.

**Where a proof is entered.** A member or standby that holds a proof against the operator or a key
of a ledger it serves MUST record a `DisputeEnter` (disc 54) carrying it (`fraud_proof`, type 345) on
its own declared ledger, within `dispute_response_blocks` (for a proof that a spend challenge
lapsed, counted from the end of the key's own window: §10). It does not fork the accused ledger. On
the ledger it is recorded on it is an update like any other: that ledger's operator signs it, its
quorum cosigns it to the threshold of any update that is no record (§4), it changes no state, and
the ledger goes on after it. A `DisputeEnter` by anyone else is no update of that ledger, a member
of its quorum included (vector `own_dispute_enter.json`). The recorder's
next cosignatures then carry a tip that reaches the proof, which starts the same clock for every key
that cosigns alongside it (§10, dereliction).

### 6. The removal's move

Version 2, nLockTime 0. Input 0 is the vault, nSequence `0xfffffffd`. Input 1, only with a
splice-in, is `splice_in_outpoint`, nSequence `0xfffffffd`. The outputs are, in order: output 0,
the next vault; the stake outputs, if any; and last the anchor `OP_RETURN <previous_hash>` of the
`QuorumRemoval` (DEP-03 §On-Chain State Anchor). There are no other outputs.

With `V` the spent vault's value and `X` the splice-in's, in sats; `O` the ledger's obligations at
the record, in msats; and `fee_i` DEP-03's rung fee at the feerate governing the spent vault, over
this transaction's `rotation_vsize`:

`V` is what the vault holds on chain: output 0 of the rung that made it. When that was not rung 0
it is `(reserves_amount + collateral_amount) / 1000 − Δ` sats, `Δ` that rung's extra fee and the
amounts those of the ledger at the record (DEP-03 §Fee ladder). `reserves_amount` below is the
ledger's, unchanged by the rung; the collateral that rung took is gone from the vault, so it is
missing from `V` and from everything computed from `V`: the new `collateral_amount` when the
operator stays, the stake when it is removed. Nothing here reads the ledger's `collateral_amount`.

**The operator stays.**

    output 0 (rung i) = V + X − fee_i
    reserves_amount   = unchanged
    collateral_amount = 1000 × (V + X − fee_0) − reserves_amount      MUST be ≥ 0

The ladder is DEP-03's: rung `i > 0` exists while `1000 × (fee_i − fee_0) ≤ collateral_amount`.

**The ledger is already vacant** (no operator and no collateral):

    output 0          = V + X − fee_0                                  one rung
    reserves_amount   = 1000 × output 0     MUST be ≥ O
    collateral_amount = 0

**The operator is removed.** Its **stake** is everything the vault holds beyond what depositors are
owed:

    stake_0  = V + X − fee_0 − ceil(O / 1000)                          MUST be ≥ 0
    credit_j = u_j                                  if Σ u ≤ 1000 × stake_0
               floor(u_j × 1000 × stake_0 / Σ u)    otherwise          (reason 1; u = `uncredited`)
    O'       = O + Σ credit
    keep     = max(330, ceil(O' / 1000))
    E_i      = V + X − fee_i − keep

The record credits each `credit_j` to its deposit. The stake outputs are:

- **reason 1:** one output per member and standby key of the spent vault that is not in
  `removed_keys`, in ascending x-only key order (§3), each paying `floor(E_i / n)` sats to that key (`n`
  the number of such keys). The first also takes the remainder `E_i mod n`. They are paid whether or
  not the key signed.
- **reasons 2, 3, 4:** one output of `E_i` sats to the operator: the `collateral_return` script of
  the record that created the spent vault (DEP-02 type 421), or, without one, the operator's key.

"To a key" means the BIP-341 key-path output of that x-only key with no script tree:
`OP_1 <Q>`, `Q = P + tagged_hash("TapTweak", P)·G` (BIP-86).

A rung's extra fee comes off the stake outputs, as `E_i` says.

    with stake outputs:      output 0 = keep
                             reserves_amount = 1000 × keep, collateral_amount = 0
                             rung i > 0 exists while every stake output is at least 330 sats
    without (an output of
    rung 0 would be below
    330 sats):               output 0 = V + X − fee_0                  one rung
                             reserves_amount = 1000 × output 0, collateral_amount = 0

**Splice-in.** A removal that cannot meet a MUST above needs a splice-in, and its recorder supplies
it. `splice_in_outpoint` is an output that pays the recorder's own key and that nothing else can
spend: the key-path output of its x-only key ("to a key", above), or a P2WPKH output of that key in
either of its compressed forms. The recorder signs input 1. Another key that wants to fund a removal
pays the recorder first. The outpoint is looked up as in DEP-20 §4: confirmed to the policy depth,
unspent, and holding `splice_in_amount_msats / 1000` sats.

The recorder signs input 1 of every rung before any key signs the record. Its witnesses ride in the
request that asks the vault's keys to cosign the record (`cosign_update`, DEP-04) as
`splice_witnesses`: an array with one entry for every rung, in the order of `rotation_rungs`, each
entry input 1's witness as an array of hex stack items. A witness is one BIP-340 signature for a
key-path output, or an ECDSA signature and the key for P2WPKH, and the signature commits to the
whole transaction (SIGHASH_DEFAULT or SIGHASH_ALL). Before it signs the record a key MUST verify
that the outpoint's script, as its own chain shows it, pays the recorder's own key, and that every
rung it rebuilds from the record has a witness that spends the outpoint with the value and script
its own chain shows. It refuses otherwise: a key that signs the record is bound to it (§4), and
without the recorder's signatures the move it names cannot confirm. The recorder assembles the
move with the same witnesses.

The witnesses are not part of the update. They change no encoding and no hash, a replica does not
see them, and a record whose request lacked them is no proof against anyone.

A splice-in is spent whole: the move has no change output. It SHOULD cover the shortfall only. What
it holds beyond the shortfall stays where the formulas above put it: in collateral when the operator
stays, in reserves on a vacant ledger, and in the stake when the operator is removed (split among
the keys for reason 1, returned to the operator for reasons 2, 3 and 4). A key does not cap a
splice-in, and does not refuse one on a removal that needs none.

Reserves fall in no case. A depositor is paid from the stake only for a payment proven uncredited.

**Which rung made the spent vault.** The recorder, every key that signs the record or its move,
and every judge of the move read it from their chain: the rung whose output 0 the move spends
(DEP-03 §Fee ladder). They build the move from that outpoint and that `V`, and a key refuses a
record whose `rotation_rungs` are not the move it builds so. A vault whose value is the books less
none of its record's rung fees is not built on.

A reader with no chain folds the record on the ledger alone. It computes the amounts above for
`V = (reserves_amount + collateral_amount) / 1000 − Δ_k` for each rung fee `Δ_k` the ledger keeps for
the vault (DEP-03 §Fee ladder), in rung order, and takes the first `k` for which `reserves_amount`
and `collateral_amount` come out as the record states them. With none, the record is
non-conforming. The credits it applies are those of that `k`. The rung fees of the vault the removal
makes are those of its own move: `fee_i − fee_0` for each rung when the operator stays, `0` alone
otherwise.

The recorded amounts do not always tell two rungs apart: with stake outputs `reserves_amount` is
`1000 × keep` whichever rung made the vault. That is harmless where the credits agree too, and they
differ only where the stake does not cover the uncredited payments (`Σ u > 1000 × stake_0`). So
that every reader credits alike, a key MUST NOT record or sign a removal for which the first `k`
above gives credits other than those of the rung its chain shows. Such a removal needs a splice-in,
as one that cannot meet a MUST above does: with the payments covered the credits are `u_j` from
every rung.

### 7. Vacancy

A ledger is vacant from the confirmation of a removal with a `vacate_reason` until an `OperatorSeat`
is recorded, and again from the height at which a seated winner is passed over (8.1). The vault
stays with the quorum's keys throughout.

- A removal recorded during a vacancy (a convicted key leaves) does not restart or alter the rounds
  of §8. It changes only who is still seated when a later deciding block is mined.
- A vacant ledger has no collateral. The successor brings its own (§8.5).

### 8. Succession

Let the removal that vacated the ledger confirm at height `h`, and let `d = final_depth`,
`s = succession_blocks`, `w = key_notice_blocks`.

**8.1 Rounds.** Round 1's **deciding block** is at height `D_1 = h + d`. Round `r` ends, and its
winner is **passed over**, at the first of these that applies:

- `D_r + s`, if no key was eligible, or the ledger does not by then hold the winner's `OperatorSeat`
  and its staging of a full quorum (8.4);
- `D_r + 2s + w`, if the ledger does not by then hold the winner's rotating `QuorumBegin` (8.5).

`D_{r+1}` is the height at which round `r` ended. "By then" reads the updates' signed
`block_height`, and means below that height: an update signed at exactly `D_r + s` is late. Being
passed over needs no transaction and forfeits nothing. It is a rule of the ledger: a `QuorumAddMember`, `QuorumRemoveMember` or
`QuorumBegin` a passed-over winner signs at or past the height that passed it over, and an
`OperatorSeat` signed at or past the end of its own round, is non-conforming, provable as
any other (DEP-06), and no key signs it. If neither applies, the
succession is over.

**8.2 Who can be drawn.** The **pool** of round `r` is the keys of the ledger's vault as it stands
below `D_r` (moves at height `D_r` or later do not count), less every key drawn in an earlier round
of this vacancy, less every key whose `succession_max_msats` (type 422) is below the collateral floor
(DEP-05) for the vault's `reserves_amount`. The candidates are the pool's members. If it has none,
they are its standbys. If it has none of either, the keys drawn earlier are allowed again, once. If
there is still no candidate, the round has no winner.

**8.3 The draw.**

    seed     = tagged_hash("deposits/succession", ledger_id ‖ block_hash(D_r))
    score(k) = tagged_hash("deposits/succession/score", seed ‖ k)

with `block_hash` in header byte order and `k` the candidate's 33-byte key, as the record that
created the vault writes it in `quorum_members` or `quorum_standbys` (never as a reading restored
it, DEP-02 §Co-signing, *Keys are compared by x*). The winner is the
candidate with the lowest score, compared as 32-byte big-endian numbers. An `OperatorSeat`'s recorder
is compared with the winner by x. Every replica computes it
from its own chain. Nothing is sent, so nothing can be withheld.

**8.4 Taking the seat.** Once the deciding block is `d` deep, the winner records `OperatorSeat`
(disc 121): an update whose `operator_id` is the winner's key, extending the ledger's tip, carrying
`removal_hash` (type 438, the content hash of the vacating `QuorumRemoval`), `deciding_block_height`
(442) and `deciding_block_hash` (440). A key MUST verify, on its own chain and replica, before it
signs:

1. the removal's move is confirmed, and `deciding_block_height` is `D_r` for the current round,
   every earlier round having ended as 8.1 says;
2. the block at `D_r` has that hash and is at least `d` deep;
3. the recorder is the winner of 8.3 over the candidates of 8.2.

A key MUST refuse an `OperatorSeat` from anyone else, and MUST NOT sign one for round `r + 1` after
cosigning an update of round `r`'s winner that completed its staging in time. Until its first
rotation is recorded, a winner's `QuorumAddMember` or `QuorumRemoveMember` that leaves a full
quorum staged needs the signatures of `T` keys of the vault, members and standbys, its own
counted, not only a majority of the members. Any two sets of `T`
keys share a key, so at most one of a completed staging and a next round's seat gathers its
signatures from honest keys. An
`OperatorSeat` by a key the draw did not pick that carries its signatures (§4) is non-conforming,
and its signers are provable. One short of its signatures is a draft: it is refused, and nobody is
accused (§4).

From its `OperatorSeat` the winner is the ledger's operator. By `D_r + s` it MUST have staged
(`QuorumAddMember`) a quorum of one of §2's shapes that does not include its own key. Until its
first rotation is recorded, the ledger takes only `QuorumAddMember`, `QuorumRemoveMember`,
`QuorumBegin`, `QuorumRemoval` and, once the winner is passed over (8.1), the next round's
`OperatorSeat`.

**8.5 The first rotation.** The winner still holds a key of the vault, and a quorum's operator may
not. It MUST record, by `D_r + 2s + w`, a `QuorumBegin` that seats the staged quorum, obeys §4
(`T + 1` signatures, and notice), and splices in collateral that meets the floor (DEP-05, DEP-20 §4). A vacant ledger's reserves
are exactly what it owes (§7), so the splice SHOULD also add to reserves: with none to spare the
ledger can take no credit.
That rotation ends the succession. A seated winner that is passed over stops being the operator, and
what it staged is dropped. Its key stays in the vault. A seated winner convicted before it is passed
over is removed for fraud with its key, and succession starts again (§5).

**8.6 Why the order is this one.** The successor MUST NOT be knowable before the removal is final: a
member that knew it was next would gain by taking the operator offline. So the removal comes first,
the draw waits `d` blocks for it, and each round reads a block of its own. A fixed order of
succession would tell the runner-up whom to attack.

### 9. Who is paid

- **Fraud.** The forfeited stake, after proven uncredited payments, is split equally among the keys
  not convicted (§6). Nobody pledges anything to take part, and the successor gains only the job.
- **Absence, expiry, resignation.** The stake returns to the operator. Nobody gains anything but the
  job.

### 10. Proofs

The proof types are DEP-06's. This section says how each reads against a vault and its records.

- **`UnauthorizedVaultSpend` (10).** A spend of a vault is authorised only if it is, byte for byte
  without its witnesses, a rung that the judge rebuilds from a `QuorumBegin` or `QuorumRemoval` on the
  spent ledger. A record that only names the transaction's id excuses nothing. The challenge and its
  answer are DEP-06 §Spend challenge, the anchor naming the update the answering record extends; a
  spend with no anchor is unauthorised on its face. A proof that a challenge lapsed has no verdict
  at a key before the end of that key's own window: the key challenges the spend on its own ledger,
  cosigned, its cosigners publish the challenge, and until the window has passed on its own chain
  it enters the proof nowhere and signs no removal that carries it (DEP-06 §Spend challenge, *The
  window is the judge's own*). Its time to enter the proof is counted from the end of that window
  (below, `DisputeDereliction`). An answer stops every key that has not yet signed, at any time;
  one that appears after keys signed a removal past their windows convicts none of them and leaves
  the removal standing (§5; DEP-06 §Spend challenge, *An answer that comes late*). Any
  other spend convicts every key whose signature is in its witness. It also convicts **a signer that
  worked on two versions**: a key that signed the spend and cosigned an update whose parent is on no
  version of the ledger that authorises it.
- **`NonConformingUpdate` (5), `NonConformingCosignature` (9).** A `QuorumRemoval` that fails §5's
  checks, an `OperatorSeat` that fails 8.4's, and a `QuorumBegin` short of §4's notice are
  non-conforming, each when it carries the signatures §4 asks, and its signers are provable. A
  record short of those signatures is not an update. It is refused, and it is ground for neither
  proof, against its recorder or against a key that signed it, whatever else it breaks: it is a
  draft, and drafts circulate while signatures are gathered (§4).
  A `QuorumRemoval` and an `OperatorSeat` are recorded by a key of the vault, so the
  `NonConformingUpdate` is brought against that recorder, not against the ledger's operator: its
  `accused_pubkey` is the recorder's key, its `ledger_id` the ledger, its fault update the record.
  Proven, it convicts the recorder and every key whose cosignature on the record verifies. A
  `NonConformingCosignature` against one of those keys is judged by the same rules.
  Only what a verifier judges from the chain the record extends and the record's own bytes
  convicts (DEP-06 §Proof Construction, *For `NonConformingUpdate`*): the record's sequence and
  header; the rules of §5 and §8 that read the ledger alone (who records, the keys removed and
  left, the reason and its heights, which proofs a removal must carry and whom they convict, the
  amounts, a seat on a ledger that has its operator, a seat signed after its round ended, a seated
  winner removed otherwise than §5 says); a `NonConformingUpdate` or an `Equivocation` the removal
  carries, on its own ledger and following the chain it extends, that does not verify on that
  chain; and a `block_height` below the end of the window a lapsed proof it carries states (§5
  check 1), for a verifier that can tell the spent ledger's window. A check that needs anything
  else has no verdict under this proof, and convicts nobody: whether any other proof the removal
  carries verifies, what a chain or a relay held, whether an answer existed, whether the operator
  had had its chance (§5 check 2), whether a move confirmed, and whether the deciding block drew
  the seat's recorder (8.4). A removal signed on a lapsed proof after the window ended is
  conforming whatever is published later (§5). The keys that signed a non-conforming record are `T`
  of the vault's keys, so no removal on that vault can gather `T` signatures without them: they
  are removed from the other vaults they sit in and from the ledgers they operate (§5).
- **`DisputeDereliction` (4).** The window opens at the first update of the defrauded ledger that
  the accused cosigns with a `member_ledger_hash` that reaches the proof. It is judged by what the
  accused's own signatures reach, never by a height someone else wrote. The answer is the accused's
  own `DisputeEnter` (§5), on its declared ledger, within `dispute_response_blocks` by that ledger's
  heights, carrying the proof in whichever form: one fault earns one entry, by `same_fault` (DEP-06;
  vector `answered_dereliction.json`). The evidence carries each step of the reach (DEP-06 §Proof Construction).
  A proof that a spend challenge lapsed (above) is the one case in which a key that holds a proof
  MUST NOT yet enter it: not before its own window ends. For such a proof the window to enter
  therefore opens when that window ends (`T`, DEP-06 §Spend challenge, *The window is the judge's
  own*), where that is later than the update above, and not when the proof reached the key. `T` is
  the accused's own: the `block_height` of the `QuorumChallenge` of that spend it recorded on its
  declared ledger, plus the spent ledger's window `w`. A key that recorded none there is counted
  from the update above, as for any other proof: it was to challenge as soon as the proof reached
  it, and silence buys it no time. A verifier that cannot tell `w` reaches no verdict.
- **`VaultSignatureRefusal` (12).** Against a key of a vault, for a final record `R` whose move
  has not confirmed. The evidence is `R`; an update the accused signed, as operator or cosigner,
  whose causal chain reaches `R` (DEP-19 §8), at height `v`; and an update the accused signed at a
  height of at least `v + dispute_response_blocks`. It is answered, at any time, by the accused's
  signatures on `R`'s rungs, and it lapses when any authorised move of that vault confirms. An
  answered or lapsed proof convicts nobody. A key that signs nothing anywhere is absent, not
  convicted. Its evidence fields are `record_update` (`R`), `visibility_update`, `causal_path`
  (the updates from `R` to `visibility_update`, oldest first, empty when the accused signed `R`)
  and `active_update`; its `ledger_id` is the ledger of `R`. The window is the
  `dispute_response_blocks` the accused declared on that ledger. Every key of the vault that has seen
  `R` owes its signature, asked or not. A refusal convicts as any proof does (§5): the key is
  removed from the other vaults it sits in and from the ledgers it operates. It cannot be removed
  from the vault it froze. A verifier judges it on its own
  chain and its own copy of that ledger, and one that holds neither cannot judge it yet.
- **A lapsed quorum and an inactive operator are not proven.** They are §5's `vacate_reason` 3 and
  2, attested by the vault's keys. An operator is inactive when the signed `block_height` of the ledger's last
  update is `inactivity_blocks` or more below the chain's height. A key attests it only when the
  relays show its copy of the ledger whole: a read that finished, asked by the operator's name
  (DEP-04 §A ledger's updates on its relays). A read that did not finish is no answer.

**Finality for a payee.** A payment is final for its payee once one more cosigned update follows it.
Until then a quorum that signed two versions may leave it on the losing one without exposing a
member. Once one follows it, a second update the operator signs at its sequence does not undo it
(DEP-06 §Acting on a proof, *Two updates at one sequence*). Only a second version that was itself
built on does, and that takes a member that cosigned on top of both versions, which is convicted.

### 11. Ledger rules

These are rules of `one-vault-v10`. An update that breaks one is non-conforming.

1. Every credit fits the reserves: no update raises obligations above `reserves_amount`. A first
   `QuorumBegin` covers what the ledger already owes. DEP-05 §Obligation Limits says where the rule is
   judged: at a credit (an outstanding `DormancyAccept`'s total held back too) and at a `QuorumBegin`;
   a `TransferComplete` and a `MigrationCredit` are not judged by it.
2. Collateral pays every move's fee. `reserves_amount` falls only by the exits a rotation pays.
3. The `fee` a `TransferLock` carries (DEP-09) is the most the transfer may cost its sender.
   `TransferComplete` MAY name the fee collected, in the same `fee` field, at most that. Without it the whole
   declared fee is collected. What is collected leaves the sender's balance, and the rest of the lock
   is released. A failed transfer's fixed fee is capped by the declared fee too.
4. No fee takes locked money. A `FeeCollect`'s height is no later than its update's.
5. A `FeeChange` meets the limits its deposit negotiated. A deposit that negotiated none keeps its
   schedule.
6. A lock's id names no open lock (DEP-09, *One lock for an id*), and its destination is an open
   deposit. A deposit closes only when no open lock names it. A closed deposit's unexpired nonces
   are kept.

### 12. Seating (advice)

No proof rests on this section. The danger to an operator and its depositors is a quorum that is one
group.

- **Draw the keys.** An operator SHOULD draw its members and standbys from the operators it knows
  of, each with a chance in proportion to its collateral. It MAY keep seats for operators it trusts
  directly and draw the rest.
- **Keep ledgers small.** An operator SHOULD keep each ledger's collateral near the median
  operator's and run more ledgers, not a larger one.
- **Show the draw.** An operator MAY name on its ledger, before it is mined, the block whose hash
  seeds its draw, and publish the candidates and their collateral, so that anyone can check the
  result. Wallets SHOULD show whether a quorum is a shown draw and MAY prefer those that are.
- **Before signing a rotation**, a key SHOULD check that every new key is an operator whose
  collateral it can see on chain, and, where a draw is shown, that the new keys are the draw's.
- **Sit on each other's quorums.** A key is held to its duty to enter a proof only through a
  cosignature that a co-key puts on its own ledger (DEP-06, `DisputeDereliction`). Keys of one vault
  SHOULD seat one another.
- **Standbys** SHOULD NOT share hosting or software with members: keys that fail together are how
  a vault is lost.

## Limits

- **`T` colluding keys take the vault.** What bounds them is who is seated and what they lose
  elsewhere.
- **A majority of the members can freeze a ledger or cosign false updates**, though it cannot move
  the vault. A removal and a new quorum end the first, a proof the second.
- **The operator and a majority of the members can return a ledger to an old update.** At any time
  they can sign and cosign a second version of an old update and an update on top of it. Two
  versions were then built on, and the ledger continues from the update before them (DEP-06 §Acting
  on a proof). The members that cosigned on top of both versions are convicted; one that kept to
  the second is not. With one member, the operator can do the same only at the time, by keeping
  honest members on a second branch the relays never show the others.
- **Lost keys are final.** With more than `N − T` keys gone for good, nothing opens the vault. A
  change of keys needs `T + 1` present.
- **A freeze is punished, not undone.** Keys that refuse to sign are convicted where they still
  sign, but no proof moves a vault without `T` signatures.
- **The draw is best effort.** A miner can discard a deciding block it dislikes, at the price of
  the block. The winner gains only the job.
- **A reorganisation deeper than `final_depth`** can change a removal's height or a deciding block.
  Keys then follow their chain, and two `OperatorSeat`s may each find signers.
- **Operators can be taken offline one after another** until a chosen member is drawn. The protocol
  does not close this. An operator needs no direct connection to anyone, and wallets that place
  deposits by a ledger's history leave a captured one.
- **A vacant ledger with no stake cannot pay a fee.** A removal there needs a splice-in from its
  recorder (§6).
- **A mass exit** during a key notice may not fit one transaction.

## Related DEPs

DEP-02 (wire format), DEP-03 (rotation, fee ladder, anchor), DEP-05 (quorum, collateral), DEP-06
(proofs), DEP-11 (time obligations), DEP-18 (rulesets), DEP-19 (causal visibility), DEP-20
(settlement, splice-in, wind-down).

## References

BIP-340 (Schnorr signatures), BIP-341 (Taproot), BIP-342 (Tapscript), BIP-86 (key-path-only
outputs), BIP-125 (replacement).
