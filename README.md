# Portfolio-Incident-Repo


File 1: `01-syn-flood-dos-wireshark.md`

SOC Triage: TCP SYN Flood DoS Attack

**Source:** Google Cybersecurity Professional Certificate lab, Wireshark log analysis, rewritten in my own words
**Tool:** Wireshark
*Severity:* High, legitimate customers unable to reach the sales page
**MITRE ATT&CK:** T1498.001 Direct Network Flood

## Summary

Customers could not load /sales.html. Wireshark capture shows normal traffic at first, then a flood of TCP SYN packets from a single source, after which legitimate connections begin failing with resets and timeouts.

## Evidence

Phase	Packets	Evidence	Meaning
Normal	47 to 51	198.51.100.23 handshake to 192.0.2.1:443, GET /sales.html, 200 OK	Baseline, service healthy
Normal	55 to 62	198.51.100.14 same pattern, 200 OK	Second healthy customer
Attack	52 onwards, 3.39s	203.0.113.0:54770 repeated [SYN] Seq=0 to 192.0.2.1:443, 150+ packets to 51.82s	SYN flood, handshakes not completed
Impact	73, 80, 85, 121	Legitimate clients 198.51.100.16, .7, .22, .9 receive [RST, ACK]	Connections reset under load
Impact	77	198.51.100.5 receives HTTP 504 Gateway Time-out	Server unable to respond in time

## Analysis

**Proven:** One source flooded the server with SYN packets from 3.39 seconds onwards, and legitimate failures started only after the flood began.
**Suspected:** Spoofed source traffic. Every SYN uses the same source port 54770, Seq=0, and a .0 address, which is not normal client behaviour.
**Lab note:** IPs are documentation ranges. HTTP over port 443 in the log is a simulation artefact, real traffic on 443 would be TLS.

## Remediation

- Rate-limit SYN packets per source at firewall / load balancer
- Enable SYN cookies so half-open connections do not exhaust server memory
- Alert in SIEM on SYN rate spike and RST / 504 increase together
- Engage upstream provider / DDoS mitigation if volume grows beyond one source

## Verdict

True positive DoS. Escalate to network engineering with packets 47 to 85 as evidence. Block / rate-limit the flooding source, do not close as a server fault.

---

File 2: `02-http-malware-compromise.md`

SOC Triage: Website Compromise and Malware Download

**Source:** Google Cybersecurity Professional Certificate lab, rewritten in my own words
**Tools:** Sandbox, tcpdump, source code review
**Severity:** High, legitimate site serving malware
**Protocol:** HTTP, Application layer
**MITRE ATT&CK:** T1110 Brute Force, T1078 Valid Accounts, T1189 Drive-by Compromise, T1204.002 Malicious File

## Summary

http://yummyrecipesforme.com prompted customers to download a file, after which computers slowed and browsers redirected to http://greatrecipesforme.com. The owner was also locked out of the admin account, indicating site takeover, not a customer-side fault.

## Evidence

Time	Evidence	Meaning
14:18:32	DNS A? http://yummyrecipesforme.com, reply 203.0.113.22	DNS succeeded
14:18:36	TCP handshake, HTTP GET /	Normal site visit over HTTP
14:20:32	DNS A? http://greatrecipesforme.com, reply 192.0.2.17	New lookalike domain resolved
14:25:29	Handshake and GET / to http://greatrecipesforme.com	Redirect after file execution.
The download itself is inside the truncated port 80 traffic, so the log proves HTTP delivery and redirect, not the file contents. The 5-minute gap before connecting to the fake site is consistent with user execution time.

## Analysis

**Proven:** Injected code on the legitimate site, malware prompt, redirect to lookalike domain, admin lockout.
**Suspected:** Attacker accessed admin with a default / guessed password, then changed it.
**Key point:** DNS worked correctly both times. HTTP was the delivery protocol.

## Remediation

- Remove injected code, restore from clean backup, force admin reset, notify customers
- Ban default and previously used passwords, require 15+ character passwords
- Enforce MFA with one-time code
- Alert on repeated failed admin logins and website file changes

## Verdict

True positive compromise. Contain first, then harden credentials.

---

File 3: `03-dns-icmp-failure.md`

SOC Triage: DNS Resolution Failure

**Source:** Google Cybersecurity Professional Certificate lab, rewritten in my own words
**Tool:** tcpdump
**Severity:** Medium, site unreachable, no compromise evidence
**MITRE ATT&CK:** T1498 only if DoS is later confirmed

## Summary

Customers reported destination port unreachable for http://yummyrecipesforme.com. Capture shows DNS queries receiving ICMP port unreachable, so browsers never obtained the site IP.

## Evidence

Item	Log	Meaning
Time	13:24:32.192571	First event
Query	UDP port 53, ID 35084+, A?	Browser requesting IPv4 record
Reply	ICMP udp port 53 unreachable	No DNS service answering
Pattern	Repeated query, same error	Consistent failure
Analysis
**Proven:** DNS resolution failing on UDP 53.
**Suspected:** DNS service down, firewall blocking UDP 53, or DoS. This log alone does not prove DoS.
**Next checks:** DNS service status, recent firewall changes, test against known-good resolver, check DNS traffic volume.

## Verdict

True positive availability incident. Escalate to network / security engineering. No containment required yet.

---

File 4: `04-port-scan-siem-triage.md`

SOC Triage: Port Scanning Alert, Benign Disposition

**Source:** TryHackMe Introduction to SOC, simulated SIEM
**Severity:** P2 alert, closed benign
**MITRE ATT&CK:** T1046 Network Service Scanning

## Summary

SIEM alerted on port scanning from 10.0.0.8 to 10.0.0.3 on 12 June 2024, 17:24. Investigation identified the source host as Nessus, the authorised vulnerability scanner.

## Analysis

**Proven:** Known scanner host, intended vulnerability assessment activity, no evidence of compromise.
**Decision:** Document with the 5 Ws, close as benign, confirm with vulnerability team if procedure requires.
**Tuning:** Tag Nessus scans as expected VA activity at lower priority. Do not fully suppress, a compromised scanner would then be invisible.

## Verdict

Benign, authorised activity. Detection is not the same as malice, context determines disposition.







http://README.md for the repo

Cybersecurity Portfolio: SOC Incident Triage

Four incident investigations demonstrating different triage skills, each with evidence, proven vs suspected analysis, MITRE ATT&CK mapping, and a documented verdict.
Report	Skill demonstrated	Verdict
01 SYN Flood DoS	Wireshark, TCP handshake analysis	True positive, escalate
02 HTTP Malware Compromise	tcpdump, root cause analysis	True positive, contain
03 DNS / ICMP Failure	tcpdump, protocol analysis	Availability incident, escalate
04 Port Scan SIEM Triage	SIEM alert handling, disposition	Benign, close
Tools: Wireshark, tcpdump, simulated SIEM, sandbox analysis.
