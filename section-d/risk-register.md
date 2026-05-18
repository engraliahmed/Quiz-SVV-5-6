# Section D – Validation Risk Register

## Q4. Validation Risk Structuring and Compliance Evidence Compilation

### Risk Register: Healthcare Software Validation System

**System:** Healthcare Patient Management and Records System
**Prepared by:** Validation Compliance Engineer
**Review Date:** 2025-01-01
**Next Review:** 2025-07-01
**Version:** 1.0

---

## Risk Register Table

| Risk ID | Risk Title | Risk Category | Description | Likelihood (1-5) | Impact (1-5) | Risk Score (L×I) | Risk Level | Current Controls | Residual Risk | Mitigation Strategy | Owner | Status |
|---------|-----------|---------------|-------------|-----------------|-------------|-----------------|-----------|-----------------|---------------|---------------------|-------|--------|
| VR-001 | Incomplete Validation Test Coverage | Validation | Critical system modules (e.g., medication dosing calculator, patient record update) may not be covered by validation test cases, leaving defects undetected before deployment | 3 | 5 | 15 | HIGH | Partial test plan exists; code review in place | Medium | Implement traceability matrix mapping every requirement to at least one validation test case; enforce 90% minimum validation coverage gate in CI pipeline; conduct formal gap analysis against IEC 62304 | QA Lead | Open |
| VR-002 | SQL Injection in Patient Data Endpoints | Security | Patient record retrieval and update APIs use string-concatenated SQL queries. An attacker could exfiltrate, modify, or delete Protected Health Information (PHI), violating HIPAA Security Rule § 164.312 | 4 | 5 | 20 | CRITICAL | No current preventive control identified | High | Immediately refactor all database queries to use parameterized statements; conduct OWASP ZAP active scan on all API endpoints; implement WAF rules; assign remediation to P1 in sprint backlog | Security Engineer | Open |
| VR-003 | Session Tokens Not Invalidated on Logout | Security | Server-side session invalidation is not implemented. Tokens persist after logout, enabling session replay attacks. An attacker capturing a valid token can access patient records post-logout | 3 | 4 | 12 | HIGH | HTTPS enforced; session timeout after 30 min | Medium | Implement server-side token revocation list; add token invalidation call on logout; audit all authentication middleware; add integration test to verify 401 is returned on post-logout API calls | Backend Engineer | Open |
| VR-004 | Audit Log Tampering or Deletion | Compliance | Audit logs are stored in a writable file system directory. A compromised administrator account or insider threat could alter or delete logs, destroying the audit trail required for HIPAA compliance | 2 | 5 | 10 | HIGH | Admin access controls in place | Medium | Migrate audit logs to a write-once, tamper-evident storage solution (WORM storage or append-only log service); implement log integrity verification using hash chaining; restrict log deletion to a separate, dual-authorized process | Compliance Officer | Open |
| VR-005 | Third-Party Library Vulnerabilities | Security | Several third-party dependencies have not been updated in 6+ months. Known CVEs may exist in packages handling cryptography, authentication, or HTTP parsing | 4 | 4 | 16 | HIGH | Manual review performed quarterly | Medium | Integrate OWASP Dependency Check into CI pipeline; configure automatic alerts for new CVEs against dependency manifest; enforce a policy that no High/Critical CVEs are permitted in production dependencies | DevOps Engineer | Open |
| VR-006 | Validation Evidence Not Archived Per Retention Policy | Compliance | Validation test results and scan reports are stored locally on engineer workstations. No centralized archive exists. Evidence may be lost or inaccessible during an audit | 3 | 4 | 12 | HIGH | Informal file sharing in place | Medium | Implement centralized GitHub repository for all validation artifacts; configure CI to auto-upload all reports as artifacts with 12-month retention; designate a Compliance Evidence Repository with access controls | Compliance Officer | Open |

---

## Risk Scoring Matrix

| Score Range | Risk Level | Required Action |
|------------|-----------|----------------|
| 20 – 25 | CRITICAL | Immediate escalation; block deployment; P1 fix required |
| 12 – 19 | HIGH | Remediate before next release; assign owner and deadline |
| 8 – 11 | MEDIUM | Remediate within 30 days; include in sprint planning |
| 1 – 7 | LOW | Monitor; include in backlog; address in next quarter |

---

## Risk Heatmap

```
Impact
  5 |  VR-004      VR-002
    |        VR-001
  4 |  VR-006  VR-003   VR-005
    |
  3 |
    |
  2 |
    |
  1 |
    +------------------------------
      1    2    3    4    5   Likelihood
```

---

## Review and Approval

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Validation Engineer | | | |
| QA Lead | | | |
| Security Engineer | | | |
| Compliance Officer | | | |
| System Owner | | | |
