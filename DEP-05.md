# DEP-05: Quorum and Collateral

## Abstract

This document specifies the quorum membership protocol and collateral mechanics. An operator's UTXO is split into reserves (deposit capacity) and collateral (security bond), both held in the same Taproot output controlled by the quorum. If the operator misbehaves, the quorum confiscates the collateral directly from the operator's own ledger.

## Quorum Membership

### Joining

An operator requests another operator to join their quorum. The request includes:

- The member's pubkey
- Fee limits the member imposes (minimum fees the operator must charge)

If the member accepts, the operator appends `QuorumAddMember` (disc 43) to their own ledger, and the member appends `QuorumJoin` (disc 46) to their own ledger. This creates a two-sided auditable record.

The operator a member consents to is the ledger's operator now: the one its `LedgerOpen` names, or, after a dispute, the custodian of its latest binding `DisputeAcquire` (DEP-06 §Phase 4). A member asked by any other key MUST refuse, and one whose replica has not reached the custody change MUST follow it before it answers. Vector: `acquisition_quorum.json` (its `consent` cases).

The `QuorumJoin` goes on a ledger of the member's own that can take one. When the ledger it was asked through cannot (its quorum is past expiry, or its custody has moved), the member records it on another it operates, including one it has just acquired and not yet rotated, where its own signature suffices; it names the ledger it used as `member_ledger_id` in its signed response, and the operator records that one in `QuorumAddMember`.

`QuorumAddMember` **stages** the member: they are appended to a pending list (`next_quorum_members` in the state model) and gain no voting power yet. A subsequent `QuorumBegin` promotes all staged members to active in a single atomic step (see below). This lets an operator add several members across separate ledger updates and activate them together.

To serve as a quorum member, an operator must have at least `min_member_collateral` collateral at stake on their own ledger(s). This ensures quorum members have skin in the game — misbehavior as a quorum member (e.g., co-signing a non-conforming update) can result in slashing on their own ledger. The value is the operator's, read from the chain and not from an advertisement; where this specification requires it (an acquirer seating an operator from outside the old quorum, [dep-06](DEP-06.md) §Phase 4) its default is a third of what the vault will hold.

### Member Terms

When joining, each member specifies:

- **min_fee_bps**: minimum annualized fee rate (basis points) the operator must charge
- **min_fee_fixed**: minimum annualized fixed fee (msats/year)
- **max_fee_period**: maximum fee collection period (blocks)
- **membership_until**: block height until which the member commits to serving

The operator cannot open deposits with fees below the strictest member's minimums. This protects members from inheriting unprofitable obligations after a custody transfer.

- **max_descriptor_bytes**: maximum serialized descriptor size (bytes) the member will accept on deposits they may inherit after custody transfer

Members also specify timing parameters that govern protocol obligations (see DEP-11):

- **dispute_response_blocks**: blocks before a member must respond to embedded fraud evidence
- **dispute_arm_blocks**: blocks after `DisputeEnter` during which members must arm for the lottery
- **service_response_blocks**: blocks before an unprocessed signed request becomes provable censorship (the largest a seated member declared governs; 72 when no member declared one)
- **max_transfer_timeout_blocks**: maximum `timeout_height` distance for `TransferLock`
- **inactivity_blocks**: blocks without a co-signed update before a majority may attest inactivity (DEP-19)
- **cosign_response_blocks**: blocks to co-sign or refuse a visible proposal (DEP-19 §9)
- **exit_cutoff_margin_blocks**: latest a rotation's exit cutoff may sit before its block (DEP-20 §3)
- **dormancy_blocks**, **dormancy_amount_msats**, **dormancy_notice_blocks**: dormancy bucket parameters (DEP-20 §8)

The strictest (smallest) values across all members apply to the quorum. The operator cannot open deposits with descriptors exceeding the quorum's `max_descriptor_bytes` limit.

Members also specify compensation terms — the operator commits to pay each member a share of collected fees (see DEP-07) in exchange for co-signing:

- **compensation_bps**: basis points of collected fees that flow to this member (default 300 = 3%). With Q=7 members at the default, ~21% of fee revenue is distributed to cosigners.
- **compensation_deposit_id**: deposit on the operator's ledger where the member's share lands. The deposit MUST exist when `QuorumAddMember` is appended.
- **compensation_frequency_blocks**: cadence at which accrued compensation is paid out (default 2016 ≈ 2 weeks, mirroring the default fee-collection cycle).

These fields are per-member, not reduced to a quorum-wide minimum — different members can negotiate different rates. Omitting them means the member waived compensation.

### QuorumBegin (disc 12)

`QuorumBegin` does two things atomically:

1. **Promotes the staged membership.** The pending set (`next_quorum_members`, populated by `QuorumAddMember`) **replaces** the active voting set wholesale. Anything not in the staged set at `QuorumBegin` time is dropped. This means refreshing an existing quorum requires re-staging every member the operator wants to keep by issuing a fresh `QuorumAddMember` for each before the new `QuorumBegin`.
2. **Rotates the on-chain multisig.** The operator spends the old reserves UTXO into a new Taproot output whose script reflects the new active member set (see DEP-03).

