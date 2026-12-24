## SOC Triage: Port Scanning Alert, Benign Disposition

**Source:** TryHackMe Introduction to SOC, simulated SIEM

**Severity:** P2 alert, closed benign

**MITRE ATT&CK:** T1046 Network Service Scanning

### Summary

SIEM alerted on port scanning from 10.0.0.8 to 10.0.0.3 on 12 June 2024, 17:24. Investigation identified the source host as Nessus, the authorised vulnerability scanner.

### Analysis

**Proven:** Known scanner host, intended vulnerability assessment activity, no evidence of compromise.

**Decision:** Document with the 5 Ws, close as benign, confirm with vulnerability team if procedure requires.

**Tuning:** Tag Nessus scans as expected VA activity at lower priority. Do not fully suppress, a compromised scanner would then be invisible.

### Verdict

Benign, authorised activity. Detection is not the same as malice, context determines disposition.
