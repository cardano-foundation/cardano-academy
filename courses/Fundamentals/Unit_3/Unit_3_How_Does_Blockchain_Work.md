# How Does Blockchain Work?

The term **Distributed ledger technology (DLT)** is often used interchangeably with blockchain. DLT is the infrastructure and protocols which enable simultaneous access, validation, and record keeping across a networked database. A Blockchain is just a specific type of DLT.

![Distributed Ledger Technology (DLT): blockchain is a specific type of DLT offering simultaneous access, validation and record-keeping](Assets/unit_3.1.png)

Getting a little more technical, a blockchain is a chronological chain of linked, cryptographically secured blocks. Blockchains are ‘append only’, so you can only add data as part of a block. Each block contains a list of transactions, a reference to the previous block and metadata about the transactions. It can also contain other things, but more about that later.

![A secured chain of blocks, each holding data in the form of transaction lists](Assets/unit_3.2.png)

To understand how these blocks are chained together, we need to talk about **hashing**.

**Hashing** is the process of using mathematical hash functions to take an input of data, which can be any size, and output a fixed size string.

![Hashing: variable input data passes through a hash function and comes out as a fixed string, a44b3edfa486c34](Assets/unit_3.3.png)

Hash functions are used throughout blockchain as you can use all sorts of input such as text, images, even videos of varying size and the output hash will always be a set length. The precise length of the output hash depends on which hashing algorithm you use.

![Hashing: text, images and videos all pass through the hash function to give an output hash of a set length](Assets/unit_3.4.png)

In blockchain systems, each block has its own hash that acts as a unique identifier. Each time a new block is created, its hash is produced based on the hash of the previous block.

Blocks are connected through **cryptographic hashes.** Every block hash is unique as the odds of finding two different pieces of data which produce the identical hashes is practically impossible.

![Hashing: each block in the chain is hashed, producing unique hashes that link the blocks](Assets/unit_3.5.png)

Such a scenario where two separate inputs produce the same hash output is known as hash collision. This is basically why Blockchain is considered tamper proof as it is resistant to such hash collisions.

![Hash collision: two separate inputs producing the same hash output, a44b3edfa486c34](Assets/unit_3.6.png)

Blockchains rely on a mix of **cryptography** and **game theory** to function correctly. In a blockchain context, game theory is about creating the right incentives so that enough rational actors will behave honestly otherwise their investment will be at risk. We’ll revisit these incentives later, for now, let's look at some of the other key cryptographic building blocks that feature in Blockchains.

![Blockchain combines cryptography with game theory, where rational actors respond to incentives and investments](Assets/unit_3.7.png)

**Public key cryptography** is where a user has a pair of keys, a **private key** they keep secret that is linked to a **public key**, which can be shared. The public key can be generated from the corresponding private key, but you can’t retrieve the private key from the public key.

![Public keys, private keys: a private key and a public key are mathematically linked](Assets/unit_3.8.png)

Therefore, there's no risk of compromise when sharing the public key, something the sender needs in order to send you something. Think of it like sharing your email address publicly, while you still keep your login password secret.

![A public key being shared from one user to another](Assets/unit_3.9.png)

Private key holders can also digitally sign a message with their private key. The receiver can then compare the public key with a signature and rest assured the message is from who it's supposed to be from.

![Alice and Bob each hold a private key and share a public key, using them to sign and verify each other's documents](Assets/unit_3.10.png)

Anyone who knows your private key can generate this signature to spend your funds, or reject a transaction, or otherwise impersonate you so it’s critical this key remains private. The different options to protect your credentials are covered in later courses.

![A private key creates a digital signature; anyone who obtains it could spend funds, reject transactions or impersonate you](Assets/unit_3.11.png)

Blockchains typically leverage a **distributed peer-to-peer network** for fault tolerance and transparency. The goal is for each peer to have the same blockchain data. If not, a peer can reach out to another peer for an update. Some networks are configured slightly differently. For example, Cardano’s network protocol only uses a ‘pull’ communication method for security reasons. If a node tries to ‘push’ information, it is automatically disconnected. Peer-to-peer networking ensures that a network outage impacting some of the peers won’t bring down everyone everywhere. The blockchain will continue to function, and when the disruption is resolved, the impacted peers can reach out to other peers and get updated with the latest blockchain data.

![Peer-to-peer network: computers and their blocks connected in a distributed peer-to-peer network](Assets/unit_3.12.png)

**Consensus mechanisms** are key to blockchains achieving immutability. A consensus mechanism is a protocol that brings all nodes of a distributed blockchain network into agreement (consensus) around a single data set. You can think of them as the verification standards through which each block gets added to the blockchain.

![Consensus mechanisms: a blockchain uses a consensus mechanism to agree on a single data set](Assets/unit_3.13.png)

There are various consensus mechanisms functioning on different blockchains today. They can be configured for certain requirements, with most having trade-offs around the blockchain trilemma.

![Consensus mechanisms: consensus surrounded by its three properties of safety, liveness and finality](Assets/unit_3.14.png)

**Proof of work** and **proof of stake** are the two most common consensus mechanisms, and the focus of this course. The Cardano Blockchain Certified Associate, CBCA course goes into greater depth on alternative Proof of X mechanisms if you’re interested.

![Proof of work, shown as a pickaxe and shovel, and proof of stake, shown as a safe](Assets/unit_3.15.png)

The real USP (unique selling point) of blockchain is that it guarantees integrity and trust in a distributed system even when participants are untrustworthy. In doing so, blockchain solves an old computer science problem referred to as the Byzantine general problem, which we’ll talk about next…

![Unique selling point of blockchain: integrity and trust](Assets/unit_3.16.png)

## Questions

1\. The term Distributed ledger technology (DLT) is often used interchangeably with which of the following?\
A) Double-entry bookkeeping\
B) Centralization\
C) Fiat currencies\
**D) Blockchain**

2\. Which of the following statements are true of Blockchains?\
A) Blockchains are ‘append only’\
B) Each block contains a list of transactions\
C) Each block contains a reference to the previous block\
D) Each block contains metadata about the transactions\
**E) All of the above**

3\. Which of the following is the process of using mathematical hash functions to take an input of data, which can be any size, and output a fixed size string?\
A) Filtering\
**B) Hashing**\
C) Shredding\
D) Pruning

4\. The precise length of the output hash depends on which of the following?\
A) How busy the blockchain is at that time\
B) What time of day it is\
**C) The hashing algorithm you use**\
D) Input size of data

5\. What does the following describe "A user has a pair of keys, a private key they keep secret, and a public key, which is shared”?\
A) NFTs\
B) Private key cryptography\
**C) Public key cryptography**\
D) Double spending

6\. True or false? Blockchain is unrelated to Distributed Ledger Technology.\
A) True\
**B) False**

7\. Blocks are connected through which of the following?\
A) Wallet addresses\
**B) Cryptographic hashes**\
C) Fibre optic cables\
D) Connected every restart

8\. A scenario where two separate inputs produce the same hash output is known as?\
A) Hard fork\
B) Byron reboot\
C) Governance Action\
**D) Hash collision**

9\. What is described as a protocol that brings all nodes of a distributed blockchain network into agreement around a single data set?\
**A) A consensus mechanism**\
B) CEO\
C) Cardano Improvement Proposal\
D) A twitter thread

10\. What are the two most common consensus mechanisms?\
**A) Proof of work**\
B) Proof of burn\
C) Proof of restart\
**D) Proof of stake**
