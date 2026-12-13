# Environment Requirements

## 1. Purpose

This document defines the technical requirements for working with HTTP & REST API Fundamentals.

It distinguishes the currently verified development environment from additional tools required by specific laboratories.

## 2. Reference Environment

The initial development environment is:

| Component | Reference |
|---|---|
| Operating System | macOS |
| Architecture | Apple Silicon (ARM64) |
| Default Shell | Zsh |
| Command Interpreter | GNU Bash |
| Version Control | Git |
| HTTP Client | cURL |
| Programming Runtime | Python 3 |
| Code Editor | Visual Studio Code (optional) |

Installed versions are recorded separately in `version.md`.

## 3. Initial Tool Requirements

The following tools are relevant to the initial modules:

| Tool | Purpose | Requirement |
|---|---|---|
| Terminal | Command execution | Required |
| Git | Version control | Required |
| cURL | HTTP communication | Required |
| Bash | Command-line automation | Required |
| Python 3 | API laboratory implementation | Required for applicable modules |
| Web Browser | Documentation and API inspection | Required |

## 4. Tools Introduced Progressively

These tools will be installed or configured when their corresponding laboratories require them.

| Tool | Purpose |
|---|---|
| Postman | API development and testing |
| HTTPie | Alternative command-line HTTP client |
| Bruno | Alternative API client |
| FastAPI | REST API laboratory implementation |
| PostgreSQL | Relational database |
| Swagger UI | API documentation visualization |
| Docker | Optional containerization integration |

## 5. Version Management

The versions listed in `version.md` represent the initial verified environment.

They are not automatically the minimum supported versions for every laboratory.

Specific modules must document:

- Required software.
- Minimum supported versions where relevant.
- Tested versions.
- Installation instructions.
- Compatibility constraints.
- Verification commands.

## 6. Security Requirements

All practical exercises must follow these requirements:

- Use test credentials and non-production environments.
- Never commit real passwords or API tokens.
- Never commit private keys or confidential certificates.
- Avoid disabling TLS verification as a production workaround.
- Use authorized systems for testing.
- Keep sensitive values outside version-controlled files.

## 7. Platform Considerations

The primary reference environment is macOS on Apple Silicon.

Where appropriate, exercises should also explain Linux-compatible commands and behaviors.

Platform-specific differences must be documented when they affect laboratory execution.

## 8. Installation Policy

Do not install every tool at the beginning of the program.

Dependencies must be introduced only when required by the curriculum.

Each installation procedure must include a verification step.

## 9. Maintenance

Update this document when laboratory requirements change or new dependencies are introduced.
