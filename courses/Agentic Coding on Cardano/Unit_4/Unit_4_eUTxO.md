# eUTxO

## Learning Objectives

By the end of this unit, you should be able to understand the following:

1. eUTxO - Extended UTxO
2. How Datums and Redeemers work with eUTxO
3. Cardano’s Transaction Validation Process
4. Native assets on Cardano

## eUTxO - Extended UTxO

Input Output Global’s research led to the development of the Extended UTxO model. This model addresses the challenge of combining expressive smart contracts with the simplicity of the UTxO model. Described in 2020 research papers, “The Extended UTxO Model,” and “Native Custom Tokens in the Extended UTxO Model,” it is a key component of Cardano's architecture and offers advantages in security and predictability. How predictable? Predictable enough that later in the course, you will compute a transaction's exact fee by hand — before the network ever sees it.

Cardano builds upon or extends the intuitive and elegant UTxO features we described earlier. In addition to inputs and outputs, it also includes elements that modify different parts of the blockchain state to enable stake delegation, governance votes and native assets.

![Cardano transaction structure: multiple TxIn inputs feed a Tx record (inputs, collateral, outputs, mint, fee, validity range, signatures, redeemers, data) that produces TxOut outputs](Assets/unit_4.1.png)

### Outputs

On Cardano, a UTxO object represents these characteristics:

* A value representing the number of assets
* An address with the conditional logic for spending (delegating) those assets. This address defines ownership of the assets.

There’s also a **datum**: an immutable piece of data linked with the UTxO and usually used to represent the state of a smart contract.

Cardano supports two types of assets: the main currency, ada, and user-defined native assets. Fungible and non-fungible tokens (NFTs) are both native assets treated as first class citizens. In other words, they have the same capabilities as ada in every sense, because the functionality is already built into the protocol. This reduces complexity for developers and opens up new uses. Cardano's native assets function based on a set of rules that govern the creation, issuance, and management of native tokens.

### Inputs

It’s a little counter intuitive, but think of an input as a reference to a previous output. Outputs are like vouchers with a unique serial number that refers to an input, or an old voucher consumed to make this new voucher.

![UTxOs in Tx 001: a past 15 ada UTxO is spent as input, producing a 10 ada output to a wallet and a 0.1 ada output, with a 4.9 ada UTxO also involved](Assets/unit_4.2.png)

A transaction is like an order ticket with instructions on which vouchers should be consumed and which new vouchers should be created in their place. It could be an order for anything. A voucher can be redeemed for goods or used to pay the bill. The voucher represents a UTxO. For example, there must be as much voucher value in as there's voucher value out.

![UTxO analogy: kitchen-order vouchers as UTxOs, where spent vouchers in a kitchen orders transaction produce new vouchers and a bill](Assets/unit_4.3.png)

An output that is not consumed, or spent yet, is called an **unspent transaction output**, or UTxO. The remaining open orders, or UTxOs, on the order board define the blockchain state.

![The kitchen wall in UTxOs: the UTxO set is compared to a wall of kitchen orders](Assets/unit_4.4.png)

An input's, or voucher’s, serial number is the **hash digest** of the transaction that emitted the output, or old voucher it refers to. It is also the position of the output, or old voucher, within that older transaction. It may have been one of many outputs from a previous transaction. These two elements, the transaction id (TxId) and index (TxIx), make each input, or voucher, unique. The outputs are removed from the available set, the UTxO set. Each UTxO can only be consumed once. Similarly, with our analogy, each voucher is torn up, or used, just once.

![Tracks and retires vouchers: a transaction ID references three (address, index, value) inputs and produces two UTxOs](Assets/unit_4.5.png)

## Cardano Addresses

A Cardano address usually has 3 parts. We say usually because the delegation credentials are optional and sometimes the payment and delegation credentials are the same.

The first part is the header which describes the address type and which network it exists on–mainnet, testnet, etc. Note: address structure follows CIP-19, which defines address types 00–07 for the modern Shelley-era addresses. Legacy Byron-era (bootstrap) addresses are a separate type and are not exposed to Plutus validators, so on-chain code never has to handle them.

