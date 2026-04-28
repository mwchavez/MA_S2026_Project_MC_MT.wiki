# Phase 2: Static Analysis

## Overview

This phase performs static analysis of URSNIF malware artifacts to extract indicators of compromise (IOCs), validate artifact relationships, and develop detection logic without executing the malware.

Artifacts analyzed:
- Phishing email (`.eml`)
- XLSB macro-enabled dropper
- Payload DLL (`block.dll`)

---

## Section 2: Hashing & Artifact Inventory

All artifacts were verified using MD5 and SHA256 hashing to ensure integrity and establish reproducibility.

### Hash Table

| Artifact | MD5 | SHA256 |
|----------|-----|--------|
| 2021-05-03-malspam-pushing-Ursnif.eml | `<INSERT>` | `<INSERT>` |
| XLSB Document | `<INSERT>` | `<INSERT>` |
| block.dll | `<INSERT>` | `<INSERT>` |
| Additional Artifact 1 | `<INSERT>` | `<INSERT>` |
| Additional Artifact 2 | `<INSERT>` | `<INSERT>` |

### Evidence

<img width="1702" height="1134" alt="image" src="https://github.com/user-attachments/assets/3fb2ce08-5180-49a7-b69a-65eec8790c21" />

- REMnux terminal showing:
  - `ls -la` artifact inventory
  - `md5sum *`
  - `sha256sum *`

**Purpose:**
- Establishes full artifact set
- Confirms hash integrity for all files used in analysis

---

## Section 3: Email Analysis

The phishing email serves as the initial infection vector in the URSNIF delivery chain.

### Key Findings

- **Sender:** `<INSERT FROM HEADER>`
- **Subject:** `<INSERT SUBJECT>`
- **Mailer:** MailBee.NET
- **SPF Result:** FAIL
- **Delivery Path:** Multi-hop "Received" chain observed

### Behavioral Indicators

- Spoofed sender identity
- Financial/social engineering theme
- Attachment-based delivery (no embedded links)

### MIME Structure

The email contains a multi-part MIME structure with the malicious XLSB attachment embedded.

### Chain-of-Custody Validation

The extracted attachment hash matches the standalone XLSB file, confirming artifact integrity across analysis stages.

---

### Evidence
<img width="1681" height="1093" alt="image" src="https://github.com/user-attachments/assets/ca74d74b-0c32-4e72-9099-9d70a2ff20e2" />

- Full email header view via `less`
- Includes:
  - From / To / Subject / Date
  - Received chain
  - X-Mailer (MailBee.NET)
  - SPF FAIL result
<img width="1822" height="552" alt="image" src="https://github.com/user-attachments/assets/74296744-aa82-485b-91a9-90966bc4824f" />

- `emldump.py` output
- Shows MIME structure
- XLSB attachment located at index 3

<img width="1818" height="640" alt="image" src="https://github.com/user-attachments/assets/3b037717-db96-49d2-8afa-d7996bb4f631" />

- `emldump.py -s 3 -d` extraction
- Followed by:
  - `md5sum`
  - `sha256sum`
- Confirms extracted file matches standalone XLSB

---

## Section 4: XLSB Dropper Analysis

The XLSB file contains malicious Excel 4.0 (XLM) macros used to initiate infection.

### Key Findings

- Auto-execution trigger located at:
  - **Cell:** `$BA$13`
- Obfuscated function names:
  - `DFJDFJDF`
  - `FDJDFJKERJKJKER`
- Macro execution flow intentionally malformed

### Anti-Analysis Techniques

- Invalid/malformed tokens cause parser failures
- Designed to break automated deobfuscation tools
- Heavy obfuscation of execution flow

### Structural Indicators

- XLSB archive contains:
  - `xl/`
  - `xl/workbook.bin`
  - Additional XLM-related directories

This structure confirms the presence of Excel 4.0 macro functionality.

---

### Evidence
<img width="1876" height="781" alt="image" src="https://github.com/user-attachments/assets/5712dc1e-dbdd-401d-b7b6-db7287389af3" />

- XLMMacroDeobfuscator output showing:
  - Auto-open trigger ($BA$13)
  - Obfuscated function names
  - Parser failure due to malformed token
