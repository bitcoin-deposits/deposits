# One vault: what changed and why

This explains the `one-vault` branches of the spec, cl-deposits and deposits-rust to someone who
knows the earlier design. The normative text is DEP-23, "One Vault, One Move". Where this note and
DEP-23 differ, DEP-23 is right.

## The change in one paragraph

A ledger's money now sits in one multisig of the quorum's keys, with no timelock and without the
operator's key. The only authorised spend of that vault is a **move**: a transaction to the next
vault that every signer rebuilds, byte for byte, from one record on the ledger. A rotation is a
move. So is the removal of a key that was proven to cheat, or of an operator that cheated,
disappeared, expired or resigned. When the operator is removed the vault stays where it is, with
the quorum, and a later block's hash picks which member operates next.

## What it replaces

The earlier family (`cltv-offset-v2`) gave the reserves script several spending tiers that opened
at different heights, a lottery recovery tier, and confiscation as its own kind of spend. Analysis
of that design found problems that came from the tiers themselves, not from any one bug:

- the operator's key was present in tiers the text said it was not in, so past certain heights one
  voter could spend alone;
- a spend was judged by which tier its witness used, so the same transaction could be authorised
  or not depending on the height it was read at;
- late tiers could be answered by nobody but the operator;
- each tier needed its own signing, bumping and proof rules, and the proofs had cells where an
  honest signer was convicted or a thief was not.

One vault removes the tiers. There is one script, one threshold, and one way to spend.

## The pieces

**The quorum.** Members cosign every update, as before. Standbys are new: they follow the ledger
and hold a vault key, but sign only records and moves. A quorum is 3 members and 2 standbys, 5 and
4, or 7 and 4. The vault's threshold `T` is a majority of all its keys: 3 of 5, 5 of 9, 6 of 11.

**The vault.** A taproot output with an unspendable internal key and one signing leaf, `T` of the
`N` keys. A second leaf commits to the ledger and cannot be spent. Nothing else opens it: no
timelock, no operator key, no recovery path.

**Records and moves.** Two records move the vault:

| Record | Written by | Signed by | Moves the vault |
|---|---|---|---|
| `QuorumBegin` | the operator | `T` vault keys, `T + 1` if it seats a new key | rotation |
| `QuorumRemoval` (op 120) | a vault key | `T` vault keys | removal |
| `OperatorSeat` (op 121) | the drawn key | `T` vault keys | nothing |

The keys sign the record first. Only when it is final do they sign the transaction, and each signs
only the transaction it rebuilds itself from that record. A key new to a vault waits
`key_notice_blocks` (144) before it can hold one, so depositors can leave first.

**Fees.** A move is signed as a ladder of four rungs at rising fees. Collateral pays the fee;
reserves never do. Later moves are built from the vault the confirmed rung actually made.

**Removal.** A vault key records a `QuorumRemoval` carrying its grounds:

| Ground | What it needs | What happens to the operator's stake |
|---|---|---|
| a key is convicted | a fraud proof against that key | untouched |
| reason 1, fraud | a fraud proof against the operator | pays proven uncredited payments, the rest is split among the keys not convicted |
| reason 2, inactive | no cosigned update for `inactivity_blocks` | returned to the operator |
| reason 3, expired | the quorum's expiry has passed | returned to the operator |
| reason 4, resigned | a wind-down ran out | returned to the operator |

Absence is attested by the `T` signatures, not proven, and it never removes a key or pays a signer.
Reserves do not fall in any case.

**Vacancy and succession.** After the operator is removed the ledger is vacant. Once the removal is
final, the hash of a later block draws one of the members. Nobody can know the winner before the
removal is final. The winner records an `OperatorSeat`, stages a new quorum that does not include
its own key, brings its own collateral by a splice-in, and rotates the vault away from its key. It
has two deadlines, each 144 blocks. If it misses either it is passed over with no transaction and
the next round draws again.

**Proofs.** The proof types are the earlier ones plus three changes:

- an unauthorised spend of the vault convicts every key whose signature is in its witness;
- a key that refuses to sign a final record's move is convicted by a `VaultSignatureRefusal` (12);
- a record that carries its signatures and breaks a rule convicts its recorder and its signers.

A record short of its signatures is a draft and accuses nobody. A key never challenges, or proves
against anyone, a spend it signed itself.

## What a depositor gets

- The operator cannot move the vault at any height, alone or with one accomplice.
- An operator that vanishes is replaced without moving the money and without anyone racing for it.
- Whoever replaces it gains the job and nothing else, so there is nothing to win by taking an
  operator offline.
- A key that helps a theft, or freezes a ledger by refusing to sign, is provable from what it signed.

## What it does not do

These are DEP-23's own limits, in short:

- `T` colluding keys take the vault. Who is seated, and what they lose elsewhere, is the bound.
- A majority of the members can freeze a ledger, though it cannot move the vault.
- Lost keys are final: with more than `N − T` gone, nothing opens the vault.
- A freeze is punished, not undone.
- The draw is best effort: a miner can discard a deciding block at the price of the block.

## Numbers that changed on the wire

| Thing | Value |
|---|---|
| ruleset | `one-vault-v10` (reserves family `one-vault-v1`) |
| `QuorumRemoval`, `OperatorSeat` | ops 120, 121 |
| new fields | TLV 420 to 442 (role 420, removed keys 424, removal proofs 426, vacate reason 428, standbys 434, and others) |
| new proof type | 12, `VaultSignatureRefusal` |
| request field | `splice_witnesses` in `cosign_update` |
| request tag | every new request carries an `r` tag of random bytes |

Upstream's op 48 and TLV 376 are not reused.

## Smaller rules that came with it

- A `TransferLock`'s fee is a ceiling. Completion collects at most that, and whether a fee is high
  enough is the operator's policy, not a fraud ground.
- After an equivocation, the version that a cosigned update was built on stands. Cosigning two
  updates that extend the same update convicts nobody; cosigning on top of both versions does.
- A splice-in is supplied by whoever records the move, from an output of its own key, and its
  signatures ride in the cosign request so no one signs a record whose move cannot be broadcast.

## What is not built

- Wind-down is specified but implemented in neither node.
- There is no path that carries a ledger of the earlier design into one vault. Ledgers start fresh.
- The web wallet's custody reader is rebuilt for one vault, but the wallet page itself is still
  the paused page.
