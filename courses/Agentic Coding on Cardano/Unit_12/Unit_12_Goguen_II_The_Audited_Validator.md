# Goguen II - The Audited Validator

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Run the full loop for real stakes: specify a validator, direct its generation, audit it, verify it, deploy it
* Read generated Aiken critically: when/is pattern matching, custom Datum/Redeemer types, the ? operator, and tests
* Use the 26-item eUTxO vulnerability checklist — and explain why eUTxO has its own taxonomy
* Lock funds behind your own validator and unlock them — then tell the story of the attacker who forgot to

## Goguen II - The judge takes the bench

Goguen, second visit. The Alonzo upgrade — the courtroom finally gets its judge. Until now every transaction we sent was ruled on by simple checks: signatures, time locks.

![Goguen II, The Audited Validator: the Alonzo upgrade moves from signatures and time locks to code as judge, shown on the era timeline Byron, Shelley, Goguen, Basho, Voltaire, Agentic](Assets/unit_12.1.png)

From today, the judge can be *our* code.

**MYTH:** *"Validator code is a black box."*

By the end of this unit you will have read every line of a validator, audited it against a published checklist, watched its tests run on the same virtual machine the chain uses, and seen it rule on your own money.

![The Judge Takes the Bench: the myth that validator code is a black box is countered by reading every line, auditing it, testing on the chain's VM, and having it rule on your money](Assets/unit_12.2.png)

### The Spec

Everything starts with intent, made precise. The SPEC step of the loop:

Lock test ada at a script address. It may only be claimed by a transaction that (1) is signed by the owner's key, and (2) presents the *name* whose hash was sealed into the datum when the funds were locked. Anything else: rejected.

Notice the personalisation: the datum commits to a hash of *your* name. When the unlock succeeds, it will be your case that the judge approves.

![The Spec: the SPEC stage of intent, spec, generate, audit, verify, for locking test ada claimable only if signed by the owner's key and the sealed name matches; the name's hash is your case](Assets/unit_12.3.png)

### GENERATE. The Paralegal Drafts

We hand the spec to `write-validator`. It consults the pinned Aiken v1.1.24 / stdlib v4 docs (the whole point of Unit 8) and drafts the validator plus its tests.

![GENERATE, The Paralegal Drafts: the write-validator skill takes the spec and pinned docs (Aiken v1.1.23, stdlib v3.1.0) to produce a validator plus tests](Assets/unit_12.4.png)

**STEP-BY-STEP RUNBOOK: Generate** *(prerequisite: Unit 8 setup; work inside the course Aiken project)*

*Before you start: the course Aiken project from Unit 7; your payment key hash (step 1 fetches it). Produces: the generated case_closed draft, read line-by-line. Time: ~10 min.*

1. Get your key hash: *"Print my wallet's payment verification key hash."* Note,  it goes in the datum.
2. GENERATE, prompt:

"Using write-validator: create validators/case_closed.ak. Spec: lock test ada at a script address; it may only be claimed by a transaction that (1) is signed by owner key hash e0fcab5a3e4f3a83b74c1aa1e4e79eb8847acaf9fd0e369cae32effb, and (2) presents in the redeemer the name whose blake2b_256 hash equals the case_file field sealed in the datum. Datum: { owner: VerificationKeyHash, case_file: ByteArray }. Redeemer: { name: ByteArray }. Include tests, including fail tests for a wrong name and for a stranger with the right name."

3. Read the draft top-to-bottom against the five reading-Aiken steps before doing anything else. Note every difference from the reference implementation below, each one is an audit question.

### READING AIKEN, The Skills You Actually Need

Here is the reference implementation of our spec, in full. This is where you learn to read Aiken. It's the one skill this course insists you own, because you sign what the agent drafts:

```aiken
use aiken/collection/list
use aiken/crypto.{VerificationKeyHash, blake2b_256}
use cardano/transaction.{OutputReference, Transaction, placeholder}

/// Who may claim, and the sealed case file they must match
pub type Datum {
  /// The only key allowed to claim the locked funds
  owner: VerificationKeyHash,
  /// Commitment: the hash of the claimant's name
  case_file: ByteArray,
}

pub type Redeemer {
  /// The name whose hash must match the case file
  name: ByteArray,
}

/// The rule the judge applies, as a plain testable function
pub fn can_claim(d: Datum, r: Redeemer, self: Transaction) -> Bool {
  and {
    (blake2b_256(r.name) == d.case_file)?,
    list.has(self.extra_signatories, d.owner)?,
  }
}

validator case_closed {
  spend(
    datum: Option<Datum>,
    redeemer: Redeemer,
    _utxo: OutputReference,
    self: Transaction,
  ) {
    when datum is {
      Some(d) -> can_claim(d, r: redeemer, self: self)
      ///the r: and self: labels just name the arguments at the call site, Aiken lets you label arguments for readability
      None -> False
    }
  }
}

// --- Tests: same file, same virtual machine as on-chain ---

const owner = #"00000000000000000000000000000000000000000000000000000abc"

const stranger = #"00000000000000000000000000000000000000000000000000000def"

fn locked_for(name: ByteArray) -> Datum {
  Datum { owner, case_file: blake2b_256(name) }
}

fn signed_by(key: VerificationKeyHash) -> Transaction {
  Transaction { ..placeholder, extra_signatories: [key] }
}

test right_name_right_signature_claims() {
  can_claim(
    locked_for("Ada Lovelace"),
    Redeemer { name: "Ada Lovelace" },
    signed_by(owner),
  )
}

test wrong_name_cannot_claim() fail {
  can_claim(
    locked_for("Ada Lovelace"),
    Redeemer { name: "Lord Byron" },
    signed_by(owner),
  )
}

test strangers_cannot_claim_even_with_the_name() fail {
  can_claim(
    locked_for("Ada Lovelace"),
    Redeemer { name: "Ada Lovelace" },
    signed_by(stranger),
  )
}
```

Reading it top to bottom. Five things, and you can read most Aiken you will ever meet:

1. **Custom types.** `Datum` and `Redeemer` are named collections of fields, defined with `type`. Objects without methods. The datum is what was pinned to the locked UTxO (Unit 4); the redeemer is the claimant's argument.

![Reading Aiken, skill 1 custom types: code for can_claim and the case_closed spend validator, with datum pinned at lock time and redeemer as the argument](Assets/unit_12.5.png)

2. **The validator block.** Same shape as placeholder.ak from Unit 7, but only the `spend` handler is defined. This judge hears one kind of case. The handler's signature is fixed by the ledger: the optional datum, the redeemer, which UTxO is being spent, and `self` ...the whole transaction, the complete local evidence file (there is no global state to consult; everything the judge may consider is in the case).
3. `when …` **is pattern matching.** The datum arrives as an `Option`. There may not be one. `when datum is { Some(d) -> … None -> False }` reads exactly as it sounds: if the data has this shape, do this; account for every shape. The compiler refuses incomplete matches. Forgetting a case is a compile error, not a mainnet incident. In the agentic era that is a security control, not a convenience: because the compiler forces every possible case to be handled and every type to line up, a whole class of AI-generated mistakes is caught as compile errors while the code is still on your screen, long before anything is deployed or signed.

![Reading Aiken, skills 2 and 3: the validator block handles only spend, self is the whole transaction, and when-is matches Some(d) to the rule and None to False; an incomplete match fails to compile](Assets/unit_12.6.png)

4. **The rule itself.** `and { … }` groups two conditions: the hash of the presented name must equal the sealed `case_file (blake2b_256` — a hash commitment: the chain never learns your name until you choose to reveal it. Remember that everything in a redeemer is public forever, which is exactly why the datum holds only the hash), and the owner's key must be in `extra_signatories`, the transaction's list of signers. Take note of this commitment idea: it is the first rung of an entire privacy ladder. Cardano's ledger ships primitives for a pairing-friendly curve called BLS12-381, and with them validators can check claims about sealed values without the reveal step at all, more in this unit's BLS12-381 aside, a few minutes ahead. The trailing ? on each condition is the trace-if-false operator: when the judge says no, the log says *which* condition failed.

