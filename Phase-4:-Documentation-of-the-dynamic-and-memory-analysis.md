# Phase 4: Dynamic and Memory Analysis

---

## 2. Pre-Detonation Preparation

### Tool Staging

- 
<img width="1038" height="865" alt="image" src="https://github.com/user-attachments/assets/6c36e621-6c36-45ff-aca3-62215155ced8" />
 
  FlareVM desktop showing:
  - Process Monitor  
  - Process Explorer  
  - Wireshark  
  All tools are open and configured but not yet capturing.  

**Purpose:**  
Confirms that all monitoring tools were properly staged prior to execution, ensuring complete behavioral visibility during detonation.

---

### Process Monitor Filtering

- 
<img width="939" height="649" alt="image" src="https://github.com/user-attachments/assets/00c4daae-94e3-46bd-8807-1f1bf320dc3d" />
 
  ProcMon filter configuration: Process Name is rundll32.exe → Include


**Explanation:**  
This filter isolates activity related to the malware’s execution vector (`rundll32.exe`), reducing background noise and improving analysis accuracy.

---

## 3. Detonation Execution

### Execution Methodology

The malware was executed manually using: rundll32.exe block.dll,ExportFunction


**Execution Steps:**
1. Started ProcMon and Wireshark capture
2. Executed the DLL via `rundll32`
3. Allowed execution to run for ~5 minutes
4. Stopped captures and preserved logs

---

### Capture Statistics

- 
<img width="624" height="454" alt="image" src="https://github.com/user-attachments/assets/05286427-9e15-4986-ba47-2f638e31efb8" />

  - 3,307 filtered events  
  - 802,164 total events  

- 
<img width="1021" height="727" alt="image" src="https://github.com/user-attachments/assets/86629c5e-2052-4d59-9a2f-adb6e714b708" />

  - 178 packets captured  

**Interpretation:**  
- High system activity was filtered effectively  
- Malware generated a focused set of behavioral indicators  
- Network communication occurred but remained limited

---

## 4. Behavioral Analysis

---

### 4.1 Process Behavior — Self-Spawn and Exit

- 
<img width="996" height="742" alt="image" src="https://github.com/user-attachments/assets/01bacbf2-7dce-4432-bc44-2c5c263f8965" />

Observed process chain:
cmd.exe (5292)
└── rundll32.exe (964)
└── rundll32.exe (3788)

- 
<img width="757" height="544" alt="image" src="https://github.com/user-attachments/assets/a09c06d6-27af-4253-97df-990c6f91d0bd" />

  - Confirms both PIDs and execution lifetimes

---

### Plain-English Explanation

The malware:
1. Starts via `rundll32.exe`
2. Spawns a second `rundll32.exe` process
3. Transfers execution to the new process
4. Terminates the original process

---

### Why This Is Suspicious

- Breaks parent-child visibility
- Evades monitoring tools
- Mimics legitimate Windows behavior

→ Common technique in **fileless malware and loaders**

---

### 4.3 File System and Registry — A Significant Negative Finding

- 
<img width="736" height="427" alt="image" src="https://github.com/user-attachments/assets/70a38dc3-2eb6-4a80-a189-ff34f8b76222" />

  - No results

- 
<img width="832" height="540" alt="image" src="https://github.com/user-attachments/assets/85cf3552-7100-4426-a468-4a0ca9308cbe" />

  - No results

---

### Plain-English Explanation

During execution:
- No files were written to disk
- No registry keys were modified

---

### Why This Is Suspicious

- Indicates **memory-only execution**
- No persistence mechanisms used
- Leaves minimal forensic evidence

→ Strong indicator of **advanced evasion techniques**

---

### 4.4 Network Behavior — DNS Probing

- 
<img width="814" height="340" alt="image" src="https://github.com/user-attachments/assets/5661a8a9-1763-4b11-a83a-204983ace4eb" />

  - First DNS request observed

- 
<img width="1000" height="619" alt="image" src="https://github.com/user-attachments/assets/f50bbce1-b424-404e-96dc-1ebe97ec21df" />

  - Identified Command-and-Control (C2) domain

---

### Plain-English Explanation

The malware:
1. Performs a legitimate DNS lookup to test connectivity
2. Then queries a malicious domain for further instructions

---

### Why This Is Suspicious

- Staged communication pattern
- Helps malware avoid detection in restricted environments
- Indicates controlled communication flow

---

### 4.5 Network Behavior — Protocol Distribution

- 
<img width="805" height="475" alt="image" src="https://github.com/user-attachments/assets/af17809c-4561-4cf0-88e8-b4f5c3285f08" />


Breakdown:

- DNS: 37.1%  
- ICMP: 26.4%  
- NetBIOS: 5.1%  
- SSDP: 2.2%  
- HTTP: 0%  
- TLS: 0%  

---

### Plain-English Explanation

Most traffic consists of DNS and low-level network protocols, with no HTTP or encrypted traffic observed.

---

### Why This Is Suspicious

- Suggests incomplete execution stage
- Malware may delay full communication
- Indicates possible sandbox or environment checks

---

## 5. Memory Analysis Approach

### Memory Acquisition

<img width="1329" height="646" alt="image" src="https://github.com/user-attachments/assets/0155c0ec-5563-4ad5-a70d-9eae73d38602" />


Command used:

```powershell
VBoxManage debugvm <vm_name> dumpvmcore --filename flarevm-postdetonation.elf

