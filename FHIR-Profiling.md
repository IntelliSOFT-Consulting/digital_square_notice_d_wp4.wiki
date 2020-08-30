This page contains information about the FHIR profiles of resources that will be used across the project. It will be updated progressively throughout the life of the project:

FHIR Profile is the HL7 FHIR standard that defines a set of base resources, e.g [Encounter](https://www.hl7.org/fhir/encounter.html), [patient](https://www.hl7.org/fhir/patient.html), and [observation](https://www.hl7.org/fhir/observation.html) e.t.c. The standard base resources have very generic definitions, they hardly have mandatory elements. 

An FHIR profile allows you to author and publish a customized, more specific resource definition to suit a specific use-case, by specifying a set of constraints and /or extensions on the base resource. Concrete Base/Domain FHIR resource like Patient and Observation can express their conformance to a specific profile.

[FHIR Profiling](https://www.hl7.org/fhir/profiling.html) involves restricting resources, bindings, formal constraints, extensions, and slicing. In this project we are going to focus mainly on:
  - Restricting a resources e.g Observation resource to represent the viral load count:
      * A fixed `observation.code.coding.system='<CIEL URI>'`
      * A fixed `observation.code.coding.code='165176'`
  - Adding extensions
  - Maybe Bindings

For the purpose of the project, we've identified resources that will be used. These resources include:

1. [Patient Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Patient-Resource)
2. [Encounter Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Encounter-Resource)
3. [Observation Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Observation-Resource)
4. [Diagnostic Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Diagnostic-Resource)

 
