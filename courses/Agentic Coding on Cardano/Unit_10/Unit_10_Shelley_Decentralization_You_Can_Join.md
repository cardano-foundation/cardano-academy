# Shelley - Decentralization You Can Join

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Explain what makes Ouroboros different from other consensus protocols: a peer-reviewed security proof
* List the five properties that make Cardano staking non-custodial — and verify three of them live
* Tell the story of the November 2025 mainnet fork, and why its resolution was the protocol working as proven
* Delegate stake on preprod and leave your Shelley stamp

## Shelley - Proof Of Stake, With A Proof

The Romantic poet — Percy Bysshe Shelley, who wrote that power corrupts when held too closely. The second era carries his name because this is where power was pushed to the edges: block production handed from a federated core to thousands of independent operators.

![Shelley era intro: poet Percy Bysshe Shelley, a federated core giving way to thousands of independent stake pools, with Shelley highlighted on the era road](Assets/unit_10.1.png)

On the era road, the second stop.

**MYTH:** *"Proof of stake is unproven and staking locks your funds up."*

Both halves of that sentence are testable. Let's test them.

![Myth that proof of stake is unproven and locks up funds, split into two questions: is it unproven, and does it lock your funds](Assets/unit_10.2.png)

### Ouroboros: The Proof Is The Point

Cardano's consensus protocol, Ouroboros, is "the first Proof of Stake protocol with a rigorous, peer-reviewed security proof", published at CRYPTO 2017 (Kiayias, Russell, David, Oliynykov), and it went on to become one of the most cited security papers of its half-decade. This is the formal-methods story from Unit 3 wearing its consensus hat: the protocol wasn't built and then argued about; it was proven, then built.

![Ouroboros as the first Proof of Stake protocol with a peer-reviewed security proof (CRYPTO 2017, Kiayias, Russell, David, Oliynykov): proven, then built](Assets/unit_10.3.png)

Time is divided into epochs and slots; a private lottery (verifiable random functions) elects a slot leader to produce each block, with winning chances proportional to stake; and the protocol is provably secure as long as honest participants control the majority of staked ada. Remember this phrase verifiable random function for later: the trick the chain itself uses to run a lottery nobody can rig or predict is, since the BLS12-381 primitives arrived, something your own contracts can use too. We’ll return to this in Unit 12.

![Ouroboros mechanics: an epoch divided into slots, a VRF lottery picks a slot leader to produce a block, provably secure with an honest majority of staked ada](Assets/unit_10.4.png)

Finality is **probabilistic**: the chance of a block being reversed falls exponentially as blocks stack on top of it. In practice a transaction is settled in minutes; the mathematical bound is the security parameter **k = 2,160 blocks, about 12 hours**. Write that number down. It stops being abstract later in this unit.

Who actually produces the blocks? As of 2026, roughly **3,000 active stake pools**, run by independent operators worldwide with no single entity controlling the network. And the decentralization is not enforced by decree; it *emerges from the economics*: the reward design makes oversized pools less attractive, nudging the system toward many evenly-sized pools, and operators pledge their own ada, which makes armies of fake pools unprofitable.

![Ouroboros parameters: chain reversal chance falls exponentially with k = 2,160 blocks (about 12 hours); roughly 3,000 independent pools, reward design favours evenly sized pools and pledge](Assets/unit_10.5.png)

A fresh node can bootstrap to the chain tip in minutes using **Mithril**: chain snapshots certified by a threshold signature of the stake itself, so the shortcut carries the same trust as the consensus — cryptographic, not social. Prefer no shortcut at all? Ouroboros Genesis lets a brand-new node join from the genesis block and find the honest chain entirely on its own, no trusted checkpoint required. So it can be minutes with a certificate, or trustless from scratch. As the dev portal notes: "proof of stake consumes a fraction of the energy of proof of work."

![Mithril snapshots sync a node to the tip in minutes with cryptographic trust, Ouroboros Genesis is trustless from block one, at a fraction of proof-of-work energy](Assets/unit_10.6.png)

