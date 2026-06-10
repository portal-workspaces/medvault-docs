# Data Flow Documentation

This document describes how data moves through the MedVault platform for the primary clinical and administrative workflows. Understanding these flows is essential for any engineer working on features that touch patient data.

!!! warning "PHI Handling"
    Every flow described in this document involves Protected Health Information (PHI). Refer to the [Security Architecture](security.md) for encryption, access control, and audit requirements.

## Patient Registration Flow

The registration flow begins when a new patient signs up through the patient portal or is registered by front-desk staff through the admin portal.

```
Patient/Staff  ──►  API Gateway  ──►  patient-svc
                                          │
                    ┌─────────────────────┼──────────────────────┐
                    │                     │                      │
                    ▼                     ▼                      ▼
             PostgreSQL            Kafka Topic:             audit-svc
          (patient record)     patient.registered              │
                                      │                        ▼
                          ┌───────────┼───────────┐      Audit Log
                          ▼           ▼           ▼
                    billing-svc  notification  analytics
                    (create       -svc (send    -svc
                     account)     welcome)     (metrics)
```

**Step-by-step:**

1. The client submits a registration form with demographics, insurance details, and consent acknowledgments.
2. The API Gateway validates the JWT, enforces rate limits, and routes the request to `patient-svc`.
3. `patient-svc` validates the input against the FHIR Patient resource schema, checks for duplicate records using MPI (Master Patient Index) matching, and persists the record to PostgreSQL.
4. `patient-svc` publishes a `patient.registered` event to Kafka containing the patient FHIR resource ID (not the full PHI payload -- consumers fetch details as needed using the patient ID).
5. `billing-svc` consumes the event and creates a billing account linked to the patient's insurance information.
6. `notification-svc` sends a welcome email with portal activation instructions and a link to complete the patient intake questionnaire.
7. `audit-svc` records the creation event with the acting user, timestamp, patient resource ID, and the IP address of the request.

## EHR Integration Flow

MedVault integrates with external Electronic Health Record systems through the `fhir-gateway` service, which exposes a standards-compliant FHIR R4 API.

```
External EHR  ──►  FHIR Gateway  ──►  patient-svc / clinical-svc
                        │
                        ▼
                   Data Mapping
                 (FHIR R4 ↔ internal)
                        │
                        ▼
                 Kafka Events  ──►  Downstream consumers
```

**Inbound data (from external EHR):**

1. The external system authenticates using OAuth2 client credentials with a scoped access token.
2. The FHIR Gateway receives the FHIR Bundle (typically a Patient resource with associated Conditions, Observations, and MedicationStatements).
3. The gateway validates the Bundle against FHIR R4 profiles and US Core Implementation Guide constraints.
4. Valid resources are forwarded to the appropriate domain service. Invalid resources are rejected with an OperationOutcome response detailing the validation errors.
5. Each domain service persists the data and publishes domain events for downstream processing.

**Outbound data (to external EHR):**

1. The external system queries the FHIR Gateway using standard FHIR search parameters.
2. The gateway enforces access scopes: the external system can only access patients for whom it has an active referral or care relationship.
3. The gateway assembles the response from the relevant domain services, translates internal representations to FHIR R4, and returns the result.

## Lab Results Flow

The lab results workflow spans from the moment a provider orders a lab test through result delivery and patient notification.

```
Provider  ──►  clinical-svc  ──►  lab-results-svc  ──►  Reference Lab
 (order)       (create order)     (transmit order)       (HL7v2 ORM)
                                                              │
                                                         (processing)
                                                              │
                                                              ▼
Patient  ◄──  notification-svc  ◄──  lab-results-svc  ◄──  Results
(notified)    (push/email/SMS)      (parse HL7v2 ORU)     (HL7v2 ORU)
                                          │
                                          ▼
                                    clinical-svc
                                   (attach to encounter)
```

**Detailed flow:**

