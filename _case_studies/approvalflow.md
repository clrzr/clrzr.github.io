---
layout: case-study
title: "ApprovalFlow: Institutional Document Approvals"
description: "Product decisions behind ApprovalFlow: designing institutional approval routing for non-technical university leaders and shipping from prototype to production in six weeks."
eyebrow: "ApprovalFlow"
headline: "Workflows People"
headline_em: "Can Understand"
permalink: /products/approvalflow/
pills:
  - label: "Product Management"
    live: true
  - label: "2-Week Prototype"
  - label: "6-Week Launch"
  - label: "Institutional UX"
nav_prev:
  href: "/products/kuddle/"
  label: "Kuddle"
---

ApprovalFlow was built for a government commission coordinating document sign-offs across multiple universities—where a single document moves across faculty, department heads, deans, and senate committees, and nobody could previously prove *which exact version* had received final sign-off.

Working directly with the client's technical lead in recurring product and design reviews, we had **two weeks to ship a working prototype** and **six weeks to reach production**.

<figure class="case-image">
  <img src="/images/approvalflow.png" alt="ApprovalFlow document approval interface" loading="lazy" />
  <figcaption>ApprovalFlow — clear step ownership, version certainty, and plain-language routing.</figcaption>
</figure>

## 1. Designing for Administratively Senior, Non-Technical Users

University administrators and senior officials know their institutional rules cold—who needs to comment, who holds veto power, and when a committee threshold is met. What they will *not* do is program a drag-and-drop flowchart builder.

Mapping the product space across **routing flexibility** and **setup complexity** defined our core UX boundary:

<div class="pm-artifact">
  <div class="pm-artifact-head">
    <span class="pm-artifact-title">Workflow UX Trade-Off Matrix</span>
    <span class="pm-artifact-tag">2×2 Product Positioning · Flexibility × Setup Burden</span>
  </div>
  <div class="pm-matrix-frame">
    <div class="pm-y-axis"><span>&larr; Rigid Chains &middot; Routing Flexibility &middot; Real Institutional Rules &rarr;</span></div>
    <div class="pm-matrix-grid">
      <div class="pm-quad highlight">
        <div class="pm-quad-meta">
          <span class="pm-axis-coord">High Flexibility &middot; Low Setup Burden</span>
          <span class="pm-badge best">Where We Built</span>
        </div>
        <h3 class="pm-quad-title">Structured Natural Patterns</h3>
        <p class="pm-quad-desc">Covers sequential chains, parallel committee thresholds (e.g., 1-of-3), and authorized mid-flight step insertion—described in plain roles, zero node-wiring.</p>
      </div>
      <div class="pm-quad muted">
        <div class="pm-quad-meta">
          <span class="pm-axis-coord">High Flexibility &middot; High Setup Burden</span>
          <span class="pm-badge avoid">Rejected</span>
        </div>
        <h3 class="pm-quad-title">Open-Ended Flowchart Builders</h3>
        <p class="pm-quad-desc">Forces deans and administrators to think like software engineers configuring state machines. High error rate and immediate adoption resistance.</p>
      </div>
      <div class="pm-quad muted">
        <div class="pm-quad-meta">
          <span class="pm-axis-coord">Low Flexibility &middot; Low Setup Burden</span>
          <span class="pm-badge avoid">Breaks in Practice</span>
        </div>
        <h3 class="pm-quad-title">Simple "Approve / Pending" Buttons</h3>
        <p class="pm-quad-desc">Cannot distinguish commentary from sign-off, restarts the entire chain on a minor edit, and stalls whenever a missing reviewer is discovered late.</p>
      </div>
      <div class="pm-quad muted">
        <div class="pm-axis-coord">Low Flexibility &middot; High Setup Burden</div>
        <h3 class="pm-quad-title">Rigid IT-Configured Forms</h3>
        <p class="pm-quad-desc">Requires an admin ticket every time a committee changes, pushing staff right back to email attachments and WhatsApp follow-ups.</p>
      </div>
    </div>
    <div class="pm-x-axis">
      <span>&larr; Natural for Non-Technical Staff</span>
      <span>Requires Technical Setup &rarr;</span>
    </div>
  </div>
</div>

## 2. Three Workflow Rules Discovered in Stakeholder Reviews

Listening to how documents actually stalled inside universities surfaced three specific product rules:

