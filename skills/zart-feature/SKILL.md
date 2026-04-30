---
name: zart-feature
description: End-to-end feature development workflow for the Zart durable execution engine. Use when implementing a new feature, fix, or refactor end-to-end — from problem statement through spec, branch, implementation, review, and PR. Orchestrates `zart-spec`, `zart-review`, `zart-pr`, `rust-skills`, and `dex-plan` skills with `dex` tracking every step.
preload:
  - zart-spec
  - zart-review
  - zart-pr
  - rust-skills
  - dex-plan
---

# Zart Feature

End-to-end feature development workflow for the Zart durable execution engine. Orchestrates spec creation, implementation planning, coding, review, and PR creation — with `dex` tracking every step.

## Prerequisites

- **Skills** — `zart-spec`, `zart-review`, `zart-pr`, `rust-skills`, `dex-plan` must be installed
- **Tools** — `dex` CLI available in PATH (`dex --version` must succeed)
- **Context** — Must be run inside an active Zart repository working directory

## Dex Task Map

Each workflow step has a corresponding dex task. Create these as children of a single parent task at startup:

| Dex task label | Step |
|---|---|
| `gather-problem` | Step 1 — Gather problem statement |
| `generate-spec` | Step 2 — Generate specification |
| `review-spec` | Step 3 — Spec review & approval |
| `create-branch` | Step 4 — Create feature branch |
| `plan-tasks` | Step 5 — Plan implementation tasks |
| `implement` | Step 6 — Implement feature |
| `review-code` | Step 7 — Code review |
| `fix-review` | Step 8 — Fix review points |
| `create-pr` | Step 9 — Finalize & create PR |

## Workflow

### Step 0: Initialize dex tracking

1. Run `dex --version`; if missing, stop and prompt the user to install `dex` before continuing.
2. Create a parent dex task for the entire feature workflow.
3. Create child dex tasks for every label in the Dex Task Map above, all parented to the task created in step 2.

### Step 1: Gather problem statement

- If no problem statement was provided when `/zart-feature` was invoked, ask the user to describe the feature or issue.
- Analyze the problem statement; if `zart-spec` would benefit from additional scope (edge cases, existing component context, performance constraints), explicitly ask the user for that information before proceeding.
- Mark `gather-problem` complete with collected context.

### Step 2: Generate specification

- Invoke the `zart-spec` skill, passing the full problem statement and any supplementary context.
- Mark `generate-spec` complete with the spec output.

### Step 3: Spec review & approval

- Present the generated spec to the user and ask explicitly: **"Are you satisfied with this spec? (yes/no)"**
- If the user requests changes, collect feedback, re-invoke `zart-spec` with updated requirements, and repeat until the user approves.
- Mark `review-spec` complete only after explicit user approval.

### Step 4: Create feature branch

- Derive a branch name from the spec title using a Conventional Commits type prefix: `feature/`, `fix/`, `refactor/`, `chore/`, `test/`, etc. Example: `feature/add-step-retry-logic`.
- Run:
  ```bash
  git checkout -b <branch-name>
  ```
- Mark `create-branch` complete with the branch name.

### Step 5: Plan implementation tasks

- Dispatch a developer sub-agent to run the `dex-plan` skill using the approved spec as input.
- Pass the parent dex task ID to the sub-agent so it can create child dex tasks for each planned implementation item.
- Mark `plan-tasks` complete with the plan output.

### Step 6: Implement feature

- Dispatch a developer sub-agent to implement the feature, providing the spec, the planned dex tasks, and the branch name.
- Require the sub-agent to update each dex task status (`in-progress` → `done`) as work progresses.
- Mark `implement` complete when all implementation dex tasks are done.

### Step 7: Code review

- Dispatch a developer sub-agent to review the implementation using the `zart-review` skill.
- Present review findings to the user and ask explicitly: **"Do you want to fix the review points? (yes/no)"**
- If the user agrees, create a new dex child task for each review point.
- Mark `review-code` complete with the review findings.

### Step 8: Fix review points

- Dispatch a sub-agent to address all review-point dex tasks, updating each to `done` as it is resolved.
- Mark `fix-review` complete when all review-point tasks are done.

### Step 9: Finalize & create PR

- Ask the user explicitly: **"Are you satisfied with the implementation and fixes? (yes/no)"**
- If the user confirms, commit all changes using Conventional Commits format, referencing the spec number.
- Invoke the `zart-pr` skill to push the branch and open a Pull Request.
- Mark `create-pr` complete.

## Notes

- `dex` is the central orchestrator. Sub-agents may receive a handed-off parent task ID or create their own local dex tasks as needed.
- Every step has an explicit user confirmation gate; never advance to the next step without it.
- Branch names must follow Conventional Commits prefix rules to align with Zart's contribution conventions.
