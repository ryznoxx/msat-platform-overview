# High-Level Architecture

This document communicates the main responsibilities of the msat.uz product without publishing a detailed infrastructure map or sensitive implementation information.

It is a conceptual overview. It should not be treated as an exact deployment diagram.

## Main layers

### 1. Student-facing application

The web experience is the entry point for students. It presents learning content, practice workflows, account experiences, and other product features.

### 2. Application logic

Application logic coordinates user actions, validates input, applies business rules, and determines which data a user is allowed to access.

Sensitive operations should be enforced on trusted server-side components rather than relying only on client-side checks.

### 3. Data and identity services

Managed backend services support the platform's data and account-related workflows. Access to student data should follow least-privilege principles and be restricted to the appropriate user or role.

### 4. External integrations

External services, including Telegram-related integrations, may support selected account or product workflows. Integration credentials must be stored securely and must not be exposed in browser-delivered code or public documentation.

### 5. Hosting and delivery

The application is delivered through a managed hosting workflow. Production and preview environments should use appropriately separated configuration and access controls.

## Architectural principles

- Keep responsibilities separated and maintainable.
- Validate and authorize sensitive operations on trusted server-side components.
- Restrict access to student data.
- Keep credentials and privileged configuration outside source control.
- Make failures observable without logging secrets or unnecessary personal data.
- Prefer incremental changes that can be tested before release.

## Scope

This overview intentionally omits private endpoint names, database table structures, environment variable names, secret handling details, internal network topology, and deployment identifiers.
