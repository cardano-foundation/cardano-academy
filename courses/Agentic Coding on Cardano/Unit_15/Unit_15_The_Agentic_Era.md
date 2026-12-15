# The Agentic Era

### Learning Objectives

By the end of this unit, you should be able to do the following:

* Scaffold a complete Cardano dApp with the Evolution SDK and wire a wallet connection in minutes
* State the CIP-30 architectural rule — the frontend signs, the backend builds — and show it working
* Write, audit and deploy a validator that reads a token you minted through a reference input
* Build the gathering transaction: one transaction that spends all seven era stamps into a single portfolio UTxO
* Complete your course record and know where the funding ladder starts

## The Agentic Era - The ten-minute dApp

The era the viewer is standing in has no namesake poet yet: it is the **era of agentic coding**: specify intent, direct the agent, audit the result. The final stop belongs to the person watching.

![Agentic era intro: no namesake poet yet, a human and AI agent who specify intent, direct the agent and audit the result, with Agentic highlighted as the last stop on the era road](Assets/unit_15.1.png)

**MYTH:** *"Cardano has no frontend story."*

### Why Evolution SDK

Everything on-chain in this course is built; what remains is the piece your users touch. We build it with the Evolution SDK — pure TypeScript, no dependency on the old serialization libraries, and the highest-level API in the Unit 8 landscape: fewest lines of code to build transactions, and nothing to polyfill or pin in the browser.

![Myth that Cardano has no frontend story, answered by the Evolution SDK: pure TypeScript with no legacy libraries, highest-level API, fewest lines, nothing to polyfill or pin](Assets/unit_15.2.png)

Wallet connection comes from cardano-connect-with-wallet, the Cardano Foundation’s connector from Unit 8. Both are already covered by the pinned docs in cardano-dev-skills, so we practice what Unit 8 preached: the toolkit that wrote your validators drives this final stretch too.

![The Cardano Foundation's cardano-connect-with-wallet connector and a docs library feeding an AI agent, both in the pinned docs](Assets/unit_15.3.png)

### Demo: Scaffold To Signed Transaction

The myth-buster is the clock: scaffold to a working wallet connection in minutes.

1. **Scaffold:** Create a project scaffold with Evolution SDK + Next.js, or hand the scaffold step to the agent (`scaffold-project` skill) so it is not pinned to one vendor's CLI.
2. **Wallet connection:** use cardano-connect-with-wallet — the Cardano Foundation's connector. Drop its button component into the page; the wallet-picker appears, a CIP-30 wallet connects, and its hook hands us the connection. It ships a React build and a framework-agnostic core build, so the same approach works outside React and on mobile: [https://github.com/cardano-foundation/cardano-connect-with-wallet](https://github.com/cardano-foundation/cardano-connect-with-wallet).

![Demo steps 1 and 2: scaffold-project skill scaffolds a React build with framework-agnostic core, then a Connect wallet button links a CIP-30 wallet such as Eternl or Lace](Assets/unit_15.4.png)

3. **Wire in a button:** a click in the browser sends a small payment, built with the Evolution SDK's newTx() builder. (Why not mint? Your Unit 11 policy requires the course wallet's signature, and that key never enters a browser. A dApp that mints needs a policy designed for it; a good stretch exercise for later.)

And as the wallet pop-up appears, the architectural rule of Unit 8 becomes visible reality: **the frontend only signs**. Build and submit on a backend that holds the provider connection; the wallet approves and witnesses; "the dApp never gets private keys — the wallet signs internally." You watch the unsigned transaction go in and the witness come back.

![Demo steps 3 and 4: a button calls newTx to send a payment, the course key never lives in a browser, and the backend builds and submits while the wallet approves and witnesses](Assets/unit_15.5.png)

