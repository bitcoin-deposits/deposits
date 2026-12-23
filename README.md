# bitcoin deposits

bitcoin deposits is a protocol similar to custodial lightning, but:
- reserves are proven
- obligations are proven
- fraud is proven
- updates are co-signed by the majority of a quorum
- reserves and collateral are held in a quorum multisig
- the operator holds no key to that multisig
- non-conformance results in removal and a forfeited stake
- a ledger without an operator is assigned to a quorum member by a block hash
- disappearance results in "polite" removal: the stake is returned
- acting on a fraud proof in time is required
- non-conformance as a quorum member results in removal and forfeiture

## primary roles

### alice (node)
- can run a stable node at home
- wants to make yield on her bitcoin
- draws 3 established nodes and 2 standbys (or 5 and 4) to form a quorum
- spends R into a multisig of this quorum
- acts like a bank, with total deposits up to the reserves portion of the vault
- collects fees on balances and transactions
- can participate in other quorums

### bob (wallet)
- only has a mobile phone
- is willing to pay a premium for liquid bitcoin
- finds well connected nodes, possibly near a trust anchor
- picks alice based on fees or responsiveness
- opens an empty wallet
- receives nostr zaps
- accepts pre-negotiated, periodic fees
- buys drinks with his zaps

### charlie (quorum member)
- runs large nodes in a datacenter
- gets yield even when there's no activity
- serves on alice's quorum
- receives a pre-negotiated cut of the fees alice collects
- co-signs her ledger updates
- signs the operator's removal when there is a fraud proof
- might be drawn to continue operating a ledger whose operator was removed
