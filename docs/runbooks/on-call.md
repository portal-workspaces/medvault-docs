# On-Call Guide

This guide is the primary reference for MedVault on-call engineers. It covers monitoring, common alerts, remediation steps, and escalation procedures. Keep this page bookmarked -- you will reference it during incidents.

## On-Call Rotation

The on-call rotation is managed in PagerDuty. Each rotation lasts one week, starting and ending on Monday at 09:00 ET.

| Rotation | Coverage | Team |
|----------|----------|------|
| Primary on-call | 24/7 | All backend engineers (rotating) |
| Secondary on-call | 24/7 | Senior engineers (backup escalation) |
| Security on-call | 24/7 | Security team |
| Database on-call | Business hours + pager | Data team |

**Handoff procedure:**

1. The outgoing on-call posts a summary in `#medvault-on-call` before the rotation ends. Include any ongoing issues, recent deployments to watch, and known flaky alerts.
2. The incoming on-call acknowledges the handoff in the thread.
3. If there is an active incident, the outgoing on-call remains Incident Commander until the incident is resolved or explicitly handed off.

## Monitoring Dashboards

Bookmark these dashboards before your rotation starts:

| Dashboard | URL | What It Shows |
|-----------|-----|---------------|
| Platform Overview | `grafana.medvault.internal/d/platform-overview` | High-level health of all services, error rates, latency |
| Service Detail | `grafana.medvault.internal/d/service-detail` | Per-service metrics (select service from dropdown) |
| Kafka Consumer Lag | `grafana.medvault.internal/d/kafka-lag` | Consumer group lag across all topics |
| Database Performance | `grafana.medvault.internal/d/postgres-perf` | Query latency, connection pool, replication lag |
| API Gateway | `grafana.medvault.internal/d/kong-dashboard` | Request volume, error codes, rate limiting events |
| Infrastructure | `grafana.medvault.internal/d/k8s-cluster` | Node utilization, pod health, resource pressure |
| Security | `grafana.medvault.internal/d/security-overview` | Failed auth attempts, PHI access anomalies, cert expiry |
| Distributed Tracing | `jaeger.medvault.internal` | Request traces across services |
| OpenSearch Logs | `logs.medvault.internal` | Centralized structured logs |

## Common Alerts and Remediation

### High Error Rate

**Alert**: `ServiceErrorRateHigh` -- Error rate exceeds 5% for 5 minutes.

**Investigation:**

1. Open the Service Detail dashboard and select the alerting service.
2. Check the "Errors by Status Code" panel. Determine if errors are 4xx (client) or 5xx (server).
3. For 5xx errors, check the logs in OpenSearch filtered by `level:error AND service:<name>`.
4. Check if a recent deployment correlates with the error spike.

**Remediation:**

- If caused by a recent deployment: Roll back with `argocd app rollback <app> <prev>`.
- If caused by a downstream dependency: Check the dependency's health. If it is down, the circuit breaker should activate automatically. If not, manually configure the circuit breaker via Istio DestinationRule.
- If caused by a database issue: Check the Database Performance dashboard and escalate to the database on-call if needed.

### High Latency

**Alert**: `ServiceLatencyP99High` -- p99 latency exceeds 2 seconds for 10 minutes.

**Investigation:**

1. Open the Service Detail dashboard and check the latency histogram.
2. Use Jaeger to trace a slow request. Look for the span with the highest duration.
3. Common causes: slow database queries, downstream service timeouts, garbage collection pauses, resource contention.

**Remediation:**

- If caused by slow queries: Check `pg_stat_statements` for the offending query. Look for missing indexes or table bloat. Escalate to the database on-call for immediate action.
- If caused by resource contention: Check pod CPU and memory usage. Scale horizontally if needed: `kubectl scale deployment <svc> --replicas=<n>`.
- If caused by downstream timeouts: Reduce the timeout setting or enable circuit breaking to fail fast.

### Kafka Consumer Lag

**Alert**: `KafkaConsumerLagHigh` -- Consumer group lag exceeds 10,000 messages for 15 minutes.

**Investigation:**

1. Open the Kafka Consumer Lag dashboard. Identify the topic and consumer group.
2. Check if the consumer pods are running: `kubectl get pods -l app=<consumer-svc>`.
3. Check consumer logs for errors (deserialization failures, database write errors, etc.).

**Remediation:**

- If consumer pods are crash-looping: Check the logs for the root cause (OOM, unhandled exception, bad message format). Fix and redeploy, or skip the problematic message by updating the consumer offset.
- If the consumer is healthy but slow: Scale up the consumer: `kubectl scale deployment <svc> --replicas=<n>`. Ensure the number of replicas does not exceed the number of topic partitions.
- If messages are being sent to the DLQ: Investigate the DLQ messages. Common issues: schema mismatch, missing required fields, referenced resource not found.

### Database Connection Pool Exhaustion

**Alert**: `PostgresConnectionPoolExhausted` -- Active connections exceed 90% of pool size.

**Investigation:**

1. Check the Database Performance dashboard for the "Active Connections" panel.
2. Identify which service is consuming the most connections.
3. Check for long-running transactions: query `pg_stat_activity` for transactions in `idle in transaction` state.

**Remediation:**

- Terminate idle-in-transaction connections: `SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE state = 'idle in transaction' AND state_change < now() - interval '5 minutes';`
- If a service is leaking connections, restart the pods: `kubectl rollout restart deployment <svc>`.
- If connection demand is genuinely high, increase the pool size in the service configuration (requires redeployment).

### Certificate Expiry

**Alert**: `TLSCertExpiryWarning` -- A TLS certificate expires within 14 days.

**Investigation:**

1. Check the Security dashboard for the "Certificate Expiry" panel.
2. Identify the certificate (API Gateway, service mesh, database, external integration).

**Remediation:**

- API Gateway certificates (ACM): These should auto-renew. If not, check the ACM console for validation failures. The domain validation DNS record may have been removed.
- Istio mTLS certificates: These rotate automatically every 24 hours. If rotation fails, check Istio Citadel logs: `kubectl logs -n istio-system -l app=istiod`.
- Database TLS certificates: Managed by RDS. Check the RDS console for pending certificate rotation.

### Pod OOMKilled

**Alert**: `PodOOMKilled` -- A pod was terminated due to exceeding its memory limit.

**Investigation:**

1. Identify the pod: `kubectl get events --field-selector reason=OOMKilled`.
2. Check the pod's memory usage history in Grafana.
3. Check if a recent deployment changed memory allocation or introduced a memory leak.

**Remediation:**

- If the memory limit is too low: Increase the memory limit in the Helm values and redeploy.
- If the service has a memory leak: Roll back to the last known good version. File a bug for the service owner to investigate.

### PHI Access Anomaly

**Alert**: `PHIAccessAnomaly` -- Unusual PHI access pattern detected (volume or scope).

!!! danger "Security Critical"
    This alert may indicate unauthorized access to patient data. Treat it as a potential security incident.

**Investigation:**

1. Check the Security dashboard for the "PHI Access Anomalies" panel.
2. Review the audit logs for the flagged user or service account. Look for: unusually high volume of patient record access, access to patients outside the user's care panel, access from an unusual IP address or at an unusual time.
3. Contact the security on-call immediately.

**Remediation:**

- If the access is legitimate (e.g., a bulk data migration or report): Document the finding and dismiss the alert.
- If the access is suspicious: The security on-call will coordinate response per the [Incident Response Runbook](incident-response.md). Do not disable the user's account without security team guidance, as this may alert the actor.

## Escalation Contacts

| Level | Contact | Method | When |
|-------|---------|--------|------|
| Primary on-call | Current rotation | PagerDuty | First responder |
| Secondary on-call | Current rotation | PagerDuty (auto-escalation after 15 min) | Primary unresponsive |
| Engineering Manager | Team lead | PagerDuty + Slack DM | SEV-1, SEV-2 > 1 hour |
| VP Engineering | VP Eng | PagerDuty + phone | SEV-1 > 30 min |
| Security On-Call | Security rotation | PagerDuty | Any PHI incident |
| Database On-Call | Data team rotation | PagerDuty | Database issues |
| CTO | CTO | Phone (via VP Eng) | SEV-1 with customer impact > 1 hour |

## Service Dependency Map

When troubleshooting, knowing which services depend on each other is critical:

```
patient-portal ──► API Gateway ──► patient-svc ──► PostgreSQL
                                       │
                                       ├──► Redis (cache)
                                       └──► Kafka (events)

clinical-portal ──► API Gateway ──► clinical-svc ──► PostgreSQL
                                        │
                                        ├──► patient-svc (patient data)
                                        ├──► lab-results-svc (results)
                                        ├──► rx-svc (prescriptions)
                                        └──► Kafka (events)

scheduling-svc ──► PostgreSQL
                ├──► Redis (slot locks)
                ├──► notification-svc (via Kafka)
                └──► patient-svc (patient data)

billing-svc ──► PostgreSQL
             ├──► patient-svc (demographics, insurance)
             ├──► Clearinghouse (external)
             └──► Kafka (events)

notification-svc ──► PostgreSQL
                  ├──► SES (email)
                  ├──► Twilio (SMS)
                  ├──► FCM/APNs (push)
                  └──► Kafka (consumes events)
```

## End of Rotation Checklist

Before handing off to the next on-call:

- [ ] Post a rotation summary in `#medvault-on-call` covering any incidents, near-misses, and flaky alerts.
- [ ] File tickets for any recurring alerts that need tuning or underlying fixes.
- [ ] Update this runbook if you discovered a new failure mode or remediation step.
- [ ] Ensure all PagerDuty incidents from your rotation are resolved or explicitly handed off.
