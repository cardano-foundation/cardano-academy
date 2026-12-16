# What is Ethereum?

Vitalik Buterin, a developer and one of the co-founders of Bitcoin Magazine wrote the [Ethereum whitepaper](https://ethereum.org/whitepaper) in 2013. He had initially made the case for a scripting language for Bitcoin, that would enable developers to design **decentralized applications**, or **dApps**, as they are commonly referred to. In what was an early test of governance, there was a failure to reach any agreement amongst the community. This led Buterin to begin development of a new blockchain called Ethereum that would bring **programmability** into the space. The [whitepaper](https://ethereum.org/whitepaper) describes an open-source, public, permissionless, blockchain-based distributed computing platform that could run **smart contracts**.

![Ethereum whitepaper: an open source, public, permissionless blockchain serving as a distributed computing platform for smart contracts](Assets/unit_8.1.png)

What are **smart contracts**? Originally the brainchild of lawyer and computer scientist, Nick Szabo in the 1990s, a smart contract is a self-executing program that runs on a blockchain once predetermined conditions are satisfied. Ethereum launched in 2015 and smart contracts soon gained broad adoption in the blockchain world.

![What are smart contracts? Programs on a blockchain that run when predetermined conditions are met](Assets/unit_8.2.png)

The most common use of smart contracts is to execute a transaction only if certain conditions are met. Smart contracts are written in high-level programming language’s code and compiled into **bytecode**, which you can think of translating code into simpler code a computer can better understand. A decentralized Turing-complete virtual machine, the **Ethereum virtual machine (EVM)** then reads and runs these smart contracts using a global network of public nodes. This is where the term ‘**world computer**’ stems from, as an immutable, transparent blockchain running on a resilient network ensures censorship resistance.

![The Ethereum Virtual Machine (EVM): a 'world computer' shared by a network of participants](Assets/unit_8.3.png)

Smart contracts on Ethereum are written using the **Solidity programming language**. It is built specifically for Ethereum and similar to Javascript offering a smooth learning curve for developers new to blockchain. On the downside, some experts believe Solidity is too expressive, whereby it is too easy for ‘**unintended side effects**’ to creep into a dApp’s code. One common bug, for example, is incorrect access control. This is where smart contracts do not have sufficient access controls in place for code that executes critical logic.

![Ethereum's programming language: Solidity is used to write dApps that are resistant to censorship](Assets/unit_8.4.png)

Smart contracts enable a broad spectrum of use cases, which we’ll cover in later. For now, just know that developers could now create and publish dApps running on the Ethereum blockchain.

![Smart contract use cases: payments, decentralized finance, crowdfunding, dApp building blocks and supply chain](Assets/unit_8.5.png)

**Ether (ETH)** is the cryptocurrency for Ethereum. When you execute a transaction you need to pay fees in ether, known as ‘**gas**’. The more computation required, the more you pay. Crucially, the same transaction can cost different amounts of gas at different times depending on **network demand**. Your transaction will be prioritized on how much gas you are willing to pay. We’ll see later how Cardano attempts to address these issues.

![Ethereum's cryptocurrency, ether (ETH): the execution fee is called gas, calculated from the gas price and the gas needed](Assets/unit_8.6.png)

Ethereum also led the way in the rise of **NFTs**. An **NFT**, or **non fungible token**, is a type of cryptographic token that represents a unique asset. Think of them as tokenized certificates representing authenticity and ownership using a blockchain. Non fungible means tokens are not interchangeable, and this feature introduces ‘**digital scarcity**’, which opens up pandora's box of use cases we’ll cover later. Fungible tokens also have their place. Fiat currencies and most cryptocurrencies, like Bitcoin, ether and ada on Cardano are fungible. Fungible means assets are interchangeable, and practically indistinguishable from each other in everyday use as a medium of exchange.

![Non-fungible token (NFT): a unique, non-interchangeable digital asset](Assets/unit_8.7.png)

![Fungible token: coins of the same kind are interchangeable](Assets/unit_8.8.png)

If you want to create an NFT on Ethereum, you must abide by the **ERC**, or ‘**Ethereum Request For Comment**’, standards. ERC is basically a collection of guidelines for doing different things on its blockchain. While the **ERC-20** standard allows users to create (or ‘mint’) indistinguishable tokens, the **ERC 721** standard catered for the issuance and trading of non fungible assets. This standard was subsequently enhanced again with **ERC 1155** which enabled a single contract to contain both **fungible** and **non fungible** tokens, widening the scope again for new use cases.

![Ethereum Request for Comment standards: ERC-20 lets users create indistinguishable tokens, ERC-721 covers issuing and trading non-fungible assets, and ERC-1155 lets one contract hold both fungible and non-fungible tokens](Assets/unit_8.9.png)

We’ll see later how Cardano innovated in the NFT space with the concept of Native Assets.

![Cardano native assets: Cardano supports tokens and NFTs natively](Assets/unit_8.10.png)

## Questions

1\. What is described as a self-executing program that runs on a blockchain once predetermined conditions are satisfied?\
A) Hydra Head\
B) Stake pool\
**C) Smart contracts**\
D) virus protection software

2\. Who wrote the Ethereum whitepaper in 2013?\
A) Gavin Wood\
**B) Vitalik Buterin**\
C) Charles Hopkinson\
D) Satoshi Nakamoto

3\. A decentralized Turing-complete virtual machine, the Ethereum virtual machine (EVM) reads and runs smart contracts using a global network of public nodes. This is often referred to as?\
A) the internet\
**B) the 'world computer'**\
C) Global financial operating system\
D) Ponzi scheme

4\. Smart contracts on Ethereum are typically written using which programming language?\
A) Haskell\
**B) Solidity**\
C) Java\
D) C++

5\. When you execute a transaction on Ethereum, you need to pay fees in ether, known as?\
**A) gas**\
B) diesel\
C) bitcoin\
D) petrol

6\. Which of the following is known as a type of cryptographic token that represents a unique asset?\
A) a hash\
B) ada handle\
**C) An NFT**\
D) seed phrase

7\. True or False, Non fungible means tokens are interchangeable.\
A) True\
**B) False**

8\. True or False. Fungible means assets are interchangeable, and practically indistinguishable from each other in everyday use as a medium of exchange.\
**A) True**\
B) False

9\. If you want to create an NFT on Ethereum, you must abide by which of the following?\
A) SEC guidelines\
**B) Ethereum Request for Comment (ERC) standards**\
C) Native Asset metadata guidelines\
D) you must have 32 ETH in your wallet
