# Conclusion

## Learning Objectives

By the end of this unit, you should be able to:

* Recap the theory-to-practice arc of the course;
* Know where your course record can take you (the funding ladder)
* Find the maintained references — Aiken docs, Developer Portal, cardano-dev-skills and additional resources to continue with.

## Recap And Next Steps

### Recap

Phew! ...so that's it. We covered a lot, tracking the evolution of account models and smart contracts on Bitcoin and Ethereum, and building a rigorous picture of why Cardano's eUTxO design is different: deterministic execution, transaction chaining, parallelism, security rooted in Ouroboros — and whole attack classes that simply don't exist here by design.

![Recap: account models and UTxO from Bitcoin and Ethereum, and smart contracts, leading to Cardano's eUTxO design](Assets/unit_16.1.png)

![Recap of Cardano design strengths: deterministic execution, transaction chaining, parallelism, security rooted in Ouroboros, and whole attack classes that don't exist, by design](Assets/unit_16.2.png)

Then we changed gears to how developers actually build in 2026, specifying intent to an agent, auditing the Aiken it generates with `cardano-dev-skills` and the Cardano Developer Portal at hand, and proving every result on-chain. If you completed the exercises, you don't have to take our word for any of it: you predicted a fee and watched it hold, you chained unconfirmed transactions, you ran payments in parallel, you audited an agent's validator yourself — and your own transaction ids are the receipts, with your course credential living on-chain.

![Recap of the agentic workflow: specify intent to an agent, audit the Aiken it generates, prove every result on-chain, supported by cardano-dev-skills and the Cardano Developer Portal](Assets/unit_16.3.png)

![Recap checklist: you predicted a fee and watched it hold, chained unconfirmed transactions, ran payments in parallel, audited an agent's validator, earning a credential on-chain](Assets/unit_16.4.png)

That said, we've only given you a taste. There are deeper Aiken concepts (backpassing, upcasting and downcasting) and advanced design patterns to study — and that depth deliberately lives in the maintained references this course taught you to lean on: the Aiken documentation, the Cardano Developer Portal, and the `cardano-dev-skills` toolkit.

![Recap of Aiken type conversion concepts: backpassing, upcasting from child to parent, and downcasting from parent to child](Assets/unit_16.5.png)

![Where the depth lives: the Aiken documentation, the Cardano Developer Portal and the cardano-dev-skills toolkit](Assets/unit_16.6.png)

The chain keeps moving too: on-chain governance (CIP-1694 / Conway era) is live, with the Constitutional Committee community-elected since September 2025 and protocol version 11 ("Van Rossem") enacted on 18 June 2026; ZK/BLS12-381 pairing builtins are now available across all Plutus ledger languages; and the IBC bridge mentioned in Unit 12 is, in production, Cardano's connection to the Cosmos ecosystem of chains.

![The chain keeps moving: CIP-1694 governance live, community-elected Constitutional Committee (Sept 2025), protocol version 11 Van Rossem enacted 18 June 2026, ZK and BLS12-381 builtins, IBC bridge to Cosmos](Assets/unit_16.7.png)

Everything you used — node, ledger rules, compiler, standard library — is open source and patent-free, yours to build on without asking permission. Hopefully, we have whetted your appetite.

![Open source and patent-free: the node, ledger rules, compiler and standard library are yours to build on without asking permission](Assets/unit_16.8.png)

### Next steps

For next steps, you should work through the “Getting Started” [checklist](https://aiken-lang.org/fundamentals/getting-started) from the Aiken documentation. We noted earlier that most of your dApp will reside off-chain. [Mesh](https://meshjs.dev/) SDK and [Evolution SDK](https://github.com/IntersectMBO/evolution-sdk) (formerly Lucid Evolution) are two of the more popular frameworks for creating Cardano transactions and off-chain code; the current off-chain stack also includes PyCardano and cardano-client-lib (note: cardano-transaction-lib / CTL is now deprecated).

You can find more at the [Cardano Developer Portal](https://developers.cardano.org/).

![Off-chain frameworks: Mesh SDK, Evolution SDK (formerly Lucid Evolution), PyCardano and cardano-client-lib, with cardano-transaction-lib flagged as now deprecated](Assets/unit_16.9.png)

There are plenty of hands-on courses that should form part of your study list:

* Aiken documentation: aiken-lang.org
* cardano.org/ai — the Cardano × AI hub: agent tooling (including the cardano-dev-skills setup you used all course), the x402 payment standard, and the wider Cardano agent economy.
* [The Evolution of Aiken - From Alpha to General Availability](https://t.co/udFHoS3Vyw) - blog by KtorZ
* Rhys from STOIC Pool produced a [video series](https://www.youtube.com/watch?v=N-JmswJuQRU&list=PLCuyQuWCJVQ1Zz9ySRMH_J6EymxhnZ0Hu) about Aiken on the Cardano Community channel.
* IOG Plutus Pioneer Program v4 contracts have been [translated to Aiken](https://github.com/input-output-hk/plutus-pioneer-program/tree/aiken-fourth-iteration) (note: PlutusTx is now branded "Plinth"). Aiken is currently stewarded by PRAGMA (initiated by TxPipe, nurtured by the Cardano Foundation); the stable release is Aiken v1.1.24 with stdlib v4.
* For more technical people, an understanding of UPLC will make life easier for you. The complete syntax for Untyped Plutus Core comes from the original [Formal Specification of the Plutus Core Language](https://aiken-lang.org/resources/plutus-core-specification.pdf).
* In terms of troubleshooting tools, the Aiken interpreter helps as best it can, for example, by raising errors when encountering a type mismatch. There are also a growing number of tools provided by the ecosystem, one of which is [Gastronomy](https://sundae.fi/products/gastronomy), which makes the link between your Aiken program and its final UPLC form. So when you look at some UPLC node, you can actually tell which part of your Aiken program it corresponds to, and walk step-by-step through the execution.
* [Awesome Aiken](https://github.com/aiken-lang/awesome-aiken) lists libraries, DApps, Projects and Tutorials of note from the ecosystem.
* You can also bookmark a [GitHub search](https://github.com/search?q=aiken&type=repositories&s=updated&o=desc) for any projects using Aiken to see the latest content.
* Keep an eye on what’s been released in the [ChangeLog](https://github.com/aiken-lang/aiken/blob/main/CHANGELOG.md#changelog) and track what’s coming in the [Project Tracker](https://github.com/orgs/aiken-lang/projects/2/views/1).
* [Rosetta Smart Contracts](https://github.com/blockchain-unica/rosetta-smart-contracts) -  A chrestomathy of smart contracts, including implementations of use cases in different smart contract languages. Details on the comparison between different smart contract languages are available in the research paper [Smart Contract Languages: a comparative analysis](https://arxiv.org/abs/2404.04129)
* For support, you can talk directly to the Aiken team on their [Discord](https://discord.com/invite/JnWjkrErJr).
* [elm-cardano](https://github.com/mpizenberg/elm-cardano) is an Elm offchain package for Cardano. This project aims to be the friendliest and most productive way of handling an offchain Cardano frontend. It should be a perfect match to [Aiken](https://aiken-lang.org/) for on-chain code.

### Where Your Record Takes You

Your course record is more than a badge. It is an independently verifiable trail showing that you specified, audited and executed real Cardano transactions — and the next section shows you where to submit it. Use it: Project Catalyst funds new builders' proposals; the Cardano Foundation's Accelerator Program (CAP) takes early-stage teams; the Builder DAO funds projects with on-chain traction. Your exercise portfolio — specs, audit notes (notarized via UVerify), and transaction ids — is exactly the kind of evidence those programs want to see.

![Your next step, the CBCP exam: practice exam, register with Pearson VUE, become Cardano Blockchain Certified Professional, then receive a Credly badge](Assets/unit_16.10.png)

Your first transaction in this course sent two test ada to yourself. Your last one gathered every stamp you left along the way into a single portfolio. Everything in between is on a public ledger, and no one can take it down. We hope to see you again soon on a future Cardano Academy course.

### Submit Your Record

Everything you have done lives on preprod, where it cost nothing and where mistakes were free. What you take away is trails.md: the address you worked from, and beneath it the transaction id of every piece of work you did, in order. Anyone can take that address, open an explorer, and find the same transactions in the same sequence.

Here is how to submit it.

1. Tidy it. If you skipped the last prompt of Unit 15, run it now: one line per transaction, in the order you made them, the gathering transaction last.
2. Submit it. Go to the Cardano Academy Practicum, open Agentic Coding on Cardano, and submit trails.md as your final assignment.
3. Reviewed. Your record is checked against the chain, and your course credential is issued to you.

Where it takes you: Project Catalyst funds new builders' proposals, the Cardano Foundation's Accelerator Program takes early-stage teams, and the Builder DAO funds projects with on-chain traction. Your trails.md — specs, audit notes and transaction ids — is exactly the kind of evidence those programmes want to see.

*Step 2 needs the Practicum's URL and the name of the submission form once they exist; step 3 should say what the credential actually is (on-chain asset, certificate, badge) once the Practicum confirms it. Both are single-line changes.*

### Two things to settle with the Practicum

* How trails.md is submitted (file upload or pasted text) and what the submission page is called — needed for step 2 above.
* What is issued on acceptance, and whether it is reviewed by a person or checked automatically — needed for step 3. If automatic, the ground-rule "amounts are suggestions, any sensible values work" will need a stricter reading.

![Closing card: a lightbulb idea flowing to the cardano-dev-skills robot, captioned Go and create](Assets/unit_16.11.png)
