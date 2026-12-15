# Goguen I - Native Assets: Tokens Without Token Contracts

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Explain why Cardano tokens need no token contract — and what that removes from the attack surface
* Read an Asset ID: what the policy ID guarantees, and what the asset name distinguishes
* Design and mint your own token or NFT with the design-token skill, then transfer it exactly like ada
* Leave the Goguen-I stamp — the first stamp written in your own currency

## Goguen I - Tokens are ledger citizens

Joseph Goguen — not a poet this time but a computer scientist, a pioneer of algebraic specification: describing systems by their laws rather than their mechanisms. Fitting, because his era gave Cardano programmability — and it shipped in two steps: assets first (the Mary upgrade), validators after (Alonzo).

![Goguen I intro: computer scientist Joseph Goguen, Mary upgrade brings assets first and Alonzo validators after, with Goguen highlighted on the era road](Assets/unit_11.1.png)

The course honours the order: Goguen gets two units. This is the first.

**MYTH:** *"Tokens need token smart contracts."*

If you learned tokens on Ethereum, this myth isn't even a myth, it's the definition. The reason is structural: on Ethereum a token is a specification of an interface, not part of the protocol. A token contract is essentially a map from owners to the amounts they hold, and every mutation of that private variable happens through the contract's own defined endpoints. On Cardano, tokens are ledger primitives — the ledger itself tracks them, so there is nothing to deploy and no endpoint to call.

Cardano took a different road, and you already know it from Unit 4: **native tokens are built into the ledger itself.**

![Myth that tokens need token smart contracts: an Ethereum token contract with map, transfer and approve versus Cardano tokens built into the ledger with nothing to deploy](Assets/unit_11.2.png)

### The Theory, Extended Hands-On

Recall the mental model: a UTxO doesn't carry a single number, it carries a **value bundle** — ada plus any number of native tokens, all in one container. When you spend a UTxO, everything it holds moves in one atomic operation. The consequences:

* **Transferring tokens is no different from transferring ada.** Same transaction, same fee formula you proved in Unit 9 — "no approve pattern, no separate contract calls, no extra gas." One transaction can move ada and dozens of different tokens, all with the same predictable fee.

And this is not a whiteboard claim, you can audit the receipt.

![A single UTxO as a value bundle of ada, native tokens and an NFT, spent atomically with the same fee formula: no approve pattern, no extra gas, dozens of tokens for one predictable fee](Assets/unit_11.3.png)

This course's companion book, *I can Aiken*, exists as a Book.io digitally encrypted asset on Cardano. On 5 May 2025 **fifty copies were moved in a single transaction, in fact, inside a single output**: one value bundle carrying all fifty book tokens, built on a phone with a mobile wallet, sent for a fee of about 0.28 ada. No approval ceremonies, no fifty contract calls, no batching contract, just one UTxO doing what the model says a UTxO can do. (The ~4.3 ada travelling with the bundle? That's the min-ada chaperone you'll meet properly very soon. 50 tokens still only need one escort.) Run the fee formula backwards — (282,057 − 155,381) ÷ 44 — and you get a 2,879-byte transaction, exactly.

![On-chain receipt, 5 May 2025: 50 book tokens built on a phone in one output with a fee of about 0.28 ada and a 4.3 ada chaperone; fee formula back-solves to exactly 2,879 bytes](Assets/unit_11.4.png)

* Tokens are first-class citizens: there is no token contract to write, and none to exploit. Think back to the wallet-drain attacks of Unit 5: the entire ERC-20 approval-drain category. The standing allowances that phishing campaigns harvest have no surface here, because the pattern they abuse does not exist.

Identity works in two parts:

* The **policy ID** is the 28-byte hash of the minting policy, the script that authorised the token's creation. Because it is a script hash, the minting rules are permanently bound to the token's identity: the rules can never be swapped out from under the holders.
* The **asset name** (up to 32 bytes, optionally empty) distinguishes tokens within a policy: one name for a fungible token, a unique name per item in an NFT collection.

