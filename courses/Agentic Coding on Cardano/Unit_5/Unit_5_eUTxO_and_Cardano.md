# eUTxO and Cardano

## Learning Objectives

By the end of this unit, you should be able to:

1. Understand how eUTxO enables scaling solutions on Cardano
2. Understand Hydra and Babel Fees
3. Learn about Ouroboros Leios and Peras
4. Understand ZK Roll Ups On Cardano
5. Appreciate how eUTxO benefits Wallet Security and DeFi
6. Understand some considerations before developing on Cardano

## Scaling Cardano

To recap, we discussed how account-based ledgers are simple and intuitive. But, as the state of an account is global, they have trouble scaling. So all transactions interacting with an account impact this one state. This, along with sequencing requirements, can drastically slow down throughput. Scaling a blockchain means improving its design using various techniques and solutions. Many of them are complementary and interdependent on each other.

![Ethereum global state of account updates changed by user and contract accounts, with a sequencer ordering blocks N through N+4](Assets/unit_5.1.png)

The overall goal is to increase throughput. Note that in a distributed system like a blockchain, transactions are only eventually valid.

![Scaling challenges: transactions feed a throughput and settlement bottleneck, with transactions processed one after another as Tx 1 to Tx 4](Assets/unit_5.2.png)

Cardano’s Ouroboros consensus mechanism is similar to Nakamoto-style consensus, with probabilistic finality of blocks.

![Chain of blocks marking a deterministic finality block far back and a probabilistic finality block nearer the current block, with competing forks](Assets/unit_5.3.png)

The assurance that a block’s transactions will endure on-chain improves with the addition of new blocks, commonly referred to as the number of confirmations. The longer a transaction has been in a node’s mempool, the more approvals it will have and so would usually have higher priority when added to a block. Cardano transactions operate on a first-in, first-out basis.

![Transaction finality on Cardano: a transaction is submitted at state N+5 and becomes valid at N+7 after the state transition at N+6](Assets/unit_5.4.png)

Before we go any further, we should clarify a few terms that are sometimes used interchangeably.

* **Throughput** is the quantity of data that a system can process in a given length of time.
* We’ll see later the **execution cost** is quantified in terms of the number of steps the virtual machine needs to complete a task, as well as the quantity of memory it requires.
* **Latency** is the time it takes a transaction to appear in a block appended to the blockchain.
* **Finality** is the amount of time it takes for a transaction to become immutable and final for everyone in the system.
* **Concurrency** is the amount of work that various actors can do without interfering with one another.

At time of writing, blocks on the Cardano mainnet are created approximately every 20 seconds, with a max block size of 90kB and max transaction size of 16kB. (You should always verify against the live protocol parameters as these are governance-adjustable and may have changed since.) You can review all the latest parameter settings on cexplorer.

Cardano’s arsenal of scalability solutions builds upon the deterministic behavior and elegance of the eUTxO model.

![Scalability foundations: a block of 16 kB transactions totals 90 kB, with about 20 seconds between blocks N+5 and N+6](Assets/unit_5.5.png)

## Hydra

Hydra was the first scaling solution to leverage eUTxO’s design. The ‘’Hydra: Fast Isomorphic State Channels’’ paper introduced Hydra, an isomorphic multi-party state channel. State channels are a layer 2 solution for improving the throughput and latency of a blockchain. They extend the concept of payment channels to also support smart-contracts over off-chain channels. Channel participants can, in addition to traditional payments, run scripts to handle complex logic off-chain before committing the result back to the Layer 1.

![Cardano Hydra example: a head opens with participation tokens, processes off-chain events, then closes, with an abort path that preserves wealth](Assets/unit_5.6.png)

What are isomorphic state channels exactly? Well Iso is a prefix meaning equal. Isometric means equal measurements. Morphic relates to shape or form. So isomorphic means having the same structure and properties.

![Isomorphic state channels: iso means equal, morphic means shape, so isomorphic means equal shape, with a question mark on the split](Assets/unit_5.7.png)

Why is this significant? Isomorphism enables Hydra to allow the same code to be used both on-chain and off-chain. Hydra also leverages the fact that independent parts of the transaction graph can be processed in parallel.

And it answers the question every layer 2 must answer: what if the other participants vanish, or cheat? A Hydra head can always be closed back to layer 1, where a contestation window lets any participant present the latest agreed state. Funds in a head are never more than one on-chain transaction from home.

Hydra's real world effectiveness has been demonstrated by powering the classic computer game *Doom*, which originally came out back in 1993 (a new release arrived in 2025). *Doom* running on Hydra through a classic arcade console has been a popular attraction at Cardano conferences answering an emphatic “yes” to the common question in the gaming world “can it run *Doom*?” You can look in on Hydra’s development progress at the website: hydra.family here. Hydra Heads have been mainnet-capable since v0.10.0 and reached a production-ready milestone around Q4 2025–Q1 2026 (still "use at your own risk"). The Hydra lifecycle was simplified by ADR-033 (March 2026), which removed the separate init/commit/CollectCom phases so a Head now moves Idle → Initializing → Open → … → Final, with etcd-based networking (ADR-032).

