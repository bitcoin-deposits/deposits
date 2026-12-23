# dep-18: consensus updates and protocol versioning

## abstract

a consensus rule change — anything that alters what a cosigner must agree is a valid ledger update: state-machine semantics, conformance checks, or the fraud-proof evaluation that replays them — cannot simply be deployed to a live fleet. if one node enforces a new rule and another does not, they diverge; worse, a node enforcing a not-yet-active rule can deem an honest peer's cosignature non-conforming and publish a fraud proof ([dep-06](DEP-06.md)) against it, and have an honest key removed the moment the binary rolls out. this dep specifies how new consensus rules are introduced and activated safely, building on the per-ledger version already carried by `QuorumBegin.protocol_version`. the governing invariant: **a rule is evaluated only against the version a ledger's active quorum committed to, never the validating node's newest code.** rules change only when the quorum acts — but "the quorum acts" is broadened beyond the on-chain rotation so that an emergency op-rule fix does not require every ledger to move its reserves on-chain.

## motivation

the protocol already versions one class of consensus rule: the vault's script. each ledger records an `active_ruleset_name` set from its most recent `QuorumBegin.protocol_version` (required: a `QuorumBegin` without one, or naming an unregistered ruleset, is non-conforming), quorum members advertise the rulesets they can validate (`supported_rulesets`), and `quorum begin` refuses to rotate into a ruleset some member cannot validate (`ruleset::member_supports`). reserves reconstruction reads the ledger's own version, so a node running new code still reconstructs an old ledger under the rules that ledger was created with.

two gaps remain:

1. **ledger-operation conformance rules** (e.g. the `FeeExceedsAssessment` cap in [dep-07](DEP-07.md)) had no version gate — they were enforced unconditionally by whatever binary was running. that is unsafe, for the reason above.
2. **activation was welded to `QuorumBegin`.** a `QuorumBegin` establishes a reserves UTXO whose script encodes the membership, so issuing one is an on-chain event. if every consensus change had to ride a `QuorumBegin`, pushing an emergency rule to the fleet would force every ledger to rotate its reserves on-chain at once — a transaction stampede and fee spike, and slow (rotation has its own ceremony). but most consensus changes (the fee cap, and ledger-semantics tweaks generally) touch **no on-chain state**; coupling them to the UTXO move is incidental, not necessary.

this dep closes both: it extends the per-ledger version to cover all version-gated rules, and it adds a lightweight, off-chain, cosigned activation path — `QuorumUpgrade` — for the rules that don't touch the chain.

## the per-ledger consensus version

every ledger has a single active consensus version:

- it is the `active_ruleset_name` on `LedgerState`;
- a `QuorumBegin` MUST name a registered ruleset; there is no default.
- it names a **ruleset** that defines *both* the vault's script *and* the set of ledger-op conformance rules in force.

versions are **named, not ordered**. there is no epoch counter and no `>=` comparison. whether a given rule is active is a *property of the named ruleset*, looked up directly — "does this ledger's ruleset enforce the fee cap?" — exactly as the vault's script is looked up by name. a node knows a finite, append-only registry of rulesets (`ruleset::all_supported_names`); it never invents one. rules that predate versioning (reserve-backing, the `FeeWindowNotElapsed` timing check) are intrinsic to every ruleset.

each ruleset declares a **reserves family** — the on-chain script shape it produces. two rulesets in the same family produce byte-identical vaults and differ only in off-chain op rules.

## the registry

the registry is append-only. each entry names a reserves family and the rules it adds to the rules intrinsic to every ruleset. a change to what a named ruleset enforces is a new name.

| ruleset | family | rules beyond the intrinsic ones |
|---|---|---|
| `one-vault-v10` | `one-vault-v1` | §one-vault-v10 |

### one-vault-v10

**Draft, not yet frozen.** the vault, its records and moves, removal and succession are [dep-23](DEP-23.md)'s. the ruleset's rules:

1. **signed header** ([dep-02](DEP-02.md) §Block height and hash): heights never decrease along the chain, and every update names a block (`HeightDecreases`, `MissingBlockHash`).
2. **born expired** ([dep-05](DEP-05.md) §Membership Duration): a `QuorumBegin` whose `quorum_expiry` is at or below its `block_height` is non-conforming.
3. **collateral floor** ([dep-05](DEP-05.md) §Collateral floor, `CollateralBelowFloor`).
4. **balance commitments** ([dep-02](DEP-02.md) §Balance Commitments): every balance-touching op carries its commitment pair (`MissingBalanceCommitment`).
5. **vault spends** ([dep-06](DEP-06.md) proof 10, its unanchored and lapsed forms, and §Spend challenge; [dep-23](DEP-23.md) §10).
6. **records, removal and succession** ([dep-23](DEP-23.md) §§2 to 8), and the ledger rules of [dep-23](DEP-23.md) §11.

