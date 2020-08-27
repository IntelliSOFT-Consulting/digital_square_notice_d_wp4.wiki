# Encounter

[Encounter](https://www.hl7.org/fhir/encounter.html) is an interaction between a patient and healthcare provider(s) for the purpose of providing healthcare service or assessing the health status of a patient.

Bahmni (OpenMrs) data models that constitute to FHIR encounter resource
 1. Encounter
 2. EncounterType
 3. EncounterProvider
 4. EncounterRole

## Mapping between Bahmni(Openmrs) and FHIR

| Bahmni(OpenMrs) Data Model | FHIR Resource Element               |
|----------------------------|-------------------------------------|
| `Encounter.uuid`           | `Encounter.id`                      |
| `Encounter.status`         | `Encounter.EncounterStatus.UNKNOWN` |
| `Encounter.patient`        | `Encounter.subject`                 |
| `Encounter.Participant`    | `Encounter.encounterProvider`       |
| `Encounter.location`       | `Encounter.location`                |
|                            |                                     |

## Extensions