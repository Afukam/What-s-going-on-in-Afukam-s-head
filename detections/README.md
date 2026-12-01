# Cowrie + Wazuh Detection Engineering

This directory documents custom detection development for the AWS Cowrie + Wazuh lab. Host authentication rules and Cowrie honeypot rules are tracked separately because they detect different event sources and behaviours.

## Detection status — December 1, 2026

| Rule ID | Purpose | Level | Status |
|---|---|---:|---|
| 100010 | Successful privileged-access / sudo-to-root activity | 5 | Tested November 30 |
| 100011 | Failed sudo authentication | 7 | Tested November 30 |
| 100012 | Cowrie successful SSH authentication | 8 | Live Wazuh alert observed |
| 100013 | Cowrie failed SSH authentication | 7 | Rule developed; preserve fresh failed-login alert test |
| 100014 | Cowrie reconnaissance command activity | 5 | Live Wazuh alerts observed |

## Telemetry and parsing evidence

On December 1:
- Wazuh agent sugar-honey-honey (ID 001) was confirmed Active.
- The Cowrie JSON log at /home/cowrie/cowrie/var/log/cowrie/cowrie.json was configured for collection.
- wazuh-logtest decoded a Cowrie JSON event using Wazuh's built-in json decoder.
- Parsed fields included eventid, src_ip, dst_ip, dst_port, and session information.
- A Cowrie successful SSH authentication event generated a matching alert under rule 100012.
- Rule 100014 generated alerts for whoami, id, uname -a, pwd, and ls -la.

This confirms meaningful Cowrie JSON parsing and live Cowrie-specific detection alerts in Wazuh. Preserve the original source event and matching Wazuh alert together as repeatable evidence.

## Detection interpretation

Rule 100014 identifies basic host and environment discovery commands entered into a Cowrie session. The observed behaviours broadly map to:
- **T1033 — System Owner/User Discovery** (whoami, id).
- **T1082 — System Information Discovery** (uname -a).

This is a technique-level behavioural mapping, not attribution to a threat actor or campaign.

## Validation still required

- Capture the exact final XML for each rule and explain conditions and dependencies.
- Repeat successful SSH authentication and retain the source JSON plus rule 100012 alert.
- Generate a fresh failed SSH authentication event and confirm rule 100013 alert output.
- Repeat the reconnaissance command sequence and confirm rule 100014 results.
- Evaluate false positives, field reliability, and rule frequency/ordering behaviour.
- Record expected versus observed results with sanitized evidence.

## Required workflow

1. Confirm the agent is active and collecting the intended Cowrie JSON file.
2. Inspect the raw event and decoder output; use only fields confirmed in actual telemetry.
3. State the detection hypothesis and scope.
4. Review exact rule logic and prerequisites.
5. Generate controlled test activity.
6. Capture the source event and resulting Wazuh alert.
7. Assess false positives, gaps, and tuning opportunities.
8. Document results using the [SIEM detection validation template](https://github.com/Afukam/SIEM-lab-series/blob/main/DETECTION-VALIDATION-TEMPLATE.md).

For every published detection, include rule ID, purpose, severity, source event, relevant fields, test procedure, expected result, observed alert, false-positive considerations, limitations, and sanitized evidence.
