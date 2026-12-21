---
layout: system
title: "Raw Facts in the Database, Rules in Code"
headline: "Raw Facts in the Database, Rules in Code"
subtitle: "Why country laws, tax rates, and currency rules live in testable Go code while PostgreSQL stores only raw business facts."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/raw-facts-and-rules/
pills:
  - label: "Specification"
    live: true
  - label: "Jurisdiction Decoupling"
  - label: "Pure Logic Tests"
  - label: "Zero DB Enums"
nav_prev:
  href: "/engineering/software/"
  label: "Software Engineering"
---

## 1. The Stakes

Every country handles money and tax differently.

Some currencies split into 100 minor units—Naira and kobo, Dollars and cents. Others have no minor units at all (like the Rwandan Franc, where `divisor = 1`). Tax treatments, exemptions, depreciation schedules, and filing deadlines also change at every border.

If a system is meant to be **country-agnostic**, baking currency divisors (`/ 100`), tax rate enums, or country-specific columns into the database schema is a trap: the moment you expand to a second country, stored numbers silently miscalculate or corrupt.

Instead, the architecture splits the problem in two:

- **PostgreSQL stores raw facts** (what happened, integer minor-unit amounts, opaque `supply_code` strings with zero database `CHECK` constraints or lookup tables).
- **Go code stores the rules** (`rules/jurisdictions/<code>.go`), which give financial meaning to those raw facts—currency formatting, VAT/GST treatment, depreciation schedules, tax deadlines, and notifications.

What the user sees is always **raw data + rules**.

---

## 2. Why Rules Live in Code, Not Database Tables

Country rules—tax brackets, filing deadlines, statutory exemptions, currency divisors—are **mostly static and well-documented in law**. They don't change every day.

Keeping them in Go code rather than in database config tables gives three practical wins:
1. **Whatever is law can be tested as pure logic.** You can unit-test a Finance Act change, a VAT exemption, or a depreciation schedule in milliseconds without spinning up a database or seeding config rows.
2. **Zero migration risk when laws change.** Updating a statutory schedule means editing one file (`rules/jurisdictions/ng.go`), running the test suite, and deploying—every workspace in that country gets the update cleanly.
3. **One root `Jurisdiction` aggregate, zero drift.** Country `Code` and `Currency { Code, Symbol, Divisor }` are declared once on `rules.Jurisdiction` and never duplicated on `TaxRegime` or `CommercialPricing`. Tax calculations and subscription billing cannot disagree on currency or divisor.

---

## 3. How Raw Facts Meet Rules

```mermaid
flowchart LR
    DB[("PostgreSQL\nRaw Facts Only\n(minor-unit ints, opaque supply_code)")]
    Rules["Go Jurisdiction Registry\n(rules/jurisdictions/*.go\nTax, Currency, Deadlines, Pricing)"]
    Out["Computed Output\n(Formatted Amounts, Line Tax,\nDepreciation, Notifications)"]

    DB -->|"Raw event + workspace jurisdiction"| Rules
    Rules -->|"Applies static, tested law"| Out
```

- **Opaque SKU classification:** `inventory_items.supply_code` is a plain `TEXT NULL` column with no Postgres enum. If an item's code is missing or stale, a three-gate resolver (`Jurisdiction -> Workspace VAT status -> Item supply_code`) fails safe to the standard rate and queues the item for classification, while the server overwrites any client-supplied `tax_bps`.
- **Minor-unit wire tokens:** Backend insight and notification copy never hardcodes `₦` or divides by `100`. It emits `[minor:<int64>]` tokens, and the frontend resolves the symbol and divisor from the workspace's jurisdiction.
