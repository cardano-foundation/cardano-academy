# UTxO vs Account Model Deep Dive

## Learning Objectives

By the end of this unit, you should be able to understand the following:

1. Cardano’s formative years and research strategy
2. UTxO vs Account Model on a deeper level
3. UTxO state transitions
4. Account-based state transitions
5. Sharding on UTxO vs Account models
6. State transitions on Cardano

## Cardano’s Origins and Research Strategy

2015 was a busy year as it was also around this time that Charles Hoskinson conceived of the Cardano blockchain.

![Cardano's origins: in 2015 Charles Hoskinson conceives the blockchain](Assets/unit_3.1.png)

From day one, Cardano’s mission was to improve upon previous generations by adopting a first principles, **academic research** approach.

![Cardano's origins: a first principles, academic research approach](Assets/unit_3.2.png)

This involves rigorous processes with formal methods, mathematical specifications and proofs to deliver high-assurance software. In layman’s terms, formal methods verify that things that were produced behave as intended.

![Cardano's origins: formal methods, mathematical specifications and proofs lead to high-assurance software](Assets/unit_3.3.png)

Cardano is built on solid foundations. As of Summer 2026, it has over 250 close to 300 research papers published and scrutinized at the top cryptography conferences. In addition to addressing the blockchain trilemma (decentralization, security and scalability), Cardano identified further areas as essential for mass adoption: interoperability with other ecosystems and on-chain governance.

![Cardano's foundation: security, decentralization and scalability](Assets/unit_3.4.png)

The *Why Cardano* essay and *Cardano whiteboard* video by Charles Hoskinson explain the founding tenets of Cardano development. There is now a treasure chest of research papers, with many of the innovative ideas and solutions already implemented on Cardano mainnet. They have also inspired other projects.

According to Google Scholar, the first published paper, Ouroboros: A Provably Secure Proof-of-Stake Blockchain Protocol, has been cited more than 2,500 times.

Professor Aggelos Kiayias joined as Chief Science Officer in 2016 and led a careful analysis of the existing landscape before any design decisions were made. The initial research focussed on performing a critical analysis of the UTxO and account-based blockchains.

## UTxO vs Account Model: Deep Dive

Most blockchains leverage either the UTxO or account model to track who owns what. The UTxO and the account model function differently in how they record state and manage transitions between states. For example, the UTxO model is more granular than the account based model, as it tracks each individual UTxO and not just total balances.

### Recording the State

The transfer of assets between addresses is recorded as a directed acyclic graph (DAG) in the UTxO model. The account model, on the other hand, resembles a traditional database of user balances.

![UTxO model as a graph of linked UTxOs versus the account model as a table of account balances over states n to n+3](Assets/unit_3.5.png)

A directed acyclic graph (DAG) is a directed graph with no directed cycles. It consists of vertices and edges, with each edge directed from one vertex to another, so following those directions will never form a closed loop.

![Recording the state: transactions form a directed acyclic graph on the left, compared with a linear blockchain of blocks on the right](Assets/unit_3.6.png)

In simpler terms, think of a DAG as a way to visualize and organize information that has a specific flow. Imagine a bunch of points, called vertices or nodes, connected by arrows, called **edges**. It is **directed** in that the arrows only go one way, showing a relationship between the points. It is **acyclic** in that you can't follow the arrows in a loop and end up back where you started. It's a one-way flow chart with no circular paths. This is useful for representing things that have a clear order or dependency.

On the left, note the directed acyclic graph does not permit circular relationships between the UTxOs. In the graph, each row represents a **state** and each transaction output comprises one or more newly created UTxOs. A transaction can have multiple outgoing edges, one for each output it creates. But each output has at most one edge leaving it — that single-use property is precisely what makes double-spending unrepresentable in the graph. An unspent output has no outgoing edge at all. In our graph on the left, UTxOs labelled 1, 5, 6, 7 and 8 **represent** unspent UTxOs.

![The UTxO model is also a directed acyclic graph, with UTxOs 0 to 8 linked by arrows and no cycles](Assets/unit_3.7.png)

The account model on the right should look more familiar to anyone with a bank account. For each new block appended to the blockchain, the global state updates based on the transactions batched in that block.

![Global network of accounts: user and contract accounts interact with the Ethereum global state of account updates and smart contracts](Assets/unit_3.8.png)

The set of unspent transaction outputs — the UTxO set — represents the global state in the UTxO model. The full graph of outputs, both spent and unspent, is the transaction history rather than the state of the system. On the other hand the account model represents the global state as being made up of only the current set of account balances.

![UTxO model: ten transactions with output, spent, and unspent UTxOs, where unspent UTxOs form the UTxO set](Assets/unit_3.9.png)

![Account model: blocks N to N+6 each update the Ethereum global state of account balances](Assets/unit_3.10.png)

The key difference is that the account model tracks all user balances everywhere, and the UTxO model records only transaction receipts. The active UTxO set is the set of unspent UTxOs only.

![Account model versus UTxO model: Ethereum global state of account updates beside a UTxO set](Assets/unit_3.11.png)

UTxO calculates your wallet balance by counting all available unspent transaction outputs at your “receive” address. There is no concept of individual accounts, just individual transactions batched in blocks. Many wallets will show you a breakdown of the UTxOs in your wallet.

![Wallet balances: a wallet balance is built from the UTxO set at a receive address, fed by batched transactions](Assets/unit_3.12.png)

We can compare this to a user holding certain amounts of vouchers worth any nominal value. That user's balance equals the sum total of the vouchers in their wallet, or pocket.

![Cash vs vouchers: a user wallet holds vouchers that stand in for cash](Assets/unit_3.13.png)

## UTxO State Transitions

Each individual transaction can transition the UTxO set to a new state. But in practice this is unsustainable. For a large user base transacting simultaneously, all users must be in sync on the current state.

![UTxO state transitions: blocks of transactions and the UTxO set feed validators (smart contracts), producing a new block as output](Assets/unit_3.14.png)

Architecting a consensus protocol that keeps all nodes in sync is non-trivial when state transitions occur on an individual transaction basis. There is only a certain time interval between blocks. On Cardano the active slot coefficient targets a new block roughly every 20 seconds on average, giving network nodes that window to update their UTxO set based on the latest block. As a result, transactions are bundled into **blocks** and each new block represents a state transition.

![UTxO state transitions: previous state and UTxO set pass through validators (smart contracts) to give the current state and UTxO set](Assets/unit_3.15.png)

### UTxO Example

Let’s start with a UTxO state transition for a single transaction.

Let's pretend I want to transfer 10 ada to your wallet, and I have a single UTxO, worth 15 ada. I create a transaction which consumes my 15 ada UTxO as its input.

![UTxO example: Tx 001 spends a 15 ada UTxO and creates 10 ada, 4.9 ada and 0.1 ada outputs, with a fee going to the bank](Assets/unit_3.16.png)

To spend the UTxO, I need to satisfy the conditions to unlock it. I must provide my digital signature as the owner of the UTxO. Next, my wallet creates transaction outputs. A new UTxO worth 10 ada is sent to your wallet’s receive address, and another UTxO worth 4.9 ada is returned to my receive address as change.

![UTxO example as vouchers: Tx 001 consumes input UTxO vouchers and creates output vouchers, including a change output](Assets/unit_3.17.png)

For both outputs, the spending conditions are also defined in the transaction. You may have spotted that the sum of outputs doesn’t equal the total consumed input. This difference is the transaction fee. In this example, the transaction fee is 0.1 ada and is calculated by the wallet according to the amount of data recorded on-chain. For a simple payment, Cardano's fee is a linear formula over transaction size. Script transactions add a second component priced on the execution units the scripts consume — still fully computable in advance, which is the part that matters. Later in the course you will compute a fee yourself, to the exact lovelace, before submitting the transaction.

For our analogy, this transaction would have involved me sending you a voucher, and receiving back a smaller voucher as change. My input voucher is torn up, or redeemed, and newly created vouchers are output. Everyone, including the protocol, gets what’s owed. I get a 4.9 ada voucher as change, you get a new 10 ada voucher and the protocol gets its transaction fee voucher of 0.1 ada.

### UTxO Model: Key takeaways

Note that once a transaction UTxO is newly created as an output of a transaction, it can’t be updated or changed until it is spent in a future transaction. Once it is spent, it is completely spent, or consumed in full, and a new UTxO is created as output of the new transaction. In other words, UTxOs are independent and immutable, which enable users to submit transactions in parallel. This means faster verification and validation, and this boosts scalability.

![UTxO model key takeaways: each transaction is locked, and its outputs become inputs to later transactions](Assets/unit_3.18.png)

Transaction validation relies on UTxO’s simple and predictable features. The global state is represented by the active bunch of UTxOs, or the UTxO set. When a node accepts a new block, each transaction has UTxO inputs from the UTxO set, and the UTxOs consumed are removed from the UTxO set. A new global state then emerges. The range of possible outcomes is more predictable than with an Account-based system, with no surprises making execution safer. Removing consumed UTxOs like this helps to reduce blockchain bloat, and this in turn results in more efficient storage.

![UTxO model key takeaways: highlighted groups of linked transactions (001-002, 005-008, 006-007) that can be validated independently](Assets/unit_3.19.png)

Each network node keeps its own UTxO set. A majority of nodes agreeing on the same UTxO set establishes consensus and this preserves the same transaction history of the blockchain. Note that the network does not transmit data immediately. There is a slight delay.

![UTxO sets: four nodes each hold the same blockchain (blocks 1204-1206) and receive a new block N of transactions over time](Assets/unit_3.20.png)

## Account-Based State Transitions

The account model records all user balances as one global state. This means the state of all accounts, private keys and smart contracts, along with their associated balances of various assets.

![Account model: a user account with a private key and smart contracts map to account balances within the Ethereum global state](Assets/unit_3.21.png)

Whereas only the addition of new UTxOs, or transaction outputs, extends the UTxO global state, the account model updates the list of accounts and all their balances change.

![Ethereum network: stateless is crossed out and stateful is ticked, as user and contract accounts map to account balances in global state](Assets/unit_3.22.png)

Similar to the UTxO model, a transaction can initiate a state transition of the blockchain with the account-based model. This does not happen for every single individual transaction, however, as that would risk an inconsistent state. Instead, transactions are also bundled into blocks in the account model. For each new block, the system transitions to a new state.

![Ethereum blocks: states N to N+6 each update the Ethereum global state of account balances](Assets/unit_3.23.png)

Let’s look at a straightforward example of a single transaction that triggers a state transition. In this elementary example, Alice, Bob, Fred and Charlie have state n starting balances of 100 eth, 10 eth, 10 eth and 10 eth, respectively. Alice transfers 10 eth each to Bob, Fred and Charlie. The respective balances then update to 70 eth, 20 eth, 20 eth and 20 eth in state n +1. One transaction, four balance updates — and while it was being processed, every other transaction on the network had to wait its turn, because transactions are processed sequentially against the one shared global state.

![State transition: one account sends 10 ETH to each of three others, dropping from 70 ETH to leave each recipient with 20 ETH](Assets/unit_3.24.png)

### Compared to UTxO

The UTxO model is a validation model. Transactions specify set results of a state transition and create new unspent transaction outputs, UTxOs. These are then available as inputs for future transactions. Network nodes then check if the input is indeed unspent and if any other spending conditions are satisfied. For example, are the required signatures present?

![Compared to UTxO: ten transactions with spent, output and unspent UTxOs, shown before contrasting them with Ethereum's model](Assets/unit_3.25.png)

In contrast, the account model is closer to a computational model: users submit transactions which tell the network nodes what the state transition should look like. The new state is then created based on these instructions.

![Ethereum network: stateful smart contracts replicated across nodes, each holding the same blockchain (blocks 1204-1206)](Assets/unit_3.26.png)

This might seem like a subtle difference but it has broad ramifications for scaling solutions like state channels and sharding. Such early design decisions ripple out with far reaching consequences in a decentralized, distributed system like a blockchain.

![Ethereum Layer 2 ecosystem: optimistic rollups, ZK rollups, sidechains, validiums and channels with example project logos](Assets/unit_3.27.png)

## Sharding on UTxO

Sharding is a term that should be familiar to anyone from the Web2 database world. It involves slicing a database into smaller pieces, or shards. The result is that the database is “more than the sum of its parts.” The aggregate performance of the shards is greater than before.

![Sharded database: a Web2 database split into several smaller shards that communicate with each other](Assets/unit_3.28.png)

Sharding is a form of parallelism in a system where each shard operates independently and can process its own set of transactions. If this parallel execution of transactions increases the overall blockchain efficiency and throughput, it is a big win for scalability. Each shard maintains its portion of the global state. Think of the global state of the entire blockchain as the aggregate of all these local states.

![Sharding on UTxO: spent and unspent UTxOs feed validators and distribute across a sharded blockchain with local state and cross-shard communication](Assets/unit_3.29.png)

What we described is a high level, simplistic view. To enable this to work in practice, cross-shard communication must take place. Transaction data needs to be exchanged between different shards. Now earlier design decisions begin to hit home, as the UTxO model is a lot more suited for sharding than the account-based model.

![Cross-shard communication: a single blockchain's state, transactions, runtime and consensus compared with a sharded blockchain of shards exchanging messages](Assets/unit_3.30.png)

Remember earlier we said the **transaction** serves as the fundamental unit of validation for **UTxO**. Cardano’s transaction validations are predictable, or deterministic. Transactions that touch different UTxOs can be validated in parallel and in any order, regardless of the block. Only transactions that consume each other's outputs have a required order — you will build exactly such a chain in Unit 13.

![UTxO transactions: ten transactions whose output UTxOs become inputs to later transactions, forming independent chains](Assets/unit_3.31.png)

In the Ethereum **account-based model**, the **block** is the primary unit of validation. Transactions depend on each other and cannot be validated in isolation. They must always factor in the prevailing global state. Think of Ethereum’s global state as a long sequence of transactions. The outcome of your transaction validation depends on your position in the sequence.

![Transacting on Ethereum: user and contract accounts update global state, and a sequencer orders blocks N to N+4 one after another](Assets/unit_3.32.png)

For UTxO-based blockchains, implementing sharding is relatively easy. The UTxO set facilitates parallelism and validation of transactions independently within each shard. Validation happens regardless of the block and the transaction’s position in the block. Most of this aggregation of transaction outputs can take place off chain, reducing the load on-chain.

![UTxO sharding: the same ten-transaction graph, where independent transaction groups can be handled by different shards](Assets/unit_3.33.png)

The difference is not trivial if we are trying to implement sharding for a ‘‘world computer.’’ Imagine you are buying ice cream on a warm day, and there is a long queue for the van. Would you rather exchange a voucher for an agreed price or be at the mercy of the account-based system in which the price of the ice cream can vary, depending on the appetite for ice cream globally at the time?

![Sharding for a 'world computer': an ice cream customer with 100 ETH queues at a van with 40 ETH, each tied to account balances](Assets/unit_3.34.png)

## Sharding on Ethereum

Implementing sharding is more complicated on Ethereum because transaction validation is non-deterministic. The system first processes transactions by checking the sender has enough funds in their balance. The Ethereum Virtual Machine (EVM) computes a new state based on the current state and transaction, which forms the basis of the next transaction. This constant changing of the blockchain state means transaction order has to be considered during validation.

![Sharding on Ethereum: blocks N+1 to N+6 update the global state of account updates, with an open question about gas](Assets/unit_3.35.png)

Each transaction can alter any account’s state. Its outcome relies on its position in the queue, or sequence, and — because nothing declares in advance which accounts a transaction will touch — transactions are processed one at a time to keep the system consistent and free of double-spending.

![Transacting on Ethereum: user and contract accounts update global state, with one update greyed out while a sequencer orders blocks](Assets/unit_3.36.png)

Account balances are the transaction inputs, but these are a shared resource and two transactions can’t simultaneously update the same balance. The predicted impact on your balance at transaction submission can be completely different from the balance at validation. Every node on the network must update the sender's and receiver's account across different shards. The UTxO model allows for more seamless data structure partitioning.

![Sharding on Ethereum: a transaction's recipient, value, nonce, signature, data, gas limit and fee fields between user and contract accounts](Assets/unit_3.37.png)

In conclusion, there are **significant obstacles** implementing sharding in Ethereum. This is the primary reason why most projects have moved to a layer 2 solution and why VC funding has skyrocketed in the Ethereum Zero Knowledge (ZK) space circa 2022-2023, which we’ll discuss shortly.

![A single blockchain (state, transactions, runtime environment, consensus) compared with a sharded blockchain of shards linked by cross-shard communication](Assets/unit_3.38.png)

## Storage Requirements: UTxO vs Account Model

The account model is commonly thought to be more efficient than UTxO in terms of memory usage. There are fewer storage demands for storing a single account balance when compared to storing the UTxOs that make up a user's balance. Transactions in the account model are generally smaller in size because they only require the sender, receiver, transfer amount and just one digital signature.

![Account model: stateless is crossed out and stateful is ticked, with user and contract accounts mapped to account balances in the global state](Assets/unit_3.39.png)

If you look at the bare stats, however, there appears to be more nuance. Compare full nodes on Cardano, Ethereum, and Solana. Ordinary light-wallets on all three chains sync essentially nothing; they query remote RPC nodes. Cardano's full node, or full history, model produces a footprint a typical laptop could hold. Ethereum needs a dedicated 2 TB NVMe, and Solana is the throughput-vs-storage trade-off in its purest form. A usable Solana node is comparable to Ethereum, but preserving Solana's complete history is a data-center-scale problem that grows ~80 TB/year. (Sources: Cardano [Dev Portal](https://developers.cardano.org/docs/operate-a-stake-pool/basics/hardware-requirements/), [Stakepool 247](https://cardano-node-installation.stakepool247.eu/). Ethereum: [7blocklabs](https://www.7blocklabs.com/blog/ethereum-full-node-disk-size-2026-ethereum-full-node-storage-requirements-2026-and-ethereum-full-node-size-2026), Solana: [Getblock.io](http://getblock.io))

We will see later how Cardano’s Extended UTxO model allows for most of the computation to take place off-chain, and a single transaction can include many inputs and outputs, scripts and assets. With UTxO, a single transaction can consume and produce a huge amount of inputs and outputs respectively. You can inspect record transactions and block stats on any Cardano explorer such as [eutxo.org](http://eutxo.org), cardanoscan.io or cexplorer.io

![On-chain versus off-chain: a Layer 2 among participants settles transactions back to the blockchain](Assets/unit_3.40.png)

Meanwhile Ergo, another eUTxO-based blockchain, has already produced 5,000 outputs in a single transaction. So it is fair to say comparing account-based transactions with eUTxO transactions is not an apples to apples comparison.

![On-chain versus off-chain: a Layer 2 among participants settles transactions back to the blockchain](Assets/unit_3.40.png)

## Privacy UTxO vs Account Model

So which model keeps your finances more private? The honest answer: it depends on what you want hidden, and from whom. There are trade-offs for both the UTxO and the account model when it comes to privacy.

![UTxO model versus account model, with the account model rows marked with crosses](Assets/unit_3.41.png)

You can’t link transactions straightforwardly with UTxO, because you can constantly use new addresses for each transaction. Chain analysis tools are required to track ownership of UTxOs.

![Privacy, UTxO vs account model: ten transactions, each with its own addresses, where new addresses make linking transactions harder](Assets/unit_3.42.png)

In contrast, many feel the account model provides greater fungibility. Remember fungibility is a property of digital assets whose units are interchangeable.

![Privacy, UTxO vs account model: fungibility ticked, as user and contract accounts feed pooled account balances in Ethereum's global state](Assets/unit_3.43.png)

Fungibility is important in terms of preserving censorship resistance and privacy. A single balance updates when several transactions top up an Ethereum account . When this account makes a subsequent payment, an observer cannot determine which funds are being spent. That said, the account model reuses addresses, which makes a clear transaction history possible, like a traditional bank account.

![Fungibility: an Ethereum transaction's recipient, value, nonce, signature, data and gas fields between two user accounts and a contract account](Assets/unit_3.44.png)

Privacy tooling exists on both sides of the divide — mixers have been built for account-based and eUTxO chains alike — though their legal status varies sharply by jurisdiction and they sit outside the scope of this course.

![Account model and fungibility: several transactions update one account balance, which an observer can inspect](Assets/unit_3.45.png)

## State Transitions on Cardano

On Cardano, outputs in the UTxO model have an address and a value. The address decides who is allowed to spend this output.

![UTxO model: ten transactions with output, spent and unspent UTxOs, each output locked to an address](Assets/unit_3.46.png)

This contains a payment credential: either a public key hash — the hash of a verification key — or a script hash. Any transaction wishing to spend the output must be signed by the corresponding signing key, but the transaction may require signing by multiple keys.

![UTxO model: Tx 003 outputs go to a wallet address, with a value equal to a quantity](Assets/unit_3.47.png)

![Wallet address: Pay-to-Public-Key-Hash derives private, public and hashed keys to a ScriptPubKey, while Pay-to-Public-Key skips the hash](Assets/unit_3.48.png)

UTxOs are like vouchers in that they are independent, immutable and can be spent only once – and only in their entirety.

![UTxOs: Tx 001 outputs of 4.9, 10 and 0.1 ada, with a 15 ada UTxO as input, between two wallets](Assets/unit_3.49.png)

As with our vouchers from Unit 2 - independent, immutable and can be spent only once - and only in their entirety. Like vouchers, UTxOs are disposable objects. When a transaction is submitted, it refers to one or more UTxOs as its inputs, which are to be consumed.

![UTxOs: Tx 001 spends the 15 ada UTxO as input, creating output UTxOs, with the fee going to the bank](Assets/unit_3.50.png)

When an input UTxO is spent, it results in the creation of one or more new UTxOs

![UTxOs as vouchers: Tx 001 spends input vouchers and creates new output vouchers, with a fee going to the bank](Assets/unit_3.51.png)

Cardano transactions must balance. What does that mean? Usually, the sum of input values must equal the sum of output values.

![Transactions must balance: the sum of input values equals the sum of output values](Assets/unit_3.52.png)

Exceptions include the following:

* A transaction needs to cover transaction fees. Usually, they get taken from the inputs before comparing them to the outputs.
* Cardano transactions can mint, or burn, native assets.

![Cardano transactions: native assets can be minted or burned](Assets/unit_3.53.png)

* Staking rewards need to be withdrawn. This is a special case where rewards are added to the outputs without having compensating inputs. Note that Cardano uses a [Chimeric Ledger](https://iohk.io/en/research/library/papers/chimeric-ledgers-translating-and-unifying-utxo-based-and-account-based-cryptocurrencies/) in which reward accounts are distinct from UTxOs and are more akin to accounts in account-based blockchains.

![Cardano transactions: staking rewards need to be withdrawn, so inputs minus fees equal outputs plus rewards](Assets/unit_3.54.png)

* They are used for accumulating staking rewards, rather than using UTxOs. This is in order to avoid creating a large number of UTxOs with tiny values. Cardano creates a reward account automatically when a staking credential is registered. Each reward account links to a staking credential, and users cannot create them arbitrarily.

![Rewards flow: transaction fees and ada reserves fund the rewards pot, split between stake pool operators, delegators and the treasury](Assets/unit_3.55.png)

Like real life, it’s often the case that you don’t have the exact change. In this case one or more transaction outputs go back to you as change. These are called change outputs. You can make up the price any way you wish: with a chunk of UTxOs, coins or vouchers using our analogy.

![UTxOs as vouchers with a change output: Tx 001 consumes input vouchers and returns change to the sender](Assets/unit_3.56.png)

This may sound like a headache. But in practice, wallets take care of this for the user. The wallet software creates transactions automatically using the right amount of UTxOs as inputs and creating the correct outputs.

When you are paying, you don’t want too many UTxOs in your wallet. You would also prefer not to get back too many small UTxOs as change. Wallets try to strike a balance between these competing goals. This process of picking the correct inputs is a field of study in its own right, called coin selection.

![UTxOs: coin selection in a wallet must avoid too many UTxOs and too many small UTxOs as change](Assets/unit_3.57.png)

There is even a Cardano Improvement Proposal on the topic, [CIP-002 Coin Selection Algorithms for Cardano](https://cips.cardano.org/cip/CIP-0002). The community has tried various solutions. One, [UnFrack.it,](http://unfrack.it) attempts “to modify and optimize your (Cardano) wallet so you get cheaper transactions and fewer errors.” Cardano also has a ‘minADA’ requirement — a minimum amount of ada every UTxO must carry (it is not a flat 1 ada; the exact floor is derived from the coinsPerUTxOByte / utxoCostPerByte protocol parameter and the size of the UTxO, so a simple ada-only UTxO sits around ~1 ada while UTxOs carrying native assets or large datums require more). This mitigates the build-up of too many tiny UTxOs, aka UTxO dust.

Network latency means the transition to a new state across all network nodes is progressive. This is the same challenge facing all blockchains. On the Cardano network, a node produces a new block, initiating the transition to a new state. This transition only ends when all nodes have received this block. If the block is valid, and thus accepted by all nodes, a state transition takes place, accompanied by a change of state.

![State changes: four nodes hold the same blockchain (blocks 1204-1206) and a new block N of transactions propagates to all over time](Assets/unit_3.58.png)

## UTxO Set & DAG

The **UTxO set** is made up of all UTxOs created as transaction outputs that are eligible to be spent in future transactions.

![UTxO model: transactions grouped across states N to N+4, with output, spent and unspent UTxOs](Assets/unit_3.59.png)

This UTxO set is therefore a subset of all UTxOs which make up the blockchain’s history since the Genesis block on Saturday, September 23, 2017.

![UTxO model: ten transactions with output, spent, and unspent UTxOs, where unspent UTxOs form the UTxO set](Assets/unit_3.9.png)

Validating a new block requires the current state of the blockchain. The collection of all unspent UTxOs, the UTxO set, captures this. So, as we are leveraging the UTxO set to validate new transactions, it’s not necessary to account for the entire history of the blockchain.

![Security, state before a block is added: spent UTxOs in the new block are taken from the active UTxO set](Assets/unit_3.60.png)

That said, obtaining the active set of UTxOs usually involves processing the entire history of the blockchain, going all the way back to the Genesis block.

![Security, state after a block is added: unspent UTxOs from the block are added to the updated active UTxO set](Assets/unit_3.61.png)

The architecture of the UTxO model, along with its transaction validation process, makes life easy for nodes to identify and prevent potential double-spending.

![Transactions validated independently of each other: each transaction in the UTxO graph is locked and checked on its own](Assets/unit_3.62.png)

The UTxO set, made up of immutable, single-use objects, affords parallelism within the network. Transactions are validated independently of each other, similar to how UTxOs are consumed separately.

![Transactions validated independently: highlighted transaction groups can be validated in parallel while the rest are greyed out](Assets/unit_3.63.png)

Another benefit a UTxO system inherits is that it can validate transactions locally prior to submission. Developers can be assured in advance their DApp’s transactions will also pass the network validation later. Does that sound too good to be true? Later in the course you will test it yourself: build a transaction that is doomed to fail, watch it get rejected locally, and pay nothing for the lesson learned.

![Transactions validated independently: ticks on every link show each transaction is validated separately in the UTxO graph](Assets/unit_3.64.png)

A [DAG](https://github.com/cardano-foundation/cardano-academy/blob/main/glossary.md#directed-acyclic-graph-dag), directed acyclic graph, represents a complete, auditable history of all transactions which have ever occurred on Cardano. Developers can audit eUTxO smart contracts more simply because they need only assess the validation script, which has only a **local scope**.

![eUTxO smart contracts: a UTxO graph across states n to n+3 gives a complete auditable history, with a local scope highlighted](Assets/unit_3.65.png)

When you spend a UTxO, the smart contract validates the transaction. Smart contracts are often described as autonomous objects which run automatically, but UTxO validators are more like judges: they don't act on their own, they rule on the exact case a transaction presents to them. Hold on to that image, as later in the course, the judge takes the bench for real. This ensures DApps behave as they should. Instead of striving for an aspirational world computer with complex and cascading smart contracts, Cardano aims to optimize on-chain smart contracts for scalability with a prudent level of expressiveness.

![eUTxO smart contracts: validators (smart contracts) guard the UTxO as the previous state and UTxO set become the current state and UTxO set](Assets/unit_3.66.png)

## Questions

1\. What is the primary unit of validation in the Cardano blockchain?\
A) Block\
**B) Transaction**\
C) UTxO set\
D) Wallet

2\. What data structure is used to represent the transfer of assets in the UTxO model?\
**A) Directed Acyclic Graph (DAG)**\
B) Linked List\
C) Queue\
D) Tree

3\. How is a user's balance calculated in the UTxO model?\
A) By checking their account balance\
B) By querying a central database\
**C) By summing the value of their unspent transaction outputs (UTxOs)**\
D) By tracking their transaction history

4\. What is the purpose of a coin selection algorithm in a UTxO-based blockchain?\
A) To determine the block size\
B) To generate new cryptocurrency\
**C) To select the optimal UTxOs to use as inputs for a transaction**\
D) To validate transactions

5\. In the UTxO model, what happens to a UTxO once it is spent?\
A) It can be reused in future transactions\
B) It is partially consumed\
**C) It is completely consumed and removed from the UTxO set**\
D) It is transferred to a new owner

