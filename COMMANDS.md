# Commands Reference

## 1. Purpose

This document records relevant commands used throughout HTTP & REST API Fundamentals.

It serves as a practical command reference and laboratory execution log.

Commands must be documented with their purpose, expected behavior, and relevant execution context.

## 2. Environment Verification

### Operating System

```bash
sw_vers
```

Displays macOS product name, version, and build.

### System Architecture

```bash
uname -m
```

Identifies the system processor architecture.

### Default Shell

```bash
echo "$SHELL"
```

Displays the configured login shell.

### Git

```bash
git --version
```

Displays the installed Git version.

### Bash

```bash
bash --version
```

Displays the installed Bash version.

### cURL

```bash
curl --version
```

Displays cURL version, supported protocols, TLS backend, and available features.

### Python

```bash
python3 --version
```

Displays the installed Python version.

## 3. Repository Management

### Check Repository Status

```bash
git status
```

Displays the current branch and working tree state.

### Review Changes

```bash
git diff
```

Displays unstaged changes.

### Validate Whitespace

```bash
git diff --check
```

Checks for whitespace errors in changed files.

### Review Change Summary

```bash
git diff --stat
```

Displays a summary of changed files.

### Review Commit History

```bash
git log --oneline
```

Displays the repository commit history.

### Stage Changes

```bash
git add <file>
```

Stages a specific file.

### Commit Changes

```bash
git commit -m "type: describe the change"
```

Creates a commit using the Conventional Commits format.

## 4. Documentation Conventions

- Use Markdown for technical documentation.
- Use explicit and descriptive command examples.
- Explain command options when they are introduced.
- Record relevant laboratory commands.
- Never store real passwords, tokens, private keys, or credentials.
- Distinguish expected output from actual execution results.

## 5. Laboratory Command Log

Individual modules will document their practical commands in their respective laboratory files.

This document provides reusable commands and general repository operations. It is not intended to duplicate every laboratory execution.

## 6. Maintenance

Update this document when new reusable commands or important repository procedures are introduced.
