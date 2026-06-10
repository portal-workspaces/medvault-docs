# Welcome to MedVault Developer Docs

MedVault is a cloud-native healthcare platform that provides secure electronic health record (EHR) management, appointment scheduling, billing, and clinical decision support for healthcare providers of all sizes. The platform is designed from the ground up for HIPAA compliance, interoperability through FHIR R4, and horizontal scalability.

## Platform at a Glance

MedVault serves three primary user groups:

- **Healthcare Providers** -- Physicians, nurses, and clinical staff who manage patient records, write prescriptions, and review lab results through the MedVault clinical portal.
- **Patients** -- Individuals who access their health records, schedule appointments, and communicate with their care teams through the MedVault patient portal.
- **Administrators** -- Practice managers and billing staff who handle scheduling, insurance claims, and operational reporting.

The platform processes over 2 million API requests per day across 150+ healthcare organizations, managing records for approximately 8 million patients.

## Quick Links

| Topic | Description |
|-------|-------------|
| [System Architecture](architecture/overview.md) | Microservices overview, service catalog, infrastructure |
| [Data Flow](architecture/data-flow.md) | How data moves through the system end to end |
| [Security Architecture](architecture/security.md) | HIPAA controls, encryption, authentication, audit logging |
| [Local Dev Setup](getting-started/setup.md) | Get your development environment running |
| [Contributing](getting-started/contributing.md) | Branching, PR process, code review guidelines |
| [API Conventions](api/overview.md) | REST patterns, auth, pagination, error handling |
| [HIPAA Checklist](compliance/hipaa-checklist.md) | Developer checklist for HIPAA compliance |
| [Incident Response](runbooks/incident-response.md) | What to do when things go wrong |

## Getting Started Checklist

New to MedVault? Work through these items in order:

- [ ] Request access to the MedVault GitHub organization and 1Password vault from your team lead.
- [ ] Complete the HIPAA Security Awareness training module in the learning portal (required before accessing any PHI environment).
- [ ] Follow the [Local Dev Setup](getting-started/setup.md) guide to get your environment running.
- [ ] Read the [System Architecture](architecture/overview.md) document to understand the service landscape.
- [ ] Read the [Security Architecture](architecture/security.md) document -- every engineer must understand how we handle PHI.
- [ ] Review the [API Conventions](api/overview.md) so your code follows platform standards.
- [ ] Read the [Contributing](getting-started/contributing.md) guide before opening your first PR.
- [ ] Join the `#medvault-engineering` and `#medvault-incidents` Slack channels.
- [ ] Schedule a 30-minute architecture walkthrough with your onboarding buddy.

## Key Principles

**Privacy by Design** -- PHI protection is not an afterthought. Every service, endpoint, and data store is designed with the minimum necessary standard in mind. If your feature touches patient data, it goes through a HIPAA review before merging.

**FHIR-First Interoperability** -- We adopt FHIR R4 as our canonical data model. Internal services communicate using FHIR resources, which simplifies integration with external EHR systems and eliminates the need for complex data transformations at the boundary.

**Event-Driven by Default** -- Services communicate asynchronously through Kafka events wherever possible. Synchronous HTTP calls are reserved for user-facing request/response flows. This keeps services loosely coupled and makes the system resilient to temporary outages in downstream dependencies.

**Observable Everything** -- Every service emits structured logs, metrics, and distributed traces. If it is not observable, it is not production-ready.

## Documentation Conventions

Throughout these docs you will encounter several admonition types:

!!! info "General Information"
    Background context or supplementary detail.

!!! warning "PHI Handling"
    Sections that describe operations involving Protected Health Information. Pay close attention to the access controls and audit requirements.

!!! danger "Security Critical"
    Information about security-sensitive operations. Mistakes here can lead to data breaches or compliance violations.

!!! tip "Best Practice"
    Recommended approaches that the team has found effective.

## Questions or Feedback

- **Slack**: `#medvault-docs` for documentation questions and suggestions.
- **Issues**: Open an issue in this repository for corrections or new content requests.
- **RFC process**: For significant documentation restructuring, open an RFC in the `medvault-rfcs` repository.
