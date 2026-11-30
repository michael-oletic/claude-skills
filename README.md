# Claude Skills for Pharmaceutical Logistics

A Claude Skill that checks temperature logs from pharmaceutical storage and transport against GDP requirements.

---

## About

Built by Michael Oletić: 30 years in logistics operations (automotive supply, since 2020 pharma/GMP), now working on applying AI to logistics processes.

This is a learning and portfolio project. The skill has been tested with five constructed scenarios (see `TEST-RESULTS.md`), not yet with real operational data.

---

## What's in the repo

```
.
├── skills/
│   └── temp-compliance-audit/
│       ├── SKILL.md          # Instructions Claude follows
│       ├── README.md         # What the skill does
│       └── CHANGELOG.md      # Version history
├── test-data/                # 5 test scenarios as CSV
├── docs/
│   ├── REQUIREMENTS.md       # Why it was built (GDP breakdown)
│   ├── SETUP.md              # Installation
│   └── ARCHITECTURE.md       # How it is structured
├── TEST-RESULTS.md           # Expected vs. actual result per scenario
└── VERSION.md                # Current status
```

---

## What the skill does

- Reads a temperature log (CSV/JSON table, or a PDF Claude can read)
- Checks every reading against the specified storage range (default 2–8 °C)
- Flags readings out of range, data gaps and unsigned entries
- Rates each finding and writes a short audit summary

## Test scenarios

| # | Scenario | File |
|---|---|---|
| 1 | All readings OK | `test-data/scenario_1_all_ok.csv` |
| 2 | Temperature excursion (too warm) | `test-data/scenario_2_temp_excursion.csv` |
| 3 | Data gap | `test-data/scenario_3_data_gap.csv` |
| 4 | Temperature too low | `test-data/scenario_4_temp_low.csv` |
| 5 | Unsigned entry | `test-data/scenario_5_unsigned.csv` |

---

## How to use

1. Clone the repo
2. Copy `skills/temp-compliance-audit/` into your Claude skills folder
3. Give Claude a temperature log and ask for a GDP audit

Reference: EU GDP Guidelines 2013/C 343/01.

The skill supports a review. It does not replace the release decision by qualified QA staff.

---

## License

MIT

**Last updated**: November 30, 2026
