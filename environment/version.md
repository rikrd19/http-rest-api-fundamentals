# Environment & Toolchain Versions

## 1. Environment Information

| Property | Value |
|---|---|
| Architecture | ARM64 (Apple Silicon) |
| Operating System | macOS (version pending verification) |
| Default Shell | Zsh |
| Shell Path | `/opt/homebrew/bin/zsh` |
| Verification Date | 2026-12-13 |

## 2. Development Tools

| Tool | Installed Version |
|---|---|
| Git | 2.54.0 (Apple Git-157) |
| GNU Bash | 5.3.20 |
| cURL | 8.20.0 |
| libcurl | 8.20.0 |
| OpenSSL | 3.6.2 |
| Python | 3.14.3 |

## 3. cURL Capabilities

The installed cURL distribution reports support for the following protocols:

- HTTP / HTTPS
- FTP / FTPS
- SFTP / SCP
- SMTP / SMTPS
- IMAP / IMAPS
- LDAP / LDAPS
- MQTT / MQTT over TLS
- WebSocket (WS / WSS)
- Additional protocols reported by `curl --version`.

### Supported Features

The installed distribution reports:

- HTTP/2
- HTTP/3
- TLS / OpenSSL
- IPv6
- Asynchronous DNS
- HSTS
- HTTP proxy support
- Kerberos and GSS-API
- Compression: Brotli, Zstandard and zlib

### cURL Release Information

| Property | Value |
|---|---|
| cURL Version | 8.20.0 |
| Release Date | 2026-04-29 |
| TLS Backend | OpenSSL 3.6.2 |

## 4. Verification Commands

The following commands were used to inspect the environment:

```bash
sw_vers
uname -m
echo "$SHELL"
git --version
bash --version
curl --version
python3 --version
```

## 5. Environment Notes

- The development environment uses Apple Silicon (ARM64).
- Zsh is the default login shell.
- GNU Bash 5.3.20 is available.
- cURL supports HTTP/2 and HTTP/3.
- Python 3.14.3 is installed.
- Tool versions represent the environment at the time of verification.

## 6. Maintenance Policy

This document represents an environment snapshot, not a requirement to use exactly these versions.

Update this document when:

- A relevant tool is upgraded or downgraded.
- The development environment changes.
- A new runtime or dependency is introduced.
- Compatibility issues require recording a different tested configuration.

Minimum supported versions and laboratory-specific requirements must be documented separately in `requirements.md`.

---

**Document:** Environment & Toolchain Versions  
**Project:** HTTP & REST API Fundamentals  
**Status:** Initial environment verification