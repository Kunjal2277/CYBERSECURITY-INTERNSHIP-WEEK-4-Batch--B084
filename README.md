# CYBERSECURITY-INTERNSHIP-WEEK-4-Batch--B084
End to end web penetration testing report for Mediroza General Hospital (Network Walks internship,covering recon,auth bypass,hash cracking , metadata extraction and remediation 




# Mediroza General Hospital — Web Application & Reconnaissance Pentest

**Program:** Networkwalks Cybersecurity Internship — Batch B084 (Week 4)  
**Target:** `https://medirozahospital.com` (Authorized Lab Environment)  
**Author:** Kunjal  | https://www.linkedin.com/in/kunjal-g-188833375

## Executive Summary

This repository documents an end-to-end penetration test conducted during Week 4 of the Networkwalks Cybersecurity Internship against the authorized **Mediroza General Hospital** training target (`https://medirozahospital.com`). The assessment followed a structured four-milestone progression—moving from reconnaissance and authentication bypass to cryptographic hash cracking, metadata correlation, exposed database backup analysis, and prioritized remediation.

> **Authorization & Ethics:** This project was executed strictly for educational purposes inside an authorized training environment provided by Networkwalks. Do not run these techniques against systems without explicit written authorization.

---

## Attack Chain & Methodology Overview

1. **Milestone 1 — Initial Access:** Discovered restricted paths in `robots.txt`, confirmed username enumeration, triggered a MySQL syntax error via a single quote (`'`), and bypassed login authentication (`admin' --`) to reach three patient PDF reports (`patient_report_1.pdf`–`patient_report_3.pdf`).
2. **Milestone 2 — Cracking Encryption:** Extracted PDF hashes (`$pdf$...`) using the Networkwalks Hash Calculator, cracked reports 1 and 2 with the built-in wordlist, cracked report 3 (`!@#$%^&`) with the JTR wordlist, and decrypted a working copy (`report3_open.pdf`) using `qpdf`.
3. **Milestone 3 — Deep Reconnaissance & Correlation:** Extracted metadata from `report3_open.pdf` using `exiftool`, revealing `Author: j.malik` and a comment referencing a database backup moved to `/old/` before migration. Confirmed `/old/` from `robots.txt`, accessed directory listing, downloaded `mediroza_db_backup_2019.sql`, extracted staff and shareholder tables, and linked `j.malik` to IT Systems Administrator **Jameel Malik**.
4. **Milestone 4 — Findings & Remediation:** Consolidated seven findings across Medium, High, and Critical severities with actionable engineering fixes.

---

## Step-by-Step Walkthrough

### Milestone 1: Initial Access
- **Reconnaissance (`robots.txt`):** Checked `https://medirozahospital.com/robots.txt` via `curl`, identifying `/patient/`, `/staff/`, and `/old/`.
- **Login Discovery & Enumeration:** Navigated to `/patient/login.php`. Testing `bob` returned `Username not found`, whereas testing `admin` returned `Incorrect password`, confirming a valid account.
- **SQL Injection & Authentication Bypass:** Submitting `admin'` produced a `mysqli_query()` MySQL syntax error. Using `admin' --` with an arbitrary password bypassed authentication and exposed `patient_report_1.pdf`, `patient_report_2.pdf`, and `patient_report_3.pdf`.

### Milestone 2: Crack the Encryption
- **Hash Extraction:** Generated PDF password hashes (`$pdf$...`) via the Networkwalks Hash Calculator.
- **Wordlist Cracking:** Cracked `patient_report_1.pdf` (`123456`) and `patient_report_2.pdf` (`password`) using the built-in common password list. Because report 3 was not in the small list, ran the JTR wordlist to recover `!@#$%^&`.
- **Decryption for Analysis:** Unlocked a clean copy for metadata inspection:
  ```bash
  qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
  ```

### Milestone 3: Deep Reconnaissance
- **Metadata Extraction:** Ran `exiftool report3_open.pdf`, uncovering:
  - `Author`: `j.malik`
  - `Comments`: `DB backup moved to /old before site migration, do not delete`
- **Backup Discovery & Data Review:** Correlated `/old/` with earlier `robots.txt` findings, accessed the directory listing at `https://medirozahospital.com/old/`, downloaded `mediroza_db_backup_2019.sql` via `wget`, and reviewed the `staff` and `shareholders` `INSERT` statements.
- **Threat Trail Correlation:** Matched `j.malik` in the PDF metadata to **Jameel Malik** in the `staff` table (IT Systems Administrator), tying the initial portal compromise to an exposed legacy database backup.

---

## Findings Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | `patient/login.php` | Medium |
| 2 | SQL injection login bypass | `patient/login.php` | Critical |
| 3 | Encrypted PDFs accessible after login bypass | `patient/reports/` | High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `old/` | Critical |
| 7 | Confidential staff salaries and shareholder data in plain text | `old/mediroza_db_backup_2019.sql` | Critical |

---

## Remediation Recommendations

- **Authentication Errors:** Return a uniform, generic error message for invalid credentials so attackers cannot enumerate valid usernames.
- **SQL Injection:** Replace dynamic string concatenation with parameterized queries / prepared statements and validate inputs server-side.
- **Document Access & Encryption:** Move sensitive files outside the public web root, enforce session/role authorization checks, and use strong, unique passwords or controlled authenticated downloads.
- **Metadata Hygiene:** Strip author and comment metadata prior to distribution using `exiftool -all filename.pdf`.
- **Backup & Server Hardening:** Disable directory listing across web directories, remove legacy backups from public web paths, and store backups securely off the web root.

---

## Tools & Skills Demonstrated
`curl`, `qpdf`, `exiftool`, `wget`, hash extraction & wordlist cracking, SQL injection & authentication bypass analysis, OSINT/metadata correlation, vulnerability risk rating, and security remediation reporting.
