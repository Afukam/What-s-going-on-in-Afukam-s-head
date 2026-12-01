# Afukam's Project Journal

A public work log for ideas, experiments, and projects I'm developing. This repository is where I connect the dots between what I'm learning, what I'm building, and what I want to investigate next.

## Current Featured Project

### AWS Cowrie Honeypot + Wazuh SIEM Lab

An AWS-hosted security monitoring lab using Cowrie to emulate an SSH service and Wazuh for telemetry collection, detection, and investigation.

**Current status (December 1, 2026):** The Cowrie JSON log is configured for monitoring by the Wazuh agent. Wazuh's built-in JSON decoder successfully parsed Cowrie events, and live alerts were observed for Cowrie successful SSH authentication (rule 100012) and reconnaissance command activity (rule 100014). Five custom rules, 100010–100014, have been developed/exercised, with further repeatable validation and evidence capture still required.

- [Project phases and progress](./AWS-Cowrie-Wazuh-SIEM-Lab.md)
- [December 1 SIEM work log](./journal/2026-12-01-siem.md)
- [Evidence plan](./EVIDENCE-PLAN.md)
- [Detection engineering](./detections/README.md)
- [Troubleshooting log](./TROUBLESHOOTING-LOG.md)
- [CVE-2026-99513 initial vulnerability assessment](./vulnerability-management/CVE-2026-99513-INITIAL-ASSESSMENT.md)

## Project Journal — Part II

Network security and firewall experimentation have their own second journal: [What-s-going-on-in-Afukam-s-head-II](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head-II).

Part I remains the home for the AWS Cowrie/Wazuh SIEM project, detection engineering, investigations, and related security work. Part II is where the separate network security lab and firewall build are documented. The workstreams may connect later, but their progress is tracked separately until integration is designed and tested.

## Other Ideas and Notes

This repository can also hold research questions, learning notes, project ideas, and reflections that do not yet belong in a finished portfolio project.

For completed or more structured cybersecurity work, see the [Cybersecurity Projects portfolio](https://github.com/Afukam/Cybersecurity-Projects).

## Documentation Principles

- Separate verified results from planned work.
- Record the environment and tools used.
- Never publish credentials, private keys, tokens, or sensitive access details.
- Sanitize public IP addresses, hostnames, usernames, and logs where appropriate.
- Include limitations and next steps rather than overstating results.
