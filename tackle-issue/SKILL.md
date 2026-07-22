---
name: tackle-issue
description: Start working on a Linear issue — fetches issue details, creates a git worktree with a properly named branch, validates the issue for clarity and completeness, asks clarifying business and technical questions, then explores the codebase and builds an implementation plan. Use this whenever the user wants to start work on a Linear issue, mentions tackling/starting/picking up a Linear issue, or provides a Linear issue ID like ABC-123.
---

# Tackle Issue

## Variables

Extract these from the user's request before starting:

- **ISSUE_ID** — the Linear issue identifier (e.g., `ABC-123`); extract from any format including full URLs
- **REPO** — inferred from current working directory
- **VISIBILITY** — whether the repo is `public` or `private`; check memory for this repo first; if not recorded, ask the user once and remember it

If ISSUE_ID cannot be extracted, ask before proceeding.

---

## Instructions

Fixed rules that apply to every invocation:

- Follow steps in order — do not skip or reorder
- Never include the Linear issue identifier in the branch name for **public** repos — issue IDs are private and must not be exposed
- Always include the Linear issue identifier as a suffix in the branch name for **private** repos (e.g., `fix-broken-auth-redirect-ABC-123`) — it aids traceability
- Persist repo VISIBILITY in memory so you never ask twice for the same repo
- Never use subagents (Agent/Explore) for codebase exploration — subagents do not inherit the worktree's working directory and will read from the original repo
- Explore using Glob, Grep, and Read directly with relative paths or the worktree's absolute path
- Do not proceed to Step 5 until the validation gate is cleared
- Step 4 questions must be open-ended and presented in the Business/Technical output format — never as multiple-choice option pickers, never with a recommended answer. If you find yourself proposing implementation options, you have skipped validation: go back
- Err on the side of asking questions over skipping them — but don't ask for the sake of it

---

## Output Format

**Step 1 — Issue summary:**
- **Title**
- **Status** / **Priority** / **Labels**
- **Description** (abbreviated if long)
- **Blockers** (related/blocking issues if any)

**Step 4 — Validation questions (if any):**
- **Business:** why it's needed, who benefits, stakeholder constraints
- **Technical:** implementation preferences, edge cases from code, dependencies, compatibility

**Step 5 — Implementation plan:**
- **Approach** — summary of the solution
- **Reproduction / setup** — how to reproduce the bug, or setup required before the fix (omit when not relevant)
- **Files** — files to create or modify
- **Implementation Details** — key decisions and patterns
- **Testing Strategy** — what to test and how
- **Risks** — potential concerns

---

## Workflow

### Step 1: Fetch the issue

Call `mcp__linear-server__get_issue` with ISSUE_ID. Pass `includeRelations: true`.

Present the issue summary using the Output Format above.

### Step 2: Create branch and worktree

Derive a branch name:

1. **Pick the prefix** based on labels, title, and description:
   - `fix` — bugs, errors, broken behavior
   - `feat` — features, enhancements, new functionality

2. **Build the slug** — format depends on VISIBILITY:
   - **Public repo**: prefix + short descriptive summary, no issue ID. Examples:
     - `feat-add-email-validation`
     - `fix-broken-auth-redirect`
   - **Private repo**: prefix + short descriptive summary + issue ID. Examples:
     - `feat-add-email-validation-ABC-123`
     - `fix-broken-auth-redirect-ABC-123`

   Strip special characters. No slashes. Keep under ~60 chars.

3. **Create the worktree** outside the repo, branched from the remote default branch (never local HEAD — it may be stale):
   ```bash
   git fetch origin
   mkdir -p ~/resend/<repo>-worktrees
   git worktree add -b <slug> ~/resend/<repo>-worktrees/<slug> origin/<default-branch>
   ```
   Then switch the session into it with `EnterWorktree` passing the ABSOLUTE path: `path: /Users/ffv-resend/resend/<repo>-worktrees/<slug>`. Never use `~` in the path — EnterWorktree does not expand it and will resolve it relative to the repo.

4. **Install and build**: run `pnpm install` in the worktree. If the repo has workspace packages (`pnpm-workspace.yaml` exists — monorepo, react-email), also build them — typecheck fails on unbuilt workspace packages like `@resend/utils` otherwise. In the monorepo the command is `pnpm build:packages`; elsewhere check the root package.json.

Tell the user the branch and worktree are ready.

### Step 3: Explore the codebase

You are now inside the worktree. Explore the code relevant to this issue:

- Find all files and modules in the issue's domain
- Read key files end to end — understand current behavior, data flow, patterns
- Identify existing tests for affected areas
- Note any TODOs, FIXMEs, or known limitations

Be comprehensive. The goal is enough context to ask informed questions and produce a solid plan.

### Step 4: Validate the issue

Evaluate the issue against what you found in the code:

- Is the problem statement clear? Does the code confirm it?
- Are acceptance criteria defined?
- Is scope clear? Does the code suggest it should be different?
- Are edge cases addressed? Did the code reveal any the issue missed?
- Are dependencies or prerequisites accounted for?

The user has not read the issue recently and has no context. Before asking anything, restate the problem in one or two sentences and summarize what you found in the code. Then ask questions grouped by Business and Technical using the Output Format above. Ask Business questions whenever relevance or value isn't already settled — an obvious technical path does not make business validation unnecessary.

**Do not proceed to Step 5 until:**
1. The user has answered your questions, OR
2. The user explicitly says to skip validation (e.g., "just go ahead"), OR
3. The issue is unambiguously well-defined and you have no genuine questions

### Step 5: Plan

Enter plan mode. Produce the implementation plan using the Output Format above. For bugs, make reproducing the issue the first implementation step; when setup is required before the fix, list it. Omit reproduction/setup when not relevant — it depends on the context.

Present the plan and wait for the user's approval before writing any code.
