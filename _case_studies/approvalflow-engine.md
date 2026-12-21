---
layout: system
title: "Traceable Multi-Step Document Workflows"
headline: "Traceable Multi-Step Document Workflows"
subtitle: "How to make institutional document approvals tamper-evident across isolated tenant databases, concurrent reviewers, and embedded editors."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/software/traceable-approval-workflows/
pills:
  - label: "Specification"
    live: true
  - label: "Ordered Step Locks"
  - label: "Database-Per-Tenant"
  - label: "Authorized File Serving"
  - label: "Outbox Notifications"
nav_prev:
  href: "/engineering/software/sub-150ms-backend-architecture/"
  label: "Designing for ~100ms in a Complex System"
nav_next:
  href: "/engineering/fintech/ledger/"
  label: "A Ledger's Core Model"
---

## 1. The Stakes: When a Status Column Isn't an Audit Trail

When an institution signs off on formal documents across departments or member organizations, a single `status = 'approved'` column fails the moment someone asks: *which exact file version was signed, who reviewed versus who authorized it, and why did the route change halfway through?*

Worse, institutional clients often require **physical database separation** between organizations, **in-browser document editing** without leaking raw storage URLs, and **commercial license suspension** without tangling billing logic inside workflow code.

Making every decision traceable comes from **stacking five boundaries together**:
1. **Ordered step records instead of a status string** — separate *Review* (records feedback and advances) from *Approval* (approves or terminates), persisted atomically with file state.
2. **Row-level locking on step transitions** — lock the active step row before advancing so two concurrent clicks or stale browser tabs can never double-advance a workflow.
3. **Authorized mid-flight step insertion** — allow permitted participants to insert missing review steps without discarding earlier sign-offs.
4. **Control-plane routing to isolated tenant databases** — resolve the session's workspace in a control plane and route queries to dedicated per-tenant PostgreSQL databases (supporting both multi-tenant hosted and single-tenant self-hosted deployments).
5. **App-gated file access & downstream outbox** — verify permissions when serving bytes to embedded editors (`ONLYOFFICE`), enforce entitlements via signed license webhooks, and queue notifications in an outbox *after* the decision commits.

---

## 2. Ordered Steps, Concurrency Locks, and Mid-Flight Edits

```mermaid
flowchart TD
    File["Eligible file & workflow"] --> Create["Single PostgreSQL TX:\nRequest + Ordered Steps + File State"]
    Create --> Lock["Lock current step row\n(Verify assignee & pending state)"]
    Lock --> Kind{"Review or Approval?"}
    Kind -->|"Review"| Feedback["Record feedback & advance"]
    Kind -->|"Approval"| Decision{"Approve or Deny?"}
    Decision -->|"Approve"| Advance["Advance to next step"]
    Decision -->|"Deny"| Denied["Terminate as Denied"]
    Feedback --> Advance
    Advance --> More{"More steps?"}
    More -->|"Yes (or authorized step inserted)"| Lock
    More -->|"No"| Complete["Mark final approved version"]
```

- **Review vs. Approval:** Feedback is captured formally without being mistaken for final authorization; workflows containing approvals enforce an approval at the final step.
- **Race protection:** Locking the active step row in PostgreSQL ensures the first valid transition wins and stale browser submissions are rejected cleanly.

---

## 3. Control Plane & Database-Per-Workspace Isolation

Shared-table row-level security did not satisfy the physical data-separation requirement across member institutions. Separating workspace routing from operational storage supports both hosted multi-tenant and self-hosted deployments cleanly:

```mermaid
flowchart LR
    Session["User Session"] --> Control["Control Plane\n(Identity & Workspace Routing)"]
    Control --> TenantA[("Institution A\nPostgreSQL DB")]
    Control --> TenantB[("Institution B\nPostgreSQL DB")]
    subgraph SelfHosted["Self-Hosted Mode"]
        LocalUser["Local User"] --> App["Application"] --> LocalDB[("Single Workspace DB")]
    end
```

---

## 4. File Authorization, Licensing, and Notification Outbox

- **Embedded editing without raw link leaks:** In-browser Office editing uses signed editor configurations, while the application itself re-verifies user authorization before serving file bytes. Uploads are content-hashed for deduplication, with compensating cleanup if a database write fails after object upload.
- **Decoupled license enforcement:** Entitlements live in an external licensing service that pushes signed change webhooks—letting operators suspend or update institutional access operationally without touching workflow code.
- **Notifications never block decisions:** Approval state commits to PostgreSQL first; outbound notifications write to an idempotent outbox table so delayed email delivery never alters the recorded decision.
