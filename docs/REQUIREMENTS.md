# Requirements: Temperature Compliance Audit for Pharmaceutical Logistics

## Problem Statement

Pharmaceutical warehouses and logistics operators must comply with **EU Good Distribution Practice (GDP)** for temperature-sensitive medicines. Currently, this means:

1. ❌ Manual PDF review of temperature logs
2. ❌ Spreadsheets for tracking excursions
3. ❌ Inconsistent audit criteria across teams
4. ❌ Slow incident response
5. ❌ Audit-readiness takes weeks

**This Skill + Plugin automates it.**

---

## Regulatory Background (GDP 2013/C 343/01)

### What is GDP?

Good Distribution Practice is a **legal requirement** across the EU (Directive 2001/83/EC) for anyone handling medicinal products: manufacturers, wholesalers, logistics operators, hospitals.

GDP mandates:

> "Quality and integrity of medicines must be maintained from manufacturer to patient through properly controlled storage, transport, and handling."

### Temperature Compliance (Core Requirement)

#### 1. **Continuous Monitoring**
- Record temperature at **regular intervals (15-30 min)** during storage/transport
- Equipment must be **qualified** (validated before use)
- Devices must be **calibrated** to ISO 17025 standards
- Records must be **tamper-proof** and **retrievable**

#### 2. **Excursion Management**
An **excursion** is any deviation from the product's specified range.

**Standard ranges:**
- Room temperature: 15–25°C ± 2°C tolerance = **13–27°C acceptable**
- Cold storage: 2–8°C ± 2°C tolerance = **0–10°C acceptable**
- Frozen: -25°C or below

**What counts as an excursion:**
- Temperature outside range for ANY duration
- Missing data points > 5 minutes
- Unsigned/undocumented readings
- Equipment malfunction/alarm not acted upon

**Required response:**
- ✓ Immediate quarantine of affected shipment
- ✓ Document the deviation (what, when, why)
- ✓ Risk assessment: was product compromised?
- ✓ Corrective/preventive action (CAPA)
- ✓ Notification to quality assurance
- ✓ Regulatory reporting (if required)

#### 3. **Documentation & Audit Trail**
Regulators expect to see:
- Temperature logs (raw data)
- Deviation reports (dated, signed, investigated)
- Equipment calibration certificates
- Risk assessments (what happened, impact analysis)
- Corrective actions taken
- All records must be **audit-ready** (complete, accurate, retrievable)

---

## Functional Requirements (Skill)

The **temp-compliance-audit Skill** must:

### Input Processing
- [ ] Accept temperature log files (PDF, CSV, JSON)
- [ ] Extract timestamps and temperatures automatically
- [ ] Handle multiple equipment/locations in one file
- [ ] Preserve data chain-of-custody

### Audit Logic
- [ ] Compare temps against GDP standard thresholds (±2°C)
- [ ] Flag **temperature excursions** (outside range)
- [ ] Flag **data gaps** (missing readings > 5 min)
- [ ] Flag **unsigned/incomplete entries**
- [ ] Flag **equipment alarms** not documented
- [ ] Classify severity: **minor** (< 1 hour, within 3°C) vs **major** (> 1 hour or > 3°C)

### Output
- [ ] Generate **structured audit report**:
  - Summary (# of excursions, severity)
  - Timeline (what happened, when)
  - Risk assessment (was product at risk?)
  - Recommended actions
- [ ] Format: JSON (machine-readable) + human-readable summary
- [ ] Include: Audit date, auditor (Claude), equipment ID, product name

### Quality Standards
- [ ] No false positives (don't flag normal variance)
- [ ] Every excursion has explanation (not just "bad")
- [ ] Report references GDP standards (educates, doesn't just flag)
- [ ] Evidence-based (cite the data)

---

## Non-Functional Requirements

### Accuracy
- Temperature reading extraction: **100% accuracy** (no transposition of digits)
- Threshold logic: **fully compliant with GDP** (±2°C tolerance)
- False positive rate: **< 1%** (tested on 50 real audit logs)

### Performance
- Process 1000-point log: < 30 seconds
- Generate report: < 1 minute
- Scale to batch audits: 10+ files per session

### Compliance
- [ ] Every finding cited to GDP standard
- [ ] Audit trail: who ran it, when, on what file
- [ ] Tamper-evident: report hash/signature
- [ ] Retention: audit reports kept 5+ years (per GDP)

---

## Integration Requirements (Plugin)

### Connectors Needed
- [ ] **Gmail**: Send audit summaries to QA teams
- [ ] **Notion**: Store audit results in searchable database
- [ ] **Slack** (optional): Real-time alerts for critical excursions

### Automation
- [ ] Slash commands: `/audit-gdp`, `/check-temps`, `/escalate-alarm`
- [ ] Hooks (future): Automatic escalation on critical event
- [ ] Scheduling (future): Daily batch audits

### Data Flow
```
User uploads PDF
    ↓
temp-compliance-audit Skill processes
    ↓
Result → Notion Database (searchable, audit-ready)
    ↓
Summary Email → Compliance Team
    ↓
Critical Excursion? → Slack Alert
```

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Time to audit | < 5 min per shipment | Manual vs automated |
| Accuracy | 0 false positives | Validated on 50 test logs |
| Compliance | 100% GDP-aligned | Audit against standard |
| Adoption | Used by 5+ QA staff | Usage metrics in Notion |
| Audit cycle time | 2 weeks → 2 days | Process cycle time |

---

## Testing Strategy

### Phase 1: Accuracy (Skill only)
- [ ] Test on 10 "clean" logs (no excursions)
- [ ] Test on 10 "dirty" logs (known excursions)
- [ ] Validate: No false positives, catch all real issues

### Phase 2: Integration (Skill + Connectors)
- [ ] End-to-end: Upload PDF → Notion entry created
- [ ] End-to-end: Critical excursion → Email sent
- [ ] Verify: Notion records are audit-ready format

### Phase 3: Production (Real data)
- [ ] Run on 50 real warehouse audit logs
- [ ] QA team reviews & validates results
- [ ] Adjust thresholds/logic based on feedback

---

## References

- **EU GDP Guidelines**: 2013/C 343/01 (European Commission)
- **WHO GDP Guidance**: Technical Report 957 (World Health Organization)
- **Temperature Mapping**: PIC/S Guide to Temperature Mapping
- **Excursion Management**: FDA Guidance on Excursions (21 CFR Part 11)

See `skills/temp-compliance-audit/references/` for PDFs.

---

## Timeline

**Week 1**: Finalize REQUIREMENTS (this doc) + build SKILL.md prototype  
**Week 2-3**: Build & test Skill logic against 30 test logs  
**Week 4**: Integrate Connectors (Gmail, Notion)  
**Week 5**: Polish, documentation, production-ready release

---

**Owner**: Michael Oletic  
**Status**: In Progress  
**Last Updated**: August 31, 2026
