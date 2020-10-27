The Stanlab Requisition API is a service interface specification for requisition of laboratory tests, i.e. ordering analyses, on samples. The API is implemented and hosted in the laboratory's existing infrastructure and acts as an external interface for the internal laboratory system.

The Stanlab Requisition API is not publicly available - all requests are generated internally from the Stanlab API. For more information on how to build third party applications or integrations, please refer to the general Stanlab API.


## Generel requirements and prerequisites
* REST service supporting JSON as primary data format
* HTTPS only
* Public endpoint or Stanlab backend service (domain) whitelisted
* Adhere to the general principles and standards of REST API implementations


## Security and User Identification
The Stanlab Requisition API must be secured with bearer authorization with Stanlab STS as authority. Bearer tokens are the predominant type of access token used with OAuth 2.0 and OpenID Connect.

A Bearer Token is an opaque string, not intended to have any meaning to clients using it. Some servers will issue tokens that are a short string of hexadecimal characters, while others may use structured tokens such as JSON Web Tokens.

All tokens issued and signed by Stanlab STS will have the following claims:

| Type    | Description                                                                           | Example value                        |
| ------- | ------------------------------------------------------------------------------------- | ------------------------------------ |
| `sub`   | Unique user identifier (GUID)                                                         | 2a4a6f75-bc15-4845-b85d-78312cb4dc24 |
| `name`  | The user's full name                                                                  | Torben Wandall                       |
| `email` | The user's email address                                                              | towan@mst.dk                         |
| `vat`   | Company, i.e. country code and country specific company ID (CVR for Danish companies) | DK25798376                           |

Hint: https://www.jwt.io for debugging JWT tokens.


## API Authorization
Setting up authorization in a Stanlab Requisition API compatible service requires a valid audience and issuer. The audience is issued by Danmarks Miljøportal per request and will have the following format: `requisition-api:endpoint` where endpoint is the endpoint identifier issued by Danmarks Miljøportal, e.g. `laboratory`.

The issuer is `https://stanlab-api.test.miljoeportal.dk` or `https://stanlab-api.miljoeportal.dk` for the TEST and PROD environment respectively. More information on the security requirements can be found in the OpenID Connect discovery document that is available on `/.well-known/openid-configuration` relative to the issuer address. Most modern programming languages/frameworks support automatic discovery using the issuer address (authority) and will automatically set up the validation such as signing validation.

There are no required scopes as all requests to the service is authorized and managed by the Stanlab API.


## Scope and Implementation Guidelines
The Stanlab Requisition API compatible service must use the `vat` claim for command authorization and query result limitation. That is, the API must determine the boundaries for commands and queries based on the requesting user's organization. For example, the API must only return a list of available contracts and billing accounts in the scope of the user's organization context.


## OpenAPI Docs
The Stanlab Requistion API is documented using the OpenAPI Specification. OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs.

The documented API methods must be implemented and secured using the Stanlab STS as token authority.

The OpenAPI specification is available here: https://stanlab-api.test.miljoeportal.dk/openapi/stanlab-requisition-api.html. Please refer to the sample projects for guides on how to generate server stubs in your preferred programming language and framework.


## Versioning
The Stanlab Requisition API is versioned in the OpenAPI specification. We recommend that third party implementations are versioned using URL Versioning by defining the version relative to the base url, i.e. `https://stanlab-requisition-api.thirdparty.com/v1` for version `v1`. Please note that this is not a requirement.

The latest version of the API is `v1`.


## Class Diagrams

### Stanlab Requisition API Requests
![requisition-api-requests](https://user-images.githubusercontent.com/47592127/92442276-de567400-f1af-11ea-8ca9-49ac7a926481.png)

### Stanlab Requisition API Responses
![requisition-api-responses](https://user-images.githubusercontent.com/47592127/92442277-de567400-f1af-11ea-9cc6-37176440ed26.png)


## Register your integration
Before your integration can be launched in production, you are obligated to setup a technical review of your application and complete the Stanlab third-party integration tests. For more information, please contact Danmarks Miljøportal support at support@miljoeportal.dk.


### Non-functional Requirements
1. The API endpoint must be publicly available or accessible from the Stanlab API server farm

2. The service must reject any request on protocols other than HTTPS.

3. The cryptographic protocol must be TLS 1.2 or higher

4. The SSL certificate must be valid and issued by a trusted certificate authority (CA).

5. The service must return a HTTP status code 401 for unauthorized requests, i.e.
    - Missing or incorrectly formed token
    - Invalid signature
    - Invalid token issuer
    - Expired tokens

6. The service must return a HTTP status code 403 for forbidden requests, i.e.
    - User trying to submit a requisition with a contract or billing account from another organization
    - User trying to cancel a requisition requested by another organization

7. The general response time for any request should be less than 5 seconds excluding potential warm-up time.