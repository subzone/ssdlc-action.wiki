# Licensing

## Tiers

| Feature | Free | Pro | Enterprise |
|---|---|---|---|
| SAST (Semgrep) | ✅ | ✅ | ✅ |
| Secret scanning | ✅ | ✅ | ✅ |
| SCA | ✅ | ✅ | ✅ |
| IaC scanning | ✅ | ✅ | ✅ |
| Container scan | ✅ | ✅ | ✅ |
| AI triage | ✅ | ✅ | ✅ |
| AI fix suggestions | ✅ | ✅ | ✅ |
| SARIF upload | ✅ | ✅ | ✅ |
| Threat modelling | ❌ | ✅ | ✅ |
| Advanced rulesets | ❌ | ✅ | ✅ |
| Priority support | ❌ | ❌ | ✅ |

## Using a License Key

```yaml
      - uses: subzone/ssdlc-action@main
        with:
          license-key: ${{ secrets.SSDLC_LICENSE_KEY }}
```

Store the `SSDL1.*.*` token as a repository or organisation secret named `SSDLC_LICENSE_KEY`.

## How Validation Works

1. Action verifies the Ed25519 signature offline (no network call)
2. Checks token is not expired (`exp` claim)
3. Fetches `revocations.json` from S3 to check JTI not revoked
4. Unlocks features based on `plan` claim (`pro` or `enterprise`)

## Getting a License

Purchase at [ssdlc-studio.myk8s.pp.ua](https://ssdlc-studio.myk8s.pp.ua) or contact support.
