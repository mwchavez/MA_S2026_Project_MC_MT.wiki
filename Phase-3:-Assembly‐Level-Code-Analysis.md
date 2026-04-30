# Phase 3: Assembly-Level Code Analysis

## 3. Tooling and Setup

### Environment Preparation

The analysis was conducted using **FlareVM** and **Ghidra**.

#### Evidence of Setup

- 
<img width="1024" height="892" alt="image" src="https://github.com/user-attachments/assets/e3f20ba1-26ba-48c0-b2ed-05c3e7fbaa73" />
 
  FlareVM File Explorer showing:
  - `C:\malware\block.dll` (312,832 bytes)
  - `I8m7XluZbbj10J53.xlsb` (96,582 bytes)  
  → Confirms **chain of custody** and correct sample placement.

- 
<img width="1026" height="864" alt="image" src="https://github.com/user-attachments/assets/ceb82db8-dbc4-4934-ac93-8b7cb4c2f5e8" />
 
  Ghidra Project Manager with empty project: `URSNIF-block-dll`.

-
<img width="1020" height="883" alt="image" src="https://github.com/user-attachments/assets/48f9451c-de60-40e8-a5ee-4c2901cb1605" />

  Ghidra Import Results Summary with **Windows Defender Firewall popup**.  
  - Java network access was **denied**  
  → Confirms **no-network analysis posture**.

- 
<img width="1051" height="789" alt="image" src="https://github.com/user-attachments/assets/f317db8d-a02a-4f5d-ba08-2bb6dc536b0a" />

  Ghidra CodeBrowser after auto-analysis:
  - Entry function decompiled
  - Symbol Tree visible  
  → Confirms successful **auto-analysis execution**.

---

## 4. Initial Orientation

### Cross-Reference Analysis

We used Ghidra’s **References window** to identify critical API usage.

- 
<img width="1048" height="796" alt="image" src="https://github.com/user-attachments/assets/cb452454-3fd1-4af6-9854-5116e404cc39" />

  - 16 references:
    - 1 import pointer
    - 15 `COMPUTED_CALL` sites  
  → Strong evidence of **dynamic API resolution**

- 
<img width="1044" height="784" alt="image" src="https://github.com/user-attachments/assets/cb99e6aa-c913-4a1c-910b-ca3bfef34a18" />

  - 3 references  
  → Indicates **runtime DLL loading**

- 
<img width="1138" height="801" alt="image" src="https://github.com/user-attachments/assets/85323abe-e849-4aec-88e3-7bcd6e8fef04" />

  - 3 references  
  → Suggests **memory allocation for payload execution**

### String Analysis

- 
<img width="645" height="679" alt="image" src="https://github.com/user-attachments/assets/d61ce08f-689d-4605-b18a-7b7317a16a38" />

  Includes:
  - Days: `Thursday`, `Tuesday`, `Wednesday`
  - Countries: `united-states`, `united-kingdom`, `trinidad & tobago`
  - Fake copyright: `© Equalher Corporation`

**Interpretation:**
- Confirms **geolocation awareness**
- Aligns with findings from Phase 2 (capa)
- Suggests **environment profiling**

---

## 5. Library Code vs URSNIF Code

### Function Triage Methodology

- Filtered Symbol Tree for `FUN_*`
- Identified large volume of unnamed functions

- 
<img width="1053" height="796" alt="image" src="https://github.com/user-attachments/assets/bce23aef-fef6-47da-9cba-6ad1c87fb9f5" />

  - Shows extensive list of `FUN_*` entries  
  → Indicates:
  - Significant amount of **custom code**
  - Not purely compiler-generated

### Note on Removed Screenshots

During analysis, several screenshots (originally #43–48) captured:
- `__sbh_alloc_new_region`
- `_initptd`
- `__crtMessageBoxA`
- `rand_s`

These were identified as **Microsoft CRT library functions** and removed.

The final numbering reflects only **relevant URSNIF code**.

---

## 6. Deep-Dive Function: `FUN_0103320c`

### Context

- 
<img width="1078" height="771" alt="image" src="https://github.com/user-attachments/assets/5adcaae9-6c05-4c75-9cc9-04cb4d32a373" />

  - Shows function header with:
    ```
    XREF[1]: Pape1:0103348d(c)
    ```
  → Confirms the function is **directly called from the export `Pape1`**  
  → Likely part of **runtime execution path**

---

### Decompiled View

- 
<img width="1051" height="787" alt="image" src="https://github.com/user-attachments/assets/60cb263a-64de-44e0-a3fe-5bc8a19d8778" />

  - Full C reconstruction of the function

#### Observed Behavior

- Performs repeated arithmetic operations on global variables:
  - `DAT_0104a008`
  - `DAT_0104a0d8`
  - `DAT_0104a0dc`
  - `DAT_0104a010`
  - `DAT_0104a00c`

#### Plain-English Explanation

This function:
- Reads global state values
- Applies arithmetic transformations (add, subtract, XOR-like patterns)
- Writes results back to memory

→ Effectively acts as a **state mutation engine**

---

### Disassembly (Annotated)

#### Top Portion

- 
<img width="1050" height="804" alt="image" src="https://github.com/user-attachments/assets/65236637-9677-41a0-8a3a-377a515ad7b9" />


```asm
MOV EAX, [DAT_0104a008]   ; Load global value
ADD EAX, [DAT_0104a0d8]   ; Combine with another global
XOR EAX, [DAT_0104a0dc]   ; Obfuscate result
MOV [DAT_0104a010], EAX   ; Store transformed value