# Cardano's Monetary Policy

You may often hear the term **tokenomics** in regards to cryptocurrencies. This is referring to the economic model of a coin or token, including its total supply, circulating supply and initial distribution among other factors.

![Tokenomics: demand, distribution and supply, where supply is split into total and circulating](Assets/unit_20.1.png)

Cardano had a very fair token distribution, in comparison to its counterparts with 80% of ada owned by the public.

![Tokenomics: pie charts of initial token allocations for Cardano, Solana, Ergo, Polkadot and Internet Computer, split between public, community allocations, insiders, and foundations and more. Note: Ethereum has no max supply](Assets/unit_20.2.png)

The **total supply of 45 billion Ada** refers to the amount of ada that will only ever exist and approximately 35 billion of that is the current circulating supply. Cardano's **monetary policy** is a carefully considered approach to ensure the inflation rate remains low in the long term. This is achieved by setting a parameter to control the maximum percentage of ada that can be released in a given period. The Cardano monetary policy is the result of academic research on the game theory associated with inflation, including a rigorous analysis of the effects of Cardano's circulating supply on its overall value.

![Cardano's monetary policy: the inflation rate falls as circulating supply grows, with 14B ada in reserve to support ecosystem growth and 2.8B ada to be distributed from the on-chain treasury](Assets/unit_20.3.png)

Cardano's monetary policy is designed to **incentivize stake pool operators** to participate in the staking model to guarantee the long-term sustainability of the network. Ada holders who delegate and stake pool operators are rewarded for their support with a proportion of ada each epoch, in addition to transaction fees.

![Incentivizing Stake Pool Operators (SPOs): ada reserves, which started at 14B ada, and transaction fees fill the total reward pot, which is split between the treasury and stake pools A, B and C](Assets/unit_20.4.png)

**Transaction fees** are deterministic, or predictable, for developers interacting with Cardano. Compared to other cryptocurrencies, Cardano handles fees a little differently. Fees do not go straight to the block producer. Instead, they are pooled and distributed to all stake pools that created blocks during an epoch.

Incentivizing users to participate in staking and governance is not an exact science. There are examples of blockchains who have suffered low participation numbers and have switched to a model that pays participants.

![Cardano's monetary expansion: the reward formula for a block producer, based on total reward R, pledge influence factor a0 = 0.3, stake pool saturation k = 500, delegated stake and the SPO's pledge](Assets/unit_20.5.png)

Cardano's **monetary expansion** depends on a long-term commitment by stake pool operators to support the chain. It is the SPOs who run the cardano-node, which is the heartbeat of the network. The incentive system does not significantly change over time, and while staking rewards gradually depreciate, transaction fees should increase as adoption grows. SPOs can also receive rewards by providing similar support for sidechains and partner chains. More about that shortly.

![Staking lifecycle: choose a stake pool and delegate in epoch N; stake is registered in N+1; stake is active and earning in N+2; those rewards are calculated in N+3 and paid out in N+4](Assets/unit_20.6.png)

Cardano's monetary policy focuses on two main points:

1. Staking rewards for those participating in the network as we have discussed.
2. Funding the treasury.

Staking rewards come from two sources. Fees from every transaction and from all blocks produced during each epoch go into a virtual pot. A fixed percentage of the remaining ada reserves is also added to this pot every epoch. Ada reserves is the difference between total supply and circulating supply. That percentage (denoted ρ) is known as the monetary expansion. It is a protocol parameter currently set at 0.3%, but may be updated in future.

![Cardano's monetary expansion: transaction fees and the ada reserve fill a virtual pot, part of which goes to the ada treasury](Assets/unit_20.7.png)

A set percentage of the pot is then sent to the treasury and the rest is used as epoch rewards.

![Cardano's monetary expansion: the reward formula for a block producer, based on total reward R, pledge influence factor a0 = 0.3, stake pool saturation k = 500, delegated stake and the SPO's pledge](Assets/unit_20.5.png)

The treasury is another important keystone of Cardano's monetary policy. The goal is that there will always be funds available to develop Cardano. The funds should be accessible through governance mechanisms where proposals are voted on by ada holders. Funds are regularly sent to the treasury to ensure it is always topped up.

This main goal of *Project Catalyst*, and ultimately the ‘Age of Voltaire’, is to enable access to treasury funds via on-chain governance mechanisms.

![Cardano's monetary expansion: the ada treasury is allocated by voting through Project Catalyst and the Age of Voltaire](Assets/unit_20.8.png)

There are many other [parameters](https://cexplorer.io/params) you can review online. We'll look at them in greater detail in future courses.

## Questions

1\. Which of the following refers to the economic model of a coin or token, including its total supply, circulating supply and initial distribution among other factors?\
A) Market Cap\
B) Governance model\
**C) Tokenomics**\
D) Consensus Model

2\. Which of the following is the total supply of ada, referring to the amount of ada that will only ever exist?\
**A) 45 billion**\
B) 21 million\
C) 35 billion\
D) There is no fixed total supply

3\. Ada holders who delegate, and stake pool operators are rewarded for supporting the network with which of the following?\
A) Free merchandise\
**B) A proportion of ada each epoch**\
C) A proportion of ada each slot\
D) Transaction fees

4\. True or false. With Cardano's staking model, the incentive system does not significantly change over time. While staking rewards gradually depreciate, it's expected transaction fees should increase as adoption grows.\
**A) True**\
B) False

5\. Which of the following is the difference between total supply and circulating supply of ada?\
A) Staking rewards\
B) Project Catalyst\
C) The k parameter\
**D) Ada reserves**
