# Compliance Evidence Dossier Structure

## Healthcare Software Validation Compliance Dossier

**System Name:** Healthcare Patient Management System
**Regulatory Framework:** HIPAA Security Rule, IEC 62304, ISO 27001
**Dossier Version:** 1.0
**Prepared by:** Compliance Officer
**Review Cycle:** Semi-annual

---

## Dossier Purpose

This compliance evidence dossier provides a structured, audit-ready collection of all validation artifacts, security evidence, and risk management records for the healthcare software system. It is maintained in a GitHub repository to ensure version control, access management, traceability, and tamper evidence via commit history.

---

## Repository Structure for Compliance Evidence

```
compliance-dossier/
├── 00-index/
│   ├── DOSSIER-INDEX.md              # Master index of all evidence items
│   ├── regulatory-mapping.md         # Maps each section to specific regulation clauses
│   └── sign-off-log.md               # Cumulative approval and sign-off record
│
├── 01-system-overview/
│   ├── system-description.md         # System architecture and purpose
│   ├── scope-statement.md            # Validation scope and exclusions
│   └── stakeholder-register.md       # Identified stakeholders and roles
│
├── 02-validation-plan/
│   ├── validation-plan.md            # Master validation plan
│   ├── validation-strategy.md        # Test approach and methodology
│   └── traceability-matrix.md        # Requirements to test case mapping
│
├── 03-validation-checklists/
│   ├── validation-checklist.md       # Full stakeholder validation checklist (Section A)
│   ├── checklist-results-v1.md       # Completed checklist for release v1.0
│   └── checklist-sign-off.md         # Formal sign-off record per checklist run
│
├── 04-test-evidence/
│   ├── unit-test-results/
│   │   ├── unit-test-results-v1.xml  # JUnit XML reports
│   │   └── coverage-report-v1.html   # Code coverage report
│   ├── integration-test-results/
│   │   └── integration-results-v1.xml
│   └── test-summary-report.md        # Summarized test outcomes per release
│
├── 05-security-validation/
│   ├── owasp-zap-workflow.md         # OWASP ZAP scanning procedure (Section C)
│   ├── vulnerability-findings-table.md # All identified vulnerabilities (Section C)
│   ├── zap-scan-reports/
│   │   ├── zap-report-v1.html        # Full ZAP HTML scan report
│   │   └── zap-report-v1.xml         # Machine-readable scan report
│   ├── dependency-check-reports/
│   │   └── dependency-check-v1.html  # OWASP Dependency Check report
│   └── remediation-tracker.md        # Tracking table for fixing identified vulnerabilities
│
├── 06-ci-validation-pipeline/
│   ├── ci-integration-explained.md   # CI pipeline integration explanation (Section B)
│   ├── pipeline-run-logs/
│   │   └── run-001-summary.md        # Summary of each pipeline run
│   └── artifact-inventory.md         # Log of all uploaded CI artifacts with run IDs
│
├── 07-risk-management/
│   ├── risk-register.md              # Validation and security risk register (Section D)
│   ├── risk-review-log.md            # Record of risk review sessions
│   └── residual-risk-acceptance.md   # Signed acceptance of accepted residual risks
│
├── 08-audit-logs/
│   ├── access-control-policy.md      # Who can access what in the dossier
│   ├── dossier-change-log.md         # All changes to dossier contents (also via git history)
│   └── audit-trail-samples/
│       └── system-audit-log-sample.md # Sample of system audit log entries as evidence
│
├── 09-sign-off-and-approvals/
│   ├── validation-completion-report.md # Final validation completion statement
│   ├── release-approval.md             # Signed release authorization
│   └── periodic-review-schedule.md     # Schedule for ongoing compliance reviews
│
└── reports/
    ├── zap-sample-report.md           # Sample OWASP ZAP scan report
    └── validation-summary.md          # High-level validation summary for executives
```

---

## Dossier Index (Master Evidence Table)

