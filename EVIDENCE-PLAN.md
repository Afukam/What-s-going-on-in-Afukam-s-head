# AWS Cowrie + Wazuh — Evidence Plan

This plan defines the evidence required to turn the current homelab into a reproducible security-operations case study. A planned test is not a completed test.

## Current verified baseline — 2026-11-30

- Wazuh dashboard access was restored after restarting the lab instances.
- A Wazuh agent was observed running.
- The dashboard showed 11 events during the November 30 review; the visible events were authentication-related.
- Two custom Wazuh rules for host authentication/privilege activity were tested: rule `100010` (successful privileged-access activity, level 5) and rule `100011` (failed sudo authentication, level 7).
- `wazuh-analysisd -t` completed successfully with exit code `0`; the Wazuh service was confirmed active and running.
- The temporary `soc-test` account was removed.
- Cowrie-specific event searches did not return matching results during the review. Cowrie-to-Wazuh ingestion remains unverified.
- An initial CVE-2026-99513 applicability review was performed on the Cowrie host. NFS-related packages, service, and modules checked were absent; no fixed package was identified in the configured repository. The disposition was to monitor for vendor/package guidance, not to claim remediation.

## Evidence milestones

### 1. Infrastructure and agent health

- [ ] Sanitized architecture diagram showing EC2 roles, network boundaries, security groups, and data flow.
- [ ] Wazuh agent status and manager association, with host identifiers redacted.
- [ ] Cowrie service/process status and listener details.
- [ ] Host firewall rules and relevant AWS inbound restrictions, with account IDs and public addresses removed.

### 2. Cowrie log collection

- [ ] Identify the exact Cowrie JSON log path and confirm the file is being updated.
- [ ] Confirm Wazuh is configured to monitor the correct file using an appropriate JSON log format.
- [ ] Generate a new controlled SSH test session.
- [ ] Preserve one sanitized Cowrie JSON event and its corresponding Wazuh event.
- [ ] Record timestamps/timezone and demonstrate that the event fields are searchable.
- [ ] Document any parsing differences or missing fields.

### 3. Host authentication detections

- [x] Create/test a custom rule for successful privileged-access activity (rule `100010`, level 5).
- [x] Create/test a custom rule for failed sudo authentication (rule `100011`, level 7).
- [x] Validate Wazuh analysis configuration with `wazuh-analysisd -t` (exit code `0`).
- [ ] Export and review sanitized rule definitions.
- [ ] Preserve sanitized evidence showing the exact test event and corresponding alert for each rule.
- [ ] Document test conditions, false-positive considerations, and tuning limitations.

These are host authentication detections, not Cowrie honeypot detections.

### 4. Cowrie-specific detection engineering

For each detection, save the exact Wazuh rule or query, prerequisites, controlled test steps, expected and observed results, alert details, false-positive considerations, and limitations.

Candidate detections (only implement after confirming available fields):
- Repeated failed authentication attempts within a defined time window.
- Successful authentication following repeated failures, if the telemetry supports reliable correlation.
- Suspicious command input observed in Cowrie sessions.

Do not assume event IDs or field names. Derive them from actual captured events and Wazuh decoder output.

### 5. Vulnerability triage

- [x] Perform an initial host applicability review for CVE-2026-99513.
- [x] Check the host for the relevant NFS packages, service, and loaded modules.
- [ ] Recheck vendor advisories and package repository status for a fixed package.
- [ ] Record the final assessment only when supported by current vendor guidance and host evidence.

### 6. Vulnerability management report

- [Initial CVE-2026-99513 applicability assessment](./vulnerability-management/CVE-2026-99513-INITIAL-ASSESSMENT.md)

### 7. Investigation case study

- [ ] Build a sanitized event timeline from one controlled test.
- [ ] Explain what the honeypot recorded and what it did not establish.
- [ ] Map observed behaviour to MITRE ATT&CK only where supported.
- [ ] Record analyst conclusions, confidence, and recommended defensive actions.
- [ ] Include limitations and alternative explanations.

## Suggested repository layout

```text
evidence/
  architecture/
  screenshots/
  sample-events/
detections/
  README.md
reports/
  README.md
EVIDENCE-PLAN.md
AWS-Cowrie-Wazuh-SIEM-Lab.md
TROUBLESHOOTING-LOG.md
```

## Safe publication checklist

- Remove AWS account IDs, public IPs, access keys, tokens, private keys, credentials, personal usernames, and sensitive hostnames.
- Do not publish raw configuration files if they contain secrets or network details that expose the lab.
- Use synthetic labels such as `honeypot-01` and `manager-01` in diagrams and reports.
- Keep only the minimum event fields needed to demonstrate the investigation.
- Never publish evidence that implies unsolicited external attacker activity when the event was generated by your own test client.
