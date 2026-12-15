# Basho - Scale by Design

### Learning Objectives

By the end of this unit, you should be able to do the following:

* Chain dependent transactions without waiting for confirmations, and say why the pre-computed hash makes it safe
* Demonstrate parallel transactions with no nonce queue, and a double-spend that fails cleanly at zero cost
* Explain UTxO contention honestly, the named vulnerability class and the named design patterns that manage it
* Anchor a document hash on-chain and re-verify it, then write the course's most compact artifact: the haiku stamp

## Basho - Scale Is An Architecture, Not A Promise

Matsuo Basho, seventeenth-century master of the haiku — maximum meaning, minimum syllables. The era named for him had the same engineering brief: more throughput from less work. Its deliverables included the Vasil upgrades — reference inputs among them — that this unit puts to use.

![Basho, Scale by Design: Basho the haiku master and 5-7-5 syllables with nothing wasted, with Basho highlighted on the era timeline from Byron to Agentic](Assets/unit_13.1.png)

**MYTH:** *"eUTxO can't scale, the concurrency problem."*

This myth is interesting because it points at something real and then draws the wrong conclusion. Today we stage three set pieces: two that show what the account model cannot do, and one that shows the real constraint.

![Scale Is an Architecture, Not a Promise: busting the myth that eUTxO can't scale via three set pieces, the domino run, rush hour, and the contest, which is the real constraint](Assets/unit_13.2.png)

### The Theory

Recall Unit 3: on an account-based chain, every transaction can touch any account, so transactions queue through the one shared global state, one at a time. On Cardano there is no shared global state to queue through. Value and state live in UTxOs, and the theory units showed state transitions as local events. Two consequences, both demonstrable:

* **Parallelism:** "if 100 users each control their own counter UTxO, all 100 can update their counters simultaneously without blocking one another." No nonce queue, no contention over a shared variable.

![The Theory: global state handled one at a time versus local events handled all at once, so 100 counters can update together with no nonce queue or shared variable](Assets/unit_13.3.png)

* **Chaining:** a transaction's hash, and therefore the identity of every output it creates, is computable *before submission* (determinism, again). So transaction B can spend an output of transaction A before A confirms: you build the sequence up front and submit in order, removing the usual 10–30 second wait per step.

When many parties want the *same* UTxO at once, they contend for it.

![The Theory: transactions A, B and C have known hashes, so build up front and submit in order with no 10-30 second wait](Assets/unit_13.4.png)

One wins per block. UTxO contention is a named class in the vulnerability taxonomy you audited against in Unit 12 (ID-502), and it comes with named, standard design patterns: fan out state across many UTxOs, batch requests through an aggregator, and put shared read-only data in reference inputs so nobody has to spend it at all.

Two quieter entries from the same taxonomy deserve attention while we are here: a validator that never checks withdrawals can leak its staking rewards to anyone; and a script that locks ada without controlling the staking credential of its own outputs quietly donates its rewards to whoever supplies one (insufficient staking control). Both are rows your audits already check. Scale is an architecture here, which also means it is a design responsibility.

![The Theory: only one transaction wins per block on a contended UTxO (ID-502); mitigate by fanning out, batching via an aggregator or using reference inputs; scale is a design responsibility](Assets/unit_13.5.png)

### Set Piece One, The Domino Run

We build three transactions in a row, each spending an output of the previous one, none of them confirmed yet. The agent pre-computes each hash, feeds the unconfirmed outputs forward, and we submit all three in order, back to back.

Caveats: chained transactions must be **submitted in order** (the node rejects a child whose parent it hasn't seen), and a chain is **not retry-safe**. If one link fails, everything after it must be rebuilt. Chaining is a power tool, labelled as such.

![Set Piece One, The Domino Run: tx1, tx2 and tx3 with pre-computed hashes are submitted back to back in order, but orphans are rejected and one failure rebuilds all; a labelled power tool](Assets/unit_13.6.png)

**STEP-BY-STEP RUNBOOK, the domino run**

*Before you start: funded wallet. Produces: three chained txs whose ids you predicted before submission. Budget: ~25 tADA cycling. Time: ~10 min.*

1. Prompt:

"Build a chain of three dependent transactions, all before submitting anything: tx1 sends 20 test ada to my address; tx2 spends tx1's output; tx3 spends tx2's output. Show me all three pre-computed tx hashes first, then submit them in order (tx1, tx2, tx3) and print the three tx ids."

2. Confirm the printed hashes equal the final tx ids, that's the pre-computation on display.
3. Verify on the explorer: all three land in the same or adjacent blocks; each spends the previous one's output.
4. Say the caveats aloud while it runs: in order, and not retry-safe.

### Set PieceTwo, Rush Hour

Now parallelism. First we fan out: one transaction splits our funds into N separate UTxOs. (Worth pausing to name the scaling shapes you now know: Unit 11's fifty-books transaction *bundled* — fifty assets in a single output; the fan-out is the opposite move — one transaction spreading value across many outputs; and rush hour, coming next, is many transactions at once. Three shapes, one toolkit, no smart contracts.)

![Set Piece Two, Rush Hour: one transaction fans out into N separate UTxOs; three shapes, bundle 50 assets in one output, fan-out one tx to many outputs, and many txs at once](Assets/unit_13.7.png)

Then we fire N independent transactions *simultaneously* — no ordering, no nonce, no queue. All of them land.

On an account-based chain this is exactly the scenario that serializes: N writes to one shared state. Here it is N local events with nothing to fight over. The fan-out step itself is the first contention pattern from the theory above, performed rather than described.

![Rush Hour compared: the account model serialises N writes, while here N local events all land with no ordering, nonce or queue](Assets/unit_13.8.png)

**STEP-BY-STEP RUNBOOK — rush hour**

Produces: one fan-out tx + five parallel txs, all confirmed. Budget: ~55 tADA cycling. Time: ~10 min.*

1. Fan out — prompt: *"Send one transaction splitting 50 test ada into 5 separate UTxOs of 10 at my own address. Print the tx id and the five UTxO references."*
2. Fire in parallel, prompt:

"Build five independent transactions, each spending exactly one of those five UTxOs (send each back to my address). Submit all five as close to simultaneously as possible and print the five tx ids."

3. Verify: all five confirm. No queue, no nonce, no ordering.

## Basho - The Contest, The Anchor, And The Haiku

## Set Piece Three, The Contest

Two transactions, built to spend the *same* UTxO. We submit both, as close to simultaneously as we can manage. This is the contention case on purpose and the point is to see what failure looks like.

One transaction wins and confirms. The other is rejected cleanly, with a clear reason, and **no fee lost**: the ledger's double-spend prevention from Unit 2, experienced from the losing side. Compare the account-model version of this story, where the losing writer often pays for the privilege. Contention on Cardano costs you a retry, not a fee.

![Set Piece Three, The Contest: two transactions contend for one UTxO; one wins and confirms, the loser is rejected cleanly with no fee, costing a retry versus the account model where the loser pays](Assets/unit_13.9.png)

And note what was *absent* while our transactions sat in public view: nobody front-ran them. On mempool-auction chains, an agent building transactions broadcasts its intentions to sandwich bots with every submission; here, determinism gives front-runners nothing to bid on. On Cardano this whole attack economy — the sandwich attacks you met back in sub-unit 12 "Solid foundations?" — is a non-event on the ledger itself. One caveat however: wherever an off-chain actor orders your requests, for example a batcher, ordering trust reappears at that actor, and the checklist's transaction-ordering item asks exactly that question. On-chain, though, your agent can work in the open without being hunted.

Keep the rejected transaction's details. The challenge asks for them as evidence, because a clean failure is itself proof you understand the model.

![The Contest: nobody front-ran them since determinism leaves nothing to bid on, so sandwich attacks are a non-event; a batcher ordering requests is ordering trust, so keep rejections as evidence](Assets/unit_13.10.png)

**STEP-BY-STEP RUNBOOK, the contest**

*Before you start: nothing new. Produces: one winner, one clean rejection message (keep it, it's challenge evidence), one fee paid. Time: ~5 min.*

1. Prompt:

"Pick one specific UTxO from my wallet. Build TWO different transactions that both spend it (different amounts back to my address). Submit both back-to-back. Show me which confirmed and the exact rejection message for the loser, then confirm the wallet paid only one fee."

2. Keep the rejection message, and log it in trails.md  the challenge submits it as evidence.
3. Verify on the explorer: one winner; the loser never existed on-chain; balance shows a single fee. (Footnote for the curious: Dolos' smart mempool performs local phase-1+2 validation and understands chaining.)

### The Anchor, Data You Don't Spend

Scale has a data side too. Not everything on-chain is money in motion; sometimes you want a *fact* pinned down, readable by everyone, spent by no one.

![The Anchor, Data You Don't Spend: a fact pinned down, readable by everyone, spent by no one](Assets/unit_13.11.png)

Two mechanisms do the work. **Reference inputs** (a Vasil-era deliverable) let any transaction read a UTxO's datum without consuming it: this is how oracles publish prices that thousands of contracts read in parallel, with no contention, because reading is not spending.

![The Anchor: one oracle UTxO with a datum is read in parallel by thousands of validators, since reading is not spending and causes no contention](Assets/unit_13.12.png)

One discipline comes with the power: anyone can create a UTxO at any address, including one dressed up to look like an oracle feed. A validator that reads a reference input must therefore authenticate it, usually by checking that the UTxO carries an identifying token only the genuine source could have minted. Reading is not spending, but reading still requires proof of what you are reading; the audit checklist files this under UTxO authentication. And **metadata/datums as anchors** let you commit to a document with a hash.

![The Anchor: a look-alike datum is a threat, while your token locked to your key is genuine; reading still needs proof, per the UTxO authentication checklist item](Assets/unit_13.13.png)

One caveat for when your anchors get more ambitious: a plain hash anchor is only as private as its input is unguessable. Hash a whole document and you are safe; hash a short, guessable value like a name, or a “yes/no”,  and anyone can guess-and-hash until something matches (an enumeration attack). The fix, when you need it, is in Unit 12: a verifiable random function turns the anchor into a value only the key-holder can compute, yet anyone can verify.

![The Anchor: a document's hash anchored on-chain, with a guessable value like Yes/no open to guess-and-hash, fixed by a verifiable random function from Unit 12](Assets/unit_13.14.png)

We demonstrate with our own course artifacts: take the audit notes you kept in Unit 12, hash them locally, and notarize the hash on-chain via UVerify — an open-source Cardano notarization tool (we use its preprod deployment, app.preprod.uverify.io — the anchor, like the stamps, belongs on-chain): the file never leaves your machine; only the hash is anchored in a datum. Then the verification loop: re-hash the file, match it against the anchor, done... no wallet needed to verify. Your audit notes are now tamper-evident, timestamped by the chain that hosted the audit.

![The Anchor with UVerify: audit notes are hashed locally, the file never leaves your machine, the hash is anchored in a datum, and re-hashing to match gives tamper-evident, chain-timestamped proof](Assets/unit_13.15.png)

**STEP-BY-STEP RUNBOOK, the anchor**

*Before you start: audit-notes.md from Unit 12; your haiku drafted (5-7-5). Produces: an on-chain document anchor and stamp 5 of 7. Budget: ~5 tADA + fees (UVerify's first certificate ~2 tADA, about 1 of it a refundable deposit; the 2-tADA stamp). Time: ~15 min.*

1. Hash locally:

```
shasum -a 256 audit-notes.md
```

(The file from Unit 12's runbook. The file itself never leaves your machine.)

2. Primary path — UVerify, click by click: a. Open https://app.preprod.uverify.io — the preprod deployment, matching the network everything else in this course runs on. The landing page offers two buttons: **Verify** and **Create**. Click **Create**. b. On the *Create a Verifiable Trust Certificate* card, stay on the **Upload File** tab and drop `audit-notes.md` into the dashed *"Click to upload or drag and drop"* area. The SHA-256 fingerprint appears instantly, computed in your browser by JavaScript; the file itself is never uploaded. Check it matches your step-1 hash exactly. c. (Optional) skip the template/metadata controls that appear, the default template is a plain notarization, which is all we need. d. Click Use Demo Wallet. The preprod deployment provides a funded wallet for exactly this purpose, so there is nothing to install and nothing to fund. (If you would rather use your own browser wallet, connect it set to preprod — the app refuses a wallet on the wrong network.) e. Click **Create Trust Certificate**. The wallet pop-up appears with the transaction to sign — expect ~2 ada the very first time (it mints your UVerify "user state"; about 1 ada of that is a refundable deposit), and ~0.34 ada for every certificate after that. Approve. f. A message reports the submission ("usually takes about 20 seconds, up to 2 minutes"). When it confirms, click **"Click here to view your certificate"**, a permanent page at `/verify/<hash>/<tx-hash>`. Save that URL; it is your certificate. It shows the notarization date and a **View on Block Explorer** button.
3. Fallback path (fully self-service) — prompt:

"Anchor this document on-chain yourself: build a 2-tADA transaction to my own address with metadata 674 msg ["ANCHOR audit-notes.md", "sha256:<your sha-256 hash>"]. Submit and print the tx id."

Prefer to stay in the terminal? UVerify also ships a Claude skill, so the whole notarisation can be done from a prompt with nothing but a funded wallet: [https://github.com/UVerify-io/uverify-claude-skill#install](https://github.com/UVerify-io/uverify-claude-skill#install)

4. Re-verify. No wallet, no funds, anyone can do it: back on https://app.preprod.uverify.io click **Verify**, drop the file in, and click the **Verify** button. The app re-hashes it locally and checks the chain: green *"You Can Trust the Issuer!"* with the freeze date. Now change one character in a copy of the file and verify that copy: red *"…the content has been altered over time"*. Tamper-evidence in one breath. (Already have the hash? Browse straight to `app.uverify.io/verify/<sha256>`. Fallback-path anchors are checked on the explorer's metadata tab instead.)
5. The Basho stamp... write your 5-7-5 haiku, then prompt:

"Build my Basho stamp: 2 tADA + 1 <your token> to my own address, metadata 674 msg ["BASHO STAMP", "Validators of stone —", "each failed build a lesson learned,", "the chain remembers."]. Submit, print tx id, append 'BASHO: <tx id>#0' to trails.md.”

### The Basho Stamp, The Haiku

In the haiku master's era, the stamp honours the form. Stamp five of seven: a transaction to yourself whose label-674 message is a **haiku you write about the journey so far**: 5-7-5, permanently on-chain plus 1 unit of your token. Seventeen syllables on a ledger that will outlive every server this course was recorded on. Make them count, you will read these three lines again, in a place you cannot yet guess, at the end of the road.

![The Basho Stamp, The Haiku: a 5-7-5 haiku permanently on-chain as a 674 msg plus 1 token, which outlives every server, with Basho added to the era timeline](Assets/unit_13.16.png)

### Your turn, the Basho challenge

1. Run your own domino run: chain three transactions, submit in order
2. Fan out into five UTxOs and land five parallel transactions
3. Stage the contest: double-spend one UTxO on purpose; keep the rejection message and confirm the failed attempt cost nothing. **Submit the rejected transaction's details as part of your evidence**
4. Optional: anchor a document hash via UVerify and verify it by re-hashing
5. Create your **Basho stamp**: your haiku under label 674, with 1 unit of your token. Keep it unspent
6. Check the stamp's tx id is recorded in trails.md — you can now chain and parallelise transactions.

**Optional pair stretch: the atomic swap.** Find a fellow student. Build one transaction in which your wallet sends 1 unit of your token to them and their wallet sends 1 unit of theirs to you... both parties sign the same transaction. No escrow, no router contract, no "I sent mine first": the swap either fully happens or never existed. Prompt to start from: *"Build a two-party atomic swap transaction: my wallet sends 1 <my token> to <their address>, their input sends 1 <their token> to me; produce it partially signed so my counterparty can add their witness and submit."* Trustless trading, demonstrated with two signatures and zero infrastructure.

![The Basho Stamp pipeline: domino run, fan out, contest, UVerify, Basho stamp and trails.md, with an optional pair stretch of an atomic swap, two signatures in one transaction](Assets/unit_13.17.png)

**Key takeaway:** *eUTxO scales by architecture: chained transactions with pre-computed hashes, parallel transactions with nothing to queue for, contention that costs a retry rather than a fee and reference inputs so shared data is read, not fought over.*

![Key takeaway: chaining with pre-computed hashes, parallelism with nothing to queue for, contention as a retry not a fee, and reference inputs that are read, not fought over](Assets/unit_13.18.png)
