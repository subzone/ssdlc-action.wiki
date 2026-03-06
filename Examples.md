# Examples

## Full Pro Setup

```yaml
name: SSDLC Security

on:
  push:
    branches: [main]
  pull_request:

jobs:
  security:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
      pull-requests: write

    steps:
      - uses: actions/checkout@v4

      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .

      - uses: subzone/ssdlc-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          license-key: ${{ secrets.SSDLC_LICENSE_KEY }}
          ai-provider: anthropic
          ai-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          ai-model: claude-sonnet-4-6
          enable-container-scan: 'true'
          container-image: myapp:${{ github.sha }}
          enable-threat-modeling: 'true'
          severity-threshold: high
          cloud-provider: aws
```

## Terraform-Only IaC Scan

```yaml
      - uses: subzone/ssdlc-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          enable-sast: 'false'
          enable-secret-scan: 'false'
          enable-sca: 'false'
          enable-iac-scan: 'true'
          checkov-framework: 'terraform'
```

## Non-Blocking Scan (Report Only)

```yaml
      - uses: subzone/ssdlc-action@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          fail-on-findings: 'false'
          post-pr-comment: 'true'
```

## Access Outputs in Later Steps

```yaml
      - uses: subzone/ssdlc-action@v1
        id: scan
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Fail on critical only
        if: steps.scan.outputs.critical-count > 0
        run: exit 1
```
