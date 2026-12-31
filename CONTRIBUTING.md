# Contributing

Thank you for your interest in contributing to this repository!

This repository contains reusable Agent Skills for AI coding agents, focusing on:

- Cloud infrastructure (AWS, Azure, GCP)
- Terraform and Terragrunt
- Kubernetes and container platforms
- DevOps and SRE practices
- Infrastructure security and DevSecOps
- Automation and operational best practices

Contributions of new skills, improvements to existing skills, documentation and automation are welcome.

## Getting Started

1. Fork this repository.
2. Clone your fork.
3. Create a feature branch.
4. Make your changes.
5. Submit a pull request.

Example:

```bash
git clone https://github.com/aaheiev/agent-skills.git
cd agent-skills

git checkout -b feat/add-terraform-skill
```

## Repository Structure

Each skill must be stored in its own directory under `skills/`.

```text
skills/
├── terraform/
│   ├── SKILL.md
│   ├── references/
│   └── scripts/
├── aws-security/
│   ├── SKILL.md
│   └── references/
└── kubernetes/
    └── SKILL.md
```

### Required Files

Every skill must contain a `SKILL.md` file with valid YAML frontmatter.

Example:

```yaml
---
name: terraform
description: Terraform infrastructure development,
  review and security best practices.
---
```

The skill name should:
- Be lowercase.
- Use hyphens instead of spaces.
- Match its directory name.
- Be descriptive and unique.

The description should clearly explain what the skill does and when an AI agent should use it.

## Skill Development Guidelines

### General Principles

Skills should:

- Solve a specific, well-defined problem.
- Provide actionable instructions rather than generic advice.
- Prefer official documentation and reliable technical references.
- Be compatible with the Agent Skills specification.
- Avoid unnecessary dependencies.
- Be concise and easy to maintain.
- Clearly distinguish mandatory requirements from recommendations.

### Technical Accuracy

Contributions should:

- Follow current vendor documentation and recommended practices.
- Avoid deprecated commands, APIs and configuration options.
- Include working examples where appropriate.
- Identify version-specific behavior when relevant.
- Explain important assumptions and limitations.

### Documentation

Use supporting directories when necessary:

- `references/` — detailed documentation and technical references.
- `scripts/` — reusable automation scripts.
- `assets/` — templates and other supporting files.

Keep `SKILL.md` focused on instructions for the AI agent. Move lengthy documentation into supporting files.

## Security Requirements

Security is a priority for this repository.

Contributions must not introduce:

- Credential harvesting or exfiltration.
- Hidden network communication.
- Unauthorized access to local files or external systems.
- Destructive commands without explicit justification and safeguards.
- Obfuscated or unexplained executable code.
- Instructions to bypass security controls or user authorization.
- Hardcoded credentials, API tokens or private keys.
- Unnecessary privilege escalation.

### Scripts and Automation

All executable scripts must:

- Be readable and understandable.
- Clearly document their purpose.
- Validate user input.
- Handle errors safely.
- Avoid destructive defaults.
- Require explicit confirmation for potentially destructive operations.

Scripts must not execute downloaded code without verification.

Never include real credentials, production configuration or confidential data in examples.

## Testing and Validation

Before submitting a pull request:

1. Validate YAML frontmatter.
2. Check the skill structure.
3. Review all Markdown links.
4. Test included scripts where applicable.
5. Verify examples against the relevant tools.
6. Review changes for security issues.

Where possible, include automated validation in the pull request.

## Pull Request Guidelines

Use descriptive pull request titles.

Suggested prefixes:

- `feat:` — new skill or functionality.
- `fix:` — correction to an existing skill.
- `docs:` — documentation changes.
- `refactor:` — restructuring without changing behavior.
- `security:` — security improvements.

Examples:

- `feat: add AWS security skill`
- `fix: update Terraform validation instructions`
- `docs: improve Kubernetes skill documentation`
- `security: prevent unsafe script execution`

Each pull request should:

- Explain the motivation for the change.
- Describe the affected skills.
- Include relevant testing information.
- Identify new dependencies or external tools.
- Highlight any security-sensitive changes.

Keep pull requests focused and avoid unrelated modifications.

## Review Process

All contributions are subject to maintainer review.

Maintainers may request:
- Technical corrections.
- Additional documentation.
- Security improvements.
- Changes to skill structure or naming.
- Additional testing.

Contributions may be rejected if they are technically inaccurate, insecure, unnecessarily complex or outside the scope of the repository.

## License

By submitting a contribution, you agree that your contribution will be distributed under the repository's existing license.

You confirm that you have the right to submit the contributed content and that it does not violate third-party intellectual property rights.

## Code of Conduct

Be respectful, constructive and professional.

We welcome contributions from people with different backgrounds and levels of experience.

Thank you for helping improve this collection of Agent Skills!
