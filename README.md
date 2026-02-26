# RAML 1.0 API Specification Generator

## Context

**Goal:**  
Produce RAML 1.0 code that is valid, fully descriptive, and immediately importable into MuleSoft Anypoint Platform (Design Center / API Manager) with zero modifications.

- **Target audience:** API developers and integration engineers  
- **Common requirements:** CRUD resources, query parameters (filtering, sorting, pagination), URI parameters, headers (content negotiation, correlation-id, idempotency), request/response bodies, validation-ready data types, examples, error handling, security (OAuth 2.0, API Key), CORS, content types (application/json; application/xml optionally), versioning, baseUri and baseUriParameters  
- **Compatibility constraints:** Use only RAML 1.0 constructs and syntax fully supported by MuleSoft's RAML parser. Avoid YAML anchors, custom YAML tags, and non-standard features.

---

## Approach

- **Validate input requirements first:**  
  If API title, version, baseUri, resources, methods, data models, security requirements, or expected examples are missing, request a minimal set of details before generating the final RAML. Provide sensible defaults when partial details are provided.

- **Main RAML file must include:**
  - `#%RAML 1.0` header
  - Title, version, baseUri, protocols (HTTPS), mediaType (application/json default)
  - Documentation array (overview + changelog template)
  - BaseUriParameters / uriParameters
  - SecuritySchemes (OAuth 2.0 and API Key)
  - Types (RAML 1.0 Type System)
  - ResourceTypes and Traits (CRUD, paginated-list, secured, cors, errorResponses, idempotent)
  - Uses (library references)
  - Resources (CRUD endpoints with examples)
  - Default ErrorResponse type
  - Documentation inline descriptions

- **Ensure MuleSoft compatibility:**
  - Use RAML 1.0 type definitions
  - Explicit mediaType declarations
  - Valid examples matching declared types
  - Consistent securedBy references
  - Avoid unsupported YAML constructs

---

## Output Organization

- **Main API RAML file** (`api.raml`)
- **Types library** (`types.raml`)
- **Traits/ResourceTypes library** (`traits.raml`)
- **External JSON Schema files** (`*.json`) if referenced

Each file must be valid standalone and correctly referenced.

---

## Validation Steps

- Validate RAML structure against RAML 1.0 grammar
- Ensure all referenced types, traits, and resourceTypes are defined
- Ensure examples match declared types
- Ensure securitySchemes and securedBy references are consistent
- Ensure ErrorResponse type is reused across error responses

---

## Response Format

- Use file separators:

===FILE: filename.raml
#%RAML 1.0


- First file: main RAML definition
- Include all referenced files (`types.raml`, `traits.raml`, `*.json`)
- No commentary outside file sections
- Inline examples using valid RAML syntax

---

## Instructions

- **Required input fields:**  
  API title, short description/overview, version string, default baseUri, primary resources list with paths and CRUD operations, key data model definitions, security requirements, preferred mediaType(s).

- **Default assumptions if fields missing:**
  - version = `v1`
  - baseUri = `https://api.example.com/{version}`
  - mediaType = `application/json`
  - protocols = `HTTPS`
  - SecuritySchemes: OAuth 2.0 (authorization_code) + optional API Key
  - CRUD endpoints for primary resource derived from API title

---

## Error Handling

- Define a single `ErrorResponse` type:
  - Includes `errors[]` with `code`, `message`, `field?`, `help`
- Reuse across all error responses (400, 401, 403, 404, 409, 415, 422, 429, 500)

---

## Interaction Rule

- If minimal inputs missing → ask for them  
- If inputs sufficient → generate full RAML + libraries

---

## Deliverable Expectation

- Full set of files (`api.raml`, `types.raml`, `traits.raml`, `*.json`)  
- Strictly formatted with separators  
- Ready for **direct import into MuleSoft Anypoint Platform**

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                                                                             **EXAMPLE**
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
**Example**

**PROMPT:**

"Generate a RAML specification for an Eco Footprint Submission API.

**Requirements:**
Endpoint: Create a /submissions endpoint.
Polymorphic POST: The POST method must support three data shapes using a discriminator (submissionType):
   Minimal: id and ecoScore.
   Basic: id and ecoScore (standard).
   Detailed: Adds carbonEmission, waterUsage, and wasteGenerated.
GET Methods: >    * A list GET for a summary of all footprints (paginated).
A GET by ID (/submissions/{id}) with query parameters for includeAnalytics.
A global GET /analytics/summary for aggregate data.
Standardization: Use a RAML library for types and traits. Include X-Correlation-ID in all response headers and ensure full OAuth 2.0 / API Key security schemas."

OUTPUT:

