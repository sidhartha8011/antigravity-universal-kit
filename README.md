# Antigravity Universal Kit

A curated working system for [Google Antigravity](https://antigravity.dev):
map-first onboarding, goal-style workflows, hard rules, and 17 specialist
skills. Sibling of [claude-universal-kit](https://github.com/sidhartha8011/claude-universal-kit)
— same philosophy, adapted to Antigravity's project-level `.agent/` convention.

## Layout

```
rules/       map-first.md — the working contract + hard rules
             (auto-applied by Antigravity)
workflows/   onboard · task · rootcause · ship · genesis
             (Antigravity slash commands)
skills/      17 specialist definitions: backend/frontend architecture,
             code review, security audit, debugging, testing, deploy,
             PHP/SQL/TS/Python specialists
install.sh   copies everything into a project's .agent/ directory
```

## Install (per project — Antigravity config is project-level)

```bash
git clone https://github.com/sidhartha8011/antigravity-universal-kit.git ~/antigravity-universal-kit
~/antigravity-universal-kit/install.sh /path/to/project
```

Open the project in Antigravity. Workflows appear as slash commands; rules
apply automatically.

## Usage

| Situation | Workflow |
|---|---|
| First time in a codebase | `/onboard` — builds `.agent/CODEBASE_MAP.md` |
| Daily work | `/task` + describe the task |
| Brand-new project | `/genesis` + the idea |
| Something broken | `/rootcause` + the symptom |
| Pre-merge hardening | `/ship` |

The map (`.agent/CODEBASE_MAP.md`) and session log are the system's memory —
they survive context resets and new sessions. If you also use Claude Code on
the same project, symlink the maps so both tools share one source of truth:

```bash
ln -s .claude/CODEBASE_MAP.md .agent/CODEBASE_MAP.md
```

## New machine / first-time setup

Paste the prompt in [SETUP_PROMPT.md](SETUP_PROMPT.md) into Antigravity's
agent panel.