![Cardano addresses: a header (type and network), payment credentials for spending and delegation credentials for certificates and rewards, each a verification key hash or script hash](Assets/unit_4.6.png)

### Payment Credentials

Every address has a **payment credential**. This determines under which conditions a UTxO residing at that address can be spent. If the payment credential is given by a **payment pub key hash**, the hash of a **payment verification key**, then each transaction that wishes to spend a UTxO at that address has to sign with the corresponding **payment signing key**. The payment credential of an address can also be the hash of a **script**, where this script is evaluated when validating a transaction trying to spend a UTxO at the address. In this case, the script effectively becomes the owner of the UTxO at the address.

![Payment credentials: the payment part of an address (verification key hash or script hash) guards the UTxO, with a script hashed into a script hash](Assets/unit_4.7.png)

Remember we said UTxOs are like vouchers. You can use them in transactions for services. And you can attach additional instructions to them, so a voucher could be an order ticket that the clerk hands to the storeroom and shouts 'order in!' The details of your order appear on your voucher. If the goods are handed over as ordered, the voucher is consumed as payment and new vouchers are created for the tip and the change back to you.

Just like you have to hand your order ticket to the clerk at the counter, on Cardano you submit your transaction to the network node for validation. It validates the transaction using the address's payment credentials, which come in one of two forms:

* a verification key hash digest;
* a script hash digest.

![Address payment credentials: four nodes each store the same blockchain, 1204 to 1206, while a timed block N of transactions is distributed to all of them](Assets/unit_4.8.png)

In the first form, the network node, or the clerk in our analogy, asks for your digital signature using the signing key that corresponds to the verification key. This mechanism, based on asymmetric cryptography, is simple and intuitive but doesn't allow any means to express additional validation logic.

![Address payment credentials: a private key yields a public key, hashed by SHA256 then RIPEMD160 into a public key hash, alongside script plus hashing algorithm equals script hash](Assets/unit_4.9.png)

This is where Cardano’s eUTxO model extends UTxO by enabling locking of UTxO with a script that describes the arbitrary validation logic that must be satisfied for the funds at that address to be spent. This is why smart contracts on Cardano are often referred to as “validators,” which guard the UTxO. Such addresses are called **script addresses**. Similarly to before, the entire script has to be provided as a witness with any transaction spending from a script address. There can be multiple scripts in a transaction and all must return True for the transaction to be valid.

![Script addresses: a block's input and the UTxO set feed a validator, also known as a smart contract, which determines the next block's output](Assets/unit_4.10.png)

![Script addresses: previous blockchain state and UTxO set versus current state and UTxO set, with a validator guarding UTxOs by their script hash](Assets/unit_4.11.png)

### Delegation Credentials

The third part of the address is the **stake credential** (historically called the delegation credential). This optional credential dictates what can be done with the **staked ada** sitting at this address. On Cardano, ada holders delegate their stake to stake pools run by stake pool operators, or SPOs. Delegating the stake associated with an output is counted by the protocol as if it belonged to the stake pool, and this increases their chance of being elected as the next block producer. To incentivise staking, the Cardano protocol distributes a share of the block-producing rewards to delegators. It’s important to note that it is the protocol itself which automatically distributes all rewards, and the stake is liquid, never locked or inaccessible.

![Delegation credentials: the same address layout with verification key hash or script hash, and ada held in a wallet in liquid staking delegated to stake pools](Assets/unit_4.12.png)

To recap, the payment credential controls how to spend UTxOs, while delegation credentials control the following:

* how to delegate stake to a stake pool by publishing a delegation certificate
* how to withdraw rewards tied to the stake credentials

Just like with payment credentials, delegation credentials can take the form of a verification key hash digest or a script hash digest. These credentials are not just theory: later you will use your own stake credential to delegate to one of the roughly 3,000 pools that keep Cardano decentralized.

