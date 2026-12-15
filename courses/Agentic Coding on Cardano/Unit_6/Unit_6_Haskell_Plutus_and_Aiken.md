# Haskell, Plutus and Aiken

## Learning Objectives

By the end of this unit, you should be able to:

* Realise that Haskell is not the only smart contract programming language on Cardano
* Understand the Plutus Framework
* Appreciate that Aiken compiles to Plutus Core
* Understand Aiken’s origins and differentiators

## Plutus

We can’t talk about Aiken until we explain its relationship with Plutus. As we mentioned, Plutus was the primary programming language for writing smart contracts on Cardano in the early years. When we say Plutus, we really mean Haskell code running on Plutus Platform.

Haskell was the obvious candidate as much of the rest of Cardano’s infrastructure, libraries and tooling are also written in Haskell. It is a functional programming language with strong static typing, high expressiveness, mathematical rigor. It also supports the kind of formal verification often used when developing mission-critical applications where failure is not an option.

When people mention Plutus, they could be referring to any of the following three components:

* **PlutusTx** is a plugin for compiling Haskell to Plutus Core. Note that PlutusTx was subsequently renamed Plinth.
* The **Plutus Application Framework** is a suite of tools for writing smart contracts in Haskell.
* **Untyped Plutus Core (UPLC)** is the machine code for the Cardano ledger, the lowest level representation of a smart contract that runs on-chain.

![Plutus platform made of PlutusTx (Plinth), Plutus core and the Plutus app framework](Assets/unit_6.1.png)

There is more nuance to consider, however, when using Haskell in a blockchain setting. Haskell first appeared in 1990 and wasn’t built specifically for blockchains. In short, the Haskell code running on Cardano through the Plutus virtual machine is a small subset of the mainstream, Turing-complete, Haskell that has been around for decades. The wider ecosystem of reusable packages and code libraries familiar to Haskell developers are not available. The PlutusTx compiler will alert you if you try to use anything that is not supported.

Many developers report a steep learning curve with Plutus and a tedious set up experience with outdated tooling. For example, because it is an embedded Domain Specific Language, it requires you to recompile all libraries each time you test a new version of your smart contract. As space is at a premium on the blockchain, Haskell, along with most mainstream languages, struggles as it is not tailored to the unique execution model imposed by the ledger.

## Plutus Core

UPLC, or Untyped Plutus Core, may be referred to as Plutus Core, or just Plutus. You will also hear of Plutus scripts, or Plutus validators, and they all refer to the same thing: UPLC programs that are run on-chain by all node-validating transactions. It can get confusing, however, as you will also hear of PlutusTx, now called Plinth, also referred to as Plutus scripts. Forewarned is forearmed!

Every Cardano node has a built-in Plutus virtual machine, also written in Haskell, which provides basic instructions and operations that smart contracts need to execute securely. The machine code for this Plutus virtual machine is Plutus Core. So what exactly is Plutus Core at a basic level?

