## Promotion Tier

<!-- Check exactly ONE promotion tier matching this PR's source -> target branches -->
- [ ] **Issue PR:** `<type>/issue-<N>-<slug>` → `milestone/<phase-slug>`
- [ ] **Milestone PR:** `milestone/<phase-slug>` → `development`
- [ ] **Release PR:** `development` → `main`
- [ ] **Hotfix PR:** `hotfix/issue-<N>-<slug>` → `main` (and backport to `development`)

## Linked Issue & Milestone

<!-- Mandatory for Issue, Milestone, and Hotfix PRs (enforced by CI). Use Closes/Fixes/Resolves/Refs #<number>. -->
- **Primary Issue / Epic:** Closes #
- **Parent Epic (if Issue PR):** #
- **Milestone:** Phase X —

> **Note:** GitHub only auto-closes issues on merge to the default branch (`main`). When merging an Issue PR into a `milestone/*` branch, manually close the issue (or move it to **Done** on the Project board) and check it off in the parent Epic.

## Summary of Changes

<!-- Clearly explain WHAT changed and WHY. -->
-

## Type of Change

- [ ] Feature (`feat`)
- [ ] Bug Fix (`fix`)
- [ ] Technical Task / Chore (`chore` / `task`)
- [ ] Database Migration / RLS (`migration`)
- [ ] Documentation / ADR (`docs`)
- [ ] Milestone Integration (`milestone`)
- [ ] Production Release (`release`)

## BH-Pay Financial & Security Checklist

<!-- Mark applicable items [x], or strike through / mark N/A if not touched by this PR. -->
- [ ] All monetary calculations run strictly server-side / in PostgreSQL using exact centavo precision (no floating-point math)
- [ ] Multi-record financial mutations use database transactions with row-level locking (`SELECT ... FOR UPDATE`)
- [ ] Published bills, verified receipts, and historical snapshots remain immutable (no destructive deletes)
- [ ] Server-side RBAC / boarder session checks / Supabase RLS / signed URL restrictions enforced (no client-trusted IDs or totals)
- [ ] Append-only `audit_logs` entries added for every auditable action introduced here
- [ ] Schema/RLS changes are version-controlled under `supabase/migrations/`

## Testing & Verification Evidence

<!-- List exact commands executed and paste/summarize results or screenshots. -->
- [ ] Automated tests executed:
  ```text
  (paste test/build/lint commands and outcomes here)
  ```
- [ ] Manual verification steps performed:
  -

## Solo Self-Review & Definition of Done

<!-- Switch hats to reviewer mode before merging. Reference: docs/pm/DEFINITION_OF_DONE.md -->
- [ ] Reviewed my entire GitHub PR diff line-by-line
- [ ] Every acceptance criterion on the linked issue is satisfied
- [ ] No hardcoded secrets, `.env` values, debug logs, or unrelated changes included
- [ ] Relevant documentation, ADRs (`docs/adr/`), or `CHANGELOG.md` updated
- [ ] Verified target branch is correct (`milestone/*`, `development`, or `main`)
