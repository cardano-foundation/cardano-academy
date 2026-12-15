# Voltaire - Governance

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Name the three governance bodies and what each one checks and the seven kinds of governance action
* Explain why governance matters to a developer: the parameters your code depends on are vote-controlled
* Register as a DRep (or delegate your voting power) and cast a vote on a real preprod governance action
* Leave the Voltaire stamp, signed by the key that just voted

## Voltaire - The Chain That Argues With Itself

Voltaire — the philosopher who prized criticism, open argument, and institutions that survive their founders. The final shipped era carries his name because that is what it added: a constitution, elected representatives, and a treasury...argument, institutionalized. The last stop on the shipped road.

![Voltaire era intro: open argument, a constitution, elected representatives and a treasury, with Voltaire highlighted on the era road](Assets/unit_14.1.png)

**MYTH:** *"Blockchain governance is theater."*

The skeptic's version goes: token voting is decoration; insiders decide everything; nothing binding ever happens on-chain. Cardano's answer is a running system, and by the end of this unit you will have used it.

![Myth that blockchain governance is theater (token voting is decoration, insiders decide, nothing binding on-chain) answered by Cardano's running system](Assets/unit_14.2.png)

From the dev portal, the fact that shapes everything else: **"governance actions are ordinary on-chain transactions."** The same wallets, the same builders, the same fee formula, the same explorer — everything you've used for six units. Registering to vote is a certificate, like Unit 10's delegation. Voting is a transaction, like Unit 9's payment. There is no separate governance system bolted on; the ledger governs itself with its own primitives.

![Governance actions are ordinary on-chain transactions: same wallets, builders, fee formula and explorer; registering is a certificate, voting is a transaction, the ledger governs itself](Assets/unit_14.3.png)

### Three Bodies, Checks And Balances

CIP-1694 distributes power so no single group decides alone:

* **DReps (Delegated Representatives)**, the primary voice of ada holders. Anyone can register as a DRep, or delegate their voting power to one. That includes you, in about twenty minutes.
* **SPOs (Stake Pool Operators)**, the ~3,000 from Unit 10, voting on specific action types: hard forks, and security-relevant parameters.
* **The Constitutional Committee (CC)**, a constitutional court, not a decision-maker on merit: it checks that actions comply with the Cardano Constitution. And a fact the ecosystem earned in September 2025: the committee is **community-elected**.

![CIP-1694 three bodies, no single group decides alone: DReps (voice of ada holders), SPOs (about 3,000, hard forks and parameters), Constitutional Committee (a court, community-elected Sept 2025)](Assets/unit_14.4.png)

### Seven Kinds Of Argument

Every proposal is one of seven action types — from motions of no-confidence and committee updates, through protocol-parameter changes and hard-fork initiations, to treasury withdrawals, constitutional changes, and non-binding info actions. Each type needs its own combination of bodies and thresholds to pass, and each follows the same lifecycle: **live** (bodies vote, for a fixed number of epochs) → **ratified** (thresholds met) → **enacted** (at the next epoch boundary) → or **expired**. Deposits, the running theme of this course, appear again: proposing an action locks a deposit, returned when the action leaves the live state. A forward-looking note for those thinking about scalability: the BLS aggregation from Unit 12 is exactly the kind of cryptography that lets thousands of votes compress into a single verifiable signature. This is the research direction for voting at ecosystem scale.

![Seven governance action types: no-confidence, committee update, parameter change, hard-fork initiation, treasury withdrawal, constitutional change, info action; live to ratified to enacted or expired, with a returned deposit](Assets/unit_14.5.png)

### Why A Developer Should Care

Three reasons, increasingly personal:

1. **The parameters your code depends on are vote-controlled.** Remember Unit 9's fee constants: a and b? Protocol parameters. Execution-unit budgets, transaction size limits, min-UTxO: all of it governable.
2. **The treasury funds development.** Over a billion ada, allocated by governance vote. A direct, on-chain funding path you can propose into: this is where the course's closing funding ladder begins.
3. **It demonstrably works.** The proof is under your feet: **protocol version 11, "Van Rossem", the very protocol version this course runs on, was itself enacted by an on-chain vote.** The chain you have been using all course is the product of the process you are about to join. The portal's summary line: "a level of decentralized decision-making with no web2 parallel."

![Why developers care: vote-controlled parameters (a and b, ExUnits, size limits, min-UTxO), a treasury over 1,000,000,000 ada allocated by vote, and PV11 Van Rossem enacted by vote](Assets/unit_14.6.png)

## Voltaire - Have Your Say

### Demo: Register, Delegate, Vote

Three moves, all ordinary transactions, all driven by `governance-guide`:

1. **Register as a DRep.** A registration certificate with a refundable deposit. 500 ada this time (test ada; the faucet covers it comfortably). Notice the deposit ladder this course has climbed: 2 ada to register a stake key, 500 to become a DRep... skin in the game, always returned when you step back. An optional CIP-119 anchor says who you are.
2. **Delegate voting power.** Voting power follows stake, so we point our wallet's voting power at our new DRep….ourselves. Governance-capable wallets speak CIP-95, an optional extension to the CIP-30 standard you know from Unit 8 — not every wallet implements it, so check before you delegate.
3. **Vote.** We pick a live preprod governance action, read it, and cast a vote — yes, no, or abstain — with a transaction. The explorer shows it; governance tooling tallies it. Our stake, counted.

![Governance demo in three ordinary transactions: register as a DRep (500 ada refundable deposit, optional CIP-119 anchor), delegate to our own DRep (CIP-95), vote yes, no or abstain on a live action](Assets/unit_14.7.png)

**STEP-BY-STEP RUNBOOK** *(prerequisite: Unit 8 setup; ~510 test ada available)*

*Before you start: ~512 tADA free (500 = refundable DRep deposit, plus the stamp). Produces: your DRep id, a real vote, and stamp 6 of 7. Time: ~20 min, plus whatever reading the governance action deserves.*

1. Register as a DRep, prompt:

"Register me as a DRep on preprod (500 tADA refundable deposit, no anchor). Print the predicted fee, submit, print the tx id and my DRep id."

2. Delegate voting power to yourself, prompt:

"Delegate my wallet's voting power to my own DRep id. Submit and print the tx id." (Wallet UIs do this via CIP-95; our agent does it with a vote-delegation certificate.)

3. Find a live action, click-by-click: (a) open [https://preprod.gov.tools](https://preprod.gov.tools); (b) open *Governance actions*; (c) filter/scan for actions still in their voting window (info actions are the safe pick: non-binding, always votable); (d) open one, read it (e) copy its **Governance Action ID** from the action page (`gov_action1…`, or the `txid#index` form... either works with the agent). *(Fallback if nothing is live at recording time: delegate your voting power to a predefined option — always-abstain or no-confidence — record that tx as your participation proof, and cast the real vote when the next action opens.)*
4. Vote, prompt:

"As my DRep, cast a Yes vote on governance action gov_action1xgsxd6pn85en3pv29k0afl06qn22khteauqzkg5kvdg587krefusqpkquns, with a one-line rationale in the anchor if supported. Submit and print the vote tx id.”

5. Verify: the action's page on gov.tools lists your DRep among the voters; the explorer shows the vote transaction.
6. The Voltaire stamp, prompt:

"Build my Voltaire stamp: 2 tADA + 1 JOHN to my own address, metadata 674 msg ["VOLTAIRE STAMP", "action:<gov action id>", "proof:<vote tx id>"]. Submit, print tx id, append 'VOLTAIRE: <tx id>#0' to trails.md."

**Expected end-state:** a registered DRep id (500 tADA held, refundable on retirement), your vote visible on the action's gov.tools page, and six of seven stamps in trails.md.

**MYTH, answered:** nothing in that demo was theater. The registration bound a deposit; the vote was a transaction with a fee, a signature, and a permanent record; and the protocol version underneath it all exists because enough such votes said yes.

![Myth answered: governance is not theater in that demo, a deposit was bound, a fee, signature and record were created, and enactment came through votes](Assets/unit_14.8.png)

### The Voltaire Stamp

Stamp six of seven: a transaction to yourself, label-674 message naming the governance action you voted on (or the DRep you delegated to) and the vote transaction's id, plus 1 unit of your token — **the permanent record that your keys just took part in governing a blockchain.**

![Voltaire stamp: six of seven era boxes lit, a vote-linked transfer with 674 msg VOLTAIRE STAMP, action and proof plus 1 ticker; your keys took part in governing](Assets/unit_14.9.png)

### Your Turn, The Voltaire Challenge

Two paths:

* **Minimum path:** delegate your preprod wallet's voting power to a DRep of your choice (or to a predefined option), and record the delegation tx.
* **Full path:** register as a DRep (500 test-ada refundable deposit), delegate your own voting power to yourself, and cast a vote on a live preprod action.

Then, either way:

1. Create your **Voltaire stamp**: label-674 message naming your action/DRep + the participation tx id, 1 unit of your token. Keep it unspent
2. Check the stamp's tx id is recorded in trails.md — you can now vote on-chain.

![Voltaire Challenge: minimum path is delegating to a DRep, full path is register, self-delegate and vote, then the Voltaire stamp and trails.md](Assets/unit_14.10.png)

**Key takeaway:** *Cardano governance is transactions, not theater: three elected-and-delegated bodies, seven action types with binding thresholds, a billion-ada treasury, and the protocol version this course runs on was itself enacted by a vote.*

![Voltaire takeaways: three bodies elected and delegated, seven action types with binding thresholds, a billion-ada treasury, and this protocol version enacted by a vote](Assets/unit_14.11.png)