![Plutus Virtual Machine: developers write off-chain script and spending transactions with datum, redeemer and context, which the Cardano node's on-chain PVM executes](Assets/unit_6.2.png)

Plutus Core is a Turing-complete, low-level language for smart contracts. It uses a polymorphic lambda calculus that allows functions to be written with generic type arguments. This flexibility, combined with its foundation in a well-researched computational model dating back to the 1930s, makes it a stable, powerful tool for building reliable and secure smart contracts. It also enables the creation of straightforward, formally verified tools for evaluating its code.

![Plutus Core: PlutusTx (Plinth), Aiken and others compile to Plutus Core, an assembly language, in the scripting layer atop settlement, consensus and networking](Assets/unit_6.3.png)

## Memory and Steps

A feature we touched on earlier was the Plutus VM’s execution model. Every task the VM completes requires some amount of resources, which come at a cost. The VM measures this by the number of steps the virtual machine requires, as well as the amount of memory it needs.

The Plutus VM cost model maps all the possible operations the virtual machine is capable of with their associated cost. This is important because it is possible to predict precisely the execution cost for a Plutus script.

You should recognise a repeated theme throughout this course that resurfaces here again: the Plutus virtual machine inherits deterministic properties from the eUTxO model. Running the same scripts twice will return the same result, with identical number of executions steps and memory. Tweaking these scripts to complete more complex tasks will increase these costs proportionally, and you can compare the stats anytime by running a simple command such as aiken check. For dedicated performance measurement, Aiken also provides aiken bench (added in v1.1.11), which reports human-readable execution units and, since v1.1.22, a projected maximum input size via linear regression.

Ethereum’s non-deterministic gas model can give its users nasty surprises with large fees. By contrast, a script on Cardano requires that the resource budget, along with the fee required to cover it, is included with a transaction. The deterministic nature of eUTxO allows you to know both of these locally when constructing the transaction. The success of a script’s execution is binary, either True or False. The interpreter tracks resources for all script operations. If a transaction uses more resources than budgeted, the interpreter stops execution and returns False.

![Ethereum global state of account balances for user and contract accounts, with a sequencer ordering blocks N to N+4](Assets/unit_6.4.png)

The Plutus Core (UPLC) version follows a standard notation scheme, with two UPLC language versions to date: 1.0.0 and the latest 1.1.0 (which adds sums-of-products / the Case and Constr terms, per CIP-85). Note this UPLC language version is distinct from the ledger language versions PlutusV1/V2/V3 discussed next.

## Ledger Eras

Another consideration which impacts your validator is the **Ledger Era**. Think of it as a period in time that adds new functionality to the Cardano ledger. In the past we’ve had the Alonzo era, following the Alonzo hard fork, that introduced smart contracts to Cardano for the first time. This was Plutus V1.

![Plutus V1: the Alonzo era and Alonzo hard fork brought smart contracts to Cardano](Assets/unit_6.5.png)

![Plutus V2: the Babbage era and Vasil hard fork added reference inputs, reference scripts and inline datums](Assets/unit_6.6.png)

![Plutus V3: the Conway era and Chang hard fork in September 2024 added governance actions, voting and exotic cryptographic primitives](Assets/unit_6.7.png)

Then there was the Babbage era, which followed the Vasil hard fork, where Plutus V2 added new capabilities, like reference inputs, reference scripts and inline datums. We are now in the Conway era, which began with the Chang hard fork in September 2024 and was further advanced by the Plomin hard fork (January 2025, ending the governance bootstrap) and the PV11 "Van Rossem" hard fork (enacted 18 June 2026). The next planned era is Dijkstra (Plutus V4).

Where are all these different names coming from? Cardano’s development phases: Byron, Shelley, Goguen, Basho, and Voltaire are named after poets, with the exception of Goguen, a computer scientist. Ledger eras are named after mathematicians and computer scientists in alphabetical order. It has become a tradition to name hard forks after people who made significant contributions to Cardano but who are sadly no longer with us: Vasil Dabov, Michael Chang, Matthew Plomin and Max van Rossem. You can delve more into the naming schemes in the documentation. One engineering fact makes this whole parade of named eras possible: the hard fork combinator. On most chains a hard fork is a cliff edge — a network split, two histories, downtime. Cardano's node treats eras as composable modules, so the chain steps from one era into the next without stopping, without splitting, and without discarding its past: every transaction since 2017 remains valid under the rules of the era that produced it. It is why the upgrades this course keeps citing — Vasil, Chang, Plomin, Van Rossem — arrived as calendar events rather than emergencies, and it quietly underwrites the uptime record from Unit 5. Keep those five era names — Byron, Shelley, Goguen, Basho, Voltaire — in mind. Units 9 to 15 of this course walk through them one by one, and in each you will build and submit a real transaction from that era of Cardano's story.

## Ledger Language Version

So when you see Plutus V1, Plutus V2, Plutus V3 or just the abbreviations v3, etc., it refers to the **Ledger Language Version**. The ledger attaches the Ledger Language Version to validators in a transaction. If you have already inspected some code, you’ll see these as tags in the ‘toml’ file in the project’s root directory. More about this later.

![Aiken project configuration file icanaiken.toml with name, version, compiler v1.1.3, Plutus v3, repository and stdlib dependency, with the Plutus v3 line highlighted](Assets/unit_6.8.png)

This Ledger Language version only matters when you code up a validator, put it in a transaction and send it to the ledger. The ledger will provide different arguments and builtin functions to the validator, depending on the ledger language version.

![Plutus validation: current local state and mempool transactions are checked by validators, also known as smart contracts, before a new block n+3 is appended](Assets/unit_6.9.png)

![Plutus validation: validators check the new block against the current local state, and the new block is validated and becomes block n+3](Assets/unit_6.10.png)

So for example, the governance features and cryptographic primitives required for ZK Rollups are only available with v3. Historically the latest ledger language version offered more builtin functions than earlier ones. As of the PV11 "Van Rossem" hard fork (June 2026) this changed: all builtins are now available across all ledger languages (V1/V2/V3), so the old "newest-version-only" rule for builtins no longer applies.

When a new ledger language version is introduced with a new ledger era, the earlier versions remain in service, unchanged, as many validators previously written depend on older versions to continue working. So in conclusion, don’t think of Plutus V1, V2 and V3 as distinct programming languages. Instead just remember the ledger offers your validators different arguments depending on the version.

It’s like your workshop is stocked with different tools and materials depending on the version you have tagged. As you can’t tighten a bolt with a paintbrush, choose wisely.

## ScriptContext

Each Plutus Core script also receives an argument called script context. This *ScriptContext* contains the transaction the script is validating, as well as its inputs, outputs, transaction fees, signatures, etc. The script context also has a script “purpose” field, which we mentioned earlier. As the name suggests, the purpose describes exactly what the script is supposed to validate.

![Script context: the validator checks the transaction, local state, signature and context, returning a thumbs up or thumbs down](Assets/unit_6.11.png)

A new era usually adds new fields but may also change existing fields. It’s not accurate, therefore, to say V3 is a superset of V2,. The script contexts for Plutus V1, V2 and V3 have different fields with different Haskell types.

For this course, we’re just going to focus on the latest version, Plutus V3, which is the current mainnet ledger language. It brought governance and voting functionality but also enhanced Plutus Core's cryptographic capabilities and enabled new possibilities. In V3, a validator's ScriptContext carries the transaction, the redeemer, and a ScriptInfo describing one of six purposes — spend, mint, withdraw, publish, vote, propose — which Aiken surfaces as named multi-handler validators. These new possibilities include the following:

* [**CIP-1694**](https://cips.cardano.org/cip/CIP-1694#goal) governance-related and voting features
* Interoperability between blockchains
* Support for porting Ethereum smart contracts to Cardano
* Sidechain bridges
* A “Sum of products” which brings support for direct encoding of data types, meaning smaller, more efficient, scripts

For more details on these new cryptographic primitives, see [CIP-58](https://cips.cardano.org/cip/CIP-0058) and [CIP-85](https://cips.cardano.org/cip/CIP-0085). Note that further builtins have arrived in stages: integer↔bytestring conversions (CIP-121) and BLS12-381 pairings (CIP-381) came with Plutus V3 at Chang (2024); bitwise operations (CIP-122/123) and RIPEMD-160 (CIP-127) followed with Plomin/PV10 (2025).

![Plutus V3 brings CIP-1694 governance and voting, Ethereum smart contract port support, interoperability with blockchains, sidechain bridges and sum-of-products](Assets/unit_6.12.png)

As we’ll see next, it is the UPLC component that is key to understanding how Aiken functions. It provides determinism and strong security assurances. Developers like predictable, reproducible settings, and Aiken builds on these foundations with a friendly developer experience and short iteration times. It's a joy, in this regard, as many developers have testified. We will focus on Aiken for the rest of this course.

![Untyped Plutus Core program for the Aiken function returning 42, binary encoded and executed by the Plutus interpreter and ledger in the node](Assets/unit_6.13.png)

## Aiken

Developers with a preference for imperative programming languages will be relieved to know Plutus Core, or UPLC, is an easy compilation target for most functional programming languages. The standard features of such languages like immutable data structures and higher-order functions are a good match for Cardano's eUTxO ledger model, where UTxOs are immutable.

![An Aiken program compiles to untyped Plutus Core, which is binary encoded and passed from the node's ledger to the Plutus interpreter](Assets/unit_6.14.png)

As mentioned, Haskell code running on the Plutus Platform compiles to UPLC, and each Cardano node includes a UPLC evaluator, which is a CEK machine. The compiler is the crucial component here as it allows developers to use their preferred high level language, which also translates, or compiles, to the same UPLC machine language understood by the Cardano ledger.

![Programs in Haskell, Aiken, Helios, OpShin or Plu-ts go through a compiler to Plutus core, then a transaction is checked as valid for a block or sent to trash](Assets/unit_6.15.png)

Aiken has its own compiler tailored for writing validators on Cardano, so it feeds back relevant and informative error messaging and diagnostics. Aiken’s Language Server Protocol (LSP) integrates with popular editors like [VSCode](https://github.com/aiken-lang/vscode-aiken), [Zed](https://github.com/aiken-lang/zed-aiken) and [Neovim](https://github.com/aiken-lang/editor-integration-nvim) and enables auto-formatting, code completion and syntax highlighting. Naturally, readability and auditing are easier as a result.

There is now a choice of high-level languages that compile to UPLC, none of which depend on Haskell. To date, Aiken has gained the most developer adoption and is the preferred choice for writing smart contracts, or validators, on Cardano. The roadmap includes PlutusV4 support, an in-browser (WASM) compiler, and ZK/L2 builtins.

Named after the mathematician Howard Aiken, it is a functional domain-specific language, DSL, written in Rust and released under an open source licence. Unlike Haskell, it is built specifically with the Cardano blockchain in mind. It boasts a smooth developer experience and comes with state-of-the-art tooling, taking inspiration from modern programming languages like *Rust*, *Elm* and *Gleam*.

![Aiken on Cardano offers a smooth developer experience and state-of-the-art tooling, inspired by Rust, Elm and Gleam](Assets/unit_6.16.png)

With an open source ethos from the beginning, Aiken began with conversations between developers Kasey White and Lucas Rosa. It quickly attracted many other dedicated [contributors](https://github.com/aiken-lang/aiken/graphs/contributors), as well as support from [TxPipe](https://txpipe.io/), who have hosted the busy discord server since. The Cardano Foundation was also quick to see Aiken’s potential and has supported the project with engineering resources.

Aiken is hosted by PRAGMA, a member-based, not-for-profit open-source association for blockchain software projects. It was initiated by TxPipe, nurtured by the Cardano Foundation, and is now stewarded by PRAGMA under an Apache-2.0 licence; core maintainers include KtorZ and Riley Kilgore.

Aiken describes itself as “The modern smart contract platform for Cardano,” but what does this mean? While Haskell has been around since the 1990s, and Plutus since 2018, Aiken reached its v1.0.0 (alpha) milestone in 2023 and its general-availability release in September 2024, and was widely adopted by projects even before then. It has since reached a stable release series; as of September 2026 the current stable is Aiken v1.1.24 (with standard library v4). It is a brand new language with its own C-family syntax, but it's still a functional programming language with static typing, type inference, and without any unintended side effects. Its compiler is written in Rust, and everything was designed in such a way that you can reuse the Rust libraries for other low-level tasks.

Aiken has a fully working version of this [virtual machine](https://github.com/aiken-lang/aiken/blob/main/crates/uplc/src/machine.rs#L63) we spoke of earlier, except it’s written in Rust. Note that Aiken compiles validators straight to UPLC — it does not go through Haskell/Plutus — and ships its own Rust UPLC evaluator for testing and benchmarking. Again, there is room for confusion, as you will see the Plutus virtual machine mentioned mostly in documentation. Think of it as there being two implementations, two different virtual machines, with each acting as a UPLC interpreter in practice.

![Aiken architecture: users submit off-chain script and spending transactions with datum, redeemer and context, run on-chain by the Cardano node's virtual machine](Assets/unit_6.17.png)

Matthias Benkort describes it in the following way: *“We call it a VM because technically it defines a bounded context with its own memory and set of available primitive operations. It's completely isolated from the rest of the runtime that executes it and cannot make, for example, arbitrary disk or network operations.”*

Aiken is a lean language which aims to free itself from unnecessary features and instead provide a comprehensive, opinionated solution with minimal configuration needed. Everything works out-of-the-box and with language-wide standards enforced by the compiler. Developers have remarked how Aiken is easy to learn and getting started takes just a few minutes. Aiken adopts a keep-it-simple approach. Compared to other languages, Aiken scripts, by design, do not support as many features as general purpose Turing-complete languages. Aiken is not a high-level general-purpose language. It is compact, designed meticulously to produce small, efficient scripts for on-chain Cardano smart contracts that integrate with most languages off-chain.

![Aiken is a lean language that frees itself from unnecessary features, with minimal configuration and compiler-enforced standards that work out-of-the-box](Assets/unit_6.18.png)

![Aiken is not a high-level general-purpose language but a compact, carefully designed one that produces small, efficient on-chain Cardano scripts](Assets/unit_6.19.png)

Aiken has garnered praise from developers for its Rust-like syntax that retains the strengths of Haskell, as a functional language in its own right. Many projects have reported substantial performance gains with faster and more efficient smart contracts. Aiken’s thoughtful design supports blueprint stub generation, which are effectively templates for different programming languages, and this facilitates an effortless integration between Aiken and off-chain components.

While Aiken’s focus is enabling lean on-chain validators, it also facilitates off-chain interoperability. It promotes compatibility with DApp’s off-chain components and third party tooling. This philosophy allows you to move most of a DApp's architecture off-chain.

![Typical Cardano dApp architecture: about 70% off-chain components such as state manager, tx builder, indexer and tx submit, with on-chain validators](Assets/unit_6.20.png)

A contract blueprint enables communication between on-chain code and off-chain code written in different languages. [CIP-57](https://cips.cardano.org/cip/CIP-0057) outlines the full specification of a contract blueprint — and in the next unit you will watch `aiken build` generate one (plutus.json) for your own project.

Many developers had not found the Plutus platform a seamless match for using other languages off-chain. Despite issues with configuration and troubleshooting, many projects persisted with their favourite languages off-chain. For these teams who wish to work with their preferred tools and languages for off-chain code, Aiken’s blueprint stubs make life much easier. For example, the Java Cardano Client Lib supports [Java class generation](https://x.com/satran004/status/1813604307360760143) by Aiken blueprint annotations. According to the [State of the Cardano Developer Ecosystem 2024 survey](https://cardano-foundation.github.io/state-of-the-developer-ecosystem/2024/#what-language-s-do-you-use-or-plan-to-use-for-writing-off-chain-code), Typescript, Javascript and Rust are the preferred languages for off-chain code.

## Questions

1\. What is the lowest level representation of a smart contract on Cardano?\
A) Haskell\
**B) Untyped Plutus Core (UPLC)**\
C) PlutusTx\
D) The Plutus Application Framework

2\. What does UPLC stand for?\
A) Universal Programming Language for Cardano\
B) Unified Plutus Ledger Compiler\
**C) Untyped Plutus Core**\
D) User-defined Plutus Contract Language

3\. What are the two metrics used by the Plutus Virtual Machine to measure the cost of executing a script?\
A) Time and Space\
B) CPU cycles and Memory usage\
**C) Memory and Steps**\
D) Gas and Fees

