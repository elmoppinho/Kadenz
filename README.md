# Kadenz 2.1 – Akkordtrainer

Gitarren-App zum Lernen von Tonika, Subdominante und Dominante, mit Beispielsongs aus den Liederbüchern Das Ding 1 bis 4 (Edition DUX). Sie läuft im Browser und lässt sich als Web-App auf dem Handy installieren. Danach funktioniert sie auch offline.

## Was drin ist

- **Lernen:** S–T–D und Sp–Tp–Dp in einem gemeinsamen Raster mit sechs Griffbildern; drehbarer Quintenzirkel, Parallelen und Schlüsse.
- **Karten:** 12 Karten pro Dur-Tonart (6 Akkordnamen, 6 Gitarrengriffe), 144 insgesamt. Links wischen = weiter, rechts = zurück. Im Modus Vervollständigen die passende Antwort auswählen; Fehler kehren nach bis zu drei weiteren Karten wieder. Lernstand und Runden bleiben lokal gespeichert.
- **Zirkel:** Quintenreise mit 6, 12 oder 23 Lücken auf beiden Ringen und danach zwölf Aufgaben zur ausgewählten Akkordfamilie. Fehler werden erneut geübt.
- **Design:** Nachtmodus standardmäßig aktiv, helles Design oder Systemmodus in den Einstellungen.
- **Tonarten:** alle Akkorde einer Tonart mit Griffbildern und Kapo-Tipp.
- **Loops:** typische Akkordfolgen mit passenden Songs.
- **Songs:** Songs aus Das Ding 1–4 und aktuelle Hits sowie sieben Weihnachtslieder; Filter nach Gruppe, Dur-/Moll-Tonart und Suche; Sortierung nach Tonart, Gruppe oder Titel, mit Mitspiel-Ansicht (Einzählen, live mitlaufende Akkorde).
- **Quiz:** zehn Fragen mit Ton, auch Gehörbildung.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die komplette App |
| `manifest.webmanifest` | Name, Farben und Icons für die Installation |
| `sw.js` | Service Worker: speichert alles für die Offline-Nutzung |
| `icons/` | App-Icons und Favicon |
| `fonts/` | die Schrift Jost, lokal eingebunden, mit Lizenz |
| `.nojekyll` | sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues Repository anlegen, zum Beispiel `kadenz`. Mit einem kostenlosen Konto muss es öffentlich sein, damit GitHub Pages funktioniert.
2. Alle Dateien aus diesem Ordner hochladen: im Repository **Add file → Upload files**, die Ordner `icons` und `fonts` einfach mit hineinziehen, dann **Commit changes**. Oder mit Git:

   ```bash
   git init
   git add .
   git commit -m "Kadenz Akkordtrainer"
   git branch -M main
   git remote add origin https://github.com/DEIN-NAME/kadenz.git
   git push -u origin main
   ```

3. Im Repository **Settings → Pages** öffnen. Unter **Build and deployment** bei **Source** „Deploy from a branch“ wählen, Branch `main`, Ordner `/ (root)`, dann **Save**.
4. Nach ein bis zwei Minuten läuft die App unter `https://DEIN-NAME.github.io/kadenz/`.

## Als App installieren

- **iPhone und iPad (Safari):** Seite öffnen, auf das Teilen-Symbol tippen, dann „Zum Home-Bildschirm“.
- **Android (Chrome):** Menü ⋮ öffnen, dann „App installieren“ oder „Zum Startbildschirm hinzufügen“.
- **Computer (Chrome oder Edge):** auf das Installieren-Symbol rechts in der Adressleiste klicken.

## Offline nutzen

Öffne die App einmal mit Internet und warte, bis sie geladen ist. Ab dann hat der Service Worker alle Dateien gespeichert, und Kadenz startet auch im Flugmodus. Der Gitarrenklang wird direkt im Gerät erzeugt und braucht kein Internet. Nur die Links zu den Akkordquellen brauchen eine Verbindung.

Im normalen Tonmodus verwendet Kadenz, soweit unterstützt, eine Playback-Audiosession auch bei eingeschaltetem iPhone-Lautlosschalter. Beim Mischen gilt der Lautlosschalter. Hörst du nichts, öffne die Einstellungen und tippe auf „Ton testen“.

## Updates

Wenn du eine Datei änderst, erhöhe in `sw.js` die Zeile `const VERSION = 'kadenz-v2.8';`, zum Beispiel auf `kadenz-v3`. Beim nächsten Start mit Internet lädt die App die neuen Dateien. Falls du die Änderung nicht gleich siehst, schließ die App einmal ganz und öffne sie neu.

