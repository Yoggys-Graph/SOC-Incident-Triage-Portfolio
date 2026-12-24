## SOC Triage: TCP SYN Flood DoS Attack

**Source:** Google Cybersecurity Professional Certificate lab, Wireshark log analysis, rewritten in my own words

**Tool:** Wireshark

**Severity:** High, legitimate customers unable to reach the sales page

**MITRE ATT&CK:** T1498.001 Direct Network Flood

### Summary

Customers could not load /sales.html. Wireshark capture shows normal traffic at first, then a flood of TCP SYN packets from a single source, after which legitimate connections begin failing with resets and timeouts.

### Evidence

![Wireshark packets 47 to 64, normal HTTP 200 traffic then SYN flood starts](screenshots/01a-syn-flood-start.jpg)

*Packets 47 to 64: normal customers get 200 OK, SYN flood from 203.0.113.0 starts at packet 52.*

![Wireshark packets 63 to 81, legitimate clients receiving RST and 504 during SYN flood](screenshots/01b-syn-flood-impact.jpg)

*Packets 63 to 81: legitimate clients now receive RST resets and a 504 Gateway Time-out while the flood continues.*

| Phase | Packets | Evidence | Meaning |
| --- | --- | --- | --- |
| Normal | 47 to 51 | 198.51.100.23 handshake, GET /sales.html, 200 OK | Baseline, service healthy |
| Attack | 52 onwards | 203.0.113.0 repeated SYN Seq=0 | SYN flood |
| Impact | 73, 80, 85 | Legitimate clients receive RST, ACK | Connections reset |
| Impact | 77 | 198.51.100.5 receives 504 Gateway Time-out | Server overloaded |

### Analysis

**Proven:** One source flooded the server with SYN packets from 3.39 seconds onwards, and legitimate failures started only after the flood began.

**Suspected:** Spoofed source traffic. Every SYN uses the same source port 54770, Seq=0, and a .0 address, which is not normal client behaviour.

**Lab note:** IPs are documentation ranges. HTTP over port 443 in the log is a simulation artefact, real traffic on 443 would be TLS.

### Remediation

- Rate-limit SYN packets per source at firewall / load balancer
- Enable SYN cookies so half-open connections do not exhaust server memory
- Alert in SIEM on SYN rate spike and RST / 504 increase together
- Engage upstream provider / DDoS mitigation if volume grows beyond one source.

### Verdict

True positive DoS. Escalate to network engineering with packets 47 to 85 as evidence. Block / rate-limit the flooding source, do not close as a server fault.