<img width="2065" height="1347" alt="image" src="https://github.com/user-attachments/assets/32ef4a03-dfea-4326-af35-06491a537433" />

- `unzip` output of XLSB container
- Directory listing showing `xl/` structure

---

## Section 5: DLL Payload Analysis (block.dll)

Static analysis of `block.dll` reveals key characteristics of the URSNIF payload.

### PE Overview

| Field | Value |
|------|------|
| File Type | PE32 DLL |
| Architecture | x86 (i386) |
| Compile Time | Thu Apr 8 00:05:51 2021 |
| PDB Path | `c:\Whether\class\156\Through\How.pdb` |
| Debug GUID | C73B28130056411D84ED718996F219E04 |

---

### Sections Analysis

- `.data` section anomaly:
  - Raw size: `0x1000`
  - Virtual size: `0x108000`
- Indicates potential unpacking or injected memory region

---

### Imports Analysis

Suspicious API usage includes:

- `VirtualProtectEx`
- `VirtualAlloc`
- `GetProcAddress`
- `LoadLibraryA`
- `IsDebuggerPresent`

**Interpretation:**
- Memory allocation + execution → shellcode behavior
- Dynamic API resolution → evasion
- Debugger detection → anti-analysis

---

### Export Table

| Export Name | Notes |
|------------|------|
| Pape1 | Likely execution entry |
| Riverslow | Secondary function |
| Internal Name | How.dll |

---

### Capability Analysis (capa)

Mapped behaviors include:

- **MITRE ATT&CK:**
  - T1614 – System Location Discovery
  - T1129 – Shared Modules

- **Capabilities:**
  - Runtime function linking
  - Indirect shellcode execution

---

### Evidence

<img width="1417" height="1258" alt="image" src="https://github.com/user-attachments/assets/7f9f2f3d-c372-4f5a-9414-1b9d61da3b32" />

- `file block.dll`
- `rabin2 -I block.dll`
- Shows:
  - Architecture
  - Timestamp
  - PDB path
  - Debug GUID
<img width="1113" height="507" alt="image" src="https://github.com/user-attachments/assets/3f73aea6-5b96-4c2a-8347-3bacf81310a7" />

- `rabin2 -S` (sections)
- Suspicious `.data` section
- Imports list

<img width="1354" height="468" alt="image" src="https://github.com/user-attachments/assets/02cd1da6-5767-4f2e-96ec-fa453cbd136e" />

- Export table output
- Shows Pape1 / Riverslow / How.dll

<img width="1800" height="1135" alt="image" src="https://github.com/user-attachments/assets/4cee7671-73e2-479b-abb5-67467700f256" />

- `capa block.dll`
- ATT&CK + capability mapping

---

## Section 6: YARA Rule Development

YARA rules were used to validate detection of URSNIF artifacts.

### Detection Results

- `block.dll` matched:
  - `URSNIF_block_dll_2021_05_14`
  - `URSNIF_heuristic_section_unpacking`

- XLSB (unzipped content) matched:
  - `URSNIF_xlsb_unzipped_xlm_content`

---

### Detection Logic

Rules are based on:
- Section anomalies
- Known URSNIF signatures
- XLM macro indicators
- Suspicious API usage patterns

---

### Evidence


- YARA scan results:
  - Matches on `block.dll`
  - Matches on extracted XLSB content

---

## Initial Behavioral Hypotheses

Based on static analysis, the URSNIF infection chain is expected to proceed as follows:

1. **Execution**
   - User opens XLSB document
   - XLM macro auto-executes

2. **Evasion**
   - Obfuscation delays or prevents analysis

3. **Payload Activation**
   - `block.dll` loaded into memory

4. **Execution Technique**
   - Shellcode executed via indirect calls

5. **Persistence & Recon**
   - System profiling (T1614)
   - Possible registry modification

6. **Command & Control**
   - Outbound communication (to be confirmed in Phase 3)

---

## Summary

Static analysis confirms a multi-stage URSNIF infection chain leveraging:

- Phishing-based delivery
- Obfuscated XLM macros
- DLL payload with anti-analysis and shellcode execution capabilities

The extracted indicators and behavioral assumptions directly inform dynamic analysis and detection engineering in subsequent phases.