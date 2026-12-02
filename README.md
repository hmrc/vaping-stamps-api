
# vaping-stamps-api

## Project Title

Vaping Stamps API Microservices

## Project Description

The UK Government announced the introduction of a new excise duty on vaping products to be introduced from 1st October 2026.

The Vaping Duty Stamps API will complement HMRC's traditional tax compliance efforts to ensure that only approved businesses sell vaping products and that the necessary duty is paid. It will also help tackle the illicit trade that occurs in this business sector and can damage legitimate businesses.

The APIs will provide a facility for authorised stamp suppliers to only sell vaping duty stamps to operators that are approved by HMRC. Using this secure and standardised API, the stamp suppliers can access the following information about the stamps purchasing operator:
- their current approval status
- associated business data of any approved operators

The above information helps authorised stamp suppliers to make an informed decision prior to the issuance of the vaping duty stamps to the operator. HMRC can also access the above information to track compliance.

## Requirements
```
Developed using Scala 3 with the Play Framework and suitable to run on JRE 21 or later.
```

## API documentation

### The Developer Hub only shows this API to subscribed applications. To preview the OpenAPI spec locally:
```
sm2 --start VAPING_STAMPS_API_ALL ASSETS_FRONTEND_2 API_DEFINITION API_DOCUMENTATION_FRONTEND

```
- Navigate to the preview page at http://localhost:9680/api-documentation/docs/openapi/preview
- Enter the full URL path of the OpenAPI specification file with the appropriate port and version:

  ```
     http://localhost:7011/api/conf/1.0/application.yaml
  ```
## Running the service

### To run the whole stack under Service Manager
```
sm2 --start VAPING_STAMPS_API_ALL
```

### To control the service locally from the console
```
sbt run
```

To stop the service running:
```
sm2 --stop VAPING_STAMPS_API
```

## Endpoints

---

| *Endpoint*                          | *Method* | *Description*                                                                              |
|-------------------------------------|----------------------|--------------------------------------------------------------------------------------------|
| [/status]| POST | Returns the operator's approval status (`/misc/vaping/stamps/status` on the API Platform) |

## Example 

### Get a local bearer token

```
curl -i -X POST http://localhost:8585/application/session/login \
-H "Content-Type: application/json" \
-d'{"clientId":"local-client", "authProvider":"StandardApplication","applicationId":"local-app","applicationName":"VapingStamps", "enrolments":[],"ttl":5000}'
```

The token is in the Authorization response header.

### Request

```
curl -i -X POST http://localhost:7011/status \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-H "Accept: application/vnd.hmrc.1.0+json" \
-d'{"stampsReferenceNumber":"GBVC0000200DS","vdsEmail":"test@example.com"}'
```
### Response (`200 OK`)

```
json
{
  "approvalStatus": "APPROVED",
  "businessName":"Test Company",
  "addressLine1":"ABC Street",
  "addressLine2":"AB Town",
  "postCode":"ZZ1 1ZZ",
  "contactName":"Firstname Surname",
  "telephoneNumber":"+44 20 7123 4567",
  "stampsThreshold":500000
}
```

More stub scenarios in https://github.com/hmrc/vaping-stamps-api-stub

## Build

### This will verify formatting and fail if anything is unformatted

```
sbt scalafmtCheckAll scalafmtSbtCheck
```
### This will reformat all Scala source files

```
sbt scalafmtAll scalafmtSbt
```

## Testing

### Unit tests
```
sbt test
```
### Integration tests
```
sbt it/test
```
### Aggregated coverage report
```
sbt clean coverage test it/test coverageReport
```

### License

This code is open source software licensed under the [Apache 2.0 License]("http://www.apache.org/licenses/LICENSE-2.0.html").
