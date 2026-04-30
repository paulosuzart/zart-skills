---
name: zart-review
description: Review Zart crates using Rust best practices while respecting Zart's existing patterns, layer boundaries, and project conventions. Requires the `rust-skills` skill (leonardomso/rust-skills) to be installed.
---

# Zart Crate Review

Review Zart project crates (`zart-core`, `zart`, `zart-scheduler`, `zart-api`, `zart-cli`) for Rust best practices, code quality, and adherence to Zart-specific conventions. Delegates to the `rust-skills` skill for general Rust review with enforced constraints to preserve project-specific patterns.

## Dependency Verification

This skill requires the `rust-skills` skill from `leonardomso/rust-skills` to be installed. **Verify it is present before proceeding**:

### Safe Check
Run this bash command to confirm the dependency exists:
```bash
ls ~/.agents/skills/rust-skills/SKILL.md
```

If the command fails (file not found):
1. Instruct the user to install the dependency:
   ```bash
   npx add-skill leonardomso/rust-skills
   ```
2. Stop execution. Do NOT proceed without the dependency.

## Zart-Specific Constraints (Enforce Strictly)

Pass these rules to `rust-skills` to prevent violating project patterns:

### 1. Layer & Crate Boundaries
- `zart-core`: Traits only, no PostgreSQL-specific code
- `zart`: PostgreSQL implementations, `ExecutionService`, `PgBackend`, `WorkerBuilder`
- `zart-scheduler`: Task queue (`zart_tasks`), scheduling logic only
- `zart-api`/`zart-cli`: Respectively HTTP/CLI only, no cross-contamination

### 2. Mandatory Quality Gates
All changes must pass:
- Module size ≤ 600-700 lines (excluding tests). Give a warning to the user.
- Good test coverage
- Example(s) supporting the feature can be located in `examples` folder

### 3. Existing Conventions
- Use Zart terminology (Durable Execution, Step, Run, Execution, Storage Layer, Service Layer)
- Follow `zart-spec` structure for new specs, `zart-pr` structure for PR descriptions
- Use `sqlx::Type` derives for enums, no `::text` SQL casts
- `zart-core` trait methods must have `NotImplemented` defaults to avoid breaking downstream impls

### 4. Refactoring Rules
- Prefer early duplication then deletion, not large refactors
- No breaking public trait signature changes without safe defaults
- No removal of public items without a deprecation cycle

## Workflow

### Step 1: Verify Dependency
Run the safe check above. Exit if `rust-skills` is missing.

### Step 2: Scope Target
Confirm review target (default: all crates, or specify `zart-core`/`zart`/etc.)

### Step 3: Invoke Rust-Skills
Load the `rust-skills` skill and pass this constrained prompt:
```prompt
Review the {crate} crate for Rust best practices, correctness, and performance. STRICTLY ADHERE to these Zart project constraints:

1. Never suggest changes violating layer boundaries (e.g., PostgreSQL code in zart-core, execution logic in zart-scheduler)
2. Never suggest breaking public trait signatures in zart-core without adding safe `NotImplemented` defaults
3. Never suggest removing deprecated items without a deprecation cycle
4. Never suggest using `::text` casts for SQL enums (must use `sqlx::Type` derives)
5. Respect module size limits (max 700 lines excluding tests)
6. Prioritize Zart's refactoring strategy: early duplication then deletion, not large refactors

Group findings by severity: Critical, Major, Minor, Nit. Flag any suggestion that conflicts with Zart's existing patterns.
```

### Step 4: Output Results
Return the review findings, adding a filtered section noting any suggestions rejected due to Zart pattern conflicts.

## Notes
- This skill only produces review output, no code changes
- Review crates sequentially for multi-crate reviews to avoid context overflow
- Cross-reference `specs/` directory if reviewing features with existing spec coverage
