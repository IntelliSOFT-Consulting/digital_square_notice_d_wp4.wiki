# Overview

The HIE Setup consists of an OpenHIM instance that receives requests as FHIR bundles and forwards them to a downstream server (SHR). A Client registry (OpenCR) has also been set up to store Patient demographics and identifier information. The metadata mapping mediator has been set up to provide channels for sending patient demographic data to OpenCR and clinical records to a HAPI-FHIR Server.

![IPLIR HIE Workflow](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/IPLIR%20HIE%20Workflow.png)

# Source codes

OpenCR: https://github.com/IntelliSOFT-Consulting/client-registry

OpenHIM & OpenCR Docker:
https://github.com/IntelliSOFT-Consulting/dsquare-openhim-opencr-docker
 
OpenHIM's metadata Mapping mediator
https://github.com/IntelliSOFT-Consulting/openhim-mediator-mapping


