# Boarding House Utility & Payment Management System

A mobile-first utility billing, payment collection, and financial record-keeping web application for boarding houses. Built to replace manual notebooks, spreadsheets, and group-chat tracking with a transparent, auditable system for boarding house owners, administrators, collectors, and boarders.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [User Roles & Responsibilities](#2-user-roles--responsibilities)
3. [Confirmed Business Rules](#3-confirmed-business-rules)
4. [Functional Specification](#4-functional-specification)
5. [Payment & Bill Lifecycle](#5-payment--bill-lifecycle)
6. [Database Architecture & Schema](#6-database-architecture--schema)
7. [Security, Privacy & Audit Logging](#7-security-privacy--audit-logging)
8. [Design System — Calm Teal](#8-design-system--calm-teal)
9. [Technology Stack & Project Structure](#9-technology-stack--project-structure)
10. [Testing Strategy](#10-testing-strategy)
11. [Development Roadmap](#11-development-roadmap)
12. [Outstanding Implementation Decisions](#12-outstanding-implementation-decisions)
13. [Core Development Principles](#13-core-development-principles)

---

## 1. Project Overview

### Background

Managing shared utility expenses (electricity, water, and extra house charges) manually in a boarding house frequently causes calculation mistakes, disputes over occupancy changes, confusion around unpaid balances, and lost payment proof.

### Objectives

- Automate accurate calculation and fair distribution of shared utility and extra bills.
- Provide boarders with a secure, mobile-friendly portal to inspect bills, submit payments, and download official receipts.
- Support both cash and online payment collection workflows with mandatory verification.
- Generate official, atomically numbered PDF e-receipts exclusively for verified payments.
- Preserve immutable historical occupancy, billing, payment, and audit records.
- Improve financial transparency and eliminate disputes over shared expenses.

---

## 2. User Roles & Responsibilities

Administrative access is **role-based** and strictly enforced on the server (never solely by hiding frontend UI elements).

| Role              | Access Method             | Core Responsibilities                                                                                                                                      |
| :---------------- | :------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Boarder**       | Room → Name → 6-digit PIN | View own bills, balances, payment statuses, and rejection reasons; submit cash requests or online payment proofs; view and download verified PDF receipts. |
| **Owner**         | Authenticated Admin Login | Full system administration, user/role management, rooms, boarders, billing, payments, settings, financial records, and audit logs.                         |
| **Administrator** | Authenticated Admin Login | Manage rooms, boarders, billing cycles, bills, and system settings per assigned permissions.                                                               |
| **Collector**     | Authenticated Admin Login | Verify or reject submitted payments, log direct cash payments, add manual late fees, and handle overpayments/reversals per assigned permissions.           |

> **Note:** The exact granular permission matrix across Owner, Administrator, and Collector must be finalized before implementation (see [Section 12](#12-outstanding-implementation-decisions)).

---

## 3. Confirmed Business Rules

| Category                   | Confirmed Requirement                                                                    |
| :------------------------- | :--------------------------------------------------------------------------------------- |
| **Boarder Identification** | Room → Name → 6-digit PIN (hashed, rate-limited)                                         |
| **Administration**         | Server-enforced role-based access (Owner, Administrator, Collector)                      |
| **Former Boarder Access**  | Retained for **90 days** after moving out; revoked upon expiry                           |
| **Bill Inclusion**         | Flexible room selection plus individual boarder inclusion/exclusion                      |
| **Occupant Calculation**   | Calculated and frozen at bill publication                                                |
| **Room Transfers**         | Prorated across rooms using dated occupancy history                                      |
| **Partial Payments**       | **Not allowed** on individual bills                                                      |
| **Multiple Bills**         | One payment may cover multiple full unpaid bills for the same boarder                    |
| **Payment Methods**        | Cash and Online payment                                                                  |
| **Payment Verification**   | All boarder-submitted payments require collector approval                                |
| **Online Proof**           | Screenshot/image proof is mandatory; reference number is optional                        |
| **Cash Payments**          | Supports both boarder cash requests and collector direct-entry logging                   |
| **Rejected Payments**      | Rejection reason required; immediate resubmission allowed (creates a new payment record) |
| **Published Bills**        | Completely locked (immutable after publication)                                          |
| **Bill Corrections**       | Authorized **Cancel and Replace** workflow with reconciliation & notifications           |
| **Unpaid Balances**        | Automatically carried forward across closed cycles without duplicating obligations       |
| **Late Fees**              | Manually added by authorized collectors as traceable charges                             |
| **Receipts**               | Generated and downloadable (PDF) **only after verification**                             |
| **Overpayments**           | Collector decides whether excess is **refunded** or **credited** to future bills         |
| **Payment Reversals**      | Authorized reversal with mandatory reason and preserved audit/receipt history            |
| **Financial History**      | Archival/deactivation only — never destructively delete financial records                |
| **Notifications**          | In-system notifications only (no email/SMS in v1)                                        |
| **Offline Support**        | Limited read-only offline viewing for boarders (no offline writes)                       |
| **Language**               | English only                                                                             |

---

## 4. Functional Specification

### 4.1 Boarder Portal (Mobile-First)

#### Step 1 — Secure Identification (`Room → Name → 6-digit PIN`)

1. Select an active room.
2. Select the boarder's name from that room's occupants.
3. Enter the 6-digit PIN to establish a server-verified session.

**Requirements:**

- PINs are stored exclusively as secure hashes (`boarder_credentials`) with rate-limited login attempts.
- Device convenience caching of room/name must **never** be treated as authentication.
- Boarders cannot view another boarder's records by altering client-side parameters or IDs.
- Supports both **authorized staff PIN resets** and **self-service PIN resets** backed by identity verification.
- Former boarders retain portal access for **90 days** after move-out; expired accounts are denied access.

#### Step 2 — Dashboard & Bill Selection

- Displays outstanding bills (with due dates and overdue indicators), pending submissions, rejected submissions (with rejection reasons), payment history, and verified receipts.
- Boarders select one or more **full** unpaid bills belonging to themselves.
- Bills currently under `pending_verification` are locked and non-selectable.
- The server computes the exact total from stored centavo-precision amounts.

#### Step 3 — Breakdown & Payment Submission

- Displays an itemized breakdown showing exact centavo amounts and the verified grand total.
- **Cash:** Displays collector cash handover instructions and submits a `pending` cash request.
- **Online:** Displays active payment channels (account name, copyable account number, downloadable QR code), requires uploading a payment proof screenshot/image, and accepts an optional reference number.
- Submitting displays a **Pending Verification** confirmation notice instructing the boarder to check back once verified to download their official receipt.

#### Step 4 — Verified Receipts & Offline Viewing

- Viewable official receipt page and downloadable **PDF** receipt unlock **only after approval**.
- Supports limited **read-only offline viewing** for previously loaded basic billing info; strictly blocks offline payment submission, verification, or record modification, and avoids unnecessarily caching sensitive payment proofs.

---

### 4.2 Administration & User Management

- **Rooms:** Create, rename, and deactivate/archive rooms; assign boarders and record transfers.
- **Boarders:** Add boarders, manage room assignments/transfers, deactivate moved-out boarders (preserving history), and execute verified PIN resets.
- **Occupancy History:** Track every assignment in `boarder_room_history` with effective move-in and move-out dates to power accurate proration and historical reporting.

---

### 4.3 Billing Engine

#### Configurable Cycles & Flexible Inclusion

- Manage recurring monthly `billing_cycles` (label, start/end dates, due dates, publication/closing status). Closed cycles reject new bills outside authorized correction workflows.
- Supported categories: **Electricity**, **Water**, and **Extra/Custom** (e.g., Wi-Fi, garbage, drinking water, shared maintenance).
- Collectors can target specific rooms, include all active occupants in selected rooms, and individually include or exclude specific boarders.

#### Supported Split Methods

1. **Per Head (`per_head`):** Divides total across included boarders, weighted by applicable occupancy periods.
2. **Per Room (`per_room`):** Divides total across included rooms, then distributes each room's share among its occupants.
3. **Submeter (`submeter`):**
   - `Consumption = Current Reading - Previous Reading`
   - `Room Cost = Consumption × Unit Rate`
   - Distributes each room's cost among its assigned occupants for the applicable period.
4. **Custom (`custom`):** Assigns explicit amounts to individual boarders or rooms.

#### Centavo Precision vs. Display Rounding

- All financial math runs on the server/database using exact centavo precision (`NUMERIC(12,2)` or integer centavos — **never** floating-point math).
- Indivisible centavo remainders are distributed deterministically so the sum of boarder allocations equals the exact original bill total.
- **Display Rule:** The primary boarder-facing summary card rounds upward to the nearest whole peso as an informational display only. The **exact centavo amount** is always displayed in the payment breakdown and used for payment submission, verification, financial ledgers, and official receipts.

| Value                                            |    Amount |
| :----------------------------------------------- | --------: |
| Original Bill                                    | ₱1,000.00 |
| Boarder A Actual Allocation                      |   ₱333.34 |
| Boarder B Actual Allocation                      |   ₱333.33 |
| Boarder C Actual Allocation                      |   ₱333.33 |
| Main Card Rounded Display _(Informational Only)_ |      ₱334 |

#### Published Bill Immutability, Carry-Forward & Late Fees

- **Locked Publication:** Once published, bills and assignments cannot be edited. Corrections require an authorized **Cancel & Replace** workflow that preserves the cancelled record, reconciles any verified payments, publishes a replacement bill, and notifies affected boarders.
- **Carry-Forward Balances:** Closing a billing cycle automatically surfaces unpaid obligations in the next cycle while keeping the original bill/cycle intact so each obligation is settled only once.
- **Manual Late Fees:** Authorized collectors may attach traceable late fee records (boarder/assignment, amount, reason, timestamp, actor) without modifying the original published bill.

---

### 4.4 Payment Verification, Overpayments & Reversals

- **Approve:** Runs inside a database transaction — marks payment `verified`, records verifier and timestamp, marks linked assignments `paid`, allocates an atomic receipt number, generates the official receipt record, and creates an in-system notification.
- **Reject:** Requires a reason — marks payment `rejected`, preserves the rejected record in history, reverts eligible linked assignments to `unpaid`, and notifies the boarder. Immediate resubmission creates a brand-new payment record.
- **Direct Collector Entry:** Allows authorized staff to log walk-in cash payments directly using the exact same server-side validation, immediately creating a `verified` payment and official receipt.
- **Overpayments:** Collector records excess amount, decision (`refund` or `credit` toward future bills), responsible staff member, date, and reason.
- **Payment Reversals:** Authorized reversal requires a reason, preserves both the original payment and original receipt as immutable historical records (flagged as reversed), logs the actor/timestamp, and cleanly reconciles affected bill assignments without duplicating balances.

---

### 4.5 Official Receipts & Notifications

- **Official Receipt Contents:** Unique atomic receipt number, boarding house name, boarder name, historical room name, payment date, verification date, itemized paid bills with exact centavo amounts, total paid, payment method, optional reference number, and verifying collector.
- **Atomic Numbering:** Generated strictly via a PostgreSQL sequence (`receipt_number_seq`) — never `COUNT(*) + 1`.
- **Formats:** Dedicated viewable receipt page and downloadable **PDF** export.
- **In-System Notifications:** Covers bill publication, payment submission, approval, rejection, reversal, and bill cancellation/replacement.

---

## 5. Payment & Bill Lifecycle

```text
                       [Collector Publishes Bill]
                                   │
                                   ▼
                              ( unpaid ) ─────────────────────────┐
                                │    ▲                            │
                Boarder Submits │    │ Collector Rejects          │ Collector Direct
                (Cash / Online) │    │ (Reason Required;          │ Cash Entry
                                ▼    │  History Preserved)        │
                      ( pending_verification )                    │
                                │                                 │
                       Collector Approves                         │
                                ▼                                 ▼
                             ( paid ) ◄───────────────────────────┘
                                │
                                ├──► [Official PDF Receipt Unlocked]
                                │
                                └──► (Optional) Authorized Payment Reversal
                                       └─ Preserves Payment & Receipt History
                                       └─ Reconciles Affected Assignment
```

---

## 6. Database Architecture & Schema

All financial tables enforce `ON DELETE RESTRICT` to prevent destructive cascading deletes, use `NUMERIC(12,2)` for exact monetary storage, and capture historical snapshots of boarder names, room names, occupancy details, and payment channel info.

### PostgreSQL Initial Migration (`supabase/migrations/0001_initial_schema.sql`)

```sql
-- Atomic sequence for official receipt numbering (never use COUNT(*) + 1)
CREATE SEQUENCE receipt_number_seq START 1 INCREMENT 1;

-- 1. Global Boarding House Settings (Singleton)
CREATE TABLE bh_settings (
  id INT PRIMARY KEY DEFAULT 1 CHECK (id = 1),
  bh_name TEXT NOT NULL,
  cash_instructions TEXT NOT NULL DEFAULT '',
  former_boarder_retention_days INT NOT NULL DEFAULT 90,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Administrative Users & Roles (Linked to Supabase Auth)
CREATE TABLE admin_users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE RESTRICT,
  full_name TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('owner', 'administrator', 'collector')),
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Rooms
CREATE TABLE rooms (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL UNIQUE,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  archived_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 4. Boarders
CREATE TABLE boarders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  current_room_id UUID REFERENCES rooms(id) ON DELETE RESTRICT,
  full_name TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'moved_out', 'archived')),
  moved_out_at TIMESTAMPTZ,
  portal_access_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 5. Boarder PIN Credentials (Hashed 6-digit PIN + Rate Limiting)
CREATE TABLE boarder_credentials (
  boarder_id UUID PRIMARY KEY REFERENCES boarders(id) ON DELETE RESTRICT,
  pin_hash TEXT NOT NULL,
  failed_attempts INT NOT NULL DEFAULT 0,
  locked_until TIMESTAMPTZ,
  last_reset_at TIMESTAMPTZ,
  last_reset_by UUID REFERENCES admin_users(id) ON DELETE RESTRICT,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 6. Dated Room Occupancy & Transfer History (For Proration)
CREATE TABLE boarder_room_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE RESTRICT,
  effective_from DATE NOT NULL,
  effective_to DATE,
  created_by UUID REFERENCES admin_users(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CHECK (effective_to IS NULL OR effective_to >= effective_from)
);

-- 7. Billing Cycles
CREATE TABLE billing_cycles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  label TEXT NOT NULL,
  period_start DATE NOT NULL,
  period_end DATE NOT NULL,
  default_due_date DATE NOT NULL,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'open', 'closed')),
  closed_at TIMESTAMPTZ,
  created_by UUID NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  CHECK (period_end >= period_start)
);

-- 8. Bills (Locked on Publication; Cancel & Replace Supported)
CREATE TABLE bills (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  cycle_id UUID NOT NULL REFERENCES billing_cycles(id) ON DELETE RESTRICT,
  title TEXT NOT NULL,
  category TEXT NOT NULL CHECK (category IN ('electricity', 'water', 'extra')),
  total_amount NUMERIC(12, 2) NOT NULL CHECK (total_amount >= 0),
  split_method TEXT NOT NULL CHECK (split_method IN ('per_head', 'per_room', 'submeter', 'custom')),
  due_date DATE NOT NULL,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'cancelled')),
  published_at TIMESTAMPTZ,
  published_by UUID REFERENCES admin_users(id) ON DELETE RESTRICT,
  cancelled_at TIMESTAMPTZ,
  cancelled_by UUID REFERENCES admin_users(id) ON DELETE RESTRICT,
  cancellation_reason TEXT,
  replaces_bill_id UUID REFERENCES bills(id) ON DELETE RESTRICT,
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 9. Submeter Readings (Per Room per Submeter Bill)
CREATE TABLE submeter_readings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  bill_id UUID NOT NULL REFERENCES bills(id) ON DELETE RESTRICT,
  room_id UUID NOT NULL REFERENCES rooms(id) ON DELETE RESTRICT,
  previous_reading NUMERIC(12, 3) NOT NULL CHECK (previous_reading >= 0),
  current_reading NUMERIC(12, 3) NOT NULL CHECK (current_reading >= previous_reading),
  consumption NUMERIC(12, 3) GENERATED ALWAYS AS (current_reading - previous_reading) STORED,
  unit_rate NUMERIC(12, 4) NOT NULL CHECK (unit_rate >= 0),
  room_cost NUMERIC(12, 2) NOT NULL CHECK (room_cost >= 0),
  UNIQUE (bill_id, room_id)
);

-- 10. Snapshotted Per-Boarder Bill Assignments
CREATE TABLE bill_assignments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  bill_id UUID NOT NULL REFERENCES bills(id) ON DELETE RESTRICT,
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  boarder_name_snapshot TEXT NOT NULL,
  room_name_snapshot TEXT NOT NULL,
  actual_amount_due NUMERIC(12, 2) NOT NULL CHECK (actual_amount_due >= 0),
  display_amount_due NUMERIC(12, 0) NOT NULL CHECK (display_amount_due >= 0),
  calculation_method TEXT NOT NULL,
  calculation_note TEXT,
  occupancy_snapshot JSONB NOT NULL DEFAULT '{}'::JSONB,
  status TEXT NOT NULL DEFAULT 'unpaid' CHECK (status IN ('unpaid', 'pending_verification', 'paid', 'cancelled')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (bill_id, boarder_id)
);

-- 11. Manual Traceable Late Fees
CREATE TABLE late_fees (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  bill_assignment_id UUID REFERENCES bill_assignments(id) ON DELETE RESTRICT,
  amount NUMERIC(12, 2) NOT NULL CHECK (amount > 0),
  reason TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'unpaid' CHECK (status IN ('unpaid', 'pending_verification', 'paid', 'waived')),
  added_by UUID NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 12. Online Payment Channels
CREATE TABLE payment_channels (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  provider_name TEXT NOT NULL,
  account_name TEXT NOT NULL,
  account_number TEXT NOT NULL,
  qr_code_path TEXT,
  is_active BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 13. Payments (Boarder Submissions & Collector Direct Logs)
CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  channel_id UUID REFERENCES payment_channels(id) ON DELETE RESTRICT,
  channel_snapshot JSONB,
  payment_method TEXT NOT NULL CHECK (payment_method IN ('cash', 'online')),
  submission_source TEXT NOT NULL CHECK (submission_source IN ('boarder_portal', 'collector_direct')),
  total_amount NUMERIC(12, 2) NOT NULL CHECK (total_amount >= 0),
  reference_number TEXT,
  proof_storage_path TEXT,
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'verified', 'rejected', 'reversed')),
  rejection_reason TEXT,
  submitted_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  verified_at TIMESTAMPTZ,
  verified_by UUID REFERENCES admin_users(id) ON DELETE RESTRICT
);

-- 14. Payment-to-Bill Assignment Mapping
CREATE TABLE payment_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id UUID NOT NULL REFERENCES payments(id) ON DELETE RESTRICT,
  bill_assignment_id UUID NOT NULL REFERENCES bill_assignments(id) ON DELETE RESTRICT,
  amount NUMERIC(12, 2) NOT NULL CHECK (amount >= 0),
  UNIQUE (payment_id, bill_assignment_id)
);

-- 15. Official Verified Receipts (Immutable Historical Record)
CREATE TABLE receipts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id UUID NOT NULL UNIQUE REFERENCES payments(id) ON DELETE RESTRICT,
  receipt_number TEXT NOT NULL UNIQUE,
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  receipt_snapshot JSONB NOT NULL,
  is_reversed BOOLEAN NOT NULL DEFAULT FALSE,
  issued_by UUID NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  issued_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 16. Overpayment Decisions (Refund or Future Credit)
CREATE TABLE overpayment_records (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id UUID NOT NULL REFERENCES payments(id) ON DELETE RESTRICT,
  boarder_id UUID NOT NULL REFERENCES boarders(id) ON DELETE RESTRICT,
  excess_amount NUMERIC(12, 2) NOT NULL CHECK (excess_amount > 0),
  decision TEXT NOT NULL CHECK (decision IN ('refund', 'credit')),
  remaining_credit NUMERIC(12, 2) NOT NULL DEFAULT 0 CHECK (remaining_credit >= 0),
  reason TEXT NOT NULL,
  decided_by UUID NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 17. Payment Reversals
CREATE TABLE payment_reversals (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  payment_id UUID NOT NULL REFERENCES payments(id) ON DELETE RESTRICT,
  receipt_id UUID REFERENCES receipts(id) ON DELETE RESTRICT,
  reason TEXT NOT NULL,
  reversed_by UUID NOT NULL REFERENCES admin_users(id) ON DELETE RESTRICT,
  reversed_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 18. In-System Notifications
CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  recipient_type TEXT NOT NULL CHECK (recipient_type IN ('boarder', 'admin')),
  recipient_id UUID NOT NULL,
  event_type TEXT NOT NULL,
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  is_read BOOLEAN NOT NULL DEFAULT FALSE,
  metadata JSONB NOT NULL DEFAULT '{}'::JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 19. Immutable Audit Logs
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  actor_type TEXT NOT NULL CHECK (actor_type IN ('admin', 'boarder', 'system')),
  actor_id UUID,
  actor_role TEXT,
  action TEXT NOT NULL,
  entity_type TEXT NOT NULL,
  entity_id UUID,
  before_state JSONB,
  after_state JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Core Performance Indexes
CREATE INDEX idx_boarders_room ON boarders(current_room_id, status);
CREATE INDEX idx_room_history_boarder ON boarder_room_history(boarder_id, effective_from, effective_to);
CREATE INDEX idx_bills_cycle_status ON bills(cycle_id, status);
CREATE INDEX idx_bill_assignments_boarder_status ON bill_assignments(boarder_id, status);
CREATE INDEX idx_payments_boarder_status ON payments(boarder_id, status);
CREATE INDEX idx_payment_items_assignment ON payment_items(bill_assignment_id);
CREATE INDEX idx_notifications_recipient ON notifications(recipient_type, recipient_id, is_read);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id, created_at DESC);
```

### Concurrency & Transaction Guarantees

- **Row-Level Locking (`SELECT ... FOR UPDATE`):** All payment submission, approval, rejection, direct logging, and reversal operations run inside PostgreSQL transactions that lock the affected `bill_assignments` to prevent double submissions under concurrent requests.
- **Server-Side Totals:** Payment totals are always calculated on the server by summing the locked `bill_assignments.actual_amount_due` rows and validating single-boarder ownership.

---

## 7. Security, Privacy & Audit Logging

- **Authentication & Sessions:**
  - Administrative staff authenticate via Supabase Auth with server-enforced RBAC checks.
  - Boarders authenticate via hashed 6-digit PINs with rate limiting and signed HTTP-only sessions; client-supplied boarder IDs are never trusted.
  - The Supabase service-role key is strictly server-side and never exposed to the browser.
- **Storage Isolation:**
  - `payment-proofs` **(Private Bucket):** Validates MIME type & file size, stores under unique non-guessable paths, and serves temporary signed URLs strictly after authorization checks (uploading boarder or authorized staff only).
  - `qr-codes` **(Public Read, Staff Write):** Stores public payment channel QR images managed solely by authorized staff.
- **Audit Trail:**
  - Logs bill creation/publication, cancellation/replacement, room/boarder updates, occupancy transfers, payment submissions/approvals/rejections/reversals, overpayment decisions, manual late fees, PIN resets, and role changes.
  - Audit records are append-only and cannot be modified or deleted through application workflows.
- **Backups & Recovery:**
  - Scheduled automated backups with periodic restoration drills covering database tables, migrations, storage configuration, receipt history, and payment proof objects.

---

## 8. Design System — Calm Teal

### Color Palette

| Role                   | CSS Token                                | Hex                   | Usage                                                          |
| :--------------------- | :--------------------------------------- | :-------------------- | :------------------------------------------------------------- |
| **Primary**            | `--color-primary`                        | `#0F766E`             | Main CTAs, active step indicator, navigation emphasis          |
| **Primary Hover**      | `--color-primary-hover`                  | `#115E59`             | Button hover / active states                                   |
| **Primary Soft**       | `--color-primary-soft`                   | `#CCFBF1`             | Selected bill card highlight, active pills, subtle accents     |
| **Background**         | `--color-bg`                             | `#F8FAFC`             | Application page canvas                                        |
| **Surface**            | `--color-surface`                        | `#FFFFFF`             | Cards, dialogs, official PDF receipt canvas                    |
| **Border**             | `--color-border`                         | `#E2E8F0`             | Dividers, card borders, input outlines                         |
| **Primary Text**       | `--color-text`                           | `#0F172A`             | Headings, currency amounts, boarder names                      |
| **Muted Text**         | `--color-muted`                          | `#64748B`             | Due dates, split formulas, secondary metadata                  |
| **Verified / Paid**    | `--color-paid` / `--color-paid-bg`       | `#15803D` / `#DCFCE7` | Verified badges, paid status pills, receipt verification stamp |
| **Pending**            | `--color-pending` / `--color-pending-bg` | `#B45309` / `#FEF3C7` | Pending verification status badges and confirmation banners    |
| **Overdue / Rejected** | `--color-overdue` / `--color-overdue-bg` | `#DC2626` / `#FEE2E2` | Overdue badges, rejection notices, reversal warnings           |

### CSS Tokens

```css
:root {
  --color-primary: #0f766e;
  --color-primary-hover: #115e59;
  --color-primary-soft: #ccfbf1;
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-border: #e2e8f0;
  --color-text: #0f172a;
  --color-muted: #64748b;
  --color-paid: #15803d;
  --color-paid-bg: #dcfce7;
  --color-pending: #b45309;
  --color-pending-bg: #fef3c7;
  --color-overdue: #dc2626;
  --color-overdue-bg: #fee2e2;
}
```

### Layout & Print Guidelines

- **Boarder Portal:** Mobile-first single-column flow optimized for touch screens.
- **Admin / Collector Dashboard:** Desktop-oriented data tables and review queues, remaining usable on smaller viewports where practical.
- **Receipts:** Clean white (`#FFFFFF`) canvas with dark ink (`#0F172A`) and subtle Calm Teal / Verified Green accents tailored for crisp PDF export and printing.

---

## 9. Technology Stack & Project Structure

| Layer                  | Technology                                                                 |
| :--------------------- | :------------------------------------------------------------------------- |
| **Frontend Framework** | Next.js (App Router)                                                       |
| **Language**           | TypeScript                                                                 |
| **Styling**            | Tailwind CSS (Calm Teal tokens)                                            |
| **Database**           | Supabase PostgreSQL                                                        |
| **Migrations**         | Supabase CLI (`supabase/migrations/`)                                      |
| **Authentication**     | Supabase Auth (Admin RBAC) + Custom Hashed 6-digit PIN Sessions (Boarders) |
| **File Storage**       | Supabase Storage (`payment-proofs` private, `qr-codes` public-read)        |
| **Receipt Export**     | Server/client PDF generation + print-ready receipt view                    |
| **Deployment**         | Vercel                                                                     |

```text
bh-pay/
├── .github/
│   ├── ISSUE_TEMPLATE/            # Interactive YAML Issue Forms (epic, feature, bug, task, decision)
│   ├── workflows/                 # CI guardrails (PR issue-link & milestone branch policy check)
│   ├── PULL_REQUEST_TEMPLATE.md   # Auto-loaded PR template with BH-Pay checklists
│   └── labels.yml                 # Canonical GitHub label taxonomy
├── docs/
│   ├── README.md                  # Central Documentation & Solo PM Hub
│   ├── pm/                        # Workflow, DoR/DoD, Project board setup, Backlog seed, Releases
│   ├── templates/                 # Guide & examples for Issue and PR templates
│   ├── adr/                       # Architecture Decision Records (mapped to Section 12)
│   └── architecture/              # Directory boundaries and technical architecture notes
├── supabase/
│   ├── migrations/                # Version-controlled SQL schema, RPCs & RLS policies
│   └── seed.sql                   # Local development seed data
├── src/
│   ├── app/
│   │   ├── (boarder)/             # Room -> Name -> PIN login, dashboard, payment wizard, receipts
│   │   ├── (admin)/               # Owner / Admin / Collector dashboards, billing, approvals, audits
│   │   └── api/                   # Authenticated server endpoints & transactional RPC wrappers
│   ├── components/
│   │   ├── boarder/               # PIN pad, bill selection cards, payment channel display
│   │   ├── admin/                 # Split calculators, verification queue, audit viewer
│   │   ├── receipts/              # Official receipt view & PDF export generator
│   │   └── ui/                    # Shared Calm Teal UI primitives
│   ├── lib/
│   │   ├── auth/                  # RBAC guards, boarder PIN hashing & rate limiter
│   │   ├── billing/               # Centavo splitters, proration engine, display rounding
│   │   ├── supabase/              # Server & client Supabase helpers
│   │   └── audit/                 # Append-only audit log helpers
│   └── tests/
│       ├── unit/                  # Billing math, proration, rounding & RBAC unit tests
│       ├── integration/           # Transaction, concurrency locking, RLS & API tests
│       └── e2e/                   # End-to-end boarder and collector workflow tests
├── CHANGELOG.md                   # Semantic Versioning release history
├── CONTRIBUTING.md                # Solo PM contribution rules
└── README.md
```

> **Project Management & Documentation Hub:** See [docs/README.md](docs/README.md) for the complete solo Project Management handbook, Milestone-Based workflow ([docs/pm/WORKFLOW.md](docs/pm/WORKFLOW.md)), and Issue/PR templates guide ([docs/templates/README.md](docs/templates/README.md)).

---

## 10. Testing Strategy

- **Billing Math Unit Tests:** All 4 split methods, deterministic centavo remainder distribution, upward whole-peso display rounding vs. exact calculation invariants, and room-transfer occupancy proration.
- **Financial & Concurrency Tests:** Simultaneous payment submissions on the same assignment, atomic receipt sequence uniqueness, cancel-and-replace reconciliation, carry-forward non-duplication, overpayment handling, and payment reversals.
- **Security & Authorization Tests:** Server-side RBAC matrix checks, boarder PIN rate limiting, cross-boarder ID tampering prevention, 90-day former-boarder expiry enforcement, RLS policies, and signed URL proof access restrictions.
- **Historical Integrity Tests:** Verify room renames, boarder transfers, move-outs, channel edits, and bill cancellations never mutate historical receipts or past bill snapshots.
- **End-to-End Workflows:** Full mobile boarder journey and collector verification/receipt download flows.

---

## 11. Development Roadmap

- **Phase 1 — Foundation & Security:** Initialize Next.js + TypeScript + Tailwind + Supabase migrations; build Admin Auth + RBAC, Boarder PIN auth + rate limiting, RLS/storage policies, and audit-log foundation.
- **Phase 2 — Rooms & Boarders:** Implement room CRUD/archival, boarder lifecycle, dated occupancy history, room transfers, 90-day move-out access expiry, and PIN reset workflows.
- **Phase 3 — Billing Engine:** Implement configurable cycles, flexible room/boarder inclusion, all 4 split methods, occupancy proration, centavo precision + display rounding, publication locking, cancel-and-replace, carry-forward balances, and manual late fees.
- **Phase 4 — Boarder Portal:** Build Room → Name → PIN flow, bill/payment/rejection dashboard, full-bill selection, cash & online payment submission with proof upload, and limited read-only offline viewing.
- **Phase 5 — Verification, Receipts & Notifications:** Build collector verification queue, direct cash logging, resubmission handling, overpayments, reversals, atomic PDF receipts, and in-system notifications.
- **Phase 6 — Hardening & Launch:** Run full security, concurrency, historical-integrity, mobile UX, and backup-restoration tests; document operational procedures and deploy to Vercel.

---

## 12. Outstanding Implementation Decisions

The following policy and edge-case details should be explicitly finalized before writing production code (tracked as `ADR-0001` through `ADR-0008` in [docs/adr/README.md](docs/adr/README.md)):

- [ ] **1. Role Permission Matrix:** Exact capability grid for Owner vs. Administrator vs. Collector.
- [ ] **2. Self-Service PIN Reset Verification:** Exact identity-verification method for boarders resetting their own PIN.
- [ ] **3. 90-Day Access Start Event:** Confirm whether the 90-day clock begins on the recorded `moved_out_at` date or another trigger.
- [ ] **4. Proration Day-Count Convention:** Define inclusive/exclusive day rules for move-in and move-out dates during room transfers.
- [ ] **5. Cancelled Bill Reconciliation:** Define exact financial handling when a cancelled bill already has verified payments (e.g., auto-credit vs. refund workflow).
- [ ] **6. Overpayment Credit Application:** Decide whether overpayment credits apply automatically to the oldest unpaid bill or require manual collector allocation.
- [ ] **7. Data Retention Policies:** Specify retention durations for payment proof images, audit logs, and archived boarder records.
- [ ] **8. Offline Caching Scope:** Define exact non-sensitive fields permitted for offline viewing and their cache expiration TTL.

---

## 13. Core Development Principles

- Perform all financial calculations strictly on the server or database.
- Keep published financial records immutable through standard workflows.
- Make every financial mutation traceable via append-only audit logs.
- Never destructively delete historical financial records.
- Never trust client-supplied identity, roles, or payment totals.
- Wrap all multi-record financial operations in database transactions with row locking.
- Manage all schema and RLS changes exclusively through version-controlled migrations.
- Prioritize financial correctness, security, and record preservation over convenience.
