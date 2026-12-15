# Byron - Genesis: Your First Deterministic Transaction

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Fund a preprod wallet from the faucet and send your first transaction
* Compute a transaction's exact fee before submitting it, and explain why that is possible on Cardano
* Show that an invalid transaction fails off-chain at zero cost
* Mint nothing, deploy nothing — and still leave your first permanent mark on-chain: the Byron stamp

## Byron - The Fee You Can Compute In Advance

Lord Byron, father of Ada Lovelace, the namesake of the currency and the chain's first era. September 2017: the genesis block. "Every block since links back to it through an unbroken chain of hash references." A new block roughly every 20 seconds, from that day to this one.

![Byron era intro: Lord Byron, father of Ada Lovelace, the September 2017 genesis block, a block every 20 seconds, and the six-era road with Byron highlighted](Assets/unit_9.1.png)

The era road from Unit 6 reappears, we are standing at the first stop.

**MYTH:** *"Crypto fees are a lottery... you bid, you wait, you hope."*

On some chains, that is a fair description: a fee market, where you bid against strangers for space in the next block, and network congestion decides what you pay. Today you'll see why Cardano doesn't work that way, and you'll prove it.

![Myth that crypto fees are a lottery of bidding, waiting and hoping, with a fee-market icon strip and the answer: Cardano doesn't work that way](Assets/unit_9.2.png)

### The Theory In Ninety Seconds

You already know the deep reason from the theory units: determinism. A transaction carries everything needed to validate it, so its cost can be computed from the transaction itself, before anything is submitted. The fee formula is one line:

```
fee = a × size(tx) + b
```

* `a` — the cost per byte of transaction data (currently 44 lovelace per byte)
* `b` — a fixed base fee on every transaction (currently 155,381 lovelace)
* `size(tx)` — the serialized transaction size in bytes

That's it. For smart-contract transactions there is one addition — a script-execution fee priced in the CPU and memory **ExUnits** you saw in Unit 7's test reports — and that too is computed before submission, because script execution is deterministic. "Fees are fully calculable before submission, with no gas price auctions or bidding." No auctions. No bidding. No congestion spikes. (One detail while we're here: every UTxO must hold a minimum amount of ada — **minUTxO** — which prevents dust; the SDKs handle it automatically. Remember it when we discuss the stamps.)

![Fee theory: fee = a x size(tx) + b with a = 44 lovelace per byte and b = 155,381, computed before submission, no auctions, bidding or congestion spikes, plus minUTxO](Assets/unit_9.3.png)

### Interrogate The Jargon

You just encountered "ExUnits" again. You met them briefly as columns in Unit 7's test report; now they're pricing real fees. Whenever a term does resurface, put the AI on it before moving on:

"What exactly are ExUnits on Cardano? What do the memory and

CPU numbers measure, and where are the limits set?"

The answer comes back from the pinned, current fee documentation, not from a model's hazy memory of how things used to work: ExUnits are the deterministic price tags of script execution, one number for memory, one for CPU steps, with ceilings set by protocol parameters (and `optimize-validator` nearby for when you want yours lower).

![Interrogating the jargon: an AI assistant with pinned fee docs explains ExUnits as one memory number and one CPU number, capped by protocol parameters; optimize-validator lowers them](Assets/unit_9.4.png)

## Demo: The First Transaction, Then Predict The Fee

Setup is already done. The wallet you funded in Unit 8 is at our side (test funds are free, and recyclable: the preprod PingPong wallet returns test ada in about a minute, so nothing is wasted).

Part one: the plain first transaction. We ask the agent to build a small payment (the `build-transaction` skill drives the SDK), it comes back signed-ready, we submit, and we watch it confirm on an explorer. Build → sign → submit … the courtroom pipeline from Unit 8 (the paralegal drafts, the lawyer signs, the court rules), now real.

Part two, the centerpiece: **predict the fee, then match it exactly**. We build a second transaction and stop before submitting. On screen, we write down the number the local evaluation gives us: the exact fee in lovelace. Then we submit, open the explorer, and put the two numbers side by side.

They match. Not approximately but exactly. "You know a transaction's cost and outcome before you submit it" stops being a slide and becomes a screenshot.

![Demo flow: course preprod wallet, then build (paralegal drafts), sign (lawyer signs), submit (court rules); predicted local fee matches the explorer fee exactly](Assets/unit_9.5.png)

**STEP-BY-STEP RUNBOOK** *(prerequisite: Unit 8 Setup, steps 1–7; outputs/tx ids captured at recording)*

*Before you start: funded course wallet (setup step 7). Produces: two confirmed txs and one fee prediction proven to the lovelace. Budget: ~35 tADA cycling back to yourself + fees. Time: ~15 min.*

1. First transaction — prompt the agent:

"Send 10 test ada from the course wallet to its own address. Print the

predicted fee in lovelace before submitting, then submit and print the tx id."

2. Verify on https://preprod.cardanoscan.io/transaction/<tx id> — note the fee shown.
3. The centerpiece prompt:

"Build (do NOT submit) a transaction sending 25 test ada to my own

address. Print the exact fee in lovelace from local evaluation, and the

transaction size in bytes. Stop and wait." **168317 lovelace**

4. Write the predicted fee on screen. Sanity-check it yourself: fee = 44 × size + 155,381 lovelace (current parameter settings at [https://cardanoscan.io/protocolparams](https://cardanoscan.io/protocolparams), for preprod, see https://preprod.cardanoscan.io/protocolparams).
5. Prompt: *"Submit that exact transaction unchanged and print the tx id."*
6. Open the explorer page side-by-side with the prediction: **the fee matches to the lovelace.**
7. Optional determinism extra prompt: *"Evaluate the same transaction against an offline evaluator/emulator with no provider connected, and show the identical fee."*

## Byron - Fail For Free And Your First Stamp

### The Other Half Of The Myth

On chains with fee markets there is a second sting: failure costs money. A transaction can revert mid-execution and the gas is gone  "you pay fees even for failed transactions." Let's try the equivalent here, deliberately.

### Demo: The Transaction That Costs Nothing To Fail

We build a transaction that cannot succeed. It tries to spend an input that has already been spent. On an account-based chain, the network would discover this during execution, after our money was committed. Here, validation is deterministic and local: the transaction "fails validation off-chain before submission, costing you nothing."

Watch the terminal: rejection, immediately, with a clear reason and the wallet balance untouched. Zero cost. There is no partial failure on Cardano: a transaction either fully succeeds or it never happens. It is what makes *agent-driven* development safe here. Every failed experiment your agent runs, every draft that dies in local validation, costs precisely nothing.

![Other half of the myth: Ethereum-style reverts burn gas, while a Cardano tx spending an already-spent input fails off-chain at zero cost, balance untouched, all or nothing](Assets/unit_9.6.png)

**STEP-BY-STEP RUNBOOK**

*Before you start: the two Byron transactions above (you need a freshly spent input to replay here). Produces: one rejected transaction and an unchanged balance. Budget: zero — that's the point. Time: ~5 min.*

1. Note the wallet balance: *"Print the wallet's current balance and list its UTxOs."*
2. The impossible transaction — prompt:

"Take the input UTxO that the 10-tADA transaction from earlier already spent, and

try to build and submit a new transaction spending that same UTxO again. Show

me the full rejection message, then use debug-transaction to explain in one

paragraph why it was rejected and at what stage."

3. Expected: rejection at build/local-validation (the provider no longer lists the UTxO) — the transaction never reaches the chain.
4. Confirm zero cost: *"Print the wallet balance again and confirm it is unchanged to the lovelace."*

### The Byron Stamp: Your Genesis Message

Every era unit from here on ends the same way: you leave a mark on the chain. Your exercises already write a trail — transactions, certificates, assets, scripts — but a stamp is something you choose to say rather than something the exercise happens to produce. Each one is a small transaction to yourself carrying a message you wrote, and each one goes into trails.md. At the end of the course a single transaction gathers all seven into one portfolio. Here is the first.

The **Byron stamp** is a transaction to yourself carrying a short message in its metadata. Cardano transactions can carry metadata under numbered labels, and label **674** is the ecosystem's standard for plain messages (CIP-20). Your message is your genesis inscription: a sentence to your future self. Like the genesis block, everything you do in this course will link back to it.

![Byron stamp: a self-send carrying metadata label 674 (CIP-20) with msg BYRON STAMP and a genesis message, recorded in trails.md, first of seven era stamps](Assets/unit_9.7.png)

**Note** CIP stands for Cardano Improvement Proposal. Anyone with an idea for making Cardano better can open one at https://github.com/cardano-foundation/CIPs. There is a discussion and review process, but once approved, a CIP's changes can be adopted into node implementations or the governance process itself.

![Ask the AI first: a Cardano Improvement Proposal moves from an idea through discussion and review to adopted](Assets/unit_9.8.png)

### Teachable Moment, Ask The AI First

Hold on. "Label 674"? "msg array"? If that reads like jargon, you already know the move: you tried it on ExUnits a few minutes ago. Time to make it a habit. You are carrying a toolkit wired to current documentation; treat it as your reference desk. Ask the agent, in plain words:

"What is transaction metadata label 674? Explain the standard behind it

and show me what the msg array looks like."

Watch what happens: the `explain-cip` skill triggers, consults the pinned sources, and answers from the standard itself. Label 674 comes from **CIP-20**, the community convention for attaching short human-readable messages to transactions: a `msg` array of strings, each up to 64 characters. No need to go to Google or trawl old forum threads. The current standard is here, quoted on request.

![Asking the explain-cip skill about metadata label 674: CIP-20 defines short human-readable messages, msg being strings of at most 64 characters](Assets/unit_9.9.png)

Make this a habit. Every time this course — or any Cardano codebase — names a CIP, a label, or a term you don't recognise, that one-line question is the move. You'll use it again at CIP-25 (Unit 11), at CIP-95 (Unit 14), on the CIP-30 wallet standard you met in Unit 8, and for the rest of your Cardano career.

One practical note from the theory section: the stamp UTxO holds the minUTxO ada, roughly 1–2 tADA. That's not a fee, it's the deposit every UTxO must carry to exist at all — and it comes back to you when the gathering transaction spends it at the end of the course.

![explain-cip answer extended with related CIPs (CIP-25 in Unit 11, CIP-95 in Unit 14, CIP-30 in Unit 8) and the note that the output holds minUTxO, a refundable deposit not a fee](Assets/unit_9.10.png)

**STEP-BY-STEP RUNBOOK — The Byron Stamp**

*Before you start: your genesis message drafted (≤64 characters per line). Produces: stamp 1 of 7 (BYRON) on-chain and recorded in trails.md. Budget: 2 tADA + fee. Time: ~10 min.*

1. Teachable moment first, ask the toolkit what you're about to use:

"What is transaction metadata label 674? Explain the standard behind it

and show me what the msg array looks like." (`explain-cip` answers from

the pinned CIP-20 documentation.)

2. Compose your genesis message (one or two short lines, metadata string fields hold up to 64 characters each).
3. Prompt the agent:

"Build a transaction sending 2 tADA from the course wallet to its own address, carrying metadata label 674 in CIP-20 form: { "674": { "msg": ["BYRON STAMP", "I think, therefore I am…therefore I think I am"] } }. Predict the fee, submit, print the tx id — then append 'BYRON: <tx id>#0' to trails.md."

4. Verify: open the tx on https://preprod.cardanoscan.io → Metadata tab → label 674 shows your message, permanently.
5. Check trails.md now lists the Byron stamp. The CLAUDE.md rule from setup keeps it unspent until the finale.

### Your Turn: The Byron Challenge

The challenge is the demo, replayed with your own values:

1. Fund your preprod wallet from the faucet (return the test ada via the faucet page's return address when the course is done)
2. Send a first transaction and confirm it on an explorer
3. Build a second one, **write down the predicted fee before submitting**, and verify the on-chain fee matches exactly
4. Deliberately build one invalid transaction and watch it fail off-chain at zero cost
5. Create your Byron stamp: a transaction to yourself with your own genesis message under metadata label 674 — keep this UTxO unspent; the capstone needs it
6. Check your stamp's tx id is recorded in trails.md — you can now send a deterministic transaction.

Under an hour, faucet funds only. And notice what you can now say that most people in this industry cannot: *I knew what my transaction would cost before I sent it, to the lovelace — and failing cost me nothing.*

![Byron Challenge checklist: faucet, first tx, predict the fee, fail for free, Byron stamp, trails.md; under an hour on faucet funds, cost known in advance, failure cost nothing](Assets/unit_9.11.png)

**Key takeaway:** fees on Cardano are a formula, not a lottery: fee = a × size + b, known before you submit. A transaction that fails ledger validation never reaches the chain and costs nothing. A script that runs and returns false is the other case — that one forfeits collateral, which you will meet in Unit 12.

![Byron takeaways: fee = a x size + b, failed validation never reaches the chain, and a false script costs collateral (Unit 12)](Assets/unit_9.12.png)
