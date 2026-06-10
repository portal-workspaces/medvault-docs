# System Architecture Overview

MedVault is built as a distributed microservices architecture deployed on AWS using Kubernetes (EKS). Services communicate through a combination of synchronous REST/gRPC calls for user-facing flows and asynchronous Kafka events for background processing, notifications, and data synchronization.

## Architecture Diagram

```
                          ┌─────────────────────────────┐
                          │        CloudFront CDN        │
                          └──────────────┬──────────────┘
                                         │
                          ┌──────────────▼──────────────┐
                          │       API Gateway (Kong)     │
                          │   Rate limiting, auth, TLS   │
                          └──────────────┬──────────────┘
                                         │
                   ┌─────────────────────┼─────────────────────┐
                   │                     │                     │
          ┌────────▼───────┐  ┌──────────▼────────┐  ┌────────▼───────┐
          │  Patient Portal │  │  Clinical Portal  │  │  Admin Portal  │
          │   (React SPA)   │  │   (React SPA)     │  │  (React SPA)   │
          └────────┬───────┘  └──────────┬────────┘  └────────┬───────┘
                   │                     │                     │
                   └─────────────────────┼─────────────────────┘
                                         │
                   ┌─────────────────────┼─────────────────────┐
                   │         Istio Service Mesh (mTLS)         │
                   │                                           │
          ┌────────▼───────┐  ┌──────────▼────────┐  ┌────────▼───────┐
          │  Patient Svc   │  │  Clinical Svc     │  │  Scheduling Svc│
          │  (Go)          │  │  (Go)             │  │  (Go)          │
          └────────┬───────┘  └──────────┬────────┘  └────────┬───────┘
                   │                     │                     │
          ┌────────▼───────┐  ┌──────────▼────────┐  ┌────────▼───────┐
          │  Billing Svc   │  │  Lab Results Svc  │  │  Rx Svc        │
          │  (Java)        │  │  (Go)             │  │  (Go)          │
          └────────┬───────┘  └──────────┬────────┘  └────────┬───────┘
                   │                     │                     │
                   └─────────────────────┼─────────────────────┘
                                         │
                          ┌──────────────▼──────────────┐
                          │     Apache Kafka Cluster     │
                          │     (Event Bus / Streams)    │
                          └──────────────┬──────────────┘
                                         │
                   ┌─────────────────────┼─────────────────────┐
                   │                     │                     │
          ┌────────▼───────┐  ┌──────────▼────────┐  ┌────────▼───────┐
          │  Notification  │  │  Audit Svc        │  │  Analytics Svc │
          │  Svc (Node.js) │  │  (Go)             │  │  (Python)      │
          └────────────────┘  └───────────────────┘  └────────────────┘
                                         │
                          ┌──────────────▼──────────────┐
                          │    Data Stores               │
                          │  PostgreSQL | Redis | S3     │
                          │  OpenSearch | TimescaleDB    │
                          └─────────────────────────────┘
```

## Service Catalog

### Core Domain Services

| Service | Language | Owner | Description |
|---------|----------|-------|-------------|
| **patient-svc** | Go | Team Vitals | Manages patient demographics, insurance information, and consent records. Owns the Patient FHIR resource. |
| **clinical-svc** | Go | Team Vitals | Handles clinical encounters, conditions, observations, and care plans. Primary service for physician-facing workflows. |
| **scheduling-svc** | Go | Team Scheduling | Manages provider availability, appointment booking, waitlists, and reminders. Integrates with external calendar systems. |
| **billing-svc** | Java | Team Revenue | Processes insurance claims (837/835), patient invoices, payment collection, and ERA reconciliation. Integrates with clearinghouses. |
| **lab-results-svc** | Go | Team Diagnostics | Receives lab orders, tracks specimen lifecycle, ingests HL7v2/FHIR results from reference labs, and delivers results to ordering providers. |
| **rx-svc** | Go | Team Pharmacy | Manages prescriptions, drug interaction checks, e-prescribing (NCPDP SCRIPT), and medication history. Integrates with Surescripts. |

### Platform Services

| Service | Language | Owner | Description |
|---------|----------|-------|-------------|
| **notification-svc** | Node.js | Team Platform | Delivers notifications via email (SES), SMS (Twilio), push (FCM/APNs), and in-app channels. Consumes events from Kafka. |
| **audit-svc** | Go | Team Security | Writes immutable audit log entries for every PHI access and mutation event. Supports compliance reporting and forensic investigation. |
| **analytics-svc** | Python | Team Data | Aggregates operational and clinical metrics into TimescaleDB. Powers dashboards and population health reports. |
| **auth-svc** | Go | Team Security | Issues and validates JWTs, manages user sessions, enforces MFA, and integrates with external identity providers via OIDC. |
| **fhir-gateway** | Go | Team Interop | Exposes a standards-compliant FHIR R4 API for external EHR systems. Translates between internal event streams and FHIR REST. |
| **document-svc** | Go | Team Vitals | Stores and retrieves clinical documents (PDFs, CCDA, images). Handles virus scanning, OCR, and S3 lifecycle management. |

## Infrastructure

### API Gateway

All external traffic enters through Kong API Gateway, which handles:

- TLS termination and certificate management (ACM)
- Rate limiting per client and per endpoint
- JWT validation and token introspection
- Request/response logging for audit purposes
- Circuit breaking for degraded downstream services

### Service Mesh

Istio provides the service mesh layer with the following capabilities:

- **Mutual TLS (mTLS)** between all services, ensuring encryption in transit without application-level changes.
- **Traffic management** including canary deployments, traffic splitting, and automatic retries with exponential backoff.
- **Observability** through automatic injection of distributed tracing headers (OpenTelemetry) and Envoy access logs.
- **Authorization policies** that restrict which services can communicate with each other, enforcing the principle of least privilege at the network level.

### Event-Driven Patterns

Kafka serves as the central event bus. Key patterns in use:

- **Event Sourcing** -- The audit service captures every state change as an immutable event, providing a complete history of all PHI interactions.
- **CQRS** -- The analytics service maintains read-optimized projections built from event streams, separate from the write-optimized transactional stores.
- **Saga Orchestration** -- Multi-step workflows like prescription fulfillment use a saga pattern to coordinate across services with compensating transactions for rollback.
- **Dead Letter Queues** -- Every consumer group has a DLQ. Failed messages are retried three times with backoff before being routed to the DLQ for manual investigation.

### Key Kafka Topics

| Topic | Producer | Consumers | Description |
|-------|----------|-----------|-------------|
| `patient.registered` | patient-svc | billing-svc, notification-svc, analytics-svc | New patient registration events |
| `encounter.completed` | clinical-svc | billing-svc, audit-svc, analytics-svc | Clinical encounter finalized |
| `lab.result.available` | lab-results-svc | clinical-svc, notification-svc, patient-svc | Lab results ready for review |
| `rx.prescribed` | rx-svc | notification-svc, audit-svc | New prescription written |
| `appointment.booked` | scheduling-svc | notification-svc, analytics-svc | Appointment confirmed |
| `appointment.cancelled` | scheduling-svc | notification-svc, billing-svc | Appointment cancelled |
| `phi.accessed` | all services | audit-svc | PHI access event for audit trail |

### Data Stores

- **PostgreSQL 15** -- Primary transactional database for all domain services. Each service owns its own schema; cross-service queries are prohibited.
- **Redis 7** -- Session cache, rate limiting counters, and short-lived data like OTP codes.
- **Amazon S3** -- Clinical document storage with server-side encryption (SSE-KMS) and object lock for immutability.
- **OpenSearch** -- Full-text search across patient records, clinical notes, and audit logs.
- **TimescaleDB** -- Time-series metrics for operational dashboards and population health analytics.

## Deployment

Services are deployed to Amazon EKS using Argo CD for GitOps-based continuous delivery. Each service has its own Helm chart stored in the `medvault-infra` repository. The deployment pipeline follows this sequence:

1. PR merged to `main` triggers a container image build in GitHub Actions.
2. The image is pushed to Amazon ECR with a tag matching the git SHA.
3. Argo CD detects the new image tag and initiates a rolling deployment.
4. Istio manages traffic shifting: 10% canary for 5 minutes, then full rollout if health checks pass.
5. Automatic rollback triggers if error rate exceeds 1% or p99 latency exceeds 500ms during canary.