4\. How does the Plutus Virtual Machine ensure predictable execution costs for smart contracts?\
A) By using a non-deterministic gas model\
B) By dynamically adjusting resource allocation\
**C) By having a cost model that maps all operations to their associated costs**\
D) By limiting the complexity of scripts that can be executed

5\. What happens if a transaction on Cardano exceeds its allocated resource budget?\
A) The transaction is delayed until more resources become available\
B) The transaction is partially executed\
C) The transaction fee is increased\
**D) Script execution is terminated and False is returned**

6\. What is a Ledger Era on Cardano?\
A) A specific version of the Plutus compiler\
B) A type of smart contract\
**C) A period in time where new functionality is added to the Cardano ledger**\
D) A method for measuring transaction fees

7\. Which Ledger Era introduced governance mechanisms, such as voting, to Cardano?\
A) Babbage\
B) Byron\
**C) Conway**\
D) Alonzo

8\. What is the purpose of the ScriptContext in Plutus scripts?\
A) To define the programming language used in the script\
B) To set the resource limits for the script\
**C) To provide the script with information about the transaction it is validating**\
D) To specify the version of the Plutus virtual machine

9\. Which of the following is NOT a new capability introduced by Plutus V3?\
A) Governance actions\
**B) Increased transaction throughput**\
C) New cryptographic primitives\
D) Voting functionality