## eUTxO: Datums & Redeemers

We spoke a bit about scripts, also referred to as smart contracts…. But from now on we’ll refer to them as validators, as they act like predicates, or pure functions always returning either True or False. Validators are fully deterministic, as their execution depends only on the transaction they're involved with. So we know a transaction's outcome before sending it to the network.

![Validators: a transaction and local state are fed into a validator, which returns an approve or reject (thumbs up or down) result](Assets/unit_4.13.png)

We introduced datums already as a free payload that can be attached to script execution. However, we need a few more ingredients to express some validation logic, capture state and state transition. Another new component that comes with eUTxO is the redeemer.

![Redeemers: developers build off-chain script transactions with a Plutus script, UTxO and datum, while end users supply a redeemer and context to a spending transaction run by the Plutus Virtual Machine on a Cardano node](Assets/unit_4.14.png)

The redeemer is some data that accompanies the transaction at script execution. This could represent the bill before you pay with your vouchers. The datum could be the original order, i.e. provided along with the order ticket the clerk passes to the storeroom. People often explain the redeemer as the 'key' that 'unlocks' the input, similar to how a digital signature unlocks output at a PubKey address. The spender of a transaction usually submits the redeemer as a script input. In courtroom terms: the datum is the case file already lodged with the court, and the redeemer is the argument your off-chain lawyer files when asking the on-chain judge to release the funds.

![Redeemers: a private key gives a public key, hashed by SHA256 and RIPEMD160 to a public key hash, with the redeemer as a digital signature](Assets/unit_4.15.png)

In programming speak, datums are equivalent to local state, while redeemers act as user inputs provided in the transaction itself. Take care with the word "parameter" here: in Cardano it has a specific and different meaning — a parameterized validator is one with values baked in at compile time, producing a distinct script hash.

![Datums vs redeemers: in f(x) = x * a + b = true | false, the script is the formula, the redeemer is x and the datum is the stored a and b values](Assets/unit_4.16.png)

To recap, when a script is run for validation, it optionally receives a datum, redeemer and also a **context** as arguments. The context consists of the transaction being validated along with all the transaction inputs and outputs.

In current Aiken, that "context" is the ScriptContext, which has three fields: `ScriptContext { transaction, redeemer, info: ScriptInfo }. transaction` is the full transaction being validated (inputs, outputs, mint, certificates, etc.), and `info` (the `ScriptInfo`) tells the validator which purpose it is running for — spend, mint, withdraw, publish, vote or propose. The datum is ``Option`` and is only surfaced for the ``spend`` purpose.

In addition to the hashed public keys we had before at an address, the eUTxO model enables addresses to contain hashed scripts, written in a programming language (such as Aiken) that compiles to Untyped Plutus Core (UPLC) — the low-level Plutus Core language the on-chain ledger executes.

