# Plan

> Ausführlichen Projektplan erstellen und in plans/ ablegen.

## Variablen

anforderung: $ARGUMENTS (beschreibe das Projekt oder die Aufgabe, für die du einen Plan brauchst)

## Anweisungen

**WICHTIG:** Du erstellst einen PLAN, keine Implementierung. Denke gründlich nach, bevor du schreibst.

### Schritt 1: Kontext laden

Lies vor dem Planen:

1. `CLAUDE.md` — Workspace-Struktur und Konventionen
2. `context/` — wer der User ist, aktuelle Prioritäten, Strategien
3. `plans/` — bestehende Pläne, um Doppelarbeit zu vermeiden und Muster zu verstehen

### Schritt 2: Anforderung analysieren

Denke durch:

- Was genau soll erreicht werden?
- Welche Schritte sind notwendig?
- Welche Abhängigkeiten oder Risiken gibt es?
- Was braucht der User, um diesen Plan selbst umzusetzen oder Claude damit zu beauftragen?

Falls die Anforderung unklar ist, stelle maximal 2 Klärungsfragen — dann plane mit den verfügbaren Informationen.

### Schritt 3: Plan erstellen

Erstelle eine Datei in `plans/` mit diesem Dateinamen:
`YYYY-MM-DD-{beschreibender-name}.md`

Verwende das heutige Datum. Beispiel: `2026-06-07-website-relaunch.md`

**Struktur des Plans:**

```markdown
# Plan: [Titel]

**Erstellt:** YYYY-MM-DD
**Status:** Entwurf
**Ziel:** [Ein Satz — was wird erreicht?]

---

## Überblick

[2–4 Sätze: Was ist das Vorhaben, warum ist es wichtig, was ist das Ergebnis?]

## Voraussetzungen

[Was muss vorher vorhanden oder entschieden sein? Falls nichts: "Keine."]

## Schritte

### Schritt 1: [Titel]

**Was:** [Konkrete Beschreibung]
**Wie:** [Methode, Tool, Vorgehen]
**Ergebnis:** [Was liegt danach vor?]

### Schritt 2: [Titel]

[...]

[So viele Schritte wie nötig]

## Entscheidungen und Annahmen

[Welche Annahmen wurden getroffen? Welche Entscheidungen muss der User noch treffen?]

## Erfolgskriterien

- [ ] [Messbares Kriterium 1]
- [ ] [Messbares Kriterium 2]
- [ ] [...]

## Nächster Schritt

[Genau eine Handlungsempfehlung: Was ist jetzt sofort zu tun?]
```

### Schritt 4: Bericht

Antworte nach dem Erstellen mit:

1. **Zusammenfassung** des Plans in 3–5 Sätzen
2. **Offene Fragen** — was braucht noch eine Entscheidung des Users?
3. **Dateipfad:** `plans/YYYY-MM-DD-{name}.md`
4. **Nächster Schritt** aus dem Plan als direkte Empfehlung
