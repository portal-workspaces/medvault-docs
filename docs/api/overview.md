# API Conventions

All MedVault APIs follow a consistent set of conventions for authentication, request/response format, error handling, versioning, and rate limiting. This document is the authoritative reference for these conventions. Service-specific API documentation describes endpoints and payloads but inherits these common patterns.

## Base URL and Versioning

APIs are versioned through the URL path. The current stable version is `v1`.

```
https://api.medvault.health/v1/{service}/{resource}
```

Examples:

```
https://api.medvault.health/v1/patients
https://api.medvault.health/v1/appointments
https://api.medvault.health/v1/billing/claims
```

When a breaking change is introduced, a new version is created (`v2`). The previous version continues to receive security patches for 12 months after the new version is released. Deprecation timelines are communicated through the `Sunset` HTTP header and the developer changelog.

## Authentication

All API requests require a Bearer JWT token in the `Authorization` header:

```http
GET /v1/patients/pat_abc123 HTTP/1.1
Host: api.medvault.health
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
Content-Type: application/json
```

Tokens are obtained through the OAuth 2.0 authorization code flow (for user-facing applications) or client credentials flow (for service-to-service and external integrations). See the [Security Architecture](../architecture/security.md) for details.

The JWT payload includes:

```json
{
  "sub": "usr_abc123",
  "org": "org_xyz789",
  "roles": ["physician"],
  "scopes": ["patient:read", "patient:write", "encounter:read"],
  "iat": 1700000000,
  "exp": 1700000900
}
```

### Token Errors

| Status | Code | Description |
|--------|------|-------------|
| 401 | `token_missing` | No `Authorization` header present |
| 401 | `token_invalid` | Token is malformed or signature verification failed |
| 401 | `token_expired` | Token has expired; use the refresh token to obtain a new one |
| 403 | `insufficient_scope` | Token does not have the required scope for this endpoint |
| 403 | `access_denied` | User does not have a care relationship with the requested patient |

## Request Format

### Content Type

All request and response bodies use JSON (`application/json`). The API does not support XML, form-encoded, or multipart payloads (except for the document upload endpoint, which accepts `multipart/form-data`).

### Resource IDs

Resources are identified by prefixed string IDs:

| Resource | Prefix | Example |
|----------|--------|---------|
| Patient | `pat_` | `pat_7kXm2qR9` |
| Encounter | `enc_` | `enc_Lp3vN8wQ` |
| Appointment | `apt_` | `apt_Hn5tK2mJ` |
| Practitioner | `prc_` | `prc_Wq8rY4xE` |
| Organization | `org_` | `org_Zn6mT1vB` |
| Claim | `clm_` | `clm_Xk9pR3wF` |

IDs are globally unique, URL-safe, and case-sensitive. They are generated server-side and cannot be specified by the client.

### Common Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `fields` | string (comma-separated) | Restrict response to specified fields. Reduces payload size and PHI exposure. |
| `include` | string (comma-separated) | Include related resources in the response (e.g., `include=practitioner,organization`). |
| `sort` | string | Sort field with optional direction prefix: `sort=name` (ascending) or `sort=-created_at` (descending). |

## Pagination

List endpoints use limit/offset pagination:

```http
GET /v1/patients?limit=20&offset=40
```

| Parameter | Default | Maximum | Description |
|-----------|---------|---------|-------------|
| `limit` | 20 | 100 | Number of results to return |
| `offset` | 0 | -- | Number of results to skip |

The response includes pagination metadata in the body:

```json
{
  "data": [...],
  "pagination": {
    "total": 1523,
    "limit": 20,
    "offset": 40,
    "has_more": true
  }
}
```

For large result sets (10,000+ records), use cursor-based pagination instead:

```http
GET /v1/audit-logs?limit=100&cursor=eyJjcmVhdGVkX2F0IjoiMjAyNC0wMS0xNVQxMDozMDowMFoiLCJpZCI6ImxvZ18xMjM0In0=
```

The cursor is an opaque base64-encoded string returned in the previous response's `pagination.next_cursor` field.

## Error Format

All errors follow [RFC 7807 Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc7807):

```json
{
  "type": "https://api.medvault.health/errors/validation-error",
  "title": "Validation Error",
  "status": 422,
  "detail": "The request body contains invalid fields.",
  "instance": "/v1/patients/pat_7kXm2qR9",
  "errors": [
    {
      "field": "birth_date",
      "code": "invalid_format",
      "message": "Birth date must be in YYYY-MM-DD format."
    },
    {
      "field": "phone",
      "code": "invalid_phone",
      "message": "Phone number must be a valid E.164 format."
    }
  ],
  "correlation_id": "req_Xk9pR3wF4mNq"
}
```

### Standard Error Types

| Status | Type | When Used |
|--------|------|-----------|
| 400 | `bad-request` | Malformed JSON, missing required headers |
| 401 | `unauthorized` | Authentication failure |
| 403 | `forbidden` | Authorization failure |
| 404 | `not-found` | Resource does not exist or user lacks access |
| 409 | `conflict` | Resource already exists or version conflict |
| 422 | `validation-error` | Request body fails validation |
| 429 | `rate-limit-exceeded` | Too many requests |
| 500 | `internal-error` | Unhandled server error |
| 503 | `service-unavailable` | Downstream dependency is unavailable |

!!! warning "PHI Handling"
    Error responses never contain PHI. A `404 Not Found` is returned both when a resource does not exist and when the user lacks permission to access it. This prevents information leakage about the existence of patient records.

## Rate Limiting

Rate limits are enforced per client (identified by API key or user token) at the API Gateway:

| Client Type | Limit | Window |
|-------------|-------|--------|
| User session (patient portal) | 100 requests | 1 minute |
| User session (clinical portal) | 300 requests | 1 minute |
| Service-to-service | 1,000 requests | 1 minute |
| External integration | 500 requests | 1 minute |

Rate limit status is communicated through response headers:

```http
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1700001200
Retry-After: 30
```

When the rate limit is exceeded, the API returns a `429 Too Many Requests` response with the `Retry-After` header indicating how many seconds to wait.

## Idempotency

Mutation requests (POST, PUT, PATCH) support idempotency through the `Idempotency-Key` header:

```http
POST /v1/appointments HTTP/1.1
Idempotency-Key: idk_a1b2c3d4e5f6
Content-Type: application/json

{...}
```

The server stores the response for a given idempotency key for 24 hours. If the same key is sent again, the server returns the stored response without re-executing the operation. This is essential for safely retrying requests that may have failed due to network issues.

## FHIR Compatibility

For endpoints that map to FHIR resources, the API supports the `Accept: application/fhir+json` content type. When this header is present, the response is formatted as a FHIR R4 resource instead of the standard MedVault envelope:

```http
GET /v1/patients/pat_7kXm2qR9 HTTP/1.1
Accept: application/fhir+json
```

This returns a FHIR Patient resource conforming to the US Core Patient Profile. See the [FHIR Data Model ADR](../adr/002-fhir-data-model.md) for background on this design decision.
