# Observation

[Observation](https://www.hl7.org/fhir/observation.html) is an FHIR resource that is measurements and simple assertions made about a patient, device, or other subjects.

For this project, the Observation resource is mapped to the Obs Object. It will be used to represent the lab results.



## Mapping between Bahmni(OpenMrs) and FHIR
| Bahmni(OpenMrs) Data Model | FHIR Resource Element   |
|----------------------------|-------------------------|
| `Obs.uuid`                 | `Observation.id`        |
| `Obs.status`               | `Observation.status`    |
| `Obs.patient`              | `Observation.subject`   |
| `Obs.encounter`            | `Observation.encounter` |
| `Obs.concept`              | `Observation.code`      |
| `Obs.value[x]`             | `Observation.value[x]`  |
| `Obs.groupMembers`         | `Observation.component` |

## Extensions
