# Proof of Stake

Inevitably, **alternative consensus mechanisms** began to emerge exploring ways to address shortcomings with proof of work. One such alternative was the **proof-of-stake consensus algorithm** which was first minted on the Bitcointalk forum in 2011. Although both achieve consensus on blockchain, the means by which they get there is quite different. There are also different **implementations of proof of stake**, more about that later.

![Proof of Stake (PoS), first proposed in 2011: users stake coins instead of miners competing to add transactions and blocks to the blockchain](Assets/unit_9.1.png)

How does proof of stake (PoS) work? Proof-of-stake algorithms use a **random election method** to select a node that will be the validator of the next block. Who is chosen is based on a combination of criteria that can vary by blockchain, but generally include **staking duration, amount of stake, randomization and node strength.**

![Consensus mechanisms: Proof of Work (PoW) and Proof of Stake (PoS) are two ways of reaching consensus](Assets/unit_9.2.png)

A **‘validator’** is a generic term but think of it as the entity responsible for validating the next block on the chain. On Bitcoin, this is the **miner**, or **mining pool**. On Ethereum, it is a validator: a node whose operator has deposited ETH as stake. On Cardano, it is a stake pool. Also, note that with proof of stake, blocks are said to be **‘forged’**, not mined.

![Validators: on Bitcoin the validator is a miner or mining pool, while on Ethereum it is a stake pool](Assets/unit_9.3.png)

The proof-of-stake system usually uses **transaction fees** as a reward, although additional incentives can be offered. Users participating in the "**forging**" process must commit a set amount of coins in the network. This process is more commonly referred to as staking and

these coins represent their **stake**. **Stake size** determines the chances of a node being selected as the validator to forge the next block - the bigger the stake, the greater the chances. A little like a lottery, the more tickets you have, the greater your chances of holding the winning ticket.

![Staking: participants lock up coins as stake with the network to take part in the forging process](Assets/unit_9.4.png)

Different methods are used to ensure a random selection process such as the **‘Randomized Block Selection’** and **‘Coin Age Selection’**. With random block selection, validators are chosen based on nodes having a combination of lowest hash value along with highest stake. Whereas with Coin age selection, nodes are selected based on how long their tokens have been held. This is calculated by multiplying the number of days the coins are held by the number of coins.

![Random block selection: the validator is chosen by a combination of hash value and stake size](Assets/unit_9.5.png)

![Coin age selection: the validator is chosen by the number of days coins have been held multiplied by the number of coins](Assets/unit_9.6.png)

Once a node has forged a block, the age of its coins is reset to zero and the node must wait a set period of time before it is eligible to forge another block. This prevents a user with a large amount of coins (stake) from having too much control. Each blockchain implements proof of stake differently with its own custom rules and configuration. For example, Algorand and Cardano rely on the **Verifiable Random Function**, one of cryptography’s most important discoveries dating back to 1999.

![Coin age selection: once a node forges a block, the age of its coins is reset to zero and it must wait before forging again](Assets/unit_9.7.png)

When you stake ETH, you are essentially supporting a validator for the network. Randomly selected validators who hold a minimum amount of ETH are responsible for verifying transactions and adding new blocks to the blockchain. Validators, and their stakers, earn rewards through freshly minted ETH and network transaction fees.

![Proof of Stake rewards: freshly minted ETH and transaction fees are paid as rewards to validators and stakers](Assets/unit_9.8.png)

The stake serves as financial incentive for the forging node to behave honestly, as they have **‘something at stake’**. If a forging node acts fraudulently, they may lose part, or all, of their stake and also the right to participate as a forger in future. **A 51% attack** works similar to what we described with proof of work, except, this time a bad actor would require a majority stake (51%) on the network. This is highly unlikely unless the value of the cryptocurrency is very low.

![Proof of Stake security: an attacker would need to own 51% of the stake in the network, at enormous cost](Assets/unit_9.9.png)

The pros for proof of stake are **energy efficiency** and **security**. It is more inclusive as, usually, running a node is easy and affordable. High participation, along with the randomization process, makes the network more decentralized as mining pools are no longer needed to mine blocks. It's important to note **all proof-of-stake blockchains are not created equally.**

![Proof of Stake: lower energy use and wider participation make the network more decentralized, with no need for mining pools](Assets/unit_9.10.png)

For example, some things to consider before **staking on Ethereum**:

* In September 2022, the Ethereum **‘Merge’** transitioned the blockchain from proof of work to proof of stake. This is only a step on a long Ethereum 2.0 roadmap.
* you require a deposit of 32 ETH to run a staking node on Ethereum
* there is a **lockup (bonding) period** where your funds are not accessible.
* Ethereum employs **‘slashing’** which is a penalty designed to deter dishonest validator behaviour. Slashing may result in the loss of a validator's staked ETH, and even removal from the network.

![Staking on Ethereum: after moving from PoW to PoS in September 2022, validators stake 32 ETH, which is bonded and at risk of slashing](Assets/unit_9.11.png)

**Delegated proof of stake (DPoS)** is a consensus algorithm which extends the proof-of-stake idea. It was developed originally by Daniel Larimer in 2014.

![Delegated Proof of Stake (DPoS), a variation of Proof of Stake introduced in 2014 by Daniel Larimer](Assets/unit_9.12.png)

Holders of coins delegate to a validator, a little like voting for your chosen politician. You are effectively delegating staking responsibility to the validator. This is considered more efficient as many users will not have technical ability or time to run a validator. It is also democratic as the barrier to entry is low, and can be a one-time delegation. Otherwise, a lot of the functionality is similar to proof of stake.

![Delegated Proof of Stake (DPoS) compared with Proof of Stake: low barrier to entry and one-time delegation](Assets/unit_9.13.png)

We’ll talk more about Cardano being the first provably secure proof-of-stake protocol, years before Ethereum transitioned.

![Cardano uses Proof of Stake (PoS)](Assets/unit_9.14.png)

## Questions

1\. Proof-of-stake algorithms use which of the following methods to select a node that will be the validator of the next block?\
A) Network time protocol (NTP)\
B) a nonce\
**C) a random election method**\
D) digital signatures

2\. A ‘validator’ is a generic term but think of it as the entity responsible for validating the next block on the chain. On Ethereum, this is called?\
**A) a stake pool**\
B) useful proof of work\
C) a miner, or mining pool\
D) a nonce

3\. With proof of stake, blocks are said to be?\
A) diffused\
B) pipelined\
**C) forged**\
D) mined

4\. True or False. Each blockchain implements proof of stake differently with its own custom rules and configuration.\
**A) True**\
B) False

5\. Which one of cryptography’s most important discoveries, dating back to 1999, does Algorand and Cardano rely on?\
**A) Verifiable Random Function (VRF)**\
B) Quantum computing\
C) e-cash\
D) hieroglyphics

6\. A ‘validator’ is a generic term but think of it as the entity responsible for validating the next block on the chain. On Bitcoin, this is called?\
A) a stake pool\
**B) a miner, or mining pool**\
C) the k parameter\
D) the bitcoin standard

7\. With proof of work, blocks are said to be?\
A) diffused\
B) pipelined\
C) forged\
**D) mined**

8\. Which blockchain had the first provably secure proof-of-stake protocol?\
A) Bitcoin\
B) Ethereum\
**C) Cardano**\
D) Algorand
