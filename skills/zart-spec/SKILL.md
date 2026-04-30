---
name: zart-pr
description: Generate Pull Request descriptions for the Zart durable execution engine. Use when creating or updating PRs in the Zart repository. Analyzes branch changes and produces structured PR messages covering summary, changes, breaking changes, and notes — using project-specific terminology around durable execution, steps, runs, and the storage layer.
---

# Zart PR

Generate Pull Request descriptions that follow Zart's conventions and speak the project's language.

## Project Concepts

Every PR description should use these terms correctly:

| Term | Meaning |
|---|---|
| **Durable execution** | The core model — a handler runs as a series of steps that can survive crashes and resume from the last completed step |
| **Step** | A unit of work inside a handler body (`step-a`, `enrich-data`). Scheduled, completed, or dead. Backed by `zart_steps` + `zart_step_attempts` |
| **Run** | One execution of a handler body from top to bottom. Runs are append-only in `zart_execution_runs`. A new run is created on restart or selective rerun |
| **Execution** | The top-level entity (`zart_executions`). Owns multiple runs over time |
| **Body task** | The task that drives handler execution. Scheduled on run creation and after each step completion |
| **Selective rerun** | Admin operation that archives the current run, starts a new one, and copies preserved step results forward |
| **Preserved step** | A completed step whose result is carried from an old run into a new run so the body skips re-executing it |
| **Storage layer** | `zart-core` defines traits (`ExecutionStore`, `StepStore`, `WaitGroupStore`, `EventStore`). `zart` provides the PostgreSQL implementation via `PostgresStorage`. `PgBackend` is the single entry point |
| **Service layer** | `ExecutionService` owns business logic (effective-rerun computation, stale-dep heuristic). Delegates to `StorageBackend` for SQL |
| **Admin API** | HTTP endpoints (`zart-api`), CLI (`zart-cli`), and embedded Rust API (`DurableScheduler`) for retry, restart, rerun, pause/resume |
| **Task scheduler** | `zart-scheduler` crate. Owns the task queue (`zart_tasks`). Separate from the execution storage layer |

## Output Format

Every PR MUST use this exact structure:

```markdown
## Summary

<1-3 sentences describing what this PR does and why. Reference the spec number if applicable.>

## Changes

<Grouped by crate or logical area. Each entry: file path + one-line description. Use consistent verbs from the vocabulary table below.>

## Breaking Changes

<List any breaking changes to public APIs, trait signatures, SQL schema, or behavior. Say "None" if there are none. Do NOT reference version numbers.>

## Notes

<Optional. Design rationale, follow-ups, spec cross-references, or anything a reviewer should know. Omit entirely if not needed.>
```

### Section Rules

**Summary** — Always include. Written in present tense ("adds", "extracts", "removes"). No bullet points.

**Changes** — Always include. Group by crate (`zart-core`, `zart`, `zart-api`, `zart-cli`, `examples`, `webpage`, `tests`). Use file-level entries for small PRs (≤12 files). Use package-level summaries for larger PRs. Never mix formats. Warn the user (not the final output), that changes includes folders not listed here.

File-level format (small PRs):
```
- `crates/zart/src/service/execution_service.rs` — Replace two-call sequence with atomic method
- `crates/zart/src/admin/mod.rs` — Add `PotentiallyStaleDep` struct and `potentially_stale` field
```

Package-level format (large PRs):
```
**`zart-core`** (2 files): New `restart_run_with_step_copy` trait method with `NotImplemented` default.

**`zart`** (6 files): Atomic PostgreSQL implementation combining restart + step copy in one transaction; stale-dep heuristic in `ExecutionService`; updated mock impls.
```

**Breaking Changes** — Always include, even if "None". Categories to watch for:
- Public trait method additions with non-trivial defaults
- Struct field additions to public types (e.g., `RerunResult`, `RerunResponse`)
- SQL schema changes (new columns, new tables)
- Behavior changes (e.g., a previously-non-atomic operation is now atomic)
- Removed or renamed public items

If a struct gains a new field but the field has a sensible default or is `skip_serializing_if`, mention it but clarify the impact: "Additive — no migration needed for existing callers."

**Notes** — Include when relevant:
- Design decisions worth calling out
- Follow-up work this PR enables or defers
- Known limitations

## Change Description Vocabulary

| Verb | Use Case |
|---|---|
| Add | New functionality, trait methods, struct fields, files |
| Extract | Pull code into a separate function, helper, or module |
| Replace | Swap one implementation for another |
| Remove | Delete functionality, dead code, or deprecated items |
| Fix | Bug fixes or correctness improvements |
| Refactor | Restructure without changing behavior |
| Wire | Connect a trait impl to a concrete method |
| Update | Modify existing behavior, docs, or examples |
| Deprecate | Mark old API as superseded |

