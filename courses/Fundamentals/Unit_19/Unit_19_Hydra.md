# Hydra

We talked about the Lightning Network on Bitcoin earlier. **Hydra** is another Layer 2 scaling solution tailored for Cardano.

**Hydra** introduces **isomorphic state channels** to increase throughput with reduced transaction fees and storage needs. Hydra is developed using principled, evidence-based research making it easier to perform transactions off-chain while utilizing the main-chain ledger for secure settlement.

![State channels: transactions move off the main chain into a state channel to increase throughput and reduce transaction and storage fees](Assets/unit_19.1.png)

Hydra can sound very complicated but lets demystify some of the jargon. Let’s first clarify what **‘isomorphic state channels’** are. **‘Iso’** is a prefix meaning equal, like you may have heard the term isometric, meaning equal measurements. **‘Morphic’** is related to shape or form. So isomorphic means having the same structure and properties.

![Demystifying Hydra, isomorphic state channels: 'iso' meaning equal and 'morphic' relating to shape or form, so having the same structure and properties](Assets/unit_19.2.png)

**‘State channels’** extend the idea of payment channels to also support smart-contracts over off-chain channels. Participants in the channel can now, in addition to traditional transactional payments, execute scripts to handle complex logic, off-chain, before committing the result back to the layer 1 mainchain.

![Advanced off-chain logic with Hydra: two users with ledgers on the main chain run smart contracts in an off-chain state channel](Assets/unit_19.3.png)

Participants lock funds into a smart contract. They can then transact with others in the state channel, off-chain, in whatever fashion meets their use case. Afterwards, the outcome is settled on-chain, without requiring the full transaction history of what occurred off-chain in the meantime.

![Effortless off-chain transactions in Cardano state channels: several participants interacting through shared smart contracts](Assets/unit_19.4.png)

Developers can leverage Cardano’s proven infrastructure to develop wallets and dApps that communicate with the layer 2 system, drastically reducing the learning curve for Hydra.

![Building on Cardano with ease: a developer uses the same wallets and dApps on Cardano and on Hydra](Assets/unit_19.5.png)

While Hydra is being developed in collaboration with the Ouroboros protocol and the Cardano ledger, it may also be used with other systems that have the same properties as Cardano. Hydra replicates the main chain’s functionality while minimizing friction for users, but still allows the flexibility of having a different fee structure and timing constraints on the layer 2.

![Hydra, efficient and flexible Layer 2 scaling: a Hydra head replicates the main chain's functionality off-chain for transactions between users](Assets/unit_19.6.png)

Hydra gels seamlessly with Cardano as extended UTXO and smart contracts allow developers to build rich isomorphic state channels. In comparison, the Lightning Network faces some friction as Bitcoin does not support programmability.

![Bitcoin's Lightning Network vs Cardano: Lightning takes a winding route to Bitcoin, while the Hydra protocol maps directly onto Cardano](Assets/unit_19.7.png)

## Questions

1\. Which of the following introduces isomorphic state channels to increase throughput with reduced transaction fees and storage needs?\
A) Mithril\
**B) Hydra**\
C) Input Endorsers\
D) Pipelining

2\. True or false. Isomorphic means having the same structure and properties.\
**A) True**\
B) False

3\. Which of the following extend the idea of payment channels to also support smart-contracts over off-chain channels?\
**A) State channels**\
B) Sidechains\
C) ZK rollups\
D) Input Endorsers

4\. True or false. Participants in a state channel can, in addition to traditional transactional payments, execute scripts to handle complex logic, off-chain, before committing the result back to the layer 1 mainchain.\
**A) True**\
B) False

5\. True or false. Hydra is being developed soley in collaboration with the Ouroboros protocol and the Cardano ledger.\
A) True\
**B) False**
