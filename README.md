# Network Scappy

**Network monitoring · IP reputation · Interactive firewall response**

`Python` · `Scapy` · `AbuseIPDB` · `UFW`

> **Project status — historical case study.** The original source code is no longer available. This README preserves the functionality I remember developing and a retrospective reconstruction of the architecture. It is not an executable release.

## Overview

Network Scappy was one of my early network security projects. I wanted to understand what was happening on a network, identify connected devices, inspect traffic by protocol, and investigate suspicious IP addresses without switching between separate command-line tools.

The idea was to combine packet analysis with threat intelligence and an interactive interface capable of blocking or unblocking unwanted IP addresses through the Linux firewall. It introduced me to the relationship between network visibility, investigation and defensive response.

## Capabilities

| Capability | Original project scope |
| --- | --- |
| Network traffic analysis | Capture and inspect packets using Scapy. |
| Protocol classification | Organize observed traffic, including DNS and HTTP. |
| IP reputation | Enrich IP addresses through AbuseIPDB. |
| Network discovery | Identify and count devices visible to the platform. |
| Connectivity checks | Use ping to assess IP reachability and basic availability. |
| Interactive investigation | Inspect network activity and IP status from a dashboard. |
| Defensive filtering | Identify unwanted or suspicious traffic and support IP-level filtering. |
| Active response | Block and unblock IP addresses using UFW. |

These capabilities are based on my recollection, not on surviving source code or independently verified test results. The original spam-detection criteria, host-discovery algorithm and automatic versus manual response behavior are no longer known.

## Architecture

The following diagrams reconstruct a coherent design from the remembered functionality. They are not recovered diagrams of the original implementation. Flask and Streamlit are remembered with uncertainty; their respective backend and dashboard roles below are a plausible design interpretation.

### 1. Component architecture

```mermaid
flowchart TB
    OP[Network operator]
    subgraph APP[Application layer - reconstructed]
        UI[Streamlit dashboard]
        API[Flask backend]
        CORE[Traffic and IP assessment]
        UI <-->|Queries and actions| API
        API <--> CORE
    end
    subgraph SENSOR[Network visibility]
        NIC[Monitored network interface]
        CAP[Scapy packet capture]
        PARSE[DNS / HTTP / IP metadata]
        HOST[Host inventory and ping checks]
        NIC --> CAP --> PARSE --> CORE
        HOST --> CORE
    end
    TI[AbuseIPDB API]
    FW[UFW on Linux]
    NET[Host or routed traffic]
    OP <--> UI
    CORE <-->|Public IP reputation| TI
    API <-->|Block / unblock / status| FW
    FW -->|Enforces policy on| NET
```

The capture and enforcement components have different responsibilities: Scapy observes traffic, while UFW enforces firewall policy. The dashboard is an operator interface, not a firewall itself.

### 2. Traffic and threat intelligence pipeline

```mermaid
flowchart TD
    A[Observed packet] --> B[Extract IP and protocol metadata]
    B --> C[Update traffic and host view]
    B --> D{Eligible public IP?}
    D -->|Yes| E[Request IP reputation]
    E --> F[Combine reputation with observed activity]
    D -->|No| G[Retain local network context]
    F --> H[Display assessment to operator]
    G --> H
    C --> H
    H --> I[Continue monitoring or investigate]
```

This is a logical reconstruction of the data flow. An AbuseIPDB reputation score provides context, not proof of malicious behavior. Private and reserved IP addresses should not be submitted to an external reputation service.

### 3. Defensive response workflow — proposed safer design

```mermaid
sequenceDiagram
    actor Operator
    participant UI as Dashboard
    participant API as Backend
    participant Policy as Policy checks
    participant FW as UFW
    Operator->>UI: Select IP and block or unblock
    UI->>API: Submit requested action
    API->>Policy: Validate IP, authorization and allowlist
    alt Action permitted
        Policy-->>API: Approved
        API->>FW: Apply scoped firewall action
        FW-->>API: Result and rule status
        API-->>UI: Verified outcome
        UI-->>Operator: Updated status
    else Action denied
        Policy-->>API: Rejected
        API-->>UI: Explain rejection
    end
```

