<div align="center">

# web-qa-flow

**Cross-Host Frontend Browser Automation Testing Workflow Plugin & Standalone Agent Skill**

Turn frontend PRDs, prototype links, and acceptance criteria into an auditable, end-to-end QA loop: testability assessment, minimal user gap lists, test plans, role-merged test cases, authorized `ego-browser` execution, four-way flake triage, and evidence-backed defect & summary reports.

[![Version](https://img.shields.io/badge/version-0.0.2-blue.svg)](./plugin.json)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./plugin.json)
[![Hosts](https://img.shields.io/badge/hosts-Antigravity%20%7C%20Claude%20Code%20%7C%20Codex%20%7C%20CodeBuddy-6366f1.svg)](#installation)
[![Browser](https://img.shields.io/badge/runtime-ego--browser-orange.svg)](#installation)

[简体中文](./README.md) · **English**

[Features](#key-features) · [Workflow](#8-stage-closed-loop-workflow) · [Installation](#installation) · [Quick Usage](#quick-usage) · [Artifacts](#artifact-layout-clean-git-workspace) · [Structure](#repository-structure) · [FAQ](#faq)

</div>

---

## Key Features

- **Cross-Host Native Plugin**: Ships with root `plugin.json` plus `.claude-plugin/`, `.codex-plugin/`, and `.codebuddy-plugin/` manifests—natively compatible with `/plugin` installation in **Antigravity (`agy`)**, **Claude Code**, **Codex**, and **CodeBuddy**, while bundling a fully self-contained `skills/web-qa-flow/` skill package.
- **Frontend Engineering Ready**: Built-in frontend testability review, semantic locator & async readiness wait rules (no fragile selectors or blind sleeps), 5 essential frontend test dimensions (form validation, page states, navigation & state persistence, interaction guards, accessibility & layout baselines), and explicit Chromium single-engine boundaries.
- **Safe `ego-browser` Contract**: Strict separation between design and execution; launches the browser only after explicit user authorization; hands off login, 2FA, and CAPTCHA via `handOff()`; records baselines before write operations and restores afterward; forbids unapproved full-profile cache/cookie wipes.
- **Four-Way Flake Triage**: Classifies every failure into Product Defect (`FAIL`), Script/Locator Artifact, Environment/API Block (`BLOCKED`), or Human Block—retesting at most once to verify reproducibility so backend 502s or expired sessions are never misreported as product bugs.
- **Evidence-Backed & Zero Git Pollution**: Strictly separates facts, inferences, plans, and execution evidence—never fabricates `PASS` without evidence. Lightweight Markdown reports live in `.docs/web-qa-flow/`, while heavy scripts and screenshots are stored outside the repo in `~/.web-qa-flow/runs/`.

---

## 8-Stage Closed-Loop Workflow

```mermaid
flowchart LR
    subgraph Design["Design Phase (No Browser Runtime Required)"]
        S0["0. Input Intake"] --> S1["1. Testability Review"]
        S1 --> S2["2. Info Gaps Q-xx"]
        S2 --> S3["3. Test Plan"]
        S3 --> S4["4. Test Cases\n(Role-Merged)"]
    end

    Gate{{"Explicit User Authorization"}}

    subgraph Exec["Execution & Reporting Phase (ego-browser)"]
        S5["5. Browser Run\n(Evidence / JS Errors)"] --> S6["6. 4-Way Triage\nDefects & Observations"]
        S6 --> S7["7. Test Summary Report"]
    end

    S4 --> Gate --> S5
```

| Stage | Core Actions | Output Artifact |
| --- | --- | --- |
| **0–1 Intake & Testability** | Inventory PRDs, prototypes, and ACs; mark unreadable links `NO_ACCESS` without guessing; prioritize frontend automation risks | `00-intake-and-testability.md` |
| **2 Info Gaps (`Q-xx`)** | Ask only the minimal blocking questions (environment URL, viewport, role accounts, write permissions, business thresholds) | `01-open-questions.md` |
| **3 Frontend Test Plan** | Partition automation tiers (`AUTO` / `SEMI_AUTO_HANDOFF` / `MANUAL_ONLY`), define locator/wait strategies & Chromium scope | `02-test-plan.md` |
| **4 Test Case Design** | Cover happy/negative/boundary paths & 5 frontend scenarios; deduplicate multi-role cases with a requirement traceability matrix | `03-test-cases.md` |
| **5 Browser Execution** | Run via `ego-browser` after explicit approval; `handOff()` for login/CAPTCHA; capture snapshots, screenshots, Console/Network logs | `~/.web-qa-flow/runs/<project>/<run-id>/` |
| **6 Triage & Defects** | Apply 4-way triage (`FAIL` / script artifact / `BLOCKED` / human block); produce P0–P3 bug reports & `OBS-xx` observations | `04-defects.md` |
| **7 Test Summary** | Summarize pass rate, automation rate, `handOff` count, baseline restoration checks, residual risks, and release recommendation | `05-test-report.md` |

> See [skills/web-qa-flow/INTRO.md](./skills/web-qa-flow/INTRO.md) and [skills/web-qa-flow/README.md](./skills/web-qa-flow/README.md) for detailed Chinese documentation.

---

## Installation

### Host Compatibility Matrix

| Host | Plugin Manifest | Install Method |
| --- | --- | --- |
| **Antigravity (`agy`)** | `plugin.json` | `agy plugin install` or `/plugin` |
| **Claude Code** | `.claude-plugin/marketplace.json` & `plugin.json` | `/plugin marketplace add` + `/plugin install` |
| **Codex** | `.codex-plugin/plugin.json` | Add repo URL or local path via `/plugin` |
| **CodeBuddy** | `.codebuddy-plugin/plugin.json` | Add repo URL or local path via `/plugin` |
| **Other Agent Tools** | `skills/web-qa-flow/SKILL.md` | Copy the standalone skill folder |

> You may replace `https://github.com/JayCJP/web-qa-flow` below with a local repository path (e.g., `D:/test-blanch/web-qa-flow`).

### 1. Antigravity (`agy`)

Uses root `plugin.json` and automatically loads `skills/web-qa-flow/SKILL.md`:

```bash
agy plugin install https://github.com/JayCJP/web-qa-flow
```

Or run `/plugin` in chat to install this repository.

### 2. Claude Code

Uses `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json`:

```text
/plugin marketplace add https://github.com/JayCJP/web-qa-flow
/plugin install web-qa-flow@web-qa-flow
```

### 3. Codex

Uses `.codex-plugin/plugin.json` (declaring `"skills": "./skills/"`):

- Add the remote repository URL or local path via `/plugin` in Codex to install and enable.

### 4. CodeBuddy

Uses `.codebuddy-plugin/plugin.json` (declaring `"skills": ["./skills/web-qa-flow"]`):

- Add the remote repository URL or local path via `/plugin` in CodeBuddy to install and enable.

### 5. Standalone Skill Copy (Without Plugin System)

Copy `skills/web-qa-flow/` directly into your tool's skills directory:

- **Global**: `~/.claude/skills/`, `~/.codex/skills/`, `~/.codebuddy/skills/`, `~/.gemini/skills/`, `~/.gemini/config/skills/`, or `~/.agents/skills/`
- **Project-level**: `<your-repo>/.agents/skills/web-qa-flow/`, `<your-repo>/.claude/skills/web-qa-flow/`, or `<your-repo>/.cursor/skills/web-qa-flow/`

> [!NOTE]
> **Stages 0–4** (intake, testability assessment, test plan, and test case design) require **no** browser runtime. To execute **Stage 5** (real browser automation), ensure the `ego-browser` Skill / CLI is installed and configured in your host environment.

---

## Quick Usage

### Scenario A: Design & Test Case Generation Only (No Browser Launch)

```text
Use web-qa-flow to assess frontend testability, list minimal open questions (Q-xx), and generate a test plan and deduplicated role-merged test cases from the following PRD and acceptance criteria. Design only—do not launch the browser.
```

### Scenario B: Authorized Automated Execution & Reporting

```text
I authorize web-qa-flow + ego-browser to execute P0–P1 test cases on staging (URL: https://staging.example.com, viewport: 1440x900, reuse existing session or handOff for login, allow read operations and creating/deleting test records under the test account) and produce defect and summary reports.
```

---

## Artifact Layout (Clean Git Workspace)

Lightweight Markdown reports stay inside your workspace while heavy execution scripts and binary evidence are isolated outside Git:

```text
# 1. Lightweight Reports (in workspace: 6 Markdown files + optional exports)
<workspace>/.docs/web-qa-flow/<YYYYMMDD-HHMM>-<feature-slug>/
├── 00-intake-and-testability.md     # Intake & frontend testability assessment (frozen)
├── 01-open-questions.md             # Minimal user info gap list (Q-xx)
├── 02-test-plan.md                  # Frontend test plan (frozen)
├── 03-test-cases.md                 # Role-merged test cases & traceability matrix
├── 04-defects.md                    # 4-way flake triage, BUG reports & OBS-xx observations
├── 05-test-report.md                # Final test summary report
└── exports/                         # Optional exports (CSV / Excel / JSON / Word)

# 2. Heavy Scripts & Evidence (outside Git repo, zero untracked clutter)
~/.web-qa-flow/runs/<project-name>/<YYYYMMDD-HHMM>-<feature-slug>/
├── scripts/                         # Stage 5: per-round ego-browser .mjs scripts
└── evidence/                        # Stage 5: screenshots/, snapshots/, raw/, downloads/, execution-log.json
```

---

## Repository Structure

```text
web-qa-flow/
├── plugin.json                        # Antigravity (agy) & agent-plugins.org manifest
├── .claude-plugin/
│   ├── plugin.json                    # Claude Code plugin manifest
│   └── marketplace.json               # Claude Code Marketplace manifest
├── .codex-plugin/
│   └── plugin.json                    # Codex plugin manifest
├── .codebuddy-plugin/
│   └── plugin.json                    # CodeBuddy plugin manifest
├── README.md                          # Chinese overview & installation guide
├── README.en.md                       # English overview & installation guide
└── skills/
    └── web-qa-flow/                   # Self-contained Skill package (v0.0.2)
        ├── SKILL.md                   # Skill entry point & core constraints
        ├── INTRO.md                   # One-page overview
        ├── README.md                  # Detailed skill documentation
        ├── quick-start.md             # Quick-start guide
        ├── output-formats.md          # Multi-format export specification
        ├── agents/openai.yaml         # OpenAI / Codex metadata
        ├── prompts/web-qa-flow.md     # Full 8-stage execution specification
        ├── references/                # Frontend checklists, ego-browser contract & templates
        ├── examples/                  # Redacted end-to-end sample run
        └── evals/                     # Behavioral regression evaluation cases
```

---

## FAQ

<details>
<summary><strong>1. Can I use web-qa-flow only for test design without running a browser?</strong></summary>

Yes. When you request design-only or omit execution authorization, the skill completes Stages 0–4 and marks execution status as `NOT_RUN` without launching a browser.

</details>

<details>
<summary><strong>2. What if prototype links (e.g., Figma) require login and the agent cannot open them?</strong></summary>

The skill marks inaccessible links as `NO_ACCESS` and prompts you in `01-open-questions.md` (`Q-xx`) to share screenshots, specs, or interaction notes—never fabricating UI behavior.

</details>

<details>
<summary><strong>3. How are login, 2FA, or CAPTCHAs handled during browser execution?</strong></summary>

During `ego-browser` execution, the workflow calls `task.handOff()` so you can complete login or verification directly in the browser before automation resumes. Credentials are never hardcoded and CAPTCHAs are never bypassed.

</details>

<details>
<summary><strong>4. Why aren't backend 502 errors or expired sessions filed as product bugs?</strong></summary>

Stage 6 enforces four-way failure triage: confirmed product defects are marked `FAIL` with full bug reports; environment, API, or test-data blockers are recorded separately as `BLOCKED`; script or locator issues are verified against snapshots and fixed before re-running.

</details>

---

## Further Reading

- [One-Page Intro (INTRO.md)](./skills/web-qa-flow/INTRO.md)
- [Quick-Start Guide (quick-start.md)](./skills/web-qa-flow/quick-start.md)
- [Export Formats (output-formats.md)](./skills/web-qa-flow/output-formats.md)
- [End-to-End Sample Run (sample-run.md)](./skills/web-qa-flow/examples/sample-run.md)

## License

MIT © [caijiepeng](https://github.com/JayCJP)