![Reading Aiken, skill 4 the rule itself: blake2b_256(name) must equal case_file so the chain never learns your name, owner must be in extra_signatories, and ? traces failures](Assets/unit_12.7.png)

5. **Tests, including hostile ones.** The rule is extracted into a plain function (`can_claim`) precisely so tests can attack it. Note the pattern: a `placeholder` transaction with only the field under test changed, and `fail` tests that *prove rejection* ...the wrong name loses, the stranger with the right name loses. Tests run on the very VM that runs on-chain, with a memory/CPU bill per test. And when the code is machine-written, the tests are the counter-machine: property tests (`fuzz`) attack the agent's draft with thousands of inputs no human would think to try, and machine-checked proofs (Blaster — released while this course was being written; the full story is a page ahead) sit at the top of the ladder. Mathematics checking what the model wrote. The verification ladder from the theory half was built, it turns out, for exactly this new agentic era.

![Reading Aiken, skill 5 tests: right claim passes, wrong name and stranger both lose, run on the on-chain VM with mem/CPU per test](Assets/unit_12.8.png)

![The verification ladder beside the Aiken test code: Types, then Tests, then Fuzz tests, then Blaster proofs](Assets/unit_12.9.png)

Remember the great thing about AI is that there are no stupid questions. You don't need to feel embarrassed to ask it to slow down and explain anything in more granular detail.

