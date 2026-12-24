## SOC Triage: DNS Resolution Failure

**Source:** Google Cybersecurity Professional Certificate lab, rewritten in my own words

**Tool:** tcpdump

**Severity:** Medium, site unreachable, no compromise evidence

**MITRE ATT&CK:** T1498 only if DoS is later confirmed

### Summary

SIEM alerted on port scanning from 10.0.0.8 to 10.0.0.3 on 12 June 2024 at 17:24. Source identified as the authorised Nessus vulnerability scanner, with no compromise indicators observed.

### Evidence

| Item | Log | Meaning |
| --- | --- | --- |
| Time | 13:24:32.192571, first event | Start of failure in capture |
| Query | UDP port 53, ID 35084+, A? | Browser requesting IPv4 record |
| Reply | ICMP udp port 53 unreachable | No DNS service answering |
| Pattern | Repeated query, same error | Consistent failure, not a one-off drop |

No A record was ever returned, so no TCP connection to the website was even attempted. This rules out the web server itself as the first fault.

### Analysis

**Proven:** DNS resolution failing on UDP 53.

**Suspected:** DNS service down, firewall blocking UDP 53, or DoS. This log alone does not prove DoS.

**Next checks:** DNS service status, recent firewall changes, test against known-good resolver, check DNS traffic volume.

### Verdict

True positive availability incident. Escalate to network / security engineering. No containment required yet.
