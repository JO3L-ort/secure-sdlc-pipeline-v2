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

## Status
Minggu 1: Setup environment (WSL 2 + Docker Desktop + Juice Shop).
