# Afukam's Project Journal

A public work log for ideas, experiments, and projects I'm developing.

## Current Featured Project

### AWS Cowrie Honeypot + Wazuh SIEM Lab

An AWS-hosted security monitoring lab using Cowrie to emulate an SSH service and Wazuh for telemetry collection, detection, and investigation.

**Current status (December 2, 2026):** Cowrie JSON telemetry is being collected and parsed by Wazuh. Six custom rules (100010–100015) have been exercised. A controlled five-attempt SSH failure simulation triggered rule 100015 (level 10) after five failures from the same source IP within 60 seconds. Alert investigation is documented, and the 12-page dashboard evidence has been reviewed and sanitized to remove visible IP addresses and IP-encoded hostnames. The sanitized 12-page PDF is committed in the repository: [Redacted Wazuh alert-review evidence (PDF)](./2026-12-02-wazuh-alert-review-REDACTED.pdf). The honeypot remains under controlled access; unsolicited public exposure has not been enabled.

- [Project phases and progress](./AWS-Cowrie-Wazuh-SIEM-Lab.md)
- [December 2 detection and investigation work log](./journal/2026-12-02-siem.md)
- [Redacted Wazuh alert-review evidence (PDF)](./2026-12-02-wazuh-alert-review-REDACTED.pdf)
- [Evidence plan](./EVIDENCE-PLAN.md)
- [Detection engineering](./detections/README.md)
- [Brute-force investigation](./investigations/2026-12-02-ssh-brute-force.md)
- [Troubleshooting log](./TROUBLESHOOTING-LOG.md)
- [CVE-2026-99513 initial vulnerability assessment](./vulnerability-management/CVE-2026-99513-INITIAL-ASSESSMENT.md)

## Project Journal — Part II

Network security and firewall experimentation have their own second journal: [What-s-going-on-in-Afukam-s-head-II](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head-II).

Part I remains the home for the AWS Cowrie/Wazuh SIEM project, detection engineering, investigations, and related security work. Part II is where the separate network security lab and firewall build are documented.

## Other Ideas and Notes

For completed or more structured cybersecurity work, see the [Cybersecurity Projects portfolio](https://github.com/Afukam/Cybersecurity-Projects).

## Documentation Principles

- Separate verified results from planned work.
- Record the environment and tools used.
- Never publish credentials, private keys, tokens, or sensitive access details.
- Sanitize public IP addresses, hostnames, usernames, and logs where appropriate.
- Include limitations and next steps rather than overstating results.
