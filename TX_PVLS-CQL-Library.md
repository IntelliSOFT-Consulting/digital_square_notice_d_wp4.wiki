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
docker build --pull --rm -f "Dockerfile" -t cqf-ruler:latest "."
docker run -d -p 8080:8080 cqf-ruler:latest
```


## CQL Source Code

[https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/CQL/TxPVLS.cql](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/CQL/TxPVLS.cql)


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

NOTE: To make use of this script, one is required to encode to Base64 the contents of the source file (.cql file) and add it to the [Library Resource](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json) as demonstrated [here](https://github.com/IntelliSOFT-Consulting/digital_square_notice_d_wp4/blob/master/resources/Library/TxPVLS-Library.json) 


## Loading Resources

To evalute and obtain a measure report from a FHIR HAPI Server. You are required to load the resources to the server.

We can make HTTP PUT requests to upload


## Quality Measure Processing

Run the measure using the request format outlined below. For example the following is a request to calculate the measure between 2018-01-01  and 2018-12-31

```
{BASE_URL}/Measure/TxPVLS/$evaluate-measure?periodStart=2018-01-01&periodEnd=2018-12-31
```

