# Cybersecurity Portfolio: SOC Incident Triage

Four incident investigations demonstrating different triage skills, each with evidence, proven vs suspected analysis, MITRE ATT&CK mapping, and a documented verdict.

| Report | Skill Demonstrated | Verdict |
| --- | --- | --- |
| [01 SYN Flood DoS](01-syn-flood-dos-wireshark.md) | Wireshark, TCP handshake analysis | True positive, escalate |
| [02 HTTP Malware Compromise](02-http-malware-compromise.md) | tcpdump, root cause analysis | True positive, contain |
| [03 DNS / ICMP Failure](03-dns-icmp-failure.md) | tcpdump, protocol analysis | Availability incident, escalate |
| [04 Port Scan SIEM Triage](04-port-scan-siem-triage.md) | SIEM alert handling, disposition | Benign, close |

**Tools:** Wireshark, tcpdump, simulated SIEM, sandbox analysis
