---
layout: system
title: "Device Boundary & Identity Engine"
headline: "Device Boundary & Identity Engine"
subtitle: "How to keep sign-ups moving when government ID providers go down, protect personal IDs from database leaks, and lock stolen phones out immediately."
eyebrow: "Software Engineering · Specification"
permalink: /engineering/fintech/kyc/
pills:
  - label: "Specification"
    live: true
  - label: "Single-Device Boundary"
  - label: "Decoupled Verification"
  - label: "Cryptographic Isolation"
nav_prev:
  href: "/engineering/fintech/fraud/"
  label: "Continuous Signal Risk Engine"
nav_next:
  href: "/engineering/software/journal-spine/"
  label: "Journal Spine & Atomic Write Pipeline"
---

## 1. The Stakes: Provider Outages, Stolen Phones, and Leaked IDs

Identity in a financial app has three real-world failure modes that hurt both users and the business:
1. **Government ID providers go down:** If sign-up waits synchronously on an external BVN/NIN or biometric API, every provider outage blocks new users at the door—and you lose their contact info before you can ever follow up.
2. **Phones get lost or stolen:** If an account allows multiple active device sessions, a stolen phone or copied token keeps working quietly alongside the user's new phone.
3. **Database breaches expose national IDs:** If payment, fraud, and accounting services all store plain-text ID numbers, one compromised database leaks everything.

Solving all three together comes from **stacking four boundaries**:
1. **Capture contact first, verify in the background:** Run fast `<10ms` local format/duplicate checks, save phone and email immediately, let the user explore in a restricted tier, and fail over automatically across backup KYC providers in the background.
2. **One active device at a time:** Activating Phone B immediately revokes Phone A's session on the server (`401 Unauthorized` + local storage wipe).
3. **24-hour cooling-off cap on new devices:** Even after a new phone passes strong auth, cap daily outflows (e.g. ₦20,000) and block PIN/password changes for 24 hours so a coerced migration can't drain the account.
4. **Isolate IDs in one encrypted vault with blind indexes:** Keep raw IDs encrypted (`AES-256-GCM`) inside a single Identity Vault service, and check duplicates via `HMAC-SHA256` hashes so no other service ever touches plain-text PII.

---

## 2. Strict Single-Device Boundary & State Invalidation

A financial application must enforce strict physical device exclusivity. An account may possess exactly one active, authorized device token at any given millisecond.

```mermaid
stateDiagram-v2
    [*] --> DeviceA_Active: Initial Registration / Provisioning
    
    DeviceA_Active --> Migration_Initiated: Device B Requests Activation
(Valid Primary Credentials)
    
    state Migration_Initiated {
        [*] --> StrongAuth_Challenge: Biometric / Hardware Bound OTP
        StrongAuth_Challenge --> Validation_Success: Challenge Verified
    }

    Migration_Initiated --> DeviceB_Active: 1. Invalidate Device A Session
2. Issue Device B Token
3. Engage 24h Restriction Window
    DeviceA_Active --> DeviceA_Revoked: Immediate Server-Side Revocation

    state DeviceB_Active {
        [*] --> Restricted_24H: Max Transaction Cap (e.g. ₦20,000)
        Restricted_24H --> Unrestricted: Elapsed Time > 24 Hours
    }
```

### 2.1 Invalidation Mechanics

1. **Zero-Grace Revocation:** When Device B completes verified activation, the central authentication store immediately marks Device A's session token as `REVOKED`. Subsequent API requests from Device A receive an immediate `401 Unauthorized` and trigger local secure storage wipe on the client.
2. **Progressive Trust Gating:** Trust is not assumed instantaneously upon migration. A new device operates under a **24-hour progressive trust window**, enforcing:
   - A strict transaction amount cap (e.g., maximum ₦20,000 daily cumulative outflow).
   - Temporary restriction on security credential alterations (password, PIN, and email modifications).
   - Immediate out-of-band notification dispatched to verified recovery contact channels.

---

## 3. Decoupled Asynchronous KYC State Machine

External identity verification providers exhibit high latency and unpredictable availability. The architecture completely decouples client onboarding from synchronous verification.

