# Intro to UTxO and Account Model

## Learning Objectives

By the end of this unit, you should be able to do the following:

1. Understand Bitcoin’s beginnings and key tenets
2. Understand Bitcoin’s UTxO model strengths and weaknesses
3. Explain the shortcomings of Bitcoin Script
4. Understand Ethereum’s account-based model
5. Appreciate Solidity’s strengths and weaknesses

## Bitcoin UTxO

Bitcoin's early days remain shrouded in mystery. In October 2008, a person (or group) using the pseudonym Satoshi Nakamoto published a whitepaper titled, *Bitcoin: A Peer-to-Peer Electronic Cash System*. It outlined a revolutionary system for decentralized digital currency, without the need for a domineering central authority.  By late 2010, Satoshi withdrew from the Bitcoin community, leaving the project in the hands of its developers.

Bitcoin's key tenets remain unchanged today:

* **Decentralization**: Having no single entity in control makes Bitcoin censorship-resistant.
* A public ledger (the blockchain) records all transactions transparently–visible to everyone.
* Having only 21 million Bitcoins in existence guarantees **digital scarcity**.
* Bitcoin has a multi-layered **security** system that features cryptographic hash functions, public-key cryptography and [game theoretic](https://iohk.io/en/research/library/papers/reward-sharing-schemes-for-stake-pools/) incentives. These make it incredibly resilient against attacks.
* Having no Turing-complete scripting language for smart contracts stymies expressiveness but also reduces its potential attack surface.

Bitcoin's UTxO model is a fundamental aspect of its design. It governs how transactions are structured and how ownership of Bitcoin is tracked.

Transactions are made up of inputs and outputs. Inputs refer to previous unspent transaction outputs, while transactions create new unspent outputs.

Rather than maintaining account balances, Bitcoin tracks individual unspent outputs. Each UTxO represents a specific amount of Bitcoin that can be spent in a future transaction. UTxOs can hold any nominal value, so, for example, it can be 1 BTC, 1694 BTC, or 0.000322 BTC.

![The UTxO model: transactions Tx0 to Tx4 chain together, each output becoming a later input, with values in satoshis flowing from 150kS in to 150kS out](Assets/unit_2.1.png)

To spend Bitcoin, a user’s wallet must reference specific UTxOs they own and provide a valid digital signature to prove ownership. This creates a chain of ownership in which each UTxO is linked to previous transactions, forming a transparent and traceable history.

![Ownership through UTxOs: a wallet controls a UTxO, a digital signature unlocks it, and that establishes ownership](Assets/unit_2.2.png)

Bitcoin's UTxO model is considered stateless. Unlike account based systems, the blockchain doesn't maintain a single global state. Instead, it keeps track of individual unspent transaction outputs. You can think of transactions as state transitions: Each consumes existing UTxOs and creates new ones. The set of all unspent UTxOs at any given time implicitly defines the state. We call this the UTxO set.

![Bitcoin's stateless design: ten transactions, Tx 001 to Tx 010, link via spent and unspent UTxOs with no account state kept](Assets/unit_2.3.png)

Bitcoin’s UTxO model does not store account balances on the blockchain. Summing up the value of all UTxOs associated with its addresses calculates a wallet’s balance.

UTxO is stateless: each transaction is independent and doesn't rely on the previous state of any specific account. Transactions only need to verify the validity of the UTxOs being spent, not the overall state of the system. This enables parallel processing of transactions, as they don't conflict with each other as long as they are spending different UTxOs.

## UTxO Strengths & Weaknesses

### UTxO Strengths

UTxOs can be validated in parallel. This can potentially improve transaction processing efficiency and scalability. While not completely private, the UTxO model also offers some privacy benefits as it enables users to generate new addresses for each transaction, making it tricky to link transactions to a single identity.

![UTxOs with validation: checkmarks on the links between Tx 001 to Tx 010 show each transaction's inputs being verified against earlier outputs](Assets/unit_2.4.png)

### Security

Security is arguably Bitcoin’s best selling point and the reason many see it as a store of value and hedge against inflation. For example, the UTxO model prevents double-spending: each UTxO can be spent only once, and the network verifies that inputs are indeed unspent.

![Security, state before a block is added: spent UTxOs in the new block are taken from the active UTxO set](Assets/unit_2.5.png)

![Security, state after a block is added: unspent UTxOs from the block are added to the updated active UTxO set](Assets/unit_2.6.png)

### UTxO Weaknesses

Compared to account-based systems, the UTxO model is non-trivial to understand and design for. Some developers have reported that implementing complex smart contracts using the UTxO model is more challenging than with account-based models.

Bitcoin Transactions can create tiny UTxOs, known as **dust**, that can quickly clog up a wallet and make it uneconomical to form transactions. As mentioned above, Bitcoin does offer some privacy, but a determined actor can leverage chain analysis techniques to trace transactions and potentially link them to real-world identities.

### Analogy

UTxO is often explained as cash in cash out. Let's say you are paying for your shopping at a busy market stall using the UTxO model. The transaction is stateless and deterministic. You and the stallholder don't care how busy the other stalls are, or if other payment systems are slow. Once you are both happy with the terms, the transaction can proceed with deterministic predictability. The bill is \$40, so you pay \$50, leave a tip of \$5, and receive \$5 change back. Inputs (\$50)  = outputs (\$40 bill + \$5 tip + \$5 change).

![UTxO analogy: a $50 payment is the bill's input, split into a $40 bill, a $5 tip for the waiter and $5 change to the customer's wallet](Assets/unit_2.7.png)

Consider each bill to be a UTxO which must be spent in its entirety. You also could have paid four separate \$10 bills, or four UTxOs and received nothing back. The stall next door, indeed any stall anywhere, could also be taking payments in parallel using the UTxO model, unaffected and oblivious to your transaction. The success or failure of the transaction depends on the transaction itself and its inputs. Since no external factors are involved, transactions can be evaluated in isolation. Of course, there may be many UTxOs transferring about the blockchain that, in the context of our 'local' transaction, we don't need to care about.

![UTxO analogy: four $10 inputs are combined to pay a single $40 output for the bill](Assets/unit_2.8.png)

The cash analogy is simple and intuitive but it is not completely accurate. While you must spend complete UTxOs, or dollar bills, you can also create new UTxOs with arbitrary values. Obviously if you pay your bill with cash, you can’t just create new dollar bills out of thin air. With the UTxO model, however, you can create new UTxOs with arbitrary values–provided of course they do not exceed the total value of the UTxO(s) you spend. Another flaw in the analogy is that the UTxOs consumed are spent and removed from the UTxO set after a transaction, while cash continues in circulation.

![UTxO analogy: consumed UTxOs are removed from the UTxO set, like cash that keeps circulating after being spent](Assets/unit_2.9.png)

A more appropriate analogy is to pay in vouchers. You can pay your bill using voucher(s) of nominal value. These vouchers are consumed, or redeemed, and are of no use after the transaction. Once they cover the bill, you could pay the stallholder using one or multiple vouchers and receive voucher(s) back as change.

We’ll revisit the UTxO model later in much more depth. For now, let's jump forward a few years to talk about **Bitcoin Script**.

## Bitcoin Script

**Bitcoin Script** is a simple programming language used to define the conditions under which Bitcoin transactions can execute.

![Script (Pay To Script Hash): standard scripts P2PvK (35 bytes), P2PKH (25 bytes) and P2MS (105 bytes), plus a 2-of-3 CHECKMULTISIG script with three signers](Assets/unit_2.10.png)

Designed to be a lightweight, Turing-incomplete language to ensure security and predictability, **Bitcoin Script shipped with the first Bitcoin client in 2009.** Early on, Bitcoin Script was used mostly for basic transactions, with limited functionality beyond simple transfers. Over time, however, developers explored more complex use cases leading to innovations like multi-signature wallets, time-locked transactions, and rudimentary smart contracts. That said, due to security concerns and the desire for standardization, certain opcodes, or operation codes, were disabled or restricted, and this limited expressiveness.

![Multi-sig: a wallet owner initiates transactions, a co-signer authorizes them, and a backup key exists before the sender transfers funds to the receiver](Assets/unit_2.11.png)

While being Turing-incomplete ensured a level of predictability, preventing infinite loops and complex computations that could jeopardize the network, it greatly limited Bitcoin Script’s functionality. Developers craved a Turing-complete language suitable for writing more complex smart contracts. **Colored Coins** and the **Lightning Network** were efforts to bring innovation to Bitcoin but ultimately, its great strength remains its main weakness, a reluctance to innovate or grow beyond being a reliable, secure store of value. This frustration would ultimately lead to the founding of Ethereum, our next topic.

![Turing-complete requirements: sequence, conditionals, iteration and storing data, each shown as a gear with a short description](Assets/unit_2.12.png)

## Ethereum

In 2013, a 19 year old named Vitalik Buterin published a whitepaper proposing a new blockchain that went beyond Bitcoin's simple transaction capabilities. Its name… Ethereum.

The term 'world computer' was coined to describe Buterin's vision for Ethereum to be a globally accessible, decentralized platform for running applications and storing data. In 2014, Buterin's ideas attracted a group of talented individuals who became Ethereum's co-founders. Among them were Gavin Wood, the key developer behind Solidity, Ethereum's Turing-complete programming language and Charles Hoskinson, who helped set up the Ethereum Foundation.

On July 30th 2015, the Ethereum network went live. At the official launch event in Berlin, Vitalik Buterin famously wore a t-shirt with lines of code printed on it. This code represented a simplified version of the ‘Greeter’ contract, one of the first basic smart contracts on Ethereum.

![Photo of a speaker in an Ethereum t-shirt printed with a 'Make your own currency' code snippet, addressing a small audience](Assets/unit_2.13.png)

At the core of Ethereum is the EVM, or Ethereum Virtual Machine. Smart contracts aren't run on your computer but on virtual machines that provide a safe sandbox with safeguards and specific capabilities to execute smart contracts. For example, **virtual machines meter and cap the resources a program may consume**.

![The Ethereum Virtual Machine: Solidity smart contracts compile to Ethereum bytecode, which runs on the EVM inside every Ethereum node](Assets/unit_2.14.png)

Ethereum also introduced the account-based model which should be intuitive to anyone with a bank account. It works similarly: if my balance is 10 ETH and yours is 2 ETH, and I send 3 ETH to you, then your balance would be credited to 5 ETH and mine debited to 7 ETH. There is a little more to it, but just understand this high level view for now.

![Ethereum's account-based model: a transaction of 3 ETH from Alice to Bob moves balances from 10 and 2 ETH at state n to 7 and 5 ETH at state n+1](Assets/unit_2.15.png)

## Account-Based Model

The account-based model works differently from UTxO chains when tracking blockchain state. With account-based models, the blockchain state maps each account with the amount of assets the account owns. There are two types of accounts: user accounts and contract accounts.

![eUTxO model vs account model: eUTxOs 0 to 8 spawn from earlier ones across states, while accounts A and B simply update balances each state](Assets/unit_2.16.png)

The state of the ledger is updated to reflect changes in account balances after transactions are executed. Transactions modify a balance by either deploying a new account or updating an existing account balance. Transactions can transfer assets only if the sender account signs the transaction, proving ownership of all the assets to be transferred.

![Account-based model: user and contract accounts send a transaction that updates account balances held in the Ethereum global state](Assets/unit_2.17.png)

The account-based model is considered **stateful**. A little like a **global variable** in programming parlance, Ethereum maintains a global state on the blockchain. This state consists of a collection of accounts, each with its own balance, code (if it's a contract account), and storage.

![Account-based model: user accounts are stateless while contract accounts are stateful, each mapped to account balances in the Ethereum global state](Assets/unit_2.18.png)

Unlike Bitcoin's UTxO model where the state is implicit, Ethereum explicitly stores the state of each account on the blockchain. This means every node in the network needs to maintain a copy of this entire state. When a transaction occurs on Ethereum, it directly modifies the state of the accounts involved.

![Account-based model: user and contract accounts are replicated across four nodes, each holding the same blockchain of blocks 1204 to 1206](Assets/unit_2.19.png)

For example, if I send you 10 ETH, the state is updated to reflect the change in both our balances. The transaction specifies the sender account, the recipient account, the amount of ETH to be transferred, some optional data and some gas.

![Account-based transaction fields: recipient, value, nonce, signature, data, gasLimit, maxPriorityFeePerGas and maxFeePerGas, moving 10 ETH between two user accounts](Assets/unit_2.20.png)

Think of gas as transaction fees users pay on Ethereum to conduct transactions and execute smart contracts. When a transaction is processed, the network checks that the sender's account has enough balance to cover the transfer requested and the gas fees required. If the recipient is a contract account, the transaction triggers the execution of the contract's code.

![Account-based transaction from a user account to a contract account, with a fuel-pump icon and question mark asking what the gas fee fields mean](Assets/unit_2.21.png)

Another consideration is that Ethereum block producers process transactions sequentially, because any transaction can touch any account's state and nothing declares in advance which accounts a transaction will read or write. Later account-based chains recovered parallelism by requiring that declaration upfront — but the eUTxO model gets it for free, because a transaction names the exact outputs it consumes.

![Account-based model: a sequencer orders blocks N to N+4 of transactions, updating the Ethereum global state of user and contract account balances and smart contracts](Assets/unit_2.22.png)

Every new transaction added to the block changes the current global state of the node. When a new block is shared on the network, each validator must individually verify the transactions within it. Checking each transaction one by one in the original order, they must follow the exact same sequence used by the node that created the block.

## Ethereum Global State

One of the biggest flaws with Ethereum is the unpredictability of the global state at the time of transaction validation. This can lead not only to failed transactions but also broader uncertainty: even as a transaction is being constructed, there’s no way to know the outcome. The global state during transaction validation is likely to be different from the state during transaction construction. In the time between transaction submission and validation, account balances of the parties may also have changed.

![Blocks N through N+6 each apply updates to the Ethereum global state, which is continually refreshed as the chain grows](Assets/unit_2.23.png)

When a transaction is executed, the EVM calculates the new state based on the current state and the transaction. This updated **new state** then becomes the **current state** for the next transaction. In this way, the state of the Ethereum blockchain is constantly evolving with each transaction.

![Two transactions move account balances and user account value, taking the Ethereum global state from state n to state n+1](Assets/unit_2.24.png)

The account balances themselves are inputs to transactions and the balances can be updated by different sources continuously. This means from the time a transaction is submitted to the time it is validated, the balance itself can have changed. Inputs are not predictable, or deterministic, as they are with UTxO where you can run an accurate test locally to verify transactions will pass validation later.

![A transaction moves 4 ETH from one user account to another, using the same fields (recipient, value, nonce, signature, data, gas), interacting with contract accounts and smart contracts](Assets/unit_2.25.png)

When you consider all these factors, and the fact that the global state is represented by the current state of all accounts and smart contracts, you should be coming to the realization that this is not a trivial process.

![Stateless vs stateful: user and contract accounts are shown against four nodes each holding the same blockchain, with a cross for stateless and a check for stateful](Assets/unit_2.26.png)

Smart contracts further reinforce the stateful nature. They store and modify data within their own storage, which is part of the overall Ethereum state. Every node needs to be aware of the current state to validate transactions and execute smart contracts.

![Design choices: eUTxO model with nodes 0 to 8 across states n to n+3 compared with the account model's Account A and B balances n to n+3](Assets/unit_2.27.png)

Early design decisions have long-term repercussions. While complex DApps are running today on Ethereum, scalability remains an issue as the state grows larger. The Ethereum community continues to address this through approaches like stateless clients, statelessness / Verkle-tree research, proto-danksharding (EIP-4844, live since the Dencun upgrade in 2024) and a broad ecosystem of Layer 2 rollups. More about this later.

## Solidity

In 2014, the then CTO of Ethereum, Gavin Wood proposed Solidity as a Turing-complete language for writing smart contracts on Ethereum. The first formally versioned release followed in 2015. From then on, Solidity has undergone continuous development and a rapid release cadence. It quickly became the dominant language for Ethereum and other EVM-based blockchains.

![The birth of Solidity: Devcon logo and a version number 4.7.6 split into major version (API-breaking changes), minor version (non-breaking) and patches (bug fixes)](Assets/unit_2.28.png)

Solidity is a statically typed language for writing smart contracts that compile to EVM bytecode before being executed by the consensus nodes. It follows the account-based model in which accounts are uniquely identified by an address.

![Solidity in action: Solidity code goes through the Ethereum compiler to EVM bytecode, runs on the EVM, and is deployed as a contract in Block 4](Assets/unit_2.29.png)

Solidity’s rapid adoption was largely due to its friendly and familiar look and feel, which mirrored the experience found in other popular languages. C++, Python, and JavaScript were major influences on Solidity, so most developers find the learning curve smooth.

That said, it has its quirks too. Transactions are signed by a single user account and can trigger contract calls, transferring ETH from the caller account to the contract. The called contract can then call other contracts and cause a cascade. Transactions can also deploy new contracts, and this same contract code can be deployed multiple times. Control structures can include unbounded loops and recursion but are restricted to some extent by the gas-fee mechanism.

![Ethereum quirks: a user account sends ETH to chained smart contracts that call each other, with a gas fee mechanism charging for execution](Assets/unit_2.30.png)

These features make Ethereum smart contracts powerful and user-friendly but also increase the attack vector and chance of them being manipulated by an adversary. These vulnerabilities are often not apparent until it is too late and something malicious has already occurred. Hold that thought. In Unit 12 you will take the opposite path: your own validator will be audited before it ever reaches the chain, and the judge will close the case in your favour.

Gas fees are transaction fees paid in ETH to compensate for the computational resources used to process transactions and execute smart contracts. Every operation has a defined gas cost. The gas price is the amount of ETH (measured in gwei) you are willing to pay per unit of gas. The gas limit is the maximum amount of gas you are willing to spend on a transaction.

![Ethereum gas fees: a limit and price set in the transaction configuration cover transactions and smart contract calls](Assets/unit_2.31.png)

This prevents runaway transactions that consume excessive resources. But there are variables affecting this process. Higher network activity leads to increased competition for block space and drives up gas prices. Complex transactions with more computational steps require more gas and results in higher fees. The gas price is dynamic and fluctuates based on supply and demand. Users can choose to pay a higher gas price to prioritize their transaction.

Gas fees are paid to the validators who secure the Ethereum network. These validators stake their ETH to participate in the consensus mechanism and earn rewards, including gas fees, for validating transactions and adding them to blocks.

![Ethereum validators: full nodes and light nodes interconnected in a network that carries transactions between two user accounts](Assets/unit_2.32.png)

This proof-of-stake system is not the one you may be used to on Cardano. **Ethereum has no protocol-native liquid staking** — liquid staking exists only through third-party protocols such as Lido and Rocket Pool (which proliferated after the Shapella upgrade in 2023) — and there are penalties like slashing in effect: you can lose some, or all, of your staked ETH.

![Cardano staking features: liquid staking, no slashing, self-custody, any ada amount can be staked, automatic reward distribution, and staking ratio and MAV](Assets/unit_2.33.png)

## Solid Foundations?

Understanding how the gas fee mechanism works is crucial for optimizing transactions and managing costs effectively. Badly designed DApps can be at the mercy of network congestion. For example when gas prices surge as smart contracts compete to have their transactions processed sooner.

![The Ethereum Virtual Machine layout: volatile machine state (program counter, gas available, stack, memory), persistent world state (account storage) and immutable EVM code in virtual ROM](Assets/unit_2.34.png)

Optimizing Solidity code for gas efficiency can be a complex and time-consuming process. It requires a deep understanding of the EVM and its execution model. Workarounds include the use of wallets that allow you to customize the gas price, the choice of off-peak times when fees are lower and the use of Layer 2 solutions that handle transactions off-chain.

Solidity requires developers to clearly define the data type of each variable and method. It allows for flexible code by supporting different types of polymorphism, in other words, ways to use the same code for different data types. While Solidity tries to ensure type safety by automatically handling some conversions, it will flag errors for potentially unsafe conversions.

For advanced operations like interacting directly with the computer's memory, Solidity provides tools that give the developer more control, but also more responsibility. Solidity supports code reusability through features like multiple inheritance and importing external files, which makes it easier to build complex contracts by combining existing components.

This can be both a blessing and a burden. Some developers may not fully understand the code they are reusing. For example, it’s possible to fork the entire source code of Uniswap, the most popular DEX on Ethereum.

Over the years, Solidity's design has made it vulnerable to all sorts of security exploits. Reentrancy attacks, integer overflows/underflows, sandwich attacks and logic errors all feature in well documented hacks. While the Ethereum ecosystem has responded by developing tools and best practices to mitigate risks, a large onus remains on the developer to write secure code.

![Solidity code is vulnerable to security exploits, including reentrancy attacks, integer over/underflows, sandwich attacks and logical errors](Assets/unit_2.35.png)

Formal verification is used to mathematically prove the correctness and security of contracts. While the toolchain for Solidity (e.g. Certora, the SMTChecker, Halmos) has matured considerably, full formal verification of complex contracts remains hard and incomplete in practice, so the risk of undiscovered bugs persists.

Some developers find Solidity code to be overly verbose. Compared to other languages, it requires more lines of code to achieve the same functionality. This can affect readability and maintainability, especially for larger projects.

![Solidity vs Aiken: an annotated Solidity ERC20 contract beside a short Aiken multi-purpose validator with mint, spend and fallback handlers](Assets/unit_2.36.png)

Solidity lacks certain high-level abstractions and features found in more modern languages. This can make it challenging to express complex logic or implement sophisticated data structures efficiently.

![Front-end to back-end architecture of a dApp: React, MetaMask, Infura, Ethereum, Unity and an SQL database exchange hashed 3D model data between user and blockchain](Assets/unit_2.37.png)

It is not uncommon for Solidity code to have unintended side effects that often result in hacks and financial loss. None more so than in the infamous 2016 [DAO hack](https://www.coindesk.com/consensus-magazine/2023/05/09/coindesk-turns-10-how-the-dao-hack-changed-ethereum-and-crypto/).

![The DAO attack timeline and figures: Ether price line chart with events from the DAO's creation in April 2016 to the June 2016 exploit and fork proposals](Assets/unit_2.38.png)

After reviewing the DAO hack, a [researcher](https://www.wired.com/2016/06/50-million-hack-just-showed-dao-human/) at Cornell University stated that Solidity was partially to blame: “*this was actually not a flaw or exploit in the DAO contract itself: technically the Ethereum Virtual Machine (EVM) was operating as intended, but Solidity was introducing security flaws into contracts that were not only missed by the community, but missed by the designers of the language themselves.*”

Nor is this only a historical problem: exploits across the Ethereum/EVM ecosystem have continued at scale. For example, the February 2025 Bybit hack (\$1.46 billion, the largest crypto theft to date — a manipulated multisig-signing flow rather than a contract bug) and the ongoing stream of DeFi reentrancy/logic exploits — underscoring that the burden of secure code remains squarely on the developer.

Another key difference is that Ethereum requires you to pay Gas for failed contract executions. For example, if there is a check and a user’s NFT validates to false, the contract ends early but still costs the gas consumed until that validation point. On Cardano, phase-1 failures — ledger validation, performed by the node against consensus rules before any script runs — incur no fee because the transaction never makes it on-chain.  A phase-2 failure — a script that runs on-chain and returns false — is the exception: it forfeits collateral, as we’ll see later.

![Solidity code: a user transaction against Ethereum global state account balances is blocked by a red cross, illustrating a failed or exploited interaction](Assets/unit_2.39.png)

Back to our market analogy. If you are paying your bill with the account-based model, you do not have certainty that the transaction will execute as expected. You are dependent on the global state and network activity. You may be at the front of the queue at your local stall about to pay for your vegetables, but the till may be busy dealing with a man on the other side of the world paying for his fruit. After waiting patiently, your transaction fee may now be larger than when you originally got the bill.

## Questions

1\. Who is credited with the creation of Bitcoin?\
A) Vitalik Buterin\
**B) Satoshi Nakamoto**\
C) Gavin Wood\
D) Charles Hoskinson

2\. Which of the following is NOT a core principle of Bitcoin?\
A) Decentralization\
B) Transparency\
**C) Turing-completeness**\
D) Scarcity

3\. What is the maximum number of Bitcoins that will ever exist?\
A) 10 million\
**B) 21 million**\
C) 100 million\
D) Unlimited

