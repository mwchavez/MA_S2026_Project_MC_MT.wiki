# Malware Analysis Lab: Network-Based Detection and Behavioral Analysis of URSNIF

---

## Overview

This project presents a **virtualized malware analysis laboratory** built on **Security Onion**, integrating network intrusion detection with static, dynamic, and assembly-level malware analysis techniques.

The environment enables controlled detonation of malware artifacts from the **URSNIF (Gozi/ISFB) banking trojan family**, capturing network telemetry via **Suricata and Zeek**, and correlating observed behaviors with binary-level indicators to produce actionable detection signatures and structured intelligence reports.

All analysis is conducted within a **fully isolated virtual environment**, with:

- No connection to the public internet  
- No interaction with the host network  
- Controlled detonation only inside sandboxed systems  

---

## Background

This project extends prior coursework in:

- Intrusion Detection Systems  
- Digital Forensics  

The original work focused on:

- Deploying a Security Onion sensor  
- Capturing baseline network traffic  
- Writing custom Suricata detection rules  

---

## Project Expansion

The current iteration significantly expands scope into full-spectrum malware analysis, introducing:

-  Sandboxed malware detonation environment  
-  Simulated internet services (lab-only C2 emulation)  
-  YARA-based static malware detection  
-  Assembly-level reverse engineering (Ghidra)  
-  Behavioral analysis of runtime execution  
-  Network traffic correlation (Zeek + Suricata)  
-  Structured kill-chain mapping  

---

## Analytical Methodology

The project is structured into five progressive phases:

---

### Phase 1: Static Malware Discovery
- Initial file triage
- Hashing and metadata extraction
- Baseline IOC identification

---

### Phase 2: Static Code Analysis
- YARA rule development
- String extraction and obfuscation detection
- Early malware classification
- Preliminary behavioral hypothesis

---

### Phase 3: Assembly-Level Analysis
- Ghidra reverse engineering
- Function-level disassembly review
- API resolution analysis (`GetProcAddress`, `LoadLibraryA`)
- Obfuscation and control-flow inspection
- Identification of suspicious logic patterns

---

### Phase 4: Dynamic and Memory Analysis
- Controlled malware execution in FlareVM
- Process monitoring (ProcMon / ProcExp)
- Network capture (Wireshark)
- Memory acquisition and inspection (Volatility)
- Fileless execution validation
- C2 traffic and DNS behavior analysis

---

### Phase 5: Behavioral and Defensive Interpretation
- End-to-end infection chain reconstruction
- IOC aggregation and normalization
- Suricata rule development
- YARA rule refinement
- MITRE ATT&CK mapping
- Defensive recommendations
- Kill-chain visualization and attribution

---

## Key Technologies Used

### Security & Network Monitoring
- Security Onion
- Suricata IDS/IPS
- Zeek (network analysis)
- Wireshark

### Malware Analysis Tools
- Ghidra (reverse engineering)
- Detect It Easy (DIE)
- Volatility (memory forensics)
- ProcMon / ProcExp (Windows internals)

### Analysis Environment
- FlareVM (sandbox workstation)
- REMnux (network analysis VM)
- VirtualBox / isolated lab network

---

## Malware Focus: URSNIF (Gozi / ISFB)

The analyzed sample belongs to the **URSNIF banking trojan family**, known for:

- Credential theft (banking and browser data)
- Process injection techniques
- Obfuscated payload delivery
- Fileless execution strategies
- DNS and HTTP-based command-and-control communication

---

## Key Findings Summary

Across all phases, the following behaviors were consistently observed:

-  Macro-based initial infection vector  
-  DLL payload execution via `rundll32.exe`  
-  Self-spawning process chains  
-  Dynamic API resolution (runtime linking)  
-  XOR-based string obfuscation  
-  No persistent file or registry artifacts  
-  DNS-based C2 discovery  
-  HTTP beaconing in PCAP analysis  
-  Memory-resident execution model  

---

## Detection Strategy

The project emphasizes a **layered detection model**, combining:

- Static detection (YARA rules)
- Network detection (Suricata signatures)
- Behavioral monitoring (EDR-style analysis)
- Memory forensics (Volatility analysis)

---