6\. What is the main advantage of using a UTxO model for sharding?\
A) Easier cross-shard communication\
B) Increased energy efficiency\
C) Reduced storage requirements\
**D) Transactions can be validated independently within each shard**

7\. What is the key difference between how the UTxO and account models record state?\
A) Account model uses a central database while UTxO uses a distributed ledger\
**B) UTxO model tracks individual transaction outputs, while the account model tracks account balances**\
C) UTxO model is more complex and difficult to implement\
D) Account model is more secure and resistant to attacks

8\. What is a change output in a UTxO transaction?\
A) A fee paid to miners for processing the transaction\
B) A donation to the blockchain network\
**C) An output that returns the excess funds back to the sender**\
D) An output that sends funds to a smart contract

9\. What is the purpose of reward accounts in Cardano?\
A) To facilitate cross-shard communication\
**B) To store staking rewards**\
C) To track transaction fees\
D) To validate smart contracts

10\. How does the account model handle state transitions?\
A) Each transaction triggers a state transition\
**B) Transactions are bundled into blocks, and each block triggers a state transition**\
C) State transitions occur only when a new user joins the network\
D) State transitions are managed by a central authority

11\. What is the UTxO set?\
A) All UTxOs ever created on the blockchain\
**B) The collection of all unspent transaction outputs**\
C) The set of all transactions in a given block\
D) The total value of all assets on the blockchain

12\. What is fungibility in the context of digital assets?\
A) The ability to divide an asset into smaller units\
**B) The property that all units of an asset are interchangeable**\
C) The resistance of an asset to censorship\
D) The scarcity of an asset

13\. Who is the Chief Science Officer of IOG?\
A) Charles Hoskinson\
**B) Aggelos Kiayias**\
C) Jeremy Wood\
D) Adam Back

14\. Which blockchain has experienced significant bloat in its storage requirements?\
A) Bitcoin\
B) Cardano\
C) Ethereum\
**D) Solana**

15\. What is the primary role of a smart contract on Cardano?\
A) To execute complex computations\
B) To facilitate cross-shard communication\
C) To manage user accounts\
**D) To validate transactions**