4\. How are Bitcoin transactions structured?\
A) Account balances\
**B) Inputs and outputs**\
C) Smart contracts\
D) State transitions

5\. Which statement best describes the UTxO model?\
A) It maintains a global state of all account balances\
**B) It tracks individual unspent transaction outputs**\
C) It relies on a central authority to validate transactions\
D) It is primarily used for complex smart contracts

6\. How is a Bitcoin wallet's balance calculated?\
A) By checking the balance stored in the blockchain\
**B) By summing the value of all UTxOs associated with the wallet's addresses**\
C) By querying a central server\
D) By contacting the Bitcoin miners

7\. What is a key characteristic of the UTxO model in terms of state?\
**A) Stateless**\
B) Stateful\
C) Semi-stateful\
D) Dynamic

8\. What is dust in the context of Bitcoin UTxOs?\
A) A type of malware that targets Bitcoin wallets\
**B) Tiny UTxOs that can clog up a wallet**\
C) A security vulnerability in the UTxO model\
D) A fee charged for processing small transactions

9\. What is Bitcoin Script?\
A) A Turing-complete programming language\
**B) A simple, non-Turing-complete language for defining transaction conditions**\
C) A consensus algorithm used by Bitcoin\
D) A type of cryptocurrency wallet

10\. Why was Bitcoin Script designed to be Turing-incomplete?\
A) To enable complex smart contracts\
B) To improve transaction processing speed\
**C) To enhance security and predictability**\
D) To increase the flexibility of the language

11\. Who is Vitalik Buterin?\
A) The creator of Bitcoin\
**B) The co-founder of Ethereum**\
C) The inventor of Solidity\
D) The creator of the UTxO model

12\. What is the Ethereum Virtual Machine (EVM)?\
A) A physical computer that runs Ethereum\
**B) A virtual environment for executing smart contracts**\
C) A programming language for writing smart contracts\
D) A consensus mechanism used by Ethereum

13\. What type of accounting model does Ethereum use?\
A) UTxO\
**B) Account-based**\
C) Hybrid\
D) Proof of Work

14\. How does the account-based model differ from UTxO?\
A) It is more secure\
B) It is more private\
**C) It maintains a global state of accounts and balances**\
D) It is less efficient

15\. What is Solidity?\
A) A virtual machine for running smart contracts\
**B) A programming language for writing Ethereum smart contracts**\
C) A consensus algorithm used by Ethereum\
D) A type of cryptocurrency wallet
