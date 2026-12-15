# Getting Started With Aiken

## Learning Objectives

By the end of this unit, you should be able to do the following:

* Install Aiken and get set up with the VSCode editor
* Create an Aiken project and understand its folder structure
* Run the everyday Aiken commands: check, test, build, docs
* Describe, at a high level, what makes Aiken different from a language like Solidity — and know where the deep dive lives (aiken-lang.org)

## Aiken: Getting Started

We claimed it only takes minutes to get started with Aiken, so let's put this theory to the test! As I'm on a Mac, I'm installing using the homebrew package manager…

```bash
brew install aiken-lang/tap/aikup
```

Not on Homebrew? The official installer works natively on both macOS and Linux, which ship curl by default:

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://install.aiken-lang.org | shclea
```

On any platform with Node.js installed, you can instead use npm:

```bash
npm install -g @aiken-lang/aikup
```

This command installs aikup, a basic cross-platform utility tool to download and manage Aiken across multiple versions and enable seamless one-click upgrades. Once installed, we can just run:

```
aikup
```

![Aiken: Getting Started, with three ways to install the aikup installer: Homebrew on macOS, the official curl installer for macOS and Linux, and npm on any platform with Node.js](Assets/unit_7.1.png)

aikup runs on its own, installing the latest version available. If we want, we can also install specific versions by specifying a version number. To review different commands available, run `aikup --help`. Check you have the latest version by running:

```bash
aiken --version
```

At the time of recording, that prints `aiken v1.1.24` — you may see something newer. If your terminal answers command not found, or reports an older version, aikup's install directory is not on your PATH. Add it once by putting export `PATH=~$/.aiken/bin:$PATH` in your shell profile (`~/.zshrc` on a Mac), open a new terminal, and check again.

![Using aikup to install Aiken versions, verifying with aiken --version (v1.1.23), and a fix for command not found by adding the .aiken/bin directory to PATH](Assets/unit_7.2.png)

### Language Server

The aiken command-line comes with a built-in language server. As mentioned earlier, plugins for popular editors provide syntax highlighting, code completion and auto-formatting. We'll use VSCode for this course.

![Language Server: the Aiken language server provides syntax highlighting, code completion and auto-formatting inside VS Code](Assets/unit_7.3.png)

### Creating A Project

Let's create our first project. Use `aiken new cfacademy/cfaiken` to create the scaffolding for a new project. We can follow instructions in the newly generated README.md at the root of the project. The folder structure should look like this:

```
.
├── README.md
├── aiken.toml
├── env
├── lib
└── validators
    └── placeholder.ak
```

Aiken projects split the source code into two categories: library code and application code. Library code goes in the lib folder; application code — meaning the on-chain validators — goes in the validators folder. Notice `aiken new` has already put something in there: placeholder.ak, a ready-made validator skeleton. We'll open and review it shortly.

![Creating a Project: aiken new generates a folder tree with README.md, aiken.toml, env, lib for library code and validators holding the placeholder.ak skeleton](Assets/unit_7.4.png)

### Common Commands

Let's familiarise ourselves with some common commands. We can first run `aiken check` to check everything locally first. Note this only type-checks a project and runs tests. Since v1.1.22 you can also type `aiken test` — it is an alias of `aiken check`, and it reads more naturally when what you mean is "run my tests".

`aiken check` supports flags that allow you to run more specific tests — for example `aiken check -m placeholder` runs only tests inside that module, and the `-e` flag forces an exact name match.

Next, `aiken build` compiles the project. When we run it, the compiler generates a CIP-0057 Plutus blueprint as a plutus.json file in the root folder of our project. This is the interoperable document we mentioned earlier: a summary of the project containing the compiled code for each validator, plus their corresponding hash digests that can be used to construct addresses. The blueprint is framework-agnostic so it enables interoperability between tools.

If your project grows more complex, `aiken docs` generates HTML documentation from types, type annotations and comments.

That's enough for now — you have seen every command this course will use.

![Common Commands: aiken check runs types and tests, aiken test is an alias, aiken build writes plutus.json (CIP-0057 blueprint), and aiken docs generates HTML docs](Assets/unit_7.5.png)

### Configuration

At the root level of the project, there should be an aiken.toml file with all the metadata about the project, including the dependencies required by it. Here is the file `aiken new` just generated:

```
name = "cfacademy/cfaiken"
version = "0.0.0"
compiler = "v1.1.24"
plutus = "v3"
license = "Apache-2.0"
description = "Aiken contracts for project 'cfacademy/cfaiken'"

