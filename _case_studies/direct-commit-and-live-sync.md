---
layout: system
title: "Why We Killed Offline Mode for Real-Time Sync"
headline: "Why We Killed Offline Mode for Real-Time Sync"
subtitle: "Why browser queues create blind spots for business owners managing staff—and how direct online commits with real-time sync replaced them."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/direct-commit-and-live-sync/
pills:
  - label: "Specification"
    live: true
  - label: "Direct Online Commit"
  - label: "Real-Time Event Bus"
  - label: "Multi-User Sync"
nav_prev:
  href: "/engineering/software/"
  label: "Software Engineering"
---

## 1. The Point

Kuddle started with an offline-first architecture: an IndexedDB storage layer with `SyncQueue` and `CommitQueue` draining mutations in the background when `navigator.onLine` returned.

We ripped it out and replaced it with **Direct Online Commits** (`SyncProvider`) paired with a **real-time workspace event stream** over Redis Pub/Sub and Server-Sent Events (SSE).

---

## 2. Why Offline Mode Broke Both Product and Engineering

On paper, offline-first sounds like the obvious choice for small businesses on unreliable networks. In practice, it broke down for two reasons:

### 2.1 The Owner-Anxiety Problem (Staff & Blind Spots)
One of the hardest problems business owners brought to us was **managing staff**. When an owner isn't in the shop, they rely on the software to be their **eyes and ears**.

Offline mode destroys that trust:
- **It creates blind spots:** If a staff member's device queues sales offline, the owner watching their screen sees nothing move in real time.
- **Offline mode is *too* convenient:** When a system keeps working offline, staff have zero urgency to bring the device back online. When there is **no** offline mode and the connection drops, people gather around to get it back online—because the business expects live visibility.

### 2.2 The Financial Integrity Problem
When you're touching real business finances, you can't just stick records in IndexedDB and call it a day:
- Offline queues create conflicts across **stock levels**, **authoritative sequence numbers**, **currency conversions**, and **closed accounting periods**.
- Errors inside a background queue drain loop happen after the user has moved on, making it hard to surface failures back to the active form.
- Browser serialization on the main thread added input lag, and a local queue knew nothing about what other staff members were doing.

---

## 3. How Direct Commit + Real-Time Sync Works

```mermaid
sequenceDiagram
    actor Staff as Staff / User
    participant Sync as SyncProvider (Client)
    participant BFF as Next.js BFF (withResult)
    participant Go as Go Backend + Postgres
    participant Bus as Redis Pub/Sub + SSE
    actor Owner as Owner Screen

    Staff->>Sync: Submit sale / action
    Sync->>Sync: Assign transaction ID & idempotency key
    Sync-->>Staff: Keep UI unlocked (non-blocking)
    Sync->>BFF: Direct Server Action
    BFF->>Go: Commit in PostgreSQL TX
    Go-->>BFF: Authoritative Success / Error
    BFF-->>Sync: Result<T> (refresh local store or show toast)
    Go->>Bus: Broadcast workspace event
    Bus-->>Owner: Live table & dashboard refresh
```

1. **Non-blocking, honest UI:** `SyncProvider` assigns an idempotency key and calls the Next.js BFF Server Action (`withResult`) asynchronously without freezing the UI—and returns explicit server success or failure immediately.
2. **Multiplayer screen sync:** Every committed write broadcasts an event to `kuddle:workspace_events:<workspaceId>` over Redis Pub/Sub. Connected clients listen via `useWorkspaceEventStream` and `WORKSPACE_STATE_SYNC_MAP`, updating tables, gauges, and dashboards on the owner's screen as activity happens.
