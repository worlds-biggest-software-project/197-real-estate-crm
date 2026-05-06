# Standards & API Reference

> Project: Real Estate CRM · Generated: 2026-05-03

## Industry Standards & Specifications

### Real Estate Domain Standards

**RESO Web API (Core Specification 2.0.0)**
- Official URL: https://www.reso.org/reso-web-api/
- Spec: https://transport.reso.org/proposals/web-api-core.html
- The primary data exchange standard for MLS listing data, maintained by the Real Estate Standards Organization (RESO). Built on OData v4 and JSON. Replaces the legacy RETS protocol. Mandatory for any MLS integration; over 75% of MLS providers have adopted it as of 2026. Providers must use OAuth 2.0 Bearer tokens or Client Credentials (RCP-026). Supports read, Add/Edit, EntityEvent/Webhooks (push notifications on listing change), and Validation Expressions (machine-readable field rules). Data Dictionary 2.x is the baseline most MLSs certify against.

**RESO Data Dictionary (Version 2.x)**
- Official URL: https://www.reso.org/data-dictionary/
- Defines over 1,700 standard field names and 3,100 lookup values covering Property, Member (agents), Office (brokerages), and Media resources. Standardises terms such as `ListingId`, `ListPrice`, `LivingArea`, `StandardStatus`, and `PropertyType`, eliminating the need for per-MLS field mapping in integrations. Any CRM that links lead records to live listings must map to the Data Dictionary field set.

**IDX (Internet Data Exchange)**
- Reference: https://www.idxbroker.com/what-is-idx / https://en.wikipedia.org/wiki/Internet_Data_Exchange
- The NAR policy framework and associated technology that governs how MLS listing data may be displayed on agent and broker websites. An IDX feed is the delivery mechanism for MLS data to consumer-facing sites; RESO Web API has become the underlying technical standard for most IDX feeds, replacing legacy RETS-based delivery. CRMs that include an IDX website component must comply with IDX rules, including attribution and display requirements.

**RETS (Real Estate Transaction Standard)**
- Reference: https://www.nar.realtor/real-estate-transaction-standards-rets
- The predecessor to the RESO Web API. Some MLS providers still offer RETS alongside RESO Web API as of 2026, but RETS is in long-term decline. New integrations should target the RESO Web API rather than RETS.

**MISMO Reference Model (Version 3.6)**
- Official URL: https://www.mismo.org/standards-resources/residential-specifications/reference-model
- API specs: https://www.mismo.org/standards-resources/apis
- The Mortgage Industry Standards Maintenance Organization data model for US residential mortgage transactions. Relevant to a real estate CRM that tracks buyer financing status, integrates with lenders, or manages transaction milestones that include loan origination steps. MISMO 3.6 supports the Uniform Appraisal Dataset (UAD) and MISMO MI Activation API for closing coordination. MISMO APIs use JSON for lightweight mobile/API exchanges.

---

### Regulatory & Compliance Frameworks

**CAN-SPAM Act (15 U.S.C. § 7701)**
- Reference: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- Federal US law governing commercial email. Requires accurate sender identification, non-deceptive subject lines, a clear opt-out mechanism, and honouring opt-outs within 10 business days. Operates on an opt-out model — marketing emails may be sent without prior consent if rules are followed. Violations carry fines of up to $43,792 per email. Any CRM with email drip campaign functionality must implement compliant unsubscribe flows and sender identification.

**TCPA (Telephone Consumer Protection Act, 47 U.S.C. § 227)**
- Reference: https://www.fcc.gov/consumers/guides/stop-unwanted-robocalls-and-texts
- FCC-enforced law governing SMS marketing, robocalls, and auto-dialers. Requires prior express written consent before sending promotional texts. Violations carry fines of $500–$1,500 per message. The 2025 FCC one-to-one consent rule tightened requirements, requiring consent for each individual sender rather than per category. CRM drip campaign and bulk SMS features must enforce opt-in tracking and consent record storage.

**CCPA / CPRA (California Consumer Privacy Act / California Privacy Rights Act)**
- Reference: https://oag.ca.gov/privacy/ccpa
- California privacy law granting consumers rights to know what personal data is collected, to delete it, and to opt out of sale. Affects any CRM storing lead data for California residents. Requires a privacy policy, data inventory, and mechanisms for consumer rights requests. The CPRA (effective 2023) extended these rights and established the California Privacy Protection Agency.