![Spending flow: a redeemer and transaction context (validation inputs and outputs) run against the script's conditions to spend an eUTxO with its datum, returning true or false](Assets/unit_4.17.png)

## Handlers

So we have extended the UTxO model to enable arbitrary transactional logic to place conditions on who can consume a UTxO. But we never talked about what the purpose of all this is? Cardano’s eUTxO model allows six specific purposes that describe the goal of a validator.

In Aiken these six purposes are written as named handlers inside a single validator block, each handler matching one purpose (ScriptInfo):

validator my_validator {

spend(datum: Option<Data>, redeemer: Data, utxo: OutputReference, self: Transaction) { .. }

mint(redeemer: Data, policy_id: PolicyId, self: Transaction) { .. }

withdraw(redeemer: Data, account: Credential, self: Transaction) { .. }

publish(redeemer: Data, certificate: Certificate, self: Transaction) { .. }

vote(redeemer: Data, voter: Voter, self: Transaction) { .. }

propose(redeemer: Data, proposal: ProposalProcedure, self: Transaction) { .. }

else(_) { fail }

}

One validator can implement several handlers; the compiler routes each script purpose to its matching handler, and the else arm catches any purpose you did not handle. Three of these handlers will move from theory to your keyboard later: mint in Unit 11, spend in Unit 12, and vote in Unit 14 — each in a transaction you build and submit yourself.

![Table of validator purposes: mint (PolicyId), spend (OutputReference), withdraw (Credential), publish (Certificate), vote (Voter) and propose (ProposalProcedure)](Assets/unit_4.18.png)

### Spend

A validator with a **spend** purpose uses either a public key address or a script address to validate the spending of a UTxO. The script whose hash matches the script address must be included in a transaction intending to spend the UTxO at that script address. This script is executed during validation.

The script is validated based on the datum attached to the unspent UTxO, the redeemer and the transaction itself. Note the datum is only provided with a spend purpose, and even then it’s optional.

![Spend purpose: an Aiken spend validator taking an optional datum, redeemer, OutputReference and Transaction, noting the datum is only provided with a spend purpose](Assets/unit_4.19.png)

### Withdraw

The **withdraw** purpose is about withdrawing staking rewards. We said a UTxO's address can be a public key address or a script address, and either can optionally include a staking credential. A UTxO can hold ada, which can be spent or delegated to an SPO to secure the network and also earn staking rewards.

![Withdraw purpose: an Aiken withdraw validator taking a redeemer, Credential and Transaction; a public key hash or script hash serves as a staking credential](Assets/unit_4.20.png)

Like before, a staking credential can also contain a public key hash or a script hash. Also like before, to be eligible to withdraw rewards from the reward account associated with a staking credential containing a script hash, the script with that particular hash must be included in the transaction. This script is executed during validation.

![Withdraw purpose: the Aiken withdraw validator code above a key derivation chain from private key to public key to SHA256 and RIPEMD160 public key hash](Assets/unit_4.21.png)

### Publish

A script with a **publish** purpose controls how to publish delegation certificates. You need to publish certificates in a transaction for a number of reasons:

1. To register a staking credential in order to create a rewards account tied to your staking credential
2. De-registering a credential and rewards account
3. Delegating a staking credential, and ada at your address, to a stake pool

Since the Conway era, the **publish** purpose covers more than stake certificates: it now also governs the new governance certificates — for example registering/retiring a DRep (**delegate** representative), delegating your vote to a DRep, and authorising a constitutional-committee hot key. Any of these certificates that is tied to a script credential triggers the matching **publish** (certificate) handler during validation.

Again, like before, if the staking credential contains a script hash, the transaction must include the script with that hash, and this script is executed during validation. This does not apply to registering.

For large stake pools, you might use such a script to check that a minimum number of signatures are present for an important action, like de-registering or changing the SPO to whom you are delegating.

![Publish purpose: an Aiken publish validator taking a Certificate; large stake pools use a script hash with a minimum signatures requirement for de-registering or changing SPOs](Assets/unit_4.22.png)

### Mint

Scripts, or validators, with the **mint** purpose validate whether native assets can be minted or burned. The rules that dictate the creation or destruction of an asset are defined by its **minting policy**. Each native asset on Cardano is uniquely identified by its **PolicyId** and **AssetName**. A transaction attempting to mint new assets for a given **PolicyId** must include the script whose hash matches the **PolicyId**. This is the script executed during validation.

![Mint purpose: an Aiken mint validator taking a PolicyId and Transaction, relating to native assets (CurrencySymbol, TokenName) and a script hash](Assets/unit_4.23.png)

### Vote

A script with the **vote** purpose is used in governance to validate votes from either a delegate representative, DRep, or a constitutional committee member, CCM. If one or more votes tied to a script hash are included in a transaction, the script with that hash must be included and executed to validate the vote.

![Vote purpose: an Aiken vote validator taking a Voter and Transaction, where votes are controlled via a script hash in a transaction](Assets/unit_4.24.png)

### Propose

Finally a script with the **propose** purpose is the least used but most important script. It is also known as a constitution script or guardrail script, as it prevents spammy proposals from flooding the network. For example, a proposal that would treble the supply of ada couldn’t even be submitted. In other words, a validator with a propose purpose is the codified enforcement of the constitution.  It validates two kinds of governance actions: **ParameterChange** and **TreasuryWithdrawals**.

![Propose purpose: an Aiken propose validator taking a ProposalProcedure, acting as the codified enforcement of the constitution](Assets/unit_4.25.png)

## Cardano’s Transaction Validation Process

We said network nodes validate transactions, but how does this validation take place? It occurs over *two phases*.

### Phase 1

The first phase consists of a few basic initial checks. Unlike Ethereum, there is no fee if a transaction fails early. The first check verifies if the transaction inputs are unspent. Transaction inputs are being spent all the time, so it’s possible a UTxO input is spent and thus unavailable during the period between when a transaction is constructed and submitted to when a node validates it. The transaction would then be invalid. If multiple transactions try to spend the same UTxO, this is known as **contention**. In Unit 13 you will not just discuss the mitigations, transaction chaining and parallel UTxOs, you will run them yourself.

The next check confirms the spender has enough funds to cover the transaction. Specifically, that the sum of the input values must, at least, equal the sum of the output values plus the transaction fees. This check is predictable, or deterministic, and can be confirmed before a transaction is submitted.

![Transaction validation phase 1: user account inputs equal outputs plus fees, and the check is deterministic](Assets/unit_4.26.png)

As there is no concept of NTP, network time protocol, on a blockchain, a common question is “how does Cardano deal with time?” There is a research paper outlining how [Ouroboros Chronos](https://iohk.io/en/research/library/papers/ouroboros-chronos-permissionless-clock-synchronization-via-proof-of-stake/) solves this issue at the consensus layer. At the scripting layer, we need only consider that transactions include a **validity interval**. This is the window of time during which a transaction can be deemed valid. The interval can be unrestricted or have very precise slots. So this is another quick check the node performs to verify if the transaction is valid.

As part of Phase 1, transactions can also be checked for an arbitrary number of **required signatures** to be present.

### Phase 2

Phase 2 of validation, which only happens after all Phase 1 checks are passed, is more rigorous with harsher penalties. Crucially, Phase 2 is always re-run on-chain by every validating node — the scripts execute deterministically as part of consensus. What you can do off-chain is *simulate* Phase 2 (evaluate the scripts locally before submitting) so you know in advance whether the transaction will pass and what it will cost. That simulation is the big win for efficiency: you avoid forfeiting collateral on a transaction you could have caught locally, while the authoritative execution still happens on-chain. Think of the local simulation as your lawyer rehearsing the argument under exactly the conditions the judge will apply: the judge, every validating node, still hears the case, but you already know the verdict before you file. A transaction might have multiple script inputs, in which case, they must all return true for the transaction to be valid.

![Transaction validation phase 2: on-chain transactions in blocks beside off-chain transactions confirmed by a wallet](Assets/unit_4.27.png)

Although possibly counterintuitive, the transaction itself needs to include all scripts that need to be run during Phase 2. This would result in a lot of repetition and replication, causing the chain to bloat significantly. The following features were introduced, based on a number of Cardano Improvement Proposals, during the **Vasil** update in 2022 to mitigate these risks. Vasil was the first of several major upgrades; the chain has since moved through the Chang and Plomin upgrades into the Conway era, reaching protocol version PV11 in 2026. We cover that timeline later where you will walk through it era by era in Units 9 to 15.

![Transaction validation phase 2 features: multiple script inputs, transaction scripts and the 2022 Vasil update with its CIPs](Assets/unit_4.28.png)

## Vasil CIPs

[CIP 31](https://cips.cardano.org/cip/CIP-0031) defined reference inputs which are a major step forward for how developers interact with UTxOs. A reference input is a transaction input associated with a specific transaction output. However, rather than spending the output, it just references it. A datum can be thought of as the data for your script, bits of data attached to outputs: you might store data like a user handle, or a purchase order etc.

Reference inputs allow you to read the datum, or the data that’s stored at a UTxO, without consuming it and recreating it. This means that multiple dApps can read from the same datum simultaneously. This boosts concurrency and throughput dramatically.

![CIP-31 before and after: previously a datum could not be viewed without spending the UTxO, now datums are visible on the eUTxO without spending it](Assets/unit_4.29.png)

We should pause and tip our hats to Ergo, pioneers in the UTxO space, who already introduced a similar concept called [data inputs](https://docs.ergoplatform.com/dev/protocol/tx/read-only-inputs/#benefits-of-data-inputs) in 2020.

[CIP 32](https://cips.cardano.org/cip/CIP-0032) defined **inline datums**. Before Vasil, the datum wasn’t stored on-chain. The hash (fingerprint) of it was stored on-chain and it was up to the developer to include it when they were interacting with the script. Since Vasil, the datum can be stored on-chain, eliminating the need for hashes and moving closer to a truly decentralized architecture.

![CIP-32 before and after: previously a UTxO held only a datum hash, now the eUTxO stores the datum itself inline](Assets/unit_4.30.png)

[CIP 33](https://cips.cardano.org/cip/CIP-0033)  is about **reference scripts**. Script references (PlutusV1/V2/V3, e.g. validators compiled by Aiken to UPLC) can be linked to transaction outputs, allowing them to be stored on-chain and reused later. It means you are no longer required to provide a copy of the script with each transaction, thereby reducing developer friction. Using the same script in several transactions decreases transaction sizes, boosts throughput and lowers script execution costs.

Reference scripts allow developers to put scripts on-chain and then, rather than include them in a transaction, they can instead include a pointer in the transaction that just references that script on the existing chain. That means that a user doesn’t need to have a copy of this script to interact with it. You just need to let people know the address it’s at, and then users anywhere can use the same script and point to it.

![CIP-33: eUTxO datum used as a reusable library, referenced by multiple transactions' outputs from users without re-including it each time](Assets/unit_4.31.png)

This enables a use case where a developer can put reference scripts on-chain and allow others to use them as a library. This allows anyone in the ecosystem to take libraries and make them available to the wider public.

### Collateral

Phase 2 validation must include **collateral**, a minimum sum of ada input from a PubKey address. This collateral protects against Distributed Denial of Service (DDOS) attacks, where malicious transactions flood the network. Failure of validation during Phase 2 forfeits this collateral. This rarely, if ever, happens, because invalid transactions are flagged well in advance. This is not the case on Ethereum, where the protocol allows transactions to consume significant gas and still fail, inflicting losses on the user with nothing to show for it.

![Failed transactions on Cardano are very rare: a wallet of 14 ada fails phase 2 validation and only the 4 ada collateral is lost to the fee pot, returning 10 ada](Assets/unit_4.32.png)

### Composability

Another term you may run into when discussing smart contracts is [composability](https://github.com/cardano-foundation/cardano-academy/blob/main/glossary.md#compositionality).

Composability is where developers reuse existing assets and reassemble them in unique ways to satisfy specific user requirements.

The elegant composability of its validators is one of the strengths of the eUTxO model. With the account-based model, smart contracts can call each other, but this can lead to a cascading effect of unintended side effects.

As we covered earlier, the eUTxO model guards individual script outputs with their own validator, or validators.  Each script grants permission to spend the UTxO guarded by the validator, and this happens independently of anything else occurring around it.

![eUTxOs: previous and current blockchain state with their UTxO sets, with validators (smart contracts) guarding UTxOs via a script hash](Assets/unit_4.33.png)

If the validators are well coded, and there are an increasing number of best practice guides available, different inputs can easily be combined in a single transaction, without the need of different scripts calling each other with unpredictable consequences.

This ability to combine several swaps, for example, into one transaction does not require complex custom code like it does on other chains. It is a benefit inherent in the eUTxO design. The composability of eUTxO smart contracts often leads to unexpected user benefits as a byproduct of sound design decisions.

For example, scripts can search for a transaction output based on its unique **UTxO reference**. No two UTxOs can have the same reference. Atomic-swap contracts, or flash loans, easily implement this capability and this makes them inherently secure against double-spending, UTxO contention and other attacks.

![UTxO: unspent UTxOs from the latest block are added to the updated active UTxO set, with a magnifying glass for inspection](Assets/unit_4.34.png)

![UTxO properties: no two UTxOs share the same reference, no double-spending and no UTxO contention, as unspent UTxOs join the active set](Assets/unit_4.35.png)

### Beyond Vasil (2022)

Vasil (June 2022) introduced reference inputs, inline datums and reference scripts under the Babbage era. Cardano did not stop there:

* The Chang upgrade (Chang #1, September 2024) opened the Conway era and activated CIP-1694 on-chain governance.
* The Plomin upgrade (Chang #2, January 2025) reached protocol version PV10 and ended the governance bootstrap phase, handing full governance to the community.
* The "Van Rossem" upgrade reached protocol version PV11 (enacted on mainnet 18 June 2026), still within the Conway era.

The next planned era after Conway is Dijkstra (introducing PlutusV4, CIP-118 nested transactions, and Leios-related scaling work). PlutusV3 is the current on-chain ledger language; from PV11 onward all Plutus builtins are available across ledger languages V1/V2/V3 (the old "newest-language-only" rule for new builtins is gone).

## Native Assets on Cardano

IOG researchers presented the paper, “UTxO with Multi-Asset Support,” at the ISoLA 2020 conference. This research explores a novel approach to creating user-defined tokens on a UTxO ledger, using specialized scripts called minting policies. These policies, similar to Bitcoin's validator scripts, employ a domain-specific language with limited computational power, prioritizing security and efficiency. This results in a lightweight and cost-effective method for creating and managing custom tokens.

The “Native Custom Tokens in the Extended UTxO Model” paper further develops the eUTxO model to incorporate native user-defined tokens. This research investigates the synergy between these native tokens and expressive smart contracts within the UTxO framework. The result is a system with more flexible minting policies and a direct mapping of state machine-based contracts to the multi-asset eUTxO ledger. The paper also includes a formal proof to establish the correctness of this mapping.

Cardano implemented this research as a so-called multi-asset ledger in which user-defined custom tokens have all the same functionality and support as the primary currency, ada. In other words, the ledger and the protocol manage tokens without the need for any third parties to supply smart contracts that enforce additional rules – which may not be in the best interest of the end user. This design has several advantages for the user. Once the native assets are sent to a user’s wallet, **they have exclusive control over them**.

![Native assets: token minting, sending and exclusive control are handled on the blockchain, shown with minting coins, ada and two wallets](Assets/unit_4.36.png)

Ethereum also allows for various user-defined assets. However, Ethereum’s various token standards are not directly supported at the protocol level. Custom smart contracts are required and re-used, which adds complexity, unpredictable gas fees and general clunky design. This leaves the door open for unintended side effects.

![Native assets on Ethereum: ERC20 token processes (mint, burn, transfer) are all handled by smart contracts in the EVM, with state changes sent to the ledger](Assets/unit_4.37.png)

On Ethereum, for example, centralized stable coin issuers can freeze or blacklist your account through custom smart contracts.

With Cardano's base-layer native assets this kind of issuer interference is not possible, because the ledger transfers them without any third-party code. (Note: CIP-113 "Programmable Tokens" is a newer, opt-in token standard that deliberately reintroduces per-transfer rules — including freeze/seize and deny lists — for issuers who need regulatory controls such as KYC. So "not possible on Cardano" holds for ordinary native assets, but programmable tokens are an explicit, opt-in exception.)

Read that exception as a capability rather than a concession: the same native-asset ledger is expressive enough to host regulated money — freeze, seize, allow-lists where the law demands them — with no hard fork and no change to anyone else's tokens. It is how fiat-backed stablecoins can live on Cardano at full regulatory grade while your own tokens stay purely yours.

Native assets are transferred more efficiently with minimal transaction fees. As user-defined assets enjoy the same status as ada at the protocol level, they are also very secure. In Unit 11 you will mint one yourself — a native asset of your own, with no token contract in sight.The Cardano protocol has been stress-tested from daily use since the mainnet launch in September 2017, running with effectively 100% block-production uptime in the years since (as of 2026).

![Native assets are native at the protocol level: NFTs and fungible tokens are minted by a token issuer under a policy from an asset controller and stored in wallets, with Plutus for users](Assets/unit_4.38.png)

## Questions

1\. What does 'eUTxO' stand for in the context of Cardano?\
**A) Extended UTxO**\
B) Enhanced UTxO\
C) Efficient UTxO\
D) Encrypted UTxO

2\. What is a datum in the Cardano eUTxO model?\
A) A cryptographic key used to sign transactions\
B) A fee paid to validators for executing scripts\
**C) An immutable piece of data attached to a UTxO**\
D) A temporary variable used in script execution

3\. How are native assets treated on the Cardano blockchain?\
A) As second-class citizens with limited functionality\
B) As representations of physical assets\
**C) As first-class citizens with the same capabilities as ada**\
D) As smart contracts with complex logic