<div class="pm-artifact">
  <div class="pm-artifact-head">
    <span class="pm-artifact-title">Institutional Pain &rarr; Workflow Rule</span>
    <span class="pm-artifact-tag">Stakeholder Discovery</span>
  </div>
  <div class="pm-compare">
    <div class="pm-compare-row">
      <div class="pm-compare-cell problem">
        <span class="pm-cell-kicker">Stakeholder Friction</span>
        <span class="pm-cell-title">Feedback Got Mistaken for Sign-Off</span>
        <p class="pm-cell-desc">Officials needed to leave formal comments on a draft without accidentally authorizing it—or blocking it from moving forward.</p>
      </div>
      <div class="pm-compare-arrow">&rarr;</div>
      <div class="pm-compare-cell decision">
        <span class="pm-cell-kicker">Product Rule</span>
        <span class="pm-cell-title">Separate "Review" From "Approval"</span>
        <p class="pm-cell-desc">A Review records feedback and advances the chain; an Approval authorizes or terminates it—and any approval chain must end with a final Approval.</p>
      </div>
    </div>
    <div class="pm-compare-row">
      <div class="pm-compare-cell problem">
        <span class="pm-cell-kicker">Stakeholder Friction</span>
        <span class="pm-cell-title">Revisions Forced Full Chain Restarts</span>
        <p class="pm-cell-desc">If a Dean requested a minor edit at step 4, starting back at step 1 wasted weeks of busy professors' time.</p>
      </div>
      <div class="pm-compare-arrow">&rarr;</div>
      <div class="pm-compare-cell decision">
        <span class="pm-cell-kicker">Product Rule</span>
        <span class="pm-cell-title">Resume at the Exact Stage of Rejection</span>
        <p class="pm-cell-desc">Revised uploads keep every version on record (v1, v2, v3) and route straight back to the stage that asked for the revision.</p>
      </div>
    </div>
    <div class="pm-compare-row">
      <div class="pm-compare-cell problem">
        <span class="pm-cell-kicker">Stakeholder Friction</span>
        <span class="pm-cell-title">Missing Reviewers Discovered Mid-Flight</span>
        <p class="pm-cell-desc">Real institutional processes often realize halfway through that legal or finance also needs to review before final sign-off.</p>
      </div>
      <div class="pm-compare-arrow">&rarr;</div>
      <div class="pm-compare-cell decision">
        <span class="pm-cell-kicker">Product Rule</span>
        <span class="pm-cell-title">Controlled Mid-Flight Step Insertion</span>
        <p class="pm-cell-desc">Authorized participants can insert a review step into an active request—preserving prior approvals while recording the route change.</p>
      </div>
    </div>
  </div>
</div>

```mermaid
sequenceDiagram
    participant Sub as Submitter
    participant Prof as Prior Reviewers
    participant Dean as Dean (Stage 3)
    participant Sen as Senate (Final)

    Sub->>Prof: Submit v1
    Prof->>Dean: Reviewed & Passed
    Dean->>Sub: Request Revision (with feedback)
    Sub->>Dean: Upload v2 (Resumes directly at Dean — skips Prof)
    Dean->>Sen: Approve v2
    Sen->>Sen: Stamp v2 as Final Approved Record
```

## 3. Shipping in 6 Weeks: Scope & Sprint Sequencing

Hitting a **2-week prototype** and **6-week production release** for a government client meant drawing hard lines between launch-critical trust requirements and post-launch nice-to-haves:

<div class="pm-artifact">
  <div class="pm-artifact-head">
    <span class="pm-artifact-title">6-Week Delivery &amp; Scope Cut Board</span>
    <span class="pm-artifact-tag">Timeline &amp; Prioritization</span>
  </div>
  <div class="pm-board cols-3">
    <div class="pm-col">
      <div class="pm-col-head">
        <span class="pm-col-title">Weeks 1–2: Prototype</span>
        <span class="pm-col-count">Alignment</span>
      </div>
      <div class="pm-col-list">
        <div class="pm-chip-row">
          <span class="pm-chip-name">End-to-End Routing Loop</span>
          <span class="pm-chip-rule">Sequential + parallel threshold flows validated live with client stakeholders.</span>
        </div>
        <div class="pm-chip-row">
          <span class="pm-chip-name">Versioned Re-Submission</span>
          <span class="pm-chip-rule">Proved rejection-resume without losing prior sign-offs.</span>
        </div>
      </div>
    </div>
    <div class="pm-col accent-col">
      <div class="pm-col-head">
        <span class="pm-col-title">Weeks 3–6: Production</span>
        <span class="pm-col-count">Must-Ship</span>
      </div>
      <div class="pm-col-list">
        <div class="pm-chip-row">
          <span class="pm-chip-name">Per-University Isolation</span>
          <span class="pm-chip-rule">Separate workspace environments + both hosted and self-hosted modes.</span>
        </div>
        <div class="pm-chip-row">
          <span class="pm-chip-name">In-Browser Office Editing</span>
          <span class="pm-chip-rule">Reviewers edit and comment inside the workflow without downloading copies.</span>
        </div>
        <div class="pm-chip-row">
          <span class="pm-chip-name">Operational License Control</span>
          <span class="pm-chip-rule">Enable or suspend institutional workspaces commercially without code changes.</span>
        </div>
      </div>
    </div>
    <div class="pm-col">
      <div class="pm-col-head">
        <span class="pm-col-title">Cut / Deferred</span>
        <span class="pm-col-count">Post-v1</span>
      </div>
      <div class="pm-col-list">
        <div class="pm-chip-row">
          <span class="pm-chip-name">Custom Rule Scripting</span>
          <span class="pm-chip-rule">Cut permanently to keep workflow setup usable by non-technical staff.</span>
        </div>
        <div class="pm-chip-row">
          <span class="pm-chip-name">SLA &amp; Throughput Dashboards</span>
          <span class="pm-chip-rule">Captured step timestamps from day one so analytics could ship later without blocking launch.</span>
        </div>
      </div>
    </div>
  </div>
</div>
