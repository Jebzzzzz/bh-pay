# Project Folder Structure & Architectural Boundaries

This document defines the responsibility of every directory in `bh-pay` so code stays modular, auditable, and aligned with [README.md Section 9](../../README.md#9-technology-stack--project-structure) and [Section 13](../../README.md#13-core-development-principles).

---

## Repository Map

```text
bh-pay/
├── .github/
│   ├── ISSUE_TEMPLATE/         # Structured GitHub YAML Issue Forms (blank issues disabled)
│   ├── workflows/              # GitHub Actions (PR issue-link guardrail, future CI tests/build)
│   ├── PULL_REQUEST_TEMPLATE.md# Auto-loaded PR template with BH-Pay security/financial checklists
│   └── labels.yml              # Canonical GitHub label taxonomy
├── docs/
│   ├── README.md               # Documentation & Solo PM Hub index
│   ├── pm/                     # Workflow, DoR/DoD, GitHub Project setup, Backlog Seed, Releases
│   ├── templates/              # Guide & examples for Issue and PR templates
│   ├── adr/                    # Architecture Decision Records (mapped to README Section 12)
│   └── architecture/           # Directory boundaries and technical architecture notes
├── supabase/
│   ├── migrations/             # Version-controlled SQL schema, sequences, RPCs & RLS policies
│   └── seed.sql                # Deterministic local development seed data
├── src/
│   ├── app/
│   │   ├── (boarder)/          # Mobile-first Boarder Portal routes (PIN login, dashboard, wizard, receipts)
│   │   ├── (admin)/            # Admin / Owner / Collector routes (rooms, boarders, billing, approvals, audits)
│   │   └── api/                # Authenticated server route handlers & transactional RPC wrappers
│   ├── components/
│   │   ├── boarder/            # PIN pad, bill selection cards, payment channel display, offline banner
│   │   ├── admin/              # Split calculators, verification queue, audit log viewer, late fee forms
│   │   ├── receipts/           # Official print-ready receipt view & PDF export components
│   │   └── ui/                 # Shared Calm Teal UI primitives (buttons, cards, status pills, dialogs)
│   ├── lib/
│   │   ├── auth/               # Server-side RBAC guards, boarder 6-digit PIN hashing, rate limiting & sessions
│   │   ├── billing/            # Exact centavo splitters, occupancy proration engine, upward display rounding
│   │   ├── supabase/           # Server & browser Supabase client factories (service-role strictly server-only)
│   │   └── audit/              # Append-only audit_logs helpers
│   └── tests/
│       ├── unit/               # Pure unit tests (billing math, proration, rounding, RBAC helpers)
│       ├── integration/        # DB transaction, concurrency locking, RLS, and API route tests
│       └── e2e/                # End-to-end mobile boarder and collector workflows
├── .gitignore                  # Ignored build artifacts, dependencies, secrets, and local temp files
├── CHANGELOG.md                # Release history (Keep a Changelog format)
├── CONTRIBUTING.md             # Root GitHub-linked solo PM rules
└── README.md                   # Product specification, schema, design system, and roadmap
```

---

## Strict Boundary Rules

1. **No Financial Math in UI Components:**
   - Components under `src/components/` and `src/app/` may format currency or render server-provided amounts, but **must never** compute bill splits, proration weights, or authoritative payment totals.
   - All authoritative financial math belongs in `src/lib/billing/` (server-only) and PostgreSQL RPCs in `supabase/migrations/`.
2. **Service-Role Key Isolation:**
   - The Supabase service-role client inside `src/lib/supabase/` must only be imported by server code (`src/app/api/`, Server Actions, or server-only modules) — never inside `"use client"` components.
3. **Database Changes Are Migration-Only:**
   - Never apply ad-hoc schema, sequence, trigger, or RLS changes in the Supabase dashboard without a matching sequential migration file in `supabase/migrations/`.
4. **Placeholder Cleanup:**
   - Empty folders currently contain `.gitkeep` placeholders so Git tracks the architecture before Phase 1 coding starts. Remove a folder's `.gitkeep` file in the same Issue PR that introduces its first real source file.