**NAR Code of Ethics — Standard of Practice 3-10 / Article 12**
- Reference: https://www.nar.realtor/about-nar/governing-documents/the-code-of-ethics/2026-code-of-ethics-standards-of-practice
- National Association of Realtors professional standards affecting how lead data may be used, how listing data must be presented accurately, and disclosure obligations. Any CRM targeting NAR members should surface attribution, disclosure, and accuracy checks that align with Article 12 (truthful advertising) requirements.

---

### W3C & IETF Internet Standards

**RFC 6749 — OAuth 2.0 Authorization Framework**
- Official URL: https://datatracker.ietf.org/doc/html/rfc6749
- The foundational authorisation protocol for API access. The RESO Web API mandates OAuth 2.0 (RCP-026). All modern real estate CRM APIs (Follow Up Boss, Lofty, Wise Agent) use OAuth 2.0 for third-party integrations. Authorization Code + PKCE (RFC 7636) is the recommended flow for web and mobile clients per OAuth 2.1 draft.

**RFC 7636 — PKCE (Proof Key for Code Exchange)**
- Official URL: https://datatracker.ietf.org/doc/html/rfc7636
- Extension to Authorization Code flow that prevents authorisation-code interception. Required by OAuth 2.1 for public clients (browser and mobile apps). Should be implemented in any CRM's mobile app or web-based OAuth redirect flow.

**OpenID Connect Core 1.0**
- Official URL: https://openid.net/specs/openid-connect-core-1_0.html
- Identity layer on top of OAuth 2.0 for user authentication and single sign-on. Introduces the ID Token (JWT) carrying user identity claims. Relevant for CRM multi-tenancy, brokerage SSO, and integrations with enterprise identity providers (Okta, Azure AD).

**RFC 7231 — HTTP/1.1 Semantics and Content**
- Official URL: https://datatracker.ietf.org/doc/html/rfc7231
- Defines HTTP methods (GET, POST, PUT, DELETE, PATCH), status codes, and content negotiation. Foundation for all REST API design. Any CRM REST API must conform to RFC 7231 semantics for correct client interoperability.

**RFC 8259 — JSON Data Format**
- Official URL: https://datatracker.ietf.org/doc/html/rfc8259
- The canonical specification for JSON. All modern real estate CRM APIs return JSON responses; RESO Web API uses JSON as its primary media type.

---

### Data Model & API Specification Standards

**OpenAPI Specification v3.2.0**
- Official URL: https://spec.openapis.org/oas/v3.2.0.html
- Language-agnostic standard for documenting REST APIs using JSON or YAML. Enables auto-generation of client SDKs, server stubs, and interactive documentation (Swagger UI / Redoc). A new real estate CRM should publish an OpenAPI 3.x spec for its public API to ease third-party integrations.

**JSON Schema (Draft 2020-12)**
- Official URL: https://json-schema.org/specification
- Standard for defining and validating the structure of JSON documents. Used by OpenAPI 3.x for request/response schema definitions. RESO Validation Expressions build on JSON Schema concepts. Useful for CRM data model validation (contact records, transaction objects, custom fields).

**OData v4.01**
- Official URL: https://docs.oasis-open.org/odata/odata/v4.01/
- OASIS open standard for RESTful data access, which RESO Web API is built upon. Provides standardised query syntax (`$filter`, `$select`, `$orderby`, `$top`, `$skip`) enabling uniform MLS data queries across providers. A real estate CRM consuming MLS data via RESO Web API must implement OData query construction.

---

### Security Standards

**OWASP Top 10 (2025 Edition)**
- Official URL: https://owasp.org/Top10/2025/
- Industry-standard awareness document covering the ten most critical web application security risks, including injection, broken authentication, insecure design, security misconfiguration, and SSRF. Foundational checklist for securing a CRM that stores sensitive lead PII and financial data.

**OWASP Application Security Verification Standard (ASVS) v5.0**
- Official URL: https://owasp.org/www-project-application-security-verification-standard/
- Structured security requirements framework for web applications. ASVS Level 2 is appropriate for a SaaS CRM handling PII, covering authentication, session management, access control, data protection, and cryptography requirements.

