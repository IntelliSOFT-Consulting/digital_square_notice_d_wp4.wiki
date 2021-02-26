# Objective

Define a FHIR Measure resource for calculating the [TX_PVLS](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Concepts) indicator. 
 
# Methodology

The quality measure resource definition is based on the [Quality Measure implementation guide](http://hl7.org/fhir/us/cqfmeasures/index.html) for representing electronic Clinical QUality MEasures (eCQMs) using the FHIR clinical Reasoning Module and Clinical Quality Language (CQL). 

The Measure resource will represent a structured, computable definition of the TX_PVLS indicator

It is an experimental FHIR measure resource and an important component of the Proof of Concept Patient-level indicator reporting work.

The Measure resource will be stored in a FHIR data store (SHR) and consists of the following components:  

# [Quality Measure Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Measure/TxPVLS-Measure.json)

[https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Measure/TxPVLS-Measure.json](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Measure/TxPVLS-Measure.json)

```
{
    "resourceType": "Measure",
    "id": "TxPVLS",
    "description": "Tx-PVLS indicator FHIR Measure Resource",
    "identifier": [
        {
            "use": "official",
            "value": "TxPVLS"
        }
    ],
    "version": "0.0.1",
    "title": "Tx_PVLS indicator FHIR Measure Resource",
    "status": "draft",
    "library": ["Library/TxPVLS"],
    "experimental": true,
    "scoring": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/measure-scoring",
            "code": "proportion",
            "display": "Proportion"
          }
        ]
      },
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
```

# Accessing the resource

The resource has been published in the Shared Health Records instance of the PLIR project (FHIR data store). To access the resource, send the following http GET request

```
    REQUEST
    GET http://45.33.84.72:8095/fhir/Library/TxPVLS

    HTTP HEADERS
    Accept-Charset: utf-8

    Accept: application/fhir+xml;q=1.0, application/fhir+json;q=1.0, application/xml+fhir;q=0.9, application/json+fhir;
```
# [Library resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json)

[https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json)

This resource will be used in conjunction with a Library resource which will contain the Clinical Quality Language (CQL) definition.



```
{
    "resourceType": "Library",
    "id": "TxPVLS",
    "meta": {
        "profile": [
            "http://hl7.org/fhir/us/cqfmeasures/StructureDefinition/library-cqfm"
        ]
    },
    "url": "http://hl7.org/fhir/us/cqfmeasures/Library/TxPVLS",
    "identifier": [
        {
            "use": "official",
            "system": "http://example.org/fhir/cqi/ecqm/Library/Identifier",
            "value": "TxPVLS"
        }
    ],
    "version": "0.0.1",
    "name": "TxPVLS",
    "title": "Tx-PVLS indicator Library Resource",
    "status": "active",
    "experimental": true,
    "type": {
        "coding": [
            {
                "system": "http://terminology.hl7.org/CodeSystem/library-type",
                "code": "logic-library"
            }
        ]
    },
    "date": "2021-02-19",
    "description": "This library is used in the FHIR Quality Measure for the Tx_PVLS Indicator",
    "parameter": [
        {
            "name": "Measurement Period",
            "use": "in",
            "min": 0,
            "max": "1",
            "type": "Period"
        },
        {
            "name": "Initial-Population",
            "use": "out",
            "min": 0,
            "max": "1",
            "type": "Any"
        },
        {
            "name": "Denominator",
            "use": "out",
            "min": 0,
            "max": "1",
            "type": "Any"
        },
        {
            "name": "Numerator",
            "use": "out",
            "min": 0,
            "max": "1",
            "type": "Any"
        }
    ],
    "dataRequirement": [
        {
            "type": "Condition",
            "profile": [
                "http://hl7.org/fhir/StructureDefinition/Condition"
            ],
            "codeFilter": [
                {
                    "path": "code",
                    "code": [
                        {
                            "system": "http://snomed.info/sct",
                            "version": "http://snomed.info/sct/731000124108/version/201709",
                            "code": "315124004",
                            "display": "Human immunodeficiency virus viral load (procedure)"
                        }
                    ]
                }
            ]
        }
    ],
    "content": [
        {
            "contentType": "text/cql",
            "data": "bGlicmFyeSBUeFBWTFMgdmVyc2lvbiAnMC4wLjEnCgp1c2luZyBGSElSIHZlcnNpb24gJzQuMC4xJwoKaW5jbHVkZSBGSElSSGVscGVycyB2ZXJzaW9uICc0LjAuMScgY2FsbGVkIEZISVJIZWxwZXJzCgpjb2Rlc3lzdGVtICJTTk9NRURDVDoyMDE3LTA5IjogJ2h0dHA6Ly9zbm9tZWQuaW5mby9zY3QnIHZlcnNpb24gJ2h0dHA6Ly9zbm9tZWQuaW5mby9zY3QvNzMxMDAwMTI0MTA4L3ZlcnNpb24vMjAxNzA5JwoKY29kZSAiSHVtYW4gaW1tdW5vZGVmaWNpZW5jeSB2aXJ1cyB2aXJhbCBsb2FkIChwcm9jZWR1cmUpIjogJzMxNTEyNDAwNCcgZnJvbSAiU05PTUVEQ1Q6MjAxNy0wOSIgZGlzcGxheSAnSHVtYW4gaW1tdW5vZGVmaWNpZW5jeSB2aXJ1cyB2aXJhbCBsb2FkIChwcm9jZWR1cmUpJwoKcGFyYW1ldGVyIE1lYXN1cmVtZW50UGVyaW9kIEludGVydmFsPERhdGVUaW1lPgogICAgZGVmYXVsdCBJbnRlcnZhbFtAMjAyMC0wMS0wMVQwMDowMDowMC4wLCBAMjAyMC0xMi0zMVQwMDowMDowMC4wKQoKLyoKICAgIEFzc3VtaW5nOiAxICAtIEFsbCBwYXRpZW50cyBhcmUgYWN0aXZlIG9uIGNhcmUuCiovCgpjb250ZXh0IFBhdGllbnQKCmRlZmluZSAiSW5pdGlhbCBQb3B1bGF0aW9uIjoKICAgIFtPYnNlcnZhdGlvbjogIkh1bWFuIGltbXVub2RlZmljaWVuY3kgdmlydXMgdmlyYWwgbG9hZCAocHJvY2VkdXJlKSJdIFZMCiAgICAgICAgd2hlcmUgRkhJUkhlbHBlcnMuVG9EYXRlVGltZShWTC4iaXNzdWVkIikgZHVyaW5nIE1lYXN1cmVtZW50UGVyaW9kCiAgICAgICAgICAgIGFuZCBWTC4idmFsdWUiIGlzIG5vdCBudWxsCgpkZWZpbmUgU3VwcHJlc3NlZFZpcmFsTG9hZFJlc3VsdHM6CiAgICAiSW5pdGlhbCBQb3B1bGF0aW9uIiBWTAogICAgICAgIHdoZXJlIFZMLiJ2YWx1ZSIgPCAxMDAwCgpkZWZpbmUgTnVtZXJhdG9yOgogICAgIlN1cHByZXNzZWRWaXJhbExvYWRSZXN1bHRzIgoKZGVmaW5lIERlbm9taW5hdG9yOgogICAgIkluaXRpYWwgUG9wdWxhdGlvbiIKCg=="
        }
    ]
}

```
