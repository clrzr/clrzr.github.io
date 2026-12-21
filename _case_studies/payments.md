---
layout: system
title: "Payment Intent Architecture"
headline: "Payment Intent Architecture"
subtitle: "How to confirm a payment in under 150ms without ever sending money to the wrong person or charging a user twice."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/fintech/payments/
pills:
  - label: "Specification"
    live: true
  - label: "Intent Separation"
  - label: "Parallel Pipeline"
  - label: "Duplicate Protection"
nav_prev:
  href: "/engineering/fintech/ledger/"
  label: "A Ledger's Core Model"
nav_next:
  href: "/engineering/fintech/fraud/"
  label: "Continuous Signal Risk Engine"
---

## 1. The Stakes: Fast Confirmation, Zero Duplicate Charges

When a user taps **Pay**, two bad things can happen if choosing the recipient and sending the money are bundled into one step:
1. **They wait at the worst possible moment:** Running recipient lookups, balance checks, spending limits, and fraud checks *after* the user taps confirm adds hundreds of milliseconds of spinner time—right when network drops are most stressful.
2. **A retry charges them twice:** If the connection drops after the server starts the transfer, retrying without a payment ID created *before* the amount was committed risks sending the money a second time.

Hitting **<150ms confirmation with zero duplicate charges** comes from **stacking four choices together**:
1. **Bind the recipient first (`INITIALIZED`):** Verify who is getting paid and create one `intent_id` before the user even types an amount.
2. **Use the human typing window (3–8 seconds):** While the user reads the verified recipient name and types the amount, pre-check risk, balances, and daily limits in the background.
3. **Lock execution with a single atomic update (`EXECUTING`):** Use a conditional database update (`WHERE status = 'INITIALIZED'`) and pass that same `intent_id` across the financial boundary and payment rail so retries never double-charge.
4. **Hide rail differences behind one adapter:** Bank transfers, QR codes, bill pay, and internal transfers all plug into the same lifecycle.

---

## 2. Step 1: Verify the Recipient Before Committing an Amount

Before a user can commit an amount or enter a PIN, the recipient must be looked up, verified, and locked onto the payment intent.

```mermaid
flowchart TD
    subgraph Client["Client Application"]
        A["1. Select Recipient / Scan QR"] --> B["2. Submit Destination"]
        E["4. Display Recipient Name & Prompt Amount"] --> F["5. Submit Amount & Credential"]
    end

    subgraph IntentEngine["Intent & Orchestration Layer"]
        B --> C["Create Intent Record
(State: INITIALIZED)"]
        C --> D["Resolve Recipient Metadata
(Bind destination_id)"]
        D --> E
        
        C -.->|"Trigger in Background"| G["Parallel Pre-Validation
(Limits, Balances, Risk Cache)"]
        
        F --> H{"Atomic Authorization Check"}
        G -.->|"Pre-warmed Cache"| H
        H -->|"Pass"| I["Reserve Funds (Financial Boundary)"]
        I --> J["Dispatch Physical Rail Adapter"]
    end

    subgraph Rails["Execution Rails"]
        J --> K["Bank Transfer / Card / Clearing Rail"]
    end
```

### 2.1 The Two-Phase Lifecycle

1. **Phase 1: Intent Declaration**
   The client submits the destination identifier (e.g. account number, merchant alias, phone number, or dynamic QR payload). The service:
   - Generates a globally unique, cryptographically random `intent_id`.
   - Resolves the recipient institution and verified account name.
   - Binds the resolved recipient metadata to the intent record.
   - Transitions the intent to `INITIALIZED`.
   - Returns the verified entity name and `intent_id` to the client.

2. **Phase 2: Intent Execution**
   The client submits the transfer amount and the authorization credential (e.g. PIN or biometric signature). The service:
   - Verifies the state of `intent_id` is strictly `INITIALIZED`.
   - Executes authorization and reservation in a single atomic database boundary.
   - Transitions the intent to `EXECUTING` (preventing any duplicate submission).
   - Requests an atomic funds reservation across the financial boundary (without coupling the Orchestrator to how the ledger books or holds funds internally).
   - Dispatches the physical payment rail adapter.

