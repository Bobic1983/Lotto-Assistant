# Lotto Assistant

Ein kleiner Helfer für Lotto 6aus49, TOTO 13er und Eurojackpot auf den Seiten der staatlichen Lottogesellschaften in allen 16 Bundesländern.

Der Assistant füllt deinen Spielschein aus, merkt sich deine Scheine und zeigt dir später, was du getroffen hast. Bezahlen, Abgeben und Einloggen machst du immer selbst. Das Add-on klickt nie auf "Kaufen", "Spielen" oder in den Warenkorb.

Alles bleibt auf deinem Rechner. Es gibt kein Konto, keine Werbung und kein Tracking. Von dir wird nichts verschickt (Einzelheiten unter [Datenschutz](#datenschutz)).

Aktuelle Version: **0.22.0**, fertig und veröffentlicht. Was sich geändert hat, steht im [CHANGELOG](CHANGELOG.md), den Projektstand findest du in [PROJECT_STATUS](PROJECT_STATUS.md).

## So sieht es aus

**Lotto 6aus49**

![Lotto-Panel auf der Lotto-Seite](bilder/lotto.png)

**Eurojackpot**

![Eurojackpot-Panel](bilder/eurojackpot.png)

**TOTO 13er**

![TOTO-Panel](bilder/toto.png)

**Kontrolle im Add-on-Symbol** (Lotto, TOTO mit automatischen Ergebnissen, Eurojackpot)

![Kontrolle der Treffer](bilder/kontrolle.png)

## Herunterladen

| Wo | Für | Datei |
| --- | --- | --- |
| [addons.mozilla.org](https://addons.mozilla.org/de/firefox/addon/lotto-assistant/) | Firefox | direkt installieren, Updates automatisch |
| [GitHub Releases](../../releases/latest) | Chrome, Brave, Edge, Opera, Vivaldi | `lotto-assistant-0.22.0-chrome.zip` |
| [GitHub Releases](../../releases/latest) | Firefox | `lotto-assistant-0.22.0-firefox.xpi`, von Mozilla signiert |

## Für Firefox

Am einfachsten über die offizielle Add-on-Seite von Mozilla:
https://addons.mozilla.org/de/firefox/addon/lotto-assistant/

Dort auf **Zu Firefox hinzufügen** klicken, fertig. Updates kommen dann automatisch.

Alternativ liegt unter [Releases](../../releases/latest) auch die Datei `lotto-assistant-…-firefox.xpi`. Sie ist von Mozilla geprüft und signiert. Einfach die Datei in ein Firefox-Fenster ziehen und **Hinzufügen** bestätigen.

## Für Chrome und Brave

Google erlaubt im Chrome Web Store keine Erweiterungen rund um Lotterien, auch nicht für staatliche Lotto-Seiten. Deshalb gibt es den Assistant für Chrome nur hier zum Herunterladen. Brave nutzt denselben Store, dort ist es genauso.

Die Installation dauert etwa zwei Minuten.

### So aktivierst du ihn

1. Unter [Releases](../../releases/latest) die Datei `lotto-assistant-…-chrome.zip` herunterladen.
2. Die ZIP-Datei in einen eigenen Ordner entpacken, zum Beispiel `Dokumente\Lotto Assistant`. Diesen Ordner nicht mehr löschen oder verschieben, sonst ist das Add-on weg.
3. Im Browser die Seite mit den Erweiterungen öffnen. Dazu die Adresse oben eingeben:
   - Chrome: `chrome://extensions`
   - Brave: `brave://extensions`
4. Oben rechts den Schalter **Entwicklermodus** einschalten.
5. Auf **Entpackte Erweiterung laden** klicken und den Ordner aus Schritt 2 auswählen.
6. Fertig. Damit du das Symbol immer siehst, oben rechts auf das Puzzle-Symbol klicken und den Lotto Assistant anheften.

So sieht es danach aus. Rechts oben ist der Entwicklermodus an, links oben ist der Knopf **Entpackte Erweiterung laden**, und der Lotto Assistant steht in der Liste:

![Erweiterungsseite in Chrome mit Entwicklermodus](bilder/chrome.png)

Wenn du jetzt eine Lotto-Seite deines Bundeslands öffnest, erscheint das Panel rechts oben auf der Seite.

### Gut zu wissen

- Chrome zeigt manchmal einen Hinweis, dass Erweiterungen im Entwicklermodus laufen. Das ist normal, du kannst ihn wegklicken.
- Updates kommen nicht von selbst, siehe [Neue Version installieren](#neue-version-installieren).
- Bitte den Ordner nicht umbenennen, solange das Add-on geladen ist.

## Andere Browser

Alle Browser, die auf Chromium aufbauen, können solche Erweiterungen in der Regel auf dieselbe Weise laden. Getestet sind Firefox, Chrome und Brave. Bei den anderen sollte es genauso gehen, ausprobiert habe ich es dort aber noch nicht.

| Browser | Seite mit den Erweiterungen | Stand |
| --- | --- | --- |
| Mozilla Firefox | über [addons.mozilla.org](https://addons.mozilla.org/de/firefox/addon/lotto-assistant/) | getestet, läuft |
| Google Chrome | `chrome://extensions` | getestet, läuft |
| Brave | `brave://extensions` | getestet, läuft |
| Microsoft Edge | `edge://extensions` | nicht getestet, sollte laufen. Der Schalter "Entwicklermodus" ist dort unten links |
| Opera | `opera://extensions` | nicht getestet, sollte laufen |
| Vivaldi | `vivaldi://extensions` | nicht getestet, sollte laufen |

Firefox muss mindestens Version 142 haben, die anderen Browser mindestens den Stand von Chrome 110. Das ist bei jedem aktuellen Browser der Fall.

In keinem Store außer bei Mozilla gibt es den Assistant: Chrome Web Store, Edge Add-ons und Opera Add-ons erlauben keine Erweiterungen rund um Lotterien.

Wenn es in einem dieser Browser hakt, freue ich mich über eine kurze Nachricht unter [Issues](../../issues).

## Neue Version installieren

- **Firefox über Mozilla:** Updates kommen von selbst.
- **Chrome, Brave und Co.:** Unter [Releases](../../releases/latest) die neue ZIP-Datei laden. Mit ihr den Inhalt des alten Ordners ersetzen, Ordnername und Ort bleiben gleich. Dann auf der Erweiterungsseite beim Lotto Assistant auf den Pfeil zum Neuladen klicken. Deine gespeicherten Scheine bleiben erhalten.

Welche Version du hast, siehst du auf der Erweiterungsseite deines Browsers neben dem Namen.

## Was der Assistant kann

| Spiel | Wo |
| --- | --- |
| Lotto 6aus49 | alle 16 Bundesländer |
| Eurojackpot | alle 16 Bundesländer |
| TOTO 13er Ergebniswette | die 10 Länder mit Online-TOTO: Baden-Württemberg, Bayern, Bremen, Hamburg, Hessen, Niedersachsen, Nordrhein-Westfalen, Rheinland-Pfalz, Sachsen, Schleswig-Holstein |

Ausgefüllt wird immer der Normalschein. Systemscheine legt der Assistant nicht an.

- **Lotto 6aus49** in allen 16 Bundesländern:
  - Du legst fest, aus wie vielen Zahlen dein Pool bestehen soll, von 6 bis 49. Der Assistant stellt ihn zusammen, oder du trägst deine eigenen Lieblingszahlen ein.
  - Zahlen, die du nicht willst, schließt du einfach aus.
  - Aus dem Pool erzeugt er auf Knopfdruck die Reihen für alle Felder. Dafür gibt es verschiedene Methoden, zum Beispiel reiner Zufall, ausgewogen oder ohne typische Muster.
  - Danach füllt er den Schein automatisch Feld für Feld aus, auch die Superzahl. Das Tempo kannst du wählen.
- **TOTO 13er** in allen 10 Ländern mit Online-TOTO:
  - Für jedes der 13 Spiele tippst du 1, 0 oder 2. Bei unsicheren Spielen wählst du zwei oder alle drei Ausgänge, bei sicheren nur einen.
  - Du wählst, was mindestens drin sein soll: 10, 11 oder 12 Richtige, falls deine festen Tipps stimmen.
  - Der Assistant baut daraus ein System mit möglichst wenigen Reihen, das genau das schafft. Mit "Garantie prüfen" kannst du es nachrechnen lassen.
  - Danach füllt er die Reihen automatisch auf dem Schein aus.
- **Eurojackpot** in allen 16 Bundesländern:
  - Du legst fest, wie viele Hauptzahlen (aus 1 bis 50) und Eurozahlen (aus 1 bis 12) in deinen Pool sollen. Der Assistant stellt beide Pools zusammen, oder du trägst deine eigenen Zahlen ein.
  - Aus den Pools erzeugt er die Reihen für alle Felder. Wie viele Felder dein Schein hat, erkennt er je nach Bundesland selbst.
  - Es gibt sechs Methoden, zum Beispiel Zufall, ausgewogen, ohne typische Muster oder ein verkleinertes System.
  - Danach füllt er den Schein automatisch Feld für Feld aus.
- **Kontrolle**: Mit "Schein speichern" merkt sich der Assistant deinen Schein. Nach der Ziehung klickst du oben im Browser auf das Symbol, trägst die gezogenen Zahlen ein und siehst sofort deine Treffer und Gewinnklassen. Bei TOTO holt er die Ergebnisse der 1. bis 3. Liga selbst, die übrigen Spiele klickst du an. Im Verlauf behältst du Einsatz und Gewinn im Blick.

## Datenschutz

- Der Assistant läuft nur auf den Seiten der 16 staatlichen Lottogesellschaften. Auf anderen Seiten ist er nicht aktiv.
- Er braucht nur eine Berechtigung: Speicher. Darin liegen deine Scheine, der Verlauf und die Einstellungen des Panels, nur in deinem Browser.
- Es gibt kein Konto, keine Werbung und keine Statistik über dich.
- Ins Internet geht der Assistant nur an einer Stelle: Wenn in der Kontrolle der Reiter TOTO offen ist, holt er die Fußballergebnisse bei [OpenLigaDB](https://www.openligadb.de). Abgefragt werden nur Liga und Spieltag, ohne Cookies und ohne Daten von dir.
- Die Links zum Unterstützen unten in der Kontrolle öffnen sich nur, wenn du sie anklickst.

## Lizenz

Der Lotto Assistant ist kostenlos. Alle Rechte bleiben beim Entwickler. Du darfst ihn nutzen, aber nicht kopieren, verändern oder weitergeben. Die Einzelheiten stehen in der [LICENSE](LICENSE).

## Hilfe und Fehler melden

Wenn etwas nicht klappt, schreib bitte unter [Issues](../../issues). Am meisten hilft mir, wenn du dazuschreibst:

- Bundesland und Spiel (Lotto, TOTO oder Eurojackpot)
- Browser und Version des Assistant
- was in der Statuszeile unten im Panel steht

## Wichtig

Der Lotto Assistant ist ein privates Projekt und hat nichts mit den Lottogesellschaften zu tun. Er erhöht deine Gewinnchancen nicht. Spiel bitte nur mit Geld, das du übrig hast. Teilnahme ab 18 Jahren.

Hilfe bei Problemen mit Glücksspiel: [check-dein-spiel.de](https://www.check-dein-spiel.de), Telefon 0800 1 37 27 00 (kostenlos und anonym).

## Unterstützen

Das Add-on ist kostenlos. Wer die Weiterentwicklung unterstützen möchte:

- [Buy me a coffee](https://buymeacoffee.com/bobiclabs)
- [PayPal](https://www.paypal.com/paypalme/WladimirReischeld)
