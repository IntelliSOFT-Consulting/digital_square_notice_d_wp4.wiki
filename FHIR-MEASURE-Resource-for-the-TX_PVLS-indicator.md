# Objective

Define a FHIR Measure resource for calculating the [TX_PVLS](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Concepts) indicator. 
 
# Methodology

The quality measure resource definition is based on the [Quality Measure implementation guide](http://hl7.org/fhir/us/cqfmeasures/index.html) for representing electronic Clinical QUality MEasures (eCQMs) using the FHIR clinical Reasoning Module and Clinical Quality Language (CQL). 

The Measure resource will represent a structured, computable definition of the TX_PVLS indicator

It is an experimental FHIR measure resource and an important component of the Proof of Concept Patient-level indicator reporting work.

The Measure resource will be stored in a FHIR data store (SHR) and consists of the following components:  

# Quality Measure resource

https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/measure-Tx_PVLS

	{
	   "resourceType": "Measure",
	   "id": "measure-TX_PVLS",
	   "description": "TX_PVLS indicator FHIR Measure Resource",
	   "identifier": [
		   {
			   "use": "official",
			   "value": "TX_PVLS"
		   }
	   ],
	   "version": "0.0.1",
	   "title": "TX_PVLS indicator FHIR Measure Resource",
	   "status": "draft",
	   "experimental": true,
	   "group": [
		   {
			   "id": "population",
			   "population": [
				   {
					   "code": {
						   "coding": [
							   {
								   "code": "initial-population",
								   "system": "http://terminology.hl7.org/CodeSystem/measure-population",
								   "display": "Initial Population"
							   }
						   ]
					   },
					   "criteria": {
						   "language": "text/cql.identifier",
						   "expression": "Initial Population"
					   }
				   },
				   {
					   "code": {
						   "coding": [
							   {
								   "code": "numerator",
								   "system": "http://terminology.hl7.org/CodeSystem/measure-population",
								   "display": "Numerator"
							   }
						   ]
					   },
					   "criteria": {
						   "language": "text/cql.identifier",
						   "expression": "Numerator"
					   }
				   },
				   {
					   "code": {
						   "coding": [
							   {
								   "code": "denominator",
								   "system": "http://terminology.hl7.org/CodeSystem/measure-population",
								   "display": "Denominator"
							   }
						   ]
					   },
					   "criteria": {
						   "language": "text/cql.identifier",
						   "expression": "Denominator"
					   }
				   }
			   ]
		   }
	   ]
	}

# Accessing the resource

The resource has been published in the Shared Health Records instance of the PLIR project (FHIR data store). To access the resource, send the following http GET request

    REQUEST
    GET http://45.33.84.72:8095/fhir/Measure

    HTTP HEADERS
    Accept-Charset: utf-8

    Accept: application/fhir+xml;q=1.0, application/fhir+json;q=1.0, application/xml+fhir;q=0.9, application/json+fhir;

# Library resource

This resource will be used in conjunction with a Library resource which will contain the Clinical Quality Language (CQL) definition.