### One Question Before The Audit

Datum and redeemer have been with us since Unit 4, but in this file they stop being vocabulary and become fields you are about to sign off on. If any part of the pairing still feels unsure, spend one question on it before auditing anything:

"Explain datum versus redeemer in Cardano's eUTxO model: who attaches each one, at what point in time, and which one an attacker controls."

`explain-eutxo` picks this up and answers from the pinned model documentation and notice the last clause of the question. The **datum** was fixed when the funds were locked, by whoever locked them; the redeemer arrives later, with the claimant — which makes it the attacker's input of choice. Every condition this validator checks is, one way or another, a defence against a hostile redeemer.

**And notice an absence:** nowhere in that handler signature is a clock.

![One Question Before the Audit: datum is fixed at lock time while the redeemer is the claimant's input that an attacker controls; every condition is a defence, checked via the explain-eutxo skill](Assets/unit_12.10.png)

A validator never sees "now". Determinism forbids it, because "now" changes between evaluations. Time reaches the judge only as the transaction's **validity interval**: the off-chain code declares "this transaction is valid between X and Y", phase-1 checks the claim against the chain, and the validator reasons about the interval's bounds. So when a spec says "claimable after Friday", the code checks a bound, and the transaction must carry the right interval, a two-sided contract between off-chain and on-chain. (The slot-to-wallclock conversion is a classic confusion point. Ask the AI for more details if necessary.)

![One Question Before the Audit: validators never see now; an interval from X to Y is declared off-chain, checked in phase 1, and the judge reasons on the bounds, so After Friday is a bound not a clock](Assets/unit_12.11.png)

### AUDIT, The Checklist At Work

`review-contract` reads the generated draft against a published checklist of **26 documented vulnerability patterns** for Cardano contracts... eUTxO's own taxonomy, maintained from real audits. On screen, the items scroll as the audit walks them: **#1 Double Satisfaction** (does one payment satisfy two scripts?), **#2 Datum Hijacking** (can an attacker plant a crafted datum?), **#4 Missing Signer Checks** — that one our `extra_signatories` condition answers directly.

eUTxO removes whole attack classes, but it has *its own* failure modes, and "the design intuitions developers bring from other ecosystems don't apply." That is why the checklist exists, and why the audit is never skipped, however clean the code looks.

![AUDIT, The Checklist at Work: the review-contract skill applies 26 documented patterns, including Double Satisfaction, Datum Hijacking and Missing Signer Checks, answered by extra_signatories](Assets/unit_12.12.png)

### Some Guarantees Come From Careful Code. Others Come From The Ledger Itself.

Remember Unit 5 where we said the ledger guarantees you inherited no reentrancy, no approval drains, nothing to hijack. The careful-code guarantees are the ones nobody can inherit: they are written, checked, and audited into existence.

![Some Guarantees Come From the Ledger Itself: no reentrancy, drains or hijack are inherited from the ledger, while careful-code guarantees are written, checked and audited into existence](Assets/unit_12.13.png)

Pause for a moment on *why* this audit is even possible at this speed, because it wouldn't be everywhere. A validator is a pure predicate over one transaction: no global state, no other contracts that might call in, nothing outside the evidence file to reason about. That is the most machine-auditable shape code can take. Add a failure-mode list that is *enumerable*, 26 named patterns, and checklist-driven review becomes a job for a machine. Auditing on a global-state chain means reasoning about everything the contract might touch and everything that might touch it; auditing here means reading one function against one list. The same architecture that makes eUTxO formally verifiable makes it agent-auditable... that is not a coincidence, it is the same property twice.

![Ledger guarantees: one transaction feeds a pure predicate with no other contracts and no global state, one function against one list, the most machine-auditable shape, so formally verifiable means agent-auditable](Assets/unit_12.14.png)

### The Research Caught Up, And It Looks Familiar

Don't take the course's word for how this audit should work. A recent academic study (Li et al., "No More Hidden Pitfalls? Exposing Smart Contract Bad Practices with LLM-Powered Hybrid Analysis" (arXiv:2512.15179, [https://arxiv.org/abs/2512.15179](https://arxiv.org/abs/2512.15179))) built exactly this kind of auditor for Ethereum — **SCALM**, an LLM audit framework that grounds the model in a curated knowledge base of documented weaknesses (retrieval-augmented, continuously extended), reasons in verification layers, and reports its findings in a structured format — each finding with a risk score and a suggested fix.

The results: SCALM caught bugs with roughly 93–95% accuracy (measured by F1 score, a standard metric that balances finding real problems against raising false alarms), while the older pattern-matching tools it was tested against managed only 66–78% on the same benchmark. Now look at what you just ran: `review-contract` is a retrieval-grounded model reading your validator against a curated, maintained weakness taxonomy and returning structured findings. The loop this course teaches is where the research field is arriving.

![The Research Caught Up: SCALM (Li et al.) uses a retrieval-augmented weakness knowledge base and layered reasoning, detecting 93-95% versus 66-78% for older tools, matching review-contract's architecture](Assets/unit_12.15.png)

Three details in that paper are worth holding up to the light:

* **Read its catalogue of 47 bad practices** — the marquee entries are reentrancy, delegatecall to untrusted callees, unchecked low-level calls, unprotected upgrades, proxy dependency loops. Recognise the list? These are the attack classes from Units 2 and 5 — the Solidity exploits and wallet drains — seen from the inside. On Cardano, those rows are empty *by construction*, the auditor's burden starts with them already crossed off.
* **Look at its hardest engineering.** The framework must rebuild context before it can judge anything: slicing functions out of contracts, walking call graphs three levels deep, and running a whole "architecture" reasoning layer for cross-contract and proxy risk, all because an EVM function cannot be understood alone. An Aiken validator arrives *pre-sliced*: the handler plus the transaction is the entire universe of relevant context. The same hybrid machinery, pointed at Cardano, starts two layers ahead.
* **Its findings** — ungrounded LLMs missed whole weakness classes outright, and detection quality varied by model. Which is this unit's discipline restated as data: the audit is grounded (the pinned taxonomy), layered (checklist plus tests plus the judge itself), and never skipped.

![The Research Caught Up: 47 bad practices such as reentrancy, delegatecall, unchecked calls and proxy loops are empty on Cardano by construction, since Aiken validators receive the whole context](Assets/unit_12.16.png)

### The Top Of The Ladder Just Arrived

Blaster — proof automation, arrived. IOG's High Assurance team released the full verification stack, open source and usable today. Three pieces with self-explaining names: **Blaster**, the automated theorem prover; **PlutusCoreBlaster**, a complete formalization of Plutus Core in Lean 4 — every builtin function, the execution machine itself, even the cryptographic primitives (SHA-256, Blake2b, the signature schemes); and **CardanoLedgerApiBlaster**, the typed ledger interface across all three Plutus generations.

![The Top of the Ladder Just Arrived: Blaster automated theorem prover, PlutusCoreBlaster (Plutus Core in Lean 4) and CardanoLedgerApiBlaster typed ledger interface, open source and usable today](Assets/unit_12.17.png)

What it means: write the validator in Aiken, or any language; the tools work on the UPLC every language compiles to, import that UPLC into Lean 4, and state the property you actually care about: *"no transaction can ever claim these funds without the owner's signature."* Blaster then does one of two things. It **proves the property**, mathematically, for all possible transactions, not the ones a test suite happened to try. Or it hands you a **concrete counterexample**: an actual, ledger-compliant script context showing precisely the transaction that breaks your contract. Not "this might be unsafe", *here is the attack.*

The demo IOG shipped with the release makes this course's point perfectly. They aimed the stack at a capture-the-flag contract, a deliberately vulnerable practice contract of the kind security researchers train on; specifically the `nft_sell` challenge from Invariant0's public Cardano CTF series — and it automatically produced a **concrete, ledger-valid counterexample transaction demonstrating a double-satisfaction attack**. That is the very pattern sitting at #1 on the checklist `review-contract` you audited against by hand minutes ago; the proof engine had no checklist at all and rediscovered the bug from the mathematics alone. IOG's claim: this is the first time Cardano contracts can be mathematically verified end-to-end, automatically, without a formal-methods specialist driving.

![Aiken compiles to UPLC, then to Lean 4, to prove a property such as no transaction can claim funds without the owner's signature for all transactions, or return a counterexample attack](Assets/unit_12.18.png)

So the ladder now stands complete: **types** catch the shallow mistakes, **tests** attack the likely ones, **the audit** hunts the known patterns, and, when the value at stake justifies it, **a machine proves the property outright**. Machine-written code, machine-checked mathematics.

![Ladder ascending from Types to Tests to Audit to Proof, citing iog.io news (12 May 2026) and the CardanoLedgerApiBlaster SellNFT example](Assets/unit_12.19.png)

**Aside:** the same mathematics, looking at it differently. Blaster proves things about your code. A related set of ledger primitives lets your validator demand proofs from its users. Cardano's Plutus core ships native operations for **BLS12-381**, a "pairing-friendly" elliptic curve, exposed in Aiken under `aiken/crypto/bls12_381`. For the more advanced: a Cardano Foundation [blog](https://cardanofoundation.org/blog/aiken-primitives-explained) tours four protocols built on it, with worked Aiken examples: three from the Foundation's own BLS repository, and an anonymous-credential scheme from a [community project](https://github.com/lambdasistemi/cardano-bbs):

* **BLS signatures** where a whole committee's signatures can be folded into one 96-byte value, verified in one check.
* **Key derivation**, turning passwords and seed material into curve-ready keys. Anything supplied in a redeemer is public forever, so real password handling stays off-chain.
* **Verifiable random functions** (the leader-election lottery mentioned earlier, now available to your contracts …provable randomness for fair mints and fair orderings).
* **BBS+ anonymous credentials**: the community-project scheme of the four, so you can prove "over 18, citizen of Switzerland" while revealing nothing else. The issuer's key sits in a datum, the proof arrives in a redeemer.

![Aside, the same mathematics: BLS signatures for one committee check, key derivation keeping passwords off-chain, verifiable random functions for fair mints, and BBS+ credentials proving over 18 only, with issuer key as datum and proof as redeemer](Assets/unit_12.20.png)

**STEP-BY-STEP RUNBOOK — audit + verify**

*Before you start: the generated draft from the previous runbook. Produces: an audit report by checklist item and a green aiken test run, keep both; Unit 13 notarizes them. Time: ~15 min.*

1. AUDIT, prompt for the report shape the research recommends (structured findings):

"Audit validators/case_closed.ak with review-contract against the 26-item

vulnerability checklist. For every item, report: checked/passed or FINDING; for

findings give the checklist number, the exact lines, a risk score 1–5, why it's

a problem, and the concrete fix."

2. Second pass: the step-back check (a technique straight from the audit literature): pick the two highest-risk areas and prompt:

"For each of your top findings, first state the general security principle at stake in one sentence, then show precisely how the code upholds or violates it." Reasoning from principle down to code catches what pattern-matching misses... if the agent can't name the principle, the finding deserves suspicion.

3. Read the findings on screen; fix anything real, prompt the fix, re-run the audit.
4. VERIFY, run:

```bash
aiken test
```

Expect all tests PASS with mem/CPU columns, including the two fail tests. Save this output, it becomes your audit-notes evidence in Unit 13.

5. Optional: *"Run optimize-validator on case_closed and tell me if any finding is worth applying."*

## Goguen II - Case Closed

### Demo: The Judge Rules On Real (Test) Money

`aiken build` produces the blueprint (plutus.json), the script hash becomes an address, and we:

1. **Lock** — send test ada to the script address, datum carrying the owner key hash and `blake2b_256` of the name. Fee predicted first, build good habits.
2. **Fail on purpose** — attempt the unlock with a wrong name. Phase-1 passes (the filing is well-formed); the *judge* rejects it. One nuance: script execution is exactly why collateral exists, and because we evaluated locally first, we knew this would fail before submitting, so the live version is performed against the local evaluator, not the chain.
3. **Unlock**: redeemer carrying the name, transaction signed by the owner. The judge rules; the funds move. The explorer shows a script-validated spend, *your* case, approved by a predicate you read, audited, and tested. One detail hiding in plain sight: the script address is the hash of the code, so comparing the explorer's script hash with your own plutus.json proves — permissionlessly, cryptographically — which validator guards the funds. On chains where token contracts ship unverified, that comparison is a luxury; here it is a property of addresses.

![Demo, the Judge Rules on Test Money: aiken build yields plutus.json, script hash and address; LOCK with a datum, FAIL ON PURPOSE with a wrong name evaluated locally, then UNLOCK with the right name signed](Assets/unit_12.21.png)

![Demo: the explorer's script hash equals the hash in your plutus.json, showing which validator guards the funds as a property of every address](Assets/unit_12.22.png)

**STEP-BY-STEP RUNBOOK: lock, fail locally, unlock**

*Before you start: audited draft; ~27 tADA free (20 locked, then reclaimed by your unlock, plus the stamp). Produces: lock + unlock txs, audit-notes.md, and stamp 4 of 7. Time: ~20 min.*

1. Build the blueprint:

```bash
aiken build
```

Confirm plutus.json now contains case_closed and its hash.

2. LOCK, prompt:

"From plutus.json, derive the preprod address of case_closed. Lock 20 test ada there with inline datum {{ owner: <your key hash>, case_file: blake2b_256("<Your Name>") }. Predict the fee, submit, print the tx id and the locked UTxO reference." *Trustless check while it confirms:* open the script's address on the explorer and find the script hash it displays; then prompt *"Print the case_closed script hash from plutus.json."* The two must be identical, because a script address IS the hash of its code. You have just verified, trusting nobody, exactly which validator guards these funds. Anyone can run the same check. And in agentic terms this closes the last gap in the loop: the hash match is cryptographic proof that the agent deployed *exactly* the code you audited, supervision you don't have to take on trust.

3. FAIL ON PURPOSE (locally — nothing submitted), prompt:

"Build, but do NOT submit, a transaction spending that locked UTxO with redeemer name="JOHNNY". Evaluate it locally and show me the validator's failure trace." Expected: evaluation fails with the ? trace showing which condition said no.

4. UNLOCK. prompt:

"Now build the real claim: spend the locked UTxO with redeemer name="JOHN", with my key as a required signer. Predict the fee, submit, print the tx id."

5. Verify on the explorer: the unlock tx shows a Plutus script execution… your case, approved.
6. Save your audit trail: *"Write audit-notes.md summarising the spec, the audit findings, the test report, and both tx ids."* (Unit 13 notarizes this file.)
7. The Goguen-II stamp, prompt:

"Build my Goguen-II stamp: 2 tADA + 1 JOHN to my own address, metadata 674 msg ["GOGUEN-II STAMP", "script:<script hash>", "proof:<unlock tx id>"]. Submit, print tx id, append 'GOGUEN2: <tx id>#0' to trails.md."

**MYTH, dispelled with receipts**: the "black box" was: readable in five numbered steps, audited against a public 26-item checklist, tested on the production VM, and deterministic end to end.

![Case Closed: the claim that validator code is a black box is dispelled with receipts, as validators are readable, audited, tested on the VM and deterministic](Assets/unit_12.23.png)

### The Case Study: "DDoS Attacker Sabotages Himself"

June 24–25, 2024 — a real denial-of-service attack on Cardano mainnet: an adversary flooded the network from three wallets with script-stuffed transactions. Stake pool operators saw the pressure; the chain kept validating, with only minor delays.

![Case study, DDoS Attacker Sabotages Himself: during the June 24-25, 2024 mainnet DDoS of script-stuffed transactions, SPOs felt pressure but kept validating with minor delays](Assets/unit_12.24.png)

Developers at Anastasia Labs examined the attacker's transactions and published a finding: his 194 staking scripts were unguarded "always succeed" validators, judges that approve *every* case. Anyone could file against them. So the community did: they deregistered his scripts and reclaimed the deposits, the same refundable 2-ada deposit you paid when you registered your stake key in Unit 10, times 194 — confiscating the attacker's own funds until the attack stopped.

![Case study: Anastasia Labs found 194 staking scripts using unguarded always-succeed validators that approve every case, and reclaimed 388 ada (2 x 194), the attacker's own funds](Assets/unit_12.25.png)

Three takeaways, in ascending order of importance:

1. **An always-**`True` **validator is an open door** now demonstrated on mainnet, at the attacker's expense. Look back at our validator: two conditions, each one there because the spec demanded it. The checklist's first question is always: what does this validator *fail to check*? And notice how contemporary his mistake has become: an unguarded always-succeed validator is exactly what lazily *generated* code looks like. Code you didn't write yourself is code you must read; that was true before AI, and it is the entire game now. And the mirror image of a door locked open is a door welded shut: value sent to a script that no transaction can ever satisfy is not resting. It is gone, forever, with the ledger faithfully guarding the mistake. Locked value is its own class on the checklist. The judge who approves every case and the judge who approves none are both design failures; the second one just keeps the evidence.

![Three Takeaways, number 1: always-true is an open door, so ask what it fails to check; always-succeed is lazily generated code, so read code you didn't write; locked value is welded shut](Assets/unit_12.26.png)

2. **Structural resilience**. The chain validated through the flood; determinism and per-UTxO locality kept the blast radius small.
3. **The ecosystem's response became protocol**. The attack directly motivated a reference-script fee change, recorded in the ledger's own architecture decision records. In the taxonomy you just audited against, this whole episode is class #17, *Cheap Spam*.

![Takeaways 2 and 3: determinism plus locality gave a small blast radius, validated through the flood; the response became protocol via the reference-script fee change and checklist class 17, Cheap Spam](Assets/unit_12.27.png)

Anastasia Labs, the researchers who ended the attack, are the same team behind the audit checklist inside `review-contract`. That checklist comes from their **CF-IBC audit** — a December 2024 security audit of the Cardano Foundation's IBC bridge (IBC, Inter-Blockchain Communication, is the Cosmos ecosystem's standard for moving assets and messages between chains; the CF's implementation connects Cardano to Cosmos chains). The audit produced 38 findings, from informational to critical, and the methodology behind it became the 26-item checklist you used today. It is maintained by people who have done this for real.

![A Production Pattern Born of That Story: Anastasia Labs' December 2024 CF-IBC audit of Cardano-Cosmos chains yielded 38 findings feeding the 26-item review-contract checklist maintained by working auditors](Assets/unit_12.28.png)

**A production pattern born of that story — reference scripts**. The fee change that ended the attack was written up by the ledger engineers as an ADR, an *Architecture Decision Record*, the short public document engineering teams file to record a significant decision and its reasoning. This one is ADR-9, "Changes to the fee calculation due to Reference Scripts," in the Cardano ledger's own repository, and its motivation section cites the June 25th 2024 attack by name. One more thread worth pulling from it: in this unit we took the simple path and shipped the compiled validator inside the spending transaction. Fine for a course, wasteful at scale. Production Cardano deploys the script on-chain **once** and *references* it from every later transaction: smaller transactions, lower fees, one canonical copy. Those referenced scripts had become effectively free to reuse, which is exactly what the attacker weaponised, so ADR-9's remedy was to re-price them: a per-byte fee that climbs in tiers the more reference-script bytes a transaction drags in, plus hard size limits. Further reading: reference scripts (CIP-33, a Vasil deliverable you met earlier).

![ADR-9, Changes to the fee calculation due to Reference Scripts, in cardano-ledger and motivated by the attack: deploy a script once instead of shipping it in every transaction for smaller txs, lower fees, one copy](Assets/unit_12.29.png)

![Per-byte fee for reference scripts climbing in tiers, plus hard size limits, referencing CIP-33 (Vasil)](Assets/unit_12.30.png)

**Stretch challenge (optional, devnet only)**: on a local Yaci DevKit devnet — never preprod, never mainnet — exploit a deliberately double-satisfaction-vulnerable validator we provide, then block the exploit with the UTxO-indexer pattern from `aiken-design-patterns`. Checklist item #1, learned by doing it. Submit the exploit/fix pair as evidence.

![The Goguen-II Stamp: an optional devnet-only stretch using Yaci DevKit to exploit a hole and fix it with the UTxO-indexer pattern, submitting both as evidence for checklist item 1](Assets/unit_12.31.png)

### The Goguen-II Stamp

Stamp four of seven: a transaction to yourself carrying the label-674 message, this one recording your validator's script hash and the unlock tx id, plus 1 unit of your token. Your journal now contains a contract you shipped.

### Your Turn, The Goguen-II Challenge

1. Write the spec in your own words. Your name in the datum commitment
2. Generate with `write-validator`; read every line; note one thing you'd change
3. Audit with `review-contract`; run `aiken test` and keep the mem/CPU report
4. Deploy to preprod: lock, fail the wrong-name claim against the local evaluator, unlock for real
5. Create your **Goguen-II** stamp (script hash + unlock tx id in the message, 1 unit of your token). Keep it unspent
6. Check the stamp's tx id is recorded in trails.md — you can now specify, audit and deploy a validator.

![The Goguen-II Stamp: era progress through Goguen II, a metadata label 674 message stamping script and proof with 1 ticker token, then a journal pipeline of spec, generate, audit and test, deploy, stamp, trails.md](Assets/unit_12.32.png)

**Key takeaway:** *a validator is a pure, deterministic predicate you can read in five steps, audit against 26 published patterns, and test on the production VM before it ever touches funds. The only black box is the one you don't open. Keep your guard up.*

![Key takeaway: read it in five steps, audit against the checklist, test on the production VM, and open the black box](Assets/unit_12.33.png)
