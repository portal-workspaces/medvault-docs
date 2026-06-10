# Security Architecture

MedVault processes Protected Health Information (PHI) and is subject to HIPAA Security Rule requirements. This document describes the technical controls that protect patient data across the platform.

!!! danger "Security Critical"
    Every engineer must read and understand this document before working on any MedVault service. Violations of these controls may result in HIPAA compliance failures and mandatory breach notification.

## Data Classification Levels

All data in MedVault is classified into one of four levels. The classification determines the required controls for storage, transmission, access, and retention.

| Level | Label | Examples | Controls |
|-------|-------|----------|----------|
| **L1** | Public | Marketing site content, public API docs | No special controls |
| **L2** | Internal | Architecture docs, internal metrics, non-PHI configs | Authentication required, encrypted in transit |
| **L3** | Confidential | Employee data, business financials, API keys | Encryption at rest and in transit, access logging, need-to-know access |
| **L4** | Restricted (PHI) | Patient records, lab results, prescriptions, billing data, audit logs containing PHI | All L3 controls plus: field-level encryption, HIPAA audit logging, minimum necessary access, HIPAA breach assessment on exposure |

## Encryption

### At Rest

All data stores use AES-256 encryption at rest:

- **PostgreSQL**: Encrypted using AWS RDS encryption with KMS customer-managed keys (CMK). Each service has its own CMK to support independent key rotation.
- **Amazon S3**: Server-side encryption with KMS (SSE-KMS). Clinical documents additionally use S3 Object Lock in compliance mode to prevent deletion during the retention period.
- **Redis**: Encryption at rest enabled through ElastiCache encryption. Sensitive cached values (session tokens, OTPs) have a TTL of 15 minutes maximum.
- **OpenSearch**: Node-level encryption using AWS-managed keys. Index-level access is controlled through OpenSearch security plugin roles.
- **Kafka**: Broker-side encryption at rest using KMS. Topic-level encryption is not currently in use; all topics in the PHI cluster inherit broker-level encryption.

Key rotation schedule:

- KMS CMKs: Automatic annual rotation enabled for all keys.
- Application-level encryption keys (used for field-level encryption of SSN, MRN): Rotated quarterly. Old keys are retained in a key archive for decryption of historical data.

### In Transit

All network communication uses TLS 1.3:

- **External traffic**: TLS termination at the API Gateway (Kong) using ACM-managed certificates. Only TLS 1.2 and 1.3 are accepted; older protocols are rejected.
- **Service-to-service**: Mutual TLS (mTLS) enforced by Istio service mesh. Every service has a unique identity certificate issued by the mesh CA (Istio Citadel). Certificates rotate every 24 hours.
- **Database connections**: TLS required for all PostgreSQL connections. The `sslmode=verify-full` parameter is enforced in all connection strings.
- **External integrations**: VPN tunnels (IPsec) for HL7v2 connections to reference labs. TLS 1.2+ for FHIR and Surescripts API integrations.

### Field-Level Encryption

Highly sensitive fields are encrypted at the application level before storage, providing an additional layer of protection beyond disk-level encryption:

- Social Security Numbers (SSN)
- Medical Record Numbers (MRN)
- Insurance policy numbers
- Date of birth (when stored alongside identifying information)

Field-level encryption uses AES-256-GCM with per-record initialization vectors. The encryption keys are stored in AWS Secrets Manager and are distinct from the KMS keys used for disk encryption.

## Authentication

### User Authentication

MedVault uses OAuth 2.0 with OpenID Connect (OIDC) for user authentication:

1. Users authenticate through the `auth-svc`, which supports multiple identity providers:
    - Internal username/password with bcrypt hashing (work factor 12)
    - Google Workspace SSO for healthcare organization staff
    - Apple Sign In and Google Sign In for patients
2. Multi-factor authentication (MFA) is required for all clinical and administrative users. Patients are strongly encouraged but not required to enable MFA.
3. Upon successful authentication, `auth-svc` issues a JWT access token (15-minute expiry) and a refresh token (24-hour expiry, single-use with rotation).
4. The JWT contains the user's identity, roles, organization ID, and granted scopes. It does not contain any PHI.

### Service-to-Service Authentication

Internal services authenticate to each other using mTLS certificates issued by Istio. For service-to-service API calls that require user context (e.g., a service acting on behalf of a user), the originating service forwards the user's JWT in the `Authorization` header.

### API Key Authentication

External integrations (EHR systems, clearinghouses) authenticate using OAuth 2.0 client credentials flow. Each integration partner is issued a client ID and secret scoped to specific FHIR resource types and operations.

## Role-Based Access Control (RBAC)

MedVault implements a hierarchical RBAC model with the following predefined roles:

| Role | Description | PHI Access |
|------|-------------|------------|
| `system_admin` | Platform-wide administration. No clinical access. | Audit logs only |
| `org_admin` | Organization-level administration and user management. | Organization-scoped, no clinical data |
| `physician` | Full clinical access within their patient panel. | Own patients, full records |
| `nurse` | Clinical access limited to assigned patients and care team workflows. | Assigned patients, clinical notes and vitals |
| `lab_technician` | Access to lab orders and results. | Lab-related records only |
| `billing_staff` | Access to billing, claims, and insurance information. | Billing and insurance data only |
| `front_desk` | Scheduling and basic demographics. | Demographics and scheduling only |
| `patient` | Access to own records only. | Own records only |

### Permission Resolution

Permissions are resolved at request time using the following chain:

1. The API Gateway extracts the JWT and validates it against `auth-svc`.
2. The target service checks the user's role against the required permission for the endpoint.
3. For PHI endpoints, the service additionally verifies that the user has a care relationship with the patient (provider roles) or is the patient themselves (patient role).
4. Every PHI access decision is logged to the audit service, including denials.

### Break-the-Glass

In emergency situations, a physician may need access to a patient outside their panel. The break-the-glass workflow:

1. The physician requests emergency access through the clinical portal.
2. The system grants temporary access (4-hour window) and immediately publishes a `phi.break_glass` event.
3. The audit service flags the event for compliance review.
4. The compliance team reviews all break-the-glass events within 24 hours.

## Audit Logging

Every interaction with PHI generates an immutable audit log entry containing:

- **Who**: User ID, role, organization ID, IP address, user agent
- **What**: Action performed (read, create, update, delete), resource type, resource ID
- **When**: Timestamp (UTC, millisecond precision)
- **Where**: Service name, endpoint, request correlation ID
- **Why**: Clinical context (encounter ID, order ID) when available
- **Outcome**: Success or failure, including authorization denial reasons

Audit logs are written to a dedicated PostgreSQL database with append-only access. No user or service has delete permissions on the audit tables. Logs are additionally streamed to an immutable S3 bucket with object lock for long-term retention (minimum 6 years per HIPAA requirements).

## PHI Handling Guidelines

### Minimum Necessary Standard

Services must request and return only the minimum PHI necessary to accomplish the intended purpose:

- API responses must not include fields that the consumer does not need. Use field selection parameters (`_elements` in FHIR, `fields` in internal APIs).
- Kafka events must not contain PHI payloads. Events carry resource IDs; consumers fetch the data they need through authorized API calls.
- Log messages must never contain PHI. Use resource IDs and correlation IDs for traceability.
- Error messages returned to clients must not expose PHI, even in development environments.

### PHI in Development Environments

- Production PHI is never copied to development or staging environments.
- Development and staging use synthetic data generated by the `medvault-synthetic-data` tool, which produces realistic but entirely fictional patient records.
- Engineers who need to investigate production issues use the audit log search tool, which redacts PHI fields and shows only metadata.

### Data Disposal

When PHI is no longer needed (e.g., a patient exercises their right to deletion, or retention periods expire):

1. The record is soft-deleted and marked for purging.
2. After a 30-day grace period (to handle any pending references), the purge job permanently deletes the record from PostgreSQL using `TRUNCATE` followed by `VACUUM FULL`.
3. Associated S3 objects are deleted (after object lock expiry if applicable).
4. OpenSearch indices are updated to remove the corresponding documents.
5. A `phi.purged` event is published for downstream systems to clean up their projections.
6. The audit log entry for the purge is retained (it contains only the resource ID, not the PHI content).
