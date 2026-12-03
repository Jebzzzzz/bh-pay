# Solo Project Management & Milestone-Based Workflow

This guide defines how **BH-Pay** is planned, developed, reviewed, and released by a solo developer practicing full Project Management discipline.

## Golden Rules

1. **No code without a GitHub Issue.** Every feature, bug fix, migration, refactor, or ADR starts as a structured GitHub Issue using the forms in [`.github/ISSUE_TEMPLATE/`](../../.github/ISSUE_TEMPLATE/config.yml).
2. **Every issue belongs to a Milestone & Parent Epic** (except emergency production hotfixes).
3. **Never push directly to `main`, `development`, or `milestone/*` branches.** Every change enters via a Pull Request that passes the automated [PR Issue Link & Branch Policy Check](../../.github/workflows/pr-issue-check.yml) and your solo self-review.
4. **Never compromise BH-Pay's financial & security invariants** (see [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md) and [README Section 13](../../README.md#13-core-development-principles)).

---

## 4-Tier Milestone-Based Branching Model

```mermaid
flowchart LR
    M["main\n(Production Releases)"]
    D["development\n(Cross-Milestone Integration)"]
    MS["milestone/phase-1-foundation\n(Active Milestone / Epic)"]
    I1["task/issue-9-init-nextjs"]
    I2["feat/issue-10-admin-rbac"]
    I3["feat/issue-11-boarder-pin"]

    I1 -- "Issue PR\n(Squash Merge)" --> MS
    I2 -- "Issue PR\n(Squash Merge)" --> MS
    I3 -- "Issue PR\n(Squash Merge)" --> MS
    MS -- "Milestone PR\n(Merge / Squash)" --> D
    D -- "Release PR\n(Tag vX.Y.Z)" --> M
```

### Branch Tiers & Naming Conventions

| Tier | Branch Pattern | Cut From | Merges Into | Lifetime |
| :--- | :--- | :--- | :--- | :--- |
| **1. Production** | `main` | — | — | Permanent |
| **2. Integration** | `development` | `main` | `main` (Release PR) | Permanent |
| **3. Milestone** | `milestone/phase-<x>-<slug>` | `development` | `development` (Milestone PR) | Duration of 1 Milestone / Epic |
| **4. Issue** | `<type>/issue-<N>-<short-slug>` | `milestone/phase-<x>-<slug>` | `milestone/phase-<x>-<slug>` (Issue PR) | Duration of 1 Issue |
| **Hotfix** *(Emergency)* | `hotfix/issue-<N>-<short-slug>` | `main` | `main` (then backport to `development`) | Emergency fix only |

**Allowed `<type>` prefixes for Issue branches:**
`feat`, `fix`, `task`, `chore`, `docs`, `refactor`, `test`, `hotfix`

**Examples:**
- Milestone branch: `milestone/phase-0-governance`, `milestone/phase-1-foundation`, `milestone/phase-3-billing`
- Issue branches: `docs/issue-2-adr-rbac-matrix`, `task/issue-9-init-nextjs`, `feat/issue-14-submeter-split`, `fix/issue-22-centavo-remainder`

---

## Step-by-Step Development Lifecycle

### Step 1 — Start a Milestone (Epic Level)

When beginning a new roadmap phase (e.g., Phase 1 — Foundation & Security):
1. Ensure the GitHub **Milestone** and **Epic Issue** (`type:epic`) exist.
2. Cut the milestone branch from an up-to-date `development` branch and push it to GitHub:
   ```powershell
   git checkout development
   git pull origin development
   git checkout -b milestone/phase-1-foundation
   git push -u origin milestone/phase-1-foundation
   ```
3. Move the Epic card to **In Progress** on the GitHub Project board.

### Step 2 — Pick & Prepare an Issue

1. Open or select a child issue assigned to the active Milestone.
2. Verify it meets the **Definition of Ready** in [DEFINITION_OF_DONE.md](DEFINITION_OF_DONE.md) (clear acceptance criteria, labels, parent Epic referenced, no unresolved blocking ADRs).
3. Move the issue to **In Progress** on the Project board.
4. Cut the issue branch from the active **milestone branch**:
   ```powershell
   git checkout milestone/phase-1-foundation
   git pull origin milestone/phase-1-foundation
   git checkout -b task/issue-9-init-nextjs
   ```

