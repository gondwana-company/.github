# Gondwana Organization `.github`

`gondwana-company` organizasyonu için merkezi GitHub Actions reusable workflow'ları ve varsayılan şablonlar.

## İçerik
- `.github/workflows/security-scan.yml` — Ücretsiz, lisans/token gerektirmeyen merkezi güvenlik taraması:
  - **Gitleaks** (secret / API key / private key sızıntısı)
  - **Trivy** (bağımlılık CVE'leri + Dockerfile/IaC misconfiguration)
  - **Semgrep** (`p/security-audit`, `ERROR` seviyesi SAST)
- `.github/pull_request_template.md` — Organizasyondaki tüm repolar için varsayılan PR şablonu (`Closes #` dahil).

## Herhangi Bir Repoya Ekleme

İlgili reponun `.github/workflows/security.yml` dosyasına şunu eklemeniz yeterlidir:

```yaml
name: Security Scan

on:
  pull_request:
  push:
    branches: [main, master]

jobs:
  security:
    uses: gondwana-company/.github/.github/workflows/security-scan.yml@main
```

### Opsiyonel Parametreler
```yaml
    with:
      severity: "CRITICAL,HIGH" # varsayılan
      ignore-unfixed: true      # varsayılan
      fail-on-findings: true    # uyarı modunda çalıştırmak için false yapabilirsiniz
```
