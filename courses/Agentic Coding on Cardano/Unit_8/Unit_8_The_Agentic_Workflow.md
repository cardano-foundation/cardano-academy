# The Agentic Workflow

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Describe what off-chain code does and name the main SDKs, data providers, and the CIP-30 wallet standard
* Explain how smart-contract development has shifted to specifying intent and auditing generated code
* Explain the stale-training-data problem and how pinning current docs to an agent fixes it
* Set up an AI coding agent with cardano-dev-skills and run the full loop: intent → spec → generate → audit → verify

## The Other Half: Off-Chain

Here's a fact that surprises newcomers: the validator you saw in the last unit — the judge — is usually the smallest part of a dApp. Most of your application lives off-chain: the code that builds transactions, queries the chain, and talks to wallets. The judge only rules on cases; someone has to draft them.

### What Off-Chain Code Actually Does

Three jobs, and you already know the shape of the first from Unit 4's validation sub-unit:

1. **Build and submit transactions** — construct the transaction, evaluate it locally (remember determinism: you know the fee and the outcome *before* you submit), have it signed, submit it.
2. **Query the chain** — read UTxOs, addresses, assets, and history. Your code needs eyes on the ledger.
3. **Connect wallets** — let users approve and sign without ever handing over their keys.

![The Other Half, Off-Chain: most of the application builds, evaluates, signs and submits transactions, queries UTxOs, assets and history, and connects wallets, while on-chain acts as the judge](Assets/unit_8.1.png)

### The SDKs

You don't do any of this by hand; you pick an SDK in your language. Four cover almost everyone:

| **SDK** | **Language** | **Level** |
|---|---|---|
| **Evolution SDK** | TypeScript | Highest-level API — fewest lines of code; pure TypeScript, so no serialization-lib workarounds or module pinning |
| **Mesh SDK** | TypeScript/JS | Transaction-builder API (`MeshTxBuilder`); broad feature coverage and extensive guides |
| **PyCardano** | Python | Python backends and scripting |
| **cardano-client-lib** | Java | JVM projects, fine-grained control |

Lower-level libraries exist too (cardano-js-sdk, the Cardano Serialization Lib) for when you need to hand-roll bytes, most projects never do. TypeScript, JavaScript and Rust are the ecosystem's most-used off-chain languages, and this course's final build uses the Evolution SDK.

