# Data Retention Policies

MedVault retains data according to federal and state regulations, contractual obligations, and operational requirements. This document describes the retention periods for each data category and the technical implementation of retention and disposal.

!!! info "Regulatory Basis"
    Retention periods are driven primarily by HIPAA (45 CFR 164.530(j)), state medical records laws (which vary; we apply the longest applicable period), and CMS billing requirements. When regulations conflict, we apply the longest required period.

## Retention Schedule

### Medical Records

| Data Category | Retention Period | Regulatory Basis | Storage Location |
|---------------|-----------------|------------------|------------------|
| Patient demographics | Duration of care + 7 years | State medical records statutes | PostgreSQL (patient-svc) |
| Clinical encounters and notes | 7 years from last encounter | HIPAA, state statutes | PostgreSQL (clinical-svc) |
| Lab orders and results | 7 years from result date | CLIA (42 CFR 493.1105) | PostgreSQL (lab-results-svc) |
| Diagnostic images (DICOM) | 7 years from acquisition date | State radiology regulations | S3 (document-svc) |
| Prescription records | 7 years from last fill date | State pharmacy statutes | PostgreSQL (rx-svc) |
| Clinical documents (PDFs, CCDAs) | 7 years from creation date | HIPAA | S3 (document-svc) |
| Immunization records | Permanent | CDC recommendations | PostgreSQL (clinical-svc) |

**Pediatric records exception**: For patients under 18, the retention clock starts on their 18th birthday, not the date of the last encounter. This ensures records are available until the patient is at least 25 years old.

### Billing and Financial Records

| Data Category | Retention Period | Regulatory Basis | Storage Location |
|---------------|-----------------|------------------|------------------|
| Insurance claims (837/835) | 10 years from submission date | CMS, IRS regulations | PostgreSQL (billing-svc) |
| Patient invoices and payments | 10 years from payment date | IRS, state requirements | PostgreSQL (billing-svc) |
| ERA/EOB documents | 10 years from receipt date | CMS | S3 (billing-svc) |
| Payment card data | Not stored | PCI DSS (Stripe handles) | N/A |

### Audit and Compliance Records

| Data Category | Retention Period | Regulatory Basis | Storage Location |
|---------------|-----------------|------------------|------------------|
| PHI access audit logs | 6 years from creation date | HIPAA (45 CFR 164.530(j)) | PostgreSQL (audit-svc) + S3 |
| Security incident reports | 6 years from resolution | HIPAA | S3 (compliance bucket) |
| HIPAA risk assessments | 6 years from assessment date | HIPAA | S3 (compliance bucket) |
| BAA agreements | 6 years from termination | HIPAA | S3 (compliance bucket) |
| System configuration change logs | 3 years from change date | SOC 2 | S3 (infra-audit bucket) |

### Operational Data

| Data Category | Retention Period | Basis | Storage Location |
|---------------|-----------------|-------|------------------|
| Application logs (non-PHI) | 90 days | Operational | OpenSearch |
| Metrics and time-series data | 13 months | Operational (capacity planning) | TimescaleDB |
| User session data | 30 days | Operational | Redis |
| Temporary file uploads | 24 hours | Operational | S3 (temp bucket) |
| Email notification records | 1 year | Operational | PostgreSQL (notification-svc) |
| SMS notification records | 1 year | Operational | PostgreSQL (notification-svc) |

## Implementation Details

### Retention Enforcement

Retention is enforced through automated jobs that run nightly. The architecture ensures that no manual intervention is needed for routine data disposal.

**PostgreSQL retention:**

Each service implements a `retention_worker` that runs as a Kubernetes CronJob at 02:00 UTC:

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  CronJob         │────►│  retention_worker │────►│  PostgreSQL      │
│  (02:00 UTC)     │     │  (per service)    │     │  (soft delete →  │
└─────────────────┘     └──────────────────┘     │   hard delete)   │
                                                   └──────────────────┘
```

The worker:

1. Queries for records past their retention date using the `retention_expires_at` column.
2. Soft-deletes records by setting `deleted_at` to the current timestamp.
3. After a 30-day grace period, hard-deletes the records with `DELETE` followed by `VACUUM` on the affected tables.
4. Publishes a `data.retention.purged` event with record counts (no PHI) for compliance reporting.
5. Logs the operation to the audit service.

**S3 retention:**

S3 lifecycle rules handle document retention automatically:

```yaml
# Example lifecycle configuration for clinical documents
Rules:
  - ID: clinical-docs-retention
    Status: Enabled
    Filter:
      Prefix: clinical-docs/
    Transitions:
      - Days: 365
        StorageClass: GLACIER_IR
      - Days: 730
        StorageClass: DEEP_ARCHIVE
    Expiration:
      Days: 2555  # 7 years
    NoncurrentVersionExpiration:
      NoncurrentDays: 30
```

Documents in the clinical bucket are:

1. Stored in S3 Standard for the first year (frequent access during active care).
2. Transitioned to Glacier Instant Retrieval after 1 year (infrequent but may need quick access).
3. Transitioned to Deep Archive after 2 years (rare access, lowest cost).
4. Deleted after 7 years.

S3 Object Lock (compliance mode) is enabled for all clinical documents, preventing deletion before the retention period expires, even by administrators.

**OpenSearch retention:**

OpenSearch indices use Index Lifecycle Management (ILM) policies:

- **Hot phase** (0-7 days): Full replicas, fast search.
- **Warm phase** (7-30 days): Reduced replicas, read-only.
- **Cold phase** (30-90 days): Frozen index, minimal resources.
- **Delete phase** (90 days): Index deleted.

**Redis retention:**

Redis data uses TTL (Time-To-Live) at the key level:

- Session tokens: 15 minutes
- OTP codes: 5 minutes
- Rate limit counters: 1 minute
- Cached patient lookups: 5 minutes (short TTL to stay current)

### Legal Hold

When a legal hold is issued (e.g., litigation, regulatory investigation), the retention system must be overridden to preserve data that would otherwise be deleted:

1. The compliance team creates a legal hold record specifying the affected patient IDs, date ranges, and data categories.
2. The retention workers check the legal hold registry before deleting any record.
3. Records under legal hold are flagged and excluded from routine disposal until the hold is lifted.
4. The compliance team is notified if a retention job skips records due to a legal hold.

### Patient Right to Deletion

Under certain state laws and the HIPAA Privacy Rule, patients can request deletion of their records. However, this right is not absolute:

- Records required for treatment, payment, or healthcare operations may be retained.
- Records required by law (e.g., mandatory reporting) are exempt.
- Records under legal hold are exempt.

When a valid deletion request is processed:

1. The patient's record is flagged for deletion review by the compliance team.
2. The compliance team identifies which records can be deleted and which are exempt.
3. Deletable records are purged following the standard hard-delete process.
4. The patient is notified of the outcome, including any records that were retained and the reason.
5. An audit entry is created documenting the deletion request and its resolution.

## Monitoring and Reporting

The retention system generates a weekly compliance report that includes:

- Number of records purged by category and service
- Number of records skipped due to legal hold
- Any failures in the retention pipeline (with alerting to the compliance team)
- Storage utilization trends by data category

The report is published to the `#medvault-compliance` Slack channel and archived in the compliance S3 bucket.
