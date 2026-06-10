# ADR-002: FHIR R4 as Internal Data Model

**Status**: Accepted
**Date**: 2023-03-22
**Decision makers**: Sarah Kim (CTO), Elena Vasquez (Principal Engineer, Interop), David Park (Principal Engineer)

## Context

MedVault integrates with external Electronic Health Record (EHR) systems for data exchange. Our initial implementation used a custom internal data model, with translation layers at the integration boundary to convert between our model and the external system's format (typically HL7 FHIR R4 or HL7v2).

This approach created several problems:

1. **Mapping proliferation**: Each new EHR integration required a new set of mappings between our internal model and the external format. With 15 integration partners, we maintained 15 sets of transformation logic, each with its own edge cases and bugs.

2. **Data loss during translation**: Our custom model did not always have fields corresponding to every FHIR resource element. When data arrived from an external system, some clinically relevant information was lost in translation. When we later sent data back to the same or a different system, the lost fields were conspicuously absent.

3. **Specification drift**: Our internal model evolved based on feature requirements, gradually diverging from healthcare data standards. This made it increasingly difficult to adopt new FHIR profiles (e.g., US Core Implementation Guide updates) or support new resource types.

4. **Duplicate definitions**: Our Patient, Encounter, Observation, and other internal models were effectively reinventions of FHIR resources with different names and slightly different structures. This was wasted effort that added no value.

5. **Interoperability regulations**: The 21st Century Cures Act and ONC's information blocking rules require certified health IT to support FHIR-based patient access APIs. Our custom model was an unnecessary layer between the data and the required FHIR API surface.

## Decision