```mermaid
flowchart TD
    subgraph ClientOnboarding["1. Fast Ingress (Synchronous)"]
        A["User Submits Identity Data
(National ID, BVN, NIN, Contact)"] --> B{"Local Deterministic Checks
• Regex Format Validation
• Checksum Calculation
• Blind-Index Duplicate Check"}
        B -->|"Fail"| C["Reject with Structural Error"]
        B -->|"Pass"| D["Capture Contact Channels
(Email & Phone Recorded)"]
        D --> E["Provision Account State:
RESTRICTED_EXPLORATORY"]
    end

    subgraph AsyncPipeline["2. Asynchronous Verification Engine"]
        E -.->|"Enqueue Task"| Q["Verification Job Queue"]
        Q --> W["Worker Process"]
        W --> V1{"Primary Provider Call"}
        V1 -->|"Success"| S["Transition: VERIFIED_PROVISIONED
Unlock Account Limits"]
        V1 -->|"Provider Down (5xx / Timeout)"| V2{"Failover to Secondary Provider"}
        V2 -->|"Success"| S
        V2 -->|"Exhausted"| R["Enqueue Delayed Exponential Retry"]
        V1 -->|"Data Mismatch (4xx)"| F["Transition: ACTION_REQUIRED
Push Notification to Correct Data"]
    end
```

### 3.1 Onboarding Resilience

1. **Deterministic Local Ingress:** Format, length, check-digit algorithms, and duplicate detection execute locally against indexed data in < 10ms. If valid, the user's primary contact details (phone and email) are persisted immediately.
2. **Exploratory Non-Blocking State:** The user enters an active application session under the `RESTRICTED_EXPLORATORY` tier. They can explore products, view catalogs, and configure preferences, but funds outflow is locked.
3. **Automated Multi-Provider Failover:** Background workers query the primary verification API. If a connection error or 5xx status occurs, the pipeline automatically switches to a secondary standby provider. The user never experiences an interface crash.
4. **Data Capture Guarantee:** Even if all external verification providers experience an extended outage, the platform has successfully captured the user's identity claims and verified communication channels. When providers recover, verification completes without user intervention.

---

## 4. Cryptographic PII Isolation: Single Owner Architecture

Storing sensitive personal information, such as government ID numbers, addresses, and birth dates, across many service databases makes a security breach much more damaging.

The platform isolates identity storage within an autonomous **Identity Vault Service**:

```mermaid
flowchart LR
    subgraph Services["Consumer Services"]
        P["Payments Service"]
        F["Fraud Service"]
        A["Accounting Service"]
    end

    subgraph Boundary["Secure Cryptographic Boundary"]
        IV["Identity Vault Service"]
        
        subgraph Storage["Vault Database"]
            BI[("Blind Index Table
HMAC-SHA256(National_ID, Key_A)")]
            ES[("Encrypted Store
AES-256-GCM(Data, Key_B)")]
        end
    end

    P -->|"Request by user_id"| IV
    F -->|"Query by Blind Index"| IV
    A -.->|"Prohibited Access"| IV
    
    IV --> BI
    IV --> ES
```

### 4.1 Cryptographic Storage Primitives

1. **Single Access Path:** No service other than the Identity Vault possesses direct database credentials to PII tables. All consumers interface via strict internal gRPC APIs with mutual TLS (mTLS).
2. **Blind Indexing for Queryability:** To search for duplicate records (e.g., checking if a National Identity Number is already registered) without storing plain text:
   ```text
   IndexHash = HMAC-SHA256(RawID, IndexKey)
   ```
   Lookups execute against the deterministic HMAC index in O(1) time without decrypting the dataset.
3. **Envelope Encryption at Rest:** PII fields are encrypted using authenticated `AES-256-GCM`. Encryption keys are rotated regularly via hardware security modules (HSM) and decoupled from standard operational database backups.

---

## 5. Rules

| Rule | Statement | Enforcement |
| :--- | :--- | :--- |
| **Strict Device Singularity** | Exactly one active device session token may exist per user account. | Atomic token invalidation in central session store upon new activation. |
| **Non-Blocking Ingress** | External provider outages must never prevent capture of user contact channels. | Asynchronous job queuing with local structural pre-validation. |
| **PII Blast Isolation** | No service outside the Identity Vault may hold unencrypted government identity numbers. | Network and database level access control with blind-index HMAC queries. |
| **Progressive Migration Trust** | Moving an account to a new device automatically caps transfer limits for the first 24 hours. | Stateful 24-hour restriction flag on newly issued device session tokens. |
