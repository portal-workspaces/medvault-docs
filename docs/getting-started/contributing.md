# Contributing Guide

This guide describes the workflow for contributing code to MedVault services. All engineers are expected to follow these practices to maintain code quality, security, and compliance across the platform.

## Branching Strategy

MedVault uses a trunk-based development model with short-lived feature branches:

- **`main`** is the trunk. It is always deployable. Merges to `main` trigger the CI/CD pipeline and deploy to staging automatically.
- **Feature branches** are created from `main` and merged back via pull request. Branch names follow the pattern:
    - `feature/MV-1234-short-description` for new features
    - `fix/MV-1234-short-description` for bug fixes
    - `chore/MV-1234-short-description` for maintenance tasks
    - `docs/short-description` for documentation-only changes
- **Release branches** are not used. We deploy from `main` using feature flags for gradual rollout.
- Branches should be short-lived: aim to merge within 1-2 days. If a feature takes longer, break it into smaller increments behind a feature flag.

```bash
# Create a feature branch
git checkout main
git pull origin main
git checkout -b feature/MV-1234-add-allergy-intolerance-endpoint
```

## Pull Request Process

### Opening a PR

1. Push your branch and open a PR against `main`.
2. Fill out the PR template completely. The template includes sections for:
    - **Summary**: What does this change do and why?
    - **Testing**: How was this tested? Include screenshots for UI changes.
    - **HIPAA Impact**: Does this change touch PHI? If yes, describe the data flow.
    - **Rollback Plan**: How do we revert this if something goes wrong?
3. Add the appropriate labels:
    - `needs-review` for PRs ready for review
    - `wip` for draft PRs
    - `hipaa-review` for changes that touch PHI (automatically added by CI if PHI-related files are modified)
    - `breaking-change` for API or schema changes that affect consumers
4. Request reviewers. Every PR requires at least two approvals:
    - One from a team member familiar with the domain
    - One from a code owner (defined in `CODEOWNERS`)

### CI Checks

The following checks run automatically on every PR:

| Check | Tool | Must Pass |
|-------|------|-----------|
| Unit tests | `make test` / `npm test` / `./gradlew test` | Yes |
| Integration tests | `make integration-test` | Yes |
| Linting | `golangci-lint` / `eslint` / `checkstyle` | Yes |
| Static analysis | `gosec` / `semgrep` | Yes |
| FHIR validation | Custom validator | Yes (for FHIR resource changes) |
| Container build | Docker build | Yes |
| Dependency audit | `npm audit` / `govulncheck` / `gradle dependencyCheck` | Yes (no critical/high) |
| HIPAA compliance scan | Custom scanner | Yes (for L4 data changes) |
| Test coverage | Codecov | Informational (target: 80%) |

### HIPAA Review

If your PR modifies code that handles L4 (PHI) data, the `hipaa-review` label is automatically applied and the PR requires an additional approval from a member of the `@medvault-health/security` team. The security reviewer checks:

- PHI is not logged or exposed in error messages
- Access controls follow the minimum necessary standard
- Audit logging is implemented for all PHI access and mutation
- Encryption is applied correctly for fields that require it
- Data retention and disposal rules are respected

!!! warning "PHI Handling"
    Do not merge PRs with the `hipaa-review` label until the security team has approved. CI will block the merge.

## Code Review Checklist

When reviewing a PR, verify the following:

### Correctness
- [ ] The code does what the PR description says it does.
- [ ] Edge cases are handled (null values, empty collections, concurrent access).
- [ ] Error handling is appropriate -- errors are not silently swallowed.
- [ ] Database transactions are scoped correctly; partial failures do not leave inconsistent state.

### Security
- [ ] No PHI in log statements, error messages, or Kafka event payloads.
- [ ] Input validation is present for all external inputs.
- [ ] SQL queries use parameterized statements (no string concatenation).
- [ ] New endpoints have appropriate authentication and authorization checks.
- [ ] Sensitive configuration values come from environment variables or Secrets Manager, not hardcoded.

### Testing
- [ ] New code has unit tests covering the primary path and at least one error path.
- [ ] Integration tests are added for new API endpoints or Kafka consumers.
- [ ] Test data uses synthetic values, never real patient data.
- [ ] Tests do not depend on external services or network access.

### API Design
- [ ] New endpoints follow the [API Conventions](../api/overview.md).
- [ ] Breaking changes are versioned and documented.
- [ ] FHIR resources conform to the US Core Implementation Guide profiles.
- [ ] Error responses use the RFC 7807 Problem Details format.

### Observability
- [ ] New code emits appropriate metrics (request count, latency, error rate).
- [ ] Structured log entries include correlation ID and relevant context.
- [ ] Distributed tracing spans are created for significant operations.

## Testing Requirements

### Unit Tests

Every service maintains a minimum test coverage target of 80% for new code. Tests should focus on business logic, not implementation details.

```bash
# Run unit tests
make test          # Go services
npm test           # Node.js services
./gradlew test     # Java services
```

### Integration Tests

Integration tests verify that services interact correctly with their dependencies (database, Kafka, external APIs). They run against the local Docker Compose stack.

```bash
make integration-test
```

### Contract Tests

Services that expose APIs maintain Pact contract tests. The consumer service defines the expected request/response pairs, and the provider service verifies them.

```bash
make contract-test
```

### Load Tests

Before releasing performance-sensitive changes, run load tests against the staging environment:

```bash
cd ~/medvault/medvault-infra/load-tests
k6 run patient-svc-load.js --env TARGET=staging
```

Load test results are published to Grafana and must be reviewed before deploying to production.

## Commit Message Format

We follow Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`

Examples:

```
feat(patient-svc): add AllergyIntolerance FHIR endpoint

Implements the AllergyIntolerance resource following US Core profile.
Includes search by patient, category, and clinical status.

Closes MV-1234
```

```
fix(lab-results-svc): handle missing OBX segments in HL7v2 ORU

Some reference labs omit OBX segments for cancelled tests.
Previously this caused a nil pointer panic during parsing.

Closes MV-5678
```

## Getting Help

- **Slack**: `#medvault-engineering` for general questions, `#medvault-code-review` for review requests.
- **Office hours**: The platform team holds weekly office hours on Wednesdays at 2 PM ET.
- **Pairing**: If you are stuck, post in Slack and someone will pair with you. We encourage pairing for complex changes, especially those involving PHI.
