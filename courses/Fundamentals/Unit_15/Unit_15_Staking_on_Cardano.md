# Staking on Cardano

Cardano is a **proof-of-stake blockchain** that requires a fraction of the power required for proof-of-work blockchains. According to the [*Cambridge Bitcoin Electricity Consumption Index*](https://ccaf.io/cbeci/index/comparisons), the hardware that runs Bitcoin uses as much energy each year as a country such as Norway or Sweden. Cardano's ethos is to be as inclusive as possible with a low barrier to entry. Cardano stake pools have been run on *Rock Pi* as far back as [2019](https://youtube.com/watch?v=kXR1UXkM46s).

![Proof of stake blockchain: Cardano uses Proof of Stake (PoS) rather than energy intensive Proof of Work (PoW), with Bitcoin's energy use compared to that of Norway and Sweden](Assets/unit_15.1.png)

What is staking? Staking is crucial to securing the network. It is the process where ada holders delegate their funds to a stake pool and earn staking rewards in return. Any ada holder can run their own node which acts as a validator, processing transactions and adding new blocks to the chain. On Cardano, these are known as stake pool operators. The more ada staked, the stronger the network becomes. Stake pools receive rewards after each epoch, some of which are passed onto delegators. When you delegate your ada, your stake becomes active two epochs later. You will then start receiving rewards directly into your wallet every five days thereafter, hence staking rewards are often referred to as ‘passive income’.

![Staking: ada holders delegate to a stake pool, whose node produces new blocks, and rewards are shared with delegators](Assets/unit_15.2.png)

![Staking lifecycle: choose a stake pool and delegate in epoch N; stake is registered in N+1; stake is active and earning in N+2; those rewards are calculated in N+3 and paid out in N+4](Assets/unit_15.3.png)

Ouroboros provides a ‘best in class’ staking experience. There are no penalties such as ‘slashing’ where some, or all, of your stake can be revoked as punishment for dishonest behaviour. There are no lock-up (bonding) periods. Rewards are distributed automatically every epoch and your funds are always accessible any time. Staking on Cardano is described as non-custodial, meaning you have sole custody of your ada, and you alone are responsible for securing your wallet. When you delegate your ada, your stake is never at risk of being taken by the stake pool operator, or a third party. This is not always the case with other proof of stake blockchains.

![Ouroboros, best in class proof of stake: no slashing, no bonding periods, rewards automatically distributed, secure delegation of ada and self-custody](Assets/unit_15.4.png)

Cardano’s network is very decentralized with over 3,000 globally distributed stake pools. Cardano’s architecture is designed to prevent centralization by using economic incentives that stimulate decentralization. Stake pools naturally want to expand as much as possible, the more delegated stake they attract, the more blocks they would produce. The network is configured to prevent single stake pools from becoming too large. There are a number of parameters that aim to find the optimum balance of stake delegated to an ideal number of stake pools.

At a high level, the protocol works by ensuring that if a pool attracts more delegated stake than a given threshold, the pool’s payout will fall accordingly. If a pool is said to be saturated in this way, attracting more delegated stake will no longer increase the rewards. The ideal result is *a set number of stake* pools of approximately equal size. It rarely ends up this way exactly in practice, but it is sufficient motivation for most participants to behave in an honest fashion out of their own self-interest to maximize their rewards. Note nobody’s stake is ever revoked, but you may not be earning full rewards if you try to game the system.

![How proof of stake works: once delegated stake passes the saturation point threshold, rewards no longer increase and payouts fall accordingly](Assets/unit_15.5.png)

Before we go, we should point out that stake pool operators (SPOs) are the backbone of the Cardano network. The nodes (servers) they run add blocks to the network and validate transactions. A stake pool operator maintains hardware that facilitates the Cardano blockchain and is rewarded accordingly based on stake in the network and pool performance. Staking on Cardano has a very high participation rate compared to other chains. Cardano leverages the successful stake pool model to implement some of the interoperability and governance features we’ll talk about shortly. SPOs essentially become infrastructure providers for rolling out new features released in new node versions.

![Stake Pool Operators (SPOs) run the node servers that produce blocks for Cardano and are rewarded in ada](Assets/unit_15.6.png)

## Questions

1\. Which of the following is described as the process where ada holders delegate their funds to a stake pool and earn rewards in return?\
A) Voting\
**B) Staking**\
C) Mining\
D) Slashing

2\. True or False? Cardano is a Proof of Stake blockchain that requires a fraction of the power required for Proof of Work blockchains.\
**A) True**\
B) False

3\. When you delegate your Ada, your stake becomes active when?\
**A) Two epochs later**\
B) Instantly\
C) On the next slot\
D) At the next hard fork

4\. Which of the following statements are true regarding the Ouroboros staking experience?\
A) There are no penalties such as ‘slashing’.\
B) There are no lock-up (bonding) periods.\
C) Rewards are distributed automatically every epoch, and your funds are always accessible any time.\
D) Staking on Cardano is non-custodial.\
**E) All of the above**

5\. If a pool is saturated, attracting more delegated stake will result in which of the following?\
A) Network restart\
**B) The rewards for that pool will be affected**\
C) K is raised to 1,000\
D) the networks transitions to Proof of Work

6\. True or False? With Cardano's staking model, nobody’s stake is ever revoked, but you may not be earning full rewards if you try to game the system.\
**A) True**\
B) False
