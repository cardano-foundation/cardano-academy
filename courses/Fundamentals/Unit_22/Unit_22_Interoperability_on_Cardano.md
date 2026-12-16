# Interoperability on Cardano

**Interoperability** is defined as the ability of blockchain networks to talk to each other, enabling secure transactions, and transfer of digital assets and tokens. Mass adoption is also dependent on enabling interoperability with the legacy financial system, enabling users to onboard to, and exit from, the fiat currency world.

![Interoperability: assets moving between Bitcoin, Cardano, Ethereum, XRP and other blockchains](Assets/unit_22.1.png)

In addition to inventing the first provably secure proof-of-stake protocol called **Ouroboros**,

Professor Aggelos Kiaysis and his fellow researchers introduced a whole gamut of interoperability protocols such as NIPoPoWs (Non-Interactive Proofs of Proof-of-Work) and sidechain protocols.

![Interoperability protocols: Ouroboros research led by Professor Aggelos Kiayias, covering Non-Interactive Proofs of Proof of Work (NIPoPoWs) and sidechain protocols](Assets/unit_22.2.png)

If the different blockchains and systems don't have a seamless way to communicate with each other, everything works in silos and potential user bases are diluted.

![Interoperability protocols: two separate blockchains communicating with each other through devices in between](Assets/unit_22.3.png)

Sometimes it makes business sense for traditional rivals to partner for mutual benefit. Take cloud service providers, for example. Oracle database is available on Microsoft Azure and Amazon Web Services although they compete in many areas.

![Interoperability benefits everyone: mutual benefit between Microsoft Azure, Oracle Cloud and Amazon Web Services](Assets/unit_22.4.png)

**Sidechains** are a key enabler for interoperability. A **sidechain** is a blockchain in itself, linked to a main blockchain (the mainchain, or parent chain) through a two-way mechanism called a ‘bridge’.

![Sidechains: a parent chain connected to a sidechain by a bridge](Assets/unit_22.5.png)

Digital assets from one chain can be utilized in another and the results shared back and forth. Multiple sidechains may be joined to a single parent chain, each of which can function in a different fashion.

![Sidechains: a parent chain with two sidechains, with coins and assets moving in both directions between them](Assets/unit_22.6.png)

A sidechain can be thought of as just another blockchain, the difference between them is often philosophical, not technical. The sidechain typically aligns with the mainchain, but can have its own business logic, cryptocurrency, monetary policy, consensus rules, programming language, subset of users, smart-contract capabilities, stablecoins, use cases like NFTs, loyalty points, etc.

![Sidechains can have their own business logic, cryptocurrency, monetary policy, consensus rules and programming language, and can serve a subset of users, smart contract capabilities, stablecoins, NFTs and loyalty points](Assets/unit_22.7.png)

Sidechains are suited to medium to low-risk protocols, where new, or growing ecosystems need a jump start, as the sidechain can leverage an existing mainchain’s security, liquidity, wallets, and user base.

![Sidechains let medium and low risk protocols be tried out and grow into ecosystems](Assets/unit_22.8.png)

