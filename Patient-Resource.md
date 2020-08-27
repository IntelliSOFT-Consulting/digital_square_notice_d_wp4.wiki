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

## Examples
#### As JSON
```json
{
   "resource":{
      "resourceType":"Patient",
      "id":"00155ad1-25a5-4172-981e-ff52783d1415",
      "text":{
         "status":"generated",
         "div":"<div xmlns=\"http://www.w3.org/1999/xhtml\"><table class=\"hapiPropertyTable\"><tbody><tr><td>Id:</td><td>00155ad1-25a5-4172-981e-ff52783d1415</td></tr><tr><td>Identifier:</td><td><div>100D9X</div></td></tr><tr><td>Active:</td><td>true</td></tr><tr><td>Name:</td><td> Brian <b>JONES </b></td></tr><tr><td>Gender:</td><td>MALE</td></tr><tr><td>Birth Date:</td><td>14/03/1966</td></tr><tr><td>Deceased:</td><td>false</td></tr><tr><td>Address:</td><td><span>City8121 </span><span>State8121 </span><span>Country8121 </span></td></tr></tbody></table></div>"
      },
      "identifier":[
         {
            "id":"038f34c0-5b4b-4da3-8906-f3526ddaa053",
            "extension":[
               {
                  "url":"http://fhir.openmrs.org/ext/patient/identifier#location",
                  "valueReference":{
                     "reference":"Location/8d6c993e-c2cc-11de-8d13-0010c6dffd0f",
                     "type":"Location",
                     "display":"Unknown Location"
                  }
               }
            ],
            "use":"official",
            "type":{
               "text":"OpenMRS ID"
            },
            "value":"100D9X"
         }
      ],
      "active":true,
      "name":[
         {
            "id":"428d25e0-e862-48b6-b48e-b35ee444c615",
            "family":"Jones",
            "given":[
               "Brian"
            ]
         }
      ],
      "gender":"male",
      "birthDate":"1966-03-14",
      "deceasedBoolean":false,
      "address":[
         {
            "id":"aa725a46-152e-44d3-9f03-b93d1b321548",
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
            ],
            "use":"home",
            "city":"City8121",
            "state":"State8121",
            "postalCode":"98121",
            "country":"Country8121"
         }
      ]
   }
}
```
Examples/Samples generated using(from) [OpenMrs FHIR module](https://github.com/openmrs/openmrs-module-fhir2)