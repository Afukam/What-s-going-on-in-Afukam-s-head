# Network Security Lab — Firewall Foundation

_Status: Started · Last updated: 2026-12-01_

## Why this lab exists

This is the beginning of a network security workstream that will eventually contribute to the wider AWS Cowrie + SIEM homelab. The goal is to learn how to design, build, configure, and validate a firewall, then apply the resulting network-security controls to the larger project at an appropriate stage.

The work is intentionally exploratory. The user has started the network security lab, but has not yet documented a firewall platform, topology, configuration, rules, or validation results. Those details will be added only after they are actually selected and tested.

## Initial milestone — 2026-12-01

- Started a dedicated network security lab.
- Defined the initial practical objective: build and configure a firewall.
- Identified a future integration point: apply the firewall and its validated policies to the wider Cowrie/SIEM project.

## Planned work

1. Define the lab's learning objectives, constraints, and success criteria.
2. Choose a suitable firewall platform and lab topology based on the available hardware/virtualization environment.
3. Document interfaces, addressing, routing, and trust boundaries before configuration.
4. Build the firewall in an isolated test environment.
5. Configure and test baseline policies, including default-deny inbound behaviour where appropriate.
6. Validate permitted and denied traffic with repeatable tests and retain sanitized evidence.
7. Document rule rationale, logs, troubleshooting, and limitations.
8. Assess how the validated firewall design can be applied to the AWS Cowrie/Wazuh environment without disrupting management access or exposing services unintentionally.

## Evidence checklist

- [ ] Lab topology and network diagram
- [ ] Firewall platform and version
- [ ] Interface and IP addressing plan
- [ ] Baseline policy/rule set
- [ ] Positive and negative traffic tests
- [ ] Firewall logging evidence
- [ ] Change and troubleshooting notes
- [ ] Integration plan for the Cowrie/SIEM environment

## Safety and documentation principles

- Keep initial firewall experiments isolated from production or personal networks.
- Preserve a recovery path before changing network or firewall rules.
- Do not publish credentials, private keys, public IPs, or sensitive network details.
- Distinguish planned controls from configured and validated controls.
- Do not describe the firewall as protecting the AWS honeypot until integration and validation are complete.

## Relationship to the project journal

This lab is part of the broader, evolving project journal. The work may develop in a non-linear order: experiments can begin independently, and their relevance to other projects may become clearer as the pieces connect. The aim is to document that process transparently rather than force every idea into a predetermined sequence.