10\. Which programming language is Aiken written in?\
A) Haskell\
B) Gleam\
**C) Rust**\
D) Go

11\. What is one of the key advantages of Aiken over Plutus?\
A) Aiken supports a wider range of programming paradigms\
**B) Aiken provides a more user-friendly developer experience**\
C) Aiken is compatible with Ethereum smart contracts\
D) Aiken has an older, more mature ecosystem

12\. What is the primary purpose of Aiken blueprints?\
A) To define the user interface of a decentralized application\
B) To specify the security properties of a smart contract\
**C) To facilitate interoperability between on-chain and off-chain code**\
D) To generate test cases for smart contracts

13\. According to the "State of the Cardano Developer Ecosystem 2024" survey, which are the preferred languages for off-chain code?\
A) C++ and Java\
B) Python and Go\
**C) Typescript, Javascript and Rust**\
D) Solidity and Vyper

14\. How does Aiken contribute to improved readability and auditing of smart contracts?\
A) By using a more verbose syntax\
B) By enforcing strict coding standards\
**C) By integrating with popular code editors and providing features like auto-formatting and syntax highlighting**\
D) By generating detailed documentation automatically

15\. What is Aiken?\
A) An extension of the Haskell programming language\
B) A virtual machine for executing Helios\
**C) “The modern smart contract platform for Cardano”**\
D) A new type of cryptocurrency