## Lokal testen

Service Worker laufen nur über `https://` oder `localhost`, nicht per Doppelklick auf die Datei. Im Ordner der App:

```bash
python3 -m http.server 8000
```

Dann im Browser `http://localhost:8000` öffnen.

## Quellen und Lizenzen

- **Schrift:** Jost von The Jost Project Authors, SIL Open Font License 1.1, siehe `fonts/OFL.txt`.
- **Songs:** Titel und Akkordfolgen aus den Liederbüchern Das Ding (D 66), Das Ding 2 (D 77), Das Ding 3 (D 88) und Das Ding 4 (D 99), Edition DUX. Die App enthält keine Liedtexte, die stehen in deinem Buch. Die Akkordquellen sind in der App bei jedem Song verlinkt.
- **App-Code:** Für den Code ist noch keine Lizenz festgelegt. Wenn du das Repository mit anderen teilen willst, kannst du auf GitHub eine hinzufügen.

## Update von Version 1

Ersetze die Dateien im bisherigen Repository, ohne die URL oder den Repository-Namen zu ändern. Die bisherige lokale Einstellung `kadenz:v1` wird weiterhin verwendet. Der neue Lernstand liegt separat unter `kadenz:study:v2`. Nach dem Update die App einmal vollständig schließen und mit Internet erneut öffnen. Die Lernrunden sind lokal, nicht zwischen Geräten synchronisiert. Die Grifferkennung prüft die Auswahl des passenden Diagramms, nicht das tatsächliche Gitarrenspiel per Mikrofon.

### Weihnachtslieder (2.1)

