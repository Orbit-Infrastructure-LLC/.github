# Security Policy

Orbit Infrastructure, LLC takes the security and privacy of student and institutional data seriously.

This document explains how to report vulnerabilities and how we handle security issues.

## Supported projects

This policy applies to all repositories under the `Orbit-Infrastructure-LLC` organization, including:

- The main `orbit` monorepo

- Any associated infrastructure, tools, and libraries

## Reporting a vulnerability

If you believe you've found a security issue, **do not open a public issue**.

Instead, please email:

- `jakefrischmann@gmail.com`

Include as much detail as possible:

- Steps to reproduce

- Affected endpoints, routes, or components

- Any logs or screenshots that help explain the impact

- Your assessment of severity (e.g., data exposure, privilege escalation, denial of service)

We aim to acknowledge valid reports within 72 hours.

## Handling process

1. We acknowledge your report and start investigation.

2. We reproduce and confirm the issue.

3. We work on a fix, prioritize based on severity, and may coordinate a staged rollout.

4. Once resolved, we may credit you in release notes if you wish and if it's safe to do so.

Please avoid exploiting vulnerabilities beyond what is necessary to demonstrate the issue, and never attempt to access real student data.

## Scope

- Application code (web apps, APIs, Edge Functions)

- Infrastructure configuration that could affect confidentiality, integrity, or availability

- Authentication, authorization, and multi‑tenant isolation

Thank you for helping keep Orbit secure.
