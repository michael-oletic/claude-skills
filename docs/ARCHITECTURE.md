# Architecture: Temperature Compliance Audit System

---

## High Level

```
User uploads PDF
    ↓
Cowork sends to Claude + temp-compliance-audit Skill
    ↓
Skill processes (extract temps, audit logic, report generation)
    ↓
Result: JSON report + human summary
    ↓
Connectors save to: Notion (searchable) + Email (summary)
```

---

## Data Flow

### Input Phase
1. User uploads temperature log (PDF, CSV, JSON)
2. Cowork passes to Claude
3. Skill reads & extracts:
   - Timestamps
   - Temperature readings
   - Equipment/location info
   - Alarms/notes

### Processing Phase
1. **Normalize**: Parse all into unified format (timestamp, temp, note)
2. **Validate**: Check for gaps, missing data, malformed entries
3. **Audit**: 
   - Get expected range (user input or defaults)
   - Calculate acceptable range (spec ±2°C)
   - Compare each reading
   - Flag excursions
4. **Assess**:
   - Classify severity (minor vs major)
   - Estimate product risk
   - Recommend actions

### Output Phase
1. **Generate Report** (JSON):
   ```json
   {
     "audit": {...},
     "summary": {...},
     "excursions": [...],
     "risk_assessment": "...",
     "next_steps": "..."
   }
   ```
2. **Generate Summary** (Human text):
   - Brief overview
   - Key findings
   - Recommendations
3. **Save to Connectors**:
   - Notion: Creates database entry (searchable, audit-ready)
   - Gmail: Sends summary email to QA team

---

## Component: The Skill

**File**: `skills/temp-compliance-audit/SKILL.md`

**What it is**: Markdown file with:
- YAML frontmatter (metadata)
- Plain English instructions (how Claude should audit)

**How it works**:
1. User uploads temp log + asks for audit
2. Claude reads SKILL.md (loaded on demand)
3. Claude follows step-by-step instructions
4. Outputs structured report

**Why Skill format?**
- Reusable (one Skill, use 1000x times)
- Version-controlled (in GitHub)
- Portable (works in Cowork, API, other tools)
- Efficient (Claude loads only when needed)

---

## Component: Connectors (Optional)

### Notion Connector

**What it does**: Saves audit results to a Notion database

**Flow**:
```
Audit complete
    ↓
Claude: "Should I save to Notion?"
User: "Yes"
    ↓
Connector creates entry:
  Table: "Pharma Audits"
  Columns: [Shipment ID, Date, Excursions, Status, Full Report Link]
    ↓
QA team can now search & filter audits in Notion
```

### Gmail Connector

**What it does**: Emails audit summary to QA team

**Flow**:
```
Audit complete
    ↓
Claude: "Should I email this to QA?"
User: "Yes, to qa@company.de"
    ↓
Connector sends email:
  Subject: "Audit Report: [Shipment ID]"
  Body: [Executive summary + key findings]
  Attachment: [Full JSON report]
```

---

## Component: Plugin (Optional)

**File**: `plugins/pharma-audit-operator/`

**What it is**: A bundle that packages:
- Skill (temp-compliance-audit)
- Connectors (Notion, Gmail)
- Slash commands (/audit-gdp, /check-temps)
- Configuration (settings, defaults)

**Why separate from Skill?**
- Skill = the logic (reusable alone)
- Plugin = Skill + connectors + UI + config (pre-configured for a role)

**Use case**:
- **Skill alone**: "I just want to audit, no saving needed"
- **Plugin**: "I want the full stack: audit + Notion + emails"

---

## Data Model: Audit Report

