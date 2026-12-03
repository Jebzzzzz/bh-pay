# GitHub Repository, Project Board & Branch Protection Setup

Follow this one-time checklist on GitHub (`https://github.com/Jebzzzzz/bh-pay`) right after pushing this initial repository setup so GitHub enforces your solo Project Management workflow automatically.

---

## 1. Sync Default Branch for Templates

> **Important:** GitHub reads `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md` from your repository's **default branch** (`main`).

1. Commit and push the initial setup on `development`.
2. Merge `development` into `main` (initial bootstrap PR or fast-forward sync) so GitHub immediately activates the 5 YAML Issue Forms and the Pull Request template.

---

## 2. Create Repository Labels

Create the labels defined in [`.github/labels.yml`](../../.github/labels.yml) under **Issues → Labels** (or run the `gh` CLI snippet below once authenticated with `gh auth login`):

```powershell
# Optional: bulk-create core labels via GitHub CLI (from repo root)
gh label create "type:epic" --color 5319E7 --description "Multi-issue Milestone / Phase deliverable" --force
gh label create "type:feature" --color 0F766E --description "New user-facing capability" --force
gh label create "type:bug" --color DC2626 --description "Defect or unexpected behavior" --force
gh label create "type:task" --color 0284C7 --description "Setup, migration, refactor, test, or chore" --force
gh label create "type:decision" --color 7C3AED --description "Open policy or architectural decision (ADR)" --force
gh label create "type:docs" --color 475569 --description "Documentation or PM governance" --force

gh label create "priority:p0" --color 991B1B --description "Critical blocker / financial or security risk" --force
gh label create "priority:p1" --color EA580C --description "High priority for active milestone" --force
gh label create "priority:p2" --color CA8A04 --description "Medium priority" --force
gh label create "priority:p3" --color 64748B --description "Low priority" --force

gh label create "phase:0-governance" --color CCFBF1 --description "Phase 0 — PM setup and Section 12 decisions" --force
gh label create "phase:1-foundation" --color 99F6E4 --description "Phase 1 — Foundation & Security" --force
gh label create "phase:2-rooms-boarders" --color 5EEAD4 --description "Phase 2 — Rooms & Boarders" --force
gh label create "phase:3-billing" --color 2DD4BF --description "Phase 3 — Billing Engine" --force
gh label create "phase:4-boarder-portal" --color 14B8A6 --description "Phase 4 — Boarder Portal" --force
gh label create "phase:5-verification-receipts" --color 0D9488 --description "Phase 5 — Verification, Receipts & Notifications" --force
gh label create "phase:6-hardening-launch" --color 115E59 --description "Phase 6 — Hardening & Launch" --force

gh label create "area:boarder-portal" --color DBEAFE --description "Boarder mobile-first portal" --force
gh label create "area:admin" --color E0E7FF --description "Admin & Collector dashboards" --force
gh label create "area:billing" --color FEF3C7 --description "Billing cycles, splits, proration, late fees" --force
gh label create "area:payments" --color DCFCE7 --description "Payments, overpayments, reversals, receipts" --force
gh label create "area:security-rbac" --color FEE2E2 --description "Auth, PINs, RBAC, RLS, signed storage URLs" --force
gh label create "area:database" --color F1F5F9 --description "PostgreSQL schema, migrations, transactions" --force
gh label create "area:docs" --color E2E8F0 --description "Docs, ADRs, PM templates" --force

gh label create "risk:financial" --color B91C1C --description "Touches money math, ledgers, or receipts" --force
gh label create "risk:security" --color 9A3412 --description "Touches auth, access control, or private proofs" --force
gh label create "status:blocked" --color 1E293B --description "Blocked by dependency" --force
gh label create "status:needs-decision" --color 6D28D9 --description "Needs ADR decision before coding" --force
```

---

## 3. Create GitHub Milestones

Go to **Issues → Milestones → New milestone** and create one Milestone per roadmap phase, matching each planned `milestone/*` branch:

| Milestone Title | Planned Branch | Scope |
| :--- | :--- | :--- |
| `Phase 0: Governance & Decisions` | `milestone/phase-0-governance` | Finalize all 8 Outstanding Decisions (ADR-0001 to ADR-0008) |
| `Phase 1: Foundation & Security` | `milestone/phase-1-foundation` | Next.js, Tailwind Calm Teal, Supabase migrations, Auth, RBAC, PINs, Audit Logs |
| `Phase 2: Rooms & Boarders` | `milestone/phase-2-rooms-boarders` | Room CRUD/archival, boarder lifecycle, occupancy history, transfers, 90-day expiry, PIN resets |
| `Phase 3: Billing Engine` | `milestone/phase-3-billing` | Cycles, flexible inclusion, 4 split methods, proration, centavo precision, locking, cancel/replace, carry-forward, late fees |
| `Phase 4: Boarder Portal` | `milestone/phase-4-boarder-portal` | Room → Name → PIN flow, bill dashboard, full-bill selection, cash & online proofs, read-only offline viewing |
| `Phase 5: Verification, Receipts & Notifications` | `milestone/phase-5-verification-receipts` | Verification queue, direct cash entry, resubmissions, overpayments, reversals, atomic PDF receipts, in-system notifications |
| `Phase 6: Hardening & Launch` | `milestone/phase-6-hardening-launch` | Concurrency/security/integrity test suites, backup drill, operational runbooks, Vercel production launch |

---

## 4. Create the GitHub Projects v2 Board

1. Open the **Projects** tab in `Jebzzzzz/bh-pay` → **New project** → choose **Board** layout → name it **BH-Pay Roadmap & Delivery**.
2. Configure **Status** columns:
   - `Backlog`
   - `Ready` *(passed Definition of Ready)*
   - `In Progress` *(WIP limit: 1 active issue)*
   - `In Review` *(PR open against `milestone/*` or `development`)*
   - `Done` *(PR merged & verified)*
3. Add helpful **Custom Fields**:
   - **Priority** (`Single select`: `P0`, `P1`, `P2`, `P3`)
   - **Size** (`Single select`: `XS`, `S`, `M`, `L` — split anything `XL`!)
   - **Milestone** *(built-in GitHub field)*
4. Add a second view: **Roadmap** (grouped by **Milestone**) to visualize progress across Phases 0–6.
5. Under **Workflows** (Project automation), enable:
   - *Auto-add to project* when new issues are opened in `Jebzzzzz/bh-pay` (set Status = `Backlog`).
   - *Item closed* → move Status to `Done`.

---

## 5. Configure Branch Rulesets (Solo-Friendly)

Go to **Settings → Rules → Rulesets → New branch ruleset** and configure rules that enforce PR discipline without locking you out as a solo developer:

| Ruleset Name | Target Branch Pattern | Recommended Settings |
| :--- | :--- | :--- |
| **Protect Production (`main`)** | `main` | Require a pull request before merging (Required approvals = **0** for solo dev); Require status checks (`Enforce Issue Link & Milestone Branch Rules`); Block force pushes; Restrict deletions. |
| **Protect Integration (`development`)** | `development` | Require a pull request before merging (Required approvals = **0**); Require status checks (`Enforce Issue Link & Milestone Branch Rules`); Block force pushes; Restrict deletions. |
| **Protect Active Milestones (`milestone/*`)** | `milestone/*` | Require a pull request before merging (Required approvals = **0**); Require status checks (`Enforce Issue Link & Milestone Branch Rules`); Block force pushes. *(Allow deletion so you can delete a milestone branch after its Milestone PR merges into `development`.)* |

> **Tip:** Once you add automated build/lint/test workflows in Phase 1, add them to the **Required status checks** list across all three rulesets.