### What Staking Actually Means Here

Now the second half of the myth. On Cardano, delegation is **non-custodial**. Five properties, each one a difference from what newcomers expect:

1. **Your ada never leaves your wallet.** You issue an on-chain certificate that counts your stake toward a pool; you keep full spending control.
2. **No lock-up.** Your ada stays liquid, spendable at any time.
3. **No minimum.** Any amount counts. (Registering your stake key the first time costs a refundable 2-ada deposit, returned when you deregister.)
4. **No slashing.** Delegated ada is never at risk. If a pool underperforms, you miss rewards for that epoch, you never lose principal. Contrast Ethereum, where validators can be slashed.
5. **Automatic re-delegation.** Add ada to the wallet and it counts from the next snapshot.

The trick behind all five: the stake credential is separate from the payment credential. Remember the two halves of a Cardano address from Unit 4. Delegating assigns staking rights; it never moves funds.

![Non-custodial delegation: ada never leaves your wallet, no lock-up, no minimum beyond a refundable 2-ada deposit, no slashing, automatic re-delegation; one address with payment and stake halves](Assets/unit_10.7.png)

Push that one step further and you get **cold staking**: because the two credentials are independent, a wallet whose spending key lives on a hardware device — or in a vault, never touching an online machine — can still delegate and earn. Custody and participation, fully decoupled.

![Custody and participation decoupled: a vault with the spending key offline still delegates to a pool and earns](Assets/unit_10.8.png)

### The "Poison Piggy" Stress Test

Theory is comfortable. Here is the protocol having its worst day in years, and passing.

November 20–21, 2025: a malformed delegation certificate, carrying a pool-id hash of 56 bytes where 28 belong, hit a dormant node bug that truncated the oversized hash instead of rejecting it. Patched and unpatched nodes disagreed about the certificate's validity, and mainnet genuinely forked: about 14 hours, 846 blocks on the losing fork, block explorers blind for part of it.

What happened next is why the story is in this course. No emergency committee overrode the chain. No rollback was decreed. A patch was already published. The bug had been sighted on a testnet first, and stake pool operators upgraded voluntarily, one by one. And because Ouroboros' security parameter fixes the rollback horizon — that **k = 2,160 blocks ≈ 12 hours** you wrote down — analysts *predicted the convergence time hours in advance*. Probabilistic finality played out as a live event with a forecast attached.

![Poison Piggy stress test, 20-21 November 2025: a pool-id hash bug (56 bytes not 28) forked mainnet; losing fork about 14 hours and 846 blocks, no rescue committee or rollback decreed, patch out](Assets/unit_10.9.png)

The honest chain outgrew the fork, nodes switched over organically, only ~3.3% of the losing fork's transactions failed to land on the winning chain, and no slashing punished the innocent delegators who happened to be on the wrong side.

