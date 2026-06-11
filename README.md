# Antigravity Universal Kit

A curated working system for **[Google Antigravity](https://antigravity.dev)** —
map-first onboarding, goal-style workflows, a working contract, and 17
specialist skills, all installed into a project's `.agent/` directory with one
command.

> Sibling of
> [claude-universal-kit](https://github.com/sidhartha8011/claude-universal-kit).
> Same philosophy — adapted to Antigravity's project-level conventions.

---

## Why this exists

Antigravity is a capable agentic IDE, but a fresh agent re-learns your codebase
every time and applies generic conventions. This kit gives every project:

- **A map on disk.** `/onboard` writes `.agent/CODEBASE_MAP.md` once; later
  sessions read it instead of re-exploring. The map + session log are the
  agent's memory across resets.
- **A consistent working contract.** `rules/map-first.md` is auto-applied:
  minimal diffs, ask before adding dependencies, never commit unasked, verify
  before declaring done.
- **Specialist skills on tap.** 17 curated expert definitions (architecture,
  review, security, debugging, testing, deploy, language specialists).

---

## What's inside

```
rules/       map-first.md — the working contract + hard rules
             (Antigravity applies rules automatically)
workflows/   onboard · task · rootcause · ship · genesis
             (these become Antigravity slash commands)
skills/      17 specialist definitions
install.sh   copies everything into a project's .agent/ directory
```

### How it maps to Antigravity

| Kit folder | Installs to | Antigravity treats it as |
|---|---|---|
| `rules/` | `.agent/rules/` | Always-on guidance |
| `workflows/` | `.agent/workflows/` | Slash commands |
| `skills/` | `.agent/skills/` | Invocable specialists |

### The 17 skills

Architecture & review — `backend-architect`, `architect-review`,
`code-reviewer`, `legacy-modernizer`
Security — `security-auditor`, `backend-security-coder`
Quality — `debugger`, `test-automator`, `performance-engineer`
Ops — `deployment-engineer`, `devops-troubleshooter`
Stack specialists — `frontend-developer`, `typescript-pro`, `python-pro`,
`php-pro`, `sql-pro`, `ui-visual-validator`

---

## The five workflows

| Workflow | When | What it does |
|---|---|---|
| `/onboard` | First time in a codebase | Explores once, writes `.agent/CODEBASE_MAP.md`, waits for go-ahead |
| `/task <desc>` | Daily work | Reads the map + log, does the task to mergeable quality, updates the log |
| `/genesis <idea>` | Brand-new project | Requirements brief → one architecture approval gate → scaffold + map → milestone builds |
| `/rootcause <symptom>` | Something's broken | Finds the mechanism before fixing; leaves a regression test |
| `/ship` | Pre-merge | Diff audit, review, security pass, tests, end-to-end verification |

Workflows are **goal-style** — they state the outcome and your constraints,
then let the agent plan the path.

---

## Install (per project)

Antigravity configuration is **project-level**, so install once per project:

```bash
git clone https://github.com/sidhartha8011/antigravity-universal-kit.git ~/antigravity-universal-kit
~/antigravity-universal-kit/install.sh /path/to/project
```

Open the project in Antigravity — workflows appear as slash commands and the
rules apply automatically.

Prefer pasting a prompt? Use [SETUP_PROMPT.md](SETUP_PROMPT.md) in Antigravity's
agent panel and it runs the install for you.

---

## Daily workflow

```
/onboard                       # once per project — builds the map
/task add a settings page      # daily work
/genesis a gym booking SaaS    # brand-new project from zero
/rootcause login redirects loop
/ship                          # harden before merge
```

---

## Using both Claude Code and Antigravity?

Both kits use the **same map format**. Share one source of truth between them
with a symlink:

```bash
ln -s .claude/CODEBASE_MAP.md .agent/CODEBASE_MAP.md
```

### What's different from the Claude kit

- **No `/build` orchestrator.** That command relies on Claude Code's Agent
  tool and a just-in-time agent index. Antigravity has its own **Agent
  Manager** for parallel multi-agent work — use that instead.
- **Project-level, not global.** Run `install.sh` per project; there's no
  global install.
- **Map lives at `.agent/CODEBASE_MAP.md`** rather than `.claude/`.

---

## Keeping machines in sync

The kit is per-project, so syncing is just `git pull` of this repo then
re-running `install.sh`. Project maps and logs travel with the project's own
repo — commit them so your team shares the same context.

---

## License

MIT.
