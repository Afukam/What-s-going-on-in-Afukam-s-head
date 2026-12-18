# Phase 4 — Sanitized Cowrie Evidence

This directory contains reviewed, public-safe evidence from the December 18, 2026 controlled exposure and detection-validation exercise.

## Published artifact

- [`cowrie-phase4-sanitized.jsonl`](./cowrie-phase4-sanitized.jsonl) — sanitized Cowrie event sample in JSON Lines format (one JSON object per line).

The sample retains event type, UTC timestamp, SSH protocol, client version, key-exchange and algorithm-offer metadata, and session duration. It excludes source/destination IP addresses and ports, usernames, passwords, session identifiers, UUIDs, raw messages, sensor identifiers, and HASSH fingerprints.

## Event summary

| Event | Count |
|---|---:|
| `cowrie.session.connect` | 4 |
| `cowrie.session.closed` | 4 |
| `cowrie.login.failed` | 1 |
| `cowrie.client.version` | 1 |
| `cowrie.client.kex` | 1 |

The counts describe logged events, not a count of unique visitors. The observed activity came from the project owner's own test client. No unsolicited external attacker activity was confirmed.

## Handling rules

- Never add the original raw Cowrie archive or unredacted logs here.
- Do not include real credentials, public IPs, AWS account IDs, private hostnames, session IDs, or personally identifying information.
- Re-check every artifact before committing it.
- The raw archive is retained privately outside this repository.
- See the [Phase 4 journal](../../journal/2026-12-18-phase-4.md) for test conditions, Wazuh detection, lockdown, and limitations.
