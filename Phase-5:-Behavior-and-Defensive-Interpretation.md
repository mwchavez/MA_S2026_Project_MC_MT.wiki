# Phase 5: Behavior and Defensive Interpretation

Phase 5 is a **synthesis phase**. It does not introduce new live captures. Instead, it consolidates findings from Phases 1–4 into a unified behavioral narrative and defensive framework.

All evidence in this section is referenced from earlier phases.

---

## 1. Behavioral Summary: Full URSNIF Infection Chain

The complete infection chain observed across all phases is consistent with a **URSNIF (Gozi) banking trojan execution lifecycle**.

### End-to-End Flow

### 1. Initial Access (Email Delivery)
- Malicious email delivers Excel file:
  - `I8m7XluZbbj10J53.xlsb`
- User enables macros

**Mapped to:**
- Phase 4 (Execution trigger analysis)

---

### 2. Dropper Execution (Macro Stage)
- VBA macro executes automatically
- Drops and executes payload:
  - `block.dll`

**Mapped to:**
- Phase 3 (static structure)
- Phase 4 (detonation behavior)

---

### 3. Payload Execution (rundll32 abuse)

Execution via:

```text
rundll32.exe block.dll,ExportFunction