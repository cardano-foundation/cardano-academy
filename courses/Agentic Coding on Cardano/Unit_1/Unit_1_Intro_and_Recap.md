# Intro & Recap

## Learning Objectives

By the end of this unit, you should be able to:

1. Understand the content and structure of the course.
2. Recap on some of the terms and concepts from CBCA
3. Understand the Cardano Stack
4. Understand basics of UTxO vs Account-based models
5. Understand key terms and concepts regarding smart contracts.

## Intro

This course will reference many of the concepts and terms already covered in *Cardano Blockchain Certified Associate (CBCA)* so you should have completed, or at least understood that content. You are encouraged to sit the CBCA exam and get certified.

For this course, we are focusing on writing smart contracts, or scripts, on Cardano using Aiken: *The modern smart contract platform for Cardano*. Before we get coding, we should understand what went before. We will briefly look at how smart contracts evolved. For each blockchain, we will review its scripting layer and the underlying account model to get a better appreciation of Aiken. We'll then move to the way developers actually build today: directing an AI coding agent through the full loop: intent, spec, generate, audit, verify. From there we take a hands-on journey through Cardano's eras, from Byron to the Agentic Era. Every stop ends with a real transaction you submit to the network, your era stamp, and we close by gathering all seven stamps into one on-chain portfolio, with next steps and useful resources.

First let's zoom out and understand the Cardano blockchain stack and where the various components sit on it.

## Cardano Stack

Although there have been several attempts, such as the 11-layer model, there is still no canonical standard for the blockchain stack. As most new arrivals from the Web2 world are familiar with the ubiquitous OSI model, it makes sense to map the Cardano blockchain stack similarly.

![The 11 layers of the Blockchain OSI Model, from Physical up to Platform, with example project logos at each layer and Settlement spanning the lower layers](Assets/unit_1.1.png)

### The Four Layers of the Cardano Blockchain:

1. Lying at the bottom is [the settlement layer](https://github.com/input-output-hk/cardano-ledger-specs#cardano-ledger) which hosts a financial distributed ledger derived from formal specifications. This is the foundational layer which tracks the movement of ada and native assets from one wallet to another and records transaction details.

![Settlement layer: the foundational layer that tracks native assets between wallets and records transaction details](Assets/unit_1.2.png)

2. Next to bottom is [the consensus layer](https://github.com/input-output-hk/ouroboros-network/tree/master/ouroboros-consensus#consensus) which is crucial for maintaining the security and robustness of the network. Here you’ll find the Ouroboros algorithm which achieves consensus on the state of the ledger. Bear in mind, the operation of any consensus mechanism is based on three key properties: safety, liveness, and finality. **Safety** is sometimes explained as “a guarantee that nothing bad will happen”. A less vague description is that honest nodes will have the same view of the blockchain. **Liveness** is a guarantee that all validators will reach consensus on a value, so new transactions are regularly added to the blockchain. **Finality** is the point at which a blockchain transaction is widely accepted as irreversible and immutable.

The two most common consensus mechanisms are Proof of Work (PoW), introduced with Bitcoin and Proof of Stake (PoS). Cardano pioneered the first ‘provably secure’ Proof of Stake blockchain. Ethereum started out as a proof-of-work blockchain but transitioned to proof-of-stake (the "Merge") in 2022.

![Consensus layer: Bitcoin uses Proof of Work, Cardano uses Proof of Stake, and Ethereum moved from one to the other](Assets/unit_1.3.png)

3. [The networking layer](https://github.com/input-output-hk/ouroboros-network/#ouroboros-network) is where the nodes of the network talk to each other, facilitating the propagation of blocks. A block is a batch of transactions, but understand that almost everything on Cardano occurs as a result of a transaction. More about that later. This layer ensures data is distributed efficiently across the Cardano network. It is a peer-to-peer networking stack tailored for Cardano’s Proof-of-Stake system. This is also the layer which supports pipelining, multiplexing and various other protections against adversarial peers.

![Networking layer: ensures efficient data distribution across the Cardano network using a tailored peer-to-peer stack, tied to Ouroboros proof of stake](Assets/unit_1.4.png)

4. [The scripting layer](https://github.com/input-output-hk/plutus#plutus-core) sits atop and supports smart contracts. It enables programmable transfer of value and the development of DApps, or decentralized applications. Initially on Cardano, there was just the Plutus Platform which enabled developers to write smart contracts in Haskell (via Plinth, formerly PlutusTx) which compiled to Plutus Core, a typed Lambda-Calculus that acts as low-level interpreted assembly code. Today, there are several high level languages which compile to Plutus Core, the most popular one being Aiken. Keep this four-layer picture in mind: every transaction you submit later in this course will pass through these layers on its way into a block.

![Scripting layer: enables programmable transfer of value and the development of decentralized applications (dApps)](Assets/unit_1.5.png)

## State, the Facts

So to recap, a blockchain is a distributed ledger where transactions, or state transitions, are processed by appending new blocks to a blockchain. There’s that word ‘state’ again, and it’s a term you will also encounter frequently when discussing on-chain smart contracts.

![Understanding blockchain and state: a transaction about to be added to a chain of linked blocks](Assets/unit_1.6.png)

State refers to the current status of all data stored on the blockchain. ‘Stateful’ and ‘stateless’ describe what, if anything, a DApp records about previous sessions. Generally, stateful DApps retain data, remembering what went before. They keep track of the ‘state’ of the system, while stateless DApps don't.

![Stateful vs stateless: a stateful request is limited and fetches extra data from state storage, while a stateless request carries everything needed](Assets/unit_1.7.png)

A blockchain can be seen as a special kind of replicated state machine. The 'state' of a blockchain is the current status of all accounts, balances, and data stored on it. The inputs are transactions. When someone sends cryptocurrency, interacts with a smart contract, or adds data to the blockchain, they are providing an input. These transactions trigger changes, or transitions, in the blockchain's state.

![Blockchain as a replicated state machine: a state transition function applies each transaction to move from State N to N+1 to N+2](Assets/unit_1.8.png)

A transaction that transfers coins will change the balances of the sender and receiver, thus changing the overall state. The state machine is 'replicated' because every node in the blockchain network maintains a copy of the entire state. This ensures redundancy and makes the system resilient to failures.

![A block producer sends new blocks through relays to the Cardano network of nodes, which each append them to their copy of the blockchain](Assets/unit_1.9.png)

Determinism is another concept that you will hear in many discussions. In general, if an outcome is predictable, we say the process is ‘deterministic’. In systems design, predictable outcomes make life easier for developers. A blockchain strives to be, and in most cases is, deterministic.

![A deterministic transaction: inputs become outputs, checked locally for budget, steps, memory, time interval, unspent inputs and required signatures](Assets/unit_1.10.png)

Given the same starting state and the same set of transactions, every node aims to eventually arrive at the exact same final state. This is critical to system consistency and integrity. As we’ll see later, transactions can be deemed deterministic or non-deterministic. On Cardano, determinism is not an abstract promise but something you can measure: in Unit 9 you will calculate your own transaction fee to the exact lovelace — before the transaction is even submitted.

![A non-deterministic account transaction: Alice sends 3 ETH to Bob, but the outcome depends on unknown global state and gas fees vary with network demand](Assets/unit_1.11.png)

## State Machine

So the blockchain is essentially a state machine whose state updates as new blocks, full of transactions, are added. The scripting layer is where transactions are executed before they are bundled into blocks.

![Blockchain as a replicated state machine: transitions through State N, N+1 and N+2, where State N+1 equals the state transition function applied to State N and Transaction X](Assets/unit_1.12.png)

For cryptocurrency to be useful, we need to be able to transfer value. This transfer is done via a transaction, usually after some conditions defined in a smart contract are satisfied.

![Bitcoin state transition system: a transition spends and adds account balances, authorised by a signature, to move from one state table to the next](Assets/unit_1.13.png)

Each smart contract language works hand in glove with an accounting model which keeps a record of who owns what.

![Ethereum state transition system: accounts hold address, nonce, balance, contract code and storage, and a signed transaction moves state to the next](Assets/unit_1.14.png)

![Cardano state transition: a seed derives private and public keys and the sender's address, a signed transaction is verified by a node and added to a new block](Assets/unit_1.15.png)

The two main accounting models are UTxO (Unspent Transaction Outputs) models and account-based models.

![Bitcoin's UTxO model: A sends 1.5 BTC to B by spending a 10 BTC UTxO and creating 8.5 and 1.5 BTC outputs, moving from State N to N+1](Assets/unit_1.16.png)

While both models achieve a similar goal, they operate very differently. UTxO was introduced by Bitcoin, and the account-based model was subsequently introduced by Ethereum, then adopted by other mainstream blockchains such as Solana, Aptos, and Algorand. Cardano later extended the UTxO model, creating the extended UTxO model (eUTxO).

![Account-based model: each account has a balance that is updated at every state, used by Ethereum, Solana, Algorand and Aptos](Assets/unit_1.17.png)

You may be wondering why we didn’t mention the account model in the Cardano stack above. Which layer does it reside in?

![eUTxO model, a graph of UTxOs, compared with the account model, a table of account balances, across states n to n+3](Assets/unit_1.18.png)

Before we give you our answer, understand that there is always some ambiguity about precise mappings to a suggested stack. Some models and protocols traverse, or impact, multiple layers. That said, if we were to place it, it would live somewhere between the settlement and consensus layers. eUTxO defines how the ledger state is represented and updated. It dictates how transactions are structured, validated, and how assets are owned and transferred. This is fundamental to the ledger's functionality. The eUTxO model also plays a crucial role in Cardano's consensus mechanism, Ouroboros. It enables efficient validation of transactions and ensures the integrity of the blockchain by preventing double-spending and other invalid state transitions.

![The four Cardano layers (settlement, consensus, networking, scripting) with UTxO and account-based models at the settlement layer, and Plutus languages compiling to Plutus Core](Assets/unit_1.19.png)

Cardano’s eUTxO model, as the name suggests, extends the capability of UTxO but also takes learnings from the account model. As we move through the course, you will gradually begin to see how everything is related and that all the pieces matter.

![UTxO model versus eUTxO model: eUTxO adds scripts and redeemers that guard how transactions spend and split funds between parties](Assets/unit_1.20.png)

Let’s take a step back in time to review each model and look at how each blockchain came to pass. Crypto’s origins stretch way back to the 1980s but we’ll begin our journey in 2008.

### Timeline

* 1983 - Blind signatures (David Chaum)
* 1990 - eCash (digicash)
* 1991 - Haber & Stornetta describe cryptographically secured chain of blocks
* 1996 - Nick Szabo coins the idea of smart contracts.
* 1999 - B-Money (Wei Dai)
* 2004 - Ripplepay
* 2004 - RPOW (Finney)
* 2005 - Bit Gold (Szabo)
* **2008 - Bitcoin (Satoshi Nakamoto)**
* 2011 - Litecoin (Lee)
* 2012 - Ripple (McCaleb, Larsen)
* **2012 - Developers push *Bitcoin Script* (introduced with Bitcoin in 2008) beyond payments: multisig and time locks emerge**
* 2012 - Peercoin, 1st functioning proof-of-stake cryptocurrency
* **2013 - Ethereum whitepaper (Vitalik Buterin)**
* 2013 - NXT features built-in smart contract templates
* **2014 - Solidity proposed (Gavin Wood)**
* **2015 - Ethereum genesis block is mined.**
* 2015 - IOHK **(now Input | Output, IO)** is founded by Charles Hoskinson & Jeremy Wood.
* 2015 - Early development on Cardano begins
* 2016 - Ethereum DAO bug exploited resulting in hard fork
* 2016 - Hyperledger Fabric is launched
* 2017 - EOS blockchain introduces smart contracts written in C++
* **2017 -** [**Cardano**](https://github.com/cardano-foundation/CIPs/blob/master/CIP-0059/feature-table.md) **is launched with the Byron bootstrap era**
* 2017 - Bitcoin Cash created through a hard fork
* **2018 - IOHK releases the Plutus Platform at PlutusFest**
* **2020 - Cardano *Shelley* era transitions from a federated to fully decentralized network. Staking rewards are introduced**
* **2020 - Cardano *Goguen* era begins with Mary hard fork enabling native token support**
* **2021 - Cardano *Alonzo* hard fork introduces smart contract support**
* **2022 - Cardano *Vasil* hard fork introduces Plutus V2**
* 2022 - Ethereum transitions from proof-of-work to proof-of-stake
* **2023 - Aiken co-founder Lucas Rosa authors Cardano Foundation** [**blog post**](https://cardanofoundation.org/blog/aiken-the-future-of-smart-contracts) **introducing Aiken**
* **2024 - Cardano Chang hard fork brings on-chain governance & Plutus V3 & ZK primitives (CIP-0381)**
* **2024 - Aiken GA release** [**announced**](https://x.com/aiken_eng/status/1831083156272984507) **on X, but was widely adopted by projects even before then.**
* **2025 - *Plomin* hard fork enabled full on-chain governance**
* 2025 - Cardano Constitutional Committee becomes community-elected
* 2025 - Aiken stewardship elevated to PRAGMA
* 2026 - “Van Rossem” hard fork enacted; all Plutus builtins available across ledger languages V1/V2/V3
* 2026 - (scheduled) Dijkstra era next: PlutusV4, CIP-118 nested transactions
* 2027+ - (anticipated) Ouroboros Leios, expected in a later era

## Questions

1\. Which of the following is NOT a layer in the Cardano blockchain stack?\
A) Settlement layer\
B) Consensus layer\
**C) Application layer**\
D) Scripting layer

2\. What is Aiken in the context of Cardano?\
A) A consensus algorithm\
**B) A smart contract programming language**\
C) A type of blockchain stack\
D) An accounting model

3\. What is the purpose of the scripting layer in the Cardano blockchain stack?\
A) To handle network communication between nodes\
B) To ensure the security and robustness of the network\
C) To track the movement of ada and native assets\
**D) To enable the development of smart contracts and decentralized applications**

