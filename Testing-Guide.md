# Testing Guide



## Test Coverage

This guide is intended to be assist you carry out the following test cases. 
- Running the Measure to obtain a measure report.

## Running the Measure

Run the measure using the request URL and params outlined below to obtain a Measure Report. For example the following is a request to calculate the measure between 2018-01-01  and 2018-12-31

- params
    1. periodStart - A valid date signifying the beginning of the measurement period. 
    2. periodEnd - A valid date signifying the end of the measurement period. 

A simple GET request should yield the Measure Report

```
http://http://45.79.249.220:8888/cqf-ruler-r4/fhir/Measure/TxPVLS/$evaluate-measure?periodStart=2018-01-01&periodEnd=2018-12-31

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