# ADR-001: Microservices Architecture

**Status**: Accepted
**Date**: 2023-01-15
**Decision makers**: Sarah Kim (CTO), Marcus Rivera (VP Engineering), David Park (Principal Engineer)

## Context

MedVault started as a monolithic application built with Django, serving a single healthcare organization. As we onboarded more organizations and expanded our feature set, we encountered several scaling and organizational challenges:

1. **Deployment coupling**: A change to the billing module required redeploying the entire application, including the clinical and scheduling components. This increased deployment risk and slowed release velocity. We averaged one production deployment per week, with each deployment taking 45 minutes and requiring a maintenance window.

2. **Team scaling**: With the engineering team growing from 8 to 30 engineers across five teams, developers frequently experienced merge conflicts and had to coordinate deployments across unrelated feature areas. The monolith's shared database schema made it difficult for teams to evolve their data models independently.

3. **Technology constraints**: The monolith was built entirely in Python/Django. While this was appropriate for rapid prototyping, some workloads (high-throughput lab result ingestion, real-time scheduling) would benefit from languages with better concurrency models. The billing team also had deep Java expertise they could not leverage.

4. **Scaling granularity**: The lab results ingestion pipeline needed 10x the compute resources of the admin portal, but the monolith could only be scaled uniformly. This led to significant over-provisioning and wasted infrastructure spend.

5. **Fault isolation**: A memory leak in the analytics query engine caused outages across the entire platform, including critical clinical workflows. In a healthcare platform, an outage in a non-critical component should never affect a physician's ability to access patient records.

## Decision

We will decompose the MedVault monolith into domain-oriented microservices, with each service:

- **Owning its data**: Each service has its own database schema (or entire database instance for high-isolation services). No shared databases.
- **Communicating asynchronously by default**: Services publish domain events to Apache Kafka. Synchronous HTTP/gRPC calls are used only for user-facing request/response flows where latency matters.
- **Deployed independently**: Each service has its own CI/CD pipeline, container image, and Helm chart. Teams deploy on their own schedule.
- **Implemented in the best-fit language**: Go for high-throughput services (most of the platform), Java for the billing service (leveraging the team's existing expertise and ecosystem), Node.js for the notification service (event-driven I/O), Python for the analytics service (data science ecosystem).

The service boundaries follow domain-driven design bounded contexts, aligned with our team structure:

- **patient-svc**: Patient demographics and consent (Team Vitals)
- **clinical-svc**: Encounters, conditions, observations (Team Vitals)
- **scheduling-svc**: Appointments and availability (Team Scheduling)
- **billing-svc**: Claims, payments, invoicing (Team Revenue)
- **lab-results-svc**: Lab orders and results (Team Diagnostics)
- **rx-svc**: Prescriptions and e-prescribing (Team Pharmacy)
- **notification-svc**: Multi-channel notifications (Team Platform)
- **audit-svc**: PHI access audit trail (Team Security)
- **auth-svc**: Authentication and authorization (Team Security)
- **analytics-svc**: Operational and clinical analytics (Team Data)
- **document-svc**: Clinical document storage (Team Vitals)
- **fhir-gateway**: FHIR R4 API for external interoperability (Team Interop)

Infrastructure components:

- **API Gateway (Kong)**: External traffic management, rate limiting, JWT validation
- **Service Mesh (Istio)**: Internal mTLS, traffic management, observability
- **Event Bus (Kafka)**: Asynchronous communication and event sourcing
- **Container Orchestration (EKS)**: Deployment and scaling
- **GitOps (Argo CD)**: Declarative continuous delivery

## Consequences

### Positive

- **Independent deployability**: Teams deploy their services independently, averaging 15+ deployments per week across the platform (up from 1/week with the monolith). Deployments take under 5 minutes with zero-downtime rolling updates.
- **Technology flexibility**: Teams choose the best language and framework for their domain. The billing team uses Java with established healthcare libraries; the analytics team uses Python with pandas and scikit-learn.
- **Granular scaling**: Services scale independently based on their load patterns. The lab results service handles 10x more throughput during morning hours without affecting other services' resource allocation.
- **Fault isolation**: A failure in one service does not cascade to others (when circuit breakers and timeouts are properly configured). The notification service going down does not prevent physicians from accessing patient records.
- **Team autonomy**: Teams own their services end-to-end, from development through deployment and on-call. This has improved both velocity and ownership culture.

### Negative

- **Operational complexity**: Managing 12+ services requires robust infrastructure tooling (service mesh, distributed tracing, centralized logging). The platform team investment has been significant.
- **Distributed system challenges**: Network partitions, eventual consistency, and distributed transactions require careful design. The saga pattern for multi-service workflows (e.g., prescription fulfillment) adds complexity compared to a single database transaction.
- **Data consistency**: Without shared databases, maintaining consistency across service boundaries requires event-driven synchronization and idempotent consumers. This is harder to reason about than a single ACID transaction.
- **Testing complexity**: Integration and end-to-end testing requires running multiple services. We addressed this with contract testing (Pact) and a shared Docker Compose environment for local development.
- **Developer onboarding**: New engineers must understand the service landscape, communication patterns, and deployment pipeline before contributing effectively. The onboarding period increased from 1 week to 2-3 weeks.

### Mitigations

- **Platform team**: A dedicated platform team maintains shared infrastructure (service mesh, observability, CI/CD templates, local dev tooling) so domain teams can focus on business logic.
- **Service template**: A cookiecutter template generates new services with logging, metrics, tracing, health checks, Dockerfile, Helm chart, and CI pipeline pre-configured.
- **Shared libraries**: Cross-cutting concerns (audit logging, FHIR validation, authentication middleware) are implemented as shared libraries to avoid duplication.
- **Architecture Decision Records**: All significant technical decisions are documented (you are reading one) to maintain institutional knowledge.

## Alternatives Considered

### Modular Monolith

We considered restructuring the monolith into well-defined modules with strict boundaries (separate schemas per module, module-to-module communication through interfaces). This would address the coupling and team-scaling issues without the operational overhead of microservices.

**Rejected because**: The technology constraint and granular scaling requirements would remain unaddressed. Additionally, our experience showed that module boundaries in a monolith tend to erode over time without the hard enforcement that separate deployment units provide.

### Serverless (Lambda)

We considered implementing services as AWS Lambda functions behind API Gateway.

**Rejected because**: Cold start latency was unacceptable for clinical workflows where sub-200ms response times are expected. The 15-minute execution limit was insufficient for long-running processes like claims batch processing. Additionally, vendor lock-in concerns were raised given the healthcare industry's regulatory requirements around data portability.
