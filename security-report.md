# Security Report — Secure SDLC Pipeline

**Tanggal scan:** 2026-12-23
**Commit:** `ea66ff7`
**Target:** OWASP Juice Shop (Docker, localhost:3000)

## Ringkasan Eksekutif

| Scanner | Jenis | Jumlah Temuan | Severity Tertinggi |
| :--- | :--- | :--- | :--- |
| Semgrep | SAST | 48 (15 error, 33 warning) | Critical |
| npm audit | SCA |66 (2 low, 26 moderate, 28 high, 10 critical) | Critical |
| Gitleaks | Secret Scan | 0 | — |

## Temuan SAST (Semgrep)

### A05:2025 - Injection

#### [SAST-001] Code Injection 
- **File:** `target/routes/userProfile.ts:65`
- **Line:** `username = eval(code) (input dari request Express mengalir ke eval)`
- **Severity:** `high`
- **Deskripsi:** 
	Input Request dapat mengalir ke fungsi `eval()`
- **Dampak:**
	 Potensi Remote Code Execution (RCE) di server
- **Rekomendasi Mitigasi:** 
	Jangan gunakan `eval()`, ganti dengan parser/validasi allow-list

#### [SAST-002] SQL Injection 
- **File** 
	`target/routes/login.ts:34`
	`target/routes/search.ts:23`
