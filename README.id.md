# Awesome Basic Cybersecurity Checklist

Bahasa: [English](README.md) | **Bahasa Indonesia**

## Daftar Isi

- [Checklist Dari Sisi Kode](#a-checklist-dari-sisi-kode)
- [Checklist Infrastruktur / DevOps](#b-checklist-infrastruktur--devops)
- [Referensi](#referensi)

## A. Checklist Dari Sisi Kode

### 1. Authentication & Access

- [ ] Implement MFA (multi-factor authentication)
- [ ] Gunakan RBAC (role-based access control)
- [ ] Terapkan least privilege principle
- [ ] Session timeout + secure session token
- [ ] Rate limit login (anti brute force)

### 2. Password Security

- [ ] Hash password pakai:
  - [ ] bcrypt / Argon2 / PBKDF2
- [ ] Gunakan salt
- [ ] Tidak simpan password plaintext
- [ ] Password policy:
  - [ ] min length
  - [ ] uppercase/lowercase
  - [ ] number + symbol
- [ ] Secure reset password (token + expiry)

### 3. Data Encryption

- [ ] Data at rest -> AES-128 / AES-256
- [ ] Data in transit -> TLS 1.2+
- [ ] Implement HTTPS + HSTS
- [ ] Gunakan end-to-end encryption untuk data sensitif
- [ ] Secure key management (rotation, storage)

### 4. Secure Coding

- [ ] Input validation (anti injection)
- [ ] Output encoding (anti XSS)
- [ ] CSRF protection
- [ ] Gunakan library resmi & update
- [ ] No hardcoded secrets

### 5. Logging & Monitoring

- [ ] Log semua aktivitas penting:
  - [ ] login
  - [ ] transaksi
  - [ ] akses data
- [ ] Jangan log data sensitif
- [ ] Integrasi ke SIEM
- [ ] Alert untuk aktivitas anomali

### 6. API Security

- [ ] Gunakan OAuth2 / JWT
- [ ] Rate limiting API
- [ ] API gateway protection
- [ ] Validate semua request

### 7. SDLC Security

- [ ] SAST (Static code scan)
- [ ] DAST (runtime testing)
- [ ] Dependency vulnerability scanning
- [ ] Security review sebelum deploy

## B. Checklist Infrastruktur / DevOps

### 1. Network Security

- [ ] Firewall (network + application)
- [ ] IDS / IPS
- [ ] Segregasi network (prod, staging, dev)
- [ ] WAF untuk aplikasi web

### 2. Endpoint & Server

- [ ] Antivirus / anti-malware
- [ ] EDR (endpoint detection & response)
- [ ] Patch management otomatis
- [ ] Hardening OS & container

### 3. Data Storage & Database

- [ ] Encryption at rest
- [ ] Database access control
- [ ] Audit log database
- [ ] Backup otomatis

### 4. Backup & Recovery

- [ ] Backup harian
- [ ] Backup multi-location (on-site & off-site)
- [ ] Backup terenkripsi
- [ ] Test restore secara berkala

### 5. Datacenter & DRC

- [ ] Data center redundancy
- [ ] Failover otomatis
- [ ] DR site beda lokasi (>= 35 km)
- [ ] Replikasi real-time

### 6. Cloud Security

- [ ] IAM (identity & access management)
- [ ] CSPM (cloud posture monitoring)
- [ ] CASB (cloud access control)
- [ ] Secret management (Vault, etc.)

### 7. Monitoring & Detection

- [ ] Implement SIEM
- [ ] Real-time alerting
- [ ] Integrasi logs (app + infra)
- [ ] Gunakan AI/ML untuk anomaly detection

### 8. Vulnerability & Testing

- [ ] Vulnerability scanning rutin
- [ ] Pentest (minimal tahunan)
- [ ] Red teaming (advanced)
- [ ] Patch vulnerability cepat

### 9. Incident Response

- [ ] Incident Response Plan (IRP)
- [ ] Tim khusus (security + legal + PR)
- [ ] SOP:
  - [ ] detect
  - [ ] contain
  - [ ] eradicate
  - [ ] recover
- [ ] Drill / simulasi insiden

### 10. Business Continuity

- [ ] BCP (Business Continuity Plan)
- [ ] Disaster Recovery Plan
- [ ] SLA recovery (RTO/RPO)
- [ ] Testing berkala

### 11. Compliance & Governance

- [ ] Compliance (UU PDP, OJK)
- [ ] Audit internal & eksternal
- [ ] Vendor security assessment
- [ ] Risk register & tracking

## Referensi

- [OJK POJK 11/POJK.03/2022 - Penyelenggaraan Teknologi Informasi oleh Bank Umum](https://www.ojk.go.id/id/regulasi/Pages/Penyelenggaraan-Teknologi-Informasi-Oleh-Bank-Umum.aspx)
- [OJK SEOJK 29/SEOJK.03/2022 - Ketahanan dan Keamanan Siber bagi Bank Umum](https://www.ojk.go.id/id/regulasi/Pages/Ketahanan-dan-Keamanan-Siber-Bagi-Bank-Umum.aspx)
- [OJK POJK 21/2023 - Layanan Digital oleh Bank Umum](https://www.ojk.go.id/id/regulasi/Pages/Layanan-Digital-oleh-Bank-Umum.aspx)
- [OJK POJK 3/2024 - Penyelenggaraan Inovasi Teknologi Sektor Keuangan (ITSK)](https://www.ojk.go.id/id/regulasi/Documents/Pages/POJK-3-2024-Penyelenggaraan-Inovasi-Teknologi-Sektor-Keuangan/Abstrak%20POJK%203%20Tahun%202024%20Penyelenggaraan%20Inovasi%20Teknologi%20Sektor%20Keuangan.pdf)
- [OJK Pedoman Keamanan Siber bagi Penyelenggara Inovasi Teknologi Sektor Keuangan (ITSK)](https://www.ojk.go.id/id/berita-dan-kegiatan/publikasi/Pages/Pedoman-Keamanan-Siber-Bagi-Penyelenggara-Inovasi-Teknologi-Sektor-Keuangan-ITSK.aspx)
- [UU No. 27 Tahun 2022 - Pelindungan Data Pribadi](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10:2021](https://owasp.org/Top10/2021/)
- [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [NIST SP 800-63B - Digital Identity Guidelines: Authentication and Lifecycle Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-61 Rev. 3 - Incident Response Recommendations and Considerations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls/v8-1)
