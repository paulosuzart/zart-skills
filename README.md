# zart-skill
Aggregated agent skills for use with [Zart](https://github.com/paulosuzart/zart), the durable execution engine.

Visit the [Zart website](http://zart.run/) for full project details.

## Available Skills

### [zart-review](skills/zart-review/SKILL.md)
Review Zart crates (`zart-core`, `zart`, `zart-scheduler`, `zart-api`, `zart-cli`) using Rust best practices while respecting Zart's existing patterns, layer boundaries, and project conventions. Requires the `rust-skills` skill to be installed.

### [zart-pr](skills/zart-pr/SKILL.md)
Generate Pull Request descriptions for the Zart durable execution engine. Analyzes branch changes and produces structured PR messages covering summary, changes, breaking changes, and notes using project-specific terminology around durable execution, steps, runs, and the storage layer.

### [zart-spec](skills/zart-spec/SKILL.md)
Create structured specifications for the Zart durable execution engine. Ensures specs follow project conventions, include required elements (quality gates, phase plans, rationales, before/after scenarios, risk & mitigation, breaking changes), and align with existing spec structure.

### [zart-feature](skills/zart-feature/SKILL.md)
End-to-end feature development workflow agent for Zart, using `dex` for orchestration and progress tracking, integrating `zart-spec`, `zart-review`, and `zart-pr` skills.

## Installation

Install skills using `npx add-skill`:

```bash
npx add-skill paulosuzart/zart-skills/skills/zart-review
npx add-skill paulosuzart/zart-skills/skills/zart-pr
npx add-skill paulosuzart/zart-skills/skills/zart-spec
npx add-skill paulosuzart/zart-skills/skills/zart-feature
```

Or install via the [`skills`](https://www.npmjs.com/package/skills) package:

```bash
npm install skills
```
