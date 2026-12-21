---
layout: system
title: "Designing for 100–150ms Under Complex Operations"
headline: "Designing for 100–150ms Under Complex Operations"
subtitle: "Why ORMs were cut, why sqlc and Go were non-negotiable, and how splitting database pools keeps PostgreSQL query plans warm."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/sub-150ms-backend-architecture/
pills:
  - label: "Specification"
    live: true
  - label: "100–150ms Target"
  - label: "sqlc & Plan Caching"
  - label: "4-Pool Isolation"
nav_prev:
  href: "/engineering/software/"
  label: "Software Engineering"
---

## 1. The Stakes

This isn't a passive CRUD app. A single user action—recording a sale, updating inventory, running accounting rules, coordinating delivery—triggers heavy validation and multi-table writes.

People do not give a computer the same patience they give another human. If the system stalls while a customer is standing at the counter, the owner drops it and goes back to pen and paper. Engineering set a hard responsiveness target of **100–150ms** end-to-end, and put every slow abstraction on the chopping block to hit it.

---

## 2. Cutting Slow Layers From the Stack

- **No ORMs:** ORMs add runtime reflection, unpredictable SQL generation, and N+1 traps. We use **`sqlc`** to compile typed SQL queries ahead of time into plain Go code. Without `sqlc`, hitting this scope and speed would have been nearly impossible.
- **Go + Connect-RPC / Protobuf:** The backend is a Go service (chosen for predictable low-latency execution—otherwise it would have been C or C#) speaking typed Protobuf contracts over Connect-RPC.
- **No per-row RLS overhead:** Standard `current_setting(...)` calls inside PostgreSQL Row-Level Security policies force Postgres to re-evaluate the setting on every scanned row. Static audit enforces wrapping it in a scalar subquery so Postgres caches it once per statement via `InitPlan`.

---

## 3. Splitting Database Pools for Query Plan Warming & Async Work

Instead of sending all traffic through one shared database connection pool, the backend splits connections across **four dedicated pools**:

```mermaid
flowchart LR
    HTTP["User API Requests\n(Hot Path)"] --> TP["Tenant Pool (tenant_role)\nRLS Enforced · Warm User Plans"]
    Auth["Auth & Session Checks"] --> IP["Identity Pool (identity_role)\nTable Allowlist"]
    Jobs["Async Workers & Automation\n(Capture, Rollups, Alerts)"] --> WP["Worker Pool (worker_role)\nIsolated from Hot Path"]
    Stats["Platform Admin Reads"] --> SP["System Pool (system_role)\nRead-Only"]
```

Why this matters for performance as much as security:
1. **Warm query plans on the hot path:** PostgreSQL warms up and caches execution plans per connection after repeated `sqlc` queries. Grouping frequently run user queries into the tenant pool keeps those plans warm and ready.
2. **Async work never thrashes user traffic:** Heavy background jobs (automation runner, checkpoint rollups, stale-draft reapers, notifications) run asynchronously on the worker pool—so background spikes never evict hot plans or starve a user waiting for a 150ms confirmation.
3. **Strict tenant boundaries:** Every pool connects under a least-privilege PostgreSQL role managed centrally at startup (`EnsureDatabaseRoles`), with the tenant role locked down by `NOBYPASSRLS` and verified by CI static audits.
