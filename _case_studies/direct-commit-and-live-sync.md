---
layout: system
title: "Why We Killed Offline Mode for Real-Time Sync"
headline: "Why We Killed Offline Mode for Real-Time Sync"
subtitle: "Why offline-first breaks trust when business owners manage staff—and how to keep a multi-user app fast without lying about what actually saved."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/direct-commit-and-live-sync/
pills:
  - label: "Specification"
    live: true
  - label: "Direct Online Commit"
  - label: "Real-Time Event Bus"
  - label: "Multi-User Sync"
nav_prev:
  href: "/engineering/software/raw-facts-and-rules/"
  label: "Raw Facts in the Database, Rules in Code"
nav_next:
  href: "/engineering/software/sub-150ms-backend-architecture/"
  label: "Designing for ~100ms in a Complex System"
---

## 1. The Stakes: Why Offline Queues Break Multi-User Trust

Most teams building for small businesses on spotty networks reach for offline-first by default: save actions into a local browser database (`IndexedDB`) and sync them later in the background.

We built that first—and ripped it out. When multiple staff members handle cash and stock while an absent owner watches from another screen, local queues hide sales from the owner, remove the urgency to reconnect offline devices, and create silent conflicts on stock counts and closed accounting periods.

Keeping the app fast **without** lying about financial state comes from **stacking three layers together**:
1. **Cut the local offline queue** — require live server commits so sequence numbers, stock levels, and permissions are validated immediately and staff keep devices online.
2. **Keep clicks non-blocking at the client edge** — assign an idempotency key and fire the server action asynchronously so the UI never freezes while waiting for confirmation.
3. **Push every committed change over a live event stream** — broadcast confirmed writes through Redis Pub/Sub and Server-Sent Events (SSE) so the owner's tables and dashboards update the moment a sale happens.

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

1. **Non-blocking, honest UI:** The client sync layer assigns an idempotency key and calls the server asynchronously without freezing the UI—returning an explicit server confirmation or clear error immediately.
2. **Multiplayer screen sync:** Every committed write broadcasts an event over Redis Pub/Sub. Connected clients listen on the live event stream and refresh the matching tables, gauges, and dashboards on the owner's screen as activity happens.