![Sidechains can share the main chain's security, liquidity, wallets and user base](Assets/unit_22.9.png)

Sidechains can literally take a load off a layer 1 mainnet, all the while enjoying the veracity provided by its parent chain.

![Sidechains: the parent chain provides work and veracity to the sidechain](Assets/unit_22.10.png)

Even if there is large transaction traffic on a sidechain, these transactions don’t need to be reconciled on the mainchain. A sidechain won’t eat up the resources from its parent mainchain.

![Sidechain transactions need not be reconciled on the mainchain and are not resource dependent on the mainchain](Assets/unit_22.11.png)

As you might expect at this stage, a lot of deep thought and academic rigour went into Cardano’s architecture.

![Cardano's architecture is the result of deep thought and academic rigor](Assets/unit_22.12.png)

Another example is in how rewards incentivize sidechain partnerships.

![Cardano's architecture: partnerships between chains, with rewards paid in ada](Assets/unit_22.13.png)

Ada holders who delegate their stake get rewarded in ada, however, the same SPOs that power the mainchain, will also provide staking liquidity for sidechains. The result is, if the SPO you delegate to is also part of the sidechain SPO subset, you will also be rewarded in that sidechain’s native asset,in addition to your usual ada rewards.

![Cardano's architecture: delegators stake with SPOs, who validate both the parent chain and a sidechain and pass rewards back](Assets/unit_22.14.png)

The ‘[Why Cardano](https://why.cardano.org/en/introduction/cardano-computation-layer/)’ essay from 2017 describes the vision for a layered architecture. The strategy and terminology was updated slightly in 2023. The new model would mean there would still be separation of layers. The Cardano Asset and Settlement Layer (CASL) will act as a proven, robust settlement layer for partner chains, while the Cardano Service Layers (CSL) mirrors the philosophy of microservices, or service oriented architecture.

![Cardano Asset and Settlement Layer (CASL): Ouroboros PoS, the UTxO model, native assets, the Plutus engine, liquid staking and governance, connected to Cardano Service Layers (CSL)](Assets/unit_22.15.png)

You can think of Partner chains as an extension of the side chains concept. Midnight is muted to be the first of its kind. *Midnight* will be a 4th generation blockchain as it will enable data protection and follow a multi-resource consensus model, leveraging both proof-of-work and proof-of-stake simultaneously. Advancements in zero knowledge proofs will enable data and metadata to be protected. Blockchains can’t keep a secret today, *Midnight* aims to introduce this capability and with it a new world of use cases.

![Partner chains: Midnight, a 4th generation blockchain combining Proof of Work (PoW), Zero-Knowledge Proofs (ZKP) and Proof of Stake (PoS)](Assets/unit_22.16.png)

Partner Chains will have the flexibility to construct their own computation layers using modular components while still leveraging the CASL.

![Partner chains: the Cardano Asset and Settlement Layer (CASL) with its components, connected to Cardano Service Layers (CSL)](Assets/unit_22.17.png)

Each (CSL) service layer can have its own distinct logic with unique tokenomics, consensus protocol, etc, but they will all have the same ‘common ancestor’ in the CASL.

![Cardano Service Layers (CSL) have distinct logic, unique tokenomics and their own consensus protocol, with a common ancestor in the CASL](Assets/unit_22.18.png)

This design will mean Cardano could potentially be the settlement layer for other blockchains. Security will be provided by Cardano’s SPOs as before, but now multi resource consensus will allow validators from other chains to contribute. The introduction of [Babel fees](https://iohk.io/en/blog/posts/2021/02/25/babel-fees/) (still in research) will allow chains to integrate smoothly as users will be able to transact in their own native currency, while Cardano SPOs can still be rewarded in ada.

![Interoperability: assets moving between Bitcoin, Cardano, Ethereum, XRP and other blockchains](Assets/unit_22.19.png)

## Questions

1\. What is defined as the ability of blockchain networks to talk to each other, enabling secure transactions, and transfer of digital assets and tokens?\
A) Scalability\
**B) Interoperability**\
C) Sustainability\
D) Governance

2\. What is described as a blockchain in itself, linked to a main blockchain (the mainchain, or parent chain) through a two-way mechanism called a ‘bridge’?\
**A) Sidechain**\
B) ZK roll up\
C) Input endorser\
D) Mithril

3\. True or false. A sidechain can be thought of as just another blockchain, the difference between them is often philosophical, not technical.\
**A) True**\
B) False

4\. True or false. The sidechain typically never aligns with the mainchain.\
A) True\
**B) False**

5\. Sidechains are suited to which of the following?\
A) Medium to low-risk protocols\
B) New, or growing ecosystems need a jump start\
C) Where a sidechain needs to leverage an existing mainchain’s security\
D) Where a sidechain needs to leverage an existing mainchain’s liquidity, wallets, and user base\
**E) All of above**

6\. Which of the following will act as a proven, robust settlement layer for partner chains?\
A) Mithril\
B) Hyrda\
**C) Cardano Asset and Settlement Layer (CASL)**\
D) Hard fork combinator (HFC)

7\. Which of the following will mirror the philosophy of microservices, or service oriented architecture?\
A) Mithril\
B) Hydra\
C) Cardano Asset and Settlement Layer (CASL)\
**D) Cardano Service Layers (CSL)**
