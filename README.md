# skills

Agent skills I use daily with [Claude Code](https://claude.com/claude-code). Each skill packages a repetitive process — written once, followed by the agent every time.

## Skills

| Skill | What it does |
| --- | --- |
| [`tackle-issue`](./tackle-issue/SKILL.md) | Start working on a Linear issue — fetches the issue, creates a git worktree with a properly named branch, explores the codebase, validates the issue with business and technical questions, then builds an implementation plan. No code until you approve. |
| [`manual-qa`](./manual-qa/SKILL.md) | Generate a manual QA checklist from code changes (PR, commit, branch, or staged changes) — concrete steps covering happy and error paths, each tagged 🤖 agent-can-run or 👤 human-must-test. Offers to run all the 🤖 steps for you. |

## Install

```bash
npx skills add felipefreitag/skills
# or
pnpx skills add felipefreitag/skills
```

Install a specific skill:

```bash
npx skills add felipefreitag/skills --skill tackle-issue
```

Useful flags: `-g` installs globally (user-level instead of project-level), `--list` shows available skills without installing.
