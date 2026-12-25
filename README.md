# Cybersecurity Portfolio | Entry-Level SOC Analyst

Hands-on projects and security artifacts from the **Google Cybersecurity Professional Certificate**, organized to demonstrate risk assessment, compliance mapping, system/database investigation, log detection, and Python-based triage automation.

## Selected Practical Projects

### 1. Risk Assessment & Compliance (Course 2)
- **Botium Toys Security Audit**
  - **Summary:** Evaluated organizational controls against NIST CSF standards, identified PCI DSS compliance gaps, and authored remediation strategies.
  - **Focus:** Control gap analysis, risk prioritization, and actionable compliance roadmaps.

### 2. Operating System Security (Course 4)
- **Linux System Access & Authorization Audit**
  - **Summary:** Reviewed directory structure permissions via Linux CLI to enforce the principle of least privilege across internal user groups.
  - **Focus:** File/directory ownership, permission hardening, and least-privilege verification.

### 3. Database Security (Course 4)
- **SQL Security & Log Investigation**
  - **Summary:** Used SQL queries to investigate failed login spikes and isolate potentially compromised administrative accounts.
  - **Focus:** Authentication anomaly hunting, filtering/aggregation queries, and account containment notes.

### 4. Detection & Incident Response (Course 6)
- **SIEM Alert Triage & Incident Documentation**
  - **Summary:** Analyzed security logs and alert timelines to distinguish false positives from true escalation candidates and document incident findings.
  - **Focus:** Alert correlation, event timelines, and structured SOC handoff reporting.

### 5. Security Automation with Python (Course 7)
- **Log Parsing & Access-List Automation**
  - **Summary:** Built Python scripts using file I/O, string parsing, and regular expressions to extract indicators from logs and reconcile authorized IP/user allowlists.
  - **Focus:** Repeatable log filtering, regex extraction, error handling, and deterministic script validation.

## Repository Layout
- `course-02-risk-compliance/` — Botium Toys audit notes, NIST CSF mapping, and PCI DSS remediation matrix
- `course-04-linux-sql/` — CLI permission audit outputs and SQL investigation queries
- `course-06-detection-response/` — Triage summaries, packet/log notes, and incident reports
- `course-07-python-automation/` — Log parsers, allowlist scripts, and sample test fixtures
