<p align="center">
  <a href="https://systemverification.com/">
    <img src=".github/assets/sv-banner.png" alt="System Verification: QA that improves your software, and your business" width="100%">
  </a>
</p>

# Quality Assurance for Agentic Software Development

**A hands-on GAIA 2027 workshop by the [System Verification](https://systemverification.com/) team**

> 🕑 2 hours · 💻 bring your own laptop · 👥 work alone or in groups of 2–3 · 🤖 GitHub Copilot (VS Code) or Claude Code

Coding agents can now implement features, write tests and fix bugs in minutes. That speed comes with new quality risks:

- 🐛 **Hidden logic errors.** Generated code often *looks* right. Small logic mistakes slip past a quick review, pile up over time, and get expensive to fix later.
- 🧶 **Unnecessary complexity.** Agents tend to produce more code than the problem needs, and the codebase becomes harder to read and maintain.
- 🟢 **False confidence.** Generated unit tests can be green, with high coverage, while checking very little. Sometimes they even lock in the bug as the "expected" behavior.

In this workshop you build confidence in agentic workflows by **applying proven software quality principles to AI agents**. You'll see what creates trust, where failures appear, and how a team can assure both **the workflow** and **the software it produces**.

You'll work on **Fika Shop**, a small web shop with real business rules and a few hidden bugs. Your coding agent implements features, writes tests and fixes bugs. Your job is to stay in control of what "correct" means.

---

## 🎯 What you will learn

By the end of the workshop you will be able to:

1. **Write tests from intent, not from the implementation.** Turn a spec into tests *before* the agent writes the code.
2. **Measure test strength, not just coverage.** Use *logic traps* (realistic AI mistakes) and mutation testing to see whether your tests would catch a bug.
3. **Fix bugs safely.** Reproduce the bug with a failing test, make the smallest fix, and keep the test as protection.
4. **Use automated quality gates.** Let CI checks catch complexity, weak tests and missing coverage before a human reviews the code.
5. **Review the reviewer.** Run an agentic code review and decide which findings are real.
6. **Reason about trust.** Use our *Trust Platform* model to separate trust in the workflow from trust in the artifacts.

## 👥 Who is this for?

Developers, testers, QA/test engineers and tech leads who already use, or plan to use, AI coding assistants. You should be comfortable with Git and able to read TypeScript. You don't need to be a TypeScript expert, because the agent does most of the typing.

---

## 🧰 Prerequisites

Please set this up **before the workshop**. It takes about 15 minutes, and there's little time for installs on the day.

| What | Why | Check |
|---|---|---|
| **Node.js 24 or newer** (26 LTS recommended) | Runs the app, tests and quality gates | `node --version` → `v24.x` or higher |
| **Git** | Clone the repo, switch between exercise branches | `git --version` |
| **VS Code** with **GitHub Copilot** (Chat + agent mode) | Your coding agent | Copilot Chat opens, and *Agent* is selectable in the mode picker |
| *or* **Claude Code** | Alternative coding agent | `claude --version` |
| **GitHub account** | Copilot sign-in, optional pull request in Exercise 4 | You can sign in at github.com |

> 💡 **About Copilot plans:** Copilot Free has a low monthly chat limit, and agent workflows can use it up quickly. We recommend Copilot Pro (a free trial is available) or a company Copilot Business/Enterprise seat. If your quota runs out, pair up with someone who still has one.

Other assistants (Cursor and others) also work. The prompts are plain Markdown, but the ready-made agent and skill configs target Copilot and Claude Code.

<details>
<summary><b>Installing Node.js and Git</b></summary>

**macOS / Linux.** We recommend [nvm](https://github.com/nvm-sh/nvm):

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
# restart your terminal, then:
nvm install 26
nvm use 26
```

Git: `brew install git` (macOS) or `sudo apt install git` (Debian/Ubuntu).

**Windows.** Install [nvm-windows](https://github.com/coreybutler/nvm-windows/releases), then run `nvm install 26` and `nvm use 26` in a new terminal. Install Git from [git-scm.com](https://git-scm.com/).

Or download the installers directly from [nodejs.org](https://nodejs.org/) and [git-scm.com](https://git-scm.com/).

</details>

## ⚡ Setup

```bash
git clone https://github.com/system-verification/AI-workshops-SyVe-2027.git
cd AI-workshops-SyVe-2027
npm install
npx playwright install chromium   # browser for the end-to-end smoke test
npm run doctor                    # checks Node, dependencies and the test setup
code .                            # open in VS Code (or start `claude` in this folder)
```

`npm run doctor` should end with **✅ Ready for the workshop**. Then start the shop once to make sure it runs:

```bash
npm run dev                       # Fika Shop on <http://localhost:3000>
```

Log in with `standard_user` / `fika123`.

> 🧯 **Locked-down laptop or broken setup?** Open the repo in **GitHub Codespaces** (*Code → Codespaces → Create codespace on main*). Everything is pre-installed in the dev container.

---

## 🗓️ Agenda

| Time | Block |
|---|---|
| 0:00 | **Intro.** Who we are, an example of AI-generated software nobody QA'd, and the three risks |
| 0:12 | **Setup check and pairing.** Form groups of 1–3 |
| 0:20 | **Exercise 1: Intent first** |
| 0:45 | **Exercise 2: Tighten the tests** |
| 1:05 | **Exercise 3: Bug hunt** |
| 1:22 | **Exercise 4: Quality gates and agentic review** |
| 1:40 | **Demo:** mutation analysis of the tests you generated |
| 1:47 | **Wrap-up.** The Trust Platform, reflections and discussion |

Groups that finish early can continue with **Exercise 5 (extended)** at any point.

## 🤝 How we work

**Driver and Verifier.** In a group, one person *drives*: they prompt the agent and run commands. Another person *verifies*: they own the intent, read the spec, and decide whether the agent's output is actually right. Swap roles for each exercise. If you work alone, you play both roles. Pause and switch hats before you accept any change.

**Ground rules for working with the agent:**

1. **The spec is the source of truth.** Not the code, and not what the agent says it did.
2. **Red before green.** A new test must fail for the right reason before the fix or feature is allowed to make it pass.
3. **Tests or code, never both at once.** Don't let the agent change a test and the code it tests in the same step. That's how bugs get "fixed" by editing the expectation.
4. **You own what you commit.** If you can't explain a change, don't keep it.

Your coding agent knows these rules too: they're in [AGENTS.md](AGENTS.md), together with the skills and agents each exercise uses (`test-intent`, `test-tightener`, `bug-repro`, `qa-review` and the agent squad). They work the same in GitHub Copilot and Claude Code.

**Stuck or behind?** Every exercise has a checkpoint branch, so you can always jump to the start of the next one:

```bash
git stash                         # or commit your work
git switch checkpoint/ex-3        # start Exercise 3 from a clean state
```

---

## 🧪 Exercises

| # | Exercise | Risk addressed | Time |
|---|---|---|---|
| 1 | [**Intent first.** Implement a feature with tests derived from the spec](exercises/exercise-1/README.md) | Hidden logic errors | 25 min |
| 2 | [**Tighten the tests.** Turn green-but-weak tests into tests that catch real mistakes](exercises/exercise-2/README.md) | False confidence | 20 min |
| 3 | [**Bug hunt.** Reproduce customer bug reports with failing tests, then fix them](exercises/exercise-3/README.md) | Hidden logic errors | 17 min |
| 4 | [**Quality gates and agentic review.** Pass the CI gates and triage the AI review](exercises/exercise-4/README.md) | Complexity, false confidence | 18 min |
| 5 | [**Extended (optional):** A) end to end with an agent squad · B) mutation testing · C) guardrails and evals for an AI assistant](exercises/exercise-5/README.md) | All three | open |

▶️ **[Start with Exercise 1](exercises/exercise-1/README.md)**

## 🧭 Useful commands

| Command | What it does |
|---|---|
| `npm run doctor` | Check that your laptop is ready for the workshop |
| `npm run dev` | Start Fika Shop on <http://localhost:3000> |
| `npm test` | Run the unit tests (Vitest) |
| `npm run test:coverage` | Run the unit tests with a coverage report |
| `npm run test:e2e` | Run the end-to-end smoke test (Playwright) |
| `npm run traps` | Check whether your tests catch a set of realistic AI mistakes. Add `-- --feature F1` to check one feature |
| `npm run lint` | Check complexity limits and test hygiene (ESLint) |
| `npm run gates` | Run every CI quality gate locally (add `-- --skip e2e` to skip slow ones) |
| `npm run test:mutation` | Mutation analysis with Stryker (Exercise 5B) |
| `npm run eval` | Evaluate the Fika Assistant (Exercise 5C) |

## 📁 Repository map

```text
src/domain/         Business rules: cart, pricing, checkout (where the bugs live)
src/ui/             The shop's web UI (thin layer on top of src/domain)
src/server/         Dev server and a small JSON API
src/assistant/      Fika Assistant, an AI helper for Exercise 5C (stub or real LLM)
specs/              The shop spec and feature specs: the source of truth
tests/unit/         Unit tests (Vitest). The starter suite is not as good as it looks
tests/e2e/          End-to-end smoke test (Playwright)
tools/              Quality gates, workshop doctor and logic traps (tools/traps is off limits for agents)
evals/              Evaluation cases and graders for the Fika Assistant (Exercise 5C)
exercises/          Step-by-step instructions for each exercise
squad/              Shared blackboard for the agent squad (Exercise 5A)
AGENTS.md           Shared rules for every coding agent (CLAUDE.md for Claude Code)
.github/            Copilot agents, prompts, skills, CI workflow and PR template
.claude/            Claude Code agents, commands and skills
```

---

## 🙏 Credits

- **Fika Shop** and the agent-squad setup come from [devex-ai-qa-workshop](https://github.com/farukeneskilic/devex-ai-qa-workshop) by [@farukeneskilic](https://github.com/farukeneskilic), a member of this workshop team. We reuse and adapt them with permission.
- The workshop format was inspired by the [GAIA 2026 agentic applications workshop](https://github.com/callistaenterprise/gaia-2026-agentic-workshop) by Callista Enterprise.
- Created for the [GAIA Conference](https://www.gaia.fish/) workshops.
- The System Verification name, logo and banner in [.github/assets/](.github/assets/) belong to System Verification. Don't reuse them outside this workshop without permission.

<!-- TODO(team): add facilitator names and a LICENSE file. -->

---

<p align="center">
  <a href="https://systemverification.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/sv-logo-white.svg">
      <img src=".github/assets/sv-logo-navy.svg" alt="System Verification" width="173">
    </picture>
  </a>
  <br>
  <sub>We make AI-built systems trustworthy.</sub>
</p>
