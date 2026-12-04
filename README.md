# Graylog 7 — Home Lab SIEM Platform

> A single-node Graylog 7.1 SIEM with OpenSearch and MongoDB that receives every log source in the lab through 8 inputs and 12 streams, and runs the detection rules.

![Category](https://img.shields.io/badge/category-security_operations-C53030?style=flat-square) ![Graylog](https://img.shields.io/badge/Graylog-7.1-FF3633?style=flat-square&logo=graylog&logoColor=white) ![OpenSearch](https://img.shields.io/badge/OpenSearch-2.19-005EB8?style=flat-square&logo=opensearch&logoColor=white) ![Status](https://img.shields.io/badge/status-production-2F855A?style=flat-square)

## At a Glance

| | |
|---|---|
| **Category** | Security Operations |
| **Stack** | Graylog 7.1 · OpenSearch 2.19 · MongoDB 8.0 · Ubuntu 24.04 |
| **Scale** | 8 inputs · 12 streams · 42 detection rules · Linux, Windows, hypervisor, NAS, network, scanner, and honeypot sources |
| **Status** | In production since 2025 |
| **Operations guide** | [OPERATIONS.md](./OPERATIONS.md) |

---

## 1 — Overview

I wanted one place to search and alert on everything the lab produces: authentication on every Linux host, hypervisor and cluster events, NAS health, network controller logs, vulnerability scan results, Windows event logs, and honeypot hits.

Graylog is that place. It runs on a dedicated VM with its two backends — OpenSearch for indexing and MongoDB for configuration — installed as native packages. Sources don't talk to it directly: a Cribl Stream router in front filters noise and normalizes formats, then forwards each source to its own Graylog input. Graylog then routes messages into streams, and detection rules alert on them.

The design separates concerns: Cribl decides *what* to keep, Graylog decides *where it goes and when to alert*.

---

## 2 — Architecture

```mermaid
flowchart TD
  SRC["Lab sources<br/>Linux · Proxmox · NAS<br/>network · Windows"]:::node --> CRIBL["Cribl Stream<br/>filter · normalize · enrich"]:::node
  SCAN["OpenVAS exports"]:::node --> CRIBL
  HONEY["Honeypot"]:::node --> IN
  CRIBL --> IN["Graylog inputs<br/>one TCP input per source"]:::focus
  subgraph vm["SIEM VM"]
    direction TB
    IN --> PL["JSON-flatten pipeline<br/>host · app · severity"]:::node
    PL --> ST["Streams<br/>12 by source and purpose"]:::focus
    ST --> DET["42 event definitions<br/>detections and alerts"]:::alert
    ST --> OS[("OpenSearch<br/>indices")]:::store
    MDB[("MongoDB<br/>config")]:::store
  end
  style vm fill:#F7FAFC,stroke:#CBD5E0,color:#1A202C
  classDef node  fill:#EDF2F7,stroke:#4A5568,color:#1A202C
  classDef focus fill:#EBF4FF,stroke:#2B6CB0,color:#1A202C,stroke-width:2px
  classDef alert fill:#FFF5F5,stroke:#C53030,color:#1A202C,stroke-width:2px
  classDef store fill:#F0FFF4,stroke:#2F855A,color:#1A202C
```

Each source gets its own input port, so a misbehaving source can be throttled or stopped without touching the others. Streams split traffic by purpose (Linux Auth, Linux System, Proxmox Cluster, Honeypot Alerts, and others) and are what the detections run against.

### 2.1 Inputs

| Input | Type | Port | Source |
|-------|------|------|--------|
| linux-syslog | Syslog TCP | 5140 | Linux hosts via Cribl |
| truenas-syslog | Raw TCP | 5141 | NAS via Cribl |
| network-syslog | Raw TCP | 5142 | Network appliances via Cribl |
| omada-sdn | Raw TCP | 20005 | Network controller via Cribl, with threat-intel enrichment |
| proxmox | Raw TCP | 20015 | Hypervisors via Cribl |
| openvas | Raw TCP (JSON) | 20025 | Vulnerability scan findings via Cribl |
| windows-nxlog | Raw TCP | 20035 | Windows event logs via NXLog |
| opencanary-honeypot | Raw TCP | 1514 | Honeypot alerts, direct |

---

## 3 — Design Decisions

- **Router in front of the SIEM.** Cribl drops routine noise (cron sessions, DHCP renewals, NTP sync, healthy SMART checks) before it reaches the index, so storage and search time go to security-relevant events. Sources only need to know one destination.
- **One input per source.** Separate ports make it obvious which source is noisy or silent, and let me stop one without affecting the rest.
- **Heavy parsing upstream, light parsing here.** Vendor-specific parsing and enrichment happen in Cribl. In Graylog, one JSON-flatten pipeline lifts the base syslog fields (host, app, severity) to top level so detections can group by host, then stream rules route by content.
- **Native packages, single node.** Graylog, OpenSearch, and MongoDB run as systemd services on one VM. For one node, that's easier to inspect and recover than nested containers, and the lab doesn't need clustered search.
- **OpenSearch listens only on localhost.** Graylog is its only client, so the index has no reason to be reachable from the network; that removes the need for TLS and authentication on a single-node backend.
- **`host` CPU type for MongoDB.** MongoDB 8 needs AVX. Passing the host CPU through gives up live migration for this one VM, a trade I accepted for the SIEM.

---

## 4 — Incidents & Lessons

### 4.1 SIEM 12 hours behind at 22 messages per second

Graylog fell about 12.5 hours behind on every source with a journal backlog near a million messages — while inbound traffic was only about 22 messages per second. The process buffer was full and the output buffer idle, so the bottleneck was message processing, not OpenSearch.

Graylog's per-filter timing showed 49 ms per message, 99% of it in stream matching. Four stream rules were written as `.*(pattern).*`. Graylog already matches with `find()`, so the wrapper changed nothing about what matched — but the leading `.*` made every *non-matching* message backtrack quadratically. On 2 vCPUs, throughput capped at about 20 msg/s, so any burst created a backlog that never drained.

I removed the wrappers through the API after proving equivalence: 24,036 sample comparisons, zero mismatches. The new rules ran about 3,000× faster on a 3 KB message, output jumped from ~22 to ~600 msg/s within a minute, and the backlog drained with no restart.

### 4.2 Lessons

- When a pipeline is slow, find which stage is saturated before tuning anything — the buffers told me where to look.
- A regex that "works" can still be a performance bug; leading `.*` on an unanchored matcher is pure cost.
- Prove a fix is behavior-preserving before applying it to a security control.

---

## 5 — Quirks & Gotchas

| Gotcha | Notes |
|--------|-------|
| MongoDB needs AVX | Without it, `mongod` dies with `Illegal instruction`. Use CPU type `host`. |
| OpenSearch demo config | Its post-install script can fail and leave `dpkg` broken. Comment out the demo block and run `dpkg --configure -a`. |
| `elasticsearch_hosts` | Graylog 7 still uses this key name to point at OpenSearch. There is no `opensearch_hosts`. |
| Start order | MongoDB → OpenSearch → Graylog. Starting Graylog first can break login. |
| `vm.max_map_count` | OpenSearch refuses to start below 262144. |
| Single-node replicas | Index replicas can't be assigned on one node, so cluster health may report yellow; it isn't data loss. |

---

## 6 — What This Demonstrates

- SIEM architecture: separating collection, routing, indexing, and detection
- Log source onboarding across Linux, Windows, hypervisor, storage, network, scanner, and deception sources
- Performance diagnosis from internal metrics down to a regex backtracking root cause
- Safe change practice on a security control: backup, equivalence testing, then apply
- Operating a stateful Java and database stack: dependency order, memory, kernel tuning

---

**Related:** [Detection-Engineering-Runbook](https://github.com/jared-labs/Detection-Engineering-Runbook) · [Cribl-Runbook](https://github.com/jared-labs/Cribl-Runbook) · [OpenVAS-to-Graylog-Pipeline](https://github.com/jared-labs/OpenVAS-to-Graylog-Pipeline)

<sub>Part of the [jared-labs](https://github.com/jared-labs) home lab portfolio · Sanitized for public use · Last updated 2026-12-04</sub>
