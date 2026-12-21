# Afukam's Project Journal

A public work log for ideas, experiments, and projects developed through hands-on learning.

## Completed Featured Project

### AWS Cowrie Honeypot + Wazuh SIEM Lab

<badge>PROJECT COMPLETE</badge>

An AWS-hosted defensive security lab using Cowrie to emulate an SSH service and Wazuh for telemetry collection, detection engineering, and investigation.

**Final status (December 20, 2026):** The planned lab work and controlled validation are complete. Cowrie telemetry was collected and parsed by Wazuh. Six custom rules (100010–100015) were tested, including a level-10 correlation alert after five controlled failed SSH attempts from the same source within 60 seconds. Phase 4 included a controlled public-exposure experiment on Cowrie TCP 2222. Four connection events were recorded during the observed exposure window; the activity came from the project owner's own test client, and unsolicited external attacker activity was not confirmed. The temporary public Security Group and UFW rules were removed after testing.

**Final infrastructure state:** Both EC2 instances were stopped to reduce ongoing compute charges. The NAT gateway was deleted. Temporary SSM interface endpoints were also deleted; the S3 gateway endpoint remained. The raw Cowrie archive was retained privately, while reviewed and sanitized evidence was published. The lab is no longer running as an active service.

- [Project phases, architecture, detections, and final outcomes](./AWS-Cowrie-Wazuh-SIEM-Lab.md)
- [December 19 finalization and AWS cost-containment journal](./journal/2026-12-19-finalization.md)
- [December 18 controlled exposure and detection validation journal](./journal/2026-12-18-phase-4.md)
- [December 2 detection and investigation work log](./journal/2026-12-02-siem.md)
- [Redacted Wazuh alert-review evidence (PDF)](./2026-12-02-wazuh-alert-review-REDACTED.pdf)
- [Phase 4 sanitized evidence and handling notes](./evidence/phase-4/README.md)
- [Evidence plan and completion checklist](./EVIDENCE-PLAN.md)
- [Detection engineering](./detections/README.md)
- [Brute-force investigation](./investigations/2026-12-02-ssh-brute-force.md)
- [Troubleshooting log](./TROUBLESHOOTING-LOG.md)
- [CVE-2026-99513 initial vulnerability assessment](./vulnerability-management/CVE-2026-99513-INITIAL-ASSESSMENT.md)

## Project Journal — Part II

Network security and firewall experimentation have their own second journal: [What-s-going-on-in-Afukam-s-head-II](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head-II).

Part I remains the home for the completed AWS Cowrie/Wazuh SIEM project, detection engineering, investigations, and related security work. Part II is where the separate network security lab and firewall build are documented.

## Other Projects

For completed or more structured cybersecurity work, see the [Cybersecurity Projects portfolio](https://github.com/Afukam/Cybersecurity-Projects).

## Documentation Principles

- Separate verified results from planned work.
- Record the environment and tools used.
- Never publish credentials, private keys, tokens, or sensitive access details.
- Sanitize public IP addresses, hostnames, usernames, and logs where appropriate.
- Include limitations and lessons learned rather than overstating results.