```json
{
  "audit": {
    "date": "2026-08-31T14:30:00Z",
    "auditor": "Claude (temp-compliance-audit v1.0)",
    "shipment_id": "SHIP-2026-001",
    "product_spec": "2–8°C",
    "acceptable_range": "0–10°C",
    "log_period": {
      "start": "2026-08-15T10:00:00Z",
      "end": "2026-08-16T10:00:00Z"
    },
    "duration_hours": 24
  },
  "summary": {
    "total_readings": 1440,
    "readings_compliant": 1438,
    "excursions_detected": 2,
    "excursions_minor": 1,
    "excursions_major": 1,
    "data_gaps": 0,
    "status": "FAIL"  // At least 1 major excursion
  },
  "excursions": [
    {
      "timestamp": "2026-08-15T14:30:00Z",
      "temperature_reading": 11.5,
      "acceptable_max": 10.0,
      "overage": "+1.5°C",
      "duration_minutes": 8,
      "severity": "MINOR",
      "recommendation": "Log and retain"
    },
    {
      "timestamp": "2026-08-15T16:00:00Z",
      "temperature_reading": 12.2,
      "acceptable_max": 10.0,
      "overage": "+2.2°C",
      "duration_minutes": 45,
      "severity": "MAJOR",
      "recommendation": "QUARANTINE. Investigate."
    }
  ],
  "risk_assessment": "One major excursion (45 min at +2.2°C). Temperature-sensitive biologics may be compromised. Recommend quarantine and potency testing.",
  "next_steps": "1. Quarantine shipment immediately. 2. Notify QA for investigation. 3. Document deviation and CAPA. 4. Retain records per GDP."
}
```

---

## Audit Logic (Pseudocode)

```python
for each temperature_reading in log:
    if reading >= acceptable_max or reading <= acceptable_min:
        excursion_detected = True
        duration = time_until_compliant()
        severity = classify(excursion_size, duration)
        
        if severity == "MAJOR":
            recommendation = "QUARANTINE"
        else:
            recommendation = "Log and retain"
        
        report.excursions.append({
            timestamp, reading, severity, recommendation
        })
    
    if gap_since_last_reading > 5_minutes:
        flag_data_gap()

return audit_report
```

---

## Error Handling

**If PDF extraction fails:**
- Catch exception, ask user for CSV/JSON instead

**If user doesn't specify product spec:**
- Use default: 2–8°C (cold chain)
- Note in report: "Assumed 2–8°C; adjust if different"

**If data is incomplete (lots of gaps):**
- Flag in report: "Data quality issues detected"
- Recommendation: "Verify device was working. Fill gaps if possible."

**If major excursions detected:**
- Bold/highlight in summary
- Immediate recommendation: "QUARANTINE"

---

## Security & Compliance

- **Data Retention**: Audit reports not persisted by Claude (deleted after session unless saved to Notion)
- **Tamper-evidence**: Report includes hash/signature (TODO in v1.1)
- **Access Control**: Connectors (Notion, Gmail) require explicit user authorization
- **Audit Trail**: Every audit logged with timestamp + auditor (Claude Skill v1.0)

---

## Performance

- **1000-point log**: ~30 seconds (parse + audit + report)
- **Batch 10 logs**: ~5 minutes (parallelizable)
- **Report size**: JSON ~5 KB, email summary ~2 KB

---

## Extensibility

### How to Add a New Check

1. Edit `SKILL.md` under "Audit Logic" section
2. Add new condition (e.g., check for humidity if available)
3. Add to excursions list
4. Test on sample logs

### How to Add a New Connector

1. Add connector config to `plugins/pharma-audit-operator/connectors.json`
2. Update Skill: "Should I also save to [new connector]?"
3. Test end-to-end

### How to Add Slash Commands

1. Edit `plugins/pharma-audit-operator/plugin.json`
2. Add new command (e.g., `/batch-audit`)
3. Link to Skill instructions in SKILL.md

---

## Future: Roadmap

**v1.1 Planned**
- Batch audits (10+ files at once)
- Slack alerts for major excursions
- Equipment reliability trending
- CAPA recommendations (based on excursion type)

**v2.0 Planned**
- Multi-sensor support (temp + humidity)
- Transport route mapping
- Automated regulatory reporting (FDA, EMA)
- AI-powered root cause analysis (why did temp spike?)

---

## References

- **Skill Standard**: agentskills.io
- **MCP (Connectors)**: modelcontextprotocol.io
- **Claude Cowork Docs**: claude.com/cowork
- **EU GDP**: eur-lex.europa.eu (2013/C 343/01)

---

**Owner**: Michael Oletic  
**Last Updated**: August 31, 2026  
**Status**: v1.0, tested with 5 scenarios
