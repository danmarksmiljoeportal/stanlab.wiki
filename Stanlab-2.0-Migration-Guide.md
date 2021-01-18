This document highlights the changes from Stanlab 2.0 to Stanlab 2.x.

The Stanlab API is documented using the OpenAPI Specification. OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs.

The OpenAPI specification is available here: https://stanlab-api.test.miljoeportal.dk/openapi. Please refer to the sample projects for guides on how to generate a client library implementation (SDK) in your preferred programming language and framework.

# Getting started
Generate a new OpenAPI client or update your existing client, e.g. by using a OpenAPI client generator as described here: https://github.com/danmarksmiljoeportal/stanlab/wiki/Getting-Started.


# Changes
The following sections outline the interface changes when migrating from Stanlab 2.0.

## SubmitSample

Documentation link: https://stanlab-api.test.miljoeportal.dk/openapi/#operation/SubmitSample


| Stanlab 2.0 property     | Stanlab 2.x property      | Description                                                                                                                            |
| ------------------------ | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| ``measurement.executor`` | ``measurement.performer`` | The performer is changed from VAT number to the name of the company or person in text, e.g. ``Miljøstyrelsen`` or ``Laboratorium A/S`` |
| ``observation.executor`` | ``observation.performer`` | The performer is changed from VAT number to the name of the company or person in text, e.g. ``Miljøstyrelsen`` or ``Laboratorium A/S`` |
| ``applicant``            |                           | The property is moved to the ``SubmitLaboratoryTest`` request                                                                          |
| ``matrix``               | ``matrix``                | The matrix stancode is changed from ``1129`` to ``1183``                                                                               |

|             | Endpoint                                                             |
| ----------- | -------------------------------------------------------------------- |
| Stanlab 2.0 | ``POST`` https://stanlab.test.miljoeportal.dk/{endpoint}/samples     |
| Stanlab 2.x | ``POST`` https://stanlab-api.test.miljoeportal.dk/samples/{endpoint} |

### Example payload

```json
{
  "sampleId": null,
  "observationFacilityId": "70265",
  "location": "Internal water tap #4",
  "purpose": 1,
  "type": 0,
  "matrix": 1,
  "label": "Sample no. 2 of 8",
  "sampling": {
    "sampler": {
      "company": "DK25798376",
      "person": "Torben Wandall"
    },
    "method": 0,
    "equipment": 0,
    "remarks": "The conditions were good and the water temperature was 20°C",
    "samplingStarted": "2020-07-09T07:00:00+02:00",
    "samplingEnded": "2020-07-10T07:00:00+02:00"
  },
  "measurements": [
    {
      "parameter": 13,
      "unit": 3,
      "method": 0,
      "accredited": true,
      "time": "2020-07-09T07:00:00+02:00",
      "attribute": null,
      "value": 7.8,
      "performer": "Miljøstyrelsen"
    }
  ],
  "observations": [
    {
      "parameter": 1894,
      "stancodeList": 1125,
      "stancode": 4,
      "performer": "Miljøstyrelsen"
    }
  ]
}
```


## SubmitLaboratoryTest

Documentation link: https://stanlab-api.test.miljoeportal.dk/openapi/#operation/SubmitLaboratoryTest

| Stanlab 2.0 property    | Stanlab 2.x property             | Description                                                                                                                                                                                                                                                      |
| ----------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                         | ``analysis.time``                | Time when the analysis was started                                                                                                                                                                                                                               |
| ``analysis.laboratory`` | ``analysis.laboratory``          | The performer is changed from VAT number to the name of the laboratory including accreditation number etc., e.g.  ``Laboratorium A/S - DANAK 999``                                                                                                               |
|                         | ``analysis.quantificationLimit`` | Lower limit of quantification (QoD) in the specified reporting unit. The quantification limit is the limit at which the difference between two distinct values can be reasonably discerned and the analytical method cannot operate with an acceptable precision |

|             | Endpoint                                                                              |
| ----------- | ------------------------------------------------------------------------------------- |
| Stanlab 2.0 | ``POST`` https://stanlab.test.miljoeportal.dk/{endpoint}/analyses                     |
| Stanlab 2.x | ``POST`` https://stanlab-api.test.miljoeportal.dk/samples/{endpoint}/{sampleId}/tests |


### Example payload
```json
{
  "reference": "2020-248129",
  "applicant": {
    "company": "DK25798376",
    "person": "Torben Wandall"
  },
  "laboratory": {
    "company": "DK25798376",
    "person": "Torben Wandall"
  },
  "registered": "2020-07-10T16:25:00+02:00",
  "finished": "2020-07-17T13:00:00+02:00",
  "storageTemperature": 0,
  "remarks": "The detection limit was increased due to interference",
  "analyses": [
    {
      "parameter": 176,
      "fraction": 1,
      "unit": 1,
      "method": 0,
      "attribute": null,
      "value": 12.4,
      "laboratory": "Miljøstyrelsens Laboratorium - DANAK 556",
      "time": "2020-07-11T11:10:00+02:00",
      "accredited": true,
      "detectionLimit": 0.01,
      "quantificationLimit": 0.03,
      "relativeUncertainty": 0.1,
      "absoluteUncertainty": 1.24
    }
  ],
  "appendix": null
}
```


## DeleteSample

Documentation link: https://stanlab-api.test.miljoeportal.dk/openapi/#operation/DeleteSample

There are no changes to this method. Please note that Stanlab 2.x supports a new method for deleting the laboratory test only. This method is recommended if there are no changes to the sample submitted, including measurements and observations. The method documentation can be found here: https://stanlab-api.test.miljoeportal.dk/openapi/#operation/DeleteLaboratoryTest

|             | Endpoint                                                                          |
| ----------- | --------------------------------------------------------------------------------- |
| Stanlab 2.0 | ``DELETE`` https://stanlab.test.miljoeportal.dk/{endpoint}/samples/{sampleId}     |
| Stanlab 2.x | ``DELETE`` https://stanlab-api.test.miljoeportal.dk/samples/{endpoint}/{sampleId} |


## GetSample

Documentation link:
https://stanlab-api.test.miljoeportal.dk/openapi/#operation/GetSample

| Stanlab 2.0 property      | Stanlab 2.x property      | Description                                                                                                                                |
| ------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| ``measurement.executor``  | ``measurement.performer`` | The performer is changed from VAT number to the name of the company or person in text, e.g. ``Miljøstyrelsen`` or ``Laboratorium A/S``     |
| ``observation.executor``  | ``observation.performer`` | The performer is changed from VAT number to the name of the company or person in text, e.g. ``Miljøstyrelsen`` or ``Laboratorium A/S``     |
| ``observationFacilityId`` | ``observationFacility``   | The model is changed from only the ID to an object with both ID and a name describing the observation facility, e.g. ``Renseanlæg Tilløb`` |
|                           | ``link``                  | New. This property can contain a direct link to the sample in the user interface.                                                          |


|             | Endpoint                                                                       |
| ----------- | ------------------------------------------------------------------------------ |
| Stanlab 2.0 | ``GET`` https://stanlab.test.miljoeportal.dk/{endpoint}/samples/{sampleId}     |
| Stanlab 2.x | ``GET`` https://stanlab-api.test.miljoeportal.dk/samples/{endpoint}/{sampleId} |