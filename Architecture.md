The architecture has been designed to support an integrated approach to patient-level indicator reporting. In this setup, different types of Point of care systems that are able to share patient-level data via FHIR can participate by sending data to a shared health record. Our focus, however, is on Bahmni as a Point of Care System.
![](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d/blob/master/Integrated%20Approach1.png)This first iteration of the architecture depicts how longitudinal client data will be retrieved from an instance of Bahmni and sent to a Shared Health Record residing on a Hapi FHIR server via an Interoperability Layer. The HAPI FHIR server will serve as a repository for Shared Health Records as well as FHIR MEASURE resources that will be used for computing the reporting indicators (TX_PVLS in this case).

Below are the main components of the Architecture:

**Bahmni Point of Care system** 

***

1) **Atom feed module:**
This module will be responsible for intercepting and exposing events relating to patient registration and clinical encounters. This is a module that already exists within the Bahmni eco-system

2) **HIE Atomfeed client:**
This will be a new introduction to the Bahmni ecosystem. Its sole responsibility will be to check for new events, generate the necessary FHIR bundles (with the help of the FHIR2 module) and submit them to the Interoperabiltliy Layer.

3) **OpenMRS FHIR module:**
This module already exists as an OpenMRS artefact and is actively under development. It will be introduced to the Bahmni ecosystem and its sole responsibility will be to generate FHIR bundles upon request.

**Interoperability Layer (IOL)**

***

The interoperability layer will sit at the heart of data exchange. It will receive transactions from the Bahmni POC instances and relay them to a longitudinal client record residing in the Shared Health Record. [Open Health Information Mediator(OpenHIM)](http://openhim.org/), a reference IOL application, will be used for this purpose. We will leverage the [OpenHIM Mapping Mediator](https://github.com/jembi/openhim-mediator-mapping) to perform any necessary validations and transformations before sending data to the Shared Health Record.

    
**HAPI FHIR Server**

***

 The HAPI FHIR server will act as both the Shared health record and a repository for FHIR measure resources definitions. The Shared Health record will store client longitudinal records relating to clinical encounters. The FHIR measure resources will form the basis for the calculation of the reporting indicators.   
_more details to follow_

