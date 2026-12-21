---
layout: system
title: "Continuous Signal Risk Engine"
headline: "Continuous Signal Risk Engine"
subtitle: "How to catch stolen sessions and impossible travel before money leaves—without making legitimate users wait at checkout."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/fintech/fraud/
pills:
  - label: "Specification"
    live: true
  - label: "Asynchronous Pipeline"
  - label: "Impossible Travel Math"
  - label: "Zero-Latency Gating"
nav_prev:
  href: "/engineering/fintech/payments/"
  label: "Payment Intent Architecture"
nav_next:
  href: "/engineering/fintech/kyc/"
  label: "Device Boundary & Identity Engine"
---

## 1. The Stakes: Stopping Account Takeovers Without Slowing Checkout

If you run fraud checks *while* a user is trying to pay, you lose either way: run deep checks (location history, device changes, travel speed) and legitimate users sit waiting on a slow spinner; skip deep checks to stay fast and an attacker with stolen credentials drains the account before static IP blocklists notice.

Catching compromised accounts **without adding checkout delay** comes from **stacking four layers together**:
1. **Fire-and-forget signals on every action:** Login, device telemetry, and payment init emit non-blocking background events so user actions never wait on the fraud engine.
2. **Rolling behavioral windows in the background:** A stateful engine tracks frequency spikes, IP changes, and device swaps across 5-minute, 1-hour, and 24-hour windows before the user ever reaches checkout.
3. **Physical travel-speed math (Haversine velocity):** Compare GPS coordinates and timestamps between consecutive events to catch impossible travel (e.g., 530 km in 4 minutes) even when an attacker uses clean residential IPs.
4. **Pre-computed risk in memory (<2ms read):** Write the live risk score and block flags straight into an in-memory cache so the payment gate only performs a single `<2ms` lookup—backed by a strict 100ms fallback if the cache is cold.

---

## 2. Architecture of the Signal Pipeline

The pipeline treats every operational event across the platform as an immutable signal. Telemetry is emitted out-of-band, ingested by an event bus, and aggregated into an active entity profile.

```mermaid
flowchart TD
    subgraph EmittingSources["Operational Services (Non-Blocking)"]
        S1["Auth Service
(Login, Biometric, MFA)"]
        S2["Device Telemetry
(Fingerprint, OS, Network)"]
        S3["Payment Service
(Intent Init, Amount, Currency)"]
    end

    subgraph Ingestion["Signal Pipeline (Out-of-Band)"]
        EB["Event Stream / Ingestion Bus
(Kafka / Event Queue)"]
        PE["Stateful Profiling Engine
(Rolling Aggregate Windows)"]
        VE["Travel-Speed Check
(Distance / Elapsed Time)"]
    end

    subgraph Serving["Low-Latency Serving Layer"]
        RC[("Real-Time Risk Cache
(Redis Cluster / In-Memory Store)
Key: user_id | score, flags, ttl")]
    end

    subgraph ExecutionPath["Transaction Critical Path (O(1))"]
        TX["Transaction Execution Gate
(Intent Execution Route)"]
    end

    S1 -.->|"Async Signal"| EB
    S2 -.->|"Async Signal"| EB
    S3 -.->|"Async Signal"| EB

    EB --> PE
    PE --> VE
    VE -->|"Compute & Materialize"| RC

    TX -->|"Direct Cache Read (< 2ms)"| RC
```

### 2.1 Separation of Concerns

- **Telemetry Ingestion:** Services fire and forget telemetry signals. Signal delivery failure never blocks an upstream operational service.
- **Continuous Recalculation:** The profiling engine evaluates rolling metrics (event frequency, geographic hops, IP subnet volatility, and device changes) across sliding time windows (5 minutes, 1 hour, 24 hours).
- **Downstream Materialization:** As new signals update the user's risk posture, the updated score, classification flags, and confidence bounds are immediately written to the in-memory cache.

---

## 3. Detecting Impossible Travel

An attacker may steal a valid session and use it from far away while the real user is still active.

The engine compares the locations and times of recent activity to spot travel that could not happen that quickly. This can catch suspicious activity that a list of known risky IP addresses might miss.

### 3.1 Mathematical Model

When an operational event `E₂` is recorded at time `t₂` with GPS coordinates `(φ₂, λ₂)`, the engine retrieves the prior authenticated event `E₁` at `(t₁, φ₁, λ₁)`.

1. The great-circle surface distance `d(E₁, E₂)` is calculated using the Haversine formula:
   ```text
   a = sin²(Δφ / 2) + cos(φ₁) · cos(φ₂) · sin²(Δλ / 2)
   d = 2R · atan2(√a, √(1 − a))
   ```
   *(where `R` is the Earth's radius, approximately 6,371 km)*.

2. The required travel velocity is evaluated against physical bounds:
   ```text
   v_required = d(E₁, E₂) / (t₂ − t₁)
   ```

```mermaid
flowchart LR
    A["Event E1
Lagos (06°27'N, 03°23'E)
t = 00:00:00"] --> B{"Calculate Delta
Δd = 530 km
Δt = 4 min"}
    B --> C["Required Velocity:
7,950 km/h"]
    C --> D{"v > v_max
(900 km/h commercial air)"}
    D -->|"Violates Physical Laws"| E["EMIT: CRITICAL_IMPOSSIBLE_TRAVEL
Freeze Session & Lock Critical Rails"]
```

If `v_required > v_max` (where `v_max` represents the physical limits of commercial air transit, ~900 km/h), the engine flags an impossible travel violation. This check operates independently of IP spoofing or VPN obfuscation because it evaluates physical GPS coordinate deltas against elapsed wall-clock time.

---

## 4. Zero-Latency Transaction Gating: Cache-First Serving

When a transaction enters the execution boundary (the intent execution route), the transaction processor does not compute risk. It queries the materialized risk cache:

1. **Hot Path (O(1) Cache Hit):**
   - The transaction processor issues a direct lookup: `GET risk:user:{user_id}`.
   - Response latency is < 2ms.
   - If `score <= threshold` and no critical block flags exist, the transaction proceeds to ledger hold reservation.
2. **Cold Path (Cache Miss / Eviction Fallback):**
   - If the user's cache key is cold, the processor executes a synchronous fallback RPC to the profiling engine with a strict 100ms timeout.
   - If the fallback RPC times out, the engine applies a deterministic fail-safe policy: allow low-value transactions within standard daily bounds, but flag for expedited post-settlement audit.

To understand how the Ledger works see [A Ledger's Core Model](/engineering/fintech/ledger/).

---

## 5. Rules

| Rule | Statement | Enforcement |
| :--- | :--- | :--- |
| **Critical-Path Isolation** | Signal ingestion and scoring failures must never prevent upstream services from operating. | Asynchronous messaging decoupling with isolated circuit breakers. |
| **Physical Feasibility** | No account may authorize transactions across geographic distances requiring speeds exceeding physical bounds. | Haversine travel-speed check across consecutive location events. |
| **Sub-5ms Evaluation** | Transaction gating lookups must resolve in < 5ms under standard load. | In-memory key-value materialization of pre-calculated risk profiles. |
| **Credential Cleanliness** | Raw security credentials (passwords, PINs, card CVVs) must never enter the signal stream. | Ingress schema sanitization rejecting prohibited payload fields. |
