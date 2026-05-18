# OWASP ZAP Security Validation Workflow

## Overview

This document describes the end-to-end workflow for performing security validation on a web application using OWASP ZAP (Zed Attack Proxy). The target used for demonstration is the intentionally vulnerable application **DVWA (Damn Vulnerable Web Application)** or the OWASP WebGoat instance running at `http://localhost:8080`.

---

## Step 1: Target Configuration

### Launch OWASP ZAP

1. Open OWASP ZAP (version 2.14+)
2. Select **"Automated Scan"** or start in **"Manual Explore"** mode
3. In the **Session** panel, create a new session named after the target application (e.g., `BankingPortal_Scan_2025-01-01`)

### Configure Target

1. Enter the target URL in the **URL to attack** field:
   ```
   http://localhost:8080/dvwa
   ```
2. Set the **Context** to define the scope of scanning:
   - Go to **Sites > Right-click target > Include in Context > Default Context**
   - Add URL pattern: `http://localhost:8080/dvwa.*`
3. Configure authentication if the application requires login:
   - Go to **Context > Authentication**
   - Select **Form-based Authentication**
   - Set login URL, username field, and password field
   - Define logged-in indicator (e.g., presence of "Logout" text)
4. Set up a **User** with valid credentials under **Context > Users**

---

## Step 2: Passive Scanning

Passive scanning intercepts and analyzes HTTP traffic without sending any additional requests. It identifies vulnerabilities based on what the application returns.

### How to Perform Passive Scanning

1. In ZAP, click **"Manual Explore"** and open the target URL in the embedded browser
2. Navigate through the application manually — click all menus, forms, and pages
3. ZAP's **Passive Scanner** runs automatically in the background on all observed traffic
4. Monitor the **Alerts** tab in real-time as findings appear

### What Passive Scanning Detects

- Missing security headers (X-Frame-Options, Content-Security-Policy, HSTS)
- Cookies without Secure or HttpOnly flags
- Information disclosure in HTTP responses (server banners, stack traces)
- Insecure redirect chains
- Absence of anti-CSRF tokens in forms

### Evidence Collection

- Export passive scan alerts: **Report > Generate Report > HTML**
- Save as `passive-scan-report.html`

---

## Step 3: Active Scanning

Active scanning sends crafted attack payloads to the target to identify exploitable vulnerabilities. This is an intrusive process and should only be run against systems you own or have explicit permission to test.

### How to Perform Active Scanning

1. In the **Sites** tree, right-click the target and select **"Attack > Active Scan"**
2. Configure scan policy:
   - Go to **Analyse > Scan Policy Manager > Default Policy**
   - Enable relevant attack categories:
     - SQL Injection
     - Cross-Site Scripting (Reflected and Stored)
     - Path Traversal
     - Remote Code Execution
     - LDAP Injection
     - XML External Entity (XXE)
3. Set scan strength to **Medium** (or **High** for thorough testing)
4. Set threshold to **Medium** to balance false positive rate
5. Click **"Start Scan"**
6. Monitor progress in the **Active Scan** tab

### Scanning Duration

Active scans on a medium-complexity application typically take 15–60 minutes depending on the number of URLs and parameters discovered.

---

## Step 4: Vulnerability Identification

### Reviewing Alerts

1. Click the **"Alerts"** tab in ZAP's bottom panel
2. All identified vulnerabilities are listed with:
   - Alert name
   - Risk level (High / Medium / Low / Informational)
   - Confidence level (High / Medium / Low / False Positive)
   - Affected URL
   - Parameter involved
   - Evidence (request/response snippets)
   - Solution recommendations

### Filtering and Triaging

1. Filter alerts by **Risk: High** first to prioritize critical findings
2. Click each alert to review:
   - The exact HTTP request that triggered the finding
   - The server's response containing the evidence
   - CWE and WASC reference identifiers
3. Mark confirmed findings; flag suspected false positives for manual verification

---

## Step 5: Severity Classification

OWASP ZAP maps findings to the following severity levels:

| Severity | CVSS Range | Description | Examples |
|----------|-----------|-------------|---------|
| Critical | 9.0 – 10.0 | Immediate exploitation risk; system compromise possible | Remote Code Execution, SQLi leading to data dump |
| High | 7.0 – 8.9 | Significant impact; authentication bypass or data exposure | XSS, CSRF, Insecure Direct Object Reference |
| Medium | 4.0 – 6.9 | Moderate risk; requires additional conditions to exploit | Missing security headers, insecure cookies |
| Low | 0.1 – 3.9 | Minimal direct impact; indicative of poor security hygiene | Information disclosure, verbose error messages |
| Informational | 0.0 | No direct risk; configuration observations | Server version exposure |

### Classification Process

1. Cross-reference ZAP's risk rating with CVSS v3.1 base score
2. Apply environmental scoring adjustments for the specific deployment context
3. Document the business impact for each High/Critical finding
4. Assign remediation priority: P1 (Critical) → P2 (High) → P3 (Medium) → P4 (Low)

---

## Step 6: Evidence Documentation

### Generating the ZAP Report

1. Go to **Report > Generate Report**
2. Select output formats:
   - **HTML** — Human-readable for stakeholders
   - **XML** — Machine-readable for integration with defect tracking tools
   - **JSON** — For pipeline integration
3. Include in the report:
   - Scan metadata (date, target, tester, ZAP version)
   - All alert details
   - Request/response evidence per finding
   - Risk summary by severity
4. Save reports to the `reports/` directory

### Screenshots and Evidence Logs

- Capture screenshots of the ZAP interface showing:
  - The Sites tree with the scanned target
  - The Alerts panel with all findings listed
  - Individual alert details for High/Critical items
- Export the ZAP session file (`.session`) for full reproducibility

### Integrating ZAP into CI (Automated Evidence)

```yaml
- name: Run OWASP ZAP Baseline Scan
  uses: zaproxy/action-baseline@v0.10.0
  with:
    target: 'http://localhost:8080'
    rules_file_name: '.zap/rules.tsv'
    cmd_options: '-a'

- name: Upload ZAP Report
  uses: actions/upload-artifact@v4
  with:
    name: zap-scan-report
    path: report_html.html
    retention-days: 30
```

---

## Summary of Deliverables

| Deliverable | File | Description |
|-------------|------|-------------|
| ZAP Scan Report | `reports/zap-sample-report.md` | Full vulnerability findings |
| Vulnerability Findings Table | `section-c/vulnerability-findings-table.md` | Structured severity table |
| Passive Scan Evidence | Captured in ZAP session | HTTP header/cookie findings |
| Active Scan Evidence | Captured in ZAP session | SQLi, XSS, CSRF findings |
| Mitigation Strategies | Listed per finding below | Remediation guidance |
