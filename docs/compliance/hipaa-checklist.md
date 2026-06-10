# HIPAA Compliance Checklist for Developers

This checklist covers the HIPAA Security Rule requirements that apply to MedVault engineers in their daily work. Complete all applicable items before submitting any PR that touches PHI-related code. The security team uses this checklist during HIPAA reviews.

!!! danger "Security Critical"
    HIPAA violations can result in fines up to $1.5 million per violation category per year, and criminal penalties including imprisonment. These are not theoretical risks -- the Office for Civil Rights actively investigates breaches and imposes penalties.

## Understanding PHI

Protected Health Information (PHI) is any individually identifiable health information. In the MedVault context, this includes:

- Patient names, addresses, phone numbers, email addresses, dates of birth
- Social Security Numbers, Medical Record Numbers, insurance IDs
- Clinical data: diagnoses, lab results, medications, allergies, encounter notes
- Appointment details (when linked to a patient)
- Billing and claims data
- Any photograph, image, or document associated with a patient

**The test**: If the data can be linked to a specific patient (directly or through a combination of fields), it is PHI.

## Pre-Development Checklist

Before writing code that touches PHI:

- [ ] **Identify PHI scope**: Document which PHI elements your feature will access, create, modify, or delete.
- [ ] **Minimum necessary**: Confirm you are accessing only the PHI elements required for the feature to function. If you can accomplish the goal with less data, use less data.
- [ ] **Data flow diagram**: Sketch the data flow showing where PHI enters, moves through, and is stored in your feature. Include this in your PR description.
- [ ] **Threat model**: Consider how PHI could be exposed through your feature (injection attacks, logging, error messages, caching, browser storage) and plan mitigations.

## Encryption Requirements

- [ ] **At rest**: PHI stored in any data store must be encrypted at rest using AES-256. For new data stores, use AWS KMS customer-managed keys.
- [ ] **In transit**: All network communication carrying PHI must use TLS 1.2 or later. Internal service-to-service calls use mTLS via Istio.
- [ ] **Field-level encryption**: SSN, MRN, and insurance policy numbers must use application-level field encryption (AES-256-GCM) in addition to disk encryption.
- [ ] **Browser storage**: PHI must never be stored in localStorage, sessionStorage, or cookies. Use in-memory state only. Clear sensitive state when the user navigates away.
- [ ] **Temporary files**: If your code writes PHI to temporary files (e.g., report generation), ensure the files are encrypted and deleted immediately after use.

## Access Control Requirements

- [ ] **Authentication**: Every endpoint that serves PHI requires a valid JWT. No anonymous access to PHI.
- [ ] **Authorization**: Verify that the user's role and care relationship grant access to the specific patient's data.
- [ ] **Scope enforcement**: Check that the JWT's scopes include the required permissions for the operation.
- [ ] **Organization isolation**: Patients in organization A must never be visible to users in organization B unless an explicit cross-organization referral exists.
- [ ] **Break-the-glass**: If your feature allows emergency access outside normal role boundaries, it must go through the break-the-glass workflow with immediate audit notification.

## Audit Logging Requirements

Every PHI interaction must generate an audit log entry. Verify that your code:

- [ ] **Logs reads**: Every API response that includes PHI triggers an audit entry with the accessor's identity, the resource accessed, and the fields returned.
- [ ] **Logs writes**: Every create, update, or delete of PHI triggers an audit entry with before/after values (stored as resource IDs, not raw PHI).
- [ ] **Logs denials**: Failed access attempts (authorization failures) are logged with the reason for denial.
- [ ] **Includes context**: Audit entries include the correlation ID, service name, endpoint, and clinical context (encounter ID, order ID) when available.
- [ ] **Uses the audit client**: Use the `audit-client` library, not custom logging. The library handles formatting, delivery, and retry.

## Logging and Error Handling

- [ ] **No PHI in logs**: Application logs (stdout/stderr, structured logs) must never contain PHI. Log resource IDs and correlation IDs instead.
- [ ] **No PHI in error messages**: Error responses to clients must not include PHI. Use generic messages with error codes.
- [ ] **No PHI in stack traces**: If an exception includes PHI in its message, catch it and rethrow with a sanitized message before it reaches the logging framework.
- [ ] **No PHI in URLs**: Query parameters and URL paths must not contain PHI. Use request bodies for PHI payloads.
- [ ] **No PHI in Kafka events**: Events carry resource IDs. Consumers fetch PHI through authorized API calls.

## Testing Requirements

- [ ] **Synthetic data only**: Tests must use synthetic data from the `medvault-synthetic-data` generator. Never use real patient data in any environment.
- [ ] **Access control tests**: Write tests that verify unauthorized users are denied access. Test both role-based and relationship-based restrictions.
- [ ] **Audit log tests**: Write tests that verify audit entries are created for PHI access and mutation operations.
- [ ] **Encryption tests**: If you implement field-level encryption, write tests that verify data is encrypted in the database and decrypted correctly on read.

## Third-Party Services

If your feature integrates with a third-party service that will receive PHI:

- [ ] **BAA required**: A Business Associate Agreement (BAA) must be in place with the vendor before any PHI is transmitted. Check with the legal team.
- [ ] **Verify encryption**: Confirm the third party supports TLS 1.2+ and encrypts data at rest.
- [ ] **Minimize data sharing**: Send only the minimum PHI required by the integration. Avoid sending full patient records when a subset of fields suffices.
- [ ] **Audit the integration**: Log all PHI transmissions to the third party, including the data elements sent and the purpose.

## Breach Response

If you discover or suspect a PHI breach:

1. **Do not attempt to fix it silently.** HIPAA requires documented breach assessment.
2. **Immediately notify** the `#medvault-incidents` Slack channel and page the on-call security engineer.
3. **Preserve evidence.** Do not delete logs, modify data, or redeploy until the security team has assessed the situation.
4. **Document everything.** Record what you observed, when you observed it, and any actions you have taken.

The security team will conduct a formal breach risk assessment using the four-factor test:

1. Nature and extent of PHI involved
2. Unauthorized person(s) who accessed the PHI
3. Whether PHI was actually acquired or viewed
4. Extent to which risk has been mitigated

If the assessment determines a breach occurred, notification obligations apply (affected individuals within 60 days, HHS, and potentially media for breaches affecting 500+ individuals).

## PR Submission Checklist

Before marking your PR as ready for review:

- [ ] All items in this checklist that apply to your change are completed.
- [ ] The `hipaa-review` label is applied (auto-applied by CI for PHI-touching changes).
- [ ] Your PR description includes the PHI data flow and a summary of controls applied.
- [ ] You have run the HIPAA compliance scan locally: `make hipaa-scan`.
- [ ] You have reviewed the [Security Architecture](../architecture/security.md) document to confirm alignment.
