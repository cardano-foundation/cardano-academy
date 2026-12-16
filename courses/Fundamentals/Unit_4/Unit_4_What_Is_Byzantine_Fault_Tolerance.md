# What Is Byzantine Fault Tolerance?

Banking and traditional payment systems are built on ‘**trusting**’ a central entity.

![Traditional payment systems (centralized): a bank sitting between cash and debit or credit cards](Assets/unit_4.1.png)

Cryptocurrencies offer an alternative, running on top of ‘**trustless**’ blockchain technology. Just like any payments system, users of a cryptocurrency network also need to agree on the current state of the blockchain. They must reach ‘**consensus**’, but achieving consensus in a distributed system securely and efficiently is not a trivial feat.

![Cryptocurrencies (decentralized): cryptocurrencies run on a blockchain, a distributed network that follows rules to reach consensus](Assets/unit_4.2.png)

How can a distributed network of participants agree on a course of action if we know there are some bad actors behaving dishonestly? This is the challenge posed by the thought experiment described in a 1982 paper known as the **Byzantine Generals Problem**.

The conundrum is about Byzantine generals attacking a walled city who face communication problems when trying to agree on their next move. Each general has his own army, and each army is deployed in different locations surrounding the target city.

![Byzantine Generals Problem: generals surround a castle and its defenders, communicating by messenger](Assets/unit_4.3.png)

The generals need to decide together whether to attack or retreat. It is impossible to know in advance which is the right option, but their chances will be much better if they reach consensus, and move forward in a coordinated manner.

![Byzantine Generals Problem: the generals must reach consensus on whether to attack or retreat](Assets/unit_4.4.png)

Note that:

1) each general must vote to attack or retreat

2) votes are irreversible

3) all generals must agree to the same decision

![Byzantine Generals Problem: the generals vote, with irreversible votes leading to the same decision](Assets/unit_4.5.png)

The generals can only communicate through messages which may not make it to all other generals, could be misinterpreted, or misspoken along the way. Assuming they reach the intended recipient, any of the other generals may still go rogue.

![Byzantine Generals Problem: the same siege with a traitorous general and conflicting messages passing between the generals](Assets/unit_4.6.png)

If we apply the same dilemma to computer science, specifically blockchains, you can think of each general as a node, or a peer, on the network, and the nodes need to achieve consensus on the current state of the system. The majority of nodes in a distributed network must agree and execute the same action in order to avoid catastrophic failure.

![Byzantine Generals Problem in blockchains: a majority of nodes in a distributed, decentralized peer-to-peer network must agree](Assets/unit_4.7.png)

This is where the property **Byzantine Fault Tolerance** comes from. If a system is described as **Byzantine Fault Tolerant (BFT)**, it is robust enough to achieve consensus in adverse conditions. It will continue functioning even if some of its nodes stop communicating or act maliciously.

![Byzantine Fault Tolerance: a distributed peer-to-peer network keeps functioning even though one node has stopped communicating](Assets/unit_4.8.png)

Different blockchains use various consensus algorithms to achieve Byzantine Fault Tolerance. The most common ones are **Proof of Work (PoW)** and **Proof of Stake (PoS)**, but there are others too.

![Proof of work, shown as a pickaxe and shovel, and proof of stake, shown as a safe](Assets/unit_4.9.png)

**Byzantine fault-tolerant systems** feature in many industries such as aviation, nuclear energy and the aerospace industry. **Bitcoin** was the first cryptocurrency to feature this unique property and leads us nicely into our next lesson…

![Byzantine Fault Tolerance (BFT) in practice: aviation, nuclear energy, the aerospace industry and cryptocurrencies](Assets/unit_4.10.png)

## Questions

1\. If a system is robust enough to achieve consensus in adverse conditions, it will continue functioning even if some of its nodes stop communicating or act maliciously. Such a system is said to be?\
A) In sync\
**B) Byzantine Fault Tolerant**\
C) Hash Collision Resilient\
D) Restart Resistant

2\. Which of the following is the challenge posed by the Byzantine Generals Problem?\
A) How can a distributed network of participants agree on a course of action if it is assumed there are no bad actors?\
B) How can a centralised network of participants agree on a course of action if we know at 33% of them are good actors?\
**C) How can a distributed network of participants agree on a course of action if we know there are some bad actors behaving dishonestly**\
D) The BGP problem dictates that the blockchain trilemma can never be solved.

3\. What conundrum is about a group of generals attacking a walled city who face communication problems when trying to agree on their next move?\
A) The blockchain trilemma\
**B) The Byzantine Generals Problem**\
C) The k factor\
D) The Riemann Hypothesis
