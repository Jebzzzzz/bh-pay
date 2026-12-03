# Definition of Ready (DoR) & Definition of Done (DoD)

Quality gates for **BH-Pay**. Because this system handles real household finances, shared bill calculations, and private payment proofs, every issue and milestone must clear these checklists.

---

## 1. Definition of Ready (DoR)

An issue may move from **Backlog** → **Ready** / **In Progress** only when:

- [ ] Created using the appropriate structured template (`Feature`, `Bug`, `Task`, or `Decision`).
- [ ] Assigned to a **Milestone** (`Phase 0`–`Phase 6`) and linked to a **Parent Epic** (with the target `milestone/*` branch identified).
- [ ] Tagged with appropriate **Type**, **Priority**, **Phase**, and **Area** labels (plus `risk:financial` / `risk:security` if applicable).
- [ ] Acceptance Criteria are explicit, testable, and small enough to complete in a single focused PR (split oversized issues into smaller child tasks).
- [ ] Any blocking policy decisions from [README Section 12](../../README.md#12-outstanding-implementation-decisions) are resolved in [`docs/adr/`](../adr/README.md).

---

## 2. Issue Definition of Done (DoD)

An Issue PR (`<type>/issue-<N>-<slug>` → `milestone/*`) may be merged only when:

### Engineering & PM Hygiene
- [ ] Every acceptance criterion on the linked GitHub Issue is fulfilled.
- [ ] PR uses [`.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md) and passes the **PR Issue Link & Branch Policy Check**.
- [ ] Solo line-by-line self-review of the full GitHub diff is completed.
- [ ] No hardcoded secrets, `.env` credentials, `console.log` debug leftovers, or unrelated file edits exist in the diff.
- [ ] Code compiles cleanly with zero TypeScript or lint errors (once Next.js/TS tooling is initialized).

### BH-Pay Financial & Security Invariants (Mandatory Where Applicable)
- [ ] **Server-Side Financial Math:** All bill splits, proration, rounding, totals, and receipt calculations run strictly on the server or in PostgreSQL using exact centavo precision (`NUMERIC(12,2)` or integer centavos — never floating-point math).
- [ ] **Display Rounding Separation:** Rounded whole-peso displays are strictly informational; breakdowns, submissions, ledgers, and receipts always store and verify exact centavo amounts.
- [ ] **Transactional Integrity:** Multi-record financial mutations (payment submission, approval, rejection, direct cash entry, reversal, cancel-and-replace) run inside PostgreSQL transactions with row-level locking (`SELECT ... FOR UPDATE`).
- [ ] **Atomic Receipt Numbering:** Official receipt numbers are generated strictly via `receipt_number_seq` and unlocked only after payment verification.
- [ ] **Zero Destructive Deletes:** Financial, occupancy, billing, payment, and receipt records use archival/deactivation or reversal flags — never destructive deletes.
- [ ] **Server-Enforced Security:** Admin RBAC, boarder PIN session checks, rate limiting, Supabase RLS policies, and private signed URLs (`payment-proofs`) are verified server-side; client-supplied IDs, roles, or totals are never trusted.
- [ ] **Append-Only Audit Trail:** Every auditable mutation writes a clear before/after record to `audit_logs`.
- [ ] **Migration Discipline:** All schema, index, sequence, RPC, and RLS changes live in version-controlled files under `supabase/migrations/`.

### Testing & Documentation
- [ ] Automated tests (unit, integration, concurrency, or RBAC/RLS per [README Section 10](../../README.md#10-testing-strategy)) are added/updated and passing.
- [ ] Relevant documentation (`docs/`, ADRs, or `README.md`) is updated if behavior, schema, or architecture changed.

---

## 3. Milestone Definition of Done

A Milestone PR (`milestone/phase-<x>-<slug>` → `development`) may be merged only when:

- [ ] Every child issue belonging to the Milestone is merged into `milestone/*`, verified, and closed.
- [ ] Parent Epic exit criteria are checked off completely.
- [ ] Full automated test suite, production build, and local database migration reset pass cleanly on the integrated `milestone/*` branch.
- [ ] Manual end-to-end walkthrough of the phase's workflows is completed and recorded in the Milestone PR description.
- [ ] [CHANGELOG.md](../../CHANGELOG.md) is updated under `[Unreleased]` with a clear summary of the milestone's deliverables.