### Step 3 — Implement & Make Atomic Commits

Follow **Conventional Commits** referencing the GitHub Issue number in the scope:

```text
<type>(#<issue-number>): <short imperative summary>
```

Examples:
- `chore(#9): initialize Next.js App Router with TypeScript and Tailwind`
- `feat(#10): enforce server-side admin RBAC middleware`
- `test(#14): add unit tests for deterministic centavo remainder distribution`
- `docs(#2): record ADR-0001 role permission matrix`

### Step 4 — Open an Issue PR into the Milestone Branch

1. Push your issue branch:
   ```powershell
   git push -u origin task/issue-9-init-nextjs
   ```
2. On GitHub, open a Pull Request with:
   - **Base branch:** `milestone/phase-1-foundation` *(double-check this — GitHub defaults to `main`!)*
   - **Compare branch:** `task/issue-9-init-nextjs`
3. Fill out every section of [`.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md), including `Closes #9` (or `Refs #9`).
4. Move the issue to **In Review** on the Project board.

### Step 5 — Automated Check & Solo Self-Review

1. Confirm the **PR Issue Link & Branch Policy Check** GitHub Action passes (plus future build/test CI checks).
2. Switch into **Reviewer Mode** (ideally after stepping away for 5–10 minutes):
   - Open the **Files changed** tab on GitHub and read every line as if reviewing someone else's code.
   - Verify all Acceptance Criteria and the [Issue Definition of Done](DEFINITION_OF_DONE.md#2-issue-definition-of-done-dod).
   - Leave self-review comments on anything worth noting for future context.
3. **Squash and merge** the PR into `milestone/phase-1-foundation`, then delete the merged `task/issue-9-init-nextjs` branch.

> **Important GitHub Behavior:** GitHub only auto-closes issues via `Closes #N` when a PR merges into the repository's **default branch (`main`)**. Because Issue PRs merge into `milestone/*`, manually **close the issue** (or move it to **Done** on the Project board) and check it off in the parent Epic's Child Issues list immediately after merging!

### Step 6 — Complete the Milestone (`milestone/*` → `development`)

Once all child issues in the Milestone are merged and closed:
1. Run full milestone QA (build, migrations, unit/integration/security tests, and manual walkthrough) on the `milestone/*` branch.
2. Update `CHANGELOG.md` under `[Unreleased]` with all user-facing and architectural changes from the milestone.
3. Open a **Milestone PR**:
   - **Base branch:** `development`
   - **Compare branch:** `milestone/phase-1-foundation`
   - **Title:** `milestone(phase-1): Foundation & Security`
   - **Body:** Reference the parent Epic (`Closes #<epic-number>`) and list every completed child issue.
4. Perform a final Milestone self-review against the [Milestone Definition of Done](DEFINITION_OF_DONE.md#3-milestone-definition-of-done).
5. Merge the Milestone PR into `development`, close the GitHub Milestone & parent Epic, and delete the `milestone/*` branch.

### Step 7 — Release to Production (`development` → `main`)

When one or more completed milestones in `development` are ready to ship, follow [RELEASE_PROCESS.md](RELEASE_PROCESS.md).

---

## Solo Weekly PM Cadence (Recommended)

Even when working solo, a lightweight weekly 15-minute review builds strong PM habits:

- **Plan (Start of Week):** Pick 1 active Milestone and move 1–3 well-scoped issues from `Backlog` → `Ready`. Keep Work-In-Progress (WIP) to **1 active issue at a time** to prevent half-finished branches.
- **Track (Mid-Week):** Update issue checklists and log discovered bugs or edge cases as new Backlog issues instead of expanding the current PR's scope (*prevent scope creep!*).
- **Reflect (End of Week):** Review closed issues, check Milestone progress %, and note any blockers or needed ADRs.
