# 🛡️ OWASP Juice Shop - Web Application Penetration Test (VAPT)

## 📌 Project Overview
This repository contains the findings, proof-of-concept (PoC) screenshots, and the final professional VAPT (Vulnerability Assessment and Penetration Testing) report for a black-box penetration test conducted on **OWASP Juice Shop**. 

OWASP Juice Shop is an intentionally vulnerable web application. The goal of this project was to simulate a real-world security assessment by identifying, exploiting, and documenting vulnerabilities from the OWASP Top 10.

## 🛠️ Tools & Technologies Used
*   **Target:** OWASP Juice Shop (Docker deployment on `127.0.0.1:3000`)
*   **OS:** Kali Linux
*   **Testing Tools:** Burp Suite (Proxy, Repeater, Intruder), OWASP ZAP
*   **Scoring:** FIRST CVSS 3.1 Calculator
*   **Documentation:** Markdown, PDF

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

## 🖼️ Proof of Concept (PoC) Screenshots
*(Click on the images to view them in full size)*

### 1. SQL Injection (Login Bypass)
*Payload used: `' OR 1=1--`*
![SQLi Login](./SQL)

### 2. Mass Assignment (Admin Registration)
*Payload used: `"role":"admin"` added to the registration JSON body.*
![Mass Assignment](./screenshots/03-mass-assignment.png)

### 3. Exposed User API
*Bypassing access control to dump all user emails and password hashes.*
![API Users](./screenshots/04-api-users.png)

*(Add the rest of your screenshots following the same format above)*

## 📄 The VAPT Report
A full, professional penetration testing report is available in the `report/` directory. 

The report includes:
*   Executive Summary
*   Scope & Methodology
*   Detailed Findings with CVSS 3.1 scoring
*   Step-by-step Reproduction Steps
*   Remediation Advice for Developers

👉 **[Click here to view the full report](./report/REPORT_NAME.pdf)** *(Update this link once you upload the PDF)*

## ⚠️ Disclaimer
This penetration test was conducted in a strictly controlled, local environment (localhost) against a deliberately vulnerable application for educational purposes. No unauthorized systems were targeted. 
