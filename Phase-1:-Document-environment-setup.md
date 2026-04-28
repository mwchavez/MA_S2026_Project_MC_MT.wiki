# Phase 1: Lab Environment Setup

## Overview

This phase documents the design and implementation of a fully isolated malware analysis lab used to study the behavior of the URSNIF (Gozi/ISFB) banking trojan. The lab is built using a virtualized architecture that enables safe detonation, monitoring, and analysis of malicious artifacts without risk to the host system or external networks.

The environment consists of three virtual machines deployed across two logically separated virtual networks. This segmentation allows controlled interaction between analysis systems while maintaining strict containment of malicious traffic.

---

## Lab Architecture

The lab follows a hub-and-spoke model centered around a network monitoring node.

**Components:**
- **Security Onion VM** – Network monitoring and detection
- **REMnux VM** – Linux-based malware analysis
- **FlareVM VM** – Windows-based malware analysis and detonation

**Network Design:**
- **Analysis Network (Internal LAN)** – Used for malware execution and monitoring
- **Management Network (Host-Only)** – Used for analyst access and administration

---

## Virtual Machine Specifications

### 1. Security Onion (Network Sensor)

| Component        | Specification                  |
|-----------------|-------------------------------|
| OS              | Security Onion (Ubuntu-based) |
| RAM             | 8–12 GB                       |
| CPU             | 4 cores                       |
| Disk            | 200 GB                        |
| Network Adapter 1 | Internal Network (Analysis)  |
| Network Adapter 2 | Host-Only (Management)       |

**Role:**
- Runs Suricata (IDS) and Zeek (network analysis)
- Captures and analyzes all traffic from the analysis network
- Provides dashboards and logs for investigation
<img width="667" height="457" alt="image" src="https://github.com/user-attachments/assets/e29af8d4-a723-4498-aef5-78928729950b" />

---

### 2. REMnux (Linux Analysis Workstation)

| Component        | Specification           |
|-----------------|------------------------|
| OS              | Ubuntu (REMnux distro) |
| RAM             | 4–8 GB                 |
| CPU             | 2–4 cores              |
| Disk            | 100 GB                 |
| Network Adapter  | Internal Network       |

**Role:**
- Static analysis of malware samples
- Network simulation services (Fake DNS, INetSim if used)
- Artifact extraction and decoding
<img width="715" height="334" alt="image" src="https://github.com/user-attachments/assets/6d6c8701-a4cf-4624-9dc1-527b2c8db42c" />

---

### 3. FlareVM (Windows Analysis Workstation)

| Component        | Specification        |
|-----------------|---------------------|
| OS              | Windows 10/11       |
| RAM             | 6–8 GB              |
| CPU             | 2–4 cores           |
| Disk            | 150 GB              |
| Network Adapter  | Internal Network    |

**Role:**
- Malware execution (detonation environment)
- Dynamic and behavioral analysis
- Debugging and reverse engineering
<img width="1005" height="886" alt="image" src="https://github.com/user-attachments/assets/a044b393-dcb7-47bd-a689-516a45eb45af" />

---

## Network Topology

### Logical Layout

| VM             | Interface | Network    | IP Address    |
|----------------|----------|------------|---------------|
| Security Onion | eth0     | Management | 192.168.56.10 |
| Security Onion | eth1     | Analysis   | 10.0.2.10     |
| REMnux         | eth0     | Analysis   | 10.0.2.20     |
| FlareVM        | eth0     | Analysis   | 10.0.2.30     |

### Description

- The **Analysis Network (10.0.2.0/24)** is fully isolated and contains all malware activity.
- The **Management Network (192.168.56.0/24)** allows the analyst to access Security Onion dashboards.
- Security Onion is configured to monitor traffic on the analysis network interface.

---

## Network Diagram (Mermaid)

```mermaid
graph TD
    Host[Host Machine]
    SO[Security Onion]
    REM[REMnux]
    FLARE[FlareVM]

    Host -->|Host-Only Network| SO
    SO -->|Analysis Network| REM
    SO -->|Analysis Network| FLARE