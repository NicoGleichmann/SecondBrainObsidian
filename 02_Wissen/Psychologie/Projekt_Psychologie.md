# Psychologie-Selbststudium – Vault-Anweisungen

## Zweck
Selbststudium Psychologie bis ca. Bachelor-Niveau, ohne Einschreibung und ohne Zeitvorgabe.
Schwerpunkt: Kommunikationspsychologie, Charisma, Rhetorik, menschliches Miteinander.
Grundlage: allgemeine Psychologie.
Hauptziel: eigene Ausdrucks- und Kommunikationsfähigkeit verbessern.
Nebenziel: Gegenüber und Gruppen besser lesen.

Lies zuerst [[_Projektbriefing]] (Ziel, Rahmen, Präferenzen) und [[_Status]] (aktueller Stand).
Einstieg / Index: [[00_MOC/Psychologie|Psychologie (Haupt-MOC)]]

## Ordnerstruktur
Alle Pfade relativ zu `02_Wissen/Psychologie/`.
- `00_MOC/` – Übersichtsnotizen (Maps of Content) je Themenfeld; `Psychologie.md` ist der Index
- `10_Konzepte/` – eine Notiz pro Konzept/Theorie/Effekt
- `20_Bücher/` – Buchzusammenfassungen
- `30_Praxis/` – Übungen, Experimente, Umsetzung im Alltag
- `40_Offene-Fragen/` – ungeklärte Punkte, Lesestoff-Kandidaten
- `_Vorlagen/` – Obsidian-Vorlagen für Konzept-, Buch-, Praxis- und Fragenotizen
- `_Projektbriefing.md` – statischer Teil: Ziel, bisheriger Stand, Lernpfad, Präferenzen (aus claude.ai-Projekt)
- `_Status.md` – laufender Teil: gerade in Arbeit, nächste Schritte, Sitzungslog

## Notizregeln
- **Atomar:** eine Idee pro Datei, Titel = Konzeptname (z. B. `Priming.md`).
- **Sprache:** Deutsch, Fachbegriffe zusätzlich englisch in Klammern.
- **Verlinkung:** `[[Wikilinks]]` zu verwandten Konzepten, mindestens 2 pro Notiz.
- **Keine Dubletten:** vor dem Anlegen prüfen, ob es die Notiz schon gibt, dann erweitern.
- **Quellen:** immer angeben (Buch, Autor, Studie). Nichts ohne Quelle als Fakt formulieren.
- **Konzept- und Buchnotizen** erst anlegen, wenn Zusammenfassungen/Quellen von mir kommen.
- **Stubs:** Aus dem Briefing allein nur Stubs anlegen: Frontmatter mit `status: neu` und `quelle: Claude (ungeprüft)`, Titel, Zeile aus dem Briefing, leere Abschnitte. Nicht mit eigenem Wissen auffüllen.

## Frontmatter (jede Notiz)
```yaml
---
typ: konzept | buch | praxis | frage
themenfeld: grundlagen | kommunikation | charisma | rhetorik | sozialpsychologie | wahrnehmung
status: neu | vertieft | gesichert
quelle:
erstellt: YYYY-MM-DD
tags: []
---
```

## Struktur Konzeptnotiz
1. **Kurzdefinition** (1–2 Sätze)
2. **Kernidee / Mechanismus**
3. **Beispiel**
4. **Anwendung für mich** (Kommunikation, Alltag)
5. **Kritik / Grenzen** (Replizierbarkeit, Kontext)
6. **Verwandt:** [[...]]

## Struktur Buchnotiz
1. **Kernthese**
2. **Hauptideen**
3. **Takeaways**
4. **Private Umsetzung**
5. **Kritische Einordnung**
Einzelne Konzepte daraus als eigene Notizen auslagern und verlinken.

## Arbeitsweise
- **Ausführung (selbstständig):** Dateien anlegen, Frontmatter setzen, verlinken, MOCs und Index aktualisieren.
- **Strategie (nur vorschlagen):** Lernreihenfolge, neue Themenfelder, Umstrukturierung. Entscheidung liegt bei mir.
- Bestehende Notizen nie löschen oder überschreiben, nur ergänzen.
- `_Status.md` pro Sitzung pflegen (In Arbeit, Nächste Schritte, Sitzungslog).
- `_Projektbriefing.md` nur nach meiner Freigabe überschreiben.
- Nach jeder Aktion kurz auflisten: erstellte/geänderte Dateien.
