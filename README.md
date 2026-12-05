# Linas Schachschule

Ein Schachprogramm für Kinder, das nicht nur mitspielt, sondern erklärt. Gedacht für Lina: Sie kennt die Züge, soll
aber lernen, mit System zu spielen statt „welche Figur kann gerade noch fahren“.

Eine einzige Datei (`index.html`), kein Server, keine Installation. Läuft im Browser am PC, Tablet und Handy und
merkt sich die laufende Partie im Browser.

## Was es kann

- **Gegner in vier Stufen:** Maus (macht viele Fehler), Hase, Fuchs, Löwe.
- **Trainer Ole** kommentiert jeden Zug:
  - verschenkte Figuren („Dein Läufer auf c4 kann jetzt geschlagen werden, und niemand beschützt ihn.“)
  - verpasste Chancen (freie Figur, Matt in 1)
  - was der Gegner droht (Angriffe, Schach, Mattdrohung)
  - Lob für gute Züge und Hinweise zu den Eröffnungsregeln (Mitte, Entwicklung, Rochade, Dame nicht zu früh)
- **Bei groben Fehlern hält das Spiel an**: „Nochmal überlegen“ nimmt den Zug zurück.
- **Zeichen auf dem Brett** (Stufe „Viel Hilfe“): sichere Felder, gefährliche Felder, lohnende Schlagzüge,
  blinkender Ring um eigene Figuren in Gefahr.
- **Tipp in zwei Stufen:** erst welche Figur, dann der Zug als Pfeil mit Begründung.
- **Plan für den Anfang** zum Abhaken und **die 3 Fragen vor jedem Zug**.
- **Aufgaben:** Figur schlagen, Figur retten, Matt in 1.
- **Lernen:** Figurenwerte, gedeckt/ungedeckt, Schach/Matt/Patt, Erklärung der Brett-Zeichen.

## Benutzen

- **Am PC:** `index.html` doppelklicken, öffnet sich im Browser.
- **Handy/Tablet:** Die Seite über einen Link öffnen (z. B. GitHub Pages) und im Browser-Menü
  „Zum Home-Bildschirm“ wählen. Dann startet sie wie eine App.

## Technik

Vanilla HTML/CSS/JS in einer Datei. Eigene Schach-Engine (Zuggenerator per Perft geprüft, Alpha-Beta-Suche mit
Ruhesuche), Tauschbewertung (SEE) für die Hinweise. Speicher: `localStorage`, Schlüssel `linas_schach_v1`.
