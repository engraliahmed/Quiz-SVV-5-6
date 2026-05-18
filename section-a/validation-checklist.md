# Section A – Stakeholder Validation Checklist Design

## Q1. Stakeholder Validation Checklist

### Part 1: Measurable Validation Criteria

The following measurable criteria are derived from the five stakeholder expectations for the online banking portal:

---

#### 1. Secure Login
- Multi-factor authentication (MFA) must be enforced for all user accounts
- Passwords must meet a minimum of 12 characters including uppercase, lowercase, numbers, and special characters
- Failed login attempts must be locked after 5 consecutive failures
- All login events must be transmitted over HTTPS (TLS 1.2 or higher)
- Login page must not expose user account existence in error messages

#### 2. Transaction Accuracy
- All fund transfers must reflect the exact amount entered, with zero rounding errors
- Transaction confirmations must match the debit/credit values in real time
- Duplicate transaction prevention must be enforced within a 60-second window
- Account balances must update within 3 seconds of a completed transaction
- All decimal calculations must be validated to two decimal places

#### 3. Session Timeout After Inactivity
- Sessions must automatically expire after 5 minutes of user inactivity
- A warning must be displayed 60 seconds before automatic session expiry
- After timeout, the user must be redirected to the login page immediately
- Timed-out sessions must invalidate all active tokens server-side
- Re-authentication must be required to access any protected resources after timeout

#### 4. Mobile Responsiveness
- All portal pages must render correctly on screen widths from 320px to 1920px
- Touch targets must be at minimum 44px x 44px per WCAG 2.1 guidelines
- The portal must pass Google Lighthouse mobile score of 85 or higher
- All forms must be usable without horizontal scrolling on mobile devices
- Font sizes must remain legible (minimum 16px) on mobile viewports

#### 5. Audit Logging
- Every login, logout, failed login, and transaction event must be logged
- Logs must capture: timestamp, user ID, IP address, action type, and outcome
- Audit logs must be stored in an immutable, tamper-evident format
- Logs must be retained for a minimum of 12 months per compliance requirements
- Log access must be restricted to authorized administrators only

---

### Part 2: Structured Validation Checklist Table

| # | Stakeholder Expectation | Validation Criteria | Test Method | Expected Result | Pass/Fail | Tester | Date |
|---|------------------------|---------------------|-------------|-----------------|-----------|--------|------|
| 1 | Secure Login | MFA is enforced on all accounts | Manual + Automated | MFA prompt appears on every login | | | |
| 2 | Secure Login | Login uses HTTPS / TLS 1.2+ | Network inspection (Wireshark/ZAP) | No plaintext credentials transmitted | | | |
| 3 | Secure Login | Account lockout after 5 failed attempts | Functional test | Account locked; lockout message shown | | | |
| 4 | Secure Login | Error messages do not reveal account existence | Manual test | Generic error message returned | | | |
| 5 | Secure Login | Password complexity rules enforced | Boundary value test | Weak passwords rejected at registration | | | |
| 6 | Transaction Accuracy | Transfer amounts match confirmation values | Functional test | Confirmation matches entered amount exactly | | | |
| 7 | Transaction Accuracy | Duplicate transactions blocked within 60s | Functional test | Second identical request rejected with error | | | |
| 8 | Transaction Accuracy | Balance updates within 3 seconds | Performance test | Balance refresh observed within 3s post-transfer | | | |
| 9 | Transaction Accuracy | Decimal values calculated to 2 decimal places | Boundary value test | No floating-point errors in calculations | | | |
| 10 | Session Timeout | Session expires after 5 min inactivity | Functional test | User redirected to login after 5 min idle | | | |
| 11 | Session Timeout | 60-second warning shown before timeout | UI/UX test | Warning modal appears at T-60s | | | |
| 12 | Session Timeout | Server-side token invalidated on timeout | Security test | API returns 401 after session expiry | | | |
| 13 | Session Timeout | Re-authentication required after timeout | Functional test | Accessing any page post-timeout prompts login | | | |
| 14 | Mobile Responsiveness | Renders correctly from 320px to 1920px | Cross-device test | No layout breaks across viewport sizes | | | |
| 15 | Mobile Responsiveness | Google Lighthouse mobile score >= 85 | Lighthouse audit | Score >= 85 on mobile preset | | | |
| 16 | Mobile Responsiveness | No horizontal scrolling on mobile | Manual test | Horizontal scroll absent on all forms | | | |
| 17 | Mobile Responsiveness | Touch targets >= 44px x 44px | Accessibility audit | All buttons/links meet minimum size | | | |
| 18 | Audit Logging | All login/logout/transaction events logged | Log review | Entries exist for every triggered event | | | |
| 19 | Audit Logging | Logs include timestamp, user ID, IP, action, outcome | Log schema validation | All five fields present in every log entry | | | |
| 20 | Audit Logging | Logs retained for minimum 12 months | Storage/policy review | Archive confirms 12-month retention policy | | | |
| 21 | Audit Logging | Logs are tamper-evident and immutable | Security audit | Hash chain or write-once storage confirmed | | | |
| 22 | Audit Logging | Log access restricted to admins only | RBAC test | Non-admin accounts receive 403 on log endpoints | | | |

---

### Checklist Legend

| Status | Meaning |
|--------|---------|
| PASS | Criterion fully met |
| FAIL | Criterion not met; defect raised |
| PARTIAL | Criterion partially met; re-test required |
| N/T | Not yet tested |
| N/A | Not applicable to current build |

---

### Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| QA Lead | | | |
| Security Engineer | | | |
| Product Owner | | | |
| Compliance Officer | | | |
