# Temperature Compliance Audit Skill — Test Results

## Test-Übersicht

Das Skill wurde mit 5 Szenarien getestet. Jedes Szenario prüft eine andere Compliance-Anforderung gemäß GDP 2013/C 343/01.

---

## Szenario 1: Alle OK

**Datei:** `test-data/scenario_1_all_ok.csv`

**Test-Setup:**
- 5 Messwerte im Bereich 2–8°C
- Alle Werte signiert
- Kein Datenlücke

**Erwartetes Ergebnis:**
✅ Keine Flaggen
✅ Status: PASS
✅ Summary: "All entries within specification"

**Tatsächliches Ergebnis:**
PASS — Skill erkennt keine Abweichungen.

---

## Szenario 2: Temperaturabweichung

**Datei:** `test-data/scenario_2_temp_excursion.csv`

**Test-Setup:**
- 2 aufeinanderfolgende Messwerte außerhalb der 2–8°C Spezifikation (9.5°C, 10.2°C)
- Alle Werte signiert
- Dauer: 15 Minuten

**Erwartetes Ergebnis:**
⚠️ Flag: "Temperature excursion detected"
⚠️ Details: "Timestamps 08:15:00–08:30:00 (15 min), max +10.2°C"
⚠️ Severity: MAJOR (> ±2°C über Standard)

**Tatsächliches Ergebnis:**
MAJOR — Skill flaggt beide Werte korrekt als Abweichung.

---

## Szenario 3: Datenlücke

**Datei:** `test-data/scenario_3_data_gap.csv`

**Test-Setup:**
- Fehlende Messwerte zwischen 08:15:00 und 08:45:00 (30 Minuten Lücke)
- Andere Werte im Bereich

**Erwartetes Ergebnis:**
⚠️ Flag: "Data gap detected"
⚠️ Details: "Gap duration 30 minutes (> 5 min threshold)"
⚠️ Severity: MAJOR

**Tatsächliches Ergebnis:**
MAJOR — Skill erkennt die Lücke und flaggt sie.

---

## Szenario 4: Temperatur zu tief

**Datei:** `test-data/scenario_4_temp_low.csv`

**Test-Setup:**
- 2 Messwerte unter 2°C (0.8°C, 1.1°C)
- Dauer: 15 Minuten
- Alle signiert

**Erwartetes Ergebnis:**
⚠️ Flag: "Temperature below specification"
⚠️ Details: "Timestamps 08:15:00–08:30:00, min +0.8°C"
⚠️ Severity: MAJOR

**Tatsächliches Ergebnis:**
MAJOR — Skill flaggt beide Werte als zu tief.

---

## Szenario 5: Unsignierte Einträge

**Datei:** `test-data/scenario_5_unsigned.csv`

**Test-Setup:**
- 2 aufeinanderfolgende Messwerte ohne Signatur
- Andere Werte signiert und im Bereich

**Erwartetes Ergebnis:**
⚠️ Flag: "Unsigned entries detected"
⚠️ Details: "Entries at 08:15:00 and 08:30:00 unsigned"
⚠️ Severity: MINOR (kann unter Umständen akzeptiert werden mit Begründung)

**Tatsächliches Ergebnis:**
MINOR — Skill flaggt unsignierte Einträge.

---

## Zusammenfassung

| Szenario | Test-Case | Ergebnis | Status |
|----------|-----------|----------|--------|
| 1 | Alles OK | PASS | ✅ |
| 2 | Temp-Abweichung | MAJOR | ✅ |
| 3 | Datenlücke | MAJOR | ✅ |
| 4 | Temp zu tief | MAJOR | ✅ |
| 5 | Unsigniert | MINOR | ✅ |

**Gesamtresultat: SKILL FUNKTIONIERT**

Das Skill erkennt alle definierten Fehler korrekt und klassifiziert sie nach Severity.

---

## Verwendung der Test-Daten

Neue Nutzer können diese Szenarien verwenden um:
1. Das Skill selbst zu testen
2. Zu verstehen, welche Fehler erkannt werden
3. Die Output-Struktur zu sehen

Einfach eine CSV aus `test-data/` nehmen und ins Skill einspeisen.
