# DNS Incident Investigation | Network Traffic Analysis

![Domain](https://img.shields.io/badge/Domain-Network_Security-245A81)
![Tool](https://img.shields.io/badge/Tool-tcpdump-397367)
![Environment](https://img.shields.io/badge/Environment-Simulated_Lab-64748B)

## Overview

This case study investigates a DNS resolution failure using a supplied `tcpdump` traffic capture. The objective is to identify the affected network service, interpret the error messages and develop a hypothesis supported by the available evidence.

**Training context:** Google Cybersecurity Professional Certificate — Course 3: *Connect and Protect: Networks and Network Security*.

This is a simulated training exercise, not a production security incident. The traffic capture was supplied as part of the course; I did not collect it from a live network. This write-up documents my learning and analysis, rather than an operational remediation.

## Incident summary

Users reported that they were unable to access `www.yummyrecipesforme.com` and encountered a destination port unreachable error. In the scenario, a cybersecurity analyst reproduced the issue and used `tcpdump` to inspect network traffic while attempting to access the website again.

The supplied capture contains three DNS queries sent over UDP and three ICMP error messages indicating that UDP port 53 was unreachable. No successful DNS response appears in the excerpt.

## Investigation methodology

I organised the investigation around a nine-step troubleshooting workflow. The supplied evidence supports the investigation and a preliminary hypothesis; the remaining steps describe proposed actions, not work performed in the lab.

| Step | Application to this incident | Status |
| --- | --- | --- |
| 1. Observation | Users cannot access the website. | Reported in scenario |
| 2. Evidence | Inspect the supplied `tcpdump` capture. | Analysed |
| 3. Analysis | Identify unsuccessful DNS queries and ICMP errors. | Analysed |
| 4. Hypothesis | DNS service may not be listening on UDP port 53. | Unconfirmed |
| 5. Validation | Check the DNS service, listening ports and firewall rules. | Proposed |
| 6. Resolution | Restore the affected service or correct its configuration, if confirmed. | Proposed |
| 7. Verification | Repeat DNS queries and test website accessibility. | Proposed |
| 8. Reporting | Document evidence, findings, limitations and next steps. | Case study |
| 9. Prevention | Monitor DNS availability and configure service alerts. | Proposed |

## Evidence and traffic analysis

### Network components

| Component | Observed value |
| --- | --- |
| Source IP address | `192.51.100.15` |
| Source UDP port | `52444` |
| DNS server IP address | `203.0.113.2` |
| Destination UDP port | `53` |
| Requested domain in the log | `yummyrecipesforme.com` |
| DNS record type | A (IPv4 address) |
| DNS transaction ID | `35084` |
| Error message | `udp port 53 unreachable` |

The scenario refers to `www.yummyrecipesforme.com`, whereas the supplied capture shows a query for `yummyrecipesforme.com`. The table preserves the domain exactly as shown in the capture.

### Timeline

| DNS request | ICMP error response | Result |
| --- | --- | --- |
| 13:24:32 | 13:24:36 | UDP port 53 unreachable |
| 13:26:32 | 13:27:15 | UDP port 53 unreachable |
| 13:28:32 | 13:28:50 | UDP port 53 unreachable |

The first recorded query occurred at 13:24:32 and the first recorded error at 13:24:36. All three observed queries failed. The exact time of the initial customer report and the actual start of the incident are not provided.

### Communication flow

```mermaid
sequenceDiagram
    participant C as Client (192.51.100.15)
    participant D as DNS server (203.0.113.2)
    C->>D: DNS A query over UDP (destination port 53)
    D-->>C: ICMP Destination Unreachable (Port Unreachable)
    Note over C: No successful DNS resolution in capture
```

### Protocol interpretation

| Protocol | Role in this case |
| --- | --- |
| DNS | Resolves domain names to IP addresses. |
| UDP | Carries the observed DNS queries to destination port 53. |
| IP | Identifies the source and destination of packets. |
| ICMP | Reports that the destination UDP port is unreachable. |
| HTTPS | Would normally be used to access the website after successful name resolution; it is not shown in the supplied excerpt. |

The repeated ICMP Destination Unreachable messages indicate that the DNS queries could not be delivered to the destination UDP port. The immediate problem is DNS resolution, rather than a demonstrated failure of the web server itself.

## Findings and root cause hypothesis

The strongest initial hypothesis is that the DNS service was unavailable or was not listening on UDP port 53. An incorrect service configuration or a firewall actively rejecting UDP traffic could also explain the observed errors.

The capture does not establish why the port was unreachable. In particular, it does not provide sufficient evidence to confirm a denial-of-service (DoS) attack, a compromise or any other malicious activity.

**Incident status:** According to the scenario, the issue was escalated to the supervisor and was being handled by security engineers. The final root cause and resolution are not provided.

## Proposed validation and remediation

The following are recommended checks for an authorised administrator in a suitable environment. They were not executed as part of this exercise.

1. Verify that the DNS service is running and listening on UDP port 53.
2. Inspect the DNS service configuration, server logs and firewall rules for the cause of the rejection.
3. If the hypothesis is confirmed, restore the service or correct the relevant configuration through the appropriate change process.
4. Repeat the DNS query and verify that a valid DNS response is returned.
5. Test website accessibility and monitor for recurring errors.

Example diagnostic commands for a Linux-based lab with an authorised DNS server:

```bash
# On the DNS server: check listening UDP sockets
sudo ss -lunp

# From the client: query the configured lab DNS server
# Replace LAB_DNS_IP with the authorised server's IP address
dig @LAB_DNS_IP yummyrecipesforme.com A

# Capture relevant traffic on the lab interface
sudo tcpdump -nn 'udp port 53 or icmp'
```

The commands above are illustrative. The supplied scenario does not establish the server operating system or DNS software, and its IP addresses should not be treated as live lab targets.

## Lessons learned

- Distinguish the affected application service (DNS), the transport protocol (UDP) and the protocol reporting the error (ICMP).
- Use timestamps, IP addresses, ports and repeated errors to support technical findings.
- Separate observed facts from suspected root causes.
- Do not classify an availability issue as a cyberattack without supporting evidence.
- Validate hypotheses and verify recovery before closing an incident.

## Skills demonstrated

`Network traffic interpretation` · `DNS` · `UDP` · `ICMP` · `Incident analysis` · `Technical documentation` · `Troubleshooting methodology`

## Attribution

Based on a simulated network-layer communication exercise from the Google Cybersecurity Professional Certificate on Coursera. This repository presents a study-oriented case analysis, not the original course assignment, answer sheet or a claim of live incident response experience.
