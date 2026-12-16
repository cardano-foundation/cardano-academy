# How Will Cardano Scale?

**Scalability** is a blockchain’s ability to handle **usage or adoption**. Measuring scalability is not simply measuring the **TPS (transactions per second),** it is more nuanced than that. TPS is perhaps the crudest metric to use as transactions occur in a variety of sizes and formats.

![How will Cardano scale? Scalability matters as usage and adoption grow, and is often measured in TPS (transactions per second)](Assets/unit_18.1.png)

Instead, we must consider a wide range of metrics:

* **Throughput** is the quantity of data that a system can process in a given length of time.
* **Script execution time**, how long was the CPU busy for?
* **Finality** is the amount of time it takes for a transaction to become immutable
* **Concurrency** is the amount of work various actors can do without interfering with one another.
* The **actual size of transaction(s)**

Any blockchain can appear fast using tiny transaction sizes and no scripts. Some high profile blockchains have centralized characteristics such as a minority of validators controlling disproportionate amounts of stake. It’s easy for a blockchain to compromise on decentralization then boast astronomical TPS figures.

![Blockchain's scalability: a chain can appear fast by using tiny transaction sizes and no scripts, or by accepting centralized characteristics](Assets/unit_18.2.png)

We should also note that **throughput** means something different in a **UTXO system** than it does in an **account-based system**. TPS on Cardano is yet more nuanced due to its native asset capability. **eUTXO** allows hundreds, even thousands, of native assets to be transferred in a single transaction. Nearly everything on Cardano occurs as a transaction, and generally speaking resources are consumed from these types of activities:

* transferring ada,
* issuing assets,
* executing smart contracts,
* voting and
* adding metadata.

A more accurate [metric](https://youtube.com/watch?v=gpSnyCn2s9U) is therefore **TPT (transactions per transaction).** To understand and visualize how transactions work on Cardano, visit [eUTxO.org](https://eutxo.org), a **blockchain explorer** which presents a live view of blocks, and their contents, being created.

There is no ‘magic bullet’ for scaling blockchains, it’s done by tweaking parameters and combining different solutions that generally fall into two categories:

* **Layer 1 solutions**: upgrades applied to the mainchain, ie. Cardano.
* **Layer 2 solutions**: offloading workloads, extending functionality and integrating other blockchains with sidechains, ZK rollups and state channels.

Scaling solutions are usually categorized as either **On-chain solutions** which encompass block size increases, pipelining, input endorsers, parameter adjustments, Plutus script enhancements, node enhancements and on-disk storage improvements.

Then there are **Off-chain solutions** including sidechains, partner chains, Hydra, off-chain computing and Mithril. We’ll dive deeper into these solutions in future courses.

There's also the actual size of the blockchain to take into account. Blockchains can store data infinitely. All transactions recorded on the blockchain are logged regardless of relevance as the number of transactions per second increases. A bloated blockchain leads to slower sync times for wallets, it’s like flooding your basement with water. It’s likely to make life difficult in the long term.

Cardano’s architecture focuses on moving a lot of the computation **off chain** and storing the minimum on the mainchain. [Bitcoin’s blockchain size](https://ycharts.com/indicators/bitcoin_blockchain_size) passed half a terabyte in late 2023, [Ethereum](https://ycharts.com/indicators/ethereum_chain_full_sync_data_size), on the other hand, requires wallets to download over a terabyte of data to sync. [Cardano](https://cexplorer.io/storage) compares favourably at 191 GB if you consider [Solana](https://chainstats.org/) has bloated to 3.8 terabytes.

![Blockchain sizes on 3 April 2025: Cardano 191 GB, Bitcoin 649 GB, Ethereum 1270 GB and Solana 3.8 TB](Assets/unit_18.3.png)

## Questions

1\. Which of the following is the amount of time it takes for a transaction to become immutable?\
A) Transaction size\
B) Script execution time\
**C) Finality**\
D) Concurrency\
E) Throughput

2\. Scalability is a blockchain’s ability to?\
**A) Handle usage or adoption**\
B) Increase in price\
C) Manage governance\
D) Discipline rogue traders

3\. Which of the following are considerations when measuring scalability?\
A) Throughput\
B) Script execution time\
C) Finality\
D) Concurrency\
E) Transaction size\
**F) All of above**

4\. Which of the following is the quantity of data that a system can process in a given length of time?\
A) Transaction size\
B) Script execution time\
C) Finality\
D) Concurrency\
**E) Throughput**

5\. Which of the following is a measure of how long the CPU was busy for?\
A) Transaction size\
**B) Script execution time**\
C) Finality\
D) Concurrency\
E) Throughput

6\. Which of the following is the amount of work various actors can do without interfering with one another?\
A) Transaction size\
B) Script execution time\
C) Finality\
**D) Concurrency**\
E) Throughput

7\. True or false. Throughput means something different in a UTXO system than it does in an account-based system.\
**A) True**\
B) False

8\. Scaling solutions generally fall into two categories. Which two?\
**A) Layer 1**\
**B) Layer 2**\
C) Layer 3\
D) Layer 4

9\. True or false. Layer 1 solutions involve upgrades applied to the mainchain.\
**A) True**\
B) False

10\. Which of the following is NOT considered a Layer 2 scaling solution?\
A) Offloading workloads\
**B) Governance actions**\
C) Sidechains\
D) ZK rollups\
E) State channels
