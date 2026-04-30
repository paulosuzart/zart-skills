---
name: zart-spec
description: Create structured specifications for the Zart durable execution engine. Use when creating new specs for Zart features, refactors, or fixes. Ensures specs follow project conventions, include required elements (quality gates, phase plans, rationales, before/after scenarios, risk & mitigation, breaking changes), and align with existing spec structure.
---

# Zart Spec Creation

Guide for creating structured specifications for the Zart durable execution engine, following existing project conventions and including all mandatory elements.

## Project Quality Gates

All specs must reference these quality gates (from `CLAUDE.md`) to be verified before merging. Including:
- All unit tests pass
- All integration tests pass (including example tests)
- Code has good test coverage
- No module exceeds 600-700 lines (excluding tests)
- Website documentation is reviewed/updated if needed

## Existing Spec Structure

Zart specs follow a consistent structure derived from 50+ existing specs. Core sections (present in most specs):
1. **Title**: `# Spec {XXXX} — {Clear Name}` (4-digit zero-padded number)
2. **Context/Problem**: Current state, pain points, motivation
3. **Goals/Non-goals**: Explicit scope boundaries
4. **Design/Proposal**: Detailed technical plan, split into numbered Parts if large
5. **Before/After Scenarios**: Concrete code or flow examples (recommended for user-facing changes)
6. **Files Affected**: Table mapping file paths to changes
7. **Phase Plans**: Ordered implementation phases with blocking dependencies called out
8. **Rationale**: Why design decisions were made (inline or dedicated section)
9. **Risk & Mitigation**: Table of identified risks and mitigation strategies
10. **Breaking Changes**: Explicit section listing any breaking API/schema/behavior changes
11. **Definition of Done**: Checklist of verifiable completion criteria
12. **Notes**: Optional follow-ups, caveats, or cross-references

## Mandatory Elements

Every Zart spec MUST include:
- ✅ Project quality gates referenced (see above)
- ✅ Phase plans with ordered, optionally gated phases
- ✅ Rationale for key design decisions
- ✅ Before/after scenarios for behavioral or API changes
- ✅ Risk & mitigation table
- ✅ Breaking changes section (even if "None")

## Zart Terminology

Use the same project terminology as the `zart-pr` skill:
| Term | Meaning |
|---|---|
| **Durable execution** | Core model — handler runs as series of steps surviving crashes |
| **Step** | Unit of work inside a handler body, backed by `zart_steps` + `zart_step_attempts` |
| **Run** | One execution of a handler body, append-only in `zart_execution_runs` |
| **Execution** | Top-level entity (`zart_executions`), owns multiple runs |
| **Storage layer** | `zart-core` traits + `PgBackend` PostgreSQL implementation |
| **Service layer** | `ExecutionService` for business logic, delegates to `StorageBackend` |

## Workflow

### Step 1: Assign spec number
Check `specs/` directory for the highest existing number (format `XXXX-name.md`), increment by 1.

### Step 2: Define core scope
- Write **Context/Problem**: Current state, why change is needed
- Write **Goals** (what we're doing) and **Non-goals** (explicit exclusions)
- Add **Before/After Scenarios** for user-facing or behavioral changes

### Step 3: Detail technical design
- Split into logical **Parts** if covering multiple components
- Include **Rationale** for each design choice (e.g., why a trait method lives in `StepStore` vs `ExecutionStore`)
- Create **Files Affected** table: `| File | Change |`

### Step 4: Plan implementation
- Define **Phase Plans**: Ordered phases, note blocking dependencies between phases
- Reference quality gates in each phase or Definition of Done

### Step 5: Risk & breaking changes
- Fill **Risk & Mitigation** table: `| Risk | Mitigation |`
- Explicit **Breaking Changes** section: List changes to public APIs, trait signatures, SQL schema, or behavior. Say "None" if none.

### Step 6: Definition of Done
Checklist of verifiable criteria, including all quality gates.

## Example Snippet (Risk & Breaking Changes)

```markdown
## Risk & Mitigation

| Risk | Mitigation |
|---|---|
| Atomic method duplicates existing SQL | Extract shared helpers; avoid copy-paste |
| Copying attempt rows inflates storage | Copy only latest 10 attempts per step |

## Breaking Changes

- `RerunResult` gains `potentially_stale` field. Additive — no migration needed.
- `ExecutionStore` gains `restart_run_with_step_copy` trait method with `NotImplemented` default.

## Definition of Done

- [ ] `just fmt` passes
- [ ] `just lint` passes
- [ ] All unit tests pass
- [ ] All integration tests pass
- [ ] Feature implemented per design
```

## Notes

- Large specs should split design into numbered Parts (e.g., Part 1 — Trait changes, Part 2 — PostgreSQL impl)
- Spec files use kebab-case name matching the title (e.g., `0048-proper-sqlx-enum-types.md`)
- Cross-reference other specs by number (e.g., "Implements spec 0047")
