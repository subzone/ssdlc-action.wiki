# Scanners

## SAST — Semgrep

Finds code-level vulnerabilities: SQL injection, XSS, insecure deserialization, hardcoded credentials, and more.

- Default ruleset: `auto` (Semgrep's language-aware auto-detection)
- Custom rules: set `semgrep-rules: p/owasp-top-ten`
- Results uploaded to GitHub Security tab as SARIF

## Secret Scanning — Gitleaks

Detects hardcoded secrets, API keys, tokens, and passwords in code and git history.

- Runs on the full working tree
- Results merged into the main findings report

## SCA — Trivy (filesystem mode)

Scans dependency manifests for known CVEs:
- `package-lock.json`, `yarn.lock`, `requirements.txt`, `go.sum`, `pom.xml`, etc.
- Severity threshold: controlled by `severity-threshold` input

## IaC — Checkov

Scans infrastructure-as-code for misconfigurations:
- Terraform, CloudFormation, Bicep, Kubernetes manifests, Dockerfiles
- Filter by framework: `checkov-framework: terraform`

## Container Scan — Trivy (image mode)

Scans a Docker image for OS package and application vulnerabilities.

```yaml
enable-container-scan: 'true'
container-image: 'ghcr.io/myorg/myapp:latest'
trivy-ignore-unfixed: 'true'  # Reduce noise from base image won't-fix entries
```

## Threat Modelling (Pro+)

AI-powered STRIDE analysis run on changed architecture files. Produces:
- Data flow analysis
- Threat identification per STRIDE category
- Recommended mitigations

```yaml
enable-threat-modeling: 'true'
ai-provider: anthropic
ai-model: claude-sonnet-4-6
```
