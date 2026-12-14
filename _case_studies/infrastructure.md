---
layout: case-study-infra
title: "Platform Infrastructure"
description: "How a multi-cloud platform places production workloads across GCP, AWS, and Cloudflare."
eyebrow: "Cloud · Infrastructure · DevOps"
headline: "Platform"
headline_em: "Infrastructure"
pills:
  - label: "GCP · AWS · Cloudflare"
  - label: "Workload-specific placement"
sections:
  - label: "The architecture"
    body:
      - "I approached infrastructure as a workload-placement problem, not a list of cloud products. The platform needed to run persistent services, scale containerized services, process business documents, and keep selected operations close to the edge. The goal was to give each workload a suitable runtime while keeping business rules in the services that own them."
      - "The design keeps the production environment on GCP, puts Kuddle's document processing on AWS, and uses Cloudflare for edge workloads and object storage. Each provider has a defined role rather than acting as a general-purpose home for every service."
    diagram: |
      flowchart LR
          subgraph GCP["GCP: primary production"]
              Stateful["Stateful services"] --> GCE["Compute Engine"]
              Containers["Containerized services"] --> Run["Cloud Run"]
              Realtime["Authentication and real-time data"] --> Firebase["Firebase"]
          end

          subgraph AWS["AWS: Kuddle document processing"]
              App["Kuddle service"] --> S3["S3 staging"]
              S3 --> Bedrock["Bedrock extraction"]
              Bedrock --> Result["Structured results for the application"]
          end

          subgraph CF["Cloudflare: edge and object storage"]
              License["Licensing requests"] --> Worker["Worker"]
              Worker --> D1["D1"]
              Assets["Kuddle platform assets"] --> R2["R2"]
          end
  - heading: "Place each workload where it fits"
    subheading: "Different runtimes for different jobs"
    body:
      - "GCP is the primary production environment. Stateful workloads use Compute Engine, while containerized services use Cloud Run. Firebase supports authentication and real-time data. This separates persistent compute from services that benefit from managed container execution. The trade-off is operating more than one runtime model, with distinct deployment and monitoring concerns."
      - "For Kuddle's document workflow, AWS provides a separate processing boundary: files are staged in S3, then processed with Bedrock before structured results return to the application. Bedrock is the current extraction path; Textract was used previously. Keeping document processing outside the core financial service limits its direct coupling to a model provider, but adds an asynchronous workflow whose stored inputs and processing failures need deliberate handling."
      - "Cloudflare handles edge workloads and object storage. The licensing service uses a Worker and D1, while Kuddle uses R2 for platform assets. These services put specific work and storage behind Cloudflare without moving the core business rules there. The trade-off is another provider boundary to manage for access, observability, and data movement."
    services:
      - name: "GCP"
        desc: "Primary production. Compute Engine for stateful workloads, Cloud Run for containerized services, and Firebase for authentication and real-time data."
      - name: "AWS"
        desc: "Kuddle document processing. S3 provides staging and Bedrock performs document extraction."
      - name: "Cloudflare"
        desc: "Licensing Worker and D1, plus R2 object storage for Kuddle platform assets."
  - label: "Deployment and trade-offs"
    body:
      - "The repositories I inspected show GitHub Actions building Docker images and triggering Dokploy deployments for Kuddle and ApprovalFlow. They do not establish the deployment path for the GCP workloads, so I would not describe one shared deployment pipeline across all three providers."
      - "The benefit of this arrangement is workload-specific placement: persistent services, containerized services, document processing, and edge workloads each have a fitting environment. The cost is coordinating provider-specific deployment, identity, monitoring, and recovery practices. Those boundaries need to stay explicit as the platform changes."
nav_prev:
  href: "/kyc/"
  label: "Identity, KYC & Device Safety"
nav_next:
  href: "/"
  direction: "Back to start"
  label: "All Work"
---