![The SDKs: Evolution SDK (highest-level API, used for this course's final build), Mesh SDK (tx-builder API), PyCardano (Python backends) and cardano-client-lib (JVM), above lower-level libraries](Assets/unit_8.2.png)

### The Providers

SDKs need a data source. Two philosophies:

* **Hosted: Blockfrost** — sign up, get an API key, free tier of 50,000 requests/day; the fastest start. **Koios** — community-run, works without a key.
* **Self-hosted:** Ogmios + Kupo as a pair (real-time chain access + fast UTxO lookups against your own node); Yaci Store, which exposes a Blockfrost-compatible API and can run as a library, a scoped indexer, or against a remote node — with the same data completeness as db-sync or Blockfrost; or Dolos, a lightweight Rust data node. Your infrastructure, your rules, no third party.

Start hosted, move self-hosted when traffic or sovereignty demands it. That's the standard path.

![The Providers: hosted Blockfrost (API key, free tier) and Koios (community-run, no key) versus self-hosted Ogmios plus Kupo, Yaci Store (Blockfrost-compatible API) and Dolos (lightweight Rust data node)](Assets/unit_8.3.png)

### The Wallets

Browser wallets (Eternl, Lace and friends) all speak the same core standard: CIP-30. They differ in which optional extensions they support on top of it — governance, for instance, is one such extension rather than part of the core. It defines exactly what a dApp may ask of a wallet — read addresses, request a signature — and one thing it may never do: see your private keys. The dApp sends an unsigned transaction in; the wallet signs internally and hands a signed transaction back. Frontend signs, backend builds. It becomes very real in the final unit when you wire a wallet button into your own app.

![The Wallets: Eternl and Lace follow CIP-30, receiving unsigned transactions from a dApp and returning signed ones; dApps may request addresses or signatures but never see private keys](Assets/unit_8.4.png)

This sub-unit is deliberately theory-only. Every one of these tools appears live later in the course — the era journey uses them in every demo, and the final unit builds a working dApp with the Evolution SDK. Further reading: Developer Portal Module 6.

![The Wallets: a chain of blocks labelled live in every era demo, with the final unit as an Evolution SDK dApp and further material in Developer Portal Module 6](Assets/unit_8.5.png)

## The Shift: Programming By Intent

Something changed in how software gets written, and smart contracts are no exception. In 2026, developers increasingly don't hand-write every line — *they specify* intent to an AI coding agent, then direct, audit, and verify what it produces. This unit is where the course changes gear from how Cardano works to how you'll actually build on it. So here is the question to hold for the next three sub-units: if an agent writes the code... what exactly is left for you? The answer, it turns out, is the important part.

![The Shift, Programming by Intent: you specify intent, the agent produces code, and your remaining role is to direct, audit and verify](Assets/unit_8.6.png)

### The Loop

The working rhythm has five steps, and you'll see them on screen for the rest of the course:

**INTENT → SPEC → GENERATE → AUDIT → VERIFY**

* **Intent:** what you want, in one sentence. "Lock funds that only Alice can claim after Friday."
* **Spec:** intent made precise — the datum, the redeemer, the exact conditions, the edge cases. This is the step where you do the thinking; a vague spec produces confident nonsense.
* **Generate:** the agent drafts the Aiken (and later, the off-chain code).

![The Loop: intent, spec, generate, audit, verify, illustrated by Lock funds that only Alice can claim after Friday, made precise as datum, redeemer, conditions and edge cases](Assets/unit_8.7.png)

* **Audit:** you read it, line by line, against the spec. The agent drafts; you remain the author of record. Picture a courtroom: the paralegal prepares the filing, but the lawyer signs it. Keep that courtroom in mind; this course will argue in it from here to graduation.
* **Verify:** the compiler, the tests, and the benchmarks have the final word. aiken check is the gate no code passes around.

![The Loop as paralegal and lawyer: the paralegal prepares, the lawyer signs, and aiken check is the gate with the final word](Assets/unit_8.8.png)

### Why The Agent Needs Supervision

Two honest warnings, both of which you will see live shortly.

First, **training data goes stale**. Models learn from a snapshot; Cardano's tooling moves on. A concrete example from this very course's toolchain: Aiken's standard library v3 changed how intervals and several collection functions work — code that was idiomatic under v2 *no longer compiles* under v3. An agent whose training ended before that change will confidently write yesterday's Aiken. The compiler catches it; better still is preventing it.

![Why the Agent Needs Supervision, reason 1: model training data goes stale, so code using the older stdlib v2 does not compile against stdlib v3](Assets/unit_8.9.png)

Second, **plausible is not correct**. Generated code can compile, pass a shallow read, and still miss a security check or over-engineer a simple predicate into eighty lines. And don't file bloat under "cosmetic": the audit study you'll meet in Unit 12 catalogues twelve *quality-related* bad practices — duplication, dead code, needless complexity — alongside the exploitable ones, for a reason its authors state plainly: bad practices that aren't vulnerabilities still elevate the risk of them. Every needless line is audit surface. Short, boring code is a security posture. This is why AUDIT and VERIFY carry real weight in the loop — they are not ceremony — and why the security half of this course teaches you what to look for.

![Why the Agent Needs Supervision, reason 2: plausible is not correct, since code can compile and read fine yet hide a bug, and duplication, dead code and needless complexity add audit surface](Assets/unit_8.10.png)

### Why This Chain, For This Workflow

Across the industry, 2023 tallied 464 blockchain security incidents and roughly \$2.5 billion in losses; by 2025 the incident count had halved to 200, yet losses climbed to roughly \$2.9 billion — a single event, the \$1.46 billion Bybit exchange hack, accounting for half. Fewer, bigger, worse. That is the water agentic development swims in.

![Bar chart: 464 incidents and 2.50B dollars lost in 2023 versus 200 incidents and 2.90B lost in 2025, including the 1.46B Bybit hack; fewer, bigger, worse (SlowMist)](Assets/unit_8.11.png)

Agentic development has a failure profile — and Cardano's architecture happens to answer it point by point:

* **Your agent's failures are free.** Deterministic local evaluation means generated code is exercised in a zero-cost sandbox before anything is at stake. On a gas chain, testing AI output costs money and its worst failures surface mid-execution, after fees are committed. Here, the agent gets to be wrong as often as it needs to be, for nothing.
* **The gate cannot be charmed.** `aiken check` is deterministic and entirely indifferent to how confident the model sounded. A machine wrote the code; a machine that cannot be persuaded judges it.
* **Whole categories of AI mistake are unrepresentable.** An agent cannot hallucinate a reentrancy bug or an approval drain into existence here, because the mechanisms those bugs need do not exist. What remains, the mistakes an agent *can* make, is an enumerable list and Unit 12 has the checklist for it.
* **The language was shrunk on purpose** partly so analysis tools can be built on top of it. Less language is also less for a model to get wrong.

![Why This Chain, for This Workflow: failures are free, aiken check cannot be charmed by agent confidence, whole mistake classes cannot exist, and a deliberately small language leaves less to get wrong](Assets/unit_8.12.png)

### The Agent Threat Model

Agents also *add* risks, and this course would rather name them than hope you don't notice. Four that matter, each with the mitigation you are already using:

| **New risk** | **The standing answer** |
|---|---|
| Overtrust — plausible code, confidently wrong | The AUDIT and VERIFY gates are non-negotiable; nothing deploys unread |
| Stale knowledge — yesterday's Aiken | Pinned, weekly-refreshed sources (`cardano-dev-skills`) consulted before training data |
| Wrong network — mainnet by accident | The `addr_test1` check from the ground rules. Everything in this course is on preprod; an addr1 address is always a mistake |
| Key exposure — a wallet in the model's hands | The mnemonic is gitignored and never enters a browser; the agent drafts, but signatures stay with you |

Security in the agentic era isn't a feature you buy; it's an architecture plus a discipline. Cardano supplies the architecture. This course drills the discipline.

None of this diminishes the shift. It changes what the skill is: less typing, more specifying and judging. The judgment is the part that can't be delegated — and it's the part this course trains.

## Your Toolkit: Cardano-Dev-Skills

### The Fix For Stale Training Data

The previous sub-unit ended on a problem: agents confidently writing yesterday's code. The fix is to hand the agent current, authoritative context — and Cardano has a standard way to do it. The Developer Portal's own recommendation is **cardano-dev-skills**, an open-source plugin from the Cardano Foundation that bundles:

* **Developer skills** for common workflows: writing validators, building transactions, governance, optimization, debugging
* **Bundled documentation** pulled from active Cardano projects, refreshed weekly
* **Hooks** that make the agent consult the bundled context before falling back on its training data

![Your Toolkit, cardano-dev-skills: agents trained on yesterday's code are supplemented by developer skills, docs refreshed weekly, and hooks that consult pinned docs first](Assets/unit_8.13.png)

### Getting Set Up (Three Commands)

We use Claude Code in this course; the workflow generalises to any capable agent. Setup, exactly as the portal [documents](https://developers.cardano.org/docs/developers/curriculum/start-building/ai-assisted-development/#add-it-to-your-agent) it:

```
/plugin marketplace add cardano-foundation/cardano-dev-skills

/plugin install cardano-dev-skills@cardano-dev-skills
```

Then, once per project:

```
/cardano-context
```

That second command wires a directive into the project so the agent checks the pinned Cardano sources first, every time. That's it, your agent now answers from current documentation instead of guessing from memory. And that design choice is now a measured result, not a preference: recent smart-contract audit research found that retrieval-grounding the model in a curated, updated knowledge base is what separates high-detection auditors from raw prompting (more on that study in Unit 12, where you'll run its architecture yourself). This setup is also the ecosystem's official front door for AI:

![Getting Set Up: two plugin commands in Claude Code and /cardano-context once per project, so the agent reads pinned Cardano sources first and retrieval-grounded auditors detect more](Assets/unit_8.14.png)

https://cardano.org/ai/ carries these same install instructions and places them in the bigger picture — Cardano as the trust layer for an emerging agent economy: decentralized identity, agent-to-agent payments via the x402 standard, Hydra-speed settlement. The course you are taking is one corner of that map.

![Getting Set Up: cardano.org/ai resources covering identity, x402 payments and Hydra settlement for AI agents](Assets/unit_8.15.png)

### Fifteen Skills, One Loop

The plugin ships fifteen skills. You don't memorise them. You ask for what you want and the right one triggers, but see how they map onto the loop from before:

| **Loop stage** | **Skills** |
|---|---|
| GENERATE | scaffold-project · write-validator · design-token |
| AUDIT | review-contract |
| VERIFY | optimize-validator · debug-transaction |
| Off-chain | build-transaction · query-chain · connect-wallet |
| Support | explain-eutxo · explain-cip · suggest-tooling · setup-devnet · governance-guide · cardano-context |

One worth flagging now: **review-contract** carries a Cardano-native vulnerability checklist — the audit step of the loop, encoded as a skill.

### The Full Loop, Live

In one unbroken take:

1. **Spec:** a small validator, specified in plain language
2. **Generate:** the agent drafts it (write-validator consults the pinned Aiken v1.1.24 / stdlib v4 docs)
3. **Audit:** we read the draft against the spec, including the moment where the agent gets something wrong, and we catch it
4. **Verify:** `aiken check` — tests and execution-unit report
5. **Deploy:** to preprod, a real network, and we watch it work

**STEP-BY-STEP RUNBOOK — one-time course setup + the full loop** *(exact terminal output and tx ids vary; every later unit assumes the one-time setup, Parts A and B, steps 1–7 are done)*

### Ground Rules for Every Runbook in This Course (read once, they apply everywhere)

Seven rules. None of them are decoration. Each one will, at some point in the next eight units, save your demo.

* **Log everything.** Right after setup, tell the agent: "After every on-chain action in this course, append one line to trails.md: date, what we did, the exact prompt, the tx id, and the fee." That one file is your course record. It opens with your course wallet's preprod address and, by the last unit, holds every transaction you made beneath it, in order — and it is what you submit to the Cardano Academy Practicum at the end.
* **Waiting is normal.** Preprod blocks arrive roughly every 20 seconds; a submitted transaction typically confirms in 20 seconds–2 minutes. After any submission, prompt: *"Wait for confirmation and print the block height."* Don't re-submit while waiting.
* **When anything fails:** paste the complete error message to the agent and add "use *debug-transaction to explain this and propose the fix*." Do not improvise around errors, diagnosing them is part of the course.
* Check the balance whenever unsure: *"Print the wallet balance and list its UTxOs, marking any that are in trails.md"*
* **Budget:** one faucet grant (~10,000 test ada) covers every exercise with room to spare. Peak commitment is ~600 tADA (the refundable 500 DRep deposit, the 20 temporarily locked in Unit 12, and working funds); everything else is fees of roughly 0.2 tADA each. No real ada is needed at any point in this course.
* **Amounts are suggestions.** 10/25/20/50 tADA are chosen to read well on screen; any sensible values work, the challenge explicitly wants *your* values.
* **One network, throughout.** Every exercise in this course runs on preprod, where mistakes are free and the test ada costs nothing. Every address you use should begin addr_test1. If an address beginning addr1 ever appears, stop: that is the live network, and nothing in this course belongs there

### Part A — The Toolkit (One-Time, ~15 minutes)

1. Install the coding agent (we use Claude Code):

```bash
npm install -g @anthropic-ai/claude-code
```

Then, in a new folder for the course (`mkdir cardano-course && cd cardano-course`), start it with `claude` and log in when prompted.

2. Add the skills plugin — type into Claude Code, exactly:

```
/plugin marketplace add cardano-foundation/cardano-dev-skills

/plugin install cardano-dev-skills@cardano-dev-skills
```

3. Wire the project context (once per project):

```
/cardano-context
```

Verify: the project's CLAUDE.md now contains the Cardano directive block.

4. Install Aiken (as in Unit 7): `brew install aiken-lang/tap/aikup` (or `npm install -g @aiken-lang/aikup`), then `aikup`, then `aiken --version` → expect v1.1.24 or newer. If the command is not found, or reports an older version, add `aikup‘s` directory to your PATH: `put export PATH= $~/.aiken/bin:$PATH` in your shell profile (`~/.zshrc` on a Mac), open a new terminal, and check again.

### Part B — Provider Key + Course Wallet (One-Time, ~10 minutes)

5. Get a free data-provider key — click-by-click: (a) create an account at [https://blockfrost.io](https://blockfrost.io); (b) on the dashboard, *Add project*; (c) name it `cardano-course`, network **Cardano preprod** — the network choice is the part people get wrong; (d) copy the project id (it starts with `preprod`); Then tell the agent:

"Create a .env file with BLOCKFROST_PROJECT_ID=<preprod project id>, and add .env to .gitignore." Expect: `.env` created, `.gitignore` updated. *(Keyless alternative: skip Blockfrost entirely and tell the agent to use Koios* `preprod` *and* `mainnet` *providers — no signup.)*

6. Create the course wallet — prompt the agent verbatim:

"Set up an off-chain workspace using Evolution SDK (npm install @evolution-sdk/evolution) with a Blockfrost preprod provider read from .env. Generate a new wallet: save the mnemonic to wallet/mnemonic.txt (gitignored), derive the preprod base address, and print it. Never print the mnemonic to the terminal — write it only to that file. Also create trails.md with this wallet's preprod address on its first line, under the heading 'Course wallet', and add a rule to this project's CLAUDE.md: 'Never spend UTxOs listed in trails.md when selecting inputs.'”

Open trails.md. The first line should read **Course wallet: addr_test1…**, matching the address the agent just printed. That line is the header of your course record: every transaction below it was made by this wallet, and anyone reading the file later can check each one against the chain themselves. Do not change it once the faucet has paid out.

7. Fund it — click-by-click: (a) open [https://docs.cardano.org/cardano-testnets/tools/faucet](https://docs.cardano.org/cardano-testnets/tools/faucet); (b) *Environment:* **Preprod** — not Preview, they are different networks with different faucets; (c) *Action:* receive test ada; (d) paste the address the agent printed; (e) complete the captcha and *Request* funds. Expect: the page shows a delivery tx hash, and ~10,000 test ada lands within a minute or two. Watch the balance turn over from zero — that arriving number is your first contact with a live Cardano network, and every demo in the rest of the course spends from this moment. (f) Verify both ways: prompt *"Print the wallet balance"* AND open https://preprod.cardanoscan.io/address/<your address> — same number, two witnesses. *(The faucet is rate-limited to roughly one request per day per address — one grant covers the whole course. Return the test ada via the faucet page's return address when the course is done.)*

### Part C — The Full Loop, Live (The Demo)

Everything Units 1–6 built in theory — determinism, handlers, blueprints, the courtroom — is about to run for real, in one take. An empty folder to a script-validated spend on a public network, in a single sitting.

8. GENERATE — prompt:

"Create a tiny Aiken project named cfacademy/loop-demo and write a validator that only allows spending when the transaction is signed by my wallet's payment key hash. Include tests."

9. AUDIT — read the draft; then prompt: *"Audit this validator with review-contract against the vulnerability checklist; report findings by checklist item number."* Fix anything ‘live’
10. VERIFY — run aiken check (or aiken test): expect PASS lines with mem/CPU columns, 0 errors.
11. DEPLOY & PROVE — prompt:

"Build the blueprint with aiken build, derive the script address, lock 5 test ada at it, then unlock it with a transaction signed by my key. Print the predicted fee before each submission and both tx ids.”

12. Verify both transactions on [https://preprod.cardanoscan.io](https://preprod.cardanoscan.io) — the unlock page shows a script-validated spend.

**Expected end-state:** agent + plugin + Aiken installed; `.env, wallet/mnemonic.txt` (gitignored) and `trails.md` in place, with your preprod address on its first line; wallet holding ~10,000 tADA minus two small fees; one validator deployed, locked, and unlocked.

Notice what you did *not* need: years of Haskell, a hand-assembled toolchain, or an encyclopedic memory of stdlib. You needed a clear spec and a critical eye. That's the workflow for everything that follows.

### Your Turn

Before the next unit: complete the runbook's Parts A and B: agent, plugin, `/cardano-context`, Aiken, provider key, wallet, faucet grant — then ask the agent to scaffold an Aiken project and make `aiken check` pass. Only free faucet funds involved, under an hour. Every demo from here on assumes this toolkit is at your side.

![Your Turn: no years of Haskell, hand-built toolchain or memorised stdlib needed, just a clear spec and a critical eye; checklist of agent, plugin, cardano-context, Aiken, provider key, wallet and faucet](Assets/unit_8.16.png)

One last pointer: the toolkit's bundled documentation already covers the Evolution SDK, so the same agent that writes your validators will drive the dApp build in the final unit — nothing extra to install.

![Your Turn: the agent builds a dApp, with Evolution SDK docs already bundled](Assets/unit_8.17.png)

## Questions

1\. Where does most of a dApp's code live in the Cardano ecosystem?\
A) In the validator\
**B) Off-chain**\
C) In the wallet\
D) In the block producer

2\. In the Cardano ecosystem, which TypeScript SDK offers the highest-level API?\
**A) Evolution SDK**\
B) cardano-client-lib\
C) Cardano Serialization Lib\
D) PyCardano

3\. What does CIP-30 forbid a dApp from ever accessing?\
A) The user's address\
**B) The wallet's private keys**\
C) The transaction fee\
D) The chain tip

