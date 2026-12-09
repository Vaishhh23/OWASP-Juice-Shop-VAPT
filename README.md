

# 🛡️ OWASP Juice Shop - Web Application Penetration Test (VAPT)

## 📌 Project Overview
This repository contains the findings, proof-of-concept (PoC) screenshots, and the final professional VAPT (Vulnerability Assessment and Penetration Testing) report for a black-box penetration test conducted on **OWASP Juice Shop**. 

OWASP Juice Shop is an intentionally vulnerable web application. The goal of this project was to simulate a real-world security assessment by identifying, exploiting, and documenting vulnerabilities from the OWASP Top 10.

## 🛠️ Tools & Technologies Used
*   **Target:** OWASP Juice Shop (Docker deployment on `127.0.0.1:3000`)
*   **OS:** Kali Linux
*   **Testing Tools:** Burp Suite (Proxy, Repeater), OWASP ZAP
*   **Scoring:** FIRST CVSS 3.1 Calculator

## 🚨 Key Findings Summary
A total of **10 vulnerabilities** were identified and documented. Below are the most critical findings:

| ID | Vulnerability | Severity | CVSS Score |
| :--- | :--- | :--- | :--- |
| 01 | **SQL Injection** (Authentication Bypass) | 🔴 Critical | 9.8 |
| 02 | **Mass Assignment** (Admin Registration Bypass) | 🔴 Critical | 9.8 |
| 03 | **SQL Injection** (Search Bar) | 🔴 Critical | 9.8 |
| 04 | **Broken Access Control** (Exposed `/api/Users`) | 🟠 High | 7.5 |
| 05 | **Sensitive Data Exposure** (Exposed `/ftp` Directory) | 🟠 High | 7.5 |
| 06 | **Poison Null Byte** (Bypassing file upload restrictions) | 🟠 High | 7.5 |
| 07 | **Weak Password Reset** (OSINT Exploitation) | 🟠 High | 8.8 |
| 08 | **Broken Access Control** (IDOR on Shopping Cart) | 🟡 Medium | 6.5 |
| 09 | **Cross-Site Scripting (XSS)** | 🟡 Medium | 6.1 |
| 10 | **Error Handling** (Stack Trace Disclosure) | 🟡 Medium | 5.3 |

---

## 🖼️ Proof of Concept (PoC) Screenshots

### 1. Mass Assignment (Admin Registration)
*By adding `"role":"admin"` to the registration request, a standard user can create an administrator account.*
![Admin Registration](./admin-registration.png)

### 2. Broken Access Control (Basket IDOR)
*Changing the basket ID from `1` to `2` allows an attacker to view another user's shopping cart.*
![Basket IDOR](./basket-idor.png)

### 3. Exposed User API (`/api/Users`)
*Any authenticated user can query the `/api/Users` endpoint to dump the entire user database, including emails and password hashes.*
![API Users Dump](./api-users.png)

### 4. Forgotten Developer Backup
*Accessing a forgotten backup file left on the server.*
![Developer Backup Banner](./forgotten-backup.png)

### 5. Weak Password Reset (OSINT)
*Resetting the password of a privileged user by guessing the security question answer via OSINT.*
![Password Reset OSINT](./password-reset.png)

### 6. Poison Null Byte Bypass
*Bypassing the file extension filter (`403 Error`) using a Poison Null Byte (`%2500.md`).*
![Poison Null Byte Banner](./poison-null-byte.png)

### 7. Error Handling / Stack Trace
*The server reveals internal directory structures and framework versions (Express) when an invalid file is requested.*
![Stack Trace Error](./stack-trace.png)

### 8. Sensitive Data Exposure (Confidential Document)
*Accessing confidential business documents (e.g., `acquisitions.md`) directly from the `/ftp` directory.*
![Confidential Document](./confidential-doc.png)

### 9. SQL Injection (Authentication Bypass)
*Bypassing the login mechanism using the payload `' OR 1=1--`, resulting in a valid admin token.*
![SQLi Login](./sqli-login.png)

### 10. SQL Injection (Search Bar)
*Using a `UNION SELECT` payload to extract database information via the search bar.*
![SQLi Search](./sqli-search.png)

### 11. Cross-Site Scripting (XSS)
*Injecting an iframe payload into the search bar to execute arbitrary JavaScript.*
![XSS Alert](./xss-popup.png)

---

## 📄 The VAPT Report
A full, professional penetration testing report is available in this repository. 

The report includes:
*   Executive Summary
*   Scope & Methodology
*   Detailed Findings with CVSS 3.1 scoring
*   Step-by-step Reproduction Steps
*   Remediation Advice for Developers

👉 **[Click here to view the full report](./REPORT_NAME.pdf)** 

## ⚠️ Disclaimer
This penetration test was conducted in a strictly controlled, local environment (localhost) against a deliberately vulnerable application for educational purposes. No unauthorized systems were targeted. 
