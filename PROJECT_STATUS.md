# Project Status

Zurück zur [Anleitung](README.md) · [Änderungen](CHANGELOG.md) · [Lizenz](LICENSE)

## Last Updated

09.12.2026

## Project Overview

Der Lotto Assistant ist eine Browser-Erweiterung für die Seiten der staatlichen Lottogesellschaften in allen 16 Bundesländern. Er erzeugt Tipps für Lotto 6aus49, TOTO 13er und Eurojackpot, trägt sie in den geöffneten Normalschein ein und prüft gespeicherte Scheine nach der Ziehung. Einloggen, Bezahlen und Abgeben bleiben immer beim Nutzer.

Ein privates, kostenloses Projekt von Bobic Labs, ohne Verbindung zu den Lottogesellschaften.

## Development Status

**Completed / Published.**

Der geplante Funktionsumfang ist vollständig umgesetzt und veröffentlicht. Es gibt keine offenen Entwicklungsaufgaben. Das Projekt wird nur noch gepflegt, siehe [Maintenance](#maintenance).

## Current Version

**0.22.0**

| Kanal | Version | Veröffentlicht |
| --- | --- | --- |
| [addons.mozilla.org](https://addons.mozilla.org/de/firefox/addon/lotto-assistant/) (Firefox) | 0.22.0 | 01.12.2026 |
| [GitHub Release v0.22.0](../../releases/tag/v0.22.0) (Chrome-ZIP, Firefox-XPI) | 0.22.0 | 08.12.2026 |

Chrome-ZIP und Firefox-XPI im GitHub-Release enthalten denselben Programmcode, die XPI ist von Mozilla signiert (geprüft am 09.12.2026).

## Technical Architecture

- Browser-Erweiterung nach Manifest V3, geschrieben in reinem JavaScript, HTML und CSS. Kein Framework, keine fremden Bibliotheken, kein Code aus dem Internet.
- **Panel auf der Lotto-Seite** (Content-Script): erkennt Spiel und Bundesland, zeigt den passenden Generator und füllt den Schein Feld für Feld aus. Für jede Lotto-Plattform gibt es einen eigenen Adapter, denn die Seiten der Länder sind unterschiedlich aufgebaut. Mehrere Länder teilen sich eine Plattform.
- **Kontrolle im Add-on-Symbol** (Popup): Trefferprüfung für Lotto, TOTO und Eurojackpot, Verlauf mit Bilanz.
- **Speicherung** nur lokal im Browser (`storage.local`).
- **Einzige Verbindung nach außen:** OpenLigaDB für TOTO-Ergebnisse, nur bei offenem TOTO-Reiter, ohne Cookies.
- Eine gemeinsame Codebasis für Firefox und Chromium. Die Pakete unterscheiden sich nur im Manifest.

## Project Structure

Dieses Repository enthält die Anleitung und die fertigen Pakete, **keinen Quellcode**.

```text
README.md            Anleitung für Nutzer
CHANGELOG.md         Änderungen je Version
PROJECT_STATUS.md    diese Datei
LICENSE              Lizenz (alle Rechte vorbehalten)
bilder/              Bildschirmfotos für die Anleitung
Releases             Chrome-ZIP und signierte Firefox-XPI je Version
```

Inhalt eines Pakets: `manifest.json`, `content.js` und `eurojackpot.js` (Panel), `styles.css` und `eurojackpot.css`, `popup.html`, `popup.js` und `popup.css` (Kontrolle), `icons/`.

## Implemented Features

| Funktion | Umfang |
| --- | --- |
| Lotto 6aus49 | alle 16 Länder; Zahlenpool 6–49, Zahlen ausschließen, sechs Methoden, Superzahl |
| TOTO 13er Ergebniswette | 10 Länder mit Online-TOTO; Systemgenerator mit Garantie 10 bis 13 Richtige, Garantie-Prüfung, mehrere Scheine nacheinander |
| Eurojackpot | alle 16 Länder; sechs Methoden, getrennte Pools für Haupt- und Eurozahlen, Felderzahl je Land |
| Ausfüllen | ab dem geöffneten Feld; Stop und Weitermachen; vorhandene Kreuze bleiben; Abbruch bei fremden Zahlen |
| Schein speichern und prüfen | im Add-on-Symbol; Gewinnklassen, Verlauf, Bilanz |
| TOTO-Ergebnisse | automatisch für 1. bis 3. Liga (OpenLigaDB), übrige Spiele von Hand |
| Panel | minimieren, durchsichtig schalten, Erklärungen beim Drüberfahren |

In Berlin, Brandenburg, Saarland, Mecklenburg-Vorpommern, Sachsen-Anhalt und Thüringen gibt es kein Online-TOTO.

## Browser Compatibility

| Browser | Stand |
| --- | --- |
| Firefox ab 142 | **getestet**, läuft |
| Chrome ab 110 | **getestet**, läuft |
| Brave | **getestet**, läuft |
| Microsoft Edge | nicht getestet, technisch zu erwarten (Chromium) |
| Opera | nicht getestet, technisch zu erwarten (Chromium) |
| Vivaldi | nicht getestet, technisch zu erwarten (Chromium) |

Alle Lotto-, TOTO- und Eurojackpot-Seiten der Länder wurden in Firefox live geprüft, Chrome und Brave stichprobenartig auf mehreren Plattformen.

## Distribution Channels

| Kanal | Status |
| --- | --- |
| addons.mozilla.org (Firefox) | veröffentlicht, öffentlich gelistet, Updates automatisch |
| GitHub Releases | veröffentlicht: Chrome-ZIP zum Entpacken, signierte Firefox-XPI |
| Chrome Web Store | **nicht veröffentlicht.** Die Richtlinien erlauben keine Erweiterungen rund um Lotterien |
| Microsoft Edge Add-ons | **nicht veröffentlicht**, aus demselben Grund |
| Opera Add-ons | **nicht veröffentlicht**, aus demselben Grund |

## Recent Changes

- 09.12.2026: Lizenz, Changelog und Projektstand ergänzt, Anleitung um Datenschutz, Updates und Downloads erweitert.
- 08.12.2026: GitHub-Release 0.22.0 mit Chrome-ZIP und Firefox-XPI.
- 01.12.2026: 0.22.0 auf addons.mozilla.org, mit Chrome-Fassung, TOTO-Paarungen in Baden-Württemberg und durchsichtigen Symbolen.

Alle Versionen stehen im [CHANGELOG](CHANGELOG.md).

## Known Issues

- Der Assistant hängt vom Aufbau der Lotto-Seiten ab. Ändert eine Lottogesellschaft ihre Seite, kann das Ausfüllen dort ausfallen, bis eine angepasste Version erscheint.
- Chrome, Brave und Co. aktualisieren die entpackte Fassung nicht von selbst, und Chrome weist manchmal auf den Entwicklermodus hin. Beides liegt an der Installation außerhalb eines Stores.
- Edge, Opera und Vivaldi sind nicht getestet.

Derzeit sind keine Fehler bekannt.

## Build & Test Status

Stand 09.12.2026, Version 0.22.0:

| Prüfung | Ergebnis |
| --- | --- |
| Automatische Tests (alle Spiele und Länder, gegen gespeicherte Spielscheine) | 60 von 60 bestanden |
| Mozilla `web-ext lint` | 0 Fehler, 0 Warnungen |
| Live-Abfrage OpenLigaDB | bestanden |
| Prüfung durch Mozilla | bestanden, signiert und gelistet |
| Live-Test im Browser | Firefox, Chrome, Brave |

## Development Decisions

- **Sicherheit:** Der Assistant klickt nie auf Login, Warenkorb, Bezahlen, Abgeben, Kaufen, Spielen oder Quick-Tipp. Er füllt nur Normalscheine aus und legt keine Systemscheine an.
- **Datenschutz:** Alles bleibt lokal. Nur eine Berechtigung (Speicher), nur die 16 Lotto-Seiten, als einzige Verbindung OpenLigaDB.
- **Kontrolle im Add-on-Symbol** statt im Panel. So bleibt das Panel auf der Lotto-Seite übersichtlich, und die Prüfung geht auch ohne geöffnete Lotto-Seite.
- **Veröffentlichung nur bei Mozilla und auf GitHub**, weil die anderen Stores Lotterie-Erweiterungen nicht zulassen.
- **Kein öffentlicher Quellcode.** Die Lizenz ist „alle Rechte vorbehalten“.
- **Eine Codebasis** für alle Browser.

## Maintenance

- **Wartungsfall:** wenn eine Lotto-Seite umgebaut wird oder ein Fehler unter [Issues](../../issues) gemeldet wird. Neue Funktionen sind nicht geplant.
- **Neue Version veröffentlichen:**
  1. Tests und `web-ext lint` laufen lassen.
  2. Bei addons.mozilla.org hochladen, mit Versionshinweisen.
  3. Nach der Freigabe die signierte XPI laden.
  4. Ein GitHub-Release mit Chrome-ZIP und XPI anlegen.
  5. README, CHANGELOG und diese Datei anpassen.
- **Regeln für dieses Repository:** Texte auf Deutsch, einfach und in Du-Form. Kein Quellcode und keine persönlichen Daten. Bestehende Releases nicht verändern.