To understand how the Ledger works see [A Ledger's Core Model](/engineering/fintech/ledger/).

---

## 3. Parallel Asynchronous Pre-Validation Pipeline

A critical advantage of separating intent declaration from execution is that it creates an asynchronous computation window while the human user reviews the destination and inputs the amount (typically 3 to 10 seconds).

The Intent Engine exploits this window to execute heavy validation out-of-band:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client
    participant Intent as Intent Engine
    participant Risk as Risk Cache
    participant Ledger as Ledger Service
    participant Limits as Velocity Engine

    User->>Client: Selects destination
    Client->>Intent: Declare Intent (destination)
    Intent-->>Client: 200 OK (intent_id, resolved_name)
    
    par Async Pre-Validation
        Intent->>Risk: Query cached risk score (O(1))
        Intent->>Ledger: Check available balance & eligibility
        Intent->>Limits: Check daily/monthly rolling velocity limits
    end

    Note over User,Client: User reads recipient name and types amount (3-8s window)
    
    User->>Client: Confirms amount and enters PIN
    Client->>Intent: Execute Intent (amount, credential)
    
    Note over Intent: Validation results already in memory / hot cache
    Intent->>Intent: Verify PIN + Check pre-computed eligibility
    Intent->>Ledger: Reserve funds for operation
    Intent-->>Client: 202 Accepted (Processing)
```

By the time the execution request arrives at the server:
- The user's rolling daily and monthly velocity limits are already evaluated.
- The pre-computed risk score is already resident in hot cache.
- The ledger account status is verified active and unblocked.

The final confirmation request executes in minimal time (< 150ms) because it evaluates pre-computed results rather than initiating cold database queries.

To understand how the Risk Engine works see [Continuous Signal Risk Engine](/engineering/fintech/fraud/). To understand how the Ledger works see [A Ledger's Core Model](/engineering/fintech/ledger/).

---

## 4. Canonical Idempotency & Failure Semantics

In distributed payment networks, network partitions are inevitable. A client may submit an execution request, the server may process the transfer, and the connection may sever before the client receives the `HTTP 200` response.

The system prevents duplicate execution with **one payment ID used throughout the process**:

1. **One Transaction, One Key:** The `intent_id` serves as the immutable idempotency key across all downstream boundaries:
   - Application layer execution locking.
   - The financial reservation record (keyed by `intent_id`, opaque to the Orchestrator).
   - The outbound payment processor payload (`Idempotency-Key: intent_id`).

   To understand how the Ledger works see [A Ledger's Core Model](/engineering/fintech/ledger/).
2. **Payments only move forward:** An intent moves through one clear sequence:
   `INITIALIZED` → `EXECUTING` → `SETTLED` (or `FAILED`)
3. **Locking Mechanism:** Execution begins with an atomic state update:
   ```sql
   UPDATE payment_intents
   SET status = 'EXECUTING',
       amount = :amount,
       executed_at = NOW()
   WHERE id = :intent_id
     AND status = 'INITIALIZED';
   ```
   If zero rows are affected, the request is rejected immediately as a duplicate or invalid transition.

---

## 5. Universal Rail Abstraction

Regardless of the underlying payment rail (ACH, RTGS, Card, Intra-bank, or Internal Ledger transfer), the upstream API contract and state machine remain identical.

| Payment Rail | Destination Resolver | Execution Adapter | Settlement Trigger |
| :--- | :--- | :--- | :--- |
| **Inter-Bank Transfer** | NIP / Clearing Name Inquiry | Direct Banking API / Rail Client | External webhook or clearing settlement file |
| **Merchant QR** | Dynamic/Static EMVCo Payload Parser | Merchant Acquiring Switch | Immediate ledger balance transfer |
| **Utility / Bill Pay** | Biller Customer Lookup API | Aggregator Settlement Adapter | Biller synchronous confirmation token |
| **P2P Internal** | Account Alias Directory | Internal Transfer Adapter | Synchronous execution completion event |

A new payment rail requires only the implementation of a new `RailAdapter` interface. Upstream client applications, validation pipelines, risk engines, and ledger accounting models require zero code modifications.

To understand how the Risk Engine works see [Continuous Signal Risk Engine](/engineering/fintech/fraud/). To understand how the Ledger works see [A Ledger's Core Model](/engineering/fintech/ledger/).

---

## 6. Rules

| Rule | Statement | Enforcement |
| :--- | :--- | :--- |
| **Destination Immutability** | An intent's destination entity cannot be altered after initialization. | Database column level immutability after insert. |
| **Single Execution** | Exactly one execution attempt may transition an intent from `INITIALIZED`. | Atomic database conditional row-lock (`CAS`). |
| **Zero Blind Transfers** | Amount cannot be committed without prior recipient resolution. | Schema constraint requiring resolved `destination_id` prior to amount assignment. |
| **Universal Idempotency** | Repeating an execution call with the same `intent_id` returns identical outcomes without re-triggering funds movement. | Persistent ledger idempotency key mapping. |
