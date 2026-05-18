# OWASP ZAP Scan Report — Sample Evidence

## Report Metadata

| Field | Value |
|-------|-------|
| Report Generated | 2025-01-01T10:30:00Z |
| ZAP Version | 2.14.0 |
| Target | http://localhost:8080 |
| Scan Duration | 42 minutes |
| Total Requests Sent | 3,847 |
| Total Alerts Raised | 12 |
| Scan Mode | Passive + Active |
| Risk Threshold | Medium |
| Scan Strength | High |
| Tester | Security Validation Engineer |

---

## Executive Summary

A security validation scan was conducted against the online banking portal staging environment on 2025-01-01. The scan identified 12 vulnerabilities across four severity levels. Two Critical vulnerabilities (SQL Injection) require immediate remediation before deployment. Four High-severity findings present significant risk to user accounts and transaction integrity. Three Medium and three Low findings represent configuration hardening opportunities.

**Deployment Recommendation: BLOCKED — Critical and High findings must be remediated and re-scanned before production release.**

---

## Risk Summary

| Risk Level | Count | Immediate Action Required |
|-----------|-------|--------------------------|
| Critical | 2 | Yes — Block deployment |
| High | 4 | Yes — Block deployment |
| Medium | 3 | Recommended before release |
| Low | 3 | Remediate in next sprint |
| Informational | 0 | N/A |

---

## Detailed Findings

### CRITICAL — SQL Injection (Login Endpoint)

**Alert ID:** VF-001
**CWE:** CWE-89: Improper Neutralization of Special Elements used in an SQL Command
**WASC:** WASC-19: SQL Injection
**URL:** `http://localhost:8080/login`
**Method:** POST
**Parameter:** `username`

**Evidence:**
```
Request:
POST /login HTTP/1.1
Host: localhost:8080
Content-Type: application/x-www-form-urlencoded

username=' OR '1'='1&password=irrelevant

Response:
HTTP/1.1 200 OK
Set-Cookie: SESSIONID=a1b2c3d4; path=/

Welcome, admin!
```

**Impact:** Authentication completely bypassed. Attacker can log in as any user including administrators without knowledge of credentials.

**CVSS v3.1 Score:** 9.8 (Critical)
**Vector:** AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H

**Mitigation:** Use parameterized queries. Replace:
```python
query = "SELECT * FROM users WHERE username = '" + username + "'"
```
With:
```python
cursor.execute("SELECT * FROM users WHERE username = %s", (username,))
```

---

### HIGH — Cross-Site Scripting (Search Parameter)

**Alert ID:** VF-003
**CWE:** CWE-79: Improper Neutralization of Input During Web Page Generation
**WASC:** WASC-8: Cross Site Scripting
**URL:** `http://localhost:8080/search`
**Method:** GET
**Parameter:** `query`

**Evidence:**
```
Request:
GET /search?query=<script>alert(document.cookie)</script> HTTP/1.1
Host: localhost:8080

Response (excerpt):
<div class="results">
  You searched for: <script>alert(document.cookie)</script>
</div>
```

**Impact:** Attacker can steal session cookies, redirect users to phishing sites, or perform actions on behalf of victims.

**CVSS v3.1 Score:** 7.4 (High)
**Vector:** AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:L/A:N

**Mitigation:** Apply HTML entity encoding to all user-supplied output. Replace:
```html
You searched for: {{ query }}
```
With:
```html
You searched for: {{ query | e }}
```

---

### HIGH — Missing CSRF Token (Transfer Endpoint)

**Alert ID:** VF-005
**CWE:** CWE-352: Cross-Site Request Forgery
**URL:** `http://localhost:8080/transfer`
**Method:** POST
**Parameter:** POST body

**Evidence:**
```
Request (crafted from third-party site):
POST /transfer HTTP/1.1
Host: localhost:8080
Cookie: SESSIONID=victim_session_token
Content-Type: application/x-www-form-urlencoded

to_account=9999999&amount=5000

Response:
HTTP/1.1 200 OK
Transfer successful. $5000 sent to account 9999999.
```

**Impact:** Attacker can initiate unauthorized fund transfers from any authenticated user's account.

**CVSS v3.1 Score:** 7.5 (High)
**Mitigation:** Implement synchronizer CSRF tokens on all state-changing forms.

---

### MEDIUM — Missing Strict-Transport-Security Header

**Alert ID:** VF-007
**CWE:** CWE-319: Cleartext Transmission of Sensitive Information
**URL:** All pages
**Parameter:** HTTP Response Header

**Evidence:**
```
Response headers observed:
HTTP/1.1 200 OK
Content-Type: text/html
X-Powered-By: Express

(Strict-Transport-Security header absent)
```

**Impact:** Allows HTTP downgrade attacks. Sensitive data may be transmitted in cleartext.
**CVSS v3.1 Score:** 5.4 (Medium)
**Mitigation:** Add header: `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`

---

### LOW — Verbose Error Messages

**Alert ID:** VF-010
**URL:** `/api/transfer`
**Evidence:**
```
HTTP/1.1 500 Internal Server Error

Traceback (most recent call last):
  File "/app/routes/transfer.py", line 47, in handle_transfer
    result = db.execute(query)
sqlalchemy.exc.OperationalError: (psycopg2.OperationalError)
```

**Impact:** Exposes internal file paths, framework versions, and database technology to attackers.
**CVSS v3.1 Score:** 3.1 (Low)
**Mitigation:** Configure production error handler to return generic 500 page. Log full details server-side only.

---

## Scan Evidence Artifacts

| Artifact | Description | Location |
|---------|-------------|---------|
| ZAP Session File | Full reproducible scan session | `reports/zap-session.session` |
| HTML Report | Human-readable findings report | `reports/zap-report.html` |
| XML Report | Machine-readable findings | `reports/zap-report.xml` |
| Screenshots | UI evidence of findings | `reports/screenshots/` |
| Passive Scan Log | HTTP header analysis log | `reports/passive-scan.log` |
| Active Scan Log | Attack payload log | `reports/active-scan.log` |

---

## Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Security Engineer | | | |
| QA Lead | | | |
| CISO / Security Manager | | | |
