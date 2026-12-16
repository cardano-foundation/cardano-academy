# Scalability Case Study: The Lightning Network

The **Lightning Network** is a **‘Layer 2’ payment protocol** that functions on top of a **‘Layer 1’** blockchain, in this case Bitcoin. Joseph Poon and Thaddeus Dryja published the [Lightning Network white paper](https://lightning.network/lightning-network-paper.pdf) in February 2015. As Bitcoin can only process **seven transactions per second today**, the paper proposes a solution to this scalability challenge by executing transactions away from the main chain, or **‘off-chain’**. The Lightning Network leverages **user-generated bi-directional payment channels** to enable almost instantaneous transactions with smaller transaction fees.

![Lightning Network: a Layer 2 network of payment channels sitting on top of the Layer 1 Bitcoin blockchain](Assets/unit_7.1.png)

So how does Lightning Network work? A **payment channel** is created with an **on-chain transaction**, then the channel facilitates **unlimited off-chain transactions** without requiring consensus on-chain. This means transactions can be executed **much faster for lower fees**. When opening a payment channel, two parties set up a **multi signature wallet** and add some funds to it.

![Payment channel: two users transact through a Lightning channel anchored to the Bitcoin blockchain, giving faster transactions and lower fees](Assets/unit_7.2.png)

You can think of it like a safe, where funds are traded back and forth but only accessible when both parties confirm their private keys. Each party signs and updates their records after each transaction. When they’ve finished doing business, the payment channel is closed and the latest updated balance is shared with the entire Bitcoin network.

![Payment channel: both parties sign transactions, with funds held in a multi-signature wallet](Assets/unit_7.3.png)

In case of disagreement, either party can revert to their updated records and recover their funds.

![Lightning Network payment channel: funds in the multi-signature wallet are subject to a time limit](Assets/unit_7.4.png)

You may be wondering how does a single payment channel between two parties solve Bitcoin’s scalability problem? This was just a simplification, as these single payment channels are the building blocks for a vast network. Even if Bob doesn’t have a direct payment channel with Alice, he can find an **interconnected payment route via other channels**. For example, if Alice wants to pay Bob, but doesn’t have a direct channel, she can leverage Fred’s channel who is a mutual friend. The smart contract will automatically find the shortest route, even if it must traverse several payment channels, otherwise it wouldn’t live up to its name as the Lightning Network!

![Interconnected payment route: a payment passes between two users through an intermediary who has channels open with both](Assets/unit_7.5.png)

The Lightning Network does have some drawbacks. For example, the receiving party needs to be online for a transaction to go through. Opening and closing a payment channel still requires an on-chain transaction. We’ll see later in the course how Cardano addresses some of these issues with a similar solution.

![Lightning Network drawbacks: a payment fails when the receiving party is offline, and opening or closing a channel still requires an on-chain Bitcoin transaction](Assets/unit_7.6.png)

## Questions

1\. Which of the following is a ‘Layer 2’ payment protocol that functions on top of the ‘Layer 1’ blockchain Bitcoin?\
A) Hydra\
B) Mithril\
**C) The Lightning Network**\
D) Rootstock

2\. Choose an option to fill in the blank. When opening a Lightning Network payment channel, two parties set up a \_\_\_\_ and add some funds to it.\
A) hardware wallet\
B) Mithril signature\
C) mining pool\
**D) multi-signature wallet**

3\. True or False. In case of disagreement while using the Lightning Network, either party can revert to their updated records and recover their funds.\
**A) True**\
B) False

4\. What leverages user-generated bi-directional payment channels to enable almost instantaneous transactions with smaller transaction fees on Bitcoin?\
**A) The Lightning Network**\
B) Hydra\
C) Input endorsers\
D) Pipelining
