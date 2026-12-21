---
layout: system
title: "Raw Facts in the Database, Rules in Code"
headline: "Raw Facts in the Database, Rules in Code"
subtitle: "How to build financial software for any country from day one without touching your database schema every time a currency or tax law changes."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/raw-facts-and-rules/
pills:
  - label: "Specification"
    live: true
  - label: "Jurisdiction Decoupling"
  - label: "Pure Logic Tests"
  - label: "Zero DB Enums"
nav_prev:
  href: "/engineering/software/journal-spine/"
  label: "Journal Spine & Atomic Write Pipeline"
nav_next:
  href: "/engineering/software/direct-commit-and-live-sync/"
  label: "Why We Killed Offline Mode for Real-Time Sync"
---

## 1. The Stakes

Every country handles money and tax differently.

Some currencies split into 100 minor units—Naira and kobo, Dollars and cents. Others have no minor units at all (like the Rwandan Franc, where `divisor = 1`). Tax treatments, exemptions, depreciation schedules, and filing deadlines also change at every border.

If a system is meant to be **country-agnostic**, baking currency divisors (`/ 100`), tax rate enums, or country-specific columns into the database schema is a trap: the moment you expand to a second country, stored numbers silently miscalculate or corrupt.

Staying country-agnostic without schema rewrites comes from **stacking four choices together**:
1. **Store only raw facts in PostgreSQL** — whole-number minor units and plain-text item tax tags, with zero currency divisors or country enums in the schema.
2. **Keep static country laws in compiled Go code** — currency divisors, VAT rates, exemptions, depreciation rules, and filing deadlines live in testable code (`rules/jurisdictions/<code>.go`), not config tables.
3. **Declare country code and currency once** — tax calculations and subscription billing read from the same root country definition so they can never drift.
4. **Format at the edge** — backend messages emit neutral amount placeholders instead of hardcoded currency symbols, and the client formats them using the workspace's country rules.

What the user sees is always **raw data + rules**.

---

## 2. Why Rules Live in Code, Not Database Tables

Country rules—tax brackets, filing deadlines, statutory exemptions, currency divisors—are **mostly static and well-documented in law**. They don't change every day.

Keeping them in Go code rather than in database config tables gives three practical wins:
1. **Whatever is law can be tested as pure logic.** You can unit-test a Finance Act change, a VAT exemption, or a depreciation schedule in milliseconds without spinning up a database or seeding config rows.
2. **Zero migration risk when laws change.** Updating a statutory schedule means editing one file (`rules/jurisdictions/ng.go`), running the test suite, and deploying—every workspace in that country gets the update cleanly.
3. **One country definition, zero drift.** Country code and currency (`code`, `symbol`, `divisor`) are declared once per country and never repeated inside tax rules or subscription pricing. Tax calculations and billing cannot disagree on currency or divisor.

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

- **Flexible item tax tags:** Each catalog item stores a plain text tax-category tag with no database enum. When calculating tax on a sale, the backend checks three things in order—does the country have sales tax, is the business registered, and does the item have a matching category. If the tag is missing or stale, it safely defaults to the standard rate and queues the item for classification, while the server overwrites any client-submitted tax rate.
- **Currency placeholders instead of hardcoded symbols:** Backend insight and notification text never hardcodes `₦` or divides by `100`. It emits neutral amount placeholders, and the frontend formats them using the workspace's country rules.
