## SOC Triage: Port Scanning Alert, Benign Disposition

**Source:** TryHackMe Introduction to SOC, simulated SIEM

**Severity:** P2 alert, closed benign

**MITRE ATT&CK:** T1046 Network Service Scanning

### Summary

Customers reported destination port unreachable for `yummyrecipesforme[.]com`. Capture shows DNS queries receiving ICMP port unreachable, so browsers never obtained the site IP.

## Evidence

| Item | Detail |
| --- | --- |
| Alert | Port scanning detected by SIEM |
| Date and time | 12 June 2024, 17:24 |
| Source | 10.0.0.8, identified as Nessus scanner host |
| Destination | 10.0.0.3 |
| Activity | Multiple ports probed, consistent with vulnerability assessment |
| Compromise indicators | None observed |

| 5 Ws | Answer |
| --- | --- |
| Who | Nessus vulnerability scanner, 10.0.0.8 |
| What | Port scan against 10.0.0.3 |
| When | 12 June 2024, 17:24 |
| Where | Internal network, source to destination above |
| Why | Authorised vulnerability assessment activity |

### Analysis

**Proven:** Known scanner host, intended vulnerability assessment activity, no evidence of compromise.

**Decision:** Document with the 5 Ws, close as benign, confirm with vulnerability team if procedure requires.

**Tuning:** Tag Nessus scans as expected VA activity at lower priority. Do not fully suppress, a compromised scanner would then be invisible.

### Verdict

Benign, authorised activity. Detection is not the same as malice, context determines disposition.