[repository]
user = "cfacademy"
project = "cfaiken"
platform = "github"

[[dependencies]]
name = "aiken-lang/stdlib"
version = "v3.1.0"
source = "github"

[config]
```

Two lines are worth a comment. The `compiler` field pins the Aiken version the project expects, and `plutus = "v3"` selects the Plutus ledger language the compiled validators target. Both are written for you by `aiken new` — you rarely touch them, but now you know what they mean.

![Configuration: aiken.toml with the compiler field pinning the Aiken version and plutus = v3 selecting the ledger language highlighted](Assets/unit_7.6.png)

The name follows {organisation}/{repository}. The [repository] section is optional information used in generated documentation. Avoid editing the dependency list by hand — `aiken packages` manages it.

![Configuration: aiken.toml with the name field highlighted, meaning organisation/repository](Assets/unit_7.7.png)

![Configuration: the optional repository section in aiken.toml is highlighted, used by aiken docs](Assets/unit_7.8.png)

The one dependency already listed is the standard library, stdlib — common functions and data-structures needed for most validators, pinned at the time of recording to v3.1.0. Alongside it, every project automatically gets the prelude (the bare minimum set of functions, constructors and modules) and the builtin module, which exposes useful builtin functions from Plutus Core. When we ran `aiken check`, any dependencies needed were downloaded for us. One more thing before we move on: we have not written a single line of code, yet the validators folder is not empty. Let's read what aiken new left for us.

![Configuration: the dependencies section lists the aiken-lang/stdlib v3.1.0 package, managed with aiken packages, alongside the prelude and builtin modules](Assets/unit_7.9.png)

## Aiken At A glance

### Your First Validator Is Already Written

Open validators/placeholder.ak — `aiken new` wrote it for us:

```aiken
use cardano/address.{Credential}
use cardano/assets.{PolicyId}
use cardano/certificate.{Certificate}
use cardano/governance.{ProposalProcedure, Voter}
use cardano/transaction.{Transaction, OutputReference}