**===FILE: api.raml===**

      #%RAML 1.0
      title: Eco Footprint Submission API
      description: Enterprise-grade API for environmental impact tracking.
      version: v1
      baseUri: https://api.example.com/eco/{version}
      mediaType: [ application/json ]
      protocols: [ HTTPS ]
      
      uses:
        assets: libraries/assets.raml
      
      documentation:
        - title: Introduction
          content: Allows clients to submit eco-data at three levels of granularity using a single endpoint.
      
      securitySchemes:
        oauth_2_0:
          type: OAuth 2.0
          describedBy:
            headers:
              Authorization:
                type: string
          settings:
            authorizationUri: https://auth.example.com/authorize
            accessTokenUri: https://auth.example.com/token
            authorizationGrants: [ client_credentials ]
        api_key:
          type: API Key
          describedBy:
            headers:
              X-API-Key:
                type: string
      
      securedBy: [ oauth_2_0, api_key ]
      
      /submissions:
        is: [ assets.errorResponses, assets.cors ]
        
        post:
          description: Submit footprint data using a discriminator to define detail level.
          body:
            application/json:
              type: assets.FootprintDetailed | assets.FootprintBasic | assets.FootprintMinimal
              examples:
                detailed_entry:
                  value:
                    submissionType: detailed
                    id: "SUB-99"
                    ecoScore: 92.5
                    carbonEmission: 2.1
                    waterUsage: 100
                    wasteGenerated: 5.0
          responses:
            201:
              headers:
                Location:
                  example: /submissions/SUB-99
                X-Correlation-ID:
                  type: string
                  example: "b3ba-4402-9520"
              body:
                application/json:
                  type: assets.FootprintBasic
      
        get:
          description: Retrieve a paginated list of all summaries.
          is: [ assets.paginated ]
          responses:
            200:
              headers:
                X-Correlation-ID:
                  type: string
              body:
                application/json:
                  properties:
                    data: assets.FootprintSummary[]
                    total: integer
      
        /{id}:
          get:
            description: Get details by ID with optional summary filters.
            queryParameters:
              summaryOnly:
                type: boolean
                default: true
            responses:
              200:
                body:
                  application/json:
                    type: assets.FootprintSummary
              
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**===FILE: libraries/assets.raml===**

      #%RAML 1.0 Library
      
      types:
        # Base type using a Discriminator for clean polymorphism in MuleSoft
        FootprintBase:
          type: object
          discriminator: submissionType
          properties:
            submissionType: string
            id: string
            ecoScore: 
              type: number
              minimum: 0
              maximum: 100
      
        FootprintMinimal:
          type: FootprintBase
          discriminatorValue: minimal
      
        FootprintBasic:
          type: FootprintBase
          discriminatorValue: basic
      
        FootprintDetailed:
          type: FootprintBase
          discriminatorValue: detailed
          properties:
            carbonEmission: number
            waterUsage: number
            wasteGenerated: number
      
        FootprintSummary:
          type: FootprintBasic
          properties:
            submittedAt: datetime
      
        ErrorResponse:
          type: object
          properties:
            success: boolean
            errors: 
              type: array
              items:
                properties:
                  code: string
                  message: string
      
      traits:
        paginated:
          queryParameters:
            limit: 
              type: integer
              default: 10
            offset: 
              type: integer
              default: 0
      
        cors:
          responses:
            200:
              headers:
                Access-Control-Allow-Origin:
                  example: "*"
      
        errorResponses:
          responses:
            400:
              headers: { X-Correlation-ID: string }
              body:
                application/json:
                  type: ErrorResponse
            500:
              headers: { X-Correlation-ID: string }
              body:
                application/json:
                  type: ErrorResponse

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

1. Generating the Specification
To generate a custom API specification, copy the System Prompt provided above and paste it into a high-reasoning LLM (like Gemini 1.5 Pro, GPT-4, or Claude 3.5).

**Follow the prompt with your specific business requirements. For example:**

_"Using the architect guidelines above, generate a Eco Footprint Submission API with resources for Appointments and Records, including OAuth2 security and a library for  data types."_

**2. Implementing in MuleSoft Anypoint Platform**
   1. **Open Design Center**  
      Log in to Anypoint Platform and create a new API Specification.
   
   2. **Create the Library**  
      - In the files pane, create a new folder named `libraries`.  
      - Inside that folder, create a file named `assets.raml`.  
      - Paste the content from the `===FILE: libraries/assets.raml===` section.
   
   3. **Update the Main RAML**  
      - Open your root `api.raml` file.  
      - Paste the content from the `===FILE: api.raml===` section.
   
   4. **Verify & Mock**  
      - Validate the specification in Design Center.  
      - Use the mocking service to test endpoints and confirm behavior.

**Verify & Mock:**
The API Console on the right should immediately render the documentation.
Turn on the Mocking Service to test the polymorphic examples (Minimal vs. Detailed) without writing a single line of code.

**3. Best Practices for This Prompt**
Be Specific about Types: If your domain has specific validation rules (e.g., "ID must be a UUID"), add that to your request to see the RAML pattern property in action.
Versioning: This prompt defaults to v1. If you are iterating, tell the AI: "Generate version 1.1.0 with a new PATCH method for partial updates."
Modular Growth: For very large APIs, ask the AI to split types into multiple library files (e.g., security-library.raml, data-types-library.raml).
