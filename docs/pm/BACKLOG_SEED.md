# Initial Backlog Seed (Phases 0–6)

Use this seed list to populate your GitHub Issues and Project Board right after finishing [GITHUB_PROJECT_SETUP.md](GITHUB_PROJECT_SETUP.md). Every item maps directly to [README.md](../../README.md) Sections 11 & 12.

---

## Phase 0 — Governance & Decisions (`milestone/phase-0-governance`)

Create the parent Epic first, then create the 8 Decision Issues using the **Decision / ADR** template so all open policy questions in `README.md` Section 12 are locked before writing business logic.

- **Epic:** `[EPIC] Phase 0: Governance & Outstanding Implementation Decisions`
  - Branch: `milestone/phase-0-governance`
  - Labels: `type:epic`, `phase:0-governance`, `priority:p0`

### Child Decision Issues (README Section 12)

1. `[DECISION] ADR-0001: Finalize Role Permission Matrix (Owner vs. Administrator vs. Collector)`
   - Target ADR: `docs/adr/0001-role-permission-matrix.md` | Labels: `type:decision`, `phase:0-governance`, `area:security-rbac`, `priority:p0`
2. `[DECISION] ADR-0002: Define Self-Service Boarder PIN Reset Verification Method`
   - Target ADR: `docs/adr/0002-self-service-pin-reset.md` | Labels: `type:decision`, `phase:0-governance`, `area:security-rbac`, `priority:p1`
3. `[DECISION] ADR-0003: Confirm 90-Day Former Boarder Access Start Event`
   - Target ADR: `docs/adr/0003-former-boarder-90-day-trigger.md` | Labels: `type:decision`, `phase:0-governance`, `area:security-rbac`, `priority:p1`
4. `[DECISION] ADR-0004: Define Proration Day-Count Convention for Room Transfers`
   - Target ADR: `docs/adr/0004-proration-day-count-convention.md` | Labels: `type:decision`, `phase:0-governance`, `area:billing`, `risk:financial`, `priority:p0`
5. `[DECISION] ADR-0005: Define Cancelled Bill Reconciliation for Already-Verified Payments`
   - Target ADR: `docs/adr/0005-cancelled-bill-reconciliation.md` | Labels: `type:decision`, `phase:0-governance`, `area:payments`, `risk:financial`, `priority:p0`
6. `[DECISION] ADR-0006: Define Overpayment Credit Application Policy (Auto vs. Manual)`
   - Target ADR: `docs/adr/0006-overpayment-credit-application.md` | Labels: `type:decision`, `phase:0-governance`, `area:payments`, `risk:financial`, `priority:p1`
7. `[DECISION] ADR-0007: Specify Data Retention Policies (Payment Proofs, Audit Logs, Archived Boarders)`
   - Target ADR: `docs/adr/0007-data-retention-policies.md` | Labels: `type:decision`, `phase:0-governance`, `area:database`, `risk:security`, `priority:p2`
8. `[DECISION] ADR-0008: Define Read-Only Offline Caching Scope & TTL`
   - Target ADR: `docs/adr/0008-offline-caching-scope.md` | Labels: `type:decision`, `phase:0-governance`, `area:boarder-portal`, `priority:p2`

---

## Phase 1 — Foundation & Security (`milestone/phase-1-foundation`)

- **Epic:** `[EPIC] Phase 1: Foundation & Security`
  - Branch: `milestone/phase-1-foundation`
  - Labels: `type:epic`, `phase:1-foundation`, `priority:p0`

### Starter Child Issues

1. `[TASK] Initialize Next.js (App Router), TypeScript, Tailwind CSS (Calm Teal tokens) & CI Lint/Test Runner`
   - Labels: `type:task`, `phase:1-foundation`, `priority:p0`
2. `[TASK] Initialize Supabase CLI, Create 0001_initial_schema.sql Migration & Local Seed Script`
   - Labels: `type:task`, `phase:1-foundation`, `area:database`, `risk:financial`, `priority:p0`
3. `[FEAT] Implement Supabase Auth Admin Login & Server-Enforced RBAC Guards`
   - Depends on: `ADR-0001` | Labels: `type:feature`, `phase:1-foundation`, `area:security-rbac`, `risk:security`, `priority:p0`
4. `[FEAT] Implement Boarder 6-Digit Hashed PIN Authentication, Rate Limiting & Signed HTTP-Only Sessions`
   - Labels: `type:feature`, `phase:1-foundation`, `area:security-rbac`, `risk:security`, `priority:p0`
5. `[TASK] Configure Row-Level Security (RLS) Policies & Supabase Storage Buckets (payment-proofs, qr-codes)`
   - Labels: `type:task`, `phase:1-foundation`, `area:database`, `area:security-rbac`, `risk:security`, `priority:p0`
6. `[TASK] Implement Append-Only Audit Log Helper & Automated Security/RBAC Smoke Tests`
   - Labels: `type:task`, `phase:1-foundation`, `area:database`, `area:security-rbac`, `priority:p1`

---

## Future Roadmap Epics (Phases 2–6)

Create these high-level Epics in `Backlog` so the Roadmap view reflects the complete product plan, then break each into detailed child issues right before starting its milestone:

- `[EPIC] Phase 2: Rooms & Boarders` (`milestone/phase-2-rooms-boarders`)
  - Room CRUD/archival, boarder lifecycle, dated `boarder_room_history`, room transfers, 90-day move-out access expiry, staff & self-service PIN resets.
- `[EPIC] Phase 3: Billing Engine` (`milestone/phase-3-billing`)
  - Configurable `billing_cycles`, flexible room/boarder inclusion, 4 split methods (`per_head`, `per_room`, `submeter`, `custom`), occupancy proration, exact centavo precision + display rounding, publication locking, cancel-and-replace reconciliation, carry-forward balances, and manual late fees.
- `[EPIC] Phase 4: Boarder Portal` (`milestone/phase-4-boarder-portal`)
  - Mobile-first `Room → Name → 6-digit PIN` login, bills/payments/rejections dashboard, full-bill multi-selection, cash request & online proof submission, and limited read-only offline viewing.
- `[EPIC] Phase 5: Verification, Receipts & Notifications` (`milestone/phase-5-verification-receipts`)
  - Collector verification queue, transactional approve/reject, direct cash entry, resubmission history, overpayment refund/credit tracking, payment reversals, atomic PDF receipts (`receipt_number_seq`), and in-system notifications.
- `[EPIC] Phase 6: Hardening & Launch` (`milestone/phase-6-hardening-launch`)
  - Full concurrency, financial, RBAC/RLS, historical-integrity, and E2E tests; backup & restoration drill; operational runbooks; Vercel production deployment.
