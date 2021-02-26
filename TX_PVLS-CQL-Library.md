# Objective

Demonstrate the capability to export data from HAPI FHIR for consumption by a tool capable of calculating the [TX_PVLS](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/wiki/Concepts) indicator on the basis of the data.

 
# Methodology


## Setup CQL Engine

In this case, we used the [CQF Ruler] which provides a set of plugins for the HAPI FHIR Server that provides an implementation of FHIR's Clinical Reasoning Module and serves as a knowledge artifact repository.


```
git clone git@github.com:DBCG/cqf-ruler.git
cd cqf-ruler
mvn package
mvn install
mvn -Djetty.http.port=8080 jetty:run -am --projects cqf-ruler-r4
```

You can optionally deploy it as a Docker container by running

```
docker pull contentgroup/cqf-ruler
docker run -p 8080:8080 contentgroup/cqf-ruler
```

## CQL Source Code

[TxPVLS.cql](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/CQL/TxPVLS.cql)


```
library TxPVLS version '0.0.1'

using FHIR version '4.0.1'

include FHIRHelpers version '4.0.1' called FHIRHelpers

codesystem "SNOMEDCT:2017-09": 'http://snomed.info/sct' version 'http://snomed.info/sct/731000124108/version/201709'

code "Human immunodeficiency virus viral load (procedure)": '315124004' from "SNOMEDCT:2017-09" display 'Human immunodeficiency virus viral load (procedure)'

parameter MeasurementPeriod Interval<DateTime>
    default Interval[@2020-01-01T00:00:00.0, @2020-12-31T00:00:00.0)

/*
Assuming: 1  - All patients are active on ART (treatment).
*/

context Patient

define "Initial Population":
    [Observation: "Human immunodeficiency virus viral load (procedure)"] VL
        where FHIRHelpers.ToDateTime(VL."issued") during MeasurementPeriod
            and VL."value" is not null

define SuppressedViralLoadResults:
    "Initial Population" VL
        where VL."value" < 1000

define Numerator:
    "SuppressedViralLoadResults"

define Denominator:
    "Initial Population"
```

NOTE: To make use of this script, one is required to encode to Base64 the contents of the source file (.cql file) and add its results to the [Library Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json) as demonstrated [here](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/95067bf9cfef3bc944ef47a0f7b965ae3ac82c90/resources/Library/TxPVLS-Library.json#L86) 


## Loading Resources

To evalute and obtain a measure report from a FHIR HAPI Server. You are required to load the two resources to the server.

We can make HTTP PUT requests to upload the two resources.

You can run the following commands from the root of the repo (Ensure you have CURL installed)

1. Upload Library Resource
    ```
        curl -X PUT http://localhost:8080/cqf-ruler-r4/fhir/Library/TxPVLS --header "Content-Type: application/json" -d @resources/Library/TxPVLS-Library.json
    ```

2. Upload Measure Resource
    ```
        curl -X PUT http://localhost:8080/cqf-ruler-r4/fhir/Measure/TxPVLS --header "Content-Type: application/json" -d @resources/Measure/TxPVLS-Measure.json
    ```


## Quality Measure Processing

Run the measure using the request format outlined below to obtain a Measure Report. For example the following is a request to calculate the measure between 2018-01-01  and 2018-12-31

A simple GET request should yield the Measure Report

```
http://localhost:8080/cqf-ruler-r4/fhir/Measure/TxPVLS/$evaluate-measure?periodStart=2018-01-01&periodEnd=2018-12-31

```


### Sample Measure Report

```
{
  "resourceType": "MeasureReport",
  "status": "complete",
  "type": "summary",
  "measure": "Measure/TxPVLS",
  "period": {
    "start": "2018-01-01T00:00:00+03:00",
    "end": "2018-12-31T00:00:00+03:00"
  },
  "group": [ {
    "id": "population",
    "population": [ {
      "code": {
        "coding": [ {
          "system": "http://terminology.hl7.org/CodeSystem/measure-population",
          "code": "initial-population",
          "display": "Initial Population"
        } ]
      },
      "count": 24
    }, {
      "code": {
        "coding": [ {
          "system": "http://terminology.hl7.org/CodeSystem/measure-population",
          "code": "numerator",
          "display": "Numerator"
        } ]
      },
      "count": 6
    }, {
      "code": {
        "coding": [ {
          "system": "http://terminology.hl7.org/CodeSystem/measure-population",
          "code": "denominator",
          "display": "Denominator"
        } ]
      },
      "count": 24
    } ],
    "measureScore": {
      "value": 0.25
    }
  } ],
    "evaluatedResource": [ {
        "reference": "86a6687f-1175-437c-a3a2-2cd94df3ac01"
    }, {
        "reference": "6bae628d-0f89-4ced-9348-d50ffc0056c7"
    }, {
        "reference": "c92cc3a0-a1e8-4279-b6e2-248ac920c492"
    }, {
        "reference": "Observation/15"
    }, {
        "reference": "Observation/16" }, 
        //.....more observations........ ]
}
```