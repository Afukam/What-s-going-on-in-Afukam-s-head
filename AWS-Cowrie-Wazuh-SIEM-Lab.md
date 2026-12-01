# AWS Cowrie Honeypot + Wazuh SIEM Lab

_Status: In progress · Last updated: 2026-12-01_

## Overview

This defensive security homelab uses **Cowrie**, an SSH/Telnet honeypot, to capture activity directed at a simulated service, and **Wazuh** for endpoint telemetry collection, security monitoring, custom detection, and investigation.

This is a controlled learning lab, not a production security service. The honeypot is not being presented as exposed to unsolicited internet traffic.

## Project Progress

| Phase | Focus | Status |
|---|---|---|
| 1 | AWS foundation and Cowrie deployment | Complete |
| 2 | Cowrie configuration and controlled SSH testing | Complete |
| 3 | Wazuh deployment, dashboard, and agent onboarding | Complete — baseline established |
| 4 | Host authentication monitoring and custom rules | Complete — rules 100010–100011 tested |
| 5 | Cowrie JSON collection and parsing in Wazuh | Verified — JSON decoder and event path confirmed |
| 6 | Cowrie-specific custom detections | Initial validation — rules 100012–100014 |
| 7 | Broader controlled simulations, investigation, tuning, and ATT&CK mapping | In progress |
| 8 | Dashboards, final reporting, and evidence packaging | Remaining |
| 9 | Network security review and any justified exposure decision | Deferred |

## Completed foundations

### AWS and Cowrie

- Provisioned the AWS environment and Ubuntu honeypot host.
- Installed and configured Cowrie with an SSH listener on port 2222.
- Tested local and Mac-client SSH connections.
- Located Cowrie JSON events under /home/cowrie/cowrie/var/log/cowrie/cowrie.json.
- Identified session, authentication, and command-input events.

These were controlled tests from the project owner's client, not unsolicited attacker activity.

### Wazuh deployment and agent onboarding

- Deployed the separate Wazuh environment and accessed its dashboard.
- Confirmed agent sugar-honey-honey (ID 001) was Active and reporting.
- Confirmed Wazuh version 4.14.11.

### Host authentication detections — November 30

- Rule 100010: successful privileged-access / sudo-to-root activity, level 5.
- Rule 100011: failed sudo authentication, level 7.
- Validated analysis configuration with sudo /var/ossec/bin/wazuh-analysisd -t; exit code 0.
- Confirmed Wazuh service active and running.
- Removed the temporary soc-test account after testing.

## December 1 — Cowrie telemetry collection and parsing

**Verified progress**

- Confirmed the Cowrie JSON file was configured for monitoring by the Wazuh agent at /home/cowrie/cowrie/var/log/cowrie/cowrie.json.
- Confirmed the Wazuh agent was Active.
- Used wazuh-logtest with a Cowrie JSON event.
- Wazuh's built-in json decoder successfully parsed the tested event. Observed fields included eventid, src_ip, dst_ip, dst_port, and session information.
- Reviewed a Cowrie SSH session containing connection negotiation, successful login, command activity, and session closure.
- Observed matching Wazuh alerts for Cowrie-specific detection rules 100012 and 100014.

A custom decoder was not required for the tested JSON structure. The combination of source event inspection, decoder output, and matching alerts provides evidence beyond simply configuring a file monitor.

## December 1 — Custom detection engineering

Five custom rules in the 100010–100014 range have been exercised:

| Rule ID | Detection purpose | Level | Evidence status |
|---|---|---:|---|
| 100010 | Successful privileged access / sudo-to-root | 5 | Tested November 30 |
| 100011 | Failed sudo authentication | 7 | Tested November 30 |
| 100012 | Cowrie successful SSH authentication | 8 | Live alert observed |
| 100013 | Cowrie failed SSH authentication | 7 | Rule developed; preserve a fresh matching alert test |
| 100014 | Cowrie reconnaissance command activity | 5 | Live alerts observed |

Rule 100014 generated alerts for these commands entered during a Cowrie session:

- whoami
- id
- uname -a
- pwd
- ls -la

These commands can reveal user identity, account/group information, operating-system details, current working directory, and filesystem contents. The observed behaviour broadly maps to MITRE ATT&CK T1033 (System Owner/User Discovery) and T1082 (System Information Discovery). This is a behavioural mapping, not attribution to a real-world threat actor or campaign.

Rule 100012 produced an observed alert for Cowrie successful SSH authentication. Rule 100013 was developed for failed Cowrie authentication; retain a fresh failed-login test and matching alert before claiming repeatable validation.

## Vulnerability triage — CVE-2026-99513

**Initial applicability review — November 30, 2026**

- Reviewed the Cowrie host's Ubuntu AWS kernel package information; the observed installed package was 7.0.0-1018.19~24.04.1.
- Checked for NFS-related packages, the NFS server service, and relevant loaded modules.
- The reviewed host did not show the NFS components or service expected to make the issue directly applicable based on the checks performed.
- No fixed package was identified in the configured repository during the review.
- Disposition: monitor and await vendor/package guidance, not remediation or conclusive proof of no exposure.

This was an initial host applicability assessment, not a full vulnerability assessment. Recheck vendor advisories and package availability.

## Current Stage and Next Steps

The core deployment, agent onboarding, Cowrie JSON decoding, and initial custom detections have been achieved. The project is now in the validation and investigation stage.

1. Repeat controlled successful and failed SSH authentication tests and preserve matching Cowrie source events and Wazuh alerts.
2. Capture and review exact XML for rules 100010–100014; document conditions, fields, dependencies, and test cases.
3. Test rule 100013 with a fresh failed-login event and preserve the resulting alert.
4. Repeat rule 100014 command tests and assess false positives.
5. Build views for SSH connections, login outcomes, source information, and command activity using confirmed fields.
6. Conduct a structured investigation and document timeline, evidence, analysis, limitations, and recommendations.
7. Review AWS security groups, host firewall rules, and operating costs before considering wider exposure.

## Conceptual Architecture

Controlled SSH test client → AWS network → Ubuntu + Cowrie → Cowrie JSON event log → Wazuh agent collection → Wazuh manager / JSON decoding / rules → Wazuh alerts and investigation.

## Tools and Technologies

AWS EC2 and VPC networking; Ubuntu Linux; Cowrie; Wazuh 4.14.11; Wazuh agent log collection; wazuh-logtest; JSON event logs; custom Wazuh rules; SSH; MITRE ATT&CK.

## Evidence to Preserve

- Sanitized Cowrie source JSON event.
- Wazuh agent collection configuration/status.
- wazuh-logtest JSON decoder output.
- Matching Wazuh alerts for rules 100012 and 100014.
- Exact rule XML and repeatable tests for rules 100010–100014.
- Investigation timeline and analysis.

Do not publish credentials, tokens, account identifiers, public IPs, or sensitive infrastructure details.

## Current Limitations

- Five rules have been exercised, but rule-by-rule evidence and repeatable tests should be retained.
- Rule 100013 needs a clearly preserved failed-login alert test.
- Dashboards and a full incident-style investigation remain to be completed.
- The CVE review is an initial applicability check, not remediation.
- The project has not been opened to unsolicited internet traffic.
- Results so far are based on controlled testing.