We will adopt FHIR R4 (Fast Healthcare Interoperability Resources, Release 4) as the canonical data model for all internal services, specifically conforming to the [US Core Implementation Guide](http://hl7.org/fhir/us/core/) profiles where applicable.

This means:

- **Internal services use FHIR resource structures** for their primary domain objects. `patient-svc` works with FHIR Patient resources, `clinical-svc` works with Encounter, Condition, and Observation resources, etc.
- **Database schemas model FHIR resources**: PostgreSQL tables and columns map to FHIR resource elements. We store FHIR resources as structured relational data (not raw JSON blobs) for query efficiency, but the schema is derived from the FHIR specification.
- **API contracts are FHIR-aligned**: Internal and external APIs accept and return FHIR-structured payloads. The MedVault API envelope wraps FHIR resources for pagination and error handling but does not redefine the resource structure.
- **Extensions for custom fields**: When we need fields that FHIR does not define (e.g., internal workflow status, billing metadata), we use FHIR's extension mechanism with a MedVault-defined extension URL (`https://medvault.health/fhir/extensions/`).
- **Terminology bindings**: We use standard code systems (SNOMED CT, ICD-10, LOINC, RxNorm, CPT) as defined by FHIR value sets. Custom codes are mapped to standard codes where possible.

### FHIR Resources in Use

| Service | Primary FHIR Resources | US Core Profile |
|---------|----------------------|-----------------|
| patient-svc | Patient, RelatedPerson, Coverage | US Core Patient |
| clinical-svc | Encounter, Condition, Observation, AllergyIntolerance, CarePlan | US Core Encounter, Condition, Observation, AllergyIntolerance |
| scheduling-svc | Appointment, Schedule, Slot | N/A (no US Core profile) |
| billing-svc | Claim, ClaimResponse, ExplanationOfBenefit, Coverage | N/A (uses X12 for claims) |
| lab-results-svc | ServiceRequest, DiagnosticReport, Observation, Specimen | US Core DiagnosticReport, Laboratory Result Observation |
| rx-svc | MedicationRequest, Medication, MedicationStatement | US Core MedicationRequest |
| document-svc | DocumentReference, Binary | US Core DocumentReference |
| auth-svc | Practitioner, PractitionerRole, Organization | US Core Practitioner, Organization |

## Consequences

### Positive

- **Eliminated mapping layer**: External integrations no longer require custom mappings. Data arrives in FHIR and is stored as FHIR. The `fhir-gateway` service is now primarily a routing and authorization layer, not a transformation engine.
- **Reduced data loss**: Since we store data in the same structure it arrives in, no fields are lost during ingestion. Extensions allow us to preserve non-standard fields from external systems.
- **Simpler onboarding for healthcare engineers**: Engineers with EHR or health IT experience already understand FHIR. They can contribute productively without learning a proprietary data model.
- **Regulatory compliance**: Our FHIR R4 API satisfies ONC's FHIR-based patient access requirements without an additional translation layer.
- **Ecosystem compatibility**: We can leverage FHIR libraries, validators, and testing tools (HAPI FHIR, FHIR Shorthand, Touchstone) rather than building custom equivalents.
- **Standard terminology**: Using SNOMED, ICD-10, LOINC, and RxNorm codes improves clinical decision support and analytics by providing standardized coding across all data sources.

### Negative

- **FHIR complexity**: FHIR is a large specification with many resource types, extensions, and profiles. Not every engineer needs to understand the full spec, but the learning curve for healthcare data modeling is steeper than a custom model.
- **Verbose payloads**: FHIR resources include metadata fields (resourceType, meta, text) that add payload size. For internal high-throughput communication, this overhead is measurable (approximately 15% larger than our previous custom payloads).
- **Schema rigidity for non-clinical data**: Some platform concerns (notification preferences, feature flags, billing workflow state) do not map naturally to FHIR resources. We use custom extensions or separate non-FHIR models for these.
- **Migration effort**: Migrating the existing data from the custom model to FHIR was a significant project (3 months, 2 engineers). Data migration scripts had to handle edge cases where the custom model allowed values that FHIR profiles do not.
- **Database design tradeoffs**: Storing FHIR resources as relational data requires mapping the FHIR structure to tables, which is not always straightforward for deeply nested or polymorphic elements (e.g., `Observation.value[x]`).

### Mitigations

- **FHIR training**: All engineers complete a 4-hour FHIR fundamentals training as part of onboarding. The interop team holds monthly office hours for FHIR questions.
- **Shared FHIR library**: The `medvault-fhir` library provides Go structs, validation functions, and database helpers for all FHIR resources in use. Engineers work with typed objects, not raw JSON.
- **Profile-specific validation**: We validate against US Core profiles (not the full FHIR specification) to reduce complexity and catch data quality issues early.
- **Non-FHIR domains**: Services that do not deal with clinical data (e.g., notification-svc, analytics-svc internal models) are not required to use FHIR structures.

## Alternatives Considered

### Custom Internal Model with FHIR Boundary Layer

We considered keeping the custom internal model and improving the FHIR translation layer at the `fhir-gateway` boundary.

**Rejected because**: This perpetuates the mapping proliferation problem. Every new FHIR profile or resource type requires new translation logic. The data loss problem would persist because the internal model would always lag behind the FHIR specification.

### FHIR Resources as JSON Blobs

We considered storing FHIR resources as raw JSON in PostgreSQL (using the `jsonb` column type) rather than mapping them to relational schemas.

**Rejected because**: JSON blob storage sacrifices query performance for flexibility. Clinical queries (e.g., "find all patients with active diabetes") require efficient indexed lookups that are difficult to optimize on deeply nested JSON paths. Additionally, schema enforcement at the database level prevents entire categories of data quality bugs.

### HL7v2 as Internal Model

Some team members suggested using HL7v2 as the internal model, given that many reference labs and legacy EHR systems still use HL7v2 for data exchange.

**Rejected because**: HL7v2 is a message-oriented format, not a data model. It lacks the resource-based structure needed for RESTful APIs and database modeling. Additionally, the healthcare industry is moving toward FHIR; investing in HL7v2 as an internal model would be moving in the wrong direction.