## Workflow

### Step 1: Gather context

```bash
git branch --show-current
git log main..HEAD --oneline
git diff main...HEAD --stat
git diff main...HEAD --name-status
```

### Step 2: Read the diff

```bash
git diff main...HEAD
```

Understand every changed file. Identify:
- Which crate each file belongs to
- Whether any public API surface changed
- Whether SQL schema changed
- Whether tests or docs were updated

### Step 3: Check for breaking changes

Look for:
- New required fields on public structs (no `Default`, no `Option`)
- Changed trait method signatures
- New trait methods without safe defaults
- Dropped or renamed public items
- SQL migrations that aren't additive
- Behavior changes that existing callers might rely on

### Step 4: Generate the description

Write the PR body following the template above. Use project terminology from the concepts table. Group changes logically.

### Step 5: Output

Output the generated PR description as **rendered markdown** in the conversation. Do NOT push or create the PR yourself unless explicitly asked.

## Examples

### Example 1: Feature PR (medium size)

```markdown
## Summary

Makes the selective rerun copy operation atomic with run creation in a single database transaction, copies step attempt history into the new run, and adds an advisory `potentially_stale` field to warn about preserved steps that may depend on rerun steps. Implements spec 0047.

## Changes

- `crates/zart-core/src/store/mod.rs` — Add `restart_run_with_step_copy` to `ExecutionStore` trait
- `crates/zart/src/postgres/sql_helpers.rs` — Extract `copy_steps_and_attempts_sql` helper (steps + attempts)
- `crates/zart/src/postgres/admin_storage_impl.rs` — `do_restart_run` accepts `preserved_step_names`, copies inside same tx
- `crates/zart/src/postgres/execution_storage_impl.rs` — Wire `restart_run_with_step_copy` trait impl
- `crates/zart/src/postgres/step_storage_impl.rs` — `copy_steps_to_run` uses shared helper (now copies attempts too)
- `crates/zart/src/service/execution_service.rs` — Replace two-call sequence with atomic method; add stale-dep heuristic
- `crates/zart/src/admin/mod.rs` — Add `PotentiallyStaleDep` struct and `potentially_stale` field to `RerunResult`
- `crates/zart-api/src/models.rs` — Add `potentially_stale` to `RerunResponse`
- `crates/zart-api/src/admin_routes.rs` — Map `potentially_stale` into response
- `crates/zart-cli/src/cmd/admin_exec.rs` — Print stale-dep warnings on stderr
- `examples/admin-demo/src/main.rs` — Print `potentially_stale` in rerun demo
- `webpage/src/content/docs/docs/admin/index.mdx` — Update docs for atomic copy, attempt history, and stale-dep advisory
- `crates/zart/tests/integration/selective_rerun.rs` — Assert attempt rows in new run for preserved steps

## Breaking Changes

- `RerunResult` gains a new `potentially_stale: Vec<PotentiallyStaleDep>` field. Additive — callers who construct `RerunResult` directly must add the field. The HTTP API response is backward-compatible (`potentially_stale` is `skip_serializing_if` empty).
- `copy_steps_to_run` now also copies `zart_step_attempts` rows. Previously only `zart_steps` rows were copied. This is strictly additive (more data, no data loss).
- `ExecutionStore` gains a new trait method `restart_run_with_step_copy` with a safe `NotImplemented` default. Existing implementations continue to compile without changes.

## Notes

The stale-dep heuristic uses `scheduled_at` timestamps as a proxy for data dependency. It flags preserved steps scheduled after any rerun step. This is advisory only — it does not block the rerun. The check may produce false positives for parallel step patterns, which is documented in the website docs.
```

### Example 2: Small refactor PR

```markdown
## Summary

Replaces `::text` SQL casts in integration tests and the scheduler example with proper `sqlx::Type` derives on `StepStatus` and `TaskStatus`, ensuring compile-time type safety.

## Changes

- `crates/zart/tests/integration/selective_rerun.rs` — Use `StepStatus` enum directly instead of `::text` casts
- `crates/zart/tests/integration/admin_retry.rs` — Same
- `examples/scheduler-only/src/main.rs` — Use `TaskStatus` enum directly

## Breaking Changes

None.
```

### Example 3: Infrastructure PR

```markdown
## Summary

Adds pre-commit hooks for format checking, linting, and doc validation, and updates the README with installation instructions for contributors.

## Changes

- `.pre-commit-config.yaml` — Local hooks delegating to `just fmt-check`, `just lint`, `just doc-check`
- `.git/hooks/pre-commit` — Installed prek git hook
- `README.md` — Add prerequisite callout for prek installation

## Breaking Changes

None.

## Notes

Contributors must install `prek` and run `prek install` after cloning. Existing clones should run `prek install` to activate the hooks.
```
