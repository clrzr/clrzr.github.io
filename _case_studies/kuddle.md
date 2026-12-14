---
layout: case-study
title: "Kuddle: Business Operating System"
description: "How Kuddle connects small-business activity, accurate books, fulfillment, and delivery."
eyebrow: "Kuddle / Business Operating System"
headline: "From Sale"
headline_em: "To Delivery"
permalink: /products/kuddle/
---

I approached Kuddle as a system that had to keep three kinds of reality aligned: what an owner records, what happens as the business fulfills and delivers its work, and what the books say. The product is for owners who may be recording activity between customers, often on a phone, without accounting terminology. The engineering challenge was to make their daily work straightforward without making the financial model imprecise.

I started by giving each part of the system a clear responsibility. The Next.js app is the user-facing layer and BFF. It manages the active workspace on the server and converts amounts between the user-facing representation and the backend's integer minor units. The Go service owns business rules and the ledger. PostgreSQL stores the workspace's business records, with row-level security enforcing tenant scope. Redis supports caching and real-time events. Separate services handle shipping and payment-provider integrations.

```mermaid
flowchart LR
    Owner["Business owner"] --> App["Next.js app and BFF"]
    App -->|"Authenticated request and workspace context"| Core["Go core service"]
    Core -->|"Tenant-scoped queries"| DB[("PostgreSQL<br/>business records and ledger")]
    Core --> Cache["Redis<br/>cache and event transport"]
    Core -->|"Commands and queries"| Shipping["Shipping service"]
    Shipping -->|"Signed shipment facts"| Queue["RabbitMQ"]
    Queue -->|"Verified facts"| Core
    Providers["Payment providers"] --> Payments["Payment fact service"]
    Payments -->|"Documented event publishing"| Queue
    Queue -.->|"Consumer not located in inspected core code"| Core
```

The first major decision was where financial meaning should live. Payment providers can report that money moved, but they should not decide how that movement affects a sale, an expense, or the ledger. The Go core is the accounting authority. It uses typed domain events to turn business actions into accounting entries and physical cash or inventory movements.

For a financial write, the domain service passes the action into a ledger pipeline. The pipeline resolves the workspace currency, applies accounting rules, and builds a single write bundle. An atomic executor then writes the domain record and its related ledger effects in one PostgreSQL transaction. If a part fails, the transaction rolls back instead of leaving, for example, an expense without its journal entry.

```mermaid
flowchart LR
    UI["Owner records an action"] --> BFF["BFF validates context and converts to minor units"]
    BFF --> API["Go API checks identity and permissions"]
    API --> Domain["Domain service"]
    Domain --> Pipeline["Ledger pipeline applies accounting rules"]
    Pipeline --> Bundle["Build one atomic write bundle"]
    Bundle --> Tx["PostgreSQL transaction"]
    Tx --> DomainRow["Business record"]
    Tx --> Cash["Cash ledger"]
    Tx --> Stock["Inventory ledger"]
    Tx --> Journal["Journal entry and lines"]
```

That shared write path means different business actions can use the same financial invariants without each feature inventing its own ledger logic. The trade-off is that an operation must be expressed through the pipeline's event and bundle model. That is more structure than writing directly to a table, but it keeps related financial changes together.

I also had to decide how the owner would see a complete inflow and outflow history. Reading only cash movements misses credit transactions that affect receivables or payables. Reading only the income and expense tables misses financial actions such as loans, payroll, and owner activity. Kuddle therefore uses the journal as the common read-path spine: it selects entries using ledger relationships, then hydrates each entry with the domain details needed by the interface. The write path remains domain-specific; the read path is unified.

The same concern for consistency shaped how money is represented. The database and Go service store money as integer minor units, rather than floating-point values. The BFF handles display conversion using the active workspace's currency divisor. Country configuration lives in a jurisdiction registry, with currency, tax rules, and commercial pricing kept distinct. That allows the product to change a jurisdiction's rules without encoding those interpretations into each stored transaction. The repository defines 11 jurisdictions, while onboarding is enabled only for Nigeria, so the code's geographic coverage should not be confused with active availability.

Workspace isolation had to be enforced below the business logic too. Each request carries an active workspace context, and PostgreSQL row-level security applies it to tenant queries. The core service uses separate database roles and pools for tenant operations, identity work, background-worker activity, and read-only system queries. This gives normal business requests a constrained database role while allowing background tasks to do their work under separate, more narrowly granted access. The cost is additional pool and role management, plus care around which operations are allowed to bypass row-level policies.

External events need a different path because the physical world does not wait for a record to be entered. A shipment can progress through carrier updates, and those updates arrive asynchronously. Kuddle's shipping service owns carrier interactions and records shipment facts; the core communicates with it synchronously for shipping commands and consumes signed shipment events through RabbitMQ. The core verifies the event before applying its business effect. That keeps carrier-specific APIs out of the ledger service, while making event delivery and reconciliation part of the system's responsibility.

The payment service follows the documented fact-recorder pattern: it owns provider integrations and records payment facts separately from their accounting meaning. I found payment-fact publishing in the service documentation, but did not find a matching payment-event consumer in the Go core code I inspected. I would verify that handoff before describing payment facts as reaching the ledger. The shipping consumer is present in the core.

At the user interface, I chose direct online commits instead of a persistent offline write queue. The app submits actions asynchronously through server actions, uses idempotency keys for supported create operations, and refreshes its stores after confirmation. Failures are returned as structured results and translated into user-facing messages. This avoids queue machinery and lets the interface report the server's result, but it is not an offline-first design: a connection loss can prevent an action from being recorded.

Finally, closing a financial period needs to protect the history that produced its reports. Kuddle verifies that the ledger balances before closing, records a close-through date, and rejects later writes dated within the closed period. It also produces a Beancount snapshot with a SHA-256 seal. The period boundary check lives in the service path rather than only in HTTP middleware, keeping it close to the ledger write flow.

The overall design separates concerns without separating the financial truth: the app captures activity in familiar terms, the Go core interprets it, and one transactional ledger path records the consequences. Jurisdiction rules, workspace controls, and external-service boundaries keep that path adaptable. Each choice adds structure, but that structure is what lets the product grow beyond a simple list of money in and money out.