- **line**
	` models.sequelize.query(`SELECT * FROM Users WHERE email = '${req.body.email || ''}' AND password = '${security.hash(req.body.password || '')}' AND deletedAt IS NULL`, { model: UserModel, plain: true }) // vuln-code-snippet vuln-line loginAdminChallenge loginBenderChallenge loginJimChallenge
- **Severity**
	`High`
- **Deskripsi**
	Interpolasi langsung dengan req.body.email dan security.hash(req.body.password || '') ke query SQL (memungkinkan bypass login admin/user).
	interpolasi langsung criteria pada query pencarian Products.
- **Dampak**
	Bypass login dan eksfiltrasi data
- **Mitigasi**
	memakai Parameterized query ('replacements'/'bind'), hindari string interpolation

### A01:2025 - Broken Access Control 

#### [SAST-003] Directory Listing
- **File** 
	`target/server.ts:300` (`/encryptionkeys`), :304 (`support/logs`), `:292` (`/ftp`), `:296` (`/.well-known`), `:271` (`/infrastructure`)
- **Severity** 
	Low - Medium
- **Dampak** 
	Bocornya privasi direktori sensitif seperti password atau log
- **Mitigasi**
	Menonaktifkan `serveIndex` utk direktori yang sensitif

#### [SAST-004] Open Redirect
- **File**
	`target/routes/redirect.ts:18` - `res-redirect(toUrl)` tanpa allow-list
- **Severity**
	Low - Medium
- **Dampak**
	 Pengguna berpotensi diarahkan ke situs berbahaya untuk phising
- **Mitigasi** 
	Memakai allow-list URL tujuan sebelum `res.redirect(toUrl)`

#### [SAST-005] path Traversal
- **File**
	`target/routes/fileServer.ts:32`
	`target/routes/keyServer.ts:14`
	`target/routes/logfileServer.ts:14`
	`target/routes/quarantineServer.ts:14`
- **Severity** 
	High - Critical
- **Dampak**
	 Berpotensi manipulasi parameter file untuk membaca file arbitrer di serverBerpotensi manipulasi parameter file untuk membaca file arbitrer di server, contohnya private key di `/encryptionkey` atau log sensitif di `/logs`
- **Mitigasi**
	  Penggabungan dan validasi path direktori sblm `res.sendFile`; jangan langsung meneruskan input user

### A07:2025 - Authentication Failures

#### [SAST-006] Hardcoded JWT Private Key
- **File**
	target/lib/insecurity.ts:54
- **Severity** 
	High
- **Dampak** 
	Jika kunci JWT diketahui, maka berpotensi dipalsukan
- **Mitigasi**
	Pindahkan ke environment variable atau secret manager dan rotasi kunci 


## Temuan SCA (npm audit)


### [SCA-001] tar
- **Paket:** 
	tar
- **Versi terpasang:** 
	<= 8.0.1 
- **Severity:** 
	Critical
- **Deskripsi:**
	Arbitrary File Read/Write/Overwrite via hardlink/symlink path traversal, newline injection pada PAX header yang dapat memicu RCE saat npm postinstall di Windows, serta berbagai celah DoS (infinite loop, deadlock, OOM, stack overflow). 
- **Rekomendasi:** 
	Perbaikan dengan command
		npm audit fix --force utk ubah paksa ke sqlite3@6.0.1

### [SCA-002] handlebars
- **Paket**
	Handlebars
- **Versi Terpasang**
	<= 4.7.9
- **Severity**
	Critical
- **Deskripsi**
	Tiga celah JavaScript Injection (melalui AST Type Confusion, Own Property Check Bypass, dan Unsafe Inline Embedding of Precompiled Templates), yang juga berdampak pada package hbs.
- **Rekomendasi**
	-

### [SCA-003] cross-spawn
- **Paket**
	Cross-spawn
- **Versi Terpasang**
	7.0.0 - 7.1.0
- **Severity**
	Critical
- ** Deskripsi**
	Command Injection dan Argument Injection pada Windows saat menjalankan file batch atau argumen dengan backslash sebelum tanda kutip ganda.
- **Rekomendasi**
	Perbaikan dengan command
		npm audit fix --force

### [SCA-004] Iodash
- **Paket** 
	Iodash
- **Versi Terpasang**
	<= 4.17.20
- **Severity**
        Critical
- **Deskripsi**
	Command Injection dan Prototype Pollution (pada node_modules/sanitize-html/node_modules/lodash), yang berisiko mengubah perilaku objek global hingga memicu DoS/RCE.
- **Rekomendasi**
	Melakukan ubah paksa ke sanitize-html@2.17.5 dengan command:
		npm audit fix --force


## Temuan Secret Scan (Gitleaks)

Tidak ditemukan data kredensial yg bocor dari website ini

## Catatan & Tindak Lanjut

### Status Pipeline
- Pipeline berjalan dengan pendekatan **audit-first / non-blocking** (`|| true`) agar temuan tercatat tanpa menghentikan alur pengembangan di fase awal.
- Seluruh output mentah tersedia sebagai artifact GitHub Actions: `semgrep-sarif`, `npm-audit-report`, dan `gitleaks-report`.
- Gitleaks baseline: 0 secret terdeteksi pada repo pipeline.

### Prioritas Remediasi (Runtime Application)
1. **P0 — RCE & SQL Injection**
   - Hapus `eval()` di `target/routes/userProfile.ts:65`.
   - Ubah query di `target/routes/login.ts:34` dan `target/routes/search.ts:23` menjadi parameterized query (`replacements`/`bind`).
2. **P0 — Hardcoded JWT Private Key**
   - Pindahkan private key dari `target/lib/insecurity.ts:54` ke environment variable/secret manager dan lakukan rotasi kunci.
3. **P1 — Directory Listing & Path Traversal**
   - Nonaktifkan `serveIndex` untuk direktori sensitif (`/encryptionkeys`, `/support/logs`, dll).
   - Kanonikalisasi dan validasi prefix path sebelum `res.sendFile` di `fileServer.ts`, `keyServer.ts`, `logfileServer.ts`, `quarantineServer.ts`.
4. **P1 — Open Redirect**
   - Terapkan allow-list URL tujuan sebelum `res.redirect(toUrl)` di `target/routes/redirect.ts:18`.
5. **P1/P2 — Dependency (SCA)**
   - Prioritaskan paket `Critical`/`High`: `tar`, `handlebars`, `cross-spawn`, `lodash` (termasuk transitive dependency).
   - Hindari menjalankan `npm audit fix --force` langsung ke produksi tanpa uji regresi; jalankan di branch terpisah dan verifikasi dampak dependency tree (misalnya perubahan transitive terkait `sqlite3`/`sanitize-html`).

### Filtered / Out-of-Scope Findings (Triage)
- **XSS low-confidence (4):** `videoHandler.ts:71`, `navbar.component.html:17`, `purchase-basket.component.html:16`, `dataErasureForm.hbs:38` — perlu verifikasi manual.
- **SQLi pada file sampel/codefix (non-runtime):** `data/static/codefixes/dbSchemaChallenge_*.ts`, `unionSqlInjectionChallenge_*.ts`.
- **Upstream CI/CD supply chain & command injection:** `target/.github/workflows/ci.yml:352` (`curl ... | sh`), ekspresi `${{ github.ref_name }}` di `update-challenges-*.yml`, dan Actions dengan tag/branch mutable (`@v2`, `@main`).
- **IaC / Terraform (non-runtime):** `map_public_ip_on_launch = true` dan load balancer HTTP tanpa TLS pada `terraform/networking.tf` (termasuk file sampel `codefixes/iacLeakedKeyChallenge_*.tf`).