Together they form the globally unique **Asset ID**: `PolicyID.AssetName`. Same name under a different policy? Different token, full stop. And one token is special: **ada is the only token with no policy ID** — the protocol's base currency, denominated in lovelace (1 ada = 1,000,000 lovelace, named after Ada Lovelace, the daughter of the poet from Unit 9).

![Token identity: Asset ID = Policy ID (28-byte hash of the minting policy) plus asset name (up to 32 bytes); different policies never collide, ada has no policy ID, no ERC-20 approval drains](Assets/unit_11.5.png)

**How minting rules work without contracts:** for simple cases you don't write any smart-contract code at all. Cardano has **native scripts**. A minimal, built-in scripting language with six constructors: `sig` (require a signature), `all`, `any`, `atLeast` (n-of-m), and `before`/`after` (time locks). "Require my signature, only before Friday" is a complete, auditable minting policy in three lines of JSON. And the same six constructors guard *addresses*, not just minting: a 2-of-3 shared wallet is one `atLeast` clause and five lines of JSON. Multisig custody with nothing to deploy and nothing to exploit is one of the native layer's quietest superpowers. And when three signers becomes three thousand, cryptography has an answer beyond listing them: BLS signature aggregation folds any number of signatures into one 96-byte value checked in a single operation.

![Native scripts have six constructors (sig, all, any, atLeast, before, after), shown with a signature-before-Friday policy and a 2-of-3 shared wallet multisig](Assets/unit_11.6.png)

An **NFT** is simply a token with quantity 1 under a one-time policy, a policy that can never mint again. The mirror image is the classic minting failure: a policy that forgets to bound quantity or asset name, so anyone can mint forever — infinite mint, a named class on the Unit 12 checklist. The one-time pattern is not etiquette; it is the fence around that hole.

![One-time minting policy gives a quantity-1 NFT that never mints again, contrasted with an infinite-mint token of unbounded quantity (Unit 12); the one-time policy is the fence](Assets/unit_11.7.png)

(When minting logic needs real conditions — royalties, bonding curves — a Plutus minting policy in Aiken takes over.) Display metadata — name, image, description — follows the **CIP-25** standard, attached to the minting transaction.

CIP-25 metadata is written once, at mint. When metadata needs to evolve — or needs to be readable by validators on-chain — the successor pattern is CIP-68: the metadata lives in the datum of a companion reference token, so the issuer can update it, and contracts can read it through the reference inputs you will meet in Unit 13. One practical consequence worth knowing: fungible-token metadata (ticker, decimals, logo) has traditionally required a manual submission to the off-chain Cardano token registry, while CIP-68 metadata is picked up by tooling automatically because it lives on-chain in the reference token’s datum.

![Beyond native scripts: real conditions need a Plutus policy in Aiken; CIP-25 attaches display metadata at mint, CIP-68 uses updatable on-chain datum metadata, registry versus automatic](Assets/unit_11.8.png)

## Goguen I - Mint Yourself

### Demo: Design, Mint, Transfer

Time to make a token with your name on it. The `design-token` skill runs the design conversation first. Fungible token or NFT? name, ticker, image, CIP-25 metadata? one-time policy or open?...and then drives the mint.

We design a small personal token (the course wallet mints its own), the agent builds the minting transaction under a native-script policy, we submit, and the explorer shows it: policy ID, asset name, metadata, quantity — a new asset on a public ledger, no contract deployed.

Then the myth's burial: **we transfer 1 unit exactly like ada**. Same build, same predictable fee and yes, we predict the fee first. One more look at the explorer: the token moved, no `approve`, no token-contract call, because there is no token smart contract.

![Design-token demo: the design-token skill asks fungible or NFT, name, ticker, image and CIP-25, one-time or open policy; mint shows in an explorer, then transfer with the same fee, no approve, no contract](Assets/unit_11.9.png)

### Two Small Surprises

**First:** notice the transfer carried some ada alongside the token. Every UTxO must hold its minimum ada (Unit 9's minUTxO), so a token never travels alone; think of the ~1.2 tADA as the token's chaperone, and let the SDK do the arithmetic. There is a pleasant side effect: because sending you a token costs the sender real ada, Cardano wallets do not fill up with unsolicited scam tokens and NFT "advertising" — a routine nuisance on chains where tokens can be minted and transferred to strangers for free. The chaperone has limits, though: a UTxO stuffed with enough distinct tokens, or a datum grown large enough, becomes expensive — or impossible — to spend. Bounding what a UTxO may carry (value, datum size, input count) is a security decision, not housekeeping; the checklist files these as its unbounded classes and token dust.

**Second:** the explorer may render your asset name in hexadecimal — `<TIC>` appearing as a string of hex pairs is encoding, not corruption; the metadata tab still shows it in readable text.

![Demo surprises: about 1.2 tADA min-ada chaperone travels with every token, no free scam-token spam, bounds on what a UTxO carries, and hex 4d59544f4b decoding to MYTOK as encoding not corruption](Assets/unit_11.10.png)

**STEP-BY-STEP RUNBOOK** *(prerequisite: Unit 8 setup)*

*Before you start: funded wallet; your token name/ticker/artwork decided. Produces: 1,000 units of your token, one transfer, and stamp 3 of 7 (the first carrying your token). Budget: ~8 tADA + fees. Time: ~20 min.*

1. Design, prompt (fill in your choices):

"Using design-token: I want a personal fungible token on preprod. Name JOHN_COIN, ticker JOHN, supply 1000, under a native-script policy requiring my payment key's signature, with CIP-25 metadata (name, description, image optional). Walk me through the design decisions, then show me the policy JSON and the policy id before minting.”

2. Review the native-script policy on screen (it should be a small JSON: `sig` + your key hash,  three lines of rules, no contract).
3. Mint prompt: *"Mint the 1000 tokens to my wallet. Predict the fee, submit, print the tx id and the full Asset ID (PolicyID.AssetName)."*
4. Verify: [https://preprod.cardanoscan.io/token/](https://preprod.cardanoscan.io/token/)<policy id + hex asset name> — supply, metadata, one mint transaction.
5. Transfer like ada, prompt: *"Send exactly 1 plus the minimum required ada to my own address. Predict the fee first — it should be the same formula as any payment — then submit and print the tx id."*
6. (Optional class wall, once the shared course address exists: send 1 unit there the same way.)

The Goguen-I stamp, prompt:

"Build my Goguen-I stamp: 2 tADA + 1 JOHN to my own address, metadata label 674 with msg ["GOGUEN-I STAMP", "asset:<policy id>.<asset name>", "proof:<mint tx id>"]. Submit, print tx id, append 'GOGUEN1: <tx id>#0' to trails.md."

### The Goguen-I Stamp, Written In Your Own Currency

Stamp three of seven, and from here the stamps get personal: the Goguen-I stamp is a transaction to yourself carrying the label-674 message **plus 1 unit of your own token**. Every stamp from now on carries your currency and by the finale, the gathering transaction will be moving assets that exist because you designed them.

### Your Turn: The Goguen-I Challenge

1. Design your own token or NFT with `design-token` — your name, your ticker, your artwork (CIP-25)
2. Mint it on preprod under a native-script policy and find your Asset ID on the explorer
3. Transfer 1 unit to any address and predict the fee before you submit, out of habit
4. Create your **Goguen-I stamp**: a transaction to yourself with a label-674 message and 1 unit of your token. Keep it unspent
5. Check the stamp's tx id is recorded in trails.md — you can now mint a native asset.

Under an hour, faucet funds only.

![Goguen-I stamp: transfer carrying 2 tADA plus 1 ticker unit and 674 msg GOGUEN-I STAMP; flow design, mint on preprod, transfer, stamp, trails.md in under an hour](Assets/unit_11.11.png)

**Key takeaway:** *tokens on Cardano are ledger citizens: minted under a policy whose rules are hashed into their identity, transferred like ada for the same predictable fee. No token smart contract to write, none to exploit.*

![Goguen I takeaways: rules hashed into identity, transferred like ada, same predictable fee, no contract to exploit](Assets/unit_11.12.png)
