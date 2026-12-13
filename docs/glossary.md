# Technical Glossary

## 1. Purpose

This glossary defines common technical terms used throughout HTTP & REST API Fundamentals.

The primary terminology is maintained in English, with Spanish explanations to support learning.

Definitions will be expanded as new concepts are introduced.

## 2. Web and Network Fundamentals

| English Term | Spanish | Definition |
|---|---|---|
| Client | Cliente | Application or system that initiates a request. |
| Server | Servidor | System that receives and processes requests. |
| Client-Server Architecture | Arquitectura cliente-servidor | Communication model between clients and servers. |
| DNS | Sistema de nombres de dominio | System that resolves domain names into network information. |
| IP Address | Dirección IP | Network address assigned to an interface. |
| Port | Puerto | Logical communication endpoint on a host. |
| TCP | Protocolo de control de transmisión | Connection-oriented transport protocol. |
| UDP | Protocolo de datagramas de usuario | Connectionless transport protocol. |
| TLS | Seguridad de la capa de transporte | Protocol providing communication security. |
| HTTPS | HTTP seguro | HTTP communication protected by TLS. |

## 3. HTTP Terminology

| English Term | Spanish | Definition |
|---|---|---|
| HTTP | Protocolo de transferencia de hipertexto | Application-layer protocol for web communication. |
| Request | Solicitud | Message sent by a client. |
| Response | Respuesta | Message returned by a server. |
| Request Method | Método HTTP | Defines the intended semantics of a request. |
| Status Code | Código de estado | Indicates the result of an HTTP request. |
| Header | Cabecera | Metadata associated with an HTTP message. |
| Request Body | Cuerpo de solicitud | Data included in a request message. |
| Response Body | Cuerpo de respuesta | Data included in a response message. |
| Content-Type | Tipo de contenido | Identifies the media type of message content. |
| Accept | Tipo aceptado | Indicates acceptable response media types. |
| Cookie | Cookie | Data stored and exchanged according to HTTP cookie mechanisms. |
| Cache | Caché | Mechanism for storing reusable responses or data. |
| Idempotency | Idempotencia | Property where repeated equivalent operations have the same intended effect as one operation. |

## 4. REST API Terminology

| English Term | Spanish | Definition |
|---|---|---|
| API | Interfaz de programación de aplicaciones | Defined interface for software interaction. |
| REST | Transferencia de estado representacional | Architectural style for distributed systems. |
| Resource | Recurso | Concept or entity identified by a URI. |
| Endpoint | Punto de acceso | API address through which an operation is exposed. |
| URI | Identificador uniforme de recursos | Identifier used to identify a resource. |
| CRUD | Crear, leer, actualizar y eliminar | Common data operation model. |
| Stateless | Sin estado | Communication constraint where each request contains the information required for its processing. |
| Payload | Carga útil | Data carried in a message. |
| Pagination | Paginación | Technique for dividing large result sets. |
| Rate Limiting | Limitación de solicitudes | Mechanism that restricts request frequency. |

## 5. Authentication and Security

| English Term | Spanish | Definition |
|---|---|---|
| Authentication | Autenticación | Process of verifying an identity. |
| Authorization | Autorización | Process of determining permitted actions or access. |
| API Key | Clave de API | Credential used to identify or authorize API clients. |
| Bearer Token | Token Bearer | Token presented by a client as a credential. |
| Access Control | Control de acceso | Mechanism that governs access to resources. |
| CORS | Intercambio de recursos de origen cruzado | Browser mechanism controlling cross-origin access. |
| Certificate | Certificado | Digital document used in cryptographic trust mechanisms. |
| CA | Autoridad certificadora | Entity that issues or signs digital certificates. |
| BOLA | Autorización rota a nivel de objeto | API security weakness involving insufficient object-level access control. |

## 6. API Testing and Documentation

| English Term | Spanish | Definition |
|---|---|---|
| API Testing | Pruebas de API | Testing of API behavior and responses. |
| Collection | Colección | Organized group of API requests. |
| Environment | Entorno | Set of configuration variables for a particular context. |
| Assertion | Aserción | Condition used to validate an expected result. |
| OpenAPI | Especificación OpenAPI | Standard format for describing HTTP APIs. |
| Schema | Esquema | Formal description of a data structure. |
| JSON | Notación de objetos JavaScript | Text-based data interchange format. |
| Serialization | Serialización | Conversion of structured data into a transferable representation. |

## 7. cURL and Command-Line Terminology

| English Term | Spanish | Definition |
|---|---|---|
| cURL | Herramienta de transferencia | Command-line tool for transferring data using supported protocols. |
| libcurl | Biblioteca libcurl | Library providing transfer capabilities to applications. |
| Command-Line Interface (CLI) | Interfaz de línea de comandos | Text-based interface for interacting with a system. |
| Option | Opción | Command argument that changes or configures behavior. |
| Argument | Argumento | Value supplied to a command. |
| Exit Code | Código de salida | Numeric process termination status. |
| Verbose Output | Salida detallada | Diagnostic output containing additional execution information. |
| Redirect | Redirección | HTTP response directing a client to another location. |
| Timeout | Tiempo límite | Maximum permitted duration for an operation. |
| Retry | Reintento | Repeated attempt after an unsuccessful operation. |
| Proxy | Servidor intermediario | System that forwards communication between endpoints. |

## 8. Reliability and Performance

| English Term | Spanish | Definition |
|---|---|---|
| Latency | Latencia | Time taken for an operation or communication. |
| Throughput | Rendimiento | Amount of data or operations processed per unit of time. |
| Exponential Backoff | Espera exponencial | Retry strategy with progressively increasing delays. |
| Health Check | Comprobación de salud | Test used to evaluate service availability or condition. |
| Observability | Observabilidad | Ability to understand system behavior through outputs such as logs, metrics, and traces. |
| Connection Reuse | Reutilización de conexión | Reusing an established connection for subsequent communication. |

## 9. Maintenance

New terms must be added as they are introduced in the curriculum.

Definitions should be technically accurate, concise, and consistent with official terminology.
