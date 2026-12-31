# Security Policy

## Scope

This repository contains custom Agent Skills intended for use with AI coding agents and development tools.

Skills may include:
- Instructions and guidance for infrastructure and application development.
- Shell scripts and automation.
- Terraform, Kubernetes and cloud configuration examples.
- Security and compliance recommendations.
- References to external tools, services and documentation.

## Supported Versions

Security updates are provided for the latest version available in the `main` branch.

| Version | Supported |
|---|---|
| Latest (`main`) | Yes |
| Older releases | No |

## Reporting a Vulnerability

If you discover a security vulnerability in this repository, please report it responsibly.

**Please do not disclose security vulnerabilities through public GitHub issues or pull requests.**

Instead, use GitHub's private vulnerability reporting feature:

1. Open the repository on GitHub.
2. Navigate to the **Security** tab.
3. Select **Report a vulnerability**.
4. Provide a detailed description of the issue.

If private vulnerability reporting is unavailable, contact the repository maintainers privately.

## What to Report

Examples of security issues include:

- Malicious commands or scripts embedded in skills.
- Instructions that encourage unsafe execution of commands.
- Accidental exposure of credentials, tokens or secrets.
- Insecure Terraform or Kubernetes configurations.
- Supply-chain risks involving external dependencies.
- Prompt injection or instructions designed to bypass security controls.
- Unsafe handling of user data or local files.

## Response Process

The maintainers will:

1. Acknowledge receipt of the report.
2. Assess the severity and impact.
3. Investigate and reproduce the issue where possible.
4. Prepare and publish a fix.
5. Publish a security advisory when appropriate.

Please allow maintainers reasonable time to investigate and resolve reported issues before public disclosure.

## Security Expectations

Skills in this repository are provided as-is.

Users should:

- Review skill instructions before installing or executing them.
- Inspect scripts before running them.
- Avoid providing unnecessary credentials or sensitive information to AI agents.
- Use least-privilege permissions when running automation.
- Validate generated infrastructure and security configurations before deployment.
- Treat external references, downloaded content and generated commands as untrusted until verified.

AI agents may interpret skill instructions differently. Installing a skill does not guarantee that generated configurations or commands are secure.

## Third-Party Dependencies

Skills may reference external tools, repositories, packages and services.

Users are responsible for evaluating the security, licensing and maintenance status of those dependencies before using them.

## Disclosure Policy

The maintainers aim to handle security reports responsibly and coordinate public disclosure after an appropriate fix is available.