The bug was real, the fork was real. π Lanningham, who documented it ([https://www.314pool.com/post/cardano-post-mortem-2](https://www.314pool.com/post/cardano-post-mortem-2)) wrote that "every chain is likely one bad transaction away from a similar disruption." What distinguishes Cardano is not immunity. It is that when the bad day came, the system behaved exactly as the mathematics said it would: measured, predictable, self-healing.

![Poison Piggy outcome: honest chain won, convergence predicted hours ahead within k = 2,160 (12 h), 3.3% of losing-fork txs did not land, no slashing for the innocent; measured, predictable, self-healing](Assets/unit_10.10.png)

## Shelley - Join The SPOs

### Demo: Delegate, and Verify the Differentiators Live

Time to join the system we just described. With the agent and `build-transaction` driving, we do two things in one transaction: register our stake key (the refundable 2-ada deposit you just met) and delegate to a preprod stake pool.

One detail to savour before we submit: the delegation certificate we are about to send is *the same certificate type that* Poison Piggy malformed. Ours is well-formed and it passes phase-1 validation cleanly, the court clerk waving through a proper filing.

Then we verify the myth is dead:

* **The ada never left.** The wallet balance is unchanged (minus the fee and the refundable deposit). The explorer shows the delegation — a certificate, not a transfer.
* **No lock-up.** We immediately spend some ada from the same wallet, mid-delegation. It just works.
* **Nothing slashable.** There is no staking contract holding our funds, nothing on-chain can confiscate the principal. The worst case is a quiet epoch with no rewards.

![Delegation demo: one transaction holding stake key registration (2-ada deposit) and a delegation certificate to a preprod pool, accepted as well-formed; ada never left, no lock-up, nothing slashable](Assets/unit_10.11.png)

Note rewards are not next-day. Delegation is snapshotted at an epoch boundary, becomes active two epochs later, and the first rewards land after roughly 3–4 epochs in total, about 15–20 days on mainnet.

![Reward timeline across epochs 1 to 6: snapshot in epoch 1, active in epoch 3, first rewards in epoch 5; rewards are not next-day, about 15-20 days on mainnet](Assets/unit_10.12.png)

**STEP-BY-STEP RUNBOOK** *(prerequisite: Unit 8 setup)*

*Before you start: funded wallet; a pool id you've chosen. Produces: stake registration + delegation certificates and stamp 2 of 7. Budget: 2 tADA refundable deposit + fees, plus 2 tADA + fee for the stamp. Time: ~15 min*

1. Choose a pool: browse [https://preprod.cardanoscan.io/pools](https://preprod.cardanoscan.io/pools), pick any active pool (small ones are the spirit of the exercise), copy its pool id (`pool1…`).
2. Register + delegate in one transaction, prompt:

"In a single transaction: register my stake key (2 tADArefundable deposit) and delegate my wallet's stake to pool1flvudhwluljclpq4p4wwd9nmz7nluusgt4qt4cs69qf9597nlx7. Print the predicted fee, submit, and print the tx id."

3. Verify the certificate: the tx page on the explorer shows two certificates (stake registration + delegation); the wallet's address page now shows the delegation.
4. Prove no lock-up, prompt: *"Send 5 test ada to my own address right now, while delegated."*
5. Prove the balance: *"Print the balance and confirm the only differences from before are the 2-ada deposit and the two fees."*
6. The Shelley stamp, prompt:

"Build my Shelley stamp: 2 tADA to my own address, metadata label 674 with msg ["SHELLEY STAMP", "pool:JAVA5", "proof:8d92c54cdc66731e0531f13f6a702d69f72699aaebbc2fd190b70ba6c032acaf"]. Submit, print the tx id, append 'SHELLEY: <tx id>#0' to trails.md.”

7. Verify the stamp's metadata on the explorer; confirm trails.md now has two stamp entries.

### The Shelley Stamp

Stamp two of seven: a transaction to yourself, message under label 674, recording the pool you joined and your delegation transaction's id. The stamp notarizes the proof of what you just did — and the point of the exercise stands: staking changed nothing about how your money works.

### Your Turn: The Shelley Challenge

1. Register your stake key and delegate your preprod wallet to any pool (pick one on the explorer, you already know small pools are the preference)
2. Find your delegation certificate on the explorer
3. Spend some test *ada while delegated*, confirm nothing is locked
4. Create your **Shelley stamp**: a transaction to yourself, label-674 message naming your pool and delegation tx id. Keep it unspent
5. Check the stamp's tx id is recorded in trails.md — you can now delegate stake on Cardano.

Under an hour, faucet funds only, and the 2-ada deposit comes back if you ever deregister.

![Shelley stamp: metadata 674 msg with SHELLEY STAMP, pool ticker and delegation tx id; flow delegate, certificate, spend while delegated, stamp, trails.md; under an hour on faucet funds](Assets/unit_10.13.png)

**Key takeaway:** *Ouroboros is proof-of-stake with a peer-reviewed proof, stress-tested on mainnet in 2025 and it converged as predicted. Staking is non-custodial: no lock-up, no slashing, your ada never moves.*

![Shelley takeaways: peer-reviewed proof, converged as predicted, non-custodial staking, no lock-up and no slashing](Assets/unit_10.14.png)
