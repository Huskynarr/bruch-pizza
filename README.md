# Bruch-Pizza – Mathematik interaktiv

Pizzen und Balken schneiden und färben: Brüche vergleichen, erweitern, kürzen und addieren – in 10 Leveln mit Sternen.

*Fraction pizza* – Cut and colour pizzas and bars to compare, expand, simplify and add fractions – across 10 levels with stars.

Lernspiel der Abteilung **Didaktik der Mathematik** für die Spiele-Seite des Mathematischen Instituts
(Universität Freiburg), eingebettet unter `https://gloredhel.mathematik.privat/spiele/#bruch-pizza`.

## Screenshot
![Vorschau](screenshot.png)

## Funktionen
- 10 Level, zuletzt Zufallsmix, Sterne
- Feiner-/Gröber-Schneiden (×2, ×3, ÷2, ÷3) zeigt Erweitern und Kürzen
- Gezielte Hinweise zu typischen Fehlern (Nenner addiert, größerer Nenner = größer …)
- Deutsch und Englisch (`?lang=de|en`, sonst Browsersprache), Dark Mode, reduzierte Bewegung
- Abschnitt „Die Mathematik dahinter“ direkt im Spiel

## Mathematische Konzepte
- Bruchbegriff als Teil eines Ganzen
- Erweitern, Kürzen, Gleichwertigkeit
- Addition gleich- und ungleichnamiger Brüche; Hinweise für den Unterricht

## Projektstruktur

- `index.html`: komplette Anwendung (HTML, CSS, JavaScript in einer Datei, keine externen Ressourcen).
- `show.py`: Python-GTK3/WebKit2-Wrapper für die Vollbildanzeige (X, ESC oder Q schließt).
- `start-bruch-pizza`: Startskript für den Galadriel-Kiosk.
- `screenshot.png`: Vorschaukachel für die Spiele-Übersicht (960×600, `index.html?demo=1`).

## Starten der Anwendung

### Standalone (lokaler Browser)
`index.html` in einem modernen Webbrowser öffnen. `?demo=1` zeigt einen festen Demo-Zustand.

### Standalone (Vollbild-Fenster)
```bash
python3 show.py
```
Benötigt `python3-gi` und `gir1.2-webkit2-4.1` (Ubuntu 24.04).

### Spiele-Seite
Das Bau-Skript `tools/spiele-bauen.sh` im Repo `math-it/mathematik-startseite` übernimmt
`index.html` und `screenshot.png` in das Spiele-Paket.

## Repository und Spiegel

- Hauptrepo: `git@elrond.mathematik.privat:math-it/bruch-pizza.git` (gitlab.mathematik.privat) – hier entwickeln.
- Spiegel (automatisch, nur lesen): https://gitlab.uni-freiburg.de/math-it/bruch-pizza und
  https://github.com/Huskynarr/bruch-pizza

## Lizenz
MIT, siehe [LICENSE](LICENSE).
