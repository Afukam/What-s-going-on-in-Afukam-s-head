# Investigation: Controlled SSH Brute-Force Detection

**Date:** December 2, 2026  
**Platform:** Cowrie SSH honeypot + Wazuh 4.14.11  
**Investigation type:** Controlled detection validation  
**Outcome:** Correlation rule 100015 triggered as configured for the tested scenario.

## Executive summary

A controlled sequence of five failed SSH authentication attempts was generated against the project's own Cowrie honeypot. Wazuh generated five individual failed-authentication alerts under rule 100013 and then generated a level-10 correlation alert under rule 100015. The correlation rule grouped events from the same Cowrie JSON `src_ip` field within a 60-second window.

This was an owner-generated lab simulation. It is not evidence of an unknown or unsolicited external attacker.

## Scope and environment

- Log source: Cowrie JSON event log.
- Event type: `cowrie.login.failed`.
- Individual detection: rule `100013`, level 7.
- Correlation detection: rule `100015`, level 10.
- Destination service: Cowrie SSH listener, TCP port 2222.
- Test username: `fakeuser`.
- Correlation threshold: five matching events within 60 seconds from the same `src_ip`.

## Detection logic

Rule 100015 references failed-login rule 100013, uses a frequency threshold of five and a 60-second timeframe, and applies `<same_field>src_ip</same_field>` so the events must share the same dynamic Cowrie JSON source-IP value.

The rule raises a higher-severity alert when repeated failed authentication attempts occur in a short interval. It is an investigative signal, not proof that an attack or compromise occurred.

## Test procedure

1. Confirm the active Wazuh rules configuration includes rule 100015.
2. Run `sudo /var/ossec/bin/wazuh-analysisd -t` and verify exit code 0.
3. Restart Wazuh Manager and confirm it is active/running.
4. From the project owner's Mac client, initiate five failed SSH authentication attempts against the project's own Cowrie service within 60 seconds.
5. Search Wazuh for rule 100013 and confirm five individual alerts.
6. Search Wazuh for rule 100015 and inspect the correlation event.

## Observed timeline

| Event | UTC timestamp |
|---|---|
| 1 | 2026-12-02 14:10:35 |
| 2 | 2026-12-02 14:10:41 |
| 3 | 2026-12-02 14:10:44 |
| 4 | 2026-12-02 14:10:53 |
| 5 | 2026-12-02 14:10:56 |

The five events occurred within approximately 21 seconds, inside the configured 60-second window.

## Observed result

- Five individual failed-login alerts were visible under rule 100013.
- The individual events shared the same source-IP field value.
- A correlation alert was generated under rule 100015.
- The correlation alert reported level 10 and frequency 5.
- The alert's `previous_output` included the preceding matching failed-login events.
- The Wazuh Manager remained active/running after the rule change.

## Analyst interpretation

The sequence resembles repeated SSH password-guessing activity because multiple authentication failures occurred in a short interval. However, the source was the project owner's own controlled test client, so malicious intent must not be inferred.

In a real SOC investigation, the alert would prompt an analyst to:
- Review individual authentication events and surrounding activity.
- Check whether a successful login followed the failures.
- Compare source information with known asset ownership, NAT/proxy context, and threat intelligence.
- Review the targeted service and whether the source is expected.
- Preserve relevant telemetry and escalate according to the incident process.

## False-positive considerations and limitations

- Mistyped passwords, automated checks, and authorized security tests can produce repeated failures.
- NAT, proxies, and shared egress addresses can cause multiple users to appear under one source address.
- Attackers may distribute attempts across multiple source addresses or keep attempts below the threshold.
- This test validates one five-event, same-source scenario; it does not establish detection coverage for all brute-force techniques.
- The alert does not prove that a real host was compromised. Cowrie presents a simulated shell rather than a normal production SSH host.

## Evidence and privacy review

The supplied 12-page Wazuh dashboard screenshot set includes five individual rule 100013 failed-login alerts, event-detail records, and the rule 100015 correlation alert showing level 10 and frequency 5.

All visible IPv4 addresses and hostnames that encode IP addresses were covered with opaque redaction blocks before publication. OCR checks across all 12 pages found no remaining IPv4 address or IP-encoded hostname patterns. The fabricated test password remains visible and is explicitly identified as a synthetic lab value, not a real credential.

**Prepared evidence filename:** `2026-12-02-wazuh-alert-review-REDACTED.pdf`  
**Repository status:** Sanitized PDF committed to the repository root: [Redacted Wazuh alert-review evidence (PDF)](./2026-12-02-wazuh-alert-review-REDACTED.pdf).

Suggested evidence names:
- `01-individual-failed-login-events.pdf`
- `02-brute-force-correlation-alert.pdf`
- `03-rule-100015-configuration.png`
- `04-analysisd-validation.png`

## Conclusion

The configured Wazuh correlation rule successfully detected the controlled five-failure scenario. The test demonstrates end-to-end use of Cowrie authentication telemetry, Wazuh individual event rules, and frequency/timeframe correlation. Further tuning and false-positive review remain part of the project.
