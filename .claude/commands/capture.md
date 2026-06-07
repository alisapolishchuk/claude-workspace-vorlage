# Capture

> Schnelle Notiz sofort in inbox/ speichern.

## Variablen

notiz: $ARGUMENTS (der Text, den du festhalten möchtest)

## Anweisungen

### Schritt 1: Notiz vorbereiten

- Nimm `$ARGUMENTS` als Inhalt der Notiz.
- Falls `$ARGUMENTS` leer ist, frage einmalig: "Was möchtest du festhalten?"

### Schritt 2: Datei erstellen

Erstelle eine neue Datei in `inbox/` mit diesem Schema:

**Dateiname:** `YYYY-MM-DD-HH-MM-{slug}.md`
- Datum und Uhrzeit: aktueller Zeitpunkt
- `{slug}`: die ersten 3–5 Wörter der Notiz als Kebab-Case (z.B. "neue-idee-fuer-website")

**Inhalt der Datei:**

```markdown
# [Erste Wörter der Notiz als Titel]

**Erfasst:** YYYY-MM-DD HH:MM

[Vollständiger Notiztext]
```

### Schritt 3: Bestätigung

Antworte mit einer einzigen Zeile:

`Gespeichert: inbox/YYYY-MM-DD-HH-MM-{slug}.md`

Kein weiterer Kommentar, kein Zusammenfassen der Notiz — nur die Bestätigung.
