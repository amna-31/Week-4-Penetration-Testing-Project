# Penetration Testing Report — Mediroza General Hospital

**Prepared by:** Networkwalks Trainee Pentester (Batch B082)
**Engagement Type:** Black-box Web Application Penetration Test
**Target:** `https://medirozahospital.com`
**Duration:** 5 Days
**Status:** Completed — All milestones achieved

> ⚠️ **Disclaimer:** This engagement was conducted in a controlled training environment under explicit written authorisation from Networkwalks. All techniques described below were performed against a sanctioned lab target only and must never be applied to any system without the owner's explicit written permission.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope and Methodology](#2-scope-and-methodology)
3. [Findings and Proof of Exploitation](#3-findings-and-proof-of-exploitation)
4. [Risk Rating Summary](#4-risk-rating-summary)
5. [Recommendations and Remediation](#5-recommendations-and-remediation)
6. [Conclusion](#6-conclusion)

---

## 1. Executive Summary

A black-box penetration test was carried out against Mediroza General Hospital's patient portal (`medirozahospital.com`) to assess the security posture of its public-facing web infrastructure. The assessment uncovered a **critical attack chain** beginning with basic reconnaissance and ending in full disclosure of confidential patient records, staff salary data, and shareholder information.

The root cause of the engagement's most severe findings was a **SQL injection vulnerability in the patient login form**, which allowed complete authentication bypass without valid credentials. From there, metadata left in a downloaded PDF led to the discovery of a **forgotten, publicly accessible database backup** containing sensitive HR and financial records.

**Key statistics:**

| Metric | Value |
|---|---|
| Total vulnerabilities identified | 7 |
| Critical severity | 3 |
| High severity | 2 |
| Medium severity | 2 |
| Overall risk to client | **Critical** |

Immediate remediation is recommended, particularly for the SQL injection vulnerability and the exposed backup directory, as both provide direct, unauthenticated access to confidential patient and employee data.

---

## 2. Scope and Methodology

### Scope
- **In scope:** `https://medirozahospital.com` and its subdirectories
- **Out of scope:** Social engineering, denial-of-service testing, any system outside the target domain

### Methodology
The test followed a standard black-box methodology across four phases:

1. **Reconnaissance** — passive and active information gathering on the target (`robots.txt`, directory structure, login behaviour)
2. **Vulnerability Identification** — analysis of authentication mechanisms and input handling
3. **Exploitation** — proof-of-concept exploitation to confirm real-world impact
4. **Post-Exploitation Analysis** — metadata and file analysis to uncover secondary exposures

### Tools Used

| Tool | Purpose |
|---|---|
| `curl` | Fetching `robots.txt` and raw HTTP responses |
| `pdf2john.py` | Extracting crackable hashes from password-protected PDFs |
| John the Ripper | Dictionary attacks against PDF hashes (`rockyou.txt` and extended JTR wordlist) |
| `qpdf` | Removing password encryption from cracked PDFs |
| `exiftool` | Extracting file metadata |
| `wget` | Retrieving exposed backup file |
| ChatGPT | Parsing and tabulating raw SQL dump data |

### Limitations
Testing was limited to the web application layer; no network-level or infrastructure testing was performed. The engagement window was 5 days, which may not capture all possible vulnerabilities.

---

## 3. Findings and Proof of Exploitation

### Finding 1 — Username Enumeration *(Medium)*

**Location:** `patient/login.php`

The login form returned different error messages depending on whether the submitted username existed, allowing an attacker to enumerate valid accounts.

- Invalid username (`bob`) → `"Username not found"`
- Valid username (`admin`) → `"Incorrect password"`

| Invalid username | Valid username |
|---|---|
| ![Username not found](images/02-username-enumeration-invalid.png) | ![Incorrect password](images/03-username-enumeration-valid.png) |

**Impact:** Allows attackers to build a list of valid usernames to target with credential stuffing or brute-force attacks.

---

### Finding 2 — SQL Injection (Authentication Bypass) *(Critical)*

**Location:** `patient/login.php`

The login form passed user input directly into a SQL query without sanitisation. Submitting a single quote (`'`) in the username field returned a raw MySQL syntax error, confirming the field was injectable.

![SQL error](images/04-sql-injection-error.png)

Using the classic authentication-bypass payload `admin' --` in the username field, authentication was bypassed entirely, logging in as `admin` without needing a valid password.

![Admin access gained](images/05-sql-injection-login-bypass.png)

**Impact:** Complete authentication bypass. Any unauthenticated user could gain full access to the patient portal and all associated records — this is the single most severe finding in the engagement.

---

### Finding 3 — Exposed Patient Records via Reconnaissance *(High)*

**Location:** `robots.txt`, `/patient/` directory

The `robots.txt` file — intended to guide search engine crawlers — inadvertently disclosed the existence of sensitive, non-public directories:

```
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

![robots.txt disclosure](images/01-robots-txt-disclosure.png)

**Impact:** Directory names intended to be "hidden" from search engines were trivially discoverable by any attacker, directly pointing to sensitive areas of the application, including the backup folder exploited in Finding 6.

---

### Finding 4 — Weak Password-Protected PDFs *(High)*

**Location:** `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf`

After bypassing authentication, three encrypted patient lab reports were downloaded from the portal. Hashes were extracted from each file using `pdf2john.py` and cracked with John the Ripper. All three were protected with weak, dictionary-crackable passwords:

| File | Password | Wordlist Required |
|---|---|---|
| `patient_report_1.pdf` | `123456` | `rockyou.txt` |
| `patient_report_2.pdf` | `password` | `rockyou.txt` |
| `patient_report_3.pdf` | `!@#$%^&` | Extended JTR wordlist |

![John the Ripper cracking results](images/06-john-the-ripper-cracking.png)

The cracked passwords were then used with `qpdf` to produce clean, decrypted copies for further analysis:

![qpdf decryption](images/07-qpdf-decryption.png)

**Impact:** Patient-identifiable lab/pathology data was fully exposed once weak passwords were cracked using freely available tools and wordlists.

---

### Finding 5 — Sensitive Metadata Leakage in PDF *(Medium)*

**Location:** `patient_report_3.pdf`

Metadata extraction on the decrypted file revealed an internal comment left by hospital IT staff, disclosing the existence of a forgotten backup location:

```
Author   : j.malik
Comments : DB backup moved to /old before site migration, do not delete
```

![PDF metadata disclosure](images/08-exiftool-metadata.png)

**Impact:** Internal operational notes not intended for external parties were exposed via file metadata, directly leading to discovery of Finding 6.

---

### Finding 6 — Exposed Database Backup via Directory Listing *(Critical)*

**Location:** `/old/`

Combining the `robots.txt` disclosure (Finding 3) and the PDF metadata clue (Finding 5), the `/old/` directory was accessed directly. Directory listing was misconfigured and enabled, exposing a full database backup file.

![Directory listing enabled](images/09-directory-listing-exposed.png)

File retrieved: `mediroza_db_backup_2019.sql`

![Database backup contents](images/10-database-backup-contents.png)

**Impact:** A complete, unauthenticated, publicly downloadable copy of the hospital's internal database backup — containing staff and shareholder tables — was accessible to anyone who discovered the URL.

---

### Finding 7 — Confidential Staff Salary & Shareholder Data Exposure *(Critical)*

**Location:** `old/mediroza_db_backup_2019.sql`

The exposed SQL backup contained a `staff` table with full names, job titles, departments, national ID numbers, contact details, and monthly salaries in plain text, as well as a `shareholders` table with ownership details. Analysis of the data also confirmed that `j.malik` — the author referenced in the PDF metadata (Finding 5) — is the hospital's IT Systems Administrator, completing the exposure chain from PDF metadata to a named individual with access to the backup.

**Impact:** Severe breach of employee privacy (PII, national ID numbers, salary data) and confidential corporate ownership information — a significant regulatory and reputational risk for the client.

---

## 4. Risk Rating Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration | `patient/login.php` | Medium |
| 2 | SQL injection — authentication bypass | `patient/login.php` | **Critical** |
| 3 | Sensitive directories disclosed via `robots.txt` | `robots.txt` | High |
| 4 | Weak, crackable PDF passwords | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF | `patient_report_3.pdf` | Medium |
| 6 | Directory listing enabled on backup folder | `/old/` | **Critical** |
| 7 | Confidential staff & shareholder data exposed in plaintext | `old/mediroza_db_backup_2019.sql` | **Critical** |

**Risk rating justification:**
- **Critical** — Directly exposes confidential data or grants unauthorized access with no further action required by an attacker.
- **High** — Leads to significant data exposure but requires an additional step (e.g. password cracking) to fully exploit.
- **Medium** — Provides reconnaissance value or minor information disclosure that supports further attacks but does not directly expose sensitive data on its own.

---

## 5. Recommendations and Remediation

| Finding | Recommendation |
|---|---|
| Username enumeration | Return an identical, generic error message (e.g. *"Invalid username or password"*) regardless of which field is incorrect. |
| SQL injection | Replace raw SQL string concatenation with **parameterised queries / prepared statements**. Apply input validation and a Web Application Firewall (WAF) as defence-in-depth. |
| `robots.txt` disclosure | Do not rely on `robots.txt` to hide sensitive paths — it is publicly readable. Protect sensitive directories with proper authentication instead. |
| Weak PDF passwords | Enforce strong, unique, randomly generated passwords per file, or move away from password-based PDF protection toward proper access-controlled storage outside the web root. |
| PDF metadata leakage | Strip metadata from all patient-facing documents before distribution (e.g. `exiftool -all= filename.pdf`). |
| Directory listing enabled | Disable directory listing/indexing on the web server for all directories. |
| Exposed backup file | Remove the backup immediately. Never store database backups inside a publicly accessible web directory — use secure, access-controlled offline/offsite backup storage. |

**Priority order for remediation:**
1. Fix SQL injection (Critical — enables full compromise)
2. Remove exposed backup file and disable directory listing (Critical)
3. Rotate/encrypt affected patient and staff data, notify affected parties per applicable data protection regulations
4. Address remaining medium/high findings (metadata stripping, password policy, error message handling)

---

## 6. Conclusion

This engagement demonstrates a complete attack chain — from a simple `robots.txt` reconnaissance finding, through a critical SQL injection authentication bypass, to full disclosure of confidential patient, staff, and shareholder data via a forgotten backup file. No single fix would have prevented the full chain; this highlights the importance of **defence-in-depth**: secure coding practices, proper access controls, and routine infrastructure hygiene (such as removing forgotten backup files) are all necessary to protect sensitive healthcare data.

---

*This report was produced as part of a Networkwalks training engagement for educational purposes. The target was a sanctioned lab environment. These techniques must never be applied to any system without explicit written authorisation from the system owner.*