validator placeholder {
  mint(_redeemer: Data, _policy_id: PolicyId, _self: Transaction) {
    todo @"mint logic goes here"
  }

  spend(_datum: Option<Data>, _redeemer: Data, _utxo: OutputReference, _self: Transaction) {
    todo @"spend logic goes here"
  }

  withdraw(_redeemer: Data, _account: Credential, _self: Transaction) {
    todo @"withdraw logic goes here"
  }

  publish(_redeemer: Data, _certificate: Certificate, _self: Transaction) {
    todo @"publish logic goes here"
  }

  vote(_redeemer: Data, _voter: Voter, _self: Transaction) {
    todo @"vote logic goes here"
  }

  propose(_redeemer: Data, _proposal: ProposalProcedure, _self: Transaction) {
    todo @"propose logic goes here"
  }
}
```

Look at what you can already read. Remember the handlers in Unit 4? There they are: one handler per purpose — mint, spend, withdraw, publish, vote, propose — the six things a validator can be asked to judge. Each handler is a predicate: it will answer True or False, nothing else. The `todo` keyword marks unfinished logic.

![Your First Validator Is Already Written: placeholder.ak with one handler per purpose (mint, spend, withdraw, publish, vote, propose), each returning True or False](Assets/unit_7.10.png)

The compiler prints a friendly warning for every todo so nothing half-built slips through to a build unnoticed. And the datum and redeemer you met in Unit 4 appear right in the spend handler's signature.

![The placeholder validator with the spend handler highlighted, showing datum and redeemer in its signature and todo producing a compiler warning](Assets/unit_7.11.png)

You will not be filling this file in by hand. In the next unit we change how we work: you'll describe what a validator should do, an AI agent drafts the Aiken, and your job becomes reading code like this critically — and later in the course, auditing it properly.

![Your First Validator Is Already Written: you describe the intent, the agent drafts the validator, you read it critically, and later audit it](Assets/unit_7.12.png)

### What Makes Aiken, Aiken

A few design choices explain everything you just saw:

* **It's a small language, on purpose.** Aiken aims for simplicity: no higher-kinded types, no typeclasses — a purpose-built language for writing on-chain predicates, not a general-purpose language. Smaller language, less to learn, less to get wrong, and easier for tools (and auditors) to analyse.
* **One binary does everything.** The compiler, the test runner, the formatter (`aiken fmt`), the documentation generator and the language server all ship in the single aiken binary you installed a few minutes ago. There is no toolchain to assemble.
* **Tests are native, and honest.** Tests are written in the language itself and run on the same virtual machine that executes validators on-chain, with a memory and CPU report — the "ExUnits" you will later pay for on-chain — for every test, so benchmarking is built in too.
* **It compiles straight to UPLC.** No Haskell in the middle. Aiken source becomes Untyped Plutus Core, the only language the chain actually runs.

![What Makes Aiken, Aiken: a small language with no higher-kinded types or typeclasses, one binary for compile, test, fmt, docs and lsp, native tests on the on-chain VM, compiling straight to UPLC](Assets/unit_7.13.png)

### The View From Solidity

If you're coming from Ethereum, here is the whole developer experience in one table. The depth behind each row was covered in earlier units:

|  | **Solidity** | **Aiken** |
|---|---|---|
| Language scope | General-purpose contract language (inheritance, delegatecall, mutable storage) | Small predicate language: pure functions judging a transaction |
| Toolchain | Assembled by you (Hardhat/Foundry, linters, test frameworks) | One binary: compile, test, format, docs, language server |
| Testing | External frameworks, separate VM | Built in, same VM as on-chain, mem/CPU report per test |
| Costs | Gas market — estimate, optimise, and still pay on failure | Deterministic ExUnits — known before you submit (Unit 6) |
| Security surface | Reentrancy, approval drains, delegatecall hijacks (Sub-Unit 12's ‘Solid Foundations?’) | Whole classes structurally absent — logic errors remain your job |

The right-hand column is why this course spends its remaining time on *what you build* rather than *how to fight the tooling*.

### Where The Deep Dive Lives

This course gives you exactly as much Aiken as you need to direct and audit an agent. When you want the full language — every type, every operator, every stdlib module — the reference is aiken-lang.org: the Language Tour for syntax, the stdlib documentation, and [Awesome Aiken](https://github.com/aiken-lang/awesome-aiken) for real-world projects to read. When an agent hands you a line you don't recognise, that's where you look it up. We'll practice exactly that skill in Unit 12.

![Where the Deep Dive Lives: aiken-lang.org offers the Language Tour for syntax, stdlib documentation and Awesome Aiken real projects, with agent practice in Unit 12](Assets/unit_7.14.png)

## Questions

1\. Which of the following commands installs the latest version available of Aiken?\
A) aiken install -I\
B) hello aiken world\
C) aiken-lang install\
**D) aikup**

2\. The tool used to generate HTML documentation for Aiken projects is?\
A) aiken check\
B) aiken build\
**C) aiken docs**\
D) aiken fmt

3\. The folder where application code is stored in an Aiken project is?\
A) lib\
**B) validators**\
C) config\
D) src

4\. Which file contains metadata about the project, including dependencies?\
A) README.md\
**B) aiken.toml**\
C) plutus.json\
D) validators.txt

5\. What is the standard library in Aiken called?\
**A) stdlib**\
B) prelude\
C) builtins\
D) core

6\. What language does Aiken compile to for on-chain execution?\
A) Haskell\
B) Plutus Tx\
**C) Untyped Plutus Core (UPLC)**\
D) Rust

7\. Which of the following ships inside the single aiken binary?\
A) Only the compiler\
**B) Compiler, test runner, formatter, docs generator and language server**\
C) A wallet\
D) A blockchain node

8\. Aiken tests run on…\
A) A simplified simulator\
**B) The same virtual machine that runs validators on-chain**\
C) The Ethereum Virtual Machine\
D) They don't run locally

9\. How many handler purposes can a validator define (as generated in placeholder.ak)?\
A) One\
B) Two\
**C) Six — mint, spend, withdraw, publish, vote, propose**\
D) Unlimited

10\. Where should you go for the full Aiken language reference?\
A) Stack Overflow\
**B) aiken-lang.org**\
C) The Solidity docs\
D) This course covers everything