After `QuorumBegin`, every subsequent update MUST carry the cosignature threshold specified in §Lifecycle for the operation's class at the update's `block_height`. Within the active period (before `quorum_expiry`) the threshold is strict majority (`floor(n/2) + 1`) for every operation; past `quorum_expiry` it cascades through the lifecycle tiers and applies only to establishment operations (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`). The strict-majority rule prevents the operator from maintaining parallel chains within the active period — a majority of cosigners will have seen and validated the canonical chain before signing any new update. `QuorumBegin` also records the `quorum_expiry` (shortest membership duration), `collateral_amount_msats`, and (since 2026-05) a parallel `quorum_member_ledger_ids` array pairing each member's pubkey with their own ledger_id (sourced from the corresponding `QuorumAddMember.member_ledger_id`). The pairing lets fraud-proof verifiers and other consumers tie a cosigner's `member_ledger_hash` (carried in the cosignatures field) back to a specific on-chain ledger without re-walking the operator's `QuorumAddMember` history. Older `QuorumBegin` events omit the array; decoders that need the mapping for those fall back to deriving it from the operator's prior `QuorumAddMember` operations.

**The first `QuorumBegin` (applied from `PreQuorum`) itself MUST carry cosignatures from `floor(n/2) + 1` of the staged set** (n = `len(next_quorum_members)` at apply time). Without this rule the operator could unilaterally transition the ledger to Active with a fabricated member list or a reserves outpoint that doesn't exist on-chain — there is no active quorum yet to refuse a bad update, and post-transition the operator is trusted only because the active quorum attested the rotation. Validators MUST reject a first `QuorumBegin` that lacks this majority, and cosigners MUST verify the reserves UTXO exists, is unspent, pays the script of the `reserves_id` the `QuorumBegin` names, carries the declared value, and has a network-dependent minimum number of confirmations before signing (see DEP-03 §QuorumBegin for thresholds). The operator cannot issue a `QuorumBegin` against an empty staged set — it must have first issued one or more `QuorumAddMember` operations.

**The vault is the declared quorum's.** For every `QuorumBegin`, rotating or not, a cosigner MUST build the vault script itself, from the ledger's current operator (the custodian after a custody change), the `QuorumBegin`'s `quorum_members`, `quorum_expiry`, `ledger_hash` and `protocol_version` (DEP-03), and refuse unless `reserves_id` is that script's address. An address says nothing about who can spend it: one that is the operator's own key passes every check of existence and value. A member MUST refuse to sign the rungs of a rotation (DEP-03 §Rotation ordering) on the same ground. What a cosigner's chain view cannot tell it (a transaction it does not know, an output's script) refuses for now, with a retryable reason; it never skips the check. These are checks made when asked to sign. A replica replaying a recorded chain does not repeat them.

**Size policy.** Validators reject any `QuorumBegin` whose `Q` (cosigner count, operator not counted) is not in `VALID_QUORUM_SIZES = {3, 5, 7}` — odd-only so thresholds have a clean majority, ≥3 for redundancy, ≤`MAX_QUORUM_SIZE_POLICY = 7`. This is a policy cap, not a protocol cap — the dispute lottery (see DEP-03 §Custody Lottery) supports up to N=15 disputants, but until production reliability data justifies going higher we limit `Q` to 7 (every cosigner can dispute the operator's custody). Lifting the cap or extending the allowed set is a one-line constant change with no script or wire-format implications.

### When a rotation takes effect (`confirmed-vault-v10`)

**A rotation takes effect only once a rung of it confirms** (ruled 2026-12-16; a rule of
`confirmed-vault-v10`, DEP-18, judged under the ledger's active ruleset before the rotating
`QuorumBegin`). Until then the old vault, quorum and expiry stay in force, and the exits,
dormancy spin-outs and migration it records are not paid. Under every earlier ruleset a
`QuorumBegin` takes effect when it is appended, as above, and nothing in this section applies.

(Signet, 2026-12-15: ledgers B, D, H, J and L carried a final rotating `QuorumBegin` whose rungs
never reached the chain. The ledger named a vault that did not exist, its old vault was the only
coins, and no implementation could rotate or confiscate either. D and L ran value operations for a
day under the unexecuted rotation's `quorum_expiry`. And an operator can do the same on purpose:
record a rotation, withhold its rungs, then commit fraud, so that every confiscation is built on an
outpoint that will never exist.)

*Terms.* A **rotating** `QuorumBegin` is one that spends a current vault (it carries
`rotation_rungs`, DEP-03 §Fee ladder). Under this rule it is **recorded** when appended and
**takes effect** at the `RotationConfirm` (DEP-02 disc 48) that names it; in between it is
**pending**. A `QuorumBegin` with no vault to rotate (the first, or the acquirer's first after a
`DisputeAcquire`, DEP-06 §"The acquirer's rotation") funds a vault that was confirmed before any
member cosigned it (DEP-03 §QuorumBegin), so it takes effect when appended, as under every ruleset.
The ledger's **effective `QuorumBegin`** at a sequence is the latest one that has taken effect at
or before it, and the **effective vault** is the vault it created: output 0 of the rung its
`RotationConfirm` names, or the funded vault of a `QuorumBegin` that rotates none.

*Everything reads the effective one.* Every rule that reads "the latest `QuorumBegin`", "the
governing `QuorumBegin`", "the current quorum" or "the current vault" reads the effective one
under this rule, never a pending one. In particular:

- the members whose cosignatures count, the cosignature threshold, and the lifecycle tier
  (§Lifecycle, from the effective `quorum_expiry`);
- §Deposed operator's "at or after the latest `QuorumBegin`";
- DEP-11 §Quorum Rotation's value-moving updates past expiry, and the ground of a
  `quorum_expired` dispute (DEP-06 `QuorumExpired`): a pending rotation's `quorum_expiry`
  never governs, so a value-moving update past the effective expiry is non-conforming however
  many rotations are pending;
- the vault a rotation spends, its fee ladder and the reference feerate (DEP-03), and the
  obligation limit (§Co-Signer Obligations 3: the effective `reserves_amount`);
- the governing `QuorumBegin` of a confiscation and the lottery's recovery voters (DEP-06), with
  the exception under "Disputes" below;
- the dormancy parameters (DEP-20 §8) and the ledger's active ruleset: a pending `QuorumBegin`'s
  `protocol_version` takes effect with it.

*What members cosign between recording and confirmation.* Every update after a pending
`QuorumBegin` is cosigned by the effective quorum, at its threshold for the update's class and
the tier at the update's `block_height` (§Lifecycle), under its `quorum_expiry` and its members'
terms (§Member Terms, the operation expiry window). The members a pending rotation seats sign
nothing for the ledger until it takes effect, though each SHOULD keep a replica from its
`QuorumAddMember` on. The rungs themselves are signed by the members of the vault they spend,
the effective vault, as DEP-03 §Rotation ordering says.

*What recording does.* A rotating `QuorumBegin` is validated when recorded exactly as under
earlier rulesets (its quorum's size, the expiry bound, born expired, the collateral floor, its
rungs as the ladder from the effective vault, the exits due, the dormancy bucket, any migration),
at the effective quorum's cosignature requirement. Recording it does three things: it adds it to the
set of pending rotations, it places the holds below, and it consumes the staged set. The members it
seats, each with the `QuorumAddMember` record (terms, commitment, declared rulesets) it was staged
with, are taken into the pending rotation, and the staged set is emptied, as appending a
`QuorumBegin` always empties it. It changes no active member, `quorum_expiry`, reserves or
collateral amount, active ruleset or reference feerate, and debits no deposit.

*The obligation limit while a rotation is pending* (a validity rule, as §Co-Signer Obligations 3
is). A pending rotation's vault is sized when it is recorded, and can hold less than the effective
vault: exits, spin-outs and migration leave it, and the operator may lower the reserves. Credits
accepted while it is pending must still fit the moment it takes effect. So every update, the
recording `QuorumBegin` included, must leave, for every pending rotation P,

    obligations − paid(P) ≤ reserves_amount(P)

besides `obligations ≤` the effective `reserves_amount`. Here `paid(P)` is the sum of P's
`exit_outputs`, `dormancy_outputs` and `migration_manifest` amounts, and `reserves_amount(P)` is
the amount P records. That amount is every rung's, since a higher rung's extra fee comes from the
collateral (DEP-03 §Fee ladder), so the rung that pays least leaves the same reserves. An update
that breaks this is non-conforming, as one that exceeds the effective reserves is, and every
member refuses to cosign it. It binds only while P is pending. Once one rotation takes effect, the
others are void and the ordinary limit is the effective one again.

*Holds.* While a rotation is pending, what it pays is held, so that no operation can spend money
it may still pay out:

- an exit request named in a pending rotation's `exit_outputs` is **settling**. Its amount is
  already in `locked_balance` (DEP-20 §3). An `ExitCancel` naming a settling request is
  non-conforming, and its `expires_at_height` does not release it while it is settling;
- a deposit named in a pending rotation's `dormancy_outputs` or `migration_manifest` is **held**
  for the amount that rotation pays it. Its available balance is `balance − locked_balance −
  held`, where `held` is the largest amount any pending rotation pays it from these two lists
  (DEP-20 §8.1 never puts a deposit with a locked balance or a pending exit in the bucket, so the
  two kinds of hold never meet). A hold is not part of a balance commitment (DEP-02 §Balance
  Commitments declares `balance` and `locked_balance` only).

A hold changes no balance, so a ledger whose rotation never confirms owes exactly what it owed
before the rotation was recorded, and the effective vault still covers it.

*Taking effect.* `RotationConfirm` names the pending `QuorumBegin` by `content_hash`, the rung that
confirmed by txid, and the block holding that rung by height and hash (DEP-02 TLVs 376–382).
Applying it applies the named `QuorumBegin` at this sequence, exactly as an earlier ruleset applies
a `QuorumBegin` when it is appended: its `quorum_members` (as recorded) become the active set, and
its `quorum_expiry`, amounts (as the `QuorumBegin` records them, rung 0's: which rung confirmed
changes only the collateral on chain, DEP-03 §Fee ladder), `protocol_version` and `reference_feerate_sat_vb` govern from the next update. Its exits settle
(each deposit's `balance` and `locked_balance` debited, the requests removed, DEP-20 §3), its
dormancy outputs and migration manifest debit their deposits by the recorded amounts (what was held,
§Holds), and it
consumes its `DormancyNotice` (DEP-20 §8). Every other pending rotation spent the same vault, which
the named rung has now spent, so it is **void**: its holds are released, the requests it named
are pending again (and released at once if their `expires_at_height` is at or below this update's
`block_height`), and its notice is outstanding again unless the named rotation consumed it.

*Who is seated, and what stays staged.* The active set becomes exactly the members the rotation
took in when it was recorded, with the records they were staged with then. Nothing staged or
removed since changes it: a member removed after recording is still seated, since its key is in
the vault script. An operator that does not want it seated supersedes the rotation first, or
removes the member afterwards. The staged set is emptied again. Any consents staged since recording
were for a rotation of the vault this one has just spent, so the next rotation seats only members
staged after this `RotationConfirm`, each by a fresh `QuorumAddMember` (DEP-11 §Rotating without a
silent member). A member this rotation seated is therefore never also staged. It is re-staged, like
every member, before the rotation after.

*A rotation that confirms late.* A rung of a pending rotation can confirm after that rotation's
own `quorum_expiry`, which was checked only against its recording `block_height` (born expired).
It still takes effect: the chain has moved the coins, and the ledger follows the chain. The
`RotationConfirm` is cosigned as above (an establishment operation, so its own threshold is the
outgoing quorum's tier at its height). From the next update the ledger is under the new quorum and
its expiry, already past, so it is straight into the expiry cascade (§Lifecycle): value-moving
updates are uncosignable, establishment operations take the tier that the new `quorum_expiry` and
the update's height give, the vault's own post-expiry tiers are open on chain, and a
`quorum_expired` dispute grounded on the new `quorum_expiry` may be entered. Nothing is owed for the
delay itself. An operator that wants to avoid this supersedes a pending rotation whose expiry is
near (above), with a fresh quorum.

A `RotationConfirm` is an establishment operation (§Lifecycle), cosigned by the effective quorum,
the one it replaces, at that quorum's establishment threshold for the tier at its `block_height`,
so it can be recorded however late. Like a `QuorumBegin`, it carries no balance commitment: what it
debits is fixed by the `QuorumBegin` it names. A member
cosigns it only if:

1. the named `QuorumBegin` is pending on its replica, and the rung is in its `rotation_rungs`;
2. its own chain holds the rung in the named block, at the depth it requires of a first
   `QuorumBegin`'s vault (DEP-03 §QuorumBegin: by default 6 on mainnet, 3 on testnet and signet,
   1 on regtest). A chain view that cannot tell (the block not yet seen, the depth not reached)
   refuses for now, with a retryable reason.

The operator MUST append the `RotationConfirm` within `service_response_blocks` of its rung
reaching that depth (DEP-11). Until it does, the old quorum's expiry keeps running, so the delay
costs only the operator. Once a member's chain shows a rung of a pending rotation at that depth,
the member MUST NOT cosign another rotating `QuorumBegin` of the ledger: that one would spend a
spent vault.

*Why it is deterministic.* Every effect of a rotation on the ledger is applied at a recorded
update, so replaying a ledger reads nothing from the chain, and every replayer reaches the same
state whatever its chain shows, whenever it replays, and from whatever history it holds. The chain
is read in exactly two places, and neither makes a verdict depend on a height nobody recorded:

- a member deciding whether to cosign a `RotationConfirm` (above). Its confirmation depth is the
  same margin every on-chain check in this protocol relies on. A reorganisation deeper than it,
  after the `RotationConfirm` is recorded, is outside the model, as it is for a first
  `QuorumBegin`'s vault. A shallower one before it only delays it.
- a judge of a spend, which reads which outpoint the spend consumed from the spend's own input
  (DEP-03 §Fee ladder), never from the unspent output set.

A `RotationConfirm` whose rung is not in the named block is a `NonConformingUpdate` against its
signers. Only a judge holding the named block can prove it: one that sees the block without the
rung proves it, and one that cannot find the block reaches no verdict. A block not on a judge's
chain is never a fault (DEP-02 §Block height and hash), so missing chain data never becomes an
accusation. A ledger replayed under a ruleset without this rule needs no `RotationConfirm`, and
one that carries one anyway is non-conforming there (an unknown operation).

*Superseding a rotation that does not confirm.* While a rotation is pending, the operator MAY
record another rotating `QuorumBegin`. It spends the effective vault, the same outpoint as the
pending one, so the rungs of all the pending rotations conflict and at most one of them ever
confirms. That one pays its own exits, and no exit is paid twice. The new rotation's due set is
computed from the ledger as always (DEP-20 §3), so it names again every request a pending rotation
is settling: those are still pending requests. A pending rotation stays pending, not void, until a
`RotationConfirm` or a confiscation spends the vault: its rungs exist and may still confirm, and if
one does, that is the rotation the `RotationConfirm` names. Holders of rungs (DEP-03 §Rotation
ordering, step 4) broadcast only the latest pending rotation's.

A member cosigns a superseding `QuorumBegin` only once every pending rotation of the vault has had
its ladder's window: the tip is at least `h + 6 × r`, with `h` that rotation's `block_height` and
`r` its number of rungs, so its top rung has been broadcast for 6 blocks without confirming. This
is cosign policy, not a validity rule: it keeps an operator from churning rotations while the
depositors' exits wait, and a judge never reads it.

*If it never confirms.* A pending rotation that never confirms never takes effect. The effective
quorum keeps cosigning under its own expiry. When that expiry passes, value-moving updates become
uncosignable (DEP-11), and the expiry cascade, re-establishment and `quorum_expired` disputes all
run against the effective vault (§Lifecycle, DEP-06 §Race). The exits it was settling stay locked
and due. The operator's duty to pay them (DEP-20 §3) is met only by a rotation that takes effect,
and its censorship clock runs from the cutoff as before. The pending rotation ends when a later
rotation takes effect, or when a confiscation of the effective vault confirms.

*Disputes.* A dispute's vault is the effective vault at its fork point, so a rotation pending at
the fork point shields nothing. The confiscation is built by the effective quorum's voters, under
the effective expiry's tiers, and the fork point's obligations include every exit and spin-out the
pending rotation would have paid, since none was paid. So an operator that records a rotation,
withholds its rungs and then commits fraud is confiscated from the vault it actually holds.

If instead the effective vault was spent by a rung of a rotation pending at the fork point (the
operator broadcast it in a race with the confiscation, or it confirmed while a freeze kept its
`RotationConfirm` from being recorded, §Deposed operator), the dispute's vault is that rung's
output 0. The confiscation is built and judged as if that rotation had taken effect at the fork
point: its quorum the voters, its expiry the tiers, its settlement applied to the obligations.
That is exactly how every earlier ruleset reads a `QuorumBegin` at or before the fork point. A
judge knows which case it is in from the confiscation's input, which names the vault it spends; who
builds or votes on one, from its own chain, once a block holds the rung. In detail:

- *Which rotations.* Those pending at the highest `last_valid_sequence` any `DisputeEnter` that may
  count names. One recorded past it is not followed.
- *The scope.* The followed `QuorumBegin` is the dispute's Q (DEP-03 "The dispute"). An entry that
  forks below it disputes the vault the rung spent, and is no part of this dispute; the fork point is
  the lowest of those that remain, and the rotation takes effect there.
- *The ruleset* the dispute is judged under stays the one in force at the fork point, even when the
  followed `QuorumBegin` names another. Otherwise an operator could choose an earlier one for its own
  confiscation by recording a rotation to it.
- *Expiry.* A `quorum_expired` entry is judged against the followed rotation's `quorum_expiry`.
- *Who may enter.* A member a pending rotation seats may enter and arm like one of the effective
  quorum (DEP-06 §Enter), since the dispute needs its vote if the rung confirms. Replicas keep its
  fork.

Vector: `followed_rung.json`.

`confiscation-held` (cl-deposits, 2026-12-16: hold every confiscation while the governing
`QuorumBegin`'s rungs never confirmed) is therefore unneeded under this rule, because the effective
vault always exists on chain: it was created by a confirmed rung, or checked on chain when
cosigned. Any spend of it is either a rung of a pending rotation (followed, as above), a
confiscation, or an `UnauthorizedVaultSpend` (DEP-06).

A `DisputeAcquire` is judged the same way: its claim descends from a confiscation that spent the
effective vault at its dispute's fork point, or a rung of a rotation pending there. Only one of
these ever exists on chain, so accepting either names no second dispute.

*Expiry disputes and re-establishment.* A `quorum_expired` dispute's ground is the effective
`quorum_expiry` at its `last_valid_sequence`. A pending re-establishment answers it only once its
rung confirms. That is already `strict-lottery-v8`'s reading (§When a `quorum_expired` dispute
ends), which this ruleset carries: the `reestablished` yield names the `QuorumBegin` whose rung
confirmed, which is the one a `RotationConfirm` names or will name.

*The acquirer's rotation* (DEP-06 Phase 4) is unchanged. Its first `QuorumBegin` rotates no
vault, so it takes effect when recorded. The rotation it then begins at once to pay the exits
due at custody is a rotating `QuorumBegin` like any other, and is pending until its rung confirms.

*Superseding.* A rotation that supersedes a pending one spends the effective vault, at the confirmed
rung of its ladder, even while a rung of the superseded rotation spends that vault in the mempool:
its members cosign it and sign its rungs, and the chain decides between the two. The operator plans
it only when its members could cosign it: the ladder's window has passed and no rung has confirmed.

Vectors (with the implementation): `pending_rotation_readers.json` (DEP-03 §The dispute),
`rotation_effect.json` (the state after recording, after a
`RotationConfirm`, after supersession, a credit refused by a pending rotation's obligation limit,
the staged set, a late confirmation past the new expiry, and under `yield-evidence-v9` for contrast);
`rotation_confirm_cosign.json` (the cosign checks).

### Removing Members

`QuorumRemoveMember` (disc 44) takes effect **immediately** on the ledger — the named member is dropped from both the active set and the pending set on apply. No subsequent `QuorumBegin` is required for the member to lose voting rights. However, the on-chain Taproot UTXO still encodes the pre-remove member set, so spends continue to require the removed member's signature until the next `QuorumBegin` rotates the multisig. This creates a window in which ledger-level cosig thresholds use the shrunken quorum while on-chain spends cannot proceed without the departing member — operators typically follow a `QuorumRemoveMember` with a `QuorumBegin` in the next ledger update to close the window.

Unlike `QuorumAddMember` (staged) the remove is immediate because the point of removing a member is usually that they have misbehaved or gone silent; making the operator wait until the next rotation to strip voting rights would let a captured member keep vetoing updates in the meantime.

## Collateral

Collateral is a portion of the operator's own UTXO, held in the same Taproot output as reserves. The quorum controls both reserves and collateral. If the operator misbehaves, the quorum confiscates the collateral directly — no cross-ledger coordination required.

### Structure

The operator's UTXO is split into two portions:

    UTXO = reserves + collateral

- **Reserves**: the deposit capacity — wallets can deposit up to this amount
- **Collateral**: the security bond — cannot be used for deposits, at risk of slashing

Both live in the same Taproot output, controlled by the same quorum via tiered spending paths (see DEP-03). Both `reserves_amount_msats` and `collateral_amount_msats` are declared in `LedgerOpen` and `QuorumBegin`. Co-signers MUST verify that `reserves_amount_msats + collateral_amount_msats` equals the on-chain UTXO value (in msats). `QuorumBegin` may update either value (e.g., to adjust the ratio), subject to quorum member agreement via co-signature.

### Collateral floor

*A rule of `anchor-ladder-v5`, judged under the ruleset the `QuorumBegin` names (DEP-18).*

Collateral is a floor on the vault's split, not a cap on credits. Each member MAY require a
minimum collateral share in its `QuorumAddMember` (`min_collateral_bps`, DEP-02 type 314); the
quorum's floor is

    c_min_bps = max(2000, min_collateral_bps of every member the QuorumBegin promotes)

and every `QuorumBegin` MUST satisfy `collateral_amount × 10000 ≥ c_min_bps × (reserves_amount +
collateral_amount)`. The spec-wide lower bound of 2000 bps (20%, so the deposits' share R ≤ 0.8)
follows the collateral-ratio analysis (cl-deposits docs/TRUST-MODEL.md §2h), beyond which the
collusion tolerance falls below a quarter of operators in every seating; quorums attested under
DEP-21 might later justify a lower bound. A cosigned `QuorumBegin` below the floor is
`NonConforming` (DEP-19 §5).

### Slashing

When the operator is proven non-conforming (see DEP-06), the quorum confiscates the entire UTXO. The collateral portion is the operator's real loss — deposits are owed back to depositors, and reserves not covering obligations are the operator's own funds (an operator may hold deposits on their own ledger, so excess reserves are not a dependable penalty). The lottery winner (see DEP-03) takes over the ledger and inherits obligations; the slashed value (excess reserves + the operator's full collateral) goes to the same lottery output, which the single winner claims, and the winner provides *replacement* collateral on lottery claim (DEP-03 §Punitive custody). Every grounded armer has an equal chance at it, so every honest member is incentivized to dispute; a key the dispute's grounds convict is never a participant (DEP-03 §The accused never win).

If the operator misbehaves as a **quorum member** on another operator's ledger (e.g., co-signs a non-conforming update), proof of this misbehavior can be presented to the misbehaving member's own quorum, triggering slashing on their own ledger.

### Multi-Ledger Operators

Operators SHOULD run multiple ledgers (recommended: 3-5) with **independent quorums** per ledger. This provides:

1. **Contagion**: misbehaviour proven on one ledger is punishable on every other ledger the operator runs whose quorum holds an honest majority (DEP-19 §5–6), so the operator's total collateral is at stake, not one ledger's. How much this bounds a coalition depends on quorum composition, not on the count of ledgers alone (see §Security Model).
2. **Capital efficiency**: the same total UTXO is split across ledgers, each with independent security.

The UTXO is split evenly: each ledger gets UTXO/L in reserves and UTXO/L in collateral (for L ledgers).

## Obligation Limits

A ledger's total obligations — the sum of every deposit's `balance` — must not exceed the reserves amount (`reserves_amount_msats`, from LedgerOpen and then each QuorumBegin). Collateral is not a cap on obligations.

The rule is judged on the state an operation leaves, at three points:

- **A credit.** After an `OnchainCredit` or an `InvoiceCredit` (alone or in a `Batch`, each inner credit against the state the ones before it left), obligations must not exceed reserves. The two are held to the same rule: how the value arrived changes nothing. While a `DormancyAccept` is outstanding (DEP-20 §8.3) its `accepted_total_msats` is held back too: a credit of `amount` is valid only if obligations + `amount` + `accepted_total_msats` ≤ reserves.
- **A QuorumBegin.** It sets the reserves; its `amount` must be at least the obligations it leaves (after its exits, spin-outs and migration are debited). Under `confirmed-vault-v10` one that is recorded as pending sets nothing yet and is not judged against the reserves in effect: it is held, with every later update until it takes effect, to the limit of §"When a rotation takes effect".
- **A promise.** An operator does not make a funding offer or an invoice it could not credit (DEP-10 §Obligation Limits). While a rotation is pending that counts its reserves too, with what it pays.

A ledger that has begun a quorum is always held to the rule, whatever reserves it declared: one whose QuorumBegin declared none can owe nothing. Whether the rule binds a ledger *before* its first QuorumBegin that declared no reserves at LedgerOpen is **not yet decided** (such a ledger has no vault, no bond and no cosigner; cl-deposits does not hold it to the rule, the reference's conformance check does).

A credit or a QuorumBegin that breaks the rule is refused by every cosigner and, once committed, is a `NonConformingUpdate` (DEP-06). A `TransferComplete` is judged the same way on the state it leaves; it raises nothing, so it is refused only on a ledger that is already over. No other operation is judged by this rule: the rest move value inside the ledger or take it out and never raise obligations. A `MigrationCredit` is not judged by it either: its accept reserved the room when it was cosigned, the credit is owed (DEP-20 §8.3 *Proof*), and the migration output it records backs it until the next rotation splices it into the vault.

Test vector: [`vectors/reserve_rules.json`](vectors/reserve_rules.json) (credits and QuorumBegins at and one msat past the edge, in and out of a `Batch`; and what an operator may promise).

### Balance Accounting Model

Each deposit has two fields:

- **`balance`**: the total obligation the operator owes for this deposit (msats). This is the authoritative figure counted toward the ledger's obligations.
- **`locked_balance`**: a subset of `balance` that is currently earmarked for in-flight operations (pending transfers, invoice locks). It is not a separate bucket of funds and is not additive with `balance`.

Per-deposit spendable funds are `available_balance = balance - locked_balance`. Locking funds for an in-flight operation does not change the deposit's `balance` or the ledger's total obligation — the funds were already counted. Only settlement (credit/debit/fulfill) changes `balance`.

### Security Model

The Tier 0 spending path (DEP-03) is a quorum majority without the operator. This is what makes confiscation possible, and it means a quorum majority custodies the operator's entire vault. The arithmetic below bounds what a coalition gains from *ledgers it operates*; it does not bound theft of honest operators' vaults by a coalition holding a quorum majority, nor the case where the signing keys hold no slashable collateral. Those are bounded by quorum composition (DEP-19 §10) rather than by collateral. The simulation results assume wallets deposit only on honest operators and that colluding operators expose every key.

Consider an operator with UTXO = U, reserves fraction R, collateral fraction C = 1-R:

- **Per ledger**: reserves = U×R/L, collateral = U×C/L (for L ledgers)
- **Attack gain**: at most U×R/L per compromised ledger (stolen deposits)
- **Attack cost**: U×C/L per ledger where quorum retains honest majority (collateral slashed)

With R=40%, C=60%, L=5: each compromised ledger yields 0.08U in stolen deposits, but each slashed ledger costs the attacker 0.12U. The attacker must compromise more ledgers than they lose — which requires controlling majority of most quorums simultaneously.

Simulation results (N=50 operators, Q=5, 500 trials, sybil-optimal attacker):

| Reserves | Collateral | L | Max safe sybil% |
|:---:|:---:|:---:|:---:|
| 50% | 50% | 1 | 29% |
| 50% | 50% | 3 | 35% |
| 50% | 50% | 5 | 39% |
| 40% | 60% | 5 | 49% |
| 33% | 67% | 3 | 49% |

See PROPOSAL.md for full simulation methodology and parameter sweep.

## Co-Signer Obligations

Quorum members must maintain a full state replica of any ledger they co-sign for. Before co-signing an update, the member MUST verify:

1. **Chain continuity**: the update's `previous_hash` matches the member's last validated `chain_hash`
2. **State validity**: the operation can be applied to the member's local state replica without error (deposit exists, sufficient balance, valid fees, etc.)
3. **Obligation limits**: the running total of obligations does not exceed reserves. This is the only limit on credits: collateral is not a cap on obligations
4. **Collateral preservation**: operations do not reduce the collateral portion below `collateral_amount_msats`; reserves fall only through rotation exits that reduce obligations equally (DEP-20 §3)
5. **Collateral floor** (for a `QuorumBegin`): `collateral_amount × 10000 ≥ c_min_bps × (reserves_amount + collateral_amount)`, below
6. **Operator not deposed**: custody has not moved, and the ledger is not under a freezing dispute
   (below)

**Deposed operator.** A member MUST refuse to co-sign any update of the operator's chain once:

- **custody has moved**: a `DisputeAcquire` on any fork of the ledger names a new custodian, or
- **the member itself** has entered a dispute on the ledger whose `last_valid_sequence` is at or
  after the latest `QuorumBegin`, for any reason other than `quorum_expired`, or
- **a majority of the quorum** (`floor(n/2) + 1` of the current members) has entered such a dispute.

Under `strict-lottery-v8` (DEP-18; judged under the ruleset of the ledger's latest `QuorumBegin`)
two of these read differently:

- **A rotation does not end a fraud dispute.** A dispute on any ground other than
  `quorum_expired` freezes co-signing whatever its `last_valid_sequence`: a later `QuorumBegin`
  does not scope it away. Only an expiry ground is answered by a fresh quorum (§When a
  `quorum_expired` dispute ends); a fraud ground stands until its dispute resolves (DEP-06). A
  rotation cosigned by members who never disputed would otherwise lift the freeze on an operator
  the disputants proved at fault (ruled 2026-11-10: "no"). A member that entered a fraud dispute
  never again extends that operator's chain: there is no retraction.
- **Custody moves only on a confirmed claim.** A `DisputeAcquire` counts only once its
  `claim_txid` is confirmed on chain (DEP-06 §Claiming). One whose claim is unconfirmed, or never
  reached the chain, deposes no one; a member reads it again as the chain changes (ruled
  2026-11-10: "yes").

A dispute counts in every state it reaches (open, armed, yielded or acquired). A `quorum_expired`
dispute does **not** freeze co-signing: it is respectful, and the operator's re-establishment
(`QuorumBegin`, DEP-05 §Lifecycle) is exactly the update its members must still be able to sign.
A dispute is a `quorum_expired` dispute whenever its ground is the quorum's expiry, however the
member came to it: from its own expiry watch, or from a `QuorumExpired` proof (DEP-06) it received.
Its `DisputeEnter` carries reason `quorum_expired`, never a generic reason a peer would count as
freezing. (Signet soak, 2026-10-23: reference members disputed two expired cl ledgers on a received
`QuorumExpired` proof with the reason `auto_dispute`, froze, and the ledgers could never rotate.)
Implementations agree on the cases in the shared vector `cosign_refusal.json` (its `ruleset` and
`acquire_confirmed` fields carry the `strict-lottery-v8` readings).

**The ground of a dispute.** A `DisputeEnter`'s `reason` names its ground: `quorum_expired`, or the
DEP-06 proof type it rests on in snake_case (`non_conforming_update`, `equivocation`,
`unauthorized_vault_spend`, ...). A member writes the ground, never a generic label. A record that
carries a generic reason (`auto_dispute`, `fraud`, written before this rule) is judged by its
ground as the record shows it: it is a `quorum_expired` dispute iff it carries an expiry anchor
(`anchor_block_height`), or it cites no fraud proof (`fraud_proof_hash`) and its update's
`block_height` is past the `quorum_expiry` of the `QuorumBegin` governing at its
`last_valid_sequence`. Every rule here that asks whether a dispute is a `quorum_expired` dispute
(freezing, ending on re-establishment) asks it of the ground, not the label. (Signet soak,
2026-10-28: reference members' expiry disputes written as `auto_dispute` kept freezing ledgers
after the label rule above was fixed, because the records were older than the fix.) Vector:
`dispute_ground.json`.

**When a `quorum_expired` dispute ends.** Its ground is the expiry of the `QuorumBegin` governing at
its `last_valid_sequence`. Re-establishment answers exactly that ground: once the operator's chain
holds a `QuorumBegin` after the dispute's `last_valid_sequence`, the dispute is over unless its
confiscation already confirmed (DEP-06 §Race). Its disputant MUST yield (`DisputeYield`) and release
its pledge, whether or not it armed: an un-armed disputant yields too (DEP-06 §"Where a yield is
valid": a disputed fork takes a `DisputeYield`), so no `DisputeEnter` on an
answered ground stands for good (signet soak, 2026-11-14: three reference members left theirs on
ledger J after its post-expiry rotation). Under `yield-evidence-v9` that yield names the
re-establishing `QuorumBegin` by its `content_hash` (`reestablished`, DEP-06 §"What a yield must
say"), so a stand-down read off the chain tip alone, which names nothing, is never signed. No member
arms on it, and none signs a confiscation for it.
Vector: `post_expiry_rotation.json` (its `outcome` cases). This is judged from the
ledger, not from the chain tip: the re-established quorum may itself have expired since, and that
later expiry is a new ground, which takes a new `DisputeEnter` whose anchor is past the new
`quorum_expiry`. A member MUST NOT let a live dispute on an earlier ground stand in for it.
(Signet soak, 2026-10-27: cl members kept expiry disputes opened before their operators
re-established, because they only stood down while the new quorum was live. When the new quorum
expired too they opened no new dispute, and the reference members, rightly, refused to arm on an
anchor older than the current expiry, so neither path could close the ledger.) Vector:
`expiry_dispute_ends.json`. Our own fork on the answered ground, armed or not, carries no later dispute of
the ledger, which forks afresh (under `strict-lottery-v8`, once the re-establishment's spend
confirmed). The ledger's latest `QuorumBegin` is the one that answers, wherever it lies: an
implementation that keeps only a recent window of a ledger in memory MUST NOT judge it from that
window. (Signet soak, 2026-11-22: deposits-rust ref4's un-armed fork of ledger 0aeebcc5 at 359090 was
re-established at 359228; its 50 000-update window began past the last `QuorumBegin`, so it never
yielded, and it carried the dispute of the re-established quorum's own expiry.) Vector:
`expiry_dispute_ends.json` (its `fork_reuse` cases, and the `ended` case naming a
`history_window_from`).

**Under `strict-lottery-v8`, only a confirmed re-establishment ends it** (DEP-18; judged under the
ruleset at the dispute's fork point, never under the `QuorumBegin` being judged; ruled 2026-11-15 as
an amendment to the post-expiry rotation rule, following the standing reading that only confirmed
spends decide, as for an acquire). The dispute ends once some `QuorumBegin` after its
`last_valid_sequence` has its spend of the vault confirmed (a rung of its ladder in a block; a
`QuorumBegin` that funds a fresh vault rather than rotating one was checked on chain when it was
cosigned). A recorded `QuorumBegin` that is still unspent leaves the dispute standing: its disputant
does not yield, members still arm on it and sign its confiscation, and the race (DEP-06 §Race) goes
on until one of the two spends confirms. Neither a mempool rotation nor a mempool confiscation
decides it. (Regtest, 2026-11-15: a reference member yielded its armed stake when the operator
recorded a post-expiry `QuorumBegin`, while its own confiscation of that vault sat in the mempool.
The confiscation then confirmed and the rotation never could.) Rulesets before v8 keep the reading
above. Vector: `expiry_dispute_ends.json` (its `ruleset` cases).

If any check fails, the member MUST refuse to co-sign. The chain continuity check (1) is the primary defense against parallel chains — if the operator has published a non-conforming update that the member rejected, subsequent updates will have a different `previous_hash` and the member will refuse.

### Operation expiry window

A `QuorumBegin` MAY carry `max_op_expiry_blocks` (DEP-02 TLV 375, odd, optional): the quorum's
window for the `expiry` of the depositor-signed operations it cosigns (DEP-17 §nonce and expiry).
The operator records it when it forms or rotates a quorum; it governs until the next
`QuorumBegin`. The suggested default is 1008 blocks.

- **Within the window a member MUST cosign.** An operation whose `expiry` is at most the carrying
  update's `block_height` plus `max_op_expiry_blocks` is no ground for refusal: a member cosigns
  it if it passes every other check above, and an operator accepts the request that carries it. A
  `CosignRefusal` that cites the window for such an operation is an unfounded refusal (DEP-19 §9).
- **Past the window a member MAY refuse.** It is not obliged to cosign, and the operator is not
  obliged to accept the request. If the quorum cosigns such an operation anyway, it folds and
  conforms like any other.
- **No conformance rule reads the window.** The fold and every conformance check accept any
  `expiry`; only DEP-17's two rules judge it (an `expiry` below the update's `block_height`, and
  nonce uniqueness). A quorum whose `QuorumBegin` carries no window, every quorum seated before
  this field existed included, obliges its members to cosign whatever `expiry` an otherwise valid
  operation carries, as before.

A wallet signs an `expiry` within the window of the quorum it is addressing; its default is its
chain tip plus 144 blocks, capped at that window. The height is the one DEP-17's expiry rule
reads: the carrying update's `block_height`, which DEP-02 §Block height and hash bounds to the
operator's tip. Vector: `cosign_expiry_window.json` (the decision); the TLV encoding is in
`quorum_begin_expiry_window.json`.

(Signet soak, 2026-12-08: the reference clients signed `expiry = u32::MAX` on every operation, so
no accepted nonce ever expired. One deposit on ref4 held 68,672 of them, and the operator's
cost per operation grew with that set until its nodes used two to five cores at constant
traffic.)

### Cosignature Threshold

The number of distinct quorum-member cosignatures an update requires depends on the operation's *class* and the *lifecycle tier* at the update's `block_height`. See §Lifecycle below for the full schedule.

Within the active period (`block_height < quorum_expiry`) every update requires `floor(n/2) + 1` cosignatures from distinct quorum members. This ensures a majority of the quorum has validated every update. Since each cosigner verifies chain continuity from their own tip, the operator cannot obtain a majority for two different updates at the same sequence number — at least one member of any majority will have already signed the other version and will refuse.

Past `quorum_expiry`, value-moving operations become uncosignable (no threshold authorizes them); only *establishment operations* (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`) can still be cosigned, and their required threshold cascades through the tiers in §Lifecycle as time passes.

**A rotation past expiry is allowed, never owed** (every ruleset; it judges nothing; ruled 2026-11-14: "we can allow it, but we can't require members to sign"). An operator that missed its deadline MAY re-establish: a `QuorumBegin` past `quorum_expiry` is valid at the threshold of the tier at its `block_height`, as any other, until a confiscation of the vault confirms (DEP-06 §Race). Expiry released the members from their commitment, so none is obliged to take part:

- A member MAY cosign the rotation's establishment operations, consent to a seat in the new quorum (DEP-11), and sign its rungs, exactly as it would before expiry. It MAY equally refuse any of them, by its own policy.
- A refusal is never a fault. No proof, dispute or arm is grounded on it, and it is not silence that counts against the member in any liveness or penalty sense. Its only consequence is DEP-11's: a member whose consent has not arrived is not seated.
- The new quorum is validated as any `QuorumBegin` is (its size, its threshold under the current tier, each seated member's `QuorumAddMember`, the expiry bound). It is the set of members that consented; nothing requires one of the expired quorum to appear in it.

An implementation SHOULD cosign a post-expiry rotation by default when it would have cosigned the same rotation before expiry, and let its operator turn that off: re-establishment rescues an honest operator whose rotation was held up by others (signet soak, 2026-11-14: ledgers H, J and L, whose operators lost their rotation window to a defect in their own history lookup, re-established past expiry with their cl and reference members' cosignatures, and no confiscation followed). Vector: `post_expiry_rotation.json` (its `cosign` cases).

**A rotation is recorded only at its rungs' answer floor** (every ruleset; it changes no validity; signet soak, ledger C, 2026-11-16, found 2026-11-19). The tier a rotation's rungs spend is fixed when they are planned (DEP-03: the highest tier whose CLTV is satisfied then), while its `QuorumBegin`'s threshold is that of the lifecycle tier at its `block_height`. When a vault tier opens between the two, a `QuorumBegin` cosigned only to its own requirement can carry fewer cosignatures by the rungs' tier than DEP-06 §Spend challenge asks of the answer to a challenge of them, and then nothing answers the rungs: C's rescue was planned at tier 0 (5 of 8, the operator among them) just before tier 1 opened and recorded just after, with the 3 cosignatures tier 1 asks, where an answer at tier 0 needs 4. Its rung was signed by five, confirmed, challenged, and the lapsed challenge proved all five signers, the operator included. So:

- An operator MUST NOT record a rotating `QuorumBegin` unless its valid cosignatures by keys of the tier its rungs spend, with its own signature when its key is one of them, reach that tier's threshold (its **answer floor**). Short of it, it records nothing and plans the rotation again, at the tier then open.
- A member MUST NOT sign the rungs of a `QuorumBegin` below that floor: the rungs would be a spend no judge can answer by the tier floor, and every signer is among its accused.

The floor binds what is recorded from now on. A rotation already recorded below it, final under the ledger's own threshold where it was recorded, is answered under `strict-lottery-v8` by DEP-06 §Spend challenge's recorded-threshold answer (ruled 2026-11-19), so a rescue like C's stops drawing proofs; that rule asks no fewer cosignatures than this section did when the `QuorumBegin` was recorded.

Vector: `rotation_answer_floor.json` (the signet updates themselves).

### Cosign Rounds

A cosignature signs `cosign_data || member_ledger_hash` (DEP-02 §Co-signing). It is bound to that
update and to nothing about when it arrived. A cosignature that reaches the operator after it stopped
waiting is still valid for that `cosign_data`.

- **Keep late cosignatures.** An operator MUST NOT discard a cosignature only because it arrived late.
  It keeps every cosignature that verifies over a `cosign_data` it requested, one per member. A retry
  of the same update (identical `cosign_data`) starts from those, and asks the members only for the
  rest. Once the operator signs a different update at that sequence, the kept cosignatures are dead.
  It never attaches them to other bytes, and it may drop them.
- **Only the quorum's.** An operator MUST ignore a cosignature by a key outside the set the update is
  judged against (the active quorum, or the staged members for a first `QuorumBegin`), valid or not:
  anyone can answer a request on the relays, and an update carrying such a signature is refused.
- **`cosign_response_seconds`** (advisory, default 30): the time a member has to answer a cosign
  request, and so the least an operator waits before calling a round short. A member SHOULD answer
  within it, and SHOULD answer cosign requests ahead of other relay traffic. Wall-clock time is not on
  chain, so a late answer is not provable and is not a fault. The provable obligations stay
  block-based (`service_response_blocks`, DEP-11).

Without this rule a member that answers in 12 s, behind a burst of relay traffic, is never counted
against a 10 s deadline. Each retry is a new request, which arrives as late as the one before it.

- **Catching up to answer.** A cosign request for sequence `s` is not authenticated until the member
  has checked the update it carries, and anyone can publish one. A member whose replica is at `h` MAY
  fetch the missing updates from the relays before answering, but only when `1 <= s - 1 - h <= 4`, no
  fetch of that ledger is already running, and at least 2 s have passed since the last one it started
  for that ledger. Otherwise it answers from its replica as it stands (a refusal, if it is behind),
  and leaves a wider gap to its ordinary resync. It MUST NOT wait for its own chain tip to reach the
  request's `block_height` when that height is more than 6 blocks above it (DEP-02 §Co-signing). Vector:
  `catchup_gate.json`. The same holds for a consent request (§Consent): anyone can name any ledger
  in one, so a member reads the relays for a ledger on that account at most once in 10 s, and
  otherwise answers that the request may be retried.

Without that bound every request ahead of a member was a relay fetch on the member's one cosign lane,
whoever sent it (red team, 2026-12: deposits-rust fetched on every such request, and cl-deposits
fetched any gap and waited up to 10 s for a far-future `block_height` first).

### Conformance

Co-signing without state validation is non-conforming — a member who co-signs an update that violates obligation limits is complicit in the violation and may have their own collateral slashed on their own ledger(s).

### Membership Duration

Quorum membership duration is limited by `quorum_expiry` — the shortest member's `membership_until`. Before this block, the operator should refresh the quorum via a new `QuorumBegin` to reset the lifecycle and keep the full strict-majority cosign protection active. Missing the deadline is **not** fatal — see §Lifecycle for the graceful self-rescue path.

**Quorum expiry.** A `QuorumBegin`'s `quorum_expiry` MUST NOT exceed the shortest `membership_until` among the members it seats, as recorded in their `QuorumAddMember`s. Members that declared no `membership_until` impose no bound. The operator may shorten a member's commitment, never extend it. A `QuorumBegin` past the bound is non-conforming (`quorum_expiry_exceeds_commitment`), and every validator refuses it. An operator proposes `min(current_block + its own window, that bound)`. Its window is local policy; the suggested default is 4320 blocks. Vector: `quorum_expiry.json`. (Signet soak, 2026-10-24: the reference operator proposed `current_block + 4320` regardless of the members' commitments, so every rotation was refused and its ledgers ran into expiry. cl-deposits proposed the bound but did not check it as a validator.)

**Born expired** (a rule of `anchor-ladder-v5`, judged under the ruleset the `QuorumBegin` names; DEP-18). A `QuorumBegin` whose `quorum_expiry` is at or below its own `block_height` is non-conforming (`quorum_expiry_not_after_block`), and every validator refuses it: the quorum it seats would be past expiry from its first update, so the rotation buys nothing and spends the vault's fee. An operator whose members' commitments are at or below the current block collects fresh consents (new `QuorumAddMember`s with a later `membership_until`) before it rotates. Vector: `quorum_expiry.json` (cases `born_expired`, `expiry_at_block`). (Signet soak, 2026-10-28: a reference operator rotated at height 9341 to `quorum_expiry` 7181 from members' stale commitments, and immediately tried again.)

### Lifecycle

A quorum's authority cascades through tiers anchored to `quorum_expiry`. At each tier the off-chain cosignature threshold for *establishment operations* (`QuorumAddMember`, `QuorumRemoveMember`, `QuorumBegin`) matches the on-chain spending tier from DEP-03 §Spending Tiers, so the two layers can never disagree about who has authority at a given chain tip. *Non-establishment operations* (every other op type — `InvoiceLock`, `OnchainFulfill`, transfers, etc.) are only cosignable in Tier 0; past `quorum_expiry` they become uncosignable until a fresh `QuorumBegin` resets the schedule.

| # | Event                          | Block                   | On-chain tier | Off-chain cosign threshold                              |
|---|--------------------------------|-------------------------|---------------|---------------------------------------------------------|
| 0 | begin                          | `H0 = QuorumBegin block`| Tier 0        | initial QuorumBegin signers (see §QuorumBegin)          |
| 1 | (rotation expected)            | `< quorum_expiry`       | Tier 0        | majority of cosigners                                   |
| 2 | quorum expiration              | `quorum_expiry`         | Tier 0 ends   | (value-moving ops become uncosignable)                  |
| 3 | majority confiscation          | `quorum_expiry`         | Tier 0        | majority cosigners → DEP-06 `QuorumExpired` confiscation |
| 4 | minority re-establishment      | `quorum_expiry + 720`   | Tier 1        | operator + minority (`ceil(n/2) - 1`) cosigners → degraded `QuorumBegin` |
| 5 | minority confiscation          | `quorum_expiry + 720`   | Tier 1        | minority cosigners → degraded DEP-06 confiscation        |
| 6 | solo-member re-establishment   | `quorum_expiry + 4032`  | Tier 2        | operator + one cosigner → degraded `QuorumBegin`         |
| 7 | solo-member confiscation       | `quorum_expiry + 4032`  | Tier 2        | one cosigner → degraded DEP-06 confiscation              |
| 8 | solo operator re-establishment | `quorum_expiry + 8064`  | Tier 3        | operator alone (no cosignatures required)                |

At every post-expiry tier, both *re-establishment* (operator-initiated `QuorumBegin`) and *respectful confiscation* (cosigner-initiated `QuorumExpired` dispute — see DEP-06) become available simultaneously. The two paths race for the same on-chain reserves UTXO; whichever spending transaction confirms first prevails, and the loser's path becomes invalid. Tier 3 has no confiscation pair — the operator cannot confiscate from themselves.

The cascade encodes "give the accountable party first crack at each authority level": cosigners get majority confiscation immediately at expiry because they were trusted to keep the quorum healthy; the operator gets minority re-establishment next (self-rescue with whoever they can still reach); minority cosigners get a final confiscation window; the operator gets solo re-establishment as the last resort. An honest operator who values their reputation or other ledger commitments will defend the ledger by re-establishing rather than walking away at Tier 3.

A successful `QuorumBegin` at any tier — degraded or not — spends the reserves UTXO into a new vault whose tapscript bakes a fresh `quorum_expiry` and a new lifetime schedule. All tiers reset.

### Confiscation

If the operator is proven non-conforming (see DEP-06), the quorum confiscates the operator's UTXO at the strict-majority tier. The new custodian then seats a fresh quorum by a deadline (DEP-06 §Phase 4, "The acquirer's rotation"). The collateral portion is forfeited; deposit obligations are transferred to the new custodian. This is the primary economic deterrent against operator misbehavior.

Past `quorum_expiry`, respectful confiscation under the `QuorumExpired` proof also becomes available at the same degraded thresholds as re-establishment (see §Lifecycle and DEP-06 §Respectful custody). A minority of cosigners can drive an `QuorumExpired` confiscation at Tier 1, a single cosigner at Tier 2.

## Related DEPs

- [DEP-02](DEP-02.md): Wire format (QuorumAddMember, QuorumRemoveMember, QuorumJoin, QuorumBegin fields)
- [DEP-03](DEP-03.md): On-chain transactions (reserves rotation, tapscript multisig, collateral in UTXO)
- [DEP-06](DEP-06.md): Fraud proofs and recovery (quorum members initiate disputes, confiscation)
- [DEP-07](DEP-07.md): Fee schedules (fee limits negotiated by quorum members)
- [DEP-10](DEP-10.md): Payment channels (obligation limits enforced at offer/invoice creation)
- [DEP-11](DEP-11.md): Time obligations (quorum rotation)
- [DEP-12](DEP-12.md): Certified delivery (service_response_blocks enforcement)
