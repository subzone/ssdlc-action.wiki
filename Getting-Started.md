# Getting Started

## Minimal Setup (Free Tier)

```yaml
# .github/workflows/security.yml
name: Security Scan

on: [push, pull_request]

jobs:
  ssdlc:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
      pull-requests: write

    steps:
      - uses: actions/checkout@v4

      - uses: subzone/ssdlc-action@main
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          ai-provider: github        # Free — uses GitHub Models
```

## With Pro License (AI triage + fix suggestions)

```yaml
      - uses: subzone/ssdlc-action@main
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          license-key: ${{ secrets.SSDLC_LICENSE_KEY }}
          ai-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
          ai-provider: anthropic
          ai-model: claude-sonnet-4-6
          enable-threat-modeling: 'true'
```

## Pinning to a Release (Recommended for Production)

```yaml
      - uses: subzone/ssdlc-action@v1.2.3
```

Always pin to a release tag in production — never use `@main` for stability and reproducibility.
