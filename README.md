# Mediroza General Hospital – Penetration Testing Report

![Cybersecurity](https://img.shields.io/badge/Project-Penetration%20Testing-red)
![Type](https://img.shields.io/badge/Test-Black--Box-blue)
![Environment](https://img.shields.io/badge/Environment-Authorized%20Lab-green)
![Week](https://img.shields.io/badge/Internship-Week%2004-orange)

## Project Overview

This repository documents the activities performed during **Week 4 of my Cybersecurity & Ethical Hacking Internship at Networkwalks**.

The project involved an authorized black-box penetration test against the web infrastructure of the Mediroza Hospital within an educational cybersecurity laboratory environment.

The purpose of the assessment was to identify security weaknesses, demonstrate their potential impact, and document the findings professionally.

---

## Penetration Testing Report

[Download Report (PDF)](https://github.com/sabafatimaa/NETWORKWALKS-B084-WEEK4-PENETRATION-TESTING-PROJECT/blob/main/Mediroza_Penetration_Test_Report.pdf)

## Objectives

The main objectives of this assessment were:

- Perform reconnaissance against the authorized target.
- Identify exposed application entry points.
- Test the patient portal authentication mechanism.
- Identify SQL injection vulnerabilities.
- Demonstrate the impact of unauthorized authentication bypass.
- Identify exposed patient report files.
- Assess the security of encrypted PDF documents.
- Analyze an exposed database backup.
- Identify confidential employee and corporate information.
- Document vulnerabilities and provide remediation recommendations.

---

## Scope

| Detail | Information |
|---|---|
| Target |[REDACTED] Hospital Web Infrastructure |
| Assessment Type | Black-box Penetration Test |
| Duration | 3 Days |
| Internship | Cybersecurity & Ethical Hacking |
| Week | 04 |
| Organization | Networkwalks |
| Environment | Authorized Educational Laboratory |

---

## Tools & Technologies

The following tools and techniques were used during the assessment:

| Tool / Technique | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| Gobuster | Directory and resource enumeration |
| Firefox | Manual web application testing |
| cURL | HTTP request testing |
| Networkwalks Hash Calculator | Hash analysis |
| Networkwalks Password Cracker | Dictionary/password testing |
| SQL Injection | Authentication security testing |

---

## Assessment Activities

### 1. Patient Portal Assessment

The patient portal was assessed for authentication vulnerabilities.

During testing, an SQL injection vulnerability was identified in the login functionality. The vulnerability allowed authentication controls to be bypassed in the authorized laboratory environment.

The finding demonstrated the potential for unauthorized access to patient-related resources.

### 2. Patient Report Exposure

Following authorized access to the patient portal, patient report resources were identified.

Three PDF reports were discovered during the assessment.

### 3. PDF Security Assessment

The discovered PDF files were assessed to determine whether their encryption could withstand password-based attacks.

PDF hashes were extracted using `Hash Calculator` and tested using password-cracking tools with appropriate wordlists.

The assessment demonstrated that weak PDF passwords can significantly reduce the protection provided by document encryption.

### 4. Database Backup Assessment

A database backup file was identified during the assessment.

The backup contained sensitive organizational information, including employee salary information and shareholder records.

---

## Key Findings

| # | Finding | Severity | Potential Impact |
|---|---|---|---|
| 1 | SQL Injection in Patient Portal |  Critical | Authentication bypass and unauthorized data access |
| 2 | Weak PDF Encryption |  High | Unauthorized decryption of protected documents |
| 3 | Employee Salary Data Exposure |  High | Confidential HR information disclosure |
| 4 | Shareholder Data Exposure |  Medium | Disclosure of corporate ownership information |

---

## Finding 1 – SQL Injection

### Description

The patient portal authentication mechanism was vulnerable to SQL injection.

An attacker could manipulate the application's SQL query through user-controlled input and potentially bypass authentication.

### Impact

Successful exploitation could result in:

- Unauthorized authentication
- Access to patient resources
- Exposure of confidential information
- Potential database manipulation depending on application privileges

### Root Cause

The application appears to process user input without sufficient protection against SQL injection.

### Recommendation

Implement:

- Parameterized queries
- Prepared statements
- Server-side input validation
- Proper error handling
- Least-privilege database accounts
- Regular secure code reviews

---

## Finding 2 – Weak PDF Encryption

### Description

Patient PDF documents were protected using passwords that were susceptible to dictionary/password attacks.

### Impact

Weak document passwords can allow unauthorized users to decrypt confidential files.

### Recommendation

Organizations should:

- Use strong randomly generated passwords.
- Avoid dictionary words and predictable patterns.
- Use modern PDF encryption.
- Protect encryption keys separately.
- Apply appropriate access controls to sensitive documents.

---

## Finding 3 – Employee Salary Data Exposure

### Description

An exposed database backup contained confidential employee salary information.

### Impact

Exposure of salary information could result in:

- Privacy violations
- Employee targeting
- Social engineering opportunities
- Reputational damage
- Regulatory or compliance concerns

### Recommendation

- Restrict access to database backups.
- Never store backups in publicly accessible web directories.
- Encrypt sensitive backups.
- Apply strict file permissions.
- Implement backup access monitoring.
- Remove unnecessary sensitive information from backups.

---

## Finding 4 – Shareholder Data Exposure

### Description

The database backup contained shareholder information.

### Impact

Unauthorized disclosure could reveal sensitive corporate ownership information.

### Recommendation

- Restrict database backup access.
- Apply encryption at rest.
- Implement strong access controls.
- Monitor access to sensitive corporate records.
- Follow secure backup retention procedures.

---

## Remediation Plan

### Immediate Actions

- Fix SQL injection vulnerabilities using parameterized queries.
- Remove sensitive files from publicly accessible directories.
- Restrict access to database backups.
- Replace weak PDF passwords.
- Review authorization controls.

### Short-Term Actions

- Conduct a complete authentication code review.
- Review all application endpoints for authorization issues.
- Update WordPress and installed plugins where applicable.
- Implement secure backup storage.
- Perform vulnerability scanning.

### Long-Term Actions

- Conduct regular penetration tests.
- Implement secure software development practices.
- Provide cybersecurity awareness training.
- Deploy a Web Application Firewall where appropriate.
- Implement centralized security monitoring.
- Establish a formal vulnerability-management process.

---

## Assessment Summary

The assessment identified multiple security weaknesses within the authorized testing environment.

The most significant finding was an SQL injection vulnerability in the patient portal authentication mechanism. This demonstrated that insufficient input validation could allow authentication controls to be bypassed.

The assessment also identified confidential PDF documents protected by weak passwords. Password-security testing demonstrated that weak and predictable passwords can significantly reduce the effectiveness of document protection.

An exposed database backup was also identified. The backup contained sensitive organizational information, including employee salary information and shareholder records.

These findings demonstrate the importance of secure authentication, proper access control, strong document protection, and secure backup management.

---

## Overall Recommendations

The following security improvements are recommended:

1. Use parameterized queries and prepared statements throughout the application.
2. Implement strong server-side input validation.
3. Review authentication and authorization mechanisms.
4. Remove sensitive files and database backups from publicly accessible directories.
5. Use strong, randomly generated passwords for protected documents.
6. Encrypt sensitive database backups and restrict access to them.
7. Apply appropriate file and directory permissions.
8. Keep WordPress, plugins, and application components updated where applicable.
9. Perform regular vulnerability assessments and penetration tests.
10. Establish secure development and vulnerability-management processes.
11. Provide cybersecurity awareness and secure coding training to developers.
12. Implement monitoring and alerting for access to sensitive resources.

---

#  Author

**Saba Fatima**

LinkedIn: [https://www.linkedin.com/in/sabafatimamin/](https://www.linkedin.com/in/sabafatimamin/)

---