1. **Order creation**: The provider selects lab tests in the clinical portal. `clinical-svc` creates a FHIR ServiceRequest and forwards it to `lab-results-svc`.
2. **Order transmission**: `lab-results-svc` translates the FHIR ServiceRequest to an HL7v2 ORM message and transmits it to the reference lab over a VPN-secured MLLP connection.
3. **Specimen collection**: The lab draws the specimen and sends an HL7v2 ORM status update. `lab-results-svc` updates the order status to "collected" and publishes a `lab.order.updated` event.
4. **Processing**: The reference lab processes the specimen. Status updates flow back as HL7v2 messages and are reflected in the order status.
5. **Results received**: The reference lab sends an HL7v2 ORU message containing the results. `lab-results-svc` parses the message, maps it to a FHIR DiagnosticReport with Observation resources, and persists the results.
6. **Results published**: `lab-results-svc` publishes a `lab.result.available` event to Kafka.
7. **Clinical review**: `clinical-svc` consumes the event and attaches the DiagnosticReport to the relevant encounter. The provider sees the results in their inbox.
8. **Patient notification**: `notification-svc` sends a notification to the patient that new lab results are available in their portal. The notification does not contain any result values -- the patient must authenticate to view them.
9. **Abnormal flagging**: If any observation has an interpretation flag of "critical" or "abnormal high/low," `lab-results-svc` publishes a separate `lab.result.critical` event that triggers an urgent notification to the ordering provider.

## Prescription Flow

```
Provider  ──►  clinical-svc  ──►  rx-svc  ──►  Surescripts
(prescribe)                      (e-prescribe)  (NCPDP SCRIPT)
                                     │                │
                                     ▼                ▼
                               Drug Interaction   Pharmacy
                               Check (DUR)        (dispense)
                                     │
                                     ▼
                               notification-svc  ──►  Patient
                              (Rx ready notification)
```

1. **Prescription entry**: The provider selects a medication, dose, frequency, and quantity in the clinical portal. `clinical-svc` creates a FHIR MedicationRequest.
2. **Drug utilization review**: `rx-svc` runs the prescription through drug interaction checks against the patient's active medication list, allergies, and conditions. Contraindications are flagged to the provider for review before proceeding.
3. **E-prescribing**: Once the provider confirms, `rx-svc` translates the MedicationRequest to an NCPDP SCRIPT NewRx message and transmits it to the patient's selected pharmacy via Surescripts.
4. **Pharmacy acknowledgment**: The pharmacy sends back a SCRIPT Status or Verify message. `rx-svc` updates the prescription status accordingly.
5. **Patient notification**: The patient receives a notification that their prescription has been sent to the pharmacy.
6. **Refill tracking**: `rx-svc` monitors refill requests from pharmacies (SCRIPT RefillRequest) and routes them to the provider for approval.

## Billing and Claims Flow

```
clinical-svc  ──►  billing-svc  ──►  Clearinghouse  ──►  Payer
(encounter            (generate       (transmit 837)     (adjudicate)
 completed)            claim)                                 │
                          │                                   ▼
                          ▼                              ERA (835)
                    Patient Invoice  ◄──  billing-svc  ◄──────┘
                   (if balance due)      (reconcile)
```

1. When a clinical encounter is completed, `clinical-svc` publishes an `encounter.completed` event containing the encounter ID and associated procedure/diagnosis codes.
2. `billing-svc` consumes the event, retrieves the patient's insurance information, and generates an 837 Professional claim.
3. The claim is transmitted to the clearinghouse (currently Availity) for payer adjudication.
4. The payer returns an ERA (835) with payment details and any denial reasons.
5. `billing-svc` reconciles the ERA against the original claim. If there is a patient responsibility balance, it generates an invoice and sends a billing notification.
6. Payment collection is handled through Stripe, with PCI DSS compliance managed by Stripe's hosted payment fields.

## Data Synchronization

All cross-service data access follows these rules:

- **No shared databases**: Each service owns its data store. Cross-service data is accessed only through APIs or event consumption.
- **Eventual consistency**: Services that need data from other domains subscribe to the relevant Kafka topics and maintain local read-optimized projections.
- **Idempotent consumers**: Every Kafka consumer is idempotent. Messages may be delivered more than once; consumers use the event ID for deduplication.
- **Correlation IDs**: Every request entering the system is assigned a correlation ID that propagates through all synchronous and asynchronous interactions, enabling end-to-end tracing.
