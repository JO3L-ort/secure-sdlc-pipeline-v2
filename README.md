# Secure SDLC Pipeline — DevSecOps Lab

Project ini membangun pipeline CI/CD dengan pemeriksaan keamanan otomatis
(SAST, SCA, container scan, DAST, secret scan) terhadap aplikasi target
yang sengaja rentan (OWASP Juice Shop).

## Tujuan
- Menunjukkan integrasi security ke dalam pipeline sejak awal (shift-left).
- Menghasilkan laporan temuan yang bisa ditindaklanjuti.
- Menjadi fondasi untuk eksperimen AI-assisted adversarial testing.

## Target Aplikasi
OWASP Juice Shop — berjalan lokal di Docker, terisolasi di 127.0.0.1:3000.

## Ringkasan Eksekutif

| Scanner | Jenis | Jumlah Temuan | Severity Tertinggi |
| :--- | :--- | :--- | :--- |
| Semgrep | SAST | 48 (15 error, 33 warning) | Critical |
| npm audit | SCA |66 (2 low, 26 moderate, 28 high, 10 critical) | Critical |
| Gitleaks | Secret Scan | 0 | — |

## Planned (not implemented yet)

- Container/image scan (Trivy)
- SBOM generation (Syft)
- DAST baseline (ZAP)
- IaC scan (Checkov)
- Automated triage bridge
