# GitHub Issue & Pull Request Templates Guide

All active GitHub templates live in [`.github/`](../../.github/) so GitHub can automatically render **interactive YAML Issue Forms** when you click **New Issue** and auto-populate every new Pull Request description.

> **Why `.github/` instead of placing YAML files directly inside `docs/`?**
> GitHub only renders interactive YAML Issue Forms (`type: dropdown`, `checkboxes`, required fields) from `.github/ISSUE_TEMPLATE/` on the repository's default branch. This page serves as your human-readable guide, index, and filled-out reference inside `docs/`.

---

## Which Issue Template Should I Use?

| Template | File | Auto Label | When to Use |
| :--- | :--- | :--- | :--- |
| **Epic (Milestone Phase)** | [epic.yml](../../.github/ISSUE_TEMPLATE/epic.yml) | `type:epic` | Starting a roadmap Phase / Milestone mapped to a `milestone/phase-*` branch |
| **Feature (User Story)** | [feature.yml](../../.github/ISSUE_TEMPLATE/feature.yml) | `type:feature` | Building a user-facing capability for Boarders, Owners, Administrators, or Collectors |
| **Bug Report** | [bug.yml](../../.github/ISSUE_TEMPLATE/bug.yml) | `type:bug` | Logging any calculation bug, security defect, UI glitch, or regression before fixing it |
| **Technical Task / Chore** | [task.yml](../../.github/ISSUE_TEMPLATE/task.yml) | `type:task` | Scaffolding, database migrations, RLS policies, refactoring, test suites, CI, or docs |
| **Decision / ADR** | [decision.yml](../../.github/ISSUE_TEMPLATE/decision.yml) | `type:decision`, `status:needs-decision` | Finalizing one of the 8 decisions in `README.md` Section 12 or any major architectural choice |

Blank issues are intentionally disabled via [config.yml](../../.github/ISSUE_TEMPLATE/config.yml) to ensure consistent Project Management tracking.

---

## Pull Request Template & Automated Enforcement

- **Template File:** [PULL_REQUEST_TEMPLATE.md](../../.github/PULL_REQUEST_TEMPLATE.md)
- **Automated CI Check:** [pr-issue-check.yml](../../.github/workflows/pr-issue-check.yml)

Every Pull Request is automatically validated against our 4-tier Milestone-Based rules:

| Promotion Tier | Source Branch | Target Branch | Required PR Link / Title |
| :--- | :--- | :--- | :--- |
| **Issue PR** | `<type>/issue-<N>-<slug>` | `milestone/<phase-slug>` | Body must include `Closes #<N>`, `Fixes #<N>`, `Resolves #<N>`, or `Refs #<N>` matching `<N>` |
| **Milestone PR** | `milestone/<phase-slug>` | `development` | Body must reference the parent Epic (`Closes #<E>` or `Refs #<E>`) |
| **Release PR** | `development` | `main` | Title must start with `release:` (e.g., `release: v0.1.0`) or link a release issue |
| **Hotfix PR** | `hotfix/issue-<N>-<slug>` | `main` | Body must reference the P0 bug issue (`Closes #<N>`) |

---

## Quick Examples

### Example Issue Title & Branch Pair

- **Issue #10 (Feature):** `[FEAT] Enforce server-side RBAC guards for Owner, Admin, and Collector`
- **Parent Epic:** `#2` (`milestone/phase-1-foundation`)
- **Branch Name:** `feat/issue-10-admin-rbac-guards`
- **Commit Messages:**
  - `feat(#10): add server-side role permission helper in src/lib/auth`
  - `test(#10): add RBAC authorization matrix unit tests`
- **PR Base → Compare:** `milestone/phase-1-foundation` ← `feat/issue-10-admin-rbac-guards`
- **PR Linked Issue Line:** `Closes #10` (and `Parent Epic: #2`)

### Example Milestone PR

- **PR Base → Compare:** `development` ← `milestone/phase-1-foundation`
- **PR Title:** `milestone(phase-1): Foundation & Security`
- **PR Linked Issue Line:** `Closes #2` (referencing the Phase 1 Epic)
