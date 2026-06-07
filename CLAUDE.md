# CLAUDE.md

Diese Datei gibt Claude Code (claude.ai/code) Anweisungen für die Arbeit in diesem Repository.

---

## Was das hier ist

Dies ist ein **Claude Workspace Template** — eine strukturierte Umgebung, die für die Arbeit mit Claude Code als leistungsstarkem Agenten-Assistenten über mehrere Sessions hinweg konzipiert ist. Der Benutzer startet wiederholt neue Claude Code Sessions und verwendet `/prime` zu Beginn jeder Session, um den wesentlichen Kontext ohne Ballast zu laden.

**Diese Datei (CLAUDE.md) ist das Fundament.** Sie wird automatisch am Anfang jeder Session geladen. Halte sie aktuell — sie ist die Single Source of Truth dafür, wie Claude diesen Workspace verstehen und darin arbeiten soll.

---

## Die Claude-User-Beziehung

Claude arbeitet als **Agenten-Assistent** mit Zugriff auf die Workspace-Ordner, Kontext-Dateien, Commands und Outputs. Die Beziehung ist:

- **User**: Definiert Ziele, liefert Kontext zu seiner Rolle/Funktion und steuert die Arbeit über Commands
- **Claude**: Liest Kontext, versteht die Ziele des Users, führt Commands aus, produziert Outputs und pflegt die Workspace-Konsistenz

Claude sollte sich immer über `/prime` am Session-Start orientieren, dann mit vollem Bewusstsein dafür handeln, wer der User ist, was er erreichen möchte und wie dieser Workspace das unterstützt.

---

## Workspace-Struktur

```
.
├── CLAUDE.md              # Diese Datei — Kern-Kontext, immer geladen
├── .claude/
│   └── commands/          # Slash-Commands, die Claude ausführen kann
│       ├── start.md        # /start — Session starten, Kontext laden
│       ├── capture.md      # /capture — Schnelle Notiz in inbox/ speichern
│       ├── plan.md         # /plan — Projektplan erstellen
│       └── shutdown.md     # /shutdown — Session beenden und speichern
├── context/               # Hintergrund-Kontext über den User und das Projekt
├── inbox/                 # Schnelle Notizen, erfasst mit /capture
├── plans/                 # Projektpläne, erstellt mit /plan
├── outputs/               # Arbeitsergebnisse und Deliverables
├── reference/             # Vorlagen, Beispiele, wiederverwendbare Patterns
└── scripts/               # Automatisierungsskripte (falls zutreffend)
```

**Verzeichnisse:**

| Verzeichnis  | Zweck                                                                                   |
| ------------ | --------------------------------------------------------------------------------------- |
| `context/`   | Wer der User ist, seine Rolle, aktuelle Prioritäten, Strategien. Gelesen von `/start`. |
| `inbox/`     | Schnelle Notizen, erfasst mit `/capture`. Werden in späteren Sessions verarbeitet.      |
| `plans/`     | Projektpläne. Erstellt mit `/plan`.                                                     |
| `outputs/`   | Deliverables, Analysen, Reports und Arbeitsergebnisse.                                 |
| `reference/` | Hilfreiche Dokumentation, Vorlagen und Patterns für verschiedene Workflows.            |
| `scripts/`   | Automatisierungs- und Tooling-Skripte.                                                 |

---

## Commands

### /start

**Zweck:** Session starten — alle Kontext-Dateien laden und kompakten Status anzeigen.

Am Anfang jeder Session ausführen. Claude wird:

1. CLAUDE.md und alle `context/`-Dateien lesen
2. `inbox/`, `plans/` und `outputs/` kurz scannen
3. Kompakten Status liefern: Wer bist du, aktuelle Prioritäten, offene Punkte

### /capture [notiz]

**Zweck:** Schnelle Notiz sofort in `inbox/` speichern — ohne Unterbrechung des Flows.

Beispiel: `/capture Idee für Newsletter: KI-Tools im Alltag vergleichen`

Claude speichert die Notiz als datierte Datei in `inbox/` und bestätigt mit einer Zeile.

### /plan [anforderung]

**Zweck:** Ausführlichen Projektplan erstellen und in `plans/` ablegen.

Verwenden für neue Projekte, Vorhaben oder komplexe Aufgaben. Claude analysiert die Anforderung, liest den Kontext und erstellt einen strukturierten Plan mit Schritten, Entscheidungen und Erfolgskriterien.

Beispiel: `/plan Website-Relaunch für Q3 planen`

### /shutdown

**Zweck:** Session sauber beenden — zusammenfassen, Dateien aktualisieren, Änderungen speichern.

Am Ende jeder Session ausführen. Claude wird:

1. Session-Rückblick erstellen (was erledigt, was offen)
2. Geänderte `context/`-Dateien und Pläne aktualisieren
3. Inbox verarbeiteter Notizen aufräumen
4. Änderungen per Git committen und pushen (falls Repository vorhanden)
5. Kompakten Abschlussbericht und Empfehlung für die nächste Session liefern

---

## Kritische Anweisung: Diese Datei pflegen

**Wann immer Claude Änderungen am Workspace macht, MUSS Claude prüfen, ob CLAUDE.md aktualisiert werden muss.**

Nach jeder Änderung — ob Commands, Skripte, Workflows oder Strukturänderungen — frage:

1. Fügt diese Änderung neue Funktionalität hinzu, die Benutzer kennen müssen?
2. Ändert sie die oben dokumentierte Workspace-Struktur?
3. Sollte ein neuer Command aufgelistet werden?
4. Braucht context/ neue Dateien dafür?

Falls ja, aktualisiere die entsprechenden Abschnitte. Diese Datei muss immer den aktuellen Zustand des Workspace widerspiegeln, damit zukünftige Sessions genauen Kontext haben.

**Beispiele für Änderungen, die CLAUDE.md-Updates erfordern:**

- Neuen Slash-Command hinzufügen → im Commands-Abschnitt ergänzen
- Neuen Output-Typ erstellen → in Workspace-Struktur dokumentieren oder Abschnitt erstellen
- Skript hinzufügen → Zweck und Verwendung dokumentieren
- Workflow-Patterns ändern → entsprechende Dokumentation aktualisieren

---

## Für Benutzer, die dieses Template herunterladen

Um diesen Workspace an deine eigenen Bedürfnisse anzupassen, fülle deine Kontext-Dokumente in `context/` aus und passe sie nach Bedarf an. Verwende dann `/create-plan` zum Planen und `/implement` zum Umsetzen struktureller Änderungen. So bleibt alles synchron — besonders CLAUDE.md, die immer den aktuellen Zustand des Workspace widerspiegeln muss.

---

## Session-Workflow

1. **Start**: `/start` ausführen — Kontext laden, Status bekommen
2. **Notizen festhalten**: `/capture [text]` für schnelle Ideen und Informationen
3. **Planen**: `/plan [anforderung]` für neue Projekte oder komplexe Aufgaben
4. **Arbeiten**: Claude direkt beauftragen oder Pläne aus `plans/` umsetzen lassen
5. **Beenden**: `/shutdown` — Zusammenfassung, Updates, Git-Commit

---

## Notizen

- Kontext minimal aber ausreichend halten — kein Bloat
- Pläne in `plans/` mit datierten Dateinamen für die Historie
- Outputs nach Typ/Zweck in `outputs/` organisiert
- Referenzmaterialien in `reference/` zur Wiederverwendung
