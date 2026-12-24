## SOC Triage: Port Scanning Alert, Benign Disposition

**Source:** TryHackMe Introduction to SOC, simulated SIEM

**Severity:** P2 alert, closed benign

**MITRE ATT&CK:** T1046 Network Service Scanning

### Summary

Customers reported destination port unreachable for `yummyrecipesforme[.]com`. Capture shows DNS queries receiving ICMP port unreachable, so browsers never obtained the site IP.

### Evidence

| Item | Log | Meaning |
| --- | --- | --- |
| Time | 13:24:32.192571, first event | Start of failure in capture |
| Query | UDP port 53, ID 35084+, A? | Browser requesting IPv4 record |
| Reply | ICMP udp port 53 unreachable | No DNS service answering |
| Pattern | Repeated query, same error | Consistent failure, not a one-off drop |

No A record was ever returned, so no TCP connection to the website was even attempted. This rules out the web server itself as the first fault.

### Analysis

**Proven:** Known scanner host, intended vulnerability assessment activity, no evidence of compromise.

**Decision:** Document with the 5 Ws, close as benign, confirm with vulnerability team if procedure requires.

**Tuning:** Tag Nessus scans as expected VA activity at lower priority. Do not fully suppress, a compromised scanner would then be invisible.

### Verdict

Benign, authorised activity. Detection is not the same as malice, context determines disposition.
