# Release Process & Versioning

This document defines how completed milestones integrated in `development` are promoted to production (`main`).

---

## Versioning Policy (Semantic Versioning)

BH-Pay follows [Semantic Versioning 2.0.0](https://semver.org/): `vMAJOR.MINOR.PATCH`

- **Pre-Launch (`v0.x.y`):**
  - Increment `MINOR` (`v0.1.0`, `v0.2.0`, …) for each completed roadmap Milestone promoted to `main`.
  - Increment `PATCH` (`v0.1.1`) for hotfixes or bug-fix releases between milestones.
- **General Availability (`v1.0.0`):**
  - Cut `v1.0.0` upon completing **Phase 6 — Hardening & Launch**.
- **Post-Launch (`v1.x.y`+):**
  - `MAJOR`: Breaking schema, workflow, or API changes.
  - `MINOR`: Backward-compatible new features or milestones.
  - `PATCH`: Bug fixes, security patches, or minor improvements.

---

## Step-by-Step Release Checklist (`development` → `main`)

1. **Confirm `development` is Clean & Green**
   - Verify all target Milestone PRs are merged into `development`.
   - Ensure full automated tests, typechecks, lint, and production build pass on `development`.
2. **Finalize `CHANGELOG.md`**
   - Move items from `## [Unreleased]` under a new dated heading: `## [v0.1.0] - YYYY-MM-DD`.
   - Keep a fresh empty `## [Unreleased]` section at the top.
   - Commit this changelog update via a small release-prep issue or on the final Milestone PR.
3. **Open the Release PR (`development` → `main`)**
   - **Base branch:** `main`
   - **Compare branch:** `development`
   - **PR Title:** `release: v0.1.0 — <Milestone Summary>` *(required by `pr-issue-check.yml`)*
   - **PR Description:** Summarize included Milestones/Epics, any database migrations to apply, and verification results.
4. **Merge & Tag the Release**
   - Use a **Merge commit** (not squash) when merging `development` → `main` so branch history stays aligned between `main` and `development`.
   - Create an annotated Git tag on `main`:
     ```powershell
     git checkout main
     git pull origin main
     git tag -a v0.1.0 -m "Release v0.1.0: Phase 1 — Foundation & Security"
     git push origin v0.1.0
     ```
5. **Publish GitHub Release Notes**
   - On GitHub, go to **Releases → Draft a new release**, select tag `v0.1.0`, paste the matching section from [CHANGELOG.md](../../CHANGELOG.md), and publish.
6. **Verify Deployment & Backups** *(Phase 6+)*
   - Verify Supabase production migrations applied cleanly and Vercel deployment is healthy.

---

## Emergency Hotfix Flow (`main` Patch)

If a critical bug (`P0`) hits production on `main`:
1. Create a `type:bug` + `priority:p0` GitHub Issue.
2. Cut `hotfix/issue-<N>-<short-slug>` directly from `main`.
3. Open a Hotfix PR targeting `main` (`Closes #<N>`), self-review, merge, and tag `vX.Y.(Z+1)`.
4. Immediately open a backport PR from `main` → `development` (and rebase/merge into any active `milestone/*` branch) so the fix is never lost.
