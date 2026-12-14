---
layout: case-study
title: "ApprovalFlow: Document Approval"
description: "How explicit workflow state, workspace isolation, and controlled file access support accountable document decisions."
eyebrow: "ApprovalFlow / Engineering"
headline: "Making Decisions"
headline_em: "Traceable"
permalink: /products/approvalflow/
---

I worked with the client's technical lead in recurring technical and design meetings to shape ApprovalFlow for a government institution serving universities. We started from a concrete requirement: a document had to move through the right people and end in a decision the institution could trace. That meant preserving the order of actions, distinguishing review from approval, allowing the process to change in controlled ways, and keeping each university's data separate.

<figure class="case-image">
  <img src="/images/approvalflow.png" alt="ApprovalFlow document approval interface" loading="lazy" />
  <figcaption>ApprovalFlow, the document approval interface.</figcaption>
</figure>

I designed the system around those responsibilities rather than treating approval as a button that changes a status. Its main components are a Next.js application and API, a control plane for workspace routing, a PostgreSQL database for each workspace, file storage, an external document editor, and a separate licensing service.

```mermaid
flowchart LR
    User["Requester or approver"] --> App["ApprovalFlow app and API"]
    App --> Control["Control plane<br/>workspace and identity routing"]
    Control --> Tenant["Workspace PostgreSQL database<br/>files, requests, steps, audit"]
    App --> Storage["Local or S3-compatible file storage"]
    Editor["ONLYOFFICE"] -->|"Authorized file access"| App
    App --> License["Licensing service"]
    License -->|"License-change webhook"| App
    App --> Notify["Notification outbox"]
```

The first design problem was how to represent the request itself. A generic status field could say “pending” or “approved,” but it would not explain which person had acted, what kind of action they took, or what step should happen next. I modeled a request as an approval record with an ordered sequence of assigned steps. Each step has a type and an outcome, so the system can apply different rules to a review and an approval.

```mermaid
flowchart TD
    File["Eligible file and workflow"] --> Validate["Validate access and workflow"]
    Validate --> Create["Create request, ordered steps, and file state"]
    Create --> Assignee["Route current step to its assignee"]
    Assignee --> Kind{"Review or approval?"}
    Kind -->|"Review"| Feedback["Record feedback"]
    Kind -->|"Approval"| Decision{"Approve or deny"}
    Feedback --> Advance["Advance the sequence"]
    Decision -->|"Approve"| Advance
    Decision -->|"Deny"| Rejected["End as denied"]
    Advance --> More{"More steps?"}
    More -->|"Yes"| Assignee
    More -->|"No"| Complete["Complete the request"]
```

That distinction mattered to the institution: feedback needed to be part of the formal process without being mistaken for authorization. A review records feedback and advances the request. An approval can approve or deny, and denial ends the workflow. When a workflow includes approval, validation requires approval at the end. Request creation writes the request, its ordered steps, and the file's transition into review in one PostgreSQL transaction, keeping the initial state together.

The sequence also had to remain correct when requests were acted on concurrently. Only the assigned participant can act on the current step, and earlier steps must permit that action. Before changing the step, the API locks its database row and checks that it is still pending. If two actions arrive for the same step, the first valid transition wins and the stale action is rejected. This keeps the database state authoritative even if a person's browser is out of date.

A fixed sequence, however, could not account for every missing review. Restarting a request would discard progress; unrestricted editing would make the process hard to govern. I made the sequence extendable by participants with process-modification permission. They can insert a review or append steps after the request begins. The trade-off is that the final route may differ from the original one, but the change is an authorized part of the recorded process.

Next, I had to decide where workspace separation belonged. The institution needed both a self-hosted installation and hosted workspaces for the universities it served, with each workspace's data kept separate. Shared-database isolation, including row-level security, was considered, but did not meet the physical-separation requirement. So I separated routing from operational data: the control plane holds workspace and authentication-routing information, while each workspace has its own PostgreSQL database. In hosted mode, the application resolves the workspace from the user's session and routes requests to that database. Self-hosted mode runs with a single registered workspace.

```mermaid
flowchart LR
    Session["User session"] --> Control["Control plane resolves workspace"]
    Control --> TenantA["Workspace A database"]
    Control --> TenantB["Workspace B database"]
    subgraph SelfHosted["Self-hosted deployment"]
        LocalUser["Local user"] --> App["ApprovalFlow"]
        App --> LocalDB["Single workspace database"]
    end
```

That choice makes the boundary clear in the data architecture and supports both deployment models. It also brings operational work: provisioning databases, running migrations, managing connections, and synchronizing identity across the control plane and workspace databases. Some identity updates use coordinated retries and rollback; other user-management paths do not use that centralized synchronization service, so the implementation is not uniform across every path.

Files need their own boundary too. ApprovalFlow stores files locally or in S3-compatible storage, with tenant-scoped paths and administrator-managed migration between storage targets. Uploads are hashed for deduplication. Duplicate uploads by the same owner are prevented, and workspace-wide duplicate blocking can be configured. I kept that policy configurable in application code. The trade-off is that without a database uniqueness constraint, simultaneous identical uploads can still race. Since file bytes and their database record live in separate systems, a failed database write is handled with compensating cleanup rather than a single atomic transaction.

For Office documents, I integrated ONLYOFFICE so people could edit within the workflow. The editor receives a signed, file-specific configuration, but ApprovalFlow remains responsible for authorization when the file is served. A signed file token alone is not enough to access it. This keeps document permissions with the application, while adding an editor service to the deployment.

Licensing is another separate boundary. The company uses an external licensing service to manage client and workspace entitlements. That separation lets the company change or revoke a license when a client does not meet its financial agreement, without embedding that commercial decision in each approval workflow. ApprovalFlow caches license state and can refresh it in response to a signed license-change webhook. The exact timing and user-visible effect of a revocation depend on refresh and fallback behavior, so I would not claim that access changes instantaneously.

```mermaid
sequenceDiagram
    participant Admin as Licensing administrator
    participant License as Licensing service
    participant App as ApprovalFlow

    Admin->>License: Change or revoke entitlement
    App->>License: Request effective license
    License-->>App: Return entitlement
    License-->>App: Send signed change webhook
    App->>License: Refresh license state
    App->>App: Apply current product access
```

Finally, I kept notifications downstream of the decision. Approval state is committed to PostgreSQL first; notification work is queued separately in an outbox with deterministic identifiers to make repeated processing safe. A delayed notification therefore does not change the recorded decision. The outbox includes retry state, though the repository does not establish a periodic worker that guarantees every pending notification is replayed.

Because the system records ordered steps and timestamps, it can report approval, rejection, and review status, completion duration, throughput, weekday timing, and per-step service-target performance. Those are measures the architecture makes available, not evidence by themselves of faster approvals or compliance with a particular standard.

The design centers on a traceable request state, then gives that state the boundaries it needs: workspace-owned data, controlled file access, and separate supporting services for editing, licensing, and notification. The product requirements explain why those boundaries exist. The architecture shows how they work together, and where their trade-offs sit.
