# Cowrie + Wazuh Detection Work

This directory contains the detection-development workflow for the AWS Cowrie + Wazuh lab. Keep host authentication detections separate from honeypot detections until the Cowrie telemetry path is verified.

## Detection status — 2026-11-30

### Host authentication / privilege activity

Two custom Wazuh rules were tested against host authentication activity:

| Rule ID | Purpose | Level | Status |
|---|---|---:|---|
| `100010` | Successful privileged-access activity | 5 | Tested |
| `100011` | Failed sudo authentication | 7 | Tested |

The Wazuh analysis configuration test completed successfully (`wazuh-analysisd -t`, exit code `0`), and the Wazuh service was confirmed active and running after the rule work.

These are host-level authentication/privilege detections. They are not Cowrie detections. The temporary `soc-test` account used during testing was removed.

Before publishing exported rule XML or screenshots, review and sanitize the exact rule definitions and alert evidence. Do not include account names, internal addresses, or other identifying host details.

## Cowrie-specific detections — not yet validated

No Cowrie-specific Wazuh detection is claimed as implemented or validated. The November 30 Wazuh event review showed authentication-related events, but Cowrie event searches did not return matching results.

Candidate detections after ingestion is confirmed:

- Repeated failed logins within a defined interval.
- Suspicious command input in a Cowrie session.
- A successful login after repeated failures, only if the available data supports reliable correlation.

## Required workflow

1. Confirm Cowrie JSON events are collected by the intended Wazuh agent.
2. Inspect actual event fields and decoder output; do not guess field names or rule IDs.
3. Define a detection hypothesis and its limits.
4. Write the rule/query using fields confirmed in the captured telemetry.
5. Generate controlled test activity.
6. Capture the matching event and resulting alert.
7. Assess false positives, gaps, and tuning.
8. Record the result using the [SIEM detection validation template](https://github.com/Afukam/SIEM-lab-series/blob/main/DETECTION-VALIDATION-TEMPLATE.md).

## Publication requirements

For each validated detection, document the exact rule/query, prerequisites, controlled test steps, expected and observed results, alert details, false-positive considerations, and limitations. Sanitize exported rules and evidence before publication.
