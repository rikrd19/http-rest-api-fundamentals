# Learning Roadmap

## HTTP & REST API Fundamentals

**Program:** Professional Training & Practical Assessment
**Repository:** `http-rest-api-fundamentals`
**Status:** Initial Planning

---

## 1. Program Objective

Develop practical and theoretical competency in HTTP communication, REST API architecture, API consumption, testing, documentation, integration, troubleshooting, and security fundamentals.

The program follows a progressive, competency-based learning approach.

Each module must be completed through theoretical understanding, practical exercises, and assessment.

## 2. Program Structure

| Phase | Modules | Focus |
|---|---|---|
| Phase 1 | 01–02 | Web communication and HTTP fundamentals |
| Phase 2 | 03–04 | HTTP semantics, headers, and data formats |
| Phase 3 | 05–06 | REST architecture, design, and API integration |
| Phase 4 | 07 | cURL and command-line HTTP |
| Phase 5 | 08–09 | API testing and documentation |
| Phase 6 | 10–11 | API security, reliability, and performance |
| Phase 7 | 12 | Enterprise REST API Capstone |

## 3. Detailed Curriculum

### Module 01 — Web & Network Fundamentals

**Objective:** Understand the network and communication foundations required to work with HTTP.

Topics:

- Internet and web fundamentals.
- Client-server architecture.
- DNS resolution.
- IP addresses and ports.
- TCP and UDP fundamentals.
- TCP connection establishment.
- TLS fundamentals.
- HTTPS communication.
- Network troubleshooting fundamentals.

Practical activities:

- Inspect DNS resolution.
- Identify network endpoints.
- Inspect TCP connectivity.
- Understand HTTPS connections.
- Examine basic network communication.

Deliverables:

- Technical notes.
- Network troubleshooting exercises.
- Module assessment.

Completion criteria:

- Explain the client-server model.
- Describe the role of DNS, TCP, and TLS.
- Understand how a client establishes communication with a server.

Status: NOT STARTED

### Module 02 — HTTP Protocol Fundamentals

**Objective:** Understand HTTP as an application-layer communication protocol.

Topics:

- HTTP architecture.
- Request-response model.
- HTTP message structure.
- HTTP/1.1.
- HTTP/2.
- HTTP/3.
- Persistent connections.
- Multiplexing.
- HTTPS.
- HTTP communication lifecycle.

Practical activities:

- Inspect HTTP requests and responses.
- Compare protocol versions.
- Analyze HTTP communication.
- Inspect protocol negotiation where supported.

Deliverables:

- HTTP protocol notes.
- Request-response analysis.
- Protocol comparison exercises.

Completion criteria:

- Explain HTTP request and response structures.
- Understand the differences between HTTP versions.
- Interpret a basic HTTP exchange.

Status: NOT STARTED

### Module 03 — HTTP Methods & Status Codes

**Objective:** Understand HTTP method semantics and response status codes.

Topics:

- GET.
- POST.
- PUT.
- PATCH.
- DELETE.
- HEAD.
- OPTIONS.
- Safe methods.
- Idempotency.
- Status code classes.
- Common HTTP response codes.

Practical activities:

- Execute requests using different methods.
- Analyze successful responses.
- Investigate client and server errors.
- Compare PUT and PATCH behavior.
- Evaluate idempotency.

Deliverables:

- HTTP methods reference.
- Status code reference.
- Practical exercises.

Completion criteria:

- Select appropriate HTTP methods.
- Explain safe and idempotent methods.
- Interpret common HTTP status codes.

Status: NOT STARTED

### Module 04 — HTTP Headers, Cookies & JSON

**Objective:** Understand HTTP metadata and structured request and response content.

Topics:

- Request headers.
- Response headers.
- Content-Type.
- Accept.
- Authorization.
- User-Agent.
- Cache-Control.
- Cookies.
- Content negotiation.
- Request bodies.
- JSON objects and arrays.
- JSON serialization.
- JSON Schema fundamentals.

Practical activities:

- Inspect HTTP headers.
- Send custom headers.
- Work with JSON payloads.
- Analyze cookies.
- Validate JSON structures.

Deliverables:

- Header reference.
- JSON exercises.
- Request and response analysis.

Completion criteria:

- Explain common HTTP headers.
- Construct and interpret JSON payloads.
- Understand content negotiation and cookies.

Status: NOT STARTED

### Module 05 — REST Architecture & API Design

**Objective:** Understand REST architectural principles and professional API design conventions.

Topics:

- REST architectural constraints.
- Resources and representations.
- URI design.
- Endpoints.
- Statelessness.
- Resource identification.
- CRUD operations.
- API versioning.
- Pagination.
- Filtering and sorting.
- Idempotency in API design.
- Error response conventions.

