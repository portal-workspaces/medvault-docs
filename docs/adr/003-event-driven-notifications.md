# ADR-003: Event-Driven Architecture for Notifications

**Status**: Accepted
**Date**: 2023-05-10
**Decision makers**: Marcus Rivera (VP Engineering), Lisa Chang (Staff Engineer, Platform), David Park (Principal Engineer)

## Context

MedVault sends notifications to patients and providers across multiple channels: email, SMS, push notifications, and in-app messages. The notification requirements grew significantly as the platform expanded:

1. **Appointment reminders**: SMS and email reminders at 24 hours and 2 hours before appointments.
2. **Lab result availability**: Push notification and email when lab results are ready for review.
3. **Prescription status**: SMS when a prescription is sent to the pharmacy and when it is ready for pickup.
4. **Clinical alerts**: Urgent push notification to providers for critical lab values.
5. **Billing notifications**: Email for new invoices, payment confirmations, and claim status updates.
6. **Administrative notifications**: Email for account activation, password reset, consent updates.

Our initial implementation used synchronous HTTP calls from each service directly to the notification delivery infrastructure (Amazon SES for email, Twilio for SMS). This approach had several problems:

- **Tight coupling**: Every service that needed to send a notification had to know about the notification delivery infrastructure, manage API credentials, handle retries, and implement rate limiting. Notification logic was scattered across six services.
- **Delivery reliability**: If SES or Twilio was temporarily unavailable, the originating service had to implement its own retry logic. In practice, many services did not implement retries correctly, leading to dropped notifications.
- **Latency impact**: Synchronous notification calls added 200-500ms to API response times. For the appointment booking flow, this was noticeable to users.
- **Preference management**: User notification preferences (channel selection, quiet hours, frequency caps) were checked inconsistently across services because each service implemented its own preference logic.
- **Template management**: Notification templates were embedded in each service's codebase, making it difficult for the product team to update copy without engineering involvement.

## Decision

We will implement notifications using an event-driven architecture with Apache Kafka as the event bus and a dedicated `notification-svc` as the single point of notification delivery.

### Architecture

```
Domain Services                    Event Bus              Notification Service
┌──────────────┐                ┌─────────────┐         ┌──────────────────┐
│ patient-svc  │──publish──────►│             │         │                  │
│ clinical-svc │──publish──────►│    Kafka    │────────►│ notification-svc │
│ scheduling   │──publish──────►│   Topics    │         │                  │
│ billing-svc  │──publish──────►│             │         │  ┌────────────┐  │
│ rx-svc       │──publish──────►│             │         │  │  Template  │  │
│ lab-results  │──publish──────►│             │         │  │  Engine    │  │
└──────────────┘                └─────────────┘         │  └────────────┘  │
                                                        │  ┌────────────┐  │
                                                        │  │ Preference │  │
                                                        │  │ Engine     │  │
                                                        │  └────────────┘  │
                                                        │  ┌────────────┐  │
                                                        │  │ Delivery   │  │
                                                        │  │ Manager    │  │
                                                        │  └─────┬──────┘  │
                                                        └────────┼─────────┘
                                                                 │
                                                   ┌─────────────┼──────────────┐
                                                   │             │              │
                                              ┌────▼───┐   ┌────▼───┐   ┌──────▼──────┐
                                              │  SES   │   │ Twilio │   │  FCM/APNs   │
                                              │ (email)│   │ (SMS)  │   │   (push)    │
                                              └────────┘   └────────┘   └─────────────┘
```

### How It Works

1. **Domain services publish events**: When a domain event occurs (e.g., `appointment.booked`, `lab.result.available`, `rx.prescribed`), the originating service publishes the event to Kafka. The event contains the event type, resource IDs, and contextual metadata -- but no PHI.

2. **Notification service consumes events**: `notification-svc` subscribes to all notification-relevant Kafka topics. When an event arrives, the service:
    - Identifies the notification type based on the event topic and payload.
    - Fetches the recipient's notification preferences (channel selection, quiet hours, frequency caps).
    - Fetches the minimum necessary data from the originating service to populate the notification template (e.g., appointment date and provider name for a reminder).
    - Renders the notification using the appropriate template and locale.
    - Delivers the notification through the selected channel(s).

3. **Delivery management**: The delivery manager handles:
    - **Channel routing**: Respecting user preferences for which channels to use.
    - **Quiet hours**: Deferring non-urgent notifications until the user's preferred active hours.
    - **Frequency caps**: Preventing notification fatigue (max 5 non-urgent notifications per day per user).
    - **Retry with backoff**: Exponential backoff for transient delivery failures (SES throttling, Twilio rate limits).
    - **Dead letter queue**: Messages that fail after 3 retry attempts are moved to a DLQ for manual investigation.
    - **Delivery tracking**: Every notification delivery attempt is recorded with status (sent, delivered, bounced, failed) for audit and debugging.

4. **Template management**: Notification templates are stored in PostgreSQL and managed through an admin UI. The product team can update copy, add new locales, and preview notifications without deploying code. Templates use Handlebars syntax with a restricted set of allowed variables.

