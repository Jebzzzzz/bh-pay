# Architecture Decision Records (ADRs)

Architecture Decision Records document significant policy, business-rule, and technical choices for **BH-Pay**—preserving **why** a decision was made, what alternatives were weighed, and what consequences follow.

## How to Record a Decision

1. Open a GitHub Issue using the [Decision / ADR template](../../.github/ISSUE_TEMPLATE/decision.yml).
2. Create a branch from the active milestone branch (e.g., `docs/issue-2-adr-rbac-matrix` off `milestone/phase-0-governance`).
3. Copy [0000-template.md](0000-template.md) to `docs/adr/000X-short-title.md` and complete all sections.
4. Update the status table below from `Proposed` → `Accepted`, link the ADR file, and check off the corresponding item in [README.md Section 12](../../README.md#12-outstanding-implementation-decisions).
5. Open an Issue PR linking `Closes #<issue-number>`.

---

## Decision Log (Pre-Mapped to README Section 12)

| ADR | Title | Status | Linked Issue | Target File |
| :--- | :--- | :--- | :--- | :--- |
| **ADR-0001** | Role Permission Matrix (Owner vs. Administrator vs. Collector) | `Proposed` | *TBD* | `0001-role-permission-matrix.md` |
| **ADR-0002** | Self-Service Boarder PIN Reset Verification Method | `Proposed` | *TBD* | `0002-self-service-pin-reset.md` |
| **ADR-0003** | 90-Day Former Boarder Access Start Event | `Proposed` | *TBD* | `0003-former-boarder-90-day-trigger.md` |
| **ADR-0004** | Proration Day-Count Convention for Room Transfers | `Proposed` | *TBD* | `0004-proration-day-count-convention.md` |
| **ADR-0005** | Cancelled Bill Reconciliation for Already-Verified Payments | `Proposed` | *TBD* | `0005-cancelled-bill-reconciliation.md` |
| **ADR-0006** | Overpayment Credit Application Policy (Auto vs. Manual) | `Proposed` | *TBD* | `0006-overpayment-credit-application.md` |
| **ADR-0007** | Data Retention Policies (Payment Proofs, Audit Logs, Archived Boarders) | `Proposed` | *TBD* | `0007-data-retention-policies.md` |
| **ADR-0008** | Read-Only Offline Caching Scope & Expiration TTL | `Proposed` | *TBD* | `0008-offline-caching-scope.md` |

> **Statuses:** `Proposed` → `Accepted` → `Superseded by ADR-XXXX` / `Deprecated`