4\. What is a validator in the context of Cardano smart contracts?\
A) A central authority that approves transactions\
B) A hardware device used to store cryptographic keys\
**C) A script that outlines the conditions for spending a UTxO**\
D) A software program that executes on the Ethereum Virtual Machine

5\. What are the three parts of a Cardano address?\
**A) Header, payment credentials, and stake credentials**\
B) Input, output, and datum\
C) Public key, private key, and signature\
D) Script, redeemer, and context

6\. What is the purpose of stake credential in a Cardano address?\
A) To control the minting and burning of native assets\
B) To define the spending conditions for a UTxO\
**C) To manage the delegation of ada to stake pools**\
D) To store transaction metadata attached to the address

7\. What is the main advantage of using scripts to lock UTxOs?\
A) It reduces the size of transactions\
B) It simplifies the validation process\
**C) It enables arbitrary validation logic**\
D) It increases the speed of transactions

8\. Which of the following is NOT a valid purpose for a script in the Cardano eUTxO model?\
A) Mint\
**B) Revoke**\
C) Vote\
D) Withdraw

9\. What is the context provided to a script during validation?\
A) The current state of the entire blockchain\
B) The history of all previous transactions\
**C) The transaction being validated, including its inputs and outputs**\
D) The global set of unspent transaction outputs

