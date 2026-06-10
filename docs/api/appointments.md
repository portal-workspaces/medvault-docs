# Appointments API

The Appointments API manages the scheduling lifecycle: checking provider availability, booking appointments, managing waitlists, and handling cancellations. The service integrates with the notification system to send reminders and confirmations.

## Base Path

```
/v1/appointments
```

## Booking Flow

The standard booking flow involves three steps:

1. **Check availability** -- Query open slots for a provider and date range.
2. **Hold a slot** -- Reserve a time slot for 10 minutes while the patient confirms.
3. **Confirm the booking** -- Finalize the appointment.

This three-step process prevents double-booking when multiple users are scheduling simultaneously.

```
Client                      API                         scheduling-svc
  │                          │                                │
  │  GET /availability       │                                │
  │─────────────────────────►│  Query available slots         │
  │                          │───────────────────────────────►│
  │                          │◄───────────────────────────────│
  │◄─────────────────────────│  Available slots               │
  │                          │                                │
  │  POST /holds             │                                │
  │─────────────────────────►│  Reserve slot (10 min TTL)     │
  │                          │───────────────────────────────►│
  │                          │◄───────────────────────────────│
  │◄─────────────────────────│  Hold confirmation + hold_id   │
  │                          │                                │
  │  POST /appointments      │                                │
  │  (with hold_id)          │                                │
  │─────────────────────────►│  Confirm booking               │
  │                          │───────────────────────────────►│
  │                          │◄───────────────────────────────│
  │◄─────────────────────────│  Appointment confirmed         │
```

## Endpoints

### Check Availability

Retrieve available time slots for a provider within a date range.

```http
GET /v1/appointments/availability?provider_id=prc_Wq8rY4xE&date_from=2024-02-01&date_to=2024-02-07&duration=30
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `provider_id` | string | Yes | Provider to check availability for |
| `date_from` | date | Yes | Start of date range (YYYY-MM-DD) |
| `date_to` | date | Yes | End of date range (YYYY-MM-DD, max 30 days from `date_from`) |
| `duration` | integer | No | Appointment duration in minutes (default: 30) |
| `visit_type` | string | No | Filter by visit type: `in_person`, `telehealth`, `both` |
| `location_id` | string | No | Filter by clinic location |

**Response:**

```json
{
  "data": {
    "provider_id": "prc_Wq8rY4xE",
    "provider_name": "Dr. Sarah Chen",
    "slots": [
      {
        "date": "2024-02-01",
        "times": [
          {
            "start": "09:00",
            "end": "09:30",
            "visit_types": ["in_person", "telehealth"],
            "location": {
              "id": "loc_Mn4kR8wP",
              "name": "Downtown Clinic"
            }
          },
          {
            "start": "10:30",
            "end": "11:00",
            "visit_types": ["in_person"],
            "location": {
              "id": "loc_Mn4kR8wP",
              "name": "Downtown Clinic"
            }
          },
          {
            "start": "14:00",
            "end": "14:30",
            "visit_types": ["telehealth"],
            "location": null
          }
        ]
      },
      {
        "date": "2024-02-02",
        "times": [
          {
            "start": "08:30",
            "end": "09:00",
            "visit_types": ["in_person", "telehealth"],
            "location": {
              "id": "loc_Mn4kR8wP",
              "name": "Downtown Clinic"
            }
          }
        ]
      }
    ]
  }
}
```

### Hold a Slot

Reserve a time slot temporarily. The hold expires after 10 minutes if not confirmed.

```http
POST /v1/appointments/holds
Content-Type: application/json

{
  "provider_id": "prc_Wq8rY4xE",
  "patient_id": "pat_7kXm2qR9",
  "date": "2024-02-01",
  "start_time": "09:00",
  "duration": 30,
  "visit_type": "in_person",
  "location_id": "loc_Mn4kR8wP"
}
```

**Response:** `201 Created`

```json
{
  "data": {
    "hold_id": "hld_Vp6nT3xQ",
    "expires_at": "2024-01-20T15:10:00Z",
    "status": "held"
  }
}
```

### Confirm Appointment

Finalize the booking using a hold ID.

```http
POST /v1/appointments
Content-Type: application/json
Idempotency-Key: idk_booking_78901