4\. Which pair of self-hosted tools is commonly run together against your own node?\
A) Blockfrost + Koios\
**B) Ogmios + Kupo**\
C) Mesh + React\
D) aikup + aiken

5\. Why can you know a transaction's fee before submitting it?\
A) The wallet estimates it\
B) Fees are averaged daily\
**C) Deterministic evaluation — the outcome is computable locally**\
D) You can't; fees fluctuate

6\. In the intent-based loop, which step is where the human does the most thinking?\
A) Generate\
**B) Spec**\
C) Submit\
D) None — the agent does everything

7\. What is the "stale training data" problem?\
A) Agents forget conversations\
**B) Models learn from a snapshot while the toolchain keeps moving, so they can generate outdated code**\
C) Old wallets stop working\
D) Testnets reset

8\. What has the final word on whether generated code is acceptable?\
A) The agent's confidence\
B) The user's intuition\
**C) The compiler, tests, and audit — aiken check is a non-negotiable gate**\
D) A vote

9\. Generated code that compiles is…\
A) Safe to deploy\
**B) Not necessarily correct — it can still miss checks or over-engineer; audit remains essential**\
C) Formally verified\
D) Automatically tested

10\. In the courtroom analogy, the AI agent is the…\
A) Judge\
B) Defendant\
**C) Paralegal...it drafts, while you remain the author of record**\
D) Jury

11\. What problem does cardano-dev-skills primarily solve?\
A) Slow compile times\
**B) Stale training data — it pins current, authoritative docs for the agent**\
C) High transaction fees\
D) Wallet compatibility

12\. How often is the plugin's bundled documentation refreshed?\
A) Never\
B) Yearly\
**C) Weekly, from upstream project repositories**\
D) Only on major releases

13\. Which skill encodes the AUDIT step of the loop?\
A) write-validator\
**B) review-contract**\
C) build-transaction\
D) setup-devnet

14\. What does running /cardano-context in a project do?\
**A) Wires a directive so the agent consults the pinned Cardano sources before its training data**\
B) Deploys a contract\
C) Creates a wallet\
D) Downloads the blockchain

15\. In the live demo, what catches the agent's mistake?\
A) Nothing — agents don't make mistakes\
**B) The audit and verify steps — human review plus aiken check**\
C) The blockchain rejects it\
D) The wallet
