---
layout: system
title: "Journal Spine & Atomic Write Pipeline"
headline: "Journal Spine & Atomic Write Pipeline"
subtitle: "Unifying heterogeneous business events into one double-entry read spine while enforcing a strict four-actor write boundary."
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
  href: "/engineering/software/"
  label: "Software Engineering"
---

## 1. The Stakes: Why Transaction History Lies

When a business owner opens their money history, they are asking a simple question: *what came in, what went out, and what do I actually owe or own?*

Two common ways of building that view silently lie to the owner:

1. **Querying only cash movements (`WHERE account_code = 'cash'`):** Credit sales and unpaid bills disappear. The owner thinks they made less—or owe nothing—until a supplier comes to collect.
2. **Querying only sales and expense tables:** Loans, payroll runs, tax remittances, asset purchases, and owner withdrawals vanish from the list. Worse, if you try to combine invoices and cash payments naively, **collecting a credit invoice gets counted twice**—once when the invoice was issued and again when the cash arrived.

At the same time, if every service writes its own accounting logic (`JournalForCreditSale` vs. `JournalForImmediateSale`), a bug or missed step in one handler can save an expense or sale **without** its matching accounting entry—leaving the books out of balance with the business.

---

## 2. The Read Path: Journal Spine & Hydration Registry

Every financial operation posts at least one balanced entry to `journal_entries`. Instead of querying domain tables, the read path uses `journal_entries` as the single chronological spine.

### 2.1 Set-Theoretic Inflow & Outflow Equations

The spine selects inflows and outflows purely from ledger relationships—without domain table knowledge—while excluding duplicate collection/settlement double-counts, cash transfers, and opening balances:

$$\text{Inflow} = \Big(\text{Debit(Cash)} \cup \text{Debit(Receivables)}\Big) \setminus \Big(\text{Debit(Cash)} \cap \text{Credit(Receivables)}\Big)$$

$$\text{Outflow} = \Big(\text{Credit(Cash)} \cup \text{Credit(Payables)}\Big) \setminus \Big(\text{Credit(Cash)} \cap \text{Debit(Payables)}\Big)$$

- **Inflow:** Captures cash received or receivables created, while subtracting cash collections that merely settle an existing receivable.
- **Outflow:** Captures cash paid out or payables created, while subtracting cash payments that merely settle an existing payable.

### 2.2 Fine-Grained `source_type` & Bulk Hydration

Each journal entry carries a server-derived two-word `[domain]_[qualifier]` `source_type` (e.g., `income_sale`, `income_payment`, `expense_inventory`, `loan_disbursement`, `payroll_run`, `asset_purchase`).

The read service queries the spine, groups matching rows by `source_type`, and dispatches each group in bulk to a registered hydrator:

```mermaid
flowchart LR
    Req["GET Inflows / Outflows"] --> Spine["Spine Query on journal_entries\n(Ledger Equations + Branch/HQ Scope)"]
    Spine --> Group["Group Rows by source_type"]
    Group -->|"income_*"| IH["IncomeHydrator\n(Join incomes, items, contacts)"]
    Group -->|"expense_*"| EH["ExpenseHydrator\n(Join expenses, items, contacts)"]
    Group -->|"asset_purchase"| AH["AssetHydrator\n(Join assets)"]
    Group -->|"loan_*, payroll_run,\ncapital_*, tax_remittance"| PT["PassThroughHydrator\n(Return spine row directly)"]
```

- **Strict Registry:** An unregistered `source_type` fails fast with `HTTP 500` rather than silently dropping financial rows.
- **Categories Decoupled from Routing:** Categories classify transactions for reports (P&L, balance sheet, taxes) on domain entities (`incomes`, `expenses`, `assets`); `journal_entries.source_type` is the sole hydration key.
- **Branch & HQ Scope Filtering:** Operational flows (`income_*`, `expense_*`) filter by branch scope, while corporate HQ flows (`loan_*`, `capital_*`, `payroll_run`, `asset_purchase`, `tax_remittance`) surface only when HQ scope is enabled.

---

## 3. The Write Path: Four-Actor Boundary & Atomic Write Bundles

On the write side, domain services never choose accounting patterns or touch debit/credit math. A compile-time static audit (`ledger-pipeline`) enforces a strict **Four-Actor boundary**:

```mermaid
flowchart LR
    A1["Actor 1: Domain Services\n(Emit typed DomainEvent\n& transaction facts)"] -->|"1. DomainEvent"| A2["Actor 2: LedgerPipeline.Execute\n(Sole caller of rules/accounting)"]
    A2 -->|"2. Pure facts"| A3["Actor 3: rules/accounting/\n(AssignAccountsFor*\nNo DB access)"]
    A3 -->|"3. Balanced JournalLines"| A2
    A2 -->|"4. WriteBundle"| A4["Actor 4: AtomicWriteRepo\n(Single PostgreSQL TX:\nDomain + Cash + Stock + Journal)"]
```

### 3.1 One Entry Point Per Service

Instead of a 3,000-line monolith of 40+ pattern functions, each domain gets one file and **one entry point** (`AssignAccountsForIncome`, `AssignAccountsForExpense`, `AssignAccountsForAsset`, `AssignAccountsForStaff`, `AssignAccountsForLoan`, `AssignAccountsForInventory`, etc.) following a three-layer naming convention:

| Layer | Prefix | Responsibility |
| :--- | :--- | :--- |
| **Calculations** | `Calculate*` | Validate inputs and compute totals. |
| **Accounting** | `AssignAccountsFor*` | Decide debit/credit accounts and route internal patterns (credit vs. immediate vs. partial) with zero DB access. |
| **Repository** | `Write*` | Persist the originating domain row, cash ledger, inventory ledger, and journal lines in one atomic PostgreSQL transaction. |

### 3.2 Atomic Write Bundles

`AtomicWriteService` executes the domain record and all ledger side effects inside a single PostgreSQL transaction:
- If the domain insert, `cash_ledger` update, `inventory_ledger` update, or `journal_entries` / `journal_lines` write fails, the entire transaction rolls back.
- It is structurally impossible to persist an expense, sale, or inventory movement without its matching double-entry journal lines.

---

## 4. Guarantees

| Guarantee | Mechanism |
| :--- | :--- |
| **Zero Missing Transaction Types** | Read spine queries `journal_entries` via ledger equations rather than individual domain tables. |
| **Zero Double-Counting** | Set difference subtracts `Debit(Cash) ∩ Credit(Receivables)` and `Credit(Cash) ∩ Debit(Payables)`. |
| **Zero Pattern Coupling** | Domain services emit facts (`IncomeTransaction`); `rules/accounting/` internally chooses credit, immediate, or partial legs. |
| **Compile-Time Boundary** | Static audit locks `rules/accounting` imports exclusively to `LedgerPipeline.Execute` and SQL ledger writes to `AtomicWriteRepo`. |
| **Write-Side Atomicity** | Domain row + cash/inventory subledgers + journal lines commit or roll back in one PostgreSQL transaction. |
