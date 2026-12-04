# Rewards Flow Chart

The process begins with the calculation of new reserves, fees, the total rewards pot, and the treasury. Subsequently, pool rewards are determined based on this total rewards pot. The pool rewards are used to calculate the stake pool delegators’ and stake pool operators’ rewards. Due to the requirement for snapshot-based calculations, it can happen that a stake account might become unregistered after taking a snapshot. Consequently, the stake account cannot receive rewards after the calculation is completed, necessitating custom rules to handle those special situations.

![Rewards flow chart: transaction fees and monetary expansion form the total rewards pot, distributed to stake pools, SPOs, delegators, reserves and the treasury](Assets/unit_5.1.png)

These rules are naturally spread across the code base, as the calculation process itself is distributed over time. The [cardano-ledger repository](https://github.com/input-output-hk/cardano-ledger) aggregates most of the business logic, alongside relevant documentation. You can find some additional components required for this process in the cardano-node itself or in the [ouroboros-network](https://github.com/input-output-hk/ouroboros-network) repository.

Remember, a slot is every second on Cardano…and the code gets executed using a slot-based scheduler. This scheduling method can prove challenging to read and follow for those unfamiliar with the codebase. While developers have introduced certain optimizations to enhance the calculation's performance, these optimizations can make the code less straightforward to understand. The open source rewards calculation aims to address these challenges while maintaining the robust features native to the Cardano network.

![Slot-based scheduling: an epoch of one-second slots, each with a slot leader](Assets/unit_5.2.png)

Cardano ledger specification includes multiple equations that collectively define the flow of ada at the end of each epoch. Each node independently calculates the rewards per epoch in a distributed manner, with any potential rewards then distributed based on the consensus mechanism. Notably, no one entity completes this calculation, and no one can withhold rewards. These ada rewards, calculated every epoch, derive from the interaction of two sources: transaction fees and monetary expansion.

- Transaction fees: At the end of each epoch the value from the fee pot–the sum of all transaction fees in that epoch–goes into the total rewards pot.
- Monetary expansion: In addition to transaction fees, a fixed percentage of the reserve goes into the same total rewards pot.

![Cardano ledger specification: the reward formula with total reward R, pledge influence factor a0 = 0.3 and stake pool saturation k = 500](Assets/unit_5.3.png)

The total rewards pot is then divided into two segments. The first part goes into the treasury, while the second forms the stake pool rewards pot. Notably, the reserves originally started with approximately 14 billion ada and have decreased gradually.

![Ada rewards: the reserve and transaction fees fund the epoch's reward for delegators and stake pool operators](Assets/unit_5.4.png)

Simultaneously, another calculation computes the pool reward, utilizing the stake pool parameters that with the apparent pool performance determine the individual stake pool rewards. The resulting value forms the foundation for calculating both delegator and operator rewards. Importantly, all these calculations depend on protocol parameters. The rewards calculation forms an integral part of the Cardano blockchain ecosystem, making it crucial to educate people on how it works.

![Total rewards pot: the epoch's reward is divided between the treasury and the stake pool rewards pot](Assets/unit_5.5.png)

This knowledge empowers people to choose a stake pool that fits with their vision and values.

Note that Cardano uses a [Chimeric Ledger](https://iohk.io/en/research/library/papers/chimeric-ledgers-translating-and-unifying-utxo-based-and-account-based-cryptocurrencies/), where reward accounts are distinct from UTXOs, and are more akin to accounts in account-based blockchains. They are used for accumulating staking rewards, rather than using UTXOs, in order to avoid creating a large number of UTXOs with tiny values. Reward accounts are special on Cardano and cannot be created arbitrarily. When a user registers a staking credential, the system automatically creates a reward account.

![Chimeric ledger: Cardano combines the UTxO model for balances with an account model for rewards](Assets/unit_5.6.png)

## Questions

1\. What are the two sources of consensus rewards in Cardano?\
**A) Transaction fees and the reserve**\
B) Block creation and transaction validation\
C) Staking and delegation\
D) Mining and minting

2\. What is the initial step in the Cardano rewards calculation process?\
A) Calculating individual delegator rewards directly\
**B) Determining the total rewards pot, including new reserves, fees, and treasury**\
C) Distributing rewards to stake pool operators only\
D) Taking snapshots of unregistered stake accounts

3\. How often is a slot executed on the Cardano network, and what challenge does this pose for developers?\
A) Every 60 seconds, making the code easy to follow\
**B) Every second, making the slot-based scheduler challenging to read for those unfamiliar**\
C) Every 5 minutes, simplifying reward calculations\
D) Every 10 seconds, eliminating the need for optimizations

4\. Why does Cardano use a Chimeric Ledger with reward accounts distinct from UTXOs?\
A) To create a large number of UTXOs with tiny values\
B) To simplify the staking process by using UTXOs exclusively\
**C) To accumulate staking rewards and avoid creating many small-valued UTXOs**\
D) To allow arbitrary creation of reward accounts by users