{
  "hold_id": "hld_Vp6nT3xQ",
  "reason": "Annual physical exam",
  "notes": "Patient requests interpreter for Spanish.",
  "insurance_verified": true,
  "reminder_preferences": {
    "email": true,
    "sms": true,
    "sms_24h_before": true,
    "sms_2h_before": true
  }
}
```

**Response:** `201 Created`

```json
{
  "data": {
    "id": "apt_Hn5tK2mJ",
    "patient_id": "pat_7kXm2qR9",
    "provider_id": "prc_Wq8rY4xE",
    "date": "2024-02-01",
    "start_time": "09:00",
    "end_time": "09:30",
    "visit_type": "in_person",
    "location": {
      "id": "loc_Mn4kR8wP",
      "name": "Downtown Clinic",
      "address": "100 Medical Center Dr, Portland, OR 97201"
    },
    "reason": "Annual physical exam",
    "status": "confirmed",
    "created_at": "2024-01-20T15:02:00Z"
  }
}
```

Upon confirmation, the system:

1. Publishes an `appointment.booked` event to Kafka.
2. Sends a confirmation email and SMS to the patient.
3. Adds the appointment to the provider's schedule.
4. Schedules reminder notifications based on the patient's preferences.

### Get Appointment

```http
GET /v1/appointments/apt_Hn5tK2mJ
```

### List Appointments

```http
GET /v1/appointments?patient_id=pat_7kXm2qR9&status=confirmed&date_from=2024-01-01
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `patient_id` | string | Filter by patient |
| `provider_id` | string | Filter by provider |
| `status` | string | Filter by status: `confirmed`, `checked_in`, `completed`, `cancelled`, `no_show` |
| `date_from` | date | Start of date range |
| `date_to` | date | End of date range |
| `visit_type` | string | Filter by visit type |

### Cancel Appointment

```http
POST /v1/appointments/apt_Hn5tK2mJ/cancel
Content-Type: application/json

{
  "reason": "patient_request",
  "notes": "Patient needs to reschedule due to work conflict."
}
```

**Response:** `200 OK`

```json
{
  "data": {
    "id": "apt_Hn5tK2mJ",
    "status": "cancelled",
    "cancelled_at": "2024-01-22T11:00:00Z",
    "cancellation_reason": "patient_request",
    "cancellation_fee_applied": false
  }
}
```

## Cancellation Policy

The cancellation policy is configurable per organization. Default rules:

| Timing | Policy |
|--------|--------|
| More than 24 hours before appointment | Free cancellation |
| 4-24 hours before appointment | Warning issued; no fee for first occurrence |
| Less than 4 hours before appointment | Cancellation fee may apply ($25 default) |
| No-show | No-show fee may apply ($50 default); three consecutive no-shows may trigger scheduling restrictions |

Cancellation fees are waived automatically for:

- Emergency situations (when flagged by staff)
- Provider-initiated cancellations
- Schedule changes due to provider unavailability

## Waitlist

When no slots are available for a desired date range, patients can join a waitlist:

```http
POST /v1/appointments/waitlist
Content-Type: application/json

{
  "patient_id": "pat_7kXm2qR9",
  "provider_id": "prc_Wq8rY4xE",
  "date_from": "2024-02-01",
  "date_to": "2024-02-14",
  "preferred_times": ["morning", "afternoon"],
  "visit_type": "in_person",
  "reason": "Follow-up for lab results"
}
```

When a slot opens (due to cancellation or schedule expansion), the system automatically:

1. Identifies the highest-priority waitlist entry matching the slot.
2. Sends a notification to the patient with a link to confirm.
3. Holds the slot for 30 minutes while the patient responds.
4. If the patient does not confirm, the slot is offered to the next waitlist entry.

## Error Codes

| Status | Code | Description |
|--------|------|-------------|
| 400 | `invalid_date_range` | `date_to` is before `date_from` or range exceeds 30 days |
| 404 | `provider_not_found` | Provider does not exist or is inactive |
| 409 | `slot_unavailable` | The requested time slot is no longer available |
| 409 | `hold_expired` | The hold has expired; start the booking flow again |
| 409 | `duplicate_appointment` | Patient already has an appointment with this provider on this date |
| 422 | `invalid_visit_type` | Visit type is not supported by this provider or location |
