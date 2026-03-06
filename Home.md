# ssdlc-action

AI-powered Secure SDLC GitHub Action — SAST, IaC, secrets, SCA, containers and threat modelling in a single step.

## Pages

- [Getting Started](Getting-Started)
- [Inputs & Outputs](Inputs-and-Outputs)
- [Scanners](Scanners)
- [AI Features](AI-Features)
- [Licensing](Licensing)
- [Examples](Examples)

## What It Does

Runs a full security suite on every PR or push:

| Scanner | Tool | Finds |
|---|---|---|
| SAST | Semgrep | Code vulnerabilities, OWASP Top 10 |
| Secrets | Gitleaks | Hardcoded secrets, API keys |
| SCA | Trivy | Vulnerable dependencies |
| IaC | Checkov | Terraform, CloudFormation, Bicep misconfigs |
| Container | Trivy | OS + app vulnerabilities in images |
| Threat model | Claude / GPT | STRIDE analysis of architecture changes |

Results are posted as a PR comment and uploaded to GitHub Security (SARIF).
