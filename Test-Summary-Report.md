### Introduction 
The Notice D Bahmni Support for Patient-Indicator Level Reporting system testing was guided by the QA Scope Of Work and the work done between August 2020 to November 2020 which entailed setting up and configuring the Point Of Care(Bahmni) and various HIE components that would facilitate collection of the relevant patient data and eventually the calculation of the TX_PVLS indicator.  End to end testing of the systems was conducted focussing on the items captured in the Scope of Work.

### Scope of testing
The following processes were In scope and were validated:  
  
1. **Bahmni (Point of Care).**  
Patient registration: Add and edit operations  
Clinical encounters: Start patient visit, submit lab order (Viral Load test), submit lab results   
2. **OpenHIM (Interoperability Layer)**  
Patient registration: Confirm that add and edit operations are being posted to OpenHIM   
Clinical encounters: Confirm that clinical encounters are being posted to OpenHIM   
3. **OpenCR (Client registry)**  
Patient registration; Add and edit operations  
4. **HAPI FHIR (Shared Health Record)**  
Clinical encounters: Confirm that clinical observations (HIV Viral Loads) are being posted to the HAPI FHIR server.  

### Test Methodology
##### Test documents
1. [System Test Cases](https://docs.google.com/spreadsheets/d/1vHL9dGNCqcTxsLSsEuRYuxukJvOZ8JnGkd6D0NNl-s8/edit#gid=253469539) - The Test cases documents contain test data, preconditions, expected results and postconditions, for the various test scenarios in Bahmni and the Health Information Exchange components.  
2. [Test results](https://drive.google.com/drive/u/1/folders/1LYCmpT6OLFf1p8r_oVDhneXTCKI9Rg4D) - The Test results contains the results of the various test iterations that have been executed by the testing team.   
3. [Bug Tracking Document](https://docs.google.com/spreadsheets/d/1qa0cWmGFFPSCoSHhA4iNUStFNV_hRDC3Oqd9syJsWgc/edit#gid=133507808)- The bug tracking documents contain all the bugs/ issues that were discovered during the testing cycle. It contains the defect descriptions, steps to reproduce the defects, the severity of the defect and the state(Open/ In-progress/ Fixed) 

#### Test Iterations
3 test iterations were carried out for the systems and the results are documented in the [Test Results Folder](https://drive.google.com/drive/u/1/folders/1LYCmpT6OLFf1p8r_oVDhneXTCKI9Rg4D) 

#### Defect Management
The defects encountered during execution were identified and logged in the Bug Report Documents. To ease tracking of the bugs’ status throughout the testing cycle, a status field is provided and updated as relevant during testing and development.

### Findings
#### Final Defect Summary
The following bugs were encountered during test execution and currently being worked on by the development team:  
1. The system has form fields in a foreign language - Open
2. OpenCR - Not getting results on OpenCR when searching for patients that have been created in Bahmni - Open
3. HAPI FHIR - Viral load responses not appearing - Open



