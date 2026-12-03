# Contributing & Solo Project Management Rules

This repository is operated with **strict issue-driven, Milestone-Based Project Management**. Every code change, migration, bug fix, and architecture decision must be tied to a GitHub Issue.

## Quick Rules

1. **Issue First:** Open a GitHub Issue using the structured forms in [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/config.yml) before writing code.
2. **4-Tier Milestone Branching:**
   - `main` ← `development` ← `milestone/phase-<x>-<slug>` ← `<type>/issue-<N>-<short-slug>`
   - Cut issue branches from the active `milestone/*` branch and merge them back via an **Issue PR** (`Closes #<N>`).
   - Merge completed `milestone/*` branches into `development` via a **Milestone PR** (`Closes #<epic-number>`).
   - Promote `development` into `main` via a **Release PR** (`release: vX.Y.Z`).
3. **Conventional Commits:** Prefix commit messages with `<type>(#<N>): <imperative summary>` (e.g., `feat(#10): add server-side RBAC guard`).
4. **Automated Enforcement:** All Pull Requests are validated by [`.github/workflows/pr-issue-check.yml`](.github/workflows/pr-issue-check.yml) and must complete [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md).
5. **Financial & Security Standards:** Follow every invariant in [Definition of Done](docs/pm/DEFINITION_OF_DONE.md) and [README Section 13](README.md#13-core-development-principles).

## Full Documentation

- **Documentation & PM Hub:** [docs/README.md](docs/README.md)
- **Milestone-Based Workflow Guide:** [docs/pm/WORKFLOW.md](docs/pm/WORKFLOW.md)
- **Templates Guide & Examples:** [docs/templates/README.md](docs/templates/README.md)
- **Architecture Decision Records (ADRs):** [docs/adr/README.md](docs/adr/README.md)
