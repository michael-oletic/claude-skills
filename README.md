# Claude Skills for Pharmaceutical Logistics

**Production-ready AI skills for cold chain compliance and pharmaceutical distribution.**

---

## About

Michael Oletic — 30 years supply chain operations + AI engineering. This repository contains reusable Claude Skills and Plugins for pharmaceutical logistics automation, built on real GDP (Good Distribution Practice) requirements.

**What you'll find here:**
- **Skills**: Reusable instructions for Claude to audit, monitor, and verify compliance
- **Plugins**: Complete bundles (Skills + Connectors + Commands) for specific roles
- **Documentation**: Setup guides, architecture explainers, and integration examples

---

## Quick Start

### For immediate use (with Claude Desktop/Cowork):

1. Clone this repo
2. Point Claude Cowork to `./skills/` or `./plugins/`
3. Skills load automatically on demand

### For GitHub workflows:

```bash
git clone https://github.com/michael-oletic/claude-skills.git
cd claude-skills
# Skills are ready to load into Cowork or integrate into pipelines
```

---

## Featured: Temperature Compliance Audit Plugin

Automates GDP-compliant temperature audits for pharmaceutical warehouses and logistics.

**What it does:**
- ✓ Analyzes temperature logs from storage/transport equipment
- ✓ Flags excursions against GDP thresholds (±2°C, ±5 min gaps)
- ✓ Generates audit reports → Notion (searchable)
- ✓ Sends summary emails to compliance teams
- ✓ Escalates critical events automatically

**Use case example:**  
Shipment arrives with temperature logger. Plug in PDF → get audit result in Notion in seconds. No manual review.

---

## Structure

```
.
├── skills/
│   └── temp-compliance-audit/          # First plugin component: the audit logic
│       ├── SKILL.md                    # Instructions Claude follows
│       ├── README.md                   # What this skill does
│       ├── CHANGELOG.md                # Version history
│       ├── examples/                   # Sample inputs/outputs
│       └── references/                 # GDP docs, standards
│
├── plugins/
│   └── pharma-audit-operator/          # Complete plugin bundle
│       ├── plugin.json                 # Plugin manifest
│       ├── README.md                   # How to install & use
│       └── connectors.json             # Gmail, Notion config
│
├── docs/
│   ├── REQUIREMENTS.md                 # Why this was built (GDP breakdown)
│   ├── SETUP.md                        # Step-by-step installation
│   ├── ARCHITECTURE.md                 # How skills talk to connectors
│   └── CONTRIBUTING.md                 # How to improve/extend
│
└── VERSION.md                          # Current status & testing info
```

---

## How These Skills Fit Into Your Workflow

### Scenario 1: Daily Audit
```
Warehouse manager receives temp logger PDF
→ Opens Claude Cowork, types: "/audit-gdp"
→ Claude runs temp-compliance-audit skill
→ Result: Audit report in Notion + email to QA
→ Manager: 30 seconds, fully documented
```

### Scenario 2: Incident Response
```
Critical temperature excursion detected (alarm > +3°C)
→ Hook triggers automatically
→ Skill escalates: quarantine shipment, notify on-call
→ Slack alert + Notion incident created
→ Full chain of custody preserved
```

---

## Technologies & Standards

- **Standards**: EU GDP 2013/C 343/01, WHO guidelines
- **Format**: Claude Skills (agentskills.io standard)
- **Connectors**: Gmail, Notion (via MCP)
- **Integration**: Works with Cowork, Claude API, Claude Code

---

## Getting Started

1. **Read** `docs/REQUIREMENTS.md` — understand what this solves
2. **Install** `docs/SETUP.md` — 5 minutes to working
3. **Test** with `plugins/pharma-audit-operator/` — try the full flow
4. **Customize** `docs/ARCHITECTURE.md` — adapt for your company

---

## Support & Contributions

Found a bug? Want to extend this?  
→ See `docs/CONTRIBUTING.md`

Questions about GDP compliance?  
→ See `docs/REQUIREMENTS.md` and `skills/temp-compliance-audit/references/`

---

## License

MIT. Use freely. Credit optional but appreciated.

---

**Last updated**: August 31, 2026  
**Tested with**: Claude Cowork Desktop, Claude Sonnet 4, Notion + Gmail connectors  
**Status**: Production-ready, v1.0
