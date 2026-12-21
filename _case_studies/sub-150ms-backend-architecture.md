---
layout: system
title: "Designing for ~100ms in a Complex System"
headline: "Designing for ~100ms in a Complex System"
subtitle: "Opinions on hitting ~100ms response times when one request has to validate rules, update stock, and post balanced accounting entries—and how every layer stacks together."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/sub-150ms-backend-architecture/
pills:
  - label: "Specification"
    live: true
  - label: "~100ms Target"
  - label: "Stacking Latency Wins"
  - label: "sqlc & Plan Warming"
  - label: "Pool Isolation"
nav_prev:
  href: "/engineering/software/direct-commit-and-live-sync/"
  label: "Why We Killed Offline Mode for Real-Time Sync"
nav_next:
  href: "/engineering/software/traceable-approval-workflows/"
  label: "Traceable Multi-Step Document Workflows"
---

## 1. The Stakes: Why Complex Systems Feel Slow

It is easy to hit 100ms when an app is just saving a form row. It is much harder when a single user action—recording a sale—has to check permissions, resolve country tax rules, update inventory, post balanced double-entry accounting lines, and notify other staff screens.

People do not give software the patience they give another human. If a system stalls while a customer is standing at the counter, the owner drops it and goes back to pen and paper.

Hitting **~100ms** on complex operations doesn't come from one clever trick. It comes from **stacking small, deliberate choices from the edge of the app all the way down to how PostgreSQL caches query plans**.

---

## 2. How the Stack Compounds to ~100ms

```mermaid
flowchart TD
    L1["1. Client Edge\nNon-blocking commit + idempotency key"] --> L2["2. Transport & Runtime\nGo + Connect-RPC / Protobuf"]
    L2 --> L3["3. Rules in Memory\nCountry tax & currency rules in Go code (0 DB reads)"]
    L3 --> L4["4. Compiled SQL\nsqlc instead of ORMs (0 runtime query building)"]
    L4 --> L5["5. Row-Level Isolation\nWorkspace check cached once per query, not per row"]
    L5 --> L6["6. Separate DB Pools\nHot user plans stay warm; async jobs stay isolated"]
    L6 --> L7["7. Single DB Transaction\nRecord + Cash + Stock + Journal in 1 round-trip"]
```

### 2.1 Start at the Edge: Don't Freeze the Screen
Even a 100ms backend feels slow if the UI locks up on every click. The client assigns an idempotency key and dispatches the request asynchronously (`Direct Online Commit`) so the interface stays responsive, then updates other connected screens in real time over the event stream.

### 2.2 Cut Heavy Runtimes and JSON Overhead
- **Go backend:** Chosen for predictable, low-latency execution under concurrent load (without Go, this would have been C or C#).
- **Connect-RPC + Protobuf:** Typed binary contracts keep serialization fast and eliminate runtime guesswork between frontend and backend.

### 2.3 Keep Rules in Memory, Not in Extra Database Queries
If calculating tax or currency formatting requires querying config tables on every line item, you burn round-trips before the write even starts. Keeping static country rules (tax rates, currency divisors, deadlines) in compiled Go code turns those checks into nanosecond in-memory lookups.

### 2.4 Drop ORMs for Compiled SQL (`sqlc`)
ORMs trade speed for convenience—adding runtime overhead, unpredictable SQL, and extra round-trip queries. Using **`sqlc`** compiles typed SQL queries ahead of time into plain Go code. Without `sqlc`, hitting this level of complexity within ~100ms wouldn't have been realistic.

### 2.5 Check Tenant Isolation Once Per Query, Not Once Per Row
PostgreSQL Row-Level Security isolates each workspace's data at the database level. Written naively, Postgres re-checks which workspace is active on **every single row** it scans. Structuring the policy so Postgres resolves the workspace ID **once at the start of the query** and reuses it across all rows removes that per-row tax.

### 2.6 Split Database Pools So Query Plans Stay Warm
Instead of throwing every query into one shared connection pool, traffic is split across **four dedicated pools**:

| Pool | Workload | Why It Protects ~100ms |
| :--- | :--- | :--- |
| **Tenant Pool** | User API requests (hot path) | Postgres warms up and reuses execution plans for repeated `sqlc` queries on these connections. |
| **Identity Pool** | Auth & session checks | Keeps login and token lookups fast without competing with heavy reports. |
| **Worker Pool** | Async jobs (scheduled tasks, rollups, cleanup, alerts) | Heavy background work runs asynchronously here so spikes never evict hot user query plans. |
| **System Pool** | Platform admin reads | Read-only isolation for internal monitoring. |

### 2.7 One Transaction Instead of Multiple Round-Trips
Finally, the business record, cash ledger, stock ledger, and double-entry journal lines are written together in **one atomic PostgreSQL transaction**—eliminating back-and-forth network round-trips while keeping the books exact.

---

## 3. The Takeaway

Fast complex software isn't about optimizing one slow function at the end. It's about refusing to pay unnecessary round-trips, reflection, or lock contention at **every** layer—so all the real work finishes before the user even notices a pause.