**OWASP API Security Top 10 (2023)**
- Official URL: https://owasp.org/www-project-api-security/
- API-specific security risks including Broken Object Level Authorisation (BOLA), excessive data exposure, and mass assignment — all directly relevant to a CRM's REST API that exposes contact and transaction records to third parties.

**NIST SP 800-63B — Digital Identity Guidelines (Authentication)**
- Official URL: https://pages.nist.gov/800-63-3/sp800-63b.html
- NIST guidelines for authenticator assurance levels. Relevant for CRM password policies, MFA requirements, and session management. Many enterprise brokerage clients will require NIST 800-63B alignment for procurement compliance.

---

### MCP Server Specifications

The Model Context Protocol (MCP) is relevant to an AI-native real estate CRM as an interface for connecting AI agents to CRM data sources.

**Model Context Protocol (MCP) — Anthropic**
- Official URL: https://modelcontextprotocol.io/
- Specification: https://spec.modelcontextprotocol.io/
- Open protocol for connecting AI assistants to external data sources and tools. A real estate CRM could expose MCP server endpoints to allow AI agents (Claude, GPT-4o, etc.) to query lead records, update pipeline stages, draft follow-up messages, and fetch MLS property data in response to natural language instructions. MCP uses JSON-RPC 2.0 transport and supports resources (data), tools (actions), and prompts (templates).

---

## Similar Products — Developer Documentation & APIs

### Follow Up Boss