### which ruleset judges what

- **rules on a `QuorumBegin`'s own quorum** (born expired, collateral floor) are those of the ruleset the `QuorumBegin` names. a `QuorumBegin` that names a ruleset without them is never judged by them.
- **vault-spend rules** are those of the ruleset of the record that created the vault being spent: the `QuorumBegin` that names it, or the one governing the `QuorumRemoval` that made it.
- **every other rule** is that of the ledger's active ruleset before the update: the ruleset of the last `QuorumBegin` or `QuorumUpgrade` before it, or the one its `LedgerOpen` names (`protocol_version`, [dep-02](DEP-02.md) type 286). a ledger whose `LedgerOpen` names none has no active ruleset before its first `QuorumBegin`, and gated rules are dormant there.

a `LedgerOpen`, `QuorumBegin` or `QuorumUpgrade` names its ruleset; nothing is inferred from an order, since there is none. the choice of name is the operator's policy (§operator policy); that every member of the quorum being seated declared the named ruleset is consensus (§version negotiation). vector: `ruleset_gating.txt`; the vault-spend twins are in `vault_spend_anchor.txt`.

### rules of every ruleset

these hold under every ruleset. none can make history recorded before it non-conforming or provable:

- **they narrow what convicts:**
  - a dereliction proof binds to a disclosed, seen fraud;
  - a vault spend is excused if it matches any rebuild, including any rung of its ladder;
  - an unlinked update is not itself fraud;
  - offer evidence needs the operator's signature on the offer, and a payment of at least the offer's minimum ([dep-06](DEP-06.md) §The offer);
  - a nonce need only be unique within its window ([dep-17](DEP-17.md));
  - a lapsed spend challenge is proven only by a judge that could read where answers go, and is no verdict otherwise ([dep-06](DEP-06.md) §Spend challenge).
- **they are security rules:**
  - the fee cap ([dep-07](DEP-07.md));
  - exit address types and dust floors ([dep-20](DEP-20.md));
  - a declared balance commitment equals the replayed state (`BalanceCommitmentMismatch`, [dep-02](DEP-02.md) §Balance Commitments);
  - `quorum_expiry` within the members' commitments ([dep-05](DEP-05.md) §Quorum expiry).
- **they accept a proof that could already be made:** an uncredited on-chain payment needs no embedding ([dep-06](DEP-06.md) §Embedding).
- **they are constructions and member policy, not judgments:**
  - a move's anchor, fee ladder and fees ([dep-03](DEP-03.md));
  - late cosignatures;
  - cosign refusal;
  - duplicate delivery;
  - descriptor validity ([dep-16](DEP-16.md) §descriptor validity), which grounds a refusal to cosign and never a conviction.

## two activation paths

a ledger's version changes only by a quorum-authorized, cosigned operation. there are two, distinguished by whether the change touches on-chain state:

### QuorumBegin (on-chain) — reserves-affecting changes

`QuorumBegin` establishes or rotates the quorum and its reserves UTXO. it carries `protocol_version` and is the **only** path that may move a ledger to a ruleset in a *different reserves family*, because the vault's script must match the active ruleset's. routine membership rotations and any reserves-script change ride this path; it is inherently on-chain.

### QuorumUpgrade (off-chain) — op-rules-only changes

`QuorumUpgrade` is a new cosigned ledger operation that sets `active_ruleset_name` to a target ruleset **in the same reserves family** as the current one — i.e. a change to off-chain op-conformance rules only, with no reserves move and no membership change. it requires:

- the same quorum cosignature threshold as any consensus-affecting update (it *is* a quorum action — your invariant "rules don't change until the quorum says so" holds);
- every current member to support the target ruleset (`member_supports`), the same gate `QuorumBegin` applies;
- the target ruleset's reserves family to equal the current ruleset's. **a `QuorumUpgrade` whose target changes the reserves family MUST be rejected** — that requires `QuorumBegin`.

because it is an ordinary cosigned ledger update with no transaction, an emergency op-rule fix propagates across every ledger as fast as the cosigners can sign — zero mempool pressure, no on-chain stampede.

## lifecycle of a consensus change

1. **specify.** the rule lands in a dep and is assigned to a named ruleset.
2. **implement, dormant.** the code enforces the rule only when the ledger's active ruleset declares it. under any other ruleset the code path is byte-for-byte identical to pre-change behaviour. *shipping the binary changes nothing observable on existing ledgers.*
3. **advertise.** members that can validate the rule publish the new ruleset name in their signed `supported_rulesets` (surfaced in the operator's kind 39100).
4. **activate, per-ledger.** the operator issues a `QuorumUpgrade` (op-rules-only change) or, if the vault script also changes, folds the version bump into the next `QuorumBegin`. either way the cosig threshold + `member_supports` gate applies. from that operation's sequence forward, the rule is active for that ledger.
5. **no flag-day.** ledgers that have not been upgraded keep their prior ruleset and prior rules until their own `QuorumUpgrade`/`QuorumBegin`. the fleet upgrades ledger by ledger.

## conviction-safety invariant (normative)

this is the property that makes deploying ahead of activation safe.

- conformance evaluation and **all** fraud-proof replay MUST be performed against the ruleset the ledger's active quorum committed to at the relevant sequence — read from `active_ruleset_name` in the replayed state — and MUST NOT use the validating node's newest ruleset.
- a node MUST NOT emit, accept, relay, or act upon a `NonConformingCosignature` (or any other fraud proof, per [dep-06](DEP-06.md)) whose only basis is a rule not active under the governing ruleset of the cosigned operation.
- a cosignature is fraudulent only if it blesses an operation non-conforming **under the rules in force for that ledger at that sequence**. a rule introduced in ruleset R can never make an operation cosigned under a ruleset that lacks it retroactively fraudulent.

corollary: deploying a binary that knows a new ruleset is always safe regardless of which ledgers have upgraded. it cannot retroactively fault pre-upgrade history, and it cannot fault peers still running the older binary on not-yet-upgraded ledgers.

## version negotiation and refusal

- **per-ledger (consensus).** the operator selects, at `QuorumUpgrade` or `QuorumBegin`, a ruleset that every member's `supported_rulesets` covers. which covered ruleset to choose is the operator's policy (§operator policy); the choice is not consensus, coverage is. a `QuorumBegin` or `QuorumUpgrade` that seats or keeps a member whose `supported_rulesets` does not contain the named ruleset is non-conforming, and every cosigner refuses it. vector: `ruleset_naming.txt`. a `QuorumBegin`'s ruleset MUST be the one its new reserves output was constructed under, and cosigners verify the reserves script against it (DEP-03); a rotation does not inherit the previous ruleset. a member that cannot validate the target blocks the change — `member_supports` returning false is a hard stop, not a warning, because a quorum that cannot uniformly validate its own rules cannot safely cosign.
- **advertising is a promise.** a node MUST NOT list in `supported_rulesets` a ruleset whose cascade it cannot build and whose op rules it does not enforce. advertising a ruleset it does not enforce lets a quorum activate rules that member will cosign blindly.
- **per-peer (transport).** the wire handshake's `protocol_version` / `min_protocol_version` (`messages::constants`) governs whether two nodes will talk at all. this is independent of the per-ledger consensus version: a node may speak the latest wire protocol while operating ledgers pinned to an older ruleset.

## operator policy

which ruleset an operator names is not consensus. the reference policy:

1. **name `one-vault-v10`.** a new ledger's `LedgerOpen` names it.
2. **a consent request proposes only what its member is known to support.** the `chosen_ruleset` of a `consent_request` is a proposal, not the choice: the `QuorumBegin` names its ruleset over every member's fresh declaration. a member may refuse a proposal it does not support. the member's response declares everything it supports.

## downgrade, stall, and emergency paths

- there is no forced upgrade. an operator whose members cannot all support a new ruleset simply keeps its current one and forgoes the new rule; the ledger remains fully operable.
- **emergency op-rule fix:** the operator issues a `QuorumUpgrade` to the patched ruleset on every affected ledger. no transactions, no rotation ceremony, no mempool contention — the bound is cosigner round-trips.
- **emergency vault-script fix** (rare): genuinely requires `QuorumBegin` per ledger, because the on-chain UTXO must change. this is the only case that touches the chain, and it is unavoidable when the fix *is* about on-chain script.
- proof verification and removal ([dep-06](DEP-06.md), [dep-23](DEP-23.md)) evaluate each operation against the ruleset active at that operation's sequence. an upgrade in flight never changes the rules applied to operations already committed under the prior ruleset.

## related deps

- [dep-05](DEP-05.md): quorum formation and rotation; member `supported_rulesets` and join-time minimums.
- [dep-06](DEP-06.md): fraud proofs, which this dep keeps from misfiring during an upgrade.
- [dep-23](DEP-23.md): the vault, removal and succession under `one-vault-v10`.
- [dep-07](DEP-07.md): the fee-assessment cap, the first ledger-op conformance rule to use this process.
- [dep-16](DEP-16.md) / [dep-17](DEP-17.md): descriptor evaluation and the canonical encodings whose bit-for-bit determinism the per-ruleset fraud-proof replay depends on.
