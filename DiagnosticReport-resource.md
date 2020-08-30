# DiagnosticReport
[DiagnosticReport](https://www.hl7.org/fhir/diagnosticreport.html) is an FHIR resource that is used to represent findings and interpretation of diagnostic tests performed on patients, groups of patients, and/or specimens derived from these. The report includes clinical context such as requesting and provider information, and some mix of atomic results, images, textual and coded interpretations, and formatted representation of diagnostic reports.

DiagnosticReport references Observations holding lab order results through the result element, which conceptually maps well to an OpenMRS Obs Group.


## Mapping between DiagnosticReport and FHIR

| Bahmni(OpenMrs) Data Model                                                | FHIR Resource Element      |
|---------------------------------------------------------------------------|----------------------------|
| `Obs.uuid`                                                                | `DiagnosticReport.id`      |
| `Obs.status`                                                              | `DiagnosticReport.status`  |
| `Obs.patient`                                                             | `DiagnosticReport.subject` |
| `Obs.encounter`                                                           | `Diagnostic.encounter`     |
| `Obs.concept`                                                             | `DiagnosticReport.code`    |
| `Obs.dateCreated`                                                         | `Observation.issued`       |
| `Obs.groupMembers`                                                        | `Observation.result`       |
| Static mapping to [this](http://hl7.org/fhir/v2/0074/index.html#v2-0074-LAB) | `Observation.category`     |

## Extensions