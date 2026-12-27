# Security Overview

Protecting student accounts and information is an important engineering responsibility for msat.uz.

This document describes public-facing security principles. It is not a security certification, audit report, or disclosure of internal controls.

## Principles

- **Least privilege:** services and users should receive only the access they need.
- **Server-side authorization:** sensitive actions and data access must be authorized by trusted server-side logic or properly configured backend policies.
- **Secret protection:** API secrets, signing keys, bot tokens, service-role credentials, and database credentials must never be committed to a public repository or exposed in client-side code.
- **Data minimization:** collect and retain only information needed to provide the service.
- **Safe logging:** avoid recording passwords, tokens, private student information, or other sensitive values in application logs.
- **Careful releases:** review configuration and test critical account and data-access flows before deployment.

## Reporting a concern

Please do not publish credentials, personal information, or exploitable details in a public issue.

For a security concern, contact the maintainer through [GitHub](https://github.com/ryznoxx). Include only the information needed to explain the issue, and avoid sharing real user data.

## Important note

This page describes the project's security principles. It does not claim that every control listed has been independently audited or that the application is free of vulnerabilities.
