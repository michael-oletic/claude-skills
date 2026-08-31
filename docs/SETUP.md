# Setup Guide: Temperature Compliance Audit

**5-minute installation. Production-ready in 10 minutes.**

---

## Prerequisites

✓ Claude Cowork Desktop (free, download from claude.ai)  
✓ GitHub account  
✓ (Optional) Notion account (for saving audit results)  
✓ (Optional) Gmail account (for email summaries)

---

## Installation: 3 Steps

### Step 1: Clone the Repo (1 min)

```bash
git clone https://github.com/michael-oletic/claude-skills.git
cd claude-skills
```

Or download as ZIP and unzip locally.

### Step 2: Load Skill into Cowork (2 min)

1. Open **Claude Cowork** (Desktop app)
2. Click **Settings** (gear icon)
3. Go to **Skills**
4. Click **Load Skill Folder** (+)
5. Navigate to: `./skills/temp-compliance-audit/`
6. Click **Load**

**Done.** Skill now auto-loads when you ask about temperature audits.

### Step 3: Test It (2 min)

1. In Cowork, upload a temperature log (or use example)
2. Type: **"Audit this log against GDP 2–8°C standard"**
3. Claude runs the Skill → Audit report appears in 30 seconds

---

## Configuration (Optional)

### Add Notion Connector (for saving audits)

1. Cowork → Settings → Connectors
2. Search: **Notion**
3. Click **Connect**
4. Authorize your Notion account
5. Done. Audits now save to Notion automatically

### Add Gmail Connector (for email summaries)

1. Cowork → Settings → Connectors
2. Search: **Gmail**
3. Click **Connect**
4. Authorize your Gmail account
5. Done. Audit summaries now mail automatically

---

## First Audit: Step-by-Step

**Scenario:** You received a shipment with a temperature logger PDF. Audit it.

### Your Actions

1. **Get the temperature log file** (PDF from logger, or CSV/JSON)
2. **Open Cowork**
3. **Upload the file**:
   - Drag & drop into chat, or
   - Use attachment icon
4. **Type**:
   ```
   Audit this temperature log against GDP 2–8°C standard.
   Shipment ID: [your ID, e.g., SHIP-2026-001]
   ```
5. **Press Enter**

### What Claude Does

- Reads the log
- Extracts temps & timestamps
- Compares against 0–10°C (2–8°C ±2°C)
- Detects excursions
- Generates report (JSON + summary)
- (If Notion connected) Saves to your Notion database

### What You Get

```
Audit Report
Shipment: SHIP-2026-001
Period: [dates]
Status: ✓ COMPLIANT / ⚠️ EXCURSIONS DETECTED

Summary:
- Total readings: 1,440
- Excursions: 0
- Status: PASS

[Full details + recommendations]
```

If **Notion is connected**: Report also appears in your Notion database under "Pharma Audits" (searchable, audit-ready).

---

## Troubleshooting

### "Skill not loading"

**Check:**
1. Path correct? (Should end in `/temp-compliance-audit/`)
2. SKILL.md file exists in folder?
3. Cowork restarted after loading?

**Fix:**
- Click **Reload** in Skills settings
- Or restart Cowork entirely

### "PDF extraction failed"

**Reason:** Scanned/image-based PDF

**Fix:**
- Export PDF as CSV or JSON instead
- Or OCR the PDF first, then upload

### "Notion connector not working"

**Fix:**
1. Reconnect: Settings → Connectors → Notion → Re-authorize
2. Check: Notion workspace exists & you have edit access
3. Try: Create test database, then re-run audit

---

## Quick Reference

### Slash Commands (if using Plugin)

```
/audit-gdp              Run an audit (single file)
/audit-gdp --batch      Run batch audits (10+ files)
/check-temps            Show temp trend over 7 days
/escalate-alarm         Report critical excursion
```

*Note: Commands only work if plugin (pharma-audit-operator) is loaded.*

### Important File Paths

```
./skills/temp-compliance-audit/SKILL.md        ← The audit logic
./docs/REQUIREMENTS.md                         ← What it does & why
./docs/SETUP.md                                ← This file
./docs/ARCHITECTURE.md                         ← How it works technically
./skills/temp-compliance-audit/examples/       ← Sample logs & outputs
```

---

## Next Steps

1. ✅ Installation done
2. Run **one test audit** (use example file in `examples/`)
3. (Optional) **Connect Notion** for database storage
4. (Optional) **Connect Gmail** for email summaries
5. **Start using** on real warehouse logs

---

## Support

**Setup issues?**  
→ Check `troubleshooting` above

**Questions about GDP compliance?**  
→ Read `REQUIREMENTS.md`

**Want to customize or extend?**  
→ Read `ARCHITECTURE.md`

---

## One More Thing

This Skill is production-ready, but always:
- ✓ Review audit results before acting
- ✓ Have QA sign off on major findings
- ✓ Keep all audit records (5+ years per GDP)
- ✓ Test on non-critical shipments first

Happy auditing!
