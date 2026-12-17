# AI QA Engineer · Claude Code workspace

**An AI QA engineer built on Claude Code: 13 skills that cover the QA lifecycle from requirement review to release sign-off, 53 eval cases to measure them, and a learning loop that runs after every session.**

> The source code is private. This repository shows the architecture, structure and workflow only.
> Happy to walk through it live: [ksghadia.github.io](https://ksghadia.github.io) · [LinkedIn](https://www.linkedin.com/in/kishan-ghadiya/)

## What changed in December 2026

I rebuilt the project. The first version (October 2026) was a general-purpose plugin with 5 agents and 20 skills. The current version is a workspace set up for the products I test every day.

| | October 2026 (first version) | December 2026 (current) |
|---|---|---|
| Form | Installable plugin, no company data | Private workspace with its own product knowledge |
| Structure | 5 agents and 20 skills | 13 skills, each named after one QA job |
| Coverage | Requirements to test report | Adds test planning, fix and enhancement verification, build dashboards and production checks after a deploy |
| Evals | 11 synthetic suites | 53 cases, 27 of them from real past tickets with known outcomes |
| Learning | Repeated lessons became proposed edits | Runs by itself after each session, with a backup and a change log |

## Why I built it

QA work repeats the same careful steps on every ticket: read every source, find the gaps, design tests that would catch a wrong implementation, run them with evidence, and report honestly. I built this so an AI agent follows that discipline the way a senior QA engineer would, and gets better from my corrections over time.

Design principles:

- **Evidence over claims.** Every verdict cites screenshots, console and network logs, query results or source lines. A finding without evidence is marked low confidence.
- **Gate first.** Verification stops early if the ticket isn't ready: missing branch, fix version, root cause or testable acceptance criteria.
- **Human in the loop.** New tickets and comments are shown as drafts and wait for my approval.
- **Measured, not assumed.** Skills are scored against past cases where the right answer is already known.

## Architecture

```mermaid
flowchart TB
    U([QA engineer]) --> SK

    subgraph SK["13 skills, grouped by QA stage"]
        direction LR
        S1[Plan and review<br/>2 skills] --> S2[Design<br/>2 skills] --> S3[Bugs<br/>2 skills] --> S4[Verify<br/>3 skills] --> S5[Release<br/>2 skills] --> S6[Improve<br/>2 skills]
    end

    subgraph WS["Private workspace"]
        direction LR
        K[(Knowledge base<br/>product, data, environments,<br/>lessons)]
        C[Config and templates<br/>tracker fields, environments,<br/>report formats]
        SC[Scripts<br/>Playwright checks, test management<br/>sync, evidence marking]
    end

    subgraph MCP["Connected through MCP"]
        direction LR
        T[Tracker and wiki]
        DB[(Databases<br/>and search)]
        B[Browser, recordings,<br/>code host]
    end

    SK <--> WS
    SK <--> MCP
    S6 -. lessons .-> WS
```

Each skill is a set of written steps that starts with a slash command. Before it starts, it reads the knowledge files for the product area it touches. Steps used by more than one skill, such as running a test and collecting evidence, live in one shared file.

## Workflow

**Enhancement:** story → `requirement-reviewer` → `test-case-creator` → `test-case-reviewer` → development → `enhancement-verifier` → done or reopened

**Bug:** report → `bug-analyzer` → `ticket-creator` → fix → `bug-verifier` → closed or reopened. If it reached production, `escaped-defect-reviewer` asks why testing missed it.

**Release:** `test-case-planner` → verify each item → `regression-runner` → `release-approver` (Go / No-Go) → deploy → `release-approver` (production check)

### Inside a verification run

```mermaid
flowchart LR
    G{Ticket ready?} -- no --> X[Stop and list<br/>what is missing]
    G -- yes --> L[Link or create<br/>test cases]
    L --> D{Build deployed?}
    D -- no --> X
    D -- yes --> R[Run tests one by one<br/>with evidence]
    R --> M[Mark failures<br/>on the screenshot]
    M --> V[Verdict]
    V --> REC[Record results<br/>in the tracker]
```

## Skills

| Stage | Skill | What it does |
|---|---|---|
| Plan and review | `requirement-reviewer` | Checks a story before development: testability, missing cases, conflicts between sources. Gives Ready / Ready with questions / Not ready |
| | `test-case-planner` | Risk-based test plan for a release, sprint or epic: scope, risk scores, environments, entry and exit criteria, effort against capacity |
| Design | `test-case-creator` | Turns a requirement into risk-prioritised test cases, with every acceptance criterion mapped, open questions listed and automation candidates marked |
| | `test-case-reviewer` | Reviews each case and the whole set, and supplies rewritten and missing cases |
| Bugs | `bug-analyzer` | Checks if a bug is real or a duplicate, finds the root cause across UI, API, service and data, and measures impact |
| | `ticket-creator` | Creates tickets after a duplicate check and a full preview |
| Verify | `bug-verifier` | Retests a fix: readiness gate, original scenario, variants, regressions and data, then a close or reopen decision |
| | `enhancement-verifier` | Tests a new or changed feature against its acceptance criteria and the documents behind them |
| | `regression-runner` | Picks tests by what changed, runs automated checks first, and sorts every failure: regression, new bug, known bug, flaky, environment or data |
| Release | `release-approver` | Go / Go with risks / No-Go before the deploy, and a production check after it |
| | `build-dashboard` | Shows where testing of a build or feature stands, with counts anyone can check |
| Improve | `escaped-defect-reviewer` | For a bug that reached production: what caused it, why testing missed it, and the check that would catch it next time |
| | `learn` | Turns corrections, failed steps and ticket outcomes into lessons and skill changes |

## Repository structure

A simplified view. File contents are private.

```
ai-qa-engineer/
├── CLAUDE.md                 # workspace rules: data access, evidence, approvals
├── .claude/
│   ├── settings.json         # session start and end hooks for the learning loop
│   └── skills/               # 13 skills, one folder each with a SKILL.md
│       ├── _shared/          # steps used by several skills (verification run, Android emulator)
│       ├── requirement-reviewer/
│       ├── test-case-planner/
│       ├── test-case-creator/
│       ├── test-case-reviewer/
│       ├── bug-analyzer/
│       ├── ticket-creator/
│       ├── bug-verifier/
│       ├── enhancement-verifier/
│       ├── regression-runner/
│       ├── release-approver/
│       ├── build-dashboard/
│       ├── escaped-defect-reviewer/
│       └── learn/
├── config/                   # tracker fields and workflows, environments
├── knowledge/                # product facts, testing playbook, lessons, change log
├── templates/                # 8 formats: bug report, test case, test plan, sign-off and more
├── scripts/                  # smoke checks, API probe, test management sync, evidence marking, learning hooks
├── evals/                    # one runner, 53 cases with known answers
└── output/                   # generated reports and evidence, kept out of git
```

## Evals

An eval case is a past bug, fix or story where the right answer is already known. The runner starts the skill with the case input, then compares its verdict with the expected one, key by key. A case passes only if **every** key matches.

- **27 cases come from real tickets** with known outcomes. They replay the state at that time, and the skill is told not to look up the ticket, so the answer doesn't leak.
- **Evals are kept away from shared systems.** The runner blocks the tracker, wiki, code host, browser, email and test management upload tools.
- **Cost is tracked.** Tokens and cost are saved for every case.

### Latest results

Latest completed run of each case, 10–15 December 2026.

| Skill | Cases | Run | Passed |
|---|---|---|---|
| `bug-analyzer` | 6 | 6 | 6 |
| `bug-verifier` | 7 | 7 | 7 |
| `enhancement-verifier` | 8 | 8 | 8 |
| `ticket-creator` | 4 | 4 | 4 |
| `release-approver` | 4 | 4 | 4 |
| `regression-runner` | 3 | 3 | 3 |
| `requirement-reviewer` | 3 | 3 | 3 |
| `test-case-reviewer` | 3 | 3 | 3 |
| `escaped-defect-reviewer` | 3 | 3 | 3 |
| `test-case-creator` | 4 | 4 | 3 |
| `build-dashboard` | 4 | 2 | 2 |
| `test-case-planner` | 3 | 3 | 1 |
| `learn` | 1 | 1 | 1 |
| **Total** | **53** | **51** | **48 (94% of those run)** |

How to read this:

- Each result is one run, not an average. Some cases passed only after a skill was improved and the case was run again.
- The three failures are missed "must mention" points in test planning and test case design.
- Two new `build-dashboard` cases haven't been run yet.
- The set is small. These scores can't be compared with the October benchmarks, which used different suites and graders.

## Learning loop

```mermaid
flowchart LR
    E[Session ends] --> C[Condense transcript<br/>and mask secrets]
    C --> B[Back up<br/>the workspace]
    B --> L[Find lessons<br/>with evidence]
    L --> K[Facts go to<br/>the knowledge base]
    L --> S[Rules go to<br/>skills and config]
    S --> A[Change log, shown at<br/>the next session start]
    S -.-> EV[New eval case]
```

Learned changes are applied without an approval step, so the background run is locked down: it has no shell, database, tracker or browser access, and it can't change its own permission settings. Weak evidence stays a candidate lesson and changes no skill. By 17 December 2026 the log held 174 lessons.

## Safety

- **Approval before anything new is posted.** New tickets, comments, wiki pages and messages are drafted first. Routine updates, such as a status change or a test result, go ahead and are reported. Deleting in the tracker always needs approval.
- **Careful with data.** Test environments are the default, and production queries are always filtered and limited. A database write for a test is shown first, backed up, limited to one record at a time and restored afterwards.
- **Demo and test accounts only,** unless I approve a specific account.
- **Redacted evidence.** Tokens, cookies and personal data are removed from logs and screenshots before they are saved or shared.
- **No credentials in the repo.** They stay in environment variables or files that git ignores.

## Tech

Claude Code skills and hooks · Model Context Protocol (MCP) · Playwright · Python and Node.js scripts · Jira and Xray · PostgreSQL, MongoDB, MySQL and Elasticsearch · ffmpeg · Android emulator (adb)

---

Built and maintained by **Kishan Ghadiya**, Senior SDET. The code is private, but I'm glad to demo it in an interview.