If we were to consider the Layer 1 mainnet only, every game state transition would need a transaction which could become expensive, slow and ineffective, but on Hydra, multiple games could be played fast, in parallel with almost zero costs for game transitions while the final outcome of the game can be written back to the Layer 1.

![Layer 1 mainnet game state transitions are expensive, slow and ineffective, while Hydra runs many parallel games fast and cheaply to a final outcome](Assets/unit_5.8.png)

Returning to our market analogy, if the Layer 1 mainnet is the main counter which can handle a certain throughput of customers, you can think of Hydra channels as like a row of pop-up counters that can serve the same goods in parallel.

![Food truck analogy: Layer 1 mainnet blocks feed one pizza, while Hydra channels fan out to many food trucks each serving pizzas in parallel](Assets/unit_5.9.png)

## Babel Fees

Another byproduct of the eUTxO multi-asset model is the [Babel fees](https://iohk.io/en/research/library/papers/babel-fees-via-limited-liabilities/) research stream. Babel fees is an innovative feature that will allow transaction fees to be paid in the native currency of a given chain, so there’s no requirement to necessarily pay in ada. It will be a huge boost to user experience and interoperability.

Babel fees are named after the Babel fish, a creature in Douglas Adams’s book, *The Hitchhiker’s Guide to the Galaxy*, that enables you to hear any language translated into your own. Despite the galaxy’s many varied languages, this vision described in the book, of global translation, enables meaningful communication.

![Anatomy of the Babel Fish: vintage sketch of a fish with labelled organs and a caption about instantly understanding any language](Assets/unit_5.10.png)

Cryptography and game theory have a history of making the seemingly impossible achievable. Cardano’s Extended UTxO (eUTxO) architecture enables this solution because of how native assets function on the platform.

![Native assets: Cardano supports token minting, NFTs and fungible tokens directly in the ledger alongside ada](Assets/unit_5.11.png)

As discussed, Cardano’s native asset support means user-defined tokens may be generated using a minting policy, and they are treated the same as ada on the ledger. Creating a valid transaction requires the consumption of one or more UTxOs. On Cardano, a transaction may hold more than simply ada; it can also handle a token bundle containing numerous distinct tokens, both fungible and non-fungible. It is therefore feasible to use a single transaction that contains multiple UTxOs to transfer many distinct tokens.

![eUTxO model as a graph of numbered eUTxOs across states n to n+3, contrasted with the account model's balances per account](Assets/unit_5.12.png)

![UTxO model with a simple transaction from Party A to Parties A and B, versus eUTxO with scripts and redeemers splitting 100 ada across parties](Assets/unit_5.13.png)

The ledger’s transaction fees are priced in ada based on a function fixed as a ledger parameter. The costs necessary for a successful transaction may be anticipated accurately prior to execution–a key strength of Cardano’s eUTxO’s architecture. This is a unique property that other ledger configurations do not have. Assuming there is enough liquidity and demand, a user can use these user-defined tokens to pay transaction fees.

![Babel fees title with key derivation: a private key yields a public key, hashed by SHA256 then RIPEMD160, alongside a digital signature](Assets/unit_5.14.png)

The hotly anticipated implementation of babel fees is underway with the "Nested Transactions" [CIP](https://cips.cardano.org/cip/CIP-0118) — now CIP-118 (Proposed), tied to the upcoming Dijkstra era. This feature will allow multiple related transactions to be bundled and validated together, ensuring [atomicity](https://github.com/cardano-foundation/cardano-academy/blob/main/glossary.md#atomicity) of the transaction on-chain, and underpins both Babel fees and atomic swaps. In early 2025, FluidTokens implemented a smart contract-based version of Babel Fees known as [Aquarium](https://x.com/FluidTokens/status/1892379384142844239).

![Cardano's multi-asset advantage: token minting, sending and exclusive control of assets happen natively on the ledger blocks](Assets/unit_5.15.png)

Returning to our analogy, think of babel fees as allowing you to pay for your shopping with any accepted voucher, token or currency. The experience will be the same if you are paying in either loyalty tokens, 'OneForAll' vouchers or ada.

![Cash vs vouchers: a user wallet holds a voucher that can be exchanged for cash](Assets/unit_5.16.png)

## Ouroboros Leios and Peras

While Hydra’s focus is to enable faster transaction processing on layer 2, it doesn’t address the throughput and latency of the Cardano layer 1 mainnet. This led to the development of Ouroboros Leios and Peras.

![Cardano Hydra example: a head opens with participation tokens, processes off-chain events, then closes, with an abort path that preserves wealth](Assets/unit_5.6.png)

Perhaps the most ambitious and important [research stream](https://www.youtube.com/watch?v=Czmg9WmSCcI&t=5s) is that of Ouroboros Leios, also known as Input Endorsers, now specified as CIP-164 "Linear Leios" (Proposed). The implementation of input endorsers is non-trivial and will require major changes to the protocol which will potentially impact the entire stack. It is tied to the future Dijkstra era and a hard fork; a public testnet, named "Musashi Dojo", was spun up in June 2026. The update will only take place if ratified by an on-chain governance vote, the same kind of vote you will learn to cast yourself later.

The improvements will mean much shorter block propagation times and much higher throughput. Input endorsers will track all submitted transactions and batch them into pre-constructed blocks. This means there are two types of blocks, those that contain the transactions and those that achieve consensus. Blocks focused on consensus will reference the pre-constructed blocks. The key point is that these pre-constructed blocks can now be constantly streamed without the need to wait for consensus to be achieved.

![Ouroboros Leios: input endorsers track submitted transactions into pre-constructed blocks that contain transactions and achieve consensus, with shorter propagation times](Assets/unit_5.17.png)

![Ouroboros Leios central idea: ranking blocks serialize payload while input blocks with certificates and stake-based endorsing process transactions concurrently](Assets/unit_5.18.png)

Crucially, Input Endorsers is only possible due to the UTxO model that will enable features like payload decoupling, concurrent processing and decentralized computation.

![Account model vs eUTxO model: two transaction batches from an account state give an unclear merged result, while non-conflicting eUTxO transactions combine cleanly](Assets/unit_5.19.png)

To dig deeper, go to the [research paper](https://iohk.io/en/research/library/papers/ouroboros-leios-design-goals-and-concepts/).

While Leios is designed to achieve optimal throughput levels, Ouroboros Peras focuses on enabling fast finality. Both protocols rely on stake-based voting but will operate separately (sequentially). Peras is seen as less complex to implement and is expected to be introduced ahead of Leios; both remain in the Proposed stage and depend on the Dijkstra era and a future hard fork.

Peras extends the [Ouroboros Praos protocol](https://eprint.iacr.org/2017/573.pdf), which addresses the challenge of transactions' settlement time–the point in time when the chance of a transaction being rolled back is considered negligible. Peras is now specified as CIP-140 "Faster Settlement" (Proposed), targeting roughly 2-minute settlement, and is designed to run sequentially alongside Leios. Faster settlement times will boost Cardano's security, usability and efficiency. Peras is one of the first times the Cardano community has adopted a more collaborative approach, whereby the protocol update has been drafted first as a CIP before the publication of the research paper.

## ZK Roll Ups on Ethereum

Zero-Knowledge Rollups, or ZK Rollups, are a powerful scaling solution that can enhance the performance of DApps. By moving complex computations off-chain, ZK Rollups enable them to be executed much faster and consume fewer resources. It's a little like a shop with a back office where a specialist handles the fiddly paperwork and relieves the burden on the front counter. If you need a refresher on Layer 2 solutions, revisit [CBCA Module 2 Unit 7](https://drive.google.com/drive/u/1/folders/19PWzSKeDIaYDj_s7lU9YIJjL0Vj1liqm).

![ZK rollups: token transactions are batched on Polygon zkEVM layer 2, with one validity proof per batch included in Ethereum layer 1 blocks](Assets/unit_5.20.png)

State changes are computed off-chain and subsequently validated on-chain using Zero-Knowledge Proofs. ZK Rollups thereby boost transaction throughput and lower transaction fees. They are able to do this as they inherit the security of the Layer 1 blockchain they are connected to for settlement. ZK Rollups then submit data subsets to Layer 1. This smaller data set is the result of processing a larger volume of data in Layer 2. ZK Rollups avail of the censorship resistance and security of the Layer 1 for final transaction settlement.

![ZK rollups: token transactions are batched on Polygon zkEVM layer 2, with one validity proof per batch included in Ethereum layer 1 blocks](Assets/unit_5.20.png)

Unsurprisingly, Zero Knowledge solutions also reap the benefits of the eUTxO model. As discussed, UTxOs are independent, immutable objects, guarded by scripts and can be processed in a parallel, deterministic fashion.

UTxOs are independent in that the validation of a transaction is predicated on its inputs and outputs only, which removes any need for a shared global state.

![eUTxOs: blocks of transactions take inputs from the UTxO set into validators, also known as smart contracts, which produce outputs](Assets/unit_5.21.png)

### How Transaction Validation Works

The transaction itself, and its state are the validation inputs. The output is true or false based on whether the transaction is valid in the context of the state.

![Inputs must equal outputs: validators check the transaction, local state and context, and return a thumbs up or thumbs down](Assets/unit_5.22.png)

As we covered earlier, unlike Ethereum, Cardano is predictable and deterministic. This key differentiator has far reaching impact, but nowhere more so than with ZK Proofs. Transaction validation is critical to maintain system integrity with ZK Rollups. Accurate and predictable validations protect against double-spending and the unauthorized minting of new assets.

![UTxO model: transactions Tx 001 to Tx 010 across states N to N+4 consuming input UTxOs and creating output UTxOs, colour-coded by status](Assets/unit_5.23.png)

Similar to Ethereum’s Layer 1 mainnet, ZK Rollups on Ethereum’s Layer 2 also need to preserve a global state. Just as on Layer 1, this global state is impacted by every transaction, and the sequence of transactions is also a factor. Maintaining state in Ethereum ZK Rollups is managed by a centralized entity called a sequencer that basically reorders transactions to achieve a degree of determinism. This is often a single server updating the balances of user accounts.

![ZK rollups overview: user transactions are batched on a layer 2 rollup, and each batch is posted to a block on Ethereum layer 1](Assets/unit_5.24.png)

Users wishing to leverage ZK Rollups on Ethereum need to lock tokens that have been minted. This is done via a smart contract that locks the tokens and mints an equivalent amount in Layer 2.

![Arbitrum and Optimism bridges to Ethereum: tokens such as DAI are locked on layer 1 and minted or burned on layer 2 via L1 and L2 messages](Assets/unit_5.25.png)

It is in Layer 2 that users submit transactions and these update the balances of user accounts there. Importantly, any state changes occurring in Layer 2 do not affect the global state of Ethereum at that time.

In other words, the global state within the Ethereum network changes separately from the Layer 2’s state. If users want to leave Layer 2, it is a cumbersome process. They must unlock tokens secured by the Ethereum smart contract and withdraw them from the ZK Rollup. This initiates the burning of tokens in Layer 2 and the unlocking of an equivalent quantity of tokens in Layer 1. Any updates to the token ownership which occurred at Layer 2 are duly updated there too.

A ZK Proof is required to withdraw tokens from a ZK Rollup. When a user wishes to move their tokens from the ZK Rollup back to Layer 1, they initiate a withdrawal. This request specifies the quantity of tokens to withdraw and the Ethereum destination address.

The ZK Rollup system generates a Zero-Knowledge proof that validates the withdrawal request. This is proof that the user has ownership of the tokens on Layer 2 and that they are unspent. The ZK Proof is then submitted to the Ethereum smart contract. Once the smart contract verifies the proof is valid, the requested amount of tokens are unlocked and sent to the user’s Ethereum address. While the balances in Ethereum and ZK Rollup are in touch with each other, they are not always equal and they function independently.

### In Conclusion

ZK Rollups utilize cryptographic proofs to attest to the validity of state transitions that result from batched transactions. This allows the Ethereum smart contract to verify the new state root without re-executing individual transactions. By maintaining an account-based model and full EVM compatibility, ZK Rollups facilitate seamless migration of your existing DApps from mainnet,  and this enhances scalability and efficiency without code modifications.

![ZK rollups: transaction execution and state produce a Snark proof of transactions, and transaction data is posted to Ethereum](Assets/unit_5.26.png)

Most of the research and innovation in the Ethereum ecosystem has been in ZK Roll Ups over the past few years, with fading efforts to pursue sharding.

![ZK rollups split work between off-chain layer 2 and on-chain layer 1, exchanging data to gain Ethereum's security and scalability](Assets/unit_5.27.png)

## Layer 2 Roll Ups on Cardano

Cardano's deterministic transaction model offers a significant advantage for Layer 2 Rollups. Unlike Ethereum, where transaction outcomes depend on the global state at the time of execution, Cardano's UTxO model allows for predictable outputs during transaction construction off-chain. In other words, the strengths of the UTxO model in Layer 1 can be transferred to Layer 2. This potentially eliminates the need for sequencers in ZK Rollups, which in turn promotes decentralization and potentially removes reliance on external [data availability layers](https://github.com/cardano-foundation/cardano-academy/blob/main/glossary.md#data-availability-layer).

![Cardano's deterministic transaction model: Tx 001 to Tx 010 across states N to N+4, with spent, unspent and output UTxOs colour-coded](Assets/unit_5.28.png)

Even without the need for centralized sequencers and transaction batching, it’s still necessary to relay the state of Layer 2 to Layer 1 to maintain system integrity and consistency. Although Cardano doesn’t need sequencers to achieve determinism, Layer 2 still inherits its security from Layer 1. UTxO’s deterministic behavior opens up new implementation possibilities. It should be possible to develop decentralised ZK Rollups more efficiently than what we’ve seen with an account-based model.

![ZK rollup flow: a sequencer batches user transactions and posts a ZK proof and state root to Ethereum, where a smart contract verifier updates state](Assets/unit_5.29.png)

So the design decisions we described earlier in this course have come home to roost for both chains. Cardano focused on transaction determinism, local state and security which are key requirements for implementing Layer 2 Roll Ups smoothly compared to account-based blockchains. Vast sums of venture capital money have flooded into the Ethereum Roll Up ecosystem. However, most of the solutions are centralized sequencers - glorified multisigs, and many of these have fallen victim to [hacks and exploits](https://www.immunebytes.com/blog/list-of-largest-crypto-hacks-in-2024/).

![eUTxO versus account model: a directed graph of assets with local state and security, against a database of account balances over time](Assets/unit_5.30.png)

The strength and security of Layer 2 Rollups rely heavily on the liveness and security of the underlying Layer 1. No blockchain has a more impressive record in this regard than Cardano. Second only to Bitcoin in uninterrupted uptime since 2017, Cardano is the most stable and reliable chain offering smart contract capability.

![Rollups on Cardano: transaction execution and state produce a Snark proof, with transaction data stored and Cardano's 100% uptime shown](Assets/unit_5.31.png)

On Sunday, September 1, 2024, the Chang hard fork introduced advanced cryptographic primitives, the building blocks for Layer 2 Roll Ups. It is a little like a workshop being given access to new precision tools. It enables products not possible before.

![Analogy: a chef using exotic spices creates new meals and cuisines](Assets/unit_5.32.png)

There are several projects working on new Roll Up solutions. For example, **Midgard** (by Anastasia Labs) is differentiated from existing Layer 2 solutions. Billed as the first permissionless optimistic rollup on Cardano, it has no reliance on centralized systems and operates without a centralized sequencer, custodial requirements or multi-signature dependencies. Not just a Layer 2 Roll Up in its own right, it's a framework for building other Layer 2 solutions. As of mid-2026 it is approaching its public testnet, targeted for Q3/Q4 2026.

Although relatively late to the Layer 2 Roll Up space, Cardano’s eUTxO model is more suited to support truly decentralized, trustless and performant Roll Up solutions, and in ways not possible on other chains. As Cardano’s fledgling Roll Up ecosystem starts to flourish, the foresight of earlier decisions will become more apparent.

![UTxO model contrasted with eUTxO: a plain transaction from Party A to Parties A and B, versus scripts and redeemers splitting 100 ada](Assets/unit_5.33.png)

### Roadmap priorities

Implementing Input Endorsers will require structural changes to the core protocol and ratification from an on-chain vote. Many community members feel Layer 2 Roll Ups should be a greater priority on the roadmap. These debates now take center stage: Cardano's on-chain governance (CIP-1694, Conway era) is live, the bootstrap phase ended with the Plomin hard fork in January 2025, and the treasury is accessible through on-chain governance actions.

![Roadmap priorities: community members drive Input endorsers and Layer 2 rollups](Assets/unit_5.34.png)

Cardano started fresh with a new on-chain funding process in 2025. Even established initiatives like The Cardano Summit and Project Catalyst now submit proposals for treasury funding to be voted on by ada holders and DReps under CIP-1694.

![Roadmap priorities: community members connect with The Cardano Summit and Catalyst](Assets/unit_5.35.png)

## eUTxO and Wallet Security

The underlying architecture and account model affects how basic tools and services are built. [CIP 30](https://cips.cardano.org/cip/CIP-30) *Cardano dApp Wallet Web Bridge* led to a standard approach for building wallets on Cardano. There are over a dozen options to choose from on the Developer Portal [Showcase](https://developers.cardano.org/showcase?tags=wallet) section. Wallets are arguably more secure due to the UTxO model.

Ethereum wallet drainers often exploit transferFrom — a function on the ERC-20 token contract itself, not on the wallet — to move assets from a user's balance to a smart contract. Then the “transfer” and “approve” functions are manipulated to transfer assets to the attacker's address. Whoever controls the smart contract, controls the funds, as often they can transfer tokens to any external address.

![Wallet security: a user signs an approval, letting a malicious wallet-drainer contract transfer all wallet balances to an attacker's address without further signatures](Assets/unit_5.36.png)

When users are interacting with a smart contract on Ethereum, they usually have to confirm a “token approval” transaction to spend a certain amount of tokens from their wallet. This is a completely innocent feature to approve transfers in advance, but it is, nonetheless, vulnerable to attackers.

![Wallet security: a user interacts with a smart contract, leading to a token approval transaction that benefits an attacker](Assets/unit_5.37.png)

Once the user signs the “approve” transaction, the smart contract can run the “transferFrom” function in future without needing further user approvals. This is a double whammy, as the functions guzzle up gas fees for on-chain transactions and drain a user’s wallet.

![Wallet security: one signed approval lets a wallet-drainer contract move every balance to an external address owned by a malicious actor](Assets/unit_5.38.png)

Adversaries typically use tactics like social engineering or phishing to fool users into signing the “approve” function of a malicious contract. They then abuse the “transferFrom” function to drain the user’s wallet. It is usually too late by the time a user realizes they’ve unwittingly signed away their assets.

A high-profile 2025 example was the Bybit exchange hack — the largest crypto theft to date — where attackers compromised a signing workflow so that operators blind-signed a malicious transaction that handed control of a cold wallet to the attacker. The takeaway generalizes: never blind-sign. Always verify exactly what a transaction does before approving it, regardless of chain. Cardano's eUTxO model removes the open-ended "approve/transferFrom" allowance, but signer diligence and transaction transparency remain essential.

![Wallet security: social engineering and phishing lead a user to a malicious contract, whose transferFrom call leaves the wallet owner upset](Assets/unit_5.39.png)

eUTxO Smart contracts, or validators, don’t have this shoddy approval mechanism. A smart contract can’t grant excessive permissions or access to a wallet. Smart contracts on Cardano are essentially scripts that validate exclusive access to the UTxOs sitting at an address. Cardano nodes on the network run these scripts to validate transactions.

![eUTxO transactions Tx 001 to Tx 010 with green check marks showing each transaction's inputs being validated before outputs are created](Assets/unit_5.40.png)

![eUTxO: four nodes each hold a copy of the blockchain (blocks 1204 to 1206) and validate the same signed Tx 010](Assets/unit_5.41.png)

As Cardano leverages the eUTxO model, assets sit in unspent outputs rather than as account balances. Each UTxO can be consumed only once and in its entirety, so there’s no equivalent “approve” function to be exploited.

![eUTxO: blocks of transactions feed inputs from the UTxO set into validators, also known as smart contracts, producing an output block](Assets/unit_5.42.png)

In summary, the “approve” function enables a mechanism to allow third parties to periodically withdraw a set amount from your bank account. While it can be a useful function to pay your electricity bill, it requires users to trust the third party not to abuse the permission. The user often forgets the onus is on them to cut off permissions. So a service like *Amazon Prime* can continue to collect a subscription clandestinely, whether you use the service or not. While Cardano’s validators only  grant permission if conditions for spending UTxOs are satisfied, Ethereum’s smart contracts can potentially gain too much control over user wallets.

![Wallet security: transactions Tx 1 and Tx 2 spend the same UTxO, sit in mem-pools on nodes in Europe and USA, and spread by diffusion, defeating attackers](Assets/unit_5.43.png)

## DeFi on UTxO vs Account Model

Decentralized finance, **DeFi**, relies heavily on lending protocols that allow users to lend and borrow crypto assets without intermediaries. The underlying account model influences the design and functionality of these protocols.

![DeFi (decentralized finance): interconnected DeFi apps include a lending protocol that lets users lend and borrow crypto assets](Assets/unit_5.44.png)

Borrowers typically use their crypto assets as collateral, which the protocol holds until the loan is repaid. Lenders can earn interest on their assets.

For example, if two users deposit ada and [USDM](https://coinmarketcap.com/dexscan/cardano/4c7dd6988c5a86693c76aeec1ea94afa41770be0de21a775ca7a2a1eabdb6a0171/) (the Moneta Digital fiat-backed stablecoin), they can borrow each other's assets. To minimize risk, borrowers often provide more collateral than the loan amount. This is known as **over-collateralization**. The required overcollateralization ratio depends on the volatility of the collateral. Some platforms also offer uncollateralized flash loans that must be repaid immediately.

![DeFi lending: a smart contract lending pool links depositors, borrowers, liquidators, a price oracle and protocol governance](Assets/unit_5.45.png)

In DeFi lending, agreements are written as **smart contracts** that remove the need for intermediaries and increase trust. Borrowers must provide collateral greater than the loan value to reduce default risk. This collateral is held securely and can be liquidated if the borrower fails to repay. **Interest rates** are set automatically based on market dynamics, ensuring competitive rates. Lenders deposit assets into **liquidity pools**, making funds readily available for borrowers. This pooling system enhances liquidity and ensures sufficient funds for lending.

![DeFi liquidity pool: providers supply tokens to the pool and earn trading fees, while traders swap tokens through the DeFi platform](Assets/unit_5.46.png)

UTxO and Account-based models offer distinct pros and cons for lending. Developers need to understand these differences to create effective protocols.

The **Account model**, such as the one used in Ethereum, manages all funds under a single contract address. This has some key benefits. Firstly, it is more intuitive for developers, as it simplifies how the system keeps track of balances and manages state. This makes complex financial operations easier to develop. Secondly, managing all funds under one address is more intuitive to implement. However, there's a security risk: if this central contract is compromised, users could lose their assets.

In contrast, the **UTxO model** spreads funds across individual user UTxOs. This decentralized approach offers unique advantages. State management is distributed, with each user validating changes. This increases security but also makes it more challenging to form liquidity pools. To overcome this, a UTxO may use validator scripts, which behave like locks, to secure the distributed funds and enforce rules during transactions. Because assets sit in UTxOs the user controls rather than in a pooled contract balance, a flaw in one protocol cannot reach funds that were never locked into it — the blast radius is bounded by design. There is no allowance mechanism letting a contract reach into wallets that never interacted with it. Funds you do lock at a validator, however, are only as safe as that validator.

![UTxO models: each UTxO is locked to its owner, so users control their assets directly and keep control if a contract fails](Assets/unit_5.47.png)

Lending protocols on **Cardano** need to work around the fact that UTxOs are distributed. To do this, developers create validator scripts to manage and combine users' funds. These scripts contain the business logic for rules, such as price conditions, to ensure that funds are used properly during lending and borrowing. What happens when one of those rules is missing? In Unit 12 you will audit a validator, find exactly that kind of gap, and close it.

![UTxO model: transactions TX 001 to TX 010 chain through spent, unspent and output UTxOs, with all unspent ones forming the UTxO set](Assets/unit_5.48.png)

![eUTxO: blocks of transactions feed inputs from the UTxO set into validators, also known as smart contracts, producing an output block](Assets/unit_5.42.png)

![eUTxO: validators, also known as smart contracts, guard the UTxO set as it moves from the previous state to the current state, identified by script hash](Assets/unit_5.49.png)

## Developer Considerations

Most Web3 developers are more familiar with the account-based model on Ethereum and EVM-compatible chains. The eUTxO model is quite a paradigm shift from an Account-based model. Existing DApps created on Ethereum and similar blockchains cannot simply be ported over for use on eUTxO platforms. It’s best to start from scratch.

![Typical Cardano dApp architecture: about 70% off-chain components such as state manager, tx builder, indexer and tx submit, with on-chain validators](Assets/unit_5.50.png)

The eUTxO model allows for greater flexibility with smart contracts through off-chain computation.

![Cardano interactions: a wallet and a Cardano node perform transactions such as send, receive, delegate, vote, minting, burning, pool registration and smart contracts on the network](Assets/unit_5.51.png)

Compared to eUTxO, the Account model executes all smart contract logic on-chain. This inevitably leads to scalability issues as the blockchain bloats when the number of transactions increases. However, the eUTxO model offers new design opportunities, as most of your DApp’s smart contract logic can be moved off chain. It just executes the validation process on the blockchain and thereby improves efficiency and scalability.

![Typical Ethereum dApp: a user's browser reaches a web server front-end over the internet, which calls smart contracts on the EVM and Ethereum blockchain](Assets/unit_5.52.png)

An account-based blockchain can get congested quickly, as gas fees spike when the user base is active during peak times. The issue of scalability is one of the main factors why Ethereum has pushed so much computation, and off-chain code, to Layer 2 in recent years. Ironically, the solutions Ethereum is exploring to unclog the Layer 1 mainnet mimic those of eUTxO in practice.

![Ethereum global state: every block from N to N+6 updates a shared state, which drives gas fees and costly synchronisation](Assets/unit_5.53.png)

In addition to the **on-chain** code, one typically needs the accompanying **off-chain** code and services to perform tasks like building transactions, submitting transactions, deploying smart contracts, querying for available UTxOs on the chain, etc.

![Typical Cardano dApp architecture: about 70% off-chain components such as state manager, tx builder, indexer and tx submit, with on-chain validators](Assets/unit_5.50.png)

A full suite of solutions is available for review under the [‘Showcase’](https://developers.cardano.org/showcase) section of the Cardano Developer Portal.

Some popular frameworks include [Evolution SDK](https://github.com/IntersectMBO/evolution-sdk) (the successor to Lucid Evolution) and [Mesh SDK](https://meshjs.dev/). (The older cardano-transaction-lib / CTL is now deprecated.) These build on the [Cardano APIs](https://github.com/IntersectMBO/cardano-api) and chain-query backends to do off-chain work — building, balancing, and submitting transactions and querying UTxOs.

Developers need to use design patterns that reduce the amount of work done on the blockchain itself to minimize transaction fees. This means favoring off-chain computation and storage whenever possible. But how much data? And what data types need to be on-chain?

![Web 2.0 vs Web 3.0 architecture: Web 3.0 adds a browser wallet and blockchain node alongside the frontend, backend, database and servers](Assets/unit_5.54.png)

This conundrum is not chain specific. Design patterns for web3 are different to web2, but Cardano’s eUTxO model affords developers more flexibility to shift a lot more of their DApps’ functionality off-chain. It takes some research and experience to understand what data to keep on-chain vs off-chain. What criteria do you use to decide? How do you need to interact with on-chain data? Is the data sensitive? Should the data be queryable on a public blockchain? Are there plans in place for rollbacks, or even hard forks?

![On-chain vs off-chain data: questions about decision criteria, data sensitivity, how to interact with it, on-chain queryability, and rollbacks or hard forks](Assets/unit_5.55.png)

Don’t despair as there is support on hand from the Cardano Foundation, who recently published a [Whitepaper Template to Support Cardano’s MiCA Compliance](https://cardanofoundation.org/blog/whitepaper-template-cardano-mica-compliance). The template is designed to help Cardano projects navigate the complexities of MiCA and support compliance with its disclosure requirements.

The only thing that can possibly change on a eUTxO blockchain is the UTxO set. Individual UTxOs are immutable. You can only create new ones. When an output is created, it can’t be modified, only spent or consumed. Similarly, the other data structures like the datum and redeemer are also immutable. This makes Cardano attractive for functional programmers, as many of the concepts are similar. For example, there is no global state in functional programming either.

![eUTxO: validators, also known as smart contracts, guard the UTxO set as it moves from the previous state to the current state, identified by script hash](Assets/unit_5.49.png)

Given the conclusions of much of the research, and the properties of eUTxO, it was not surprising that Haskell was Cardano’s primary programming language for many years. Cardano itself is implemented in Haskell. It is the language used on the Plutus Framework — the on-chain compiler being Plinth (formerly PlutusTx) — and taught through several iterations of the Plutus Pioneer Programs.

![Plutus: the Plutus framework builds on Haskell, Cardano's primary programming language, reflecting research conclusions and eUTxO properties over many years](Assets/unit_5.56.png)

As a functional programming language, Haskell offers strong static typing and expressiveness. These characteristics are valuable in modern languages because they help reduce errors and simplify the process of turning complex requirements into working programs.

![Haskell: strong static typing and expressiveness make it a modern language that reduces errors and simplifies complex processes](Assets/unit_5.57.png)

Though there is a paradigm shift for those coming from account-based blockchains, we hope you are beginning to see eUTxO smart contracts can, if architected well, be simpler than their Solidity equivalents. Shortly, we will chart the rise of Aiken. We’ll look at how it became the dominant smart contract programming language on Cardano ahead of Plutus, and we’ll see how easy it is to write validators in Aiken.

![Blockchains and their smart contract languages: Bitcoin with Bitcoin script, Ethereum with Solidity, Cardano with Haskell](Assets/unit_5.58.png)

![Blockchains and their smart contract languages: Bitcoin with Bitcoin script, Ethereum with Solidity, Cardano with Aiken](Assets/unit_5.59.png)

## Questions

1\. What is the primary goal of scaling a blockchain?\
**A) To increase throughput**\
B) To reduce energy consumption\
C) To enhance decentralization\
D) To improve security

2\. What is throughput in the context of blockchain?\
A) The amount of time it takes for a transaction to be confirmed\
B) The number of transactions that can be stored in a block\
**C) The quantity of data that can be processed in a given time**\
D) The speed at which blocks are added to the blockchain

3\. What is latency in the context of blockchain?\
A) The amount of time it takes for a transaction to become final\
B) The delay in propagating blocks across the network\
**C) The time it takes for a transaction to appear in a block**\
D) The variability in transaction confirmation times

4\. What is finality in the context of blockchain?\
A) The average number of confirmations for a transaction\
B) The guarantee that a transaction will not be reversed\
**C) The time it takes for a transaction to become immutable**\
D) The total number of transactions processed by the blockchain

5\. What is concurrency in the context of blockchain?\
A) The ability of the blockchain to handle multiple transactions simultaneously\
B) The degree to which different parts of the blockchain can operate independently\
**C) The amount of work that can be done without interference**\
D) The level of agreement among nodes on the state of the blockchain

6\. What is Hydra in the context of Cardano?\
A) A consensus mechanism\
B) A governance system that allows stakeholders to vote on proposals\
**C) A layer 2 scaling solution that uses state channels**\
D) A smart contract language that enables complex logic

