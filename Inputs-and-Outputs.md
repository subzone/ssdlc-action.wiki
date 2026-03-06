# Inputs & Outputs

## Inputs

### AI Provider
| Input | Default | Description |
|---|---|---|
| `ai-provider` | `anthropic` | `anthropic` \| `openai` \| `github` |
| `ai-api-key` | `''` | Anthropic or OpenAI API key |
| `ai-model` | `claude-sonnet-4-6` | Model name |
| `github-token` | `''` | Always pass `secrets.GITHUB_TOKEN` |

### License
| Input | Default | Description |
|---|---|---|
| `license-key` | `''` | SSDL1 signed license token (Pro/Enterprise features) |

### Scanner Toggles
| Input | Default | Description |
|---|---|---|
| `enable-sast` | `true` | Semgrep SAST |
| `enable-secret-scan` | `true` | Gitleaks secret scanning |
| `enable-sca` | `true` | Trivy SCA (dependency vulns) |
| `enable-iac-scan` | `true` | Checkov IaC scanning |
| `enable-container-scan` | `false` | Trivy container image scan |
| `container-image` | `''` | Image to scan (required if container scan enabled) |
| `trivy-ignore-unfixed` | `false` | Skip unfixed CVEs in container scan |
| `enable-threat-modeling` | `false` | AI STRIDE threat modelling (Pro+) |

### AI Features
| Input | Default | Description |
|---|---|---|
| `enable-ai-triage` | `true` | AI deduplication + prioritisation |
| `enable-ai-fix-suggestions` | `true` | AI-generated fix suggestions in PR |

### Policy & Gates
| Input | Default | Description |
|---|---|---|
| `severity-threshold` | `high` | `critical` \| `high` \| `medium` \| `low` |
| `fail-on-findings` | `true` | Fail build on findings above threshold |

### Reporting
| Input | Default | Description |
|---|---|---|
| `post-pr-comment` | `true` | Post summary as PR comment |
| `sarif-upload` | `true` | Upload SARIF to GitHub Security tab |
| `cloud-provider` | `aws` | `aws` \| `azure` \| `gcp` — for WAF mapping |
| `output-dir` | `.ssdlc-results` | Where to write scan artefacts |

### Advanced
| Input | Default | Description |
|---|---|---|
| `semgrep-rules` | `auto` | Custom Semgrep ruleset (e.g. `p/owasp-top-ten`) |
| `checkov-framework` | `''` | Checkov framework filter (e.g. `terraform,cloudformation`) |

## Outputs

| Output | Description |
|---|---|
| `findings-count` | Total findings across all scanners |
| `critical-count` | Critical severity count |
| `high-count` | High severity count |
| `medium-count` | Medium severity count |
| `low-count` | Low severity count |
| `ai-summary` | AI plain-English security summary |
| `threat-model` | STRIDE threat model (if enabled) |
| `passed` | `true` if security gate passed |
| `report-path` | Path to full JSON findings report |

## Using Outputs

```yaml
      - uses: subzone/ssdlc-action@main
        id: scan
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Check results
        run: |
          echo "Total findings: ${{ steps.scan.outputs.findings-count }}"
          echo "Passed: ${{ steps.scan.outputs.passed }}"
```