The original project supported interactive UFW actions. The explicit authorization, allowlist and result-verification steps in this sequence are retrospective recommendations, not verified original features.

## Technology choices

| Technology | Role | Evidence status |
| --- | --- | --- |
| [Python](https://docs.python.org/3/) | Application and packet-processing logic | Recalled |
| [Scapy](https://scapy.readthedocs.io/) | Packet capture and protocol inspection | Recalled |
| [AbuseIPDB](https://docs.abuseipdb.com/) | External IP reputation | Recalled |
| [UFW](https://documentation.ubuntu.com/server/how-to/security/firewalls/) | Linux firewall enforcement | Recalled |
| [Flask](https://flask.palletsprojects.com/) | Possible backend service | Recalled, uncertain |
| [Streamlit](https://docs.streamlit.io/) | Possible interactive dashboard | Recalled, uncertain |
| ICMP | Echo-based reachability checks | Inferred from ping |

## Engineering limitations

- **Packet visibility:** on a switched network, a capture host generally cannot observe all other hosts' unicast traffic without an appropriate capture location or mirroring.
- **Device inventory:** observed or responding hosts are not necessarily a complete count of connected devices.
- **Encrypted protocols:** HTTPS and encrypted DNS limit what can be inferred from ordinary packet inspection.
- **Availability:** an ICMP timeout may indicate filtering rather than an offline device; ping does not establish application health.
- **Reputation:** shared addresses, NAT and outdated reports can lead to false positives.
- **Enforcement scope:** UFW controls the Linux host and, when explicitly configured, routed traffic traversing it; it does not automatically block traffic throughout a LAN.
- **Spam filtering:** IP-level blocking is not equivalent to reliable email or application-layer spam detection.

## Engineering retrospective

If I revisited this design today, I would introduce the following controls. They are design proposals only; no replacement implementation is being claimed.

| Area | Proposed improvement | Rationale |
| --- | --- | --- |
| Capture | Separate background worker and bounded event queue | Prevent dashboard stalls and unbounded memory growth |
| Intelligence | Cache lookups, enforce API quotas and handle outages | Reduce repeated calls and tolerate service failures |
| Persistence | SQLite for a small lab; configurable retention | Preserve metadata without storing unnecessary payloads |
| Access control | Authenticate operators and authorize firewall actions | Prevent unauthorized network-policy changes |
| Privilege isolation | Narrow privileged firewall interface; no root web server | Reduce impact of application compromise |
| Input handling | Strict IP parsing and safe process invocation | Prevent malformed rules and command injection |
| Response safety | Allowlist, temporary blocks, rollback and verified results | Reduce accidental lockouts and false-positive disruption |
| Auditability | Structured logs of decisions, actions and outcomes | Support investigation and accountability |
| Validation | Offline packet fixtures, mocked reputation API and isolated firewall tests | Validate behavior without affecting unrelated systems |

## Trust boundaries

The monitored network supplies untrusted input. External reputation data is advisory. The dashboard and backend should authenticate and authorize requests before reaching the privileged enforcement layer. API keys and sensitive traffic data should never be published; capture and firewall testing belong in environments I own or am authorized to administer.

## Project preservation

This repository is a record of an earlier experiment and the engineering lessons behind it. The source code, original screenshots and validation artifacts are unavailable in this repository. There are therefore no installation steps, fabricated screenshots, benchmark figures, release binaries or claims of production readiness.

Network Scappy explored ideas related to network detection and response (NDR), cyber threat intelligence and security automation, without claiming to be a complete enterprise NDR or SOAR platform. It provides historical context for my later interest in security operations and infrastructure engineering.

**Author:** [Mahdi Kajjar (AKu-r00)](https://github.com/AKu-r00)

---

*An engineering retrospective — preserving the idea, acknowledging the gaps, and learning from the design.*