(One forewarning for your users' benefit: the day a dApp asks your wallet to interact with a *Plutus script*, the wallet will ask to "set collateral" — a few ada earmarked as the phase-2 deposit from the courtroom analogy, forfeited only if an invalid script execution reaches the chain, which for honest users evaluated locally is never. Approve it once, forget it forever. Today's button doesn't need it, payments and native-script mints have no phase 2, but your users will meet it and now you can explain it.)

The CIP-30 boundary is the agent-custody rule this whole course has been practising: **agents draft, humans sign**. The private key never enters the model's context, so the AUDIT gate is enforced by cryptography rather than by anyone's confidence in a model. An ecosystem whose wallet standard already assumes the signer must be shown what they're signing turns out to be uncommonly well prepared for a world where the drafter isn't human.

![Demo steps 5 and 6: forewarning about set collateral (phase-2 deposit, honest users never forfeit, today's button has no phase 2), and the CIP-30 boundary means agents draft, humans sign](Assets/unit_15.6.png)

**STEP-BY-STEP RUNBOOK, the ten-minute dApp**

*Before you start: Node 18+, a browser, and ~57 tADA to spare for the browser wallet (50 sent in step 3, plus the stamp and fees). Produces: a running dApp and stamp 7 of 7, sent by your dApp to the course wallet. Time: ~30 min.*

1. Scaffold:

```bash
npx create-next-app@latest my-course-dapp
```

then cd my-course-dapp && npm install @evolution-sdk/evolution @cardano-foundation/cardano-connect-with-wallet && npm run dev → open [http://localhost:3000](http://localhost:3000).

2. Browser wallet, click-by-click: (a) install the Eternl extension from [https://eternl.io](https://eternl.io) (or Lace from [https://lace.io](https://lace.io)); (b) reuse the browser wallet from Unit 13's UVerify step, or create one now — a separate, throwaway browser wallet; never type the course wallet's mnemonic into a browser; (c) switch it to preprod: in Eternl, the network selector is behind the profile/avatar menu (in Lace: Settings → Network → preprod); confirm the receive address starts addr_test1; (d) fund it: prompt the course agent "Send 50 test ada and 1 JOHN to addr_test1qrj9330ms0fv6mrpqp4txcr57x88z3tngsulavqd88fw2v2x63l9ve7fynv43rzsrrpcgnzl4w8z00qxmusx25saw0xsx3jv93" — the token unit is for stamp seven; every stamp since Goguen carries your currency; (e) back on http://localhost:3000, click the connect button → pick your wallet → approve the connection in the pop-up. Expect: the page shows the connected wallet's address/balance.
3. Wire the button, prompt:

"Add a button to the home page: on click, build a transaction with the Evolution SDK’s newTx() builder sending 5 test ada from the connected wallet to itself, using the Blockfrost preprod provider from .env for fetching/submission; the frontend must only sign via cardano-connect-with-wallet’s useCardano hook. Show the tx id in the UI on success."

4. Click it: the wallet pop-up appears (frontend signs), the tx submits, the id renders. Verify on the explorer. MYTH, answered: scaffold, wallet connection, signed transaction — in one sitting.
5. The Agentic-Era stamp, from the dApp: extend the button (or add a second) so your dApp's connected wallet sends the stamp to the course wallet… simplest: prompt the agent in the course project:

"Build my Agentic-Era stamp from the dApp: have the connected wallet send 2 tADA plus 1 JOHN to the COURSE wallet's address with metadata 674 msg ["AGENTIC-ERA STAMP", "built by my own dApp"]. After it confirms, append 'AGENTIC: <tx id>#0' to trails.md." (The stamp must end up at the course wallet so the gathering transaction can spend it alongside the other six.)

### The Agentic-Era Stamp

Stamp seven of seven: **the first transaction your own dApp built** — label-674 message, 1 unit of your token, sent from the app you just shipped.

![Agentic-era stamp: scaffold, wallet connection and signed transaction in one sitting; all six prior eras lit, 674 msg AGENTIC-ERA STAMP built by my own dApp plus 1 ticker](Assets/unit_15.7.png)

### Your Turn, The Agentic-Era Challenge

1. Scaffold your own app (Next.js + npm install @evolution-sdk/evolution); get the wallet connection working
2. Wire one button that builds a real preprod transaction. A payment or a mint of your token
3. Create your **Agentic-Era stamp** from your own dApp. Keep it unspent
4. Check the stamp's tx id is recorded in trails.md — you can now ship a Cardano dApp.

**Further reading:** the SDK landscape and provider matrix from Unit 8; the seven-phase build pipeline (Evolution architecture docs); the CIP-30/8/95/45 wallet standards; sponsored/gasless transactions and wallet-as-a-service with split keys (Mesh's course, lesson 10). The "no crypto needed to start" on-ramp for your future users; Mesh's free 10-lesson course (Hydra end-to-end included) as follow-on study. Portal Module 6 for all of it.

![Agentic stamp wrap-up: scaffold your app, wire one button, stamp, trails.md, plus further reading on SDK and provider matrix, seven-phase pipeline, CIP-30/8/95/45, gasless tx, Mesh course, Portal Module 6](Assets/unit_15.8.png)

## The Agentic Era · The Proof Another Contract Can Read

MYTH: "An on-chain certificate is just an NFT. A picture you can look at, not a thing you can build on."

Since Unit 11 you have held a token you minted yourself. Here is what you may not have noticed: it is not a row in a database. It is on-chain state — a UTxO in your wallet — and in this sub-unit you will write a validator that reads it without spending it.

![Myth that an on-chain certificate is just an NFT picture: it is a UTxO in your wallet, not a database row, that can be read without spending it](Assets/unit_15.9.png)

First, the anatomy. Your token has a policy id — the hash of the minting policy from Unit 11 — and an asset name. Only that policy could ever have minted it, and that policy required your signature. So a UTxO carrying the token proves two things at once: the mint happened, and it was yours.

So "prove it is you, and prove the token is real" decomposes into exactly two checks, and you already know every tool involved:

**Identity.** The transaction is signed by your payment key. Only your wallet can do that. Recall the custody rule from Unit 8, made visible at the wallet pop-up a few minutes ago: the agent drafts, but signatures stay with you. Here the ledger enforces its cousin: only the holder signs.

**Proof.** The transaction includes the UTxO holding your token as a reference input — the CIP-31 trick from Unit 5: read it, don't spend it. The validator finds it by policy id and asset name, and refuses if it is not there.

![Anatomy of the token UTxO (policy id, asset name): check 1 proves it is you because only the holder signs, check 2 proves the token is real via a CIP-31 reference input, read not spent](Assets/unit_15.10.png)

And remember the rule from Unit 13, when you anchored your audit notes: a validator that reads a reference input must authenticate it. Anyone can create a UTxO with a look-alike datum. Nobody but your minting policy can mint your token, and that policy needed your key. The token is the authentication. This is that principle, no longer as a warning but as a design.

One more thing before you build. This is not a course exercise dressed up as a dApp pattern. It is the dApp pattern.

![A look-alike datum versus your real token and key: the token is the authentication, Unit 13's warning to authenticate the reference input turned into a design](Assets/unit_15.11.png)

Credential and membership systems on Cardano gate exactly this way: a contract lets you through only if a reference input carries a token that nobody but the issuer could have minted. You are about to write the small version of a contract that runs in production today.

![Token gate: holder presents the credential token at a gate that passes them through, powering credential and membership gates that run in production today](Assets/unit_15.12.png)

```aiken
use aiken/collection/list
use aiken/crypto.{VerificationKeyHash}
use cardano/assets.{AssetName, PolicyId, quantity_of}
use cardano/transaction.{OutputReference, Transaction}

validator token_gate(
  owner: VerificationKeyHash,
  policy: PolicyId,
  name: AssetName,
) {
  spend(
    _datum: Option<Data>,
    _redeemer: Data,
    _own_ref: OutputReference,
    self: Transaction,
  ) {
    // Check 1, identity: the owner signed this transaction.
    let signed = list.has(self.extra_signatories, owner)
    // Check 2, proof: some reference input carries the token.
    // Read, not spent — CIP-31.
    let proven =
      list.any(
        self.reference_inputs,
        fn(input) { quantity_of(input.output.value, policy, name) >= 1 },
      )
    signed && proven
  }

  else(_) {
    fail
  }
}
```

*Written against Aiken v1.1.24 / stdlib v4 (aiken/crypto, cardano/assets.quantity_of, Transaction.reference_inputs — checked against the bundled cardano-dev-skills Aiken corpus). Run aiken check on it before recording; the GENERATE prompt below produces the same shape.*

![Reference code for the Aiken validator token_gate (Aiken v1.1.23, stdlib v3.1) requiring the owner's signature and a reference input carrying the token, verified with aiken check](Assets/unit_15.13.png)

Read it the Unit 12 way, five steps, before the runbook. Notice what is absent: no signature check, no hash of a certificate PDF, no oracle. The ledger already holds the facts; the validator just insists on seeing them.

![Reading token_gate in five steps: no signature check on the token, no PDF hash, no oracle; the ledger holds the facts and the validator insists on seeing them](Assets/unit_15.14.png)

**STEP-BY-STEP RUNBOOK — the credential gate**

Before you start: Unit 12 completed (you can read and audit a spend validator); your token from Unit 11, with its policy id and asset name to hand. Produces: a deployed token-gated validator, one failed unlock, one successful unlock, an audit-notes entry. Budget: ~5 tADA locked and recovered + fees. Time: ~40 min.

1. Find your credential. Prompt: "Using query-chain, find the UTxO in my wallet holding my JOHN token from Unit 11. Print its transaction id, output index, and the full Asset ID. This is what the validator will read without spending."
2. GENERATE. Prompt: "Create an Aiken project named cfacademy/token-gate and write a spend validator parameterized by owner (a verification key hash), policy (a policy id) and name (an asset name). It must unlock only when the transaction (1) is signed by owner, and (2) includes a reference input whose value holds at least one unit of policy.name. Include tests for: happy path, missing reference input, look-alike reference input carrying a token under a different policy, and missing signature."
3. AUDIT. Prompt: "Audit this validator with review-contract against the vulnerability checklist; report findings by checklist item number. Then answer: how does this validator authenticate the reference input as my genuine token rather than a look-alike UTxO someone else created? And what stops someone else's transaction from satisfying check 2 with MY token UTxO?" (Sit with that last answer. The reference input is public; the signature is what binds the proof to the person.)
4. VERIFY. aiken check. All tests green, including the two adversarial ones.
5. Deploy and lock. Prompt: "Build the blueprint, apply my parameters — my payment key hash and the policy id of my JOHN token — derive the script address, and lock 5 tADA at it. Print the predicted fee and the tx id."
6. Fail for free. Byron taught you failed submissions cost nothing when your node rejects them locally — and it stays true here. Prompt: "Build an unlock transaction WITHOUT the token reference input and evaluate it locally. Do not submit. Show me the validator's error." Watch your own contract refuse you.
7. Unlock with the token. Prompt: "Build the unlock transaction: spend the locked UTxO, include the UTxO holding my JOHN token as a reference input, and sign with the course wallet. Evaluate it locally, then submit and print the tx id." Verify on the explorer: the token UTxO appears as a reference, unspent, and your 5 tADA comes home.
8. Append the run to trails.md and the look-alike answer from step 3 to audit-notes.md.

Teachable moment — this time, catch yourself doing it. If a question already formed at "CIP-31" back in the theory, the habit from Unit 9 has done its work; here is the one to ask. Prompt explain-cip: "Why did CIP-31 make reference inputs read-only instead of letting many transactions spend the same UTxO? What would happen to my credential UTxO if every dApp that checked it had to spend it?" The answer is Unit 13's concurrency lesson, arriving from the other direction.

Your turn: the credential challenge

* Re-parameterize the gate for a different token — mint a second one, or use a friend's policy id
* Deploy, run the doomed unlock, then the real one
* Optional stretch: swap the check for "any token under my policy" — a gate for "anyone I have ever issued to". One line changes; the meaning changes entirely. Note in audit-notes.md what else you would want to check before shipping that version
* Check the unlock tx id is recorded in trails.md — you can now validate against on-chain state you do not spend.

*Under an hour; a few ada in fees, and everything you lock comes back with the unlock.*

![Credential Challenge: re-parameterise, doomed then real transaction, stretch to any token, trails.md; one line changes the meaning, note what else you'd check, under an hour and a few ada](Assets/unit_15.15.png)

**Key takeaway:** *A certificate you can look at is a record; a certificate a validator can check is infrastructure, and on Cardano the difference is one reference input.*

![Credential takeaways: you look at it and it's a record, a validator checks it and it's infrastructure, the difference being one reference input](Assets/unit_15.16.png)

## The Era Gathering

### The Payoff

Seven units, seven stamps, each one a UTxO you were told to keep unspent. Here is why.

**One transaction spends all seven stamps as inputs:** the Byron genesis message, the Shelley stamp recording your delegation, both Goguen stamps carrying your token, the Basho haiku, the Voltaire stamp recording your vote, and the Agentic-Era stamp your own dApp built. Its output: a single **portfolio UTxO**, whose metadata lists every proof transaction id of the course.

Hand anyone the gathering transaction's id and they can walk your entire journey backwards on any explorer, every claim verifiable. (Those ~1–2 ada each stamp has been holding? The min-UTxO deposits from Unit 9: they gather here too, refunded into the portfolio. The stamps were never dust; they were escrow on your own progress.)

![Era Gathering: seven era stamps (Byron to Agentic) converge into one transaction producing a portfolio UTxO with a 674 message of proof ids, deposits refunded, your journey walked backwards](Assets/unit_15.17.png)

And quietly, it is a final exam in disguise. Building the gathering transaction requires: multi-input construction (Byron), a notarized delegation (Shelley), moving self-minted assets (Goguen), metadata done correctly (Basho), a governance-active key (Voltaire) — built, if you take the full path, with your own off-chain code (the Agentic Era). Every skill of the course, in one transaction.

And that sentence is itself a USP most chains cannot utter: on Cardano, one atomic transaction can move ada and tokens, mint an NFT, carry certificates and votes, attach metadata, and satisfy validators — simultaneously, with no router contract stitching calls together. Either all of it happens or none of it ever existed. The gathering transaction isn't just your final exam; it's the composability argument, submitted as evidence.

![Era Gathering as a final exam: multi-input construction, notarized delegation, self-minted assets, correct metadata, governance-active key and off-chain code, using ada, tokens, mint, certificates, votes, metadata and validators in one all-or-nothing tx with no router contract](Assets/unit_15.18.png)

**STEP-BY-STEP RUNBOOK — the era gathering**

*Before you start: all seven stamps present and unspent in trails.md — the roll call in step 1 verifies this. Produces: the gathering transaction — your portfolio, holding every proof id from the course. Time: ~15 min.*

1. Roll call, prompt: "Read trails.md and verify all seven stamp UTxOs are still unspent, listing each with its metadata label." Expect: BYRON, SHELLEY, GOGUEN1, GOGUEN2, BASHO, VOLTAIRE, AGENTIC.
2. The gathering transaction, prompt:

"Build ONE transaction that spends all seven stamp UTxOs from trails.md as inputs (add a wallet UTxO for fees if needed), producing a single output to my address that carries all the stamp tokens and metadata label 674 listing: my course completion message, and all seven proof tx ids. Predict the fee, show me the full transaction summary for approval, then submit and print the gathering tx id."

3. Verify on the explorer: seven inputs, one portfolio output holding your token units, metadata listing every proof id. Walk one proof backwards on the explorer to feel the audit trail work.
4. Optional: notarize a portfolio.md (listing everything) via the Unit 13 anchor runbook.
5. That is the last transaction you will build in this course. Open it in the explorer one more time: seven inputs, one output, and in its metadata every proof id you collected on the way. Walk one of them backwards — pick the haiku — and watch the ledger hand you back something you wrote in Unit 13.

![The last transaction: seven era inputs flow into one output carrying every proof id (byron, shelley, goguen-1, goguen-2, basho, voltaire, agentic), the haiku handed back](Assets/unit_15.19.png)

**Now tidy the record.** Prompt:

"Format trails.md into its final form: one line per transaction in the order I made them, each with the unit, what it was, the transaction id and the fee, and the gathering transaction last." Read it top to bottom. Every line is something you did on a public network, and every id in it can be checked by anyone. That file is your course record.

![trails.md, your course record: one line per transaction with unit, description, tx id and fee, from Unit 9 first transaction to the Unit 15 Era Gathering, every line checkable by anyone](Assets/unit_15.20.png)

**Expected end-state:** trails.md shows all seven stamps consumed by one gathering tx id; the portfolio UTxO holds your token units; trails.md reads as a complete course transcript, from the first faucet grant to the gathering.

### Where Your Record Takes You, The Closing Card

| **Program** | **Stage** |
|---|---|
| **Project Catalyst** | Bootstrap an MVP — community funding for new builders |
| **CF Cardano Accelerator Program (CAP)** | Early-stage cohorts |
| **Draper Dragon Orion Fund** | Acceleration & investment |
| **Cardano Builder DAO** | Traction-based funding |
| **Treasury withdrawals** | Scale — the billion-ada treasury from Unit 14, via governance |

Your portfolio: specs, audit notes (notarized), and a chain of transaction ids ending in a credential, is exactly the evidence these programs want to see.

**FINAL Key takeaway:** *"Cardano is the chain that's hard to build on" said the myth in Unit 1. You have: sent deterministic transactions, delegated stake, minted your own currency, shipped an audited validator, chained and parallelised, voted, and built a dApp. Your evidence is on-chain, gathered in one transaction, listed in one file. Case closed.*

![Case closed on the Unit 1 myth that Cardano is hard to build on: deterministic, delegated, currency, audited, chained, voted and a dApp, all checked off](Assets/unit_15.21.png)