7\. What does isomorphic mean in the context of Hydra state channels?\
A) Having different structures but the same properties\
B) Having the same shape but different sizes\
**C) Having the same structure and properties**\
D) Having variable shapes and sizes

8\. What is the main challenge with account-based ledgers?\
A) Complexity\
**B) Scalability**\
C) Security\
D) Immutability

9\. What is a sequencer in the context of Ethereum ZK Rollups?\
A) A decentralized entity that validates transactions\
B) A smart contract that manages user balances\
**C) A centralized entity that reorders transactions**\
D) A cryptographic proof that ensures transaction validity

10\. What is the purpose of nested transactions (CIP-118)in the implementation of Babel fees?\
A) To ensure the privacy of transactions\
B) To increase the speed of transaction processing\
**C) To ensure the atomicity of transactions**\
D) To reduce the cost of transaction fees

11\. What is the main focus of Ouroboros Leios?\
A) To enable fast finality of transactions\
B) To improve the security of the blockchain\
**C) To increase throughput on Cardano**\
D) To reduce the energy consumption of the network

12\. What is the main focus of Ouroboros Peras?\
A) To enable the use of zero-knowledge proofs\
B) To improve the scalability of the blockchain\
C) To increase the decentralization of the network\
**D) To enable fast finality of transactions**

13\. What is the primary benefit of using Zero-Knowledge Rollups (ZK Rollups) as a scaling solution?\
A) They eliminate the need for transaction fees\
B) They increase the security of the blockchain\
C) They allow for the creation of private transactions\
**D) They enhance the performance of DApps by moving computations off-chain**

14\. What is the dominant programming language used for writing on-chain validators on Cardano?\
**A) Aiken**\
B) Haskell\
C) Solidity\
D) Rust

15\. What is the name of the hard fork that introduced cryptographic primitives required for ZK Roll Ups on Cardano?\
A) Alonzo\
**B) Chang**\
C) Vasil\
D) Mary
