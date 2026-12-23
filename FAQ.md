## intro
i've spent the last year designing a distributed bitcoin layer 2. i can't bring myself to give it some fancy name, so it's called "bitcoin deposits"

there's no mining, just staked funds covering the obligations of a cryptographic ledger validated by peer nodes. simple wallets are 12 words, miniscript is available for multisig. you can be offline as long as you want; receiving while offline uses a custodial path the wallet must opt into, receiving while online is atomic. if your ledger's operator goes offline or rogue, another operator will honor your claims when you come back

it's currently untested, but appears sound. per ledger it is a bonded custodian supervised by a small quorum the operator chose, with on-chain succession; it asks for more trust than ark or spark, which keep unilateral exit, and a different kind than liquid's named federation. what it offers instead is provable fraud, a slashable bond, and custody that survives the operator, at lightning-like cost and with no channel management. it requires full transparency, so there's no inherent privacy. wallets are cheap/free and funds are liquid. all communication is over nostr relays, so only the relay knows your ip address

current state: 100% me running everything. hoping to shake out the remaining bugs and fan things out soon

## q: what happens when dishonest parties steal funds?

a: the basic construction is that the operator updates the ledger, but a quorum controls the on-chain collateral/reserves utxo. the operator holds no key to it. if the operator makes invalid updates, the quorum removes them: their collateral is forfeited, the reserves stay in the quorum's vault, and a quorum member picked at random assumes responsibility for the ledger

if quorum members themselves are dishonest, or keep signing elsewhere while refusing to sign what the ledger requires, that is provable too: they are removed from the vault, and the quorums on their own ledgers will find out, forfeit their collateral and reassign their ledgers

the essential question is: for how many layers does this scale? the honest answer is that collateral alone does not bound an organised coalition; quorum composition does. a coalition must fill every seat an operator did not anchor with someone they trust. the protocol makes composition visible and gives everyone the same record to judge it by

## q: how does the quorum reassign ledgers?

a: quorums are composed of other operators running their own ledgers, ideally drawn at random in proportion to their collateral. a quorum has 3, 5, or 7 members, plus 2 or 4 standbys who hold a vault key but only sign when the vault moves. a majority of the members is required to co-sign updates (operate), and a majority of all the vault's keys (3 of 5, 5 of 9, 6 of 11) is required to move the vault or remove the operator

to remove an operator, one of the vault's keys writes a removal record on the ledger, carrying the fraud proof if there is one, and the majority signs it. the record names exactly one transaction, which every signer rebuilds for themselves: it moves the vault to the remaining keys and pays out the operator's collateral. once that confirms, the hash of a later block picks which member operates next, so nobody can know the successor beforehand. the winner takes the seat, organizes a quorum that doesn't include their own key, and rotates the vault into it along with collateral of their own. if they don't, a later block picks someone else

## q: that sounds complicated

a: yes. it makes honesty more profitable than dishonesty, sustains control of wallet funds when dishonesty happens anyway, and allows honest operators to leave without rugging anyone. with proof of fraud, the operator's collateral is split equally among the quorum keys that weren't caught too. without proof of fraud, the reserves stay in the vault and the rest of the utxo is sent back to the operator

## q: what if the winning operator becomes dishonest?

a: they lose all of the ledgers they are operating, and all of the collateral they have staked, just like any provably dishonest action

## q: i have around 300 sats. is that enough for testing?

a: anyone can run a node, but 300 sats is probably too little because each quorum rotation requires an on-chain transaction of 180 vbytes, which at 2.5 sats/vbyte is 500 sats. current rotations are scheduled every two weeks

eventually the market should result in nodes with very low advertised fees. then you could open a deposit with just a few sats. my early testing nodes have very high per-deposit fees (208 sats / month) and low maximum amounts (1,000 sats per deposit) specifically to discourage people from keeping money on them while i test things

but if those sats are in lightning or ecash you can make deposits wallets, move funds into them, between them, back out of them, etc. fees are only taken when the balance is greater than zero, so moving funds through them quickly only costs bips

## q: what about zaps?

a: every deposit can be trustlessly bridged to lnurl, allowing you to receive zaps. every deposit is similarly bridged to lightning, allowing you to pay invoices with your zaps. for either to be trustless, invoice signatures must be checked and pre-image fraud proofs provided when theft occurs

## q: what do i have to trust?

a: that the network of operators contains some honest ones. that your wallet checks the protocol rules before depositing. that the lightning sidecar doesn't get away with stealing individual payments before someone catches it. there's no specific party you have to trust — just the existence of honest participants somewhere in the cosigning graph

## q: who funded this work?

a: foolishly, just me

## q: why are you doing it?

a: the internet needs a currency