Practical activities:

- Analyze REST API designs.
- Identify resources and endpoints.
- Design CRUD operations.
- Evaluate API naming conventions.
- Review API response structures.

Deliverables:

- REST architecture notes.
- API design exercises.
- Example API contract.

Completion criteria:

- Explain REST principles.
- Design consistent resource-oriented endpoints.
- Understand common API design conventions.

Status: NOT STARTED

### Module 06 — API Consumption & Integration

**Objective:** Learn to consume external APIs and understand integration workflows.

Topics:

- Public and private APIs.
- API endpoints.
- Path parameters.
- Query parameters.
- Request payloads.
- Response processing.
- Authentication headers.
- JSON handling.
- Error handling.
- API integration patterns.
- Environment variables.

Practical activities:

- Consume public APIs.
- Inspect API documentation.
- Execute API requests.
- Analyze response payloads.
- Handle unsuccessful responses.
- Compare different API behaviors.

Deliverables:

- API consumption exercises.
- Integration notes.
- Practical assessment.

Completion criteria:

- Consume an API independently.
- Interpret its documentation.
- Identify and troubleshoot common integration problems.

Status: NOT STARTED

### Module 07 — cURL & Command-Line HTTP

**Objective:** Develop strong practical competency in cURL for HTTP communication, troubleshooting, and automation.

This module receives dedicated and extended coverage.

Topics:

**Part 1 — cURL Fundamentals**

- What is cURL?
- cURL versus libcurl.
- Installation and version verification.
- Command structure.
- Options and arguments.
- Understanding the cURL manual.

**Part 2 — HTTP Requests**

- GET and POST.
- PUT and PATCH.
- DELETE.
- HEAD and OPTIONS.
- Custom HTTP methods.
- Request construction.

**Part 3 — Headers and Payloads**

- Custom headers.
- JSON payloads.
- Content-Type and Accept.
- Query parameters.
- URL encoding.
- Request body options.

**Part 4 — Authentication**

- Basic Authentication.
- API keys.
- Bearer tokens.
- Authentication headers.
- Secure credential handling.

**Part 5 — Response Inspection**

- HTTP status codes.
- Response headers.
- Response bodies.
- `-i`, `-I`, `-v` and `-s`.
- `--write-out`.
- HTTP status versus cURL exit codes.

**Part 6 — TLS and Certificates**

- HTTPS verification.
- CA certificates.
- Certificate errors.
- Client certificates.
- TLS diagnostics.
- Secure verification practices.

**Part 7 — Advanced Operations**

- Redirects.
- Cookies.
- Proxies.
- Multipart requests.
- File uploads.
- File downloads.
- Timeouts.
- Retries.
- Connection diagnostics.

**Part 8 — Automation**

- cURL with Bash.
- Variables and parameters.
- HTTP response validation.
- Exit code handling.
- Reusable scripts.
- Health checks.
- CI/CD integration.

Practical activities:

- Reproduce API requests from terminal.
- Convert Postman requests into cURL commands.
- Diagnose HTTP and TLS errors.
- Measure response times.
- Automate endpoint validation.
- Build practical Bash-based HTTP checks.

Deliverables:

- cURL command reference.
- cURL laboratory exercises.
- Troubleshooting scenarios.
- Bash automation scripts.
- Independent cURL assessment.

Completion criteria:

- Construct HTTP requests without depending on graphical API clients.
- Explain the purpose of commonly used cURL options.
- Inspect and interpret responses.
- Diagnose common communication problems.
- Automate HTTP operations using Bash.

Status: NOT STARTED

### Module 08 — Postman & API Testing

**Objective:** Develop practical API testing skills using Postman.

Topics:

- Postman interface and workspaces.
- Collections.
- Requests.
- Environments.
- Variables.
- Authentication configuration.
- Response inspection.
- Functional testing.
- Assertions.
- Automated test execution.
- Collection organization.
- CI/CD integration fundamentals.

Practical activities:

- Build API Collections.
- Configure environments.
- Create reusable requests.
- Validate HTTP responses.
- Write basic automated tests.
- Execute test collections.

Deliverables:

- Postman Collections.
- Test scripts.
- API testing documentation.

Completion criteria:

- Organize API test collections.
- Execute functional tests.
- Validate API responses.
- Understand the role of automated API testing.

Status: NOT STARTED

### Module 09 — API Documentation & OpenAPI

**Objective:** Understand API contracts and professional API documentation.

Topics:

- OpenAPI Specification.
- Swagger ecosystem.
- YAML and JSON specifications.
- API paths.
- Operations.
- Parameters.
- Request bodies.
- Response schemas.
- Authentication definitions.
- Reusable components.
- API documentation workflows.

Practical activities:

- Read OpenAPI specifications.
- Create a basic API specification.
- Document endpoints.
- Define request and response schemas.
- Visualize documentation using Swagger UI.

Deliverables:

- OpenAPI specification.
- API documentation.
- Contract review exercise.

Completion criteria:

- Interpret OpenAPI documents.
- Document REST endpoints.
- Understand API contracts.

Status: NOT STARTED

### Module 10 — API Security Fundamentals

**Objective:** Understand common API security mechanisms, threats, and defensive controls.

Topics:

- HTTPS and TLS.
- Authentication versus authorization.
- API keys.
- Basic Authentication.
- Bearer tokens.
- CORS.
- Access control.
- Broken Object Level Authorization.
- Broken Authentication.
- Sensitive data exposure.
- Rate limiting.
- Input validation.
- OWASP API Security Top 10.

Practical activities:

- Inspect authentication mechanisms.
- Analyze authorization scenarios.
- Identify insecure API configurations.
- Examine common API security weaknesses.
- Evaluate defensive controls.

Deliverables:

- API security notes.
- Security assessment exercises.
- Threat identification report.

Completion criteria:

- Distinguish authentication from authorization.
- Identify common API security risks.
- Explain basic protective controls.

Status: NOT STARTED

### Module 11 — API Reliability & Performance

**Objective:** Understand the operational aspects of reliable API communication.

Topics:

- HTTP caching.
- Cache-Control.
- ETags.
- Rate limiting.
- Timeouts.
- Retries.
- Exponential backoff.
- Connection management.
- Error handling.
- Latency.
- Basic observability.
- Health checks.

Practical activities:

- Inspect caching headers.
- Simulate unsuccessful requests.
- Configure timeouts.
- Evaluate retry behavior.
- Measure API response times.
- Implement health checks.

Deliverables:

- Reliability exercises.
- Performance observations.
- Troubleshooting documentation.

Completion criteria:

- Explain basic reliability mechanisms.
- Understand timeout and retry behavior.
- Diagnose common API availability and performance problems.

Status: NOT STARTED

### Module 12 — Enterprise REST API Capstone Project

**Objective:** Integrate the knowledge acquired throughout the program in a practical REST API laboratory.

Technologies:

- Python.
- FastAPI.
- PostgreSQL.
- JSON.
- OpenAPI.
- Postman.
- cURL.
- Bash.

Project components:

- API application.
- REST endpoints.
- CRUD operations.
- Data validation.
- Database persistence.
- HTTP response handling.
- Basic token-based authentication.
- OpenAPI documentation.
- Postman test collections.
- cURL-based API consumption.
- API troubleshooting.
- Basic security assessment.

Final deliverables:

- Working REST API.
- Database integration.
- OpenAPI specification.
- Postman Collections.
- cURL examples.
- Testing documentation.
- Security assessment.
- Final project report.

Completion criteria:

- Demonstrate a working REST API.
- Consume and test the API independently.
- Document the API contract.
- Demonstrate basic security and troubleshooting competency.
- Explain the architecture and communication lifecycle.

Status: NOT STARTED

---

## 4. Program-Wide Learning Standards

Every module must follow these stages:

1. Theory.
2. Official documentation.
3. Guided demonstration.
4. Practical laboratory.
5. Independent challenge.
6. Assessment.
7. Technical documentation.

A module cannot be marked as completed solely because its materials have been read.

Practical competency must be demonstrated.

## 5. Progress Tracking

The following status values are used throughout the program:

- NOT STARTED
- IN PROGRESS
- IN REVIEW
- COMPLETED

Modules are updated only after their assessment criteria have been satisfied.

## 6. Estimated Workload

| Area | Estimated Hours |
|---|---:|
| Web and HTTP fundamentals | 9–11 |
| REST architecture and integration | 8–10 |
| cURL and command-line HTTP | 8–10 |
| Postman and API testing | 5–6 |
| Security, reliability, and documentation | 6–8 |
| **Total** | **36–45** |

The workload is indicative and may be adjusted according to laboratory complexity and assessment results.

## 7. Progression Policy

The program follows a sequential learning approach.

Advanced topics must build upon previously demonstrated competencies.

The capstone project is the final integration stage, not a substitute for individual module assessments.

cURL is a core competency and must be demonstrated independently.

## 8. Future Integrations

Knowledge acquired in this program will be reused in:

- Mastering Bash Scripting.
- Mastering Docker.
- OAuth 2.0 and OpenID Connect.
- API Security.
- CAPTCHA and anti-abuse mechanisms.
- CI/CD engineering.
- Kubernetes and microservices environments.

These integrations must reinforce existing knowledge without duplicating entire modules.

---

**Program:** HTTP & REST API Fundamentals
**Roadmap Version:** 1.0
**Status:** Initial curriculum definition