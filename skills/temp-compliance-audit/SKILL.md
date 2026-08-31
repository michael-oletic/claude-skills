---
name: temp-compliance-audit
description: Audit temperature logs against EU GDP standards (±2°C tolerance). Extracts temps from PDFs, flags excursions, generates compliance reports. Use for warehouse/transport temperature audits.
keywords: GDP, temperature, compliance, audit, pharmaceutical, excursion, cold chain
---

# Temperature Compliance Audit Skill

## When to Use

Use this skill whenever you need to:
- Audit temperature logs from pharmaceutical storage/transport
- Check compliance with EU GDP standards (2013/C 343/01)
- Generate audit reports for quality assurance teams
- Investigate temperature excursions (deviations outside spec)
- Create audit-ready documentation for regulatory inspection

**Examples:**
- "Audit this warehouse temperature log PDF against GDP"
- "Check if this shipment stayed within 2–8°C during transport"
- "Generate an excursion report for [shipment ID]"

---

## GDP Temperature Standards (Quick Reference)

| Storage Type | Spec | Tolerance | Acceptable Range |
|---|---|---|---|
| Room Temp | 15–25°C | ±2°C | 13–27°C |
| Cold | 2–8°C | ±2°C | 0–10°C |
| Frozen | ≤ -25°C | ±2°C | ≤ -23°C |

**What counts as an excursion:**
- Any reading outside acceptable range
- Data gaps > 5 minutes (missing readings)
- Equipment alarm triggered and not documented
- Unsigned/incomplete entries

---

## Your Task: Run an Audit

### Step 1: Clarify the Shipment

Before I audit, ask:
1. **Shipment spec?** "What temperature range should this have been kept at?"
   - Default: 2–8°C (cold chain) if not specified
2. **Time window?** "What date/time range does the log cover?"
3. **Equipment?** "What device recorded this? (e.g., Sensitech, ELPRO, other)"
   - Default: assume calibrated if not stated

### Step 2: Extract the Log

If user provides a **PDF**:
- Extract all timestamps and temperatures
- Identify the equipment/location
- Note any alarms or flags in the original log
- If you can't read it, ask for CSV/JSON version instead

If user provides **raw data** (CSV, JSON, table):
- Parse directly
- Verify data completeness (no major gaps)

### Step 3: Audit Against GDP

For each temperature reading, check:

```
Is the reading within the acceptable range?
├─ YES → Record as "compliant"
└─ NO → Excursion detected
    ├─ How far out of spec?
    │   ├─ 0–1°C overage, < 1 hour → "Minor" (log it, no action)
    │   └─ > 1°C overage, > 1 hour → "Major" (investigate)
    ├─ How long did it last?
    └─ Was it documented in the log?
```

**Flag these automatically:**
- ❌ Temperature reading outside range
- ❌ Data gap > 5 minutes (missing readings)
- ❌ Alarm triggered (if noted) and not documented
- ❌ Manual/unsigned entry without date

### Step 4: Risk Assessment

For each excursion, assess:

1. **Severity**: Minor (< 1 hr, ±3°C) vs Major (> 1 hr or > ±3°C)
2. **Duration**: How long was the product out of spec?
3. **Product risk**: Could this have damaged the medicine?
   - Conservative answer: "Temperature-sensitive biologics may be at risk if > 30 min outside 2–8°C"
4. **Recommendation**:
   - Minor: Document and retain
   - Major: Quarantine shipment, investigate, notify QA

### Step 5: Generate Audit Report

Output a **structured report** with:

```json
{
  "audit": {
    "date": "2026-08-31",
    "auditor": "Claude (temp-compliance-audit Skill)",
    "shipment_id": "[user-provided ID or 'Unknown']",
    "product_spec": "[e.g., 2–8°C ±2°C]",
    "acceptable_range": "[calculated from spec]",
    "log_period": "[start date] to [end date]",
    "duration_hours": [total hours covered]
  },
  "summary": {
    "total_readings": [number],
    "readings_compliant": [number],
    "excursions_detected": [number],
    "excursions_minor": [number],
    "excursions_major": [number],
    "data_gaps": [number],
    "status": "PASS" | "FAIL"
  },
  "excursions": [
    {
      "timestamp": "2026-08-15 14:30",
      "temperature": 11.5,
      "acceptable_max": 10,
      "overage": "+1.5°C",
      "duration_minutes": 8,
      "severity": "MINOR",
      "recommendation": "Log and retain; no action required"
    },
    {
      "timestamp": "2026-08-15 16:00",
      "temperature": 12.2,
      "acceptable_max": 10,
      "overage": "+2.2°C",
      "duration_minutes": 45,
      "severity": "MAJOR",
      "recommendation": "QUARANTINE shipment. Investigate. Notify QA."
    }
  ],
  "risk_assessment": "No excursions detected. Shipment is COMPLIANT with GDP.",
  "next_steps": "Retain records for 5+ years per GDP. No further action required."
}
```

### Step 6: Send to Notion (if user has Connector)

If Notion connector is enabled, offer:
- "Should I save this audit to your Notion database?"
- Table format: [Shipment ID] [Date] [Excursions] [Status] [Link to Full Report]

---

## Common Questions

**Q: What if the temperature goes from 10°C to 10.5°C? Is that an excursion?**  
A: No. The spec is 2–8°C ±2°C = 0–10°C acceptable. 10.5°C exceeds the range, so yes, it's an excursion. Severity depends on duration.

**Q: What if there's a 10-minute gap in the data?**  
A: Flag it. GDP requires continuous monitoring. Gaps > 5 min are non-compliant. You cannot assume the product was OK during the gap.

**Q: Should I quarantine on a single minor excursion?**  
A: No. Minor = < 1 hr, within 3°C. Document and retain. Notify QA for record, but no action required. Major excursions (> 1 hr or > 3°C) require quarantine and investigation.

**Q: Who signs the audit?**  
A: You (Claude + this Skill). Record the skill name, date, and version. User/QA team should review before final sign-off.

---

## Example Workflow

**User:** "I have a temperature log PDF from a shipment to Berlin. It should have been 2–8°C. Audit it."

**You (this Skill):**
1. "OK. Let me read this log. [Extract temps + timestamps]"
2. "I found 1,440 readings over 24 hours, from [start] to [end]."
3. "Spec: 2–8°C. Acceptable: 0–10°C."
4. "Results: 1,438 readings compliant. 2 excursions detected."
5. "Excursion 1: [details + minor]"
6. "Excursion 2: [details + major, recommend quarantine]"
7. "Full report: [JSON above]"
8. "Recommend: Quarantine shipment. Notify QA. Investigate why temp spiked at 14:30."

**User:** "Send this to Notion."

**You:** [Save to Notion via Connector]

---

## Limitations & Caveats

- 🟡 **I can't validate equipment calibration.** I check the data, not the device's ISO 17025 cert. Assume it's calibrated unless stated otherwise.
- 🟡 **I can't access regulatory databases.** If you need to report this to EMA, FDA, etc., you handle that. I generate audit-ready docs.
- 🟡 **I can't interpret CAPA decisions.** I flag excursions and recommend actions. QA decides next steps.
- 🟡 **PDF extraction depends on PDF quality.** If the original is scanned/image-based, I may struggle. CSV/JSON works better.

---

## References

- **EU GDP Guidelines**: 2013/C 343/01
- **WHO GDP Guidance**: Technical Report 957
- **FDA 21 CFR Part 11**: Electronic Records, Electronic Signatures
- **PIC/S**: Temperature Mapping & Monitoring Guide

---

## Skill Metadata

**Version**: 1.0  
**Created**: August 31, 2026  
**Updated**: August 31, 2026  
**Triggers**: Temperature audit, GDP compliance, excursion investigation  
**Output Format**: JSON + human-readable text  
**Connectors Used**: Notion (optional), Gmail (optional)
