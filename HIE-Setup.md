# Overview

The HIE Setup consists of an OpenHIM instance that receives requests as FHIR bundles and forwards them to a downstream server (SHR). A Client registry (OpenCR) has also been set up to store Patient demographics and identifier information. The metadata mapping mediator has been set up to provide channels for sending patient demographic data to OpenCR and clinical records to a HAPI-FHIR Server.

![IPLIR HIE Workflow](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/IPLIR%20HIE%20Workflow.png)

# Communicating with OpenHIM

The end-points below have been configured on OpenHIM to support the overall workflow. They all use basic authentication.

> Username: fhir 

> password: 12345

## Add patient
URL: http://45.33.84.72:5001/fhir/patient

Http Method: POST

Request body type: JSON

FHIR Resource type: [Patient Resource](https://www.hl7.org/fhir/patient.html)

## Add encounter
URL: http://45.33.84.72:5001/fhir/encounter

Http Method: POST

Request body type: JSON

FHIR Resource type: [Patient Resource](http://hl7.org/fhir/R4/Encounter.html)

## Add observation
URL: http://45.33.84.72:5001/fhir/observation

Http Method: POST

Request body type: JSON

FHIR Resource type: [Observation Resource](http://hl7.org/fhir/R4/Observation.html)

### Postman collection

https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/IPLIR.postman_collection.json
# Source code

OpenCR: https://github.com/IntelliSOFT-Consulting/client-registry
 
OpenHIM's metadata Mapping mediator
https://github.com/IntelliSOFT-Consulting/openhim-mediator-mapping

OpenHIM & OpenCR Docker:
https://github.com/IntelliSOFT-Consulting/dsquare-openhim-opencr-docker


