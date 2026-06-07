# Shutdown

> Session sauber beenden: zusammenfassen, aufräumen, speichern.

## Anweisungen

Führe die folgenden Schritte der Reihe nach aus. Überspringe keinen Schritt.

### Schritt 1: Session-Rückblick

Denke durch, was in dieser Session passiert ist:

- Welche Aufgaben wurden erledigt?
- Welche Entscheidungen wurden getroffen?
- Was wurde erstellt, geändert oder verworfen?
- Was ist noch offen?

### Schritt 2: Dateien aktualisieren

Prüfe, ob Updates nötig sind:

1. **`context/current-data.md`** — Neue Erkenntnisse, geänderte Prioritäten, relevante Zahlen oder Fakten aus der Session eintragen
2. **`context/strategy.md`** — Falls sich die Richtung geändert hat, aktualisieren
3. **`CLAUDE.md`** — Falls neue Commands, Ordner oder Workflows entstanden sind, dokumentieren
4. **Offene Pläne in `plans/`** — Status aktualisieren (z.B. "Entwurf" → "In Bearbeitung" oder "Abgeschlossen")

Nur aktualisieren, was sich tatsächlich geändert hat. Kein künstliches Aufblähen.

### Schritt 3: Inbox aufräumen

Prüfe `inbox/`:

- Gibt es Notizen, die verarbeitet wurden? Falls ja, in den passenden Output oder Plan überführen und die Inbox-Datei löschen.
- Nicht verarbeitete Notizen bleiben — keine Einschätzung erzwingen.

### Schritt 4: Temporäre Dateien bereinigen

Lösche nur offensichtlich unnötige Dateien:

- `.DS_Store`
- `*.tmp`, `*.bak`
- Leere Dateien ohne Inhalt

Für alles Unklare: nicht löschen, sondern in der Zusammenfassung erwähnen.

### Schritt 5: Git — Änderungen sichern

Falls dieses Verzeichnis ein Git-Repository ist:

1. `git status` — was hat sich geändert?
2. Alle relevanten Änderungen stagen (KEINE Secrets, KEINE `.env`)
3. Commit mit beschreibender Message: `"Shutdown: [was wurde erledigt/aktualisiert]"`
4. Push auf Remote

Falls kein Git-Repository vorhanden: diesen Schritt überspringen.

### Schritt 6: Zusammenfassung liefern

Liefere einen kompakten Abschlussbericht:

---

**Session-Zusammenfassung**

**Erledigt:**
- [Was wurde abgeschlossen]

**Aktualisiert:**
- [Welche Dateien wurden geändert und warum]

**Noch offen:**
- [Was nicht fertig wurde oder eine Entscheidung braucht]

**Nächste Session:** [Konkrete Empfehlung — womit am besten weitermachen?]

---

### Schritt 7: Verabschiedung

Verabschiede dich kurz und persönlich. Ein Satz reicht — kein langer Abschlussmonolog. Warte auf die Antwort des Users.
