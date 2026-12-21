---
layout: system
title: "Journal Spine & Atomic Write Pipeline"
headline: "Journal Spine & Atomic Write Pipeline"
subtitle: "How to show a business owner one honest money history across sales, credit, loans, and payroll—without missing transactions or counting anything twice."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/journal-spine/
pills:
  - label: "Specification"
    live: true
  - label: "Journal Spine"
  - label: "Hydration Registry"
  - label: "Four-Actor Boundary"
  - label: "Atomic Write Bundles"
nav_prev:
  href: "/engineering/fintech/kyc/"
  label: "Device Boundary & Identity Engine"
nav_next:
  href: "/engineering/software/raw-facts-and-rules/"
  label: "Raw Facts in the Database, Rules in Code"
---

## 1. The Stakes: Why Transaction History Lies

When a business owner opens their money history, they are asking a simple question: *what came in, what went out, and what do I actually owe or own?*

Two common ways of building that view silently lie to the owner:

1. **Querying only cash movements (`WHERE account_code = 'cash'`):** Credit sales and unpaid bills disappear. The owner thinks they made less—or owe nothing—until a supplier comes to collect.
2. **Querying only sales and expense tables:** Loans, payroll runs, tax remittances, asset purchases, and owner withdrawals vanish from the list. Worse, if you try to combine invoices and cash payments naively, **collecting a credit invoice gets counted twice**—once when the invoice was issued and again when the cash arrived.

At the same time, if every service writes its own accounting logic (`JournalForCreditSale` vs. `JournalForImmediateSale`), a bug or missed step in one handler can save an expense or sale **without** its matching accounting entry—leaving the books out of balance with the business.

Keeping one honest money history comes from **stacking four choices from write to read**:
1. **Feature services only report what happened** — they pass items, amounts, and contacts without picking debit/credit patterns.
2. **One accounting entry point per feature** — pure, database-free rules decide whether a transaction is cash, credit, or partial.
3. **All-or-nothing database writes** — the business record, cash ledger, stock ledger, and journal lines commit together in one PostgreSQL transaction.
4. **One journal spine for reads, bulk-loaded by event type** — inflows and outflows are queried from `journal_entries` with mathematical exclusions that prevent double-counting, then enriched in bulk.

---

## 2. The Read Path: One Journal Spine + Bulk Detail Loaders

Every financial operation posts at least one balanced entry to `journal_entries`. Instead of querying individual feature tables, the read path uses `journal_entries` as the single chronological spine.

### 2.1 Inflow & Outflow Rules

The spine selects inflows and outflows purely from ledger relationships—without knowing which feature created them—while excluding internal cash transfers, opening balances, and duplicate invoice-payment pairs:

$$\text{Inflow} = \Big(\text{Debit(Cash)} \cup \text{Debit(Receivables)}\Big) \setminus \Big(\text{Debit(Cash)} \cap \text{Credit(Receivables)}\Big)$$

$$\text{Outflow} = \Big(\text{Credit(Cash)} \cup \text{Credit(Payables)}\Big) \setminus \Big(\text{Credit(Cash)} \cap \text{Debit(Payables)}\Big)$$

- **Inflow:** Captures cash received or receivables created, while subtracting cash collections that merely settle an existing receivable.
- **Outflow:** Captures cash paid out or payables created, while subtracting cash payments that merely settle an existing payable.

### 2.2 Grouping by Event Type & Bulk Detail Loading

Each journal entry carries a server-assigned event type (such as `income_sale`, `income_payment`, `expense_inventory`, `loan_disbursement`, `payroll_run`, or `asset_purchase`).

The read service queries the spine, groups matching rows by event type, and loads the extra details (like item names and contacts) in one bulk query per group:

```mermaid
flowchart LR
    Req["GET Inflows / Outflows"] --> Spine["Spine Query on journal_entries\n(Ledger Equations + Branch/HQ Scope)"]
    Spine --> Group["Group Rows by Event Type"]
    Group -->|"income_*"| IH["Sales & Income Loader\n(Join items, contacts)"]
    Group -->|"expense_*"| EH["Expense Loader\n(Join items, contacts)"]
    Group -->|"asset_purchase"| AH["Asset Loader\n(Join assets)"]
    Group -->|"loan_*, payroll_run,\ncapital_*, tax_remittance"| PT["Direct Pass-Through\n(Return spine row directly)"]
```

- **Fail-fast loader map:** An unregistered event type fails immediately with `HTTP 500` rather than silently dropping financial rows from the user's list.
- **Categories don't control routing:** Categories classify transactions for reports (P&L, balance sheet, taxes); the journal event type is the sole key for loading details.
- **Branch & HQ visibility:** Branch sales and expenses filter by branch access, while corporate HQ flows (loans, capital, payroll, assets, taxes) appear only when HQ scope is enabled.

---

## 3. The Write Path: Strict Boundaries & All-or-Nothing Saves

On the write side, feature services never choose accounting patterns or touch debit/credit math. A compile-time check enforces a clean separation of responsibilities:

```mermaid
flowchart LR
    A1["1. Feature Services\n(Pass what happened:\nitems, amounts, contact)"] -->|"Event"| A2["2. Ledger Pipeline\n(Only layer allowed to\ncall accounting rules)"]
    A2 -->|"Pure facts"| A3["3. Accounting Rules\n(Decide debit/credit lines\nNo DB access)"]
    A3 -->|"Balanced lines"| A2
    A2 -->|"Write bundle"| A4["4. Atomic DB Writer\n(Single PostgreSQL TX:\nRecord + Cash + Stock + Journal)"]
```

### 3.1 One Entry Point Per Feature

Instead of a 3,000-line file of 40+ accounting functions, each feature gets one file and **one entry point** (one for income, one for expenses, one for assets, one for staff, etc.) split into three clear layers:

| Layer | Prefix | Responsibility |
| :--- | :--- | :--- |
| **Calculations** | `Calculate*` | Validate inputs and compute totals. |
| **Accounting** | `AssignAccountsFor*` | Decide debit/credit accounts and choose credit vs. immediate vs. partial patterns with zero DB access. |
| **Database** | `Write*` | Save the business record, cash ledger, inventory ledger, and journal lines in one atomic PostgreSQL transaction. |

### 3.2 All-or-Nothing Saves

Every financial write executes the business record and all ledger side effects inside a single PostgreSQL transaction:
- If the business record, cash update, stock update, or journal write fails, the entire transaction rolls back.
- It is structurally impossible to save an expense, sale, or inventory movement without its matching double-entry journal lines.

---

## 4. Guarantees

| Guarantee | Mechanism |
| :--- | :--- |
| **No Missing Transaction Types** | Read spine queries `journal_entries` via ledger equations rather than individual feature tables. |
| **No Double-Counting** | Subtracts cash collections and payments that only settle an existing receivable or payable. |
| **Services Don't Pick Accounting Patterns** | Feature services pass what happened; accounting rules internally choose credit, immediate, or partial legs. |
| **Compile-Time Boundary** | Automated CI check locks accounting rule calls and ledger SQL writes to their designated layers. |
| **All-or-Nothing Saves** | Business row + cash/stock subledgers + journal lines commit or roll back in one PostgreSQL transaction. |
