# Rewards, Reserve and Parameters

## Consensus rewards and reserve

The first kind of incentives we find in the system are consensus rewards… Ouroboros awards stake pools for their work through consensus rewards proportional to the blocks they produce. These rewards have two different sources: transaction fees and the reserve. Transaction fees are self-explanatory and correspond to the fees the system collects on all transactions in each block, per epoch. The reserve is a pot of unallocated Ada tokens the system set aside at Cardano’s genesis and hasn’t issued yet.

![Consensus rewards: ada reserves and transaction fees feed the total reward pot, which is split between the treasury and stake pools](Assets/part_2.1.png)

Note some outliers exist, which the report details more, that are not part of the circulating supply. In every epoch, the system puts a certain percentage of the reserve into circulation through rewards.

That percentage we call the monetary expansion and typically denote it as ρ (Rho). It is a configurable protocol parameter whose value the system currently sets at 0.3%. Thus every epoch, a maximum of 0.3% of the unallocated Ada is put in circulation, and since the reserve does not replete, this amount gradually gets smaller. At this rate, the system halves the reserve roughly every five years.

Note that the exact amount put in circulation depends also on the blocks produced during that epoch. If the system only produces half the blocks it was expected to produce, it puts only half of the planned monetary expansion into circulation thus making the creation of new tokens entirely proportional to the actual block production. Due to the current ledger rules it could happen, that the reserve grows, if ρ (Rho) becomes very small, then that the fee pot would make the majority of the total rewards pot.

![Monetary expansion: reserve (rho = 0.3%) and transaction fees form the virtual reward pot, split 20% to the treasury and 80% to staking rewards across pools](Assets/part_2.2.png)

## Stake rewards and pool parameters

On the other hand, delegators are also incentivized. In exchange for their delegation, ada holders receive a proportion of the rewards the stake pool earns according to parameters both fixed by the protocol and set by the stake pool itself.

![Staking rewards flowing from a stake pool out to its delegators](Assets/part_2.3.png)

A flat cost is taken from the total rewards granted to the pool with a minimum imposed by the protocol. This minimum is known as “min pool cost,” and it currently sits at 170 Ada. It is meant to cover the cost of running a stake pool. Then, the pool sets a variable cost–or pool margin–as a percentage. On Cardano, most pools oscillate between 1% and 3%. Once the system deducts this cost from the pool rewards, it splits the remainder across all delegates proportionally to the stake they contributed to the pool.

Another particularly interesting parameter is called the pledge. The pledge represents a minimum amount of stake that pool owners commit to delegating to their own pool as a testimony of their seriousness and involvement. Note that pledge is optional, but think of it as a gesture by the SPO to have “skin in the game.” A high pledge means that the pool is more likely to produce blocks–and thus generate rewards–even if it hasn’t yet attracted many delegators. Pools declare the pledge when registering, and they must meet it through delegation. Should a pool not meet its declared pledge, it would receive no rewards from the system at all.

Attracting delegation is not an exact science. Besides marketing and branding, some parameters provide a means for stake pools to compete with one another. A higher pledge or a lower variable fee is usually good to attract delegators. With incentives for stake pools, delegators, and liquid staking, Cardano ensures that a high amount of the total available stake takes part in the consensus at all times, helping secure the network against malicious actors.

![Stake pool: delegated stake from three users plus the SPO's pledge make up the pool's stake](Assets/part_2.4.png)

## Questions

1\. What is the term for the number of tokens a Stake Pool Operator personally contributes to block production?\
A) Delegated stake\
B) **Pledge**\
C) Active stake\
D) Reserve

2\. What is a key characteristic of Cardano's delegation system that distinguishes it from other proof-of-stake systems?\
A) Tokens are locked for a fixed period\
**B) Stake remains liquid throughout the delegation process**\
C) Only a limited number of users can delegate to a single pool\
D) Delegation requires a minimum amount of ADA

3\. What is the term for the configurable protocol parameter that determines the percentage of the reserve put into circulation each epoch?\
A) Token issuance rate\
B) Reserve ratio\
C) Inflation rate\
**D) Monetary expansion (ρ)**

4\. What is the current value of the monetary expansion parameter (ρ) in Cardano?\
A) 0.1%\
B) 0.5%\
**C) 0.3%**\
D) 3%

5\. In the Cardano protocol, what is the minimum flat cost that is deducted from the total rewards granted to a stake pool?\
A) 100 ada\
**B) 170 ada**\
C) 340 ada\
D) 250 ada

6\. What is the purpose of the pledge parameter in Cardano's stake pool system?\
A) To ensure that all delegators receive equal rewards\
B) To prevent stake pools from becoming too small\
**C) To incentivize stake pool operators to have "skin in the game"**\
D) To limit the number of stake pools in the network

17\. What is the name of the special reserve of tokens in the Cardano network used to fund its ecosystem's development?\
**A) Cardano treasury**\
B) Reserve pool\
C) Development fund\
D) Community chest
