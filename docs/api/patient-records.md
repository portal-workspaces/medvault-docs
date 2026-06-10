# Patient Records API

The Patient Records API provides CRUD operations for patient demographics, clinical data, and related resources. All endpoints require authentication and enforce role-based access controls. Every request that reads or modifies patient data is logged to the audit service.

!!! warning "PHI Handling"
    All resources in this API contain Protected Health Information (PHI). Follow the [PHI handling guidelines](../architecture/security.md#phi-handling-guidelines) and use the `fields` parameter to request only the data you need.

## Base Path

```
/v1/patients
```

## Endpoints

### List Patients

Retrieve a paginated list of patients within the authenticated user's organization. Clinicians see only patients in their care panel unless break-the-glass access is used.

```http
GET /v1/patients?limit=20&offset=0&sort=-updated_at
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Search by patient name (partial match, case-insensitive) |
| `birth_date` | date | Filter by date of birth (YYYY-MM-DD) |
| `mrn` | string | Search by Medical Record Number (exact match) |
| `status` | string | Filter by status: `active`, `inactive`, `deceased` |
| `fields` | string | Comma-separated list of fields to include in response |

**Response:**

```json
{
  "data": [
    {
      "id": "pat_7kXm2qR9",
      "mrn": "MV-00041523",
      "name": {
        "given": "Maria",
        "family": "Santos",
        "prefix": "Ms."
      },
      "birth_date": "1985-03-14",
      "gender": "female",
      "phone": "+15551234567",
      "email": "maria.santos@example.com",
      "address": {
        "line": ["456 Oak Avenue", "Apt 12B"],
        "city": "Portland",
        "state": "OR",
        "postal_code": "97201"
      },
      "primary_care_provider": "prc_Wq8rY4xE",
      "insurance": {
        "payer": "Blue Cross Blue Shield",
        "member_id": "BCB-998877665",
        "group_number": "GRP-44221"
      },
      "status": "active",
      "created_at": "2023-06-15T10:30:00Z",
      "updated_at": "2024-01-10T14:22:00Z"
    }
  ],
  "pagination": {
    "total": 847,
    "limit": 20,
    "offset": 0,
    "has_more": true
  }
}
```

### Get Patient

Retrieve a single patient by ID.

```http
GET /v1/patients/pat_7kXm2qR9
```

Returns the full patient resource. Use the `fields` parameter to restrict the response.

### Create Patient

Register a new patient.

```http
POST /v1/patients
Content-Type: application/json
Idempotency-Key: idk_newpatient_12345

{
  "name": {
    "given": "James",
    "family": "Wilson",
    "prefix": "Mr."
  },
  "birth_date": "1972-11-08",
  "gender": "male",
  "phone": "+15559876543",
  "email": "james.wilson@example.com",
  "address": {
    "line": ["789 Elm Street"],
    "city": "Seattle",
    "state": "WA",
    "postal_code": "98101"
  },
  "ssn": "XXX-XX-1234",
  "insurance": {
    "payer": "Aetna",
    "member_id": "AET-112233445",
    "group_number": "GRP-88990"
  }
}
```

**Response:** `201 Created`

```json
{
  "data": {
    "id": "pat_Nm3kR8wP",
    "mrn": "MV-00041524",
    "name": {
      "given": "James",
      "family": "Wilson",
      "prefix": "Mr."
    },
    "birth_date": "1972-11-08",
    "gender": "male",
    "status": "active",
    "created_at": "2024-01-15T09:00:00Z",
    "updated_at": "2024-01-15T09:00:00Z"
  }
}
```

Note: The SSN is stored with field-level encryption and is never returned in API responses. The MRN is generated server-side.

### Update Patient

Update patient demographics. Uses JSON Merge Patch semantics.

```http
PATCH /v1/patients/pat_7kXm2qR9
Content-Type: application/merge-patch+json

{
  "phone": "+15559999999",
  "address": {
    "line": ["123 New Street"],
    "city": "Portland",
    "state": "OR",
    "postal_code": "97202"
  }
}
```

**Response:** `200 OK` with the updated patient resource.

### Get Patient Clinical Summary

Retrieve a consolidated clinical summary including active conditions, current medications, allergies, and recent encounters.

```http
GET /v1/patients/pat_7kXm2qR9/clinical-summary
```

**Response:**

```json
{
  "data": {
    "patient_id": "pat_7kXm2qR9",
    "conditions": [
      {
        "id": "cnd_Xp4mK9wR",
        "code": "E11.9",
        "display": "Type 2 diabetes mellitus without complications",
        "clinical_status": "active",
        "onset_date": "2019-04-22"
      },
      {
        "id": "cnd_Lq7nT2vB",
        "code": "I10",
        "display": "Essential hypertension",
        "clinical_status": "active",
        "onset_date": "2020-08-15"
      }
    ],
    "medications": [
      {
        "id": "med_Wp5rN3xF",
        "name": "Metformin 500mg",
        "dosage": "1 tablet twice daily",
        "status": "active",
        "prescribed_date": "2023-07-01"
      }
    ],
    "allergies": [
      {
        "id": "alg_Km8tQ1yH",
        "substance": "Penicillin",
        "reaction": "Anaphylaxis",
        "severity": "severe",
        "status": "active"
      }
    ],
    "recent_encounters": [
      {
        "id": "enc_Lp3vN8wQ",
        "type": "office_visit",
        "date": "2024-01-05",
        "provider": "prc_Wq8rY4xE",
        "reason": "Diabetes follow-up"
      }
    ]
  }
}
```

## FHIR Resource Mapping

When the `Accept: application/fhir+json` header is used, patient records are returned as FHIR R4 Patient resources conforming to the [US Core Patient Profile](http://hl7.org/fhir/us/core/StructureDefinition-us-core-patient.html).

| MedVault Field | FHIR Path | Notes |
|----------------|-----------|-------|
| `id` | `Patient.id` | Prefixed ID without the `pat_` prefix |
| `mrn` | `Patient.identifier[mrn]` | System: `https://medvault.health/mrn` |
| `name.given` | `Patient.name.given` | |
| `name.family` | `Patient.name.family` | |
| `birth_date` | `Patient.birthDate` | |
| `gender` | `Patient.gender` | Mapped to FHIR gender codes |
| `phone` | `Patient.telecom[phone]` | |
| `email` | `Patient.telecom[email]` | |
| `address` | `Patient.address` | |
| `ssn` | Not mapped | SSN is never included in FHIR responses |

## Error Codes

| Status | Code | Description |
|--------|------|-------------|
| 400 | `invalid_date_format` | Date field does not match YYYY-MM-DD format |
| 400 | `invalid_phone_format` | Phone number is not valid E.164 format |
| 404 | `patient_not_found` | Patient does not exist or caller lacks access |
| 409 | `duplicate_patient` | MPI matching found an existing patient with the same demographics |
| 422 | `missing_required_field` | A required field is missing from the request body |
| 422 | `invalid_insurance` | Insurance information failed validation against payer directory |
