# AI Features

## AI Providers

| Provider | Input value | Notes |
|---|---|---|
| Anthropic | `anthropic` | Best quality; requires `ANTHROPIC_API_KEY` |
| OpenAI | `openai` | Requires `OPENAI_API_KEY` |
| GitHub Models | `github` | Free; uses `GITHUB_TOKEN`; lower rate limits |

## AI Triage (`enable-ai-triage: true`)

After all scanners run, the AI:
1. Deduplicates findings across scanners
2. Removes false positives
3. Prioritises by exploitability + business impact
4. Groups related findings

## AI Fix Suggestions (`enable-ai-fix-suggestions: true`)

For each significant finding, the AI generates:
- Plain-English explanation of the vulnerability
- Concrete code fix suggestion
- References to relevant CWE/OWASP entries

Posted as part of the PR comment.

## Threat Modelling (`enable-threat-modeling: true`)

Analyses changed files for architectural security implications using STRIDE:

| Category | What it checks |
|---|---|
| **S**poofing | Identity verification weaknesses |
| **T**ampering | Data integrity issues |
| **R**epudiation | Audit trail gaps |
| **I**nformation Disclosure | Data leakage paths |
| **D**enial of Service | Resource exhaustion vectors |
| **E**levation of Privilege | Authorisation bypasses |

Output available in `steps.<id>.outputs.threat-model`.
