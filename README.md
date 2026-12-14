<div align="center">

<img src="icons/icon-192.png" width="112" alt="Nachtfahrt-Icon">

# Nachtfahrt

**Einmal gemütlich durch die Nacht rund um Springe.**<br>
Regen auf der Scheibe, das Brummen des Motors und eine Landstrasse, die einfach weitergeht.

[![Jetzt losfahren](https://img.shields.io/badge/%E2%96%B6%20Jetzt%20losfahren-neoplay.github.io%2Fnachtfahrt-f1e6d2?style=for-the-badge&labelColor=05070d)](https://neoplay.github.io/nachtfahrt/)

<a href="https://neoplay.github.io/nachtfahrt/"><img src="docs/header.jpg" alt="Nachtfahrt: Blick über die Schulter des Fahrers auf die verregnete Landstrasse durch den Wald" width="100%"></a>

</div>

## Worum geht es?

Nachtfahrt ist eine ruhige Autofahrt zum Einschlafen, gemacht fürs Handy im Hochformat. Du sitzt hinten und schaust dem Fahrer über die Schulter durch die verregnete Windschutzscheibe, während der Wagen durch Wald, Felder, Dörfer, Berge, Tunnel und Alleen rollt. Kein Ziel, keine Punkte, kein Ende.

- 🌧️ **Wetter nach Wunsch:** Regenstärke und Lautstärke einstellbar, dazu fernes Gewitter, Nebel und eine beschlagene Scheibe, die du mit dem Finger freiwischen kannst.
- 🚗 **Ein Auto, das sich echt anhört:** Motor, Reifen auf nasser Strasse, Scheibenwischer und Gegenverkehr mit Dopplereffekt, alles im Browser erzeugt.
- 🌲 **Sechs Landschaften:** Wald, Felder, Dorf, Berge, Tunnel und Allee wechseln von selbst, oder du springst per Knopf weiter.
- 🪧 **Ortsschilder aus der Region:** Die Dörfer tragen echte Namen aus Springe, Bad Münder, Wennigsen und Umgebung.
- 🦊 **Kleine Begegnungen:** Ein Fuchs auf der Fahrbahn, eine Eule auf dem Leitpfosten, Rehaugen am Waldrand, ein Blitzer am Strassenrand.
- 🌙 **Dämmerung oder Nacht:** Die Tageszeit lässt sich umschalten, das Tempo passt sich auf Wunsch automatisch der Strecke an.

## Losfahren

Nachtfahrt läuft direkt im Browser: **[neoplay.github.io/nachtfahrt](https://neoplay.github.io/nachtfahrt/)**

Die Fahrt lässt sich als App installieren und funktioniert danach auch offline:

- **iPhone:** Teilen → «Zum Home-Bildschirm»
- **Android:** Menü → «App installieren»
- **Computer:** Installieren-Symbol in der Adresszeile

Die App bleibt immer im Hochformat und hält den Bildschirm wach, solange sie offen ist. Der Ton läuft weiter, wenn das Handy gesperrt wird.

| Aktion | So geht's |
|---|---|
| Losfahren | Startbildschirm antippen |
| Bedienleiste ein- und ausblenden | irgendwo auf die Szene tippen |
| Scheibe freiwischen | mit dem Finger über die beschlagene Scheibe ziehen |
| Tempo, Motorlautstärke | Tacho-Symbol |
| Regen, Gewitter, Nebel, Beschlag | Wolken-Symbol |
| Scheibenwischer | Wischer-Symbol |
| Dämmerung oder Nacht | Sonnen- bzw. Mond-Symbol |
| Landschaft wechseln | Berg-Symbol |

## Technik

Die ganze Fahrt steckt in einer einzigen HTML-Datei, ohne Bibliotheken und ohne Build-Schritt. Grafik und Geräusche werden im Code erzeugt, mit Canvas und Web Audio.

| Datei | Inhalt |
|---|---|
| `index.html` | Die Fahrt: HTML, CSS und JavaScript |
| `manifest.webmanifest` | Name, Farben, Hochformat und Icons für die Installation |
| `sw.js` | Service Worker für Offline-Betrieb und Updates |
| `icons/` | App-Icons, Favicon und Apple-Touch-Icon |
| `docs/` | Header-Bild für diese Seite |

Lokal testen: `python3 -m http.server` im Ordner starten und `http://localhost:8000` öffnen. Der Service Worker läuft nur über `https` oder `localhost`. Einstellungen und Kilometerstand liegen im `localStorage` des Browsers.