10\. Which CIP introduced reference inputs to the Cardano blockchain?\
A) CIP 32\
B) CIP 33\
**C) CIP 31**\
D) CIP 30

11\. What is the benefit of using inline datums?\
A) It increases the complexity of the validation process\
**B) It eliminates the need to store datum hashes on-chain**\
C) It reduces the security of the blockchain\
D) It requires developers to include datums in every transaction

12\. What is the purpose of collateral in Cardano transaction validation?\
A) To incentivize validators to process transactions quickly\
B) To prevent users from submitting invalid transactions\
**C) To provide a financial penalty for failed Phase 2 validation**\
D) To reward users for submitting valid transactions

13\. What is a minting policy in the context of Cardano native assets?\
A) A government regulation that controls the issuance of new tokens\
B) A community-driven process for deciding on new token features\
**C) A script that defines the rules for creating and managing a native asset**\
D) A smart contract that automatically distributes tokens to users

14\. What is the main advantage of Cardano's native asset implementation compared to Ethereum's token standards?\
A) It allows for more complex smart contract logic\
B) It enables the creation of tokens with unlimited supply\
**C) It reduces reliance on third-party smart contracts**\
D) It supports the use of fractional tokens

15\. Which of the following is a potential risk associated with Ethereum's token standards?\
A) High transaction fees due to increased network congestion\
**B) Freezing or blacklisting of user accounts by token issuers**\
C) Inability to create non-fungible tokens (NFTs)\
D) Limited functionality for user-defined tokens
