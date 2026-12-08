# ComplianceScan – Automated Security Risk & Compliance Checklist Tool

## About
ComplianceScan is a web-based tool that automates Linux security configuration auditing. It checks system configurations against predefined security controls inspired by CIS Linux Benchmark and ISO/IEC 27001:2022, calculates compliance scores and generates audit reports with remediation suggestions.

## Features
- Automated scanning of 20 security controls.
- Three sample environments (Hardened, Partially Hardened and Legacy).
- Configuration file upload.
- CIS and ISO 27001 framework mapping.
- Weighted compliance scoring and risk classification.
- PASS/FAIL results with severity levels.
- Remediation recommendations.
- Scan history and trend analysis.
- PDF report generation.

## Technologies Used
- HTML5
- CSS3
- JavaScript
- Browser localStorage

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/triptibind03/Automated-security-risk-and-compliance-checklist.git
   ```
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Select an environment or upload a configuration file.
5. Click **Run Compliance Scan** to generate the report.

## Project Workflow
**Input → Configuration Parsing → Rule Evaluation → PASS/FAIL Results → Risk Scoring → Audit Report → History**

## Project Details
- **Project Code:** SY-CSDF-P03
- **Course:** B.Voc Cybersecurity & Digital Forensics
- **Semester:** III
- **Domain:** Cybersecurity, Risk Management and Compliance Auditing

## Disclaimer
This is an educational project that analyses supplied Linux configuration files. It does not perform live server scanning or provide official compliance certification.
