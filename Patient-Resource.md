# Patient

[Patient](https://www.hl7.org/fhir/patient.html) is an FHIR resource that represents demographics and administrative information about a person receiving care or other health-related services. The patient resource will be able to support/represent both patient identifiers and demographics - Patient-related data collected during the registration process e.g names, sex, age, country of birth, etc.

Bahmni (OpenMrs Data model) that supports or where patient identifiers and demographics are derived from includes the following:
1. Patient
2. PatienIdentifier
3. PatiendIdentifierType
4. Person
5. PersonName
6. PersonAddress
7. PersonAttribute
8. PersonAtttributeType


From the data models above you will notice that most of the data elements aren’t part of Patient resource core specification. All the missing data elements will be added as extensions.

## Mapping Between Bahmni(OpenMrs) and FHIR
| Bahmni(OpenMrs) Data Model            | FHIR Resource Element        |
|---------------------------------------|------------------------------|
| `Patient.uuid`                        | `Patient.id`                 |
| `Patient.activeIdentifiers`           | `Patient.identifier`         |
| `Patient.voided (is false)`           | `Patient.active`             |
| `Patient.personName.familyname`       | `Patient.HumanName.family`   |
| `Patient.personName.givenName`        | `Patient.HumanName.given`    |
| `Patient.personName.middleName`       | `Patient.HumanName.given`    |
| `Patient.gender`                      | `Patient.gender`             |
| `Patient.birthDate`                   | `Patient.birthDate`          |
| `Patient.dead` or `Patient.deathDate` | `Patient.deceased[x]`        |
| `Patient.personAddress.uuid`          | `Patient.address.id`         |
| `Patient.personAddress.cityVillage`   | `Patient.address.city`       |
| `Patient.personAddress.stateProvince` | `Patient.address.state`      |
| `Patient.personAddress.country`       | `Patient.address.country`    |
| `Patient.personAddress.postalCode`    | `Patient.address.postalCode` |


## Extensions
Core [patient resource](https://www.hl7.org/fhir/patient.html) will not cover/contain all the data elements for our use case. We will accommodate them by adding extensions, which includes:
* PersonName.prefix
* PersonName.familyNamePrefix
* PersonName.familyName2
* PersonName.familyNameSuffix
* PersonName.degree
* PersonAddress.latitude
* PersonAddress.longitude
* PersonAddress.address1
* PersonAddress.address2
* PersonAddress.address3
* PersonAddress.address4
* PersonAddress.address5
* PersonAddress.address6
* PersonAddress.address7
* PersonAddress.address8
* PersonAddress.address9
* PersonAddress.address10
* PersonAddress.address11
* PersonAddress.address12
* PersonAddress.address13
* PersonAddress.address14
* PersonAddress.address15

Sample extension element for a person's address - address1
```json
{
   "extension":[
      {
         "url":"http://fhir.openmrs.org/ext/address",
         "extension":[
            {
               "url":"http://fhir.openmrs.org/ext/address#address1",
               "valueString":"Address18121"
            }
         ]
      }
   ]
}
``` 
Generated from [OpenMrs fhir module](https://github.com/openmrs/openmrs-module-fhir2)

## Supported Elements
* Patient.id
* Patient.identifier
* Patient.name
* Patient.active
* Patient.gender
* Patient.birthDate
* Patient.deceased
* Patient.address

## 