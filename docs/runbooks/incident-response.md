# Incident Response Runbook

This runbook defines the process for identifying, responding to, and recovering from incidents affecting the MedVault platform. All on-call engineers must be familiar with this document. For healthcare platform incidents, HIPAA breach assessment is a mandatory part of the response process.

## Severity Classification

| Severity | Definition | Examples | Response Time | Update Cadence |
|----------|-----------|----------|---------------|----------------|
| **SEV-1** (Critical) | Complete service outage or confirmed PHI breach | All patients unable to access records, database compromise, ransomware | 15 minutes | Every 30 minutes |
| **SEV-2** (Major) | Significant degradation or suspected PHI exposure | Clinical portal unusable, lab results not delivered for 1+ hour, unusual PHI access patterns | 30 minutes | Every 1 hour |
| **SEV-3** (Minor) | Limited impact, workaround available | Single API endpoint returning errors, slow search, intermittent timeout for one integration partner | 2 hours | Every 4 hours |
| **SEV-4** (Low) | Minimal impact, cosmetic or non-urgent | UI rendering issue, non-critical notification delay, metrics gap | Next business day | As needed |

### Severity Escalation Triggers

Escalate to the next severity level if:

- The incident duration exceeds 2x the expected resolution time for the current severity.
- The blast radius expands (e.g., a SEV-3 single-service issue begins affecting other services).
- PHI exposure is confirmed during investigation of a non-PHI incident.
- A regulatory body contacts MedVault about the incident.

## Incident Response Process

### 1. Detection and Triage

Incidents are detected through:

- **Automated alerting**: PagerDuty alerts from Prometheus/Grafana monitors
- **User reports**: Support tickets or Slack messages from clinical staff
- **Security scans**: Automated vulnerability or anomaly detection
- **External notification**: Reports from integration partners or patients

Upon detection, the on-call engineer:

1. Acknowledge the PagerDuty alert within the response time for the assessed severity.
2. Create an incident channel in Slack: `#inc-YYYYMMDD-short-description`.
3. Post an initial assessment in the incident channel using this template:

```
**Incident declared**: [brief description]
**Severity**: SEV-[1-4]
**Impact**: [who is affected and how]
**Status**: Investigating
**Incident Commander**: @[your name]
**Time detected**: [HH:MM UTC]
**PHI involvement**: [Yes/No/Unknown]
```

### 2. Assembly

Based on severity, assemble the response team:

| Role | SEV-1 | SEV-2 | SEV-3 | SEV-4 |
|------|-------|-------|-------|-------|
| Incident Commander (on-call) | Required | Required | Required | On-call only |
| Service owner(s) | Required | Required | As needed | As needed |
| Security engineer | Required | If PHI involved | If PHI involved | No |
| Engineering manager | Required | Informed | Informed | No |
| VP Engineering | Informed | Informed if >2h | No | No |
| Compliance officer | If PHI involved | If PHI involved | No | No |
| Communications lead | Required | If customer-facing | No | No |

### 3. Investigation

Follow these investigation steps:

1. **Scope the impact**: How many users, organizations, or patients are affected? Is PHI involved?
2. **Identify the component**: Which service, database, or infrastructure component is the source?
3. **Check recent changes**: Review deployments in the last 24 hours (`argocd app history <app>`). Check for config changes, feature flag toggles, or infrastructure modifications.
4. **Review dashboards**: Check the relevant Grafana dashboard for the affected service. Key panels: error rate, latency p99, Kafka consumer lag, database connection pool utilization.
5. **Review logs**: Search OpenSearch for errors correlated with the incident start time. Filter by the affected service and use the correlation ID from user reports if available.
6. **Check dependencies**: Verify that downstream services (database, Kafka, Redis, external APIs) are healthy using the dependency health dashboard.

### 4. Containment

Prioritize stopping the bleeding over finding the root cause:

- **Rollback**: If the incident correlates with a recent deployment, roll back immediately: `argocd app rollback <app> <previous-revision>`.
- **Feature flag**: If the issue is in a feature-flagged code path, disable the flag in LaunchDarkly.
- **Circuit breaker**: If a downstream dependency is causing cascading failures, enable the circuit breaker for that dependency in the service mesh configuration.
- **Scale up**: If the issue is resource exhaustion, scale the affected service horizontally: `kubectl scale deployment <svc> --replicas=<n>`.
- **Block traffic**: If a specific client or IP is causing the issue, add a rate limit or block rule at the API Gateway.

### 5. HIPAA Breach Assessment

!!! danger "Security Critical"
    This step is mandatory for any incident where PHI may have been exposed, accessed without authorization, or lost.

If PHI involvement is confirmed or suspected, the security engineer conducts a breach risk assessment:

**Four-Factor Test (45 CFR 164.402):**

1. **Nature and extent of PHI involved**: What types of PHI were involved? How many records? Were direct identifiers (name, SSN) included or only clinical data?
2. **Unauthorized person**: Who accessed the PHI? Was it an internal employee, an external attacker, or an unintended recipient? What is their ability to use the information?
3. **Acquisition or viewing**: Was the PHI actually acquired or viewed, or was there only a potential for access? (e.g., encrypted data on a stolen device vs. confirmed exfiltration)
4. **Mitigation**: What steps have been taken to mitigate the risk? Was the data recovered? Was the unauthorized access terminated?

**Determination outcomes:**

- **Not a breach**: The risk assessment demonstrates a low probability that PHI was compromised. Document the assessment and archive it.
- **Breach confirmed**: Notification obligations are triggered:
    - Affected individuals: Written notification within 60 days.
    - HHS: Report to the HHS breach portal. Immediately if 500+ individuals; annually if fewer.
    - Media: If 500+ individuals in a single state or jurisdiction, notify prominent local media.

### 6. Communication

**Internal updates** are posted to the incident Slack channel at the cadence specified by the severity level.

**External communication** (for customer-facing incidents):

| Timing | Action |
|--------|--------|
| Impact confirmed | Post to status page: "We are investigating an issue affecting [service]. Updates will follow." |
| Cause identified | Update status page with cause and ETA if known. |
| Mitigated | Update status page: "The issue has been mitigated. We are monitoring for recurrence." |
| Resolved | Update status page: "The issue has been fully resolved." Post a brief summary. |

### 7. Resolution and Recovery

1. Confirm the fix is deployed and the symptoms are resolved.
2. Monitor for recurrence for at least 1 hour after resolution (2 hours for SEV-1).
3. Update the incident Slack channel with the final status.
4. Update the status page.
5. Close the PagerDuty incident.

### 8. Post-Incident Review

A post-incident review (PIR) is required for all SEV-1 and SEV-2 incidents, and recommended for SEV-3 incidents that reveal systemic issues.

**Timeline:**

- PIR document drafted within 3 business days.
- PIR meeting held within 5 business days.
- Action items assigned with owners and due dates.

**PIR document template:**

```markdown
## Incident Summary
- Incident ID:
- Severity:
- Duration:
- Impact:
- PHI involved: Yes/No

## Timeline
[Chronological list of events with timestamps]

## Root Cause
[Technical root cause analysis]

## Contributing Factors
[Process, tooling, or organizational factors that contributed]

## What Went Well
[Aspects of the response that worked effectively]

## What Could Be Improved
[Aspects of the response that could be better]

## Action Items
| ID | Action | Owner | Due Date | Status |
```

PIR documents are stored in the `medvault-incidents` repository and are never deleted.
