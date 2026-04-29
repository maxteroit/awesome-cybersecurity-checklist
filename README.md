# Awesome Basic Cybersecurity Checklist

Language: **English** | [Bahasa Indonesia](README.id.md)

## Table of Contents

- [Code Checklist](#a-code-checklist)
- [Infrastructure / DevOps Checklist](#b-infrastructure--devops-checklist)
- [References](#references)

## A. Code Checklist

### 1. Authentication & Access

- [ ] Implement MFA (multi-factor authentication)
- [ ] Use RBAC (role-based access control)
- [ ] Apply the least privilege principle
- [ ] Session timeout + secure session token
- [ ] Rate limit login attempts (anti brute force)

### 2. Password Security

- [ ] Hash passwords using:
  - [ ] bcrypt / Argon2 / PBKDF2
- [ ] Use salt
- [ ] Do not store plaintext passwords
- [ ] Password policy:
  - [ ] min length
  - [ ] uppercase/lowercase
  - [ ] number + symbol
- [ ] Secure reset password (token + expiry)

### 3. Data Encryption

- [ ] Data at rest -> AES-128 / AES-256
- [ ] Data in transit -> TLS 1.2+
- [ ] Implement HTTPS + HSTS
- [ ] Use end-to-end encryption for sensitive data
- [ ] Secure key management (rotation, storage)

### 4. Secure Coding

- [ ] Input validation (anti injection)
- [ ] Output encoding (anti XSS)
- [ ] CSRF protection
- [ ] Use official and updated libraries
- [ ] No hardcoded secrets

### 5. Logging & Monitoring

- [ ] Log all important activities:
  - [ ] login
  - [ ] transaction
  - [ ] data access
- [ ] Do not log sensitive data
- [ ] Integrate with SIEM
- [ ] Alert for anomalous activity

### 6. API Security

- [ ] Use OAuth2 / JWT
- [ ] API rate limiting
- [ ] API gateway protection
- [ ] Validate all requests

### 7. SDLC Security

- [ ] SAST (Static code scan)
- [ ] DAST (runtime testing)
- [ ] Dependency vulnerability scanning
- [ ] Security review before deployment

## B. Infrastructure / DevOps Checklist

### 1. Network Security

- [ ] Firewall (network + application)
- [ ] IDS / IPS
- [ ] Network segregation (prod, staging, dev)
- [ ] WAF for web applications

### 2. Endpoint & Server

- [ ] Antivirus / anti-malware
- [ ] EDR (endpoint detection & response)
- [ ] Automated patch management
- [ ] OS & container hardening

### 3. Data Storage & Database

- [ ] Encryption at rest
- [ ] Database access control
- [ ] Database audit log
- [ ] Automated backup

### 4. Backup & Recovery

- [ ] Daily backup
- [ ] Multi-location backup (on-site & off-site)
- [ ] Encrypted backup
- [ ] Periodic restore test

### 5. Datacenter & DRC

- [ ] Data center redundancy
- [ ] Automated failover
- [ ] DR site in a different location (>= 35 km)
- [ ] Real-time replication

### 6. Cloud Security

- [ ] IAM (identity & access management)
- [ ] CSPM (cloud posture monitoring)
- [ ] CASB (cloud access control)
- [ ] Secret management (Vault, etc.)

### 7. Monitoring & Detection

- [ ] Implement SIEM
- [ ] Real-time alerting
- [ ] Log integration (app + infra)
- [ ] Use AI/ML for anomaly detection

### 8. Vulnerability & Testing

- [ ] Routine vulnerability scanning
- [ ] Pentest (at least annually)
- [ ] Red teaming (advanced)
- [ ] Fast vulnerability patching

### 9. Incident Response

- [ ] Incident Response Plan (IRP)
- [ ] Dedicated team (security + legal + PR)
- [ ] SOP:
  - [ ] detect
  - [ ] contain
  - [ ] eradicate
  - [ ] recover
- [ ] Incident drill / simulation

### 10. Business Continuity

- [ ] BCP (Business Continuity Plan)
- [ ] Disaster Recovery Plan
- [ ] Recovery SLA (RTO/RPO)
- [ ] Periodic testing

### 11. Compliance & Governance

- [ ] Compliance (UU PDP, OJK)
- [ ] Internal & external audit
- [ ] Vendor security assessment
- [ ] Risk register & tracking

## References

- [OJK POJK 11/POJK.03/2022 - Information Technology Implementation by Commercial Banks](https://www.ojk.go.id/id/regulasi/Pages/Penyelenggaraan-Teknologi-Informasi-Oleh-Bank-Umum.aspx)
- [OJK SEOJK 29/SEOJK.03/2022 - Cyber Resilience and Security for Commercial Banks](https://www.ojk.go.id/id/regulasi/Pages/Ketahanan-dan-Keamanan-Siber-Bagi-Bank-Umum.aspx)
- [OJK POJK 21/2023 - Digital Services by Commercial Banks](https://www.ojk.go.id/id/regulasi/Pages/Layanan-Digital-oleh-Bank-Umum.aspx)
- [OJK POJK 3/2024 - Financial Sector Technology Innovation Implementation (ITSK)](https://www.ojk.go.id/id/regulasi/Documents/Pages/POJK-3-2024-Penyelenggaraan-Inovasi-Teknologi-Sektor-Keuangan/Abstrak%20POJK%203%20Tahun%202024%20Penyelenggaraan%20Inovasi%20Teknologi%20Sektor%20Keuangan.pdf)
- [OJK Cybersecurity Guidelines for Financial Sector Technology Innovation Providers (ITSK)](https://www.ojk.go.id/id/berita-dan-kegiatan/publikasi/Pages/Pedoman-Keamanan-Siber-Bagi-Penyelenggara-Inovasi-Teknologi-Sektor-Keuangan-ITSK.aspx)
- [Law No. 27 of 2022 - Personal Data Protection](https://peraturan.bpk.go.id/Details/229798/uu-no-27-tahun-2022)
- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Top 10:2021](https://owasp.org/Top10/2021/)
- [OWASP API Security Top 10:2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [NIST Cybersecurity Framework (CSF) 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20)
- [NIST SP 800-63B - Digital Identity Guidelines: Authentication and Lifecycle Management](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [NIST SP 800-61 Rev. 3 - Incident Response Recommendations and Considerations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls/v8-1)