Vereinfachte Akkord-Übefassungen ohne Liedtexte. Bearbeitungen nach [Wikibooks, Mjchael](https://de.wikibooks.org/wiki/Benutzer:Mjchael/Sammlungen/Weihnschtslieder) unter [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/); Tonarten und Akkorddauer teilweise angepasst. Weitere eigene Übefassungen orientieren sich an der [Akkordübersicht](https://chromtuner.com/de/chords/songs/christmas). Der Filter verwendet die hinterlegte Spieltonart bzw. vorhandene Mollkennzeichnung, nicht eine neue Analyse der Originalaufnahmen.


## Version 2.2 – Mitspielen mit Text und neuem Homescreen-Icon

- Die sieben Weihnachtslieder enthalten gemeinfreie ausgewählte Strophen (bei Jingle Bells erste Strophe und Refrain) mit eigenen vereinfachten, taktbasierten Gitarrenbegleitungen. Keine Kopie einer Aufnahme oder einer geschützten modernen Bearbeitung. Die Begleitungen sind Übefassungen, keine verbindlichen Notenausgaben; insbesondere Auftakte, Textvarianten und Harmonisierungen können von anderen Fassungen abweichen.
- Text und farbige Akkorde stehen übereinander. Der Scrollverlauf folgt der Audio-Uhr, der aktuelle Akkord und die Griffe werden gezeigt. Pause setzt beim aktuellen Akkord neu ein (mit Einzählen). Antippen eines Akkords startet an dieser Stelle; mit Auto-Scroll lässt sich das automatische Scrollen deaktivieren. Die frühere Akkord-Loop-Ansicht bleibt vorhanden.
- Textgrundlagen: traditionelle historische Fassungen, siehe https://de.wikisource.org/wiki/Volkslieder , https://de.wikisource.org/wiki/Weihnachtsgru%C3%9F und https://en.wikisource.org/wiki/Jingle_Bells . Historische Autoren sind jeweils in der Liedansicht genannt. Keine Liedtexte für die übrigen Songs.
- Neue Icons: Apple Touch 180px, PWA 192/512px, maskable 512px, Favicon. Auf iOS aktualisiert sich ein vorhandenes Homescreen-Icon ggf. erst nach Entfernen und erneutem Hinzufügen über Safari. Lokale Daten zuvor sichern, soweit möglich; nicht die Safari-Websitedaten löschen.

## Version 2.3 – reparierter Mitspielmodus

Die bisherige Audio-Uhr wurde im Mitspielmodus durch einen unabhängigen, monotonen Taktgeber ersetzt. Text, Akkordwechsel und Griffbilder laufen auch bei blockierter oder fehlender Web-Audio-Ausgabe. Der Ton folgt diesem Taktgeber. Der Start erfolgt unmittelbar ohne Einzählen. Pause/Fortsetzen erhält die genaue Taktposition; Tempoänderungen wirken sofort. Ton an/aus, Auto-Scroll an/aus, Fortschritt, Liedposition und Wiedergabestatus sind direkt sichtbar. Die reine Akkordansicht nutzt denselben Taktgeber; Öffnen der Ansicht startet noch keine Wiedergabe. Die Anzeige v2.3 dient zur Kontrolle des Cache-Updates. Bei Verlassen der App wird die Wiedergabe pausiert.

Update: Alle Dateien im bisherigen Repository ersetzen. App vollständig schließen und bei bestehender Internetverbindung erneut öffnen, ggf. ein zweites Mal. Die Anzeige v2.3 im Mitspielmodus bestätigt die neue Version. Keine Websitedaten löschen; lokale Lernstände bleiben im bestehenden Speicher.


## Version 2.4 – getrennte Mitspiel-Bedienung

Der scrollende Text-/Akkordbereich hat keine Außenpolsterung mehr, die ihn über die Bedienelemente schieben könnte. Der zusätzliche Scrollraum liegt im Inhalt. Play/Pause und Tempo befinden sich in einer eigenen festen unteren Leiste. Spielweise, Neustart und Auto-Scroll sind in den Mitspiel-Einstellungen erreichbar. Die App-Navigation ist während des Mitspielens ausgeblendet und deaktiviert; das X oben schließt die Ansicht. Textstellen können bei pausierter Wiedergabe als Einstieg ausgewählt werden, nicht versehentlich während des Spielens. Der Cache ist auf v2.4 aktualisiert; bestehende Speicherstände bleiben unverändert.

## Version 2.5 – Vollbild-Karteikartenquiz

„Vervollständigen“ öffnet eine eigene Vollbildansicht innerhalb der PWA. Die Frage und die vier Antwortfelder stehen in einem festen Raster; Rückmeldung, Anhören und Weiter befinden sich in einem festen unteren Bereich. Die normale Kartenansicht und die Hauptnavigation bleiben beim Quiz ausgeblendet. Zurück (oder Browser-Zurück) schließt das Quiz; die laufende Runde samt Antwort und Wiedervorlagen bleibt gespeichert. Die Tonart bzw. der Umfang wird vor dem Öffnen im Kartenreiter gewählt. Im Quiz erscheint v2.5. Der Cache wurde aktualisiert, die lokalen Speicherschlüssel bleiben gleich.

### Version 2.7 – globaler Lautlosmodus

Der App-Ton ist bei erstmaliger Verwendung dieser Version ausgeschaltet und lässt sich über das Lautsprechersymbol, die Einstellungen, das Vollbild-Karteikartenquiz oder den Mitspielmodus umschalten. Die Einstellung wird lokal gespeichert. Lautlos öffnet keinen AudioContext und startet keine stummen Medien. Der Mitspielmodus und visuelle Loops laufen unabhängig von Audio weiter. Mix-Quizrunden enthalten lautlos keine Hörfragen; Gehörbildung benötigt eingeschalteten Ton. Im Tonmodus wird, soweit unterstützt, eine Ambient-Audiosession verwendet; der Hardware-Lautlosschalter kann die Klänge deshalb stummschalten. Eine echte Spotify-/iOS-Prüfung steht aus.


## Version 2.8 – Audio wieder hörbar

Der globale Lautlosmodus bleibt bestehen: Er erzeugt keine Audiosession und keine Audio-Engine; Text und visuelle Übungen funktionieren ohne Ton. Beim Einschalten über den Lautsprecher ertönt die Tonika als Bestätigung. Der Tontest funktioniert jetzt auch aus dem Lautlosmodus und korrigiert eine auf null stehende interne Lautstärke. Die normale Audioausgabe nutzt nach Möglichkeit `playback` (auch bei iPhone-Lautlosschalter; Spotify kann unterbrochen werden). Optional steht in den Einstellungen „Mischen“ (`ambient`, respektiert den Lautlosschalter) zur Verfügung. Beim Ausschalten bzw. Freigeben der Audio-Engine wird die explizite Session auf auto zurückgesetzt. Der Tontest prüft den Zustand der Audio-Engine, nicht die tatsächliche Ausgabe auf Hardware. Bestehende Lernstände und die Lautlos-Einstellung bleiben erhalten. Cache-Version v2.8.