4\. Which consensus mechanism is used by the Cardano blockchain?\
A) Proof of Work (PoW)\
**B) Proof of Stake (PoS)**\
C) Proof of Human (PoH)\
D) Practical Byzantine Fault Tolerance (PBFT)

5\. What does "state" refer to in the context of blockchain?\
A) The physical location of a blockchain node\
**B) The current status of processed data stored on the blockchain**\
C) The type of consensus mechanism used by the blockchain\
D) The programming language used to write smart contracts

6\. Which accounting model was introduced by Bitcoin?\
**A) UTxO (Unspent Transaction Outputs)**\
B) Account-based model\
C) Extended UTxO (eUTxO)\
D) Hybrid model

7\. Which consensus protocol is currently implemented on Cardano?\
**A) Ouroboros (Praos)**\
B) Hydra\
C) Mithril\
D) Ouroboros Chronos

8\. What programming language was initially used to write smart contracts on Cardano?\
A) Aiken\
B) Solidity\
**C) Haskell**\
D) Python

9\. What is Plutus Core in the context of Cardano?\
A) A high-level programming language for smart contracts.\
**B) A low-level language acting as assembly code for smart contracts.**\
C) The consensus algorithm used by the Cardano blockchain.\
D) The networking protocol used by Cardano nodes.

10\. Which layer of the Cardano stack supports pipelining, multiplexing and protections against adversarial peers?\
A) Settlement\
B) Consensus\
**C) Networking**\
D) Scripting

11\. What are the three key properties of a distributed consensus mechanism?\
A) Security, efficiency, and scalability.\
**B) Safety, liveness, and finality.**\
C) Centralization, immutability, and transparency.\
D) Speed, cost, and energy efficiency.

12\. What is the primary function of the settlement layer in the Cardano blockchain stack?\
A) To execute smart contracts.\
B) To manage communication between nodes.\
**C) To track the movement of ada and native assets.**\
D) To ensure all nodes agree on the state of the blockchain.

13\. Which of the following was the first phase of Cardano? (sub-unit 4 - State Machine\
A) Shelley (decentralization).\
**B) Byron (bootstrap phase).**\
C) Voltaire (governance).\
D) Goguen (smart contracts).

14\. What is the primary purpose of an accounting model in a blockchain system?\
A) To execute smart contracts.\
B) To facilitate communication between nodes.\
**C) To track ownership and transfer of assets.**\
D) To ensure the security of the blockchain.

15\. Which accounting model was initially introduced by Ethereum?\
A) UTxO (Unspent Transaction Outputs)\
**B) Account-based model**\
C) Extended UTxO (eUTxO)\
D) Hybrid model
