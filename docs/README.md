# BH-Pay Documentation & Solo Project Management Hub

Welcome to the central documentation hub for the **Boarding House Utility & Payment Management System (`bh-pay`)**.

This repository is managed using **solo Project Management discipline**: every code change, migration, architectural decision, and release is tracked through a GitHub Issue and delivered through a **4-tier Milestone-Based workflow** (`main` ← `development` ← `milestone/*` ← `<type>/issue-N-slug`).

---

## Quick Navigation

### Project Management & Governance (`docs/pm/`)

| Document | Purpose |
| :--- | :--- |
| [WORKFLOW.md](pm/WORKFLOW.md) | End-to-end solo PM lifecycle, 4-tier Milestone-Based branching, Conventional Commits, and self-review protocol |
| [DEFINITION_OF_DONE.md](pm/DEFINITION_OF_DONE.md) | Definition of Ready (DoR), Issue DoD, and Milestone DoD aligned with BH-Pay's financial & security invariants |
| [GITHUB_PROJECT_SETUP.md](pm/GITHUB_PROJECT_SETUP.md) | Step-by-step setup for GitHub Projects v2 Kanban board, Milestones, Labels, and Branch Protection rules |
| [BACKLOG_SEED.md](pm/BACKLOG_SEED.md) | Ready-to-create starter Epics, Phase 0 Decision Issues (README Section 12), and Phase 1 Foundation Issues |
| [RELEASE_PROCESS.md](pm/RELEASE_PROCESS.md) | Semantic Versioning, `development` → `main` Release PR checklist, tagging, and changelog maintenance |

### GitHub Issue & Pull Request Templates (`docs/templates/` & `.github/`)

| Resource | Location |
| :--- | :--- |
| **Templates Guide & Examples** | [docs/templates/README.md](templates/README.md) |
| **Pull Request Template** | [.github/PULL_REQUEST_TEMPLATE.md](../.github/PULL_REQUEST_TEMPLATE.md) |
| **Epic Issue Form** | [.github/ISSUE_TEMPLATE/epic.yml](../.github/ISSUE_TEMPLATE/epic.yml) |
| **Feature Issue Form** | [.github/ISSUE_TEMPLATE/feature.yml](../.github/ISSUE_TEMPLATE/feature.yml) |
| **Bug Report Form** | [.github/ISSUE_TEMPLATE/bug.yml](../.github/ISSUE_TEMPLATE/bug.yml) |
| **Technical Task Form** | [.github/ISSUE_TEMPLATE/task.yml](../.github/ISSUE_TEMPLATE/task.yml) |
| **Decision / ADR Form** | [.github/ISSUE_TEMPLATE/decision.yml](../.github/ISSUE_TEMPLATE/decision.yml) |
| **Label Taxonomy** | [.github/labels.yml](../.github/labels.yml) |
| **PR Governance CI Check** | [.github/workflows/pr-issue-check.yml](../.github/workflows/pr-issue-check.yml) |

### Architecture & Decisions (`docs/adr/` & `docs/architecture/`)

| Document | Purpose |
| :--- | :--- |
| [Architecture Decision Records (ADRs)](adr/README.md) | Decision log pre-mapped to the 8 Outstanding Implementation Decisions from `README.md` Section 12 |
| [ADR Template](adr/0000-template.md) | Standard template for recording finalized policy and architectural choices |
| [Folder Structure & Boundaries](architecture/FOLDER_STRUCTURE.md) | Directory ownership and architectural boundaries for `src/`, `supabase/`, `docs/`, and `.github/` |

### Root Project Documents

| Document | Purpose |
| :--- | :--- |
| [README.md](../README.md) | Full Product Requirements, Business Rules, SQL Schema, Calm Teal Design System, and 6-Phase Roadmap |
| [CONTRIBUTING.md](../CONTRIBUTING.md) | Quick-reference contribution and solo PM rules surfaced directly by GitHub |
| [CHANGELOG.md](../CHANGELOG.md) | Versioned release history following Keep a Changelog |

---

## Solo PM Starting Checklist (Day 1)

1. Commit and push this initial repository structure to `development` (and sync `main` so GitHub activates `.github/ISSUE_TEMPLATE/` from the default branch).
2. Follow [GITHUB_PROJECT_SETUP.md](pm/GITHUB_PROJECT_SETUP.md) to create your **GitHub Project Kanban board**, **Milestones (Phases 0–6)**, **Labels**, and **Branch Rulesets**.
3. Create your initial backlog from [BACKLOG_SEED.md](pm/BACKLOG_SEED.md), starting with **Phase 0** (`milestone/phase-0-governance`) to lock down the 8 decisions in [docs/adr/README.md](adr/README.md).
4. Begin **Phase 1** (`milestone/phase-1-foundation`) with your first tracked implementation issue (initializing Next.js, TypeScript, Tailwind CSS Calm Teal tokens, and Supabase CLI).