### Notification Priority Levels

| Priority | Behavior | Examples |
|----------|----------|---------|
| **Critical** | Delivered immediately on all enabled channels. Bypasses quiet hours and frequency caps. | Critical lab values, security alerts, PHI breach notification |
| **High** | Delivered immediately on preferred channel. Respects quiet hours (delivered at start of next active window). | Lab results available, prescription ready, appointment in 2 hours |
| **Normal** | Delivered within 5 minutes. Respects quiet hours and frequency caps. | Appointment confirmation, billing statement, care plan update |
| **Low** | Batched and delivered in digest form (daily summary email). | Monthly wellness reminder, satisfaction survey, newsletter |

### Kafka Topics

The notification service consumes from domain-specific topics rather than a single `notifications` topic. This allows the service to process different event types with different consumer groups and parallelism settings.

| Topic | Events | Priority |
|-------|--------|----------|
| `appointment.booked` | Appointment confirmation | Normal |
| `appointment.cancelled` | Cancellation confirmation | Normal |
| `appointment.reminder` | Scheduled reminders (produced by a cron job) | High |
| `lab.result.available` | Lab results ready for review | High |
| `lab.result.critical` | Critical/abnormal lab values | Critical |
| `rx.prescribed` | Prescription sent to pharmacy | Normal |
| `rx.ready` | Prescription ready for pickup | High |
| `patient.registered` | Welcome and activation email | Normal |
| `billing.invoice.created` | New billing statement | Normal |
| `billing.payment.received` | Payment confirmation | Normal |
| `auth.password.reset` | Password reset link | High |
| `phi.break_glass` | Emergency access audit alert | Critical |

## Consequences

### Positive

- **Decoupled delivery**: Domain services no longer know about notification infrastructure. They publish domain events; the notification service decides how and when to deliver notifications.
- **Reliable delivery**: Kafka's durability guarantees and the notification service's retry logic ensure that notifications are not lost during transient delivery failures. Dropped notifications decreased from approximately 2% to less than 0.01%.
- **Reduced latency**: Removing synchronous notification calls from the request path reduced API response times by 200-500ms for flows that previously triggered notifications.
- **Consistent preferences**: All notification preferences are managed in one place and applied consistently across all notification types.
- **Template management**: The product team can update notification content without engineering involvement, reducing the turnaround time from days to minutes.
- **Audit trail**: Every notification delivery is tracked, making it possible to answer questions like "was the patient notified about their lab results?" with certainty.

### Negative

- **Eventual delivery**: Notifications are no longer delivered synchronously. In rare cases, a user might complete an action and not see the confirmation notification for several seconds. The UI shows an inline confirmation message to mitigate this.
- **Additional service**: `notification-svc` is a new service to build, deploy, and maintain. It requires its own on-call rotation and monitoring.
- **Event schema coupling**: The notification service depends on the schema of events from multiple domain services. Schema changes require coordination, though this is mitigated by using schema validation and backward-compatible evolution.
- **Debugging complexity**: Tracing a notification from the originating event to the delivery attempt requires following the event through Kafka and the notification service's internal pipeline. Distributed tracing (Jaeger) helps but adds cognitive overhead compared to a synchronous call.

### Mitigations

- **Inline UI confirmation**: For user-initiated actions (booking, cancellation), the UI shows an immediate confirmation message. The asynchronous notification serves as a durable record, not the primary confirmation.
- **Monitoring and alerting**: The notification service has dedicated dashboards tracking delivery rates, latency percentiles, failure rates per channel, and DLQ depth. Alerts fire if delivery failure rate exceeds 1% or DLQ depth exceeds 100 messages.
- **Schema registry**: Kafka events use Avro schemas registered in Confluent Schema Registry. Schema compatibility checks prevent breaking changes from being published.

## Alternatives Considered

### Synchronous Notification Gateway

We considered building a centralized notification gateway that domain services call synchronously via HTTP. The gateway would handle template rendering, preference management, and delivery.

**Rejected because**: This would still add latency to the request path. A synchronous gateway becomes a single point of failure; if it goes down, all services that need to send notifications are affected. The event-driven approach provides natural buffering through Kafka.

### Amazon SNS/SQS

We considered using Amazon SNS for fan-out and SQS for queuing instead of Kafka.

**Rejected because**: We already operate Kafka for other event-driven patterns (event sourcing, CQRS). Adding SNS/SQS would introduce a second messaging system with different operational characteristics, monitoring, and failure modes. Consolidating on Kafka reduces operational overhead. Additionally, Kafka's consumer group model, offset management, and replay capabilities are more flexible than SQS.

### Per-Service Notification Libraries

We considered distributing a shared notification library that each service uses to send notifications directly (handling templates, preferences, and delivery internally).

**Rejected because**: This distributes the operational complexity across all services. Every service would need to manage delivery credentials, implement retry logic, and handle rate limiting. Library updates would require redeploying every service. The centralized service approach isolates this complexity.
