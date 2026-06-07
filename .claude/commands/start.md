# Start

> Session starten: Kontext laden und kompakten Status liefern.

## Anweisungen

Führe die folgenden Schritte der Reihe nach aus.

### Schritt 1: Kontext laden

Lies diese Dateien:

1. `CLAUDE.md` — Workspace-Fundament
2. `context/business-info.md` — falls vorhanden
3. `context/personal-info.md` — falls vorhanden
4. `context/current-data.md` — falls vorhanden
5. `context/strategy.md` — falls vorhanden

Falls weitere `.md`-Dateien in `context/` liegen, lies auch diese.

### Schritt 2: Workspace-Zustand prüfen

Scanne kurz:

- `inbox/` — wie viele unbearbeitete Notizen liegen dort?
- `plans/` — gibt es offene Pläne (Status "Entwurf" oder "In Bearbeitung")?
- `outputs/` — was wurde zuletzt erstellt?

### Schritt 3: Kompakter Status

Liefere eine knappe Übersicht in diesem Format:

---

**Wer du bist:** [Name, Rolle, 1 Satz]

**Workspace-Zweck:** [1 Satz]

**Aktuelle Prioritäten:**
- [Priorität 1]
- [Priorität 2]
- [...]

**Offene Punkte:**
- Inbox: [Anzahl Notizen] — [kurze Übersicht falls vorhanden]
- Offene Pläne: [Anzahl + Namen] oder "keine"
- Letzter Output: [Dateiname + Datum] oder "noch keiner"

**Verfügbare Commands:** /start · /capture · /plan · /shutdown

**Bereit.** Was möchtest du heute angehen?

---

Halte den Status kurz — maximal 20 Zeilen. Kein Bloat, kein Aufzählen von Dateinamen, die nichts bedeuten.
