# Why Open Source Rewards Calculation?

As we discussed, Cardano’s consensus protocol, [Ouroboros](https://github.com/input-output-hk/ouroboros-consensus), rewards delegators and stake pool operators with rewards as they contribute to securing the network. The Cardano ledger specifications outline formulas to calculate these rewards. Bearing this in mind, the Cardano Foundation has open sourced a [node-independent reward calculation](https://github.com/cardano-foundation/cf-java-rewards-calculation). The project intends to achieve a means of performing and validating the rewards calculation that is independent of a single implementation. It also looks to provide comprehensive documentation related to Cardano’s treasury, reserves, and pool rewards. This is complemented by a recent white paper Cardano Economic Parameters published by Cardano Foundation with Professor Massimo Morini.

![Cardano's monetary expansion: the reward formula with total reward R, pledge influence factor a0 = 0.3 and stake pool saturation k = 500](Assets/part_4.1.png)

As an open source repository under the MIT license, the initiative also deepens the Foundation’s commitment towards open source maturity and aims to garner contributions from the ecosystem at large. Moreover, the calculation can equally serve as an educational tool to demonstrate how [protocol parameter changes](https://cips.cardano.org/cip/CIP-9#updatableprotocolparameters) could impact the flow of funds. It ultimately enhances transparency and improves operational resilience.

![Liquid staking: the reserve and transaction fees fund the epoch's reward, while delegators' ada stays in their own wallets](Assets/part_4.2.png)

The Cardano blockchain offers several unique, carefully considered features. A key one is that staked ada remains in user wallets, enabling transfers to other wallets at any time. While this functionality has benefits, it also presents challenges in implementing rewards calculations. This necessitates the use of snapshots for rewards calculation, as outlined in the ledger specification.

![Snapshots: stake distribution snapshot, ledger election, analyze leader performances, begin reward calculations and distribute rewards across epochs 100 to 103](Assets/part_4.3.png)

## Questions

1\. What additional benefit does the node-independent reward calculation project aim to provide?\
A) To restrict access to Cardano’s treasury and reserves\
**B) To serve as an educational tool demonstrating the impact of protocol parameter changes**\
C) To eliminate the need for stake pool operators\
D) To reduce the transparency of Cardano’s reward system

2\. Under what license is the node-independent reward calculation repository released?\
A) GNU License\
B) Apache License\
**C) MIT License**\
D) BSD License

3\. What is a unique feature of Cardano’s staking mechanism mentioned in the text?\
A) Staked ada is locked in a central vault and cannot be transferred\
**B) Staked ada remains in user wallets, enabling transfers at any time**\
C) Staked ada is converted into a different token for staking purposes\
D) Staked ada cannot be used for rewards calculations

4\. Why does Cardano’s staking mechanism require the use of snapshots for rewards calculation?\
A) To prevent users from transferring ada between wallets\
**B) To address challenges posed by the ability to transfer staked ada at any time**\
C) To eliminate the need for stake pool operators\
D) To simplify the reward calculation process for fixed ada holdings
