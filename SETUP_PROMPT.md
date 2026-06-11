# Setup Prompt — paste into Antigravity on any machine

Open the project you want to work on in Antigravity, then paste this into
the agent panel:

---

```
Set up my Antigravity universal kit for this project.

1. Clone the kit if it isn't already on this machine:
     git clone https://github.com/sidhartha8011/antigravity-universal-kit.git ~/antigravity-universal-kit
   If it exists, git pull instead.

2. Install it into this project:
     ~/antigravity-universal-kit/install.sh "$(pwd)"
   That populates .agent/rules/ (working contract), .agent/workflows/
   (onboard, task, rootcause, ship, genesis), and .agent/skills/
   (17 specialist definitions).

3. Verify: .agent/ contains 1 rule, 5 workflows, and 17 skills.

4. Add .agent/CODEBASE_MAP.md and .agent/SESSION_LOG.md to version control
   if the project is a git repo (they're meant to be shared with the team),
   and tell me what was installed.

Then run the onboard workflow so you build the codebase map before we start
working.
```

---

## After setup, the daily pattern

- `/onboard` — once per project (builds the map)
- `/task <description>` — daily work
- `/genesis <idea>` — brand-new project from zero
- `/rootcause <symptom>` — debugging
- `/ship` — harden before merge

## Keeping machines in sync

The kit is per-project, so syncing is just re-running install.sh after a
`git pull` of the kit repo. Project maps and logs travel with the project's
own repo.