| Evidence ID | Section | Document Title | File Path | Version | Last Updated | Owner | Review Status |
|------------|---------|---------------|-----------|---------|-------------|-------|--------------|
| CE-001 | 01 | System Description | `01-system-overview/system-description.md` | 1.0 | 2025-01-01 | System Architect | Approved |
| CE-002 | 02 | Validation Plan | `02-validation-plan/validation-plan.md` | 1.0 | 2025-01-01 | QA Lead | Approved |
| CE-003 | 02 | Traceability Matrix | `02-validation-plan/traceability-matrix.md` | 1.0 | 2025-01-01 | QA Lead | Approved |
| CE-004 | 03 | Validation Checklist | `03-validation-checklists/validation-checklist.md` | 1.0 | 2025-01-01 | QA Lead | Approved |
| CE-005 | 04 | Unit Test Results v1 | `04-test-evidence/unit-test-results/unit-test-results-v1.xml` | 1.0 | 2025-01-01 | QA Engineer | Approved |
| CE-006 | 04 | Coverage Report v1 | `04-test-evidence/unit-test-results/coverage-report-v1.html` | 1.0 | 2025-01-01 | QA Engineer | Approved |
| CE-007 | 05 | ZAP Scan Report v1 | `05-security-validation/zap-scan-reports/zap-report-v1.html` | 1.0 | 2025-01-01 | Security Engineer | Approved |
| CE-008 | 05 | Vulnerability Findings Table | `05-security-validation/vulnerability-findings-table.md` | 1.0 | 2025-01-01 | Security Engineer | In Review |
| CE-009 | 06 | Pipeline Run Summary | `06-ci-validation-pipeline/pipeline-run-logs/run-001-summary.md` | 1.0 | 2025-01-01 | DevOps Engineer | Approved |
| CE-010 | 07 | Risk Register | `07-risk-management/risk-register.md` | 1.0 | 2025-01-01 | Compliance Officer | In Review |
| CE-011 | 09 | Release Approval | `09-sign-off-and-approvals/release-approval.md` | — | — | System Owner | Pending |

---

## Regulatory Mapping

| Regulation / Standard | Clause | Dossier Section | Evidence Items |
|----------------------|--------|-----------------|---------------|
| HIPAA Security Rule | § 164.312(a)(1) — Access Control | 03, 08 | CE-004, CE-010 |
| HIPAA Security Rule | § 164.312(b) — Audit Controls | 08 | Audit logs, CE-010 |
| HIPAA Security Rule | § 164.312(e)(1) — Transmission Security | 05 | CE-007, CE-008 |
| IEC 62304 | § 5.5 — Software Unit Verification | 04 | CE-005, CE-006 |
| IEC 62304 | § 5.6 — Software Integration Testing | 04 | Integration test results |
| IEC 62304 | § 5.7 — Software System Testing | 03 | CE-004 |
| ISO 27001 | A.12.6 — Technical Vulnerability Management | 05, 07 | CE-007, CE-010 |
| ISO 27001 | A.14.2 — Security in Development Processes | 06 | CE-009 |

---

## GitHub Repository Access Controls

| Role | Permissions | Branches |
|------|------------|---------|
| Compliance Officer | Read + Write | All |
| QA Lead | Read + Write | `main`, `qa/*` |
| Security Engineer | Read + Write | `main`, `security/*` |
| Developer | Read | `main` |
| Auditor | Read | `main` |
| External Reviewer | Read (specific paths only) | `main` |

Branch protection rules applied to `main`:
- Require pull request reviews (minimum 2 approvers)
- Require status checks to pass before merging
- Prevent force pushes
- Require signed commits

---

## Dossier Maintenance Schedule

| Activity | Frequency | Owner |
|---------|-----------|-------|
| Add new test evidence after each CI run | Per pipeline run | DevOps Engineer |
| Review and update risk register | Monthly | Compliance Officer |
| Conduct full dossier review | Semi-annual | QA Lead + Compliance Officer |
| Archive and version dossier for audit | Before each release | Compliance Officer |
| External audit evidence package preparation | Annual / On request | Compliance Officer |
