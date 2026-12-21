# December 19, 2026 — Finalization and AWS Cost Containment

## Purpose

Close out the AWS Cowrie + Wazuh SIEM homelab after the technical validation and evidence work were completed. The goal was to stop the lab from running unnecessarily and remove selected network resources while retaining sanitized portfolio evidence.

## Final actions recorded

- Stopped the Cowrie honeypot EC2 instance.
- Stopped the Wazuh EC2 instance.
- Deleted the NAT gateway used by the private-network configuration.
- Deleted the temporary Systems Manager and ssmmessages interface VPC endpoints.
- The S3 gateway VPC endpoint remained.
- Temporary public inbound access to Cowrie TCP 2222 had already been removed during the Phase 4 lockdown.
- The matching temporary UFW rule was removed.
- The raw Cowrie archive remained private; the reviewed sanitized JSONL evidence remained in the public repository.

## Why the instances were stopped

The lab's implementation, controlled validation, investigation, and evidence collection were complete. Stopping both EC2 instances avoids continuing their compute runtime while preserving the ability to review the existing public documentation and evidence.

## Cost and resource caveat

Stopping an EC2 instance does not delete its EBS volumes, and retained storage or other AWS resources may continue to incur charges. This journal records the resources known to have been stopped or deleted at the time of closeout. It is not a live inventory of the AWS account and does not guarantee that all project-related charges have ended.

Before treating the account as free of project costs, review the AWS Billing console and inspect resources across all regions, including EBS volumes, snapshots, Elastic IP addresses, load balancers, NAT gateways, VPC endpoints, and other billable services.

## Security and evidence handling

- No raw Cowrie log archive or credentials were added to the repository.
- The Phase 4 JSONL evidence is a sanitized derivative.
- The Wazuh dashboard was kept private.
- The public honeypot rule was removed after the controlled test.
- The final write-up explicitly distinguishes owner-generated test traffic from unsolicited external attacker activity.

## Project outcome

The AWS Cowrie + Wazuh SIEM homelab is complete and shut down. Its portfolio record includes the implementation journal, detection inventory, investigation notes, troubleshooting history, redacted Wazuh alert-review PDF, and sanitized Phase 4 Cowrie event sample.

Further work should be treated as a new project or a clearly scoped extension rather than leaving this completed lab described as ongoing.
