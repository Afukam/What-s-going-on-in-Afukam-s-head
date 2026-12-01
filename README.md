# Afukam's Project Journal

A public work log for ideas, experiments, and projects I'm developing. This repository is where I connect the dots between what I'm learning, what I'm building, and what I want to investigate next.

The focus here is on documenting progress honestly: what is complete, what is underway, what I learned, and what remains to be done.

## Current Featured Project

### AWS Cowrie Honeypot + Wazuh SIEM Lab

An AWS-hosted security monitoring lab using Cowrie to emulate an SSH service and Wazuh for security monitoring and investigation.

**Current status (November 30, 2026):** Wazuh dashboard and agent baseline confirmed. Two custom Wazuh rules for host authentication/privilege activity were tested: rule `100010` for successful privileged-access activity (level 5) and rule `100011` for failed sudo authentication (level 7). The temporary test account was removed. Cowrie-specific event ingestion into Wazuh is still unverified, so these rules must not be described as Cowrie detections.

- [Project phases, progress log, and next milestones](./AWS-Cowrie-Wazuh-SIEM-Lab.md)
- [Evidence plan and completion checklist](./EVIDENCE-PLAN.md)
- [Detection development workflow](./detections/README.md)
- [Troubleshooting log](./TROUBLESHOOTING-LOG.md)
- [Vulnerability management case study — CVE-2026-99513](./vulnerability-management/CVE-2026-99513-INITIAL-ASSESSMENT.md)

## Network Security Lab — Firewall Foundation

Started December 1, 2026. This workstream explores building and configuring a firewall, with the intention of applying validated network controls to the wider homelab later. The lab is at its starting stage; no firewall platform or rules are claimed as configured yet.

- [Network security lab notes and planned milestones](./network-security/README.md)

## Project Journal — Part II

The project journal is continuing as a second chapter to reflect an intentionally exploratory, connect-the-dots approach to learning. New ideas may begin independently and later connect to existing projects. A separate Part II repository is planned; its creation is not yet reflected here.

## Journal — Part II

The next chapter of this evolving project journal is now available: [What-s-going-on-in-Afukam-s-head-II](https://github.com/Afukam/What-s-going-on-in-Afukam-s-head-II). Part II documents new experiments, including the network security/firewall lab, and the process of connecting independent workstreams into a broader security environment.

## Other Ideas and Notes

This repository can also hold research questions, learning notes, project ideas, and reflections that don't yet belong in a finished portfolio project.

For completed or more structured cybersecurity work, see the [Cybersecurity Projects portfolio](https://github.com/Afukam/Cybersecurity-Projects).

## Documentation Principles

- Separate verified results from planned work.
- Record the environment and tools used.
- Never publish credentials, private keys, tokens, or sensitive access details.
- Sanitize public IP addresses, hostnames, usernames, and logs where appropriate.
- Include limitations and next steps rather than overstating results.