- **Description:** Purpose-built real estate CRM focused on lead management and speed-to-lead automation; acquired by Zillow Group in 2022.
- **API Documentation:** https://docs.followupboss.com/reference/getting-started
- **SDKs/Libraries:** No official SDK; community Python and Node.js wrappers available via GitHub (https://github.com/FollowUpBoss/fub-api-examples)
- **Developer Guide:** https://docs.followupboss.com/docs/start-here-brand-new-integration
- **Standards:** REST/JSON; webhook events (`lead.created`, `lead.updated`, `appointment.created`, `note.created`, `task.created`)
- **Authentication:** HTTP Basic Auth with API key as username; `X-System` and `X-System-Key` headers required for partner integrations; OAuth 2.0 available for OAuth-based integrations
- **Rate Limiting:** Sliding 10-second window

---

### Lofty (formerly Chime)

- **Description:** AI-powered all-in-one real estate platform with IDX website, CRM, and agentic AI (Lofty AOS).
- **API Documentation:** https://api.lofty.com/
- **Developer Guide / Help Center:** https://help.lofty.com/hc/en-us/articles/4405826620571-Lofty-Open-API-and-Developer-Platform
- **SDKs/Libraries:** No official SDK published; integration via Make (Integromat) and Integrately
- **Standards:** REST/JSON; API version 1.0; base URL https://api.lofty.com/
- **Authentication:** OAuth 2.0 (preferred for multi-user integrations) or API Key (single-user)
- **Webhook Support:** No native webhooks; third-party automation platforms required for event-driven integrations

---

### Wise Agent

- **Description:** Affordable all-in-one real estate CRM with native transaction management and client portal.
- **API Documentation:** https://wiseagent.com/docs/api.asp
- **Standards:** REST/JSON with OAuth 2.0 Authorization Code flow
- **Authentication:** OAuth 2.0 with client_id, client_secret, and authorization code; access token required in request header for all subsequent calls; refresh token supported
- **Webhook Support:** Webhook events for contact and task updates
- **SDKs/Libraries:** None published; API access via standard HTTP clients

---

### HubSpot CRM

- **Description:** General-purpose CRM platform widely adopted for real estate, with the largest integration ecosystem (~500+ native apps) and date-versioned API releases.
- **API Documentation:** https://developers.hubspot.com/docs/api-reference/latest/overview (current: 2026-03)
- **Developer Portal:** https://developers.hubspot.com/
- **SDKs/Libraries:**
  - Node.js: https://github.com/HubSpot/hubspot-api-nodejs (official)
  - Python: https://github.com/HubSpot/hubspot-api-python (official)
  - PHP, Ruby, and Go: community maintained
- **Developer Guide:** https://developers.hubspot.com/docs/getting-started/overview
- **Standards:** REST/JSON with date-based API versioning (2026-03, replaces /crm/v3/); base URL https://api.hubapi.com/
- **Authentication:** OAuth 2.0 (Authorization Code flow for apps) or Private App access tokens; sandbox environments available

---

### Salesforce (Real Estate Configuration)

- **Description:** Enterprise CRM platform configurable for real estate via Sales Cloud, Service Cloud, Flow Builder, and AppExchange apps. Includes Einstein Analytics and Agentforce AI.
- **API Documentation:** https://developer.salesforce.com/docs/apis
- **REST API Guide:** https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/api_rest.pdf (v66.0, Spring '26)
- **SOAP API Guide:** https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/apex_api.pdf (v66.0, Spring '26)
- **SDKs/Libraries:** Official SDKs for Java, JavaScript (jsforce), Python (simple-salesforce), Go, Ruby; Apex for server-side logic
- **Developer Guide:** https://trailhead.salesforce.com/content/learn/modules/api_basics/api_basics_overview
- **Standards:** REST/JSON (primary for modern integrations); SOAP/XML (legacy); Bulk API 2.0 for high-volume async; Pub/Sub API (gRPC) for event streaming; Composite API for multi-object transactions
- **Authentication:** OAuth 2.0 with multiple flows (Authorization Code, JWT Bearer, Client Credentials); Named Credentials for outbound callouts

---

### kvCORE / BoldTrail (Inside Real Estate)

- **Description:** All-in-one real estate platform combining CRM, IDX website, lead generation, and brokerage back-office.
- **API Documentation:** Not publicly available; access requires partnership agreement with Inside Real Estate
- **Developer Portal:** Gated; request via https://i.insiderealestate.com/
- **SDKs/Libraries:** None published
- **Standards:** REST/JSON; token-based authentication
- **Authentication:** API key tokens generated in admin panel; maximum 3 active tokens per account; tokens expire after one year
- **Rate Limiting:** Conservative throttling; exponential backoff required for high-volume calls
- **Webhook Support:** Available via third-party platforms (API Nation, Zapier); native webhooks limited

---

### Real Geeks

- **Description:** IDX website + CRM bundle targeting small to mid-size teams; includes Geek AI chatbot and Estate IQ home valuation tool.
- **API Documentation:** https://www.realgeeks.com/demo/ (API access via partnership; documentation gated)
- **Integration Ecosystem:** 50+ MLS/IDX direct integrations; Zapier; Google Ads and Facebook Ads native
- **Standards:** REST/JSON
- **Authentication:** API key

---

### SimplyRETS (MLS Data API)

- **Description:** Third-party MLS data API that wraps RESO/IDX feeds into a clean, well-documented REST API — used by CRMs and real estate apps to avoid building direct MLS integrations.
- **API Documentation:** https://docs.simplyrets.com/
- **Standards:** REST/JSON; supports RESO Data Dictionary field names
- **Authentication:** HTTP Basic Auth with API key/secret
- **SDKs/Libraries:** JavaScript, Ruby, PHP client libraries available on GitHub
- **Relevance:** Useful abstraction layer for a new CRM to access MLS data without maintaining per-MLS RESO Web API credentials; SimplyRETS handles MLS credentialing and provides a unified API surface.

---

## Notes

1. **RESO Web API is the critical integration point.** Any real estate CRM that links lead profiles to live property listings must implement RESO Web API consumption with OData v4 query support and OAuth 2.0 Bearer token authentication. SimplyRETS or similar aggregators reduce the complexity of multi-MLS coverage.

2. **No fully open API ecosystem exists.** The two largest purpose-built platforms (Follow Up Boss / kvCORE) have limited, partially gated APIs. HubSpot and Salesforce have the most mature, fully public developer ecosystems but require domain-specific customisation. This is a structural opportunity for an open-source alternative with a well-documented public API from day one.

3. **TCPA 2025 one-to-one consent rule has materially raised compliance stakes.** Any CRM with SMS drip campaigns must now store per-sender express written consent records for each lead, not just per-category consent. This creates a compliance feature gap most existing tools have not fully addressed.

4. **MCP is an emerging integration surface.** As of 2026, no major real estate CRM publishes an MCP server. An AI-native CRM that exposes MCP endpoints could become a native tool-calling target for general AI assistants, enabling agents to query and update their pipeline through conversational AI without leaving their existing AI workflows.

5. **OpenAPI 3.x publication should be a day-one deliverable.** The absence of published OpenAPI specs from most real estate CRMs forces integrators to reverse-engineer endpoints. A new platform publishing a versioned OpenAPI spec from launch would be a meaningful developer experience differentiator.
