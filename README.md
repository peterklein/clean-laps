<img src="logo/logo.svg" width="72" alt="">

# Saubere Runden

Eine kleine Windows-App für iRacing. Sie zeigt, wie viele fehlerfreie Runden du am Stück gefahren bist, und zählt während der Fahrt live mit.

**[Neueste Version herunterladen](https://github.com/peterklein/saubere-rennen-iracing/releases/latest)**

![Bericht mit Challenge, Kurvenzähler und einer Liste sauberer Serien (Beispieldaten)](bilder/bericht.png)

*English: A small Windows tray app that counts your consecutive incident-free laps in iRacing. The app is currently available in German only.*

## Was die App kann

- **Saubere Serien:** listet alle Serien fehlerfreier Runden auf, mit Rundenzeiten, Schnitt und Bestzeit. Filtern kannst du nach Zeitraum, Auto, Strecke und Session.
- **100-Runden-Challenge:** zählt deine Runden ohne Incident, auch über mehrere Sessions hinweg. Bei einem Incident erscheint eine kurze Meldung über dem Spiel, und der Zähler springt auf 0.
- **Kurvenzähler:** zeigt, wie viele Runden dir auf einer Strecke noch bis 1000 Kurven ohne Incident fehlen.
- **Rundenarchiv:** speichert deine Ergebnisse dauerhaft, auch wenn du alte Telemetriedateien löschst.
- **Läuft im Systray:** neue Fahrten werden automatisch ausgewertet.

## Installation

Du brauchst Windows 10 oder 11 und iRacing. Administratorrechte sind nicht nötig.

1. Lade `SaubereRunden-Setup.exe` von der [Download-Seite](https://github.com/peterklein/saubere-rennen-iracing/releases/latest) herunter.
2. Starte die Datei und klicke auf „Installieren“.
3. Die App sitzt danach als grüner Haken unten rechts in der Taskleiste. Ein Linksklick öffnet den Bericht, ein Rechtsklick das Menü.

**Windows warnt vor einem unbekannten Herausgeber?** Das Setup ist nicht digital signiert, deshalb kann diese Meldung erscheinen. Installiere es nur, wenn du es von der oben verlinkten Seite geladen hast. Dort steht bei jeder Version auch die Prüfsumme (SHA-256) der Datei.

### Aufzeichnung in iRacing

Für die Liste der sauberen Serien muss iRacing deine Fahrten aufzeichnen. Ist das bei dir ausgeschaltet, fragt die App, ob sie es einschalten soll. Die Aufzeichnungen brauchen etwa 250 MB pro Fahrstunde, und iRacing löscht alte Dateien nicht von selbst.

### Rundenarchiv

Die App speichert die Ergebnisse jeder ausgewerteten Fahrt in `Dokumente\Saubere Runden\Rundenarchiv.json`. Aufzeichnungen, die schon ausgewertet sind, kannst du deshalb löschen, ohne Runden aus der Liste zu verlieren.

- **Sichern:** Kopiere die Datei einfach an einen anderen Ort. Über „Rundenarchiv anzeigen“ im Menü findest du sie schnell.
- **Neuer PC:** Lege die Datei dort vor dem ersten Start der App in denselben Ordner.
- **Zweite Kopie:** Die App führt eine weitere Kopie in ihrem eigenen Ordner und stellt das Archiv daraus wieder her, falls es fehlt oder beschädigt ist.

## So wird gezählt

- **Sauber** ist eine vollständige Runde ohne Incident-Punkte und mit gültiger Rundenzeit. Schon ein 1x beendet die Serie.
- **Serien in der Liste** gelten innerhalb einer Fahrt. Steigst du aus dem Auto aus, beginnt eine neue. Boxenrunden zählen nicht mit, unterbrechen die Serie aber auch nicht.
- **Die Challenge** läuft über alle Fahrten weiter, bis ein Incident passiert. Testfahrten zählen mit. Im Menü kannst du auf offizielle Sessions umstellen.
- **Der Kurvenzähler** berücksichtigt nur offizielle Rennen, Qualifyings und Time Trials.

Die 1000 Kurven sind ein Richtwert aus der Community. iRacing veröffentlicht die genaue Berechnung des Safety Ratings nicht. Der Zähler sagt dein Safety Rating also nicht voraus.

## Häufige Fragen

**Ich sehe die Meldung während der Fahrt nicht.**
Sie erscheint nur, wenn iRacing im Fenstermodus läuft. Im exklusiven Vollbild und in VR ist sie wahrscheinlich nicht zu sehen. Gezählt wird trotzdem.

**Wie bekomme ich Updates?**
Die App sucht kurz nach dem Start und danach einmal täglich nach einer neuen Version. Installiert wird sie erst, wenn du zustimmst. Die Suche kannst du im Menü abschalten.

**Wie werde ich die App wieder los?**
Über die Windows-Einstellungen unter „Apps“. Deine iRacing-Aufzeichnungen und dein Rundenarchiv bleiben erhalten. Hast du die Aufzeichnung über die App eingeschaltet, bleibt sie an. Ausschalten kannst du sie in `Dokumente\iRacing\app.ini` mit `irsdkAutoLogDisk=0`, während der Simulator geschlossen ist.

## Datenschutz

Die Auswertung läuft vollständig auf deinem PC. Es gibt kein Konto, keine Werbung und keine Nutzungsstatistik. Die App überträgt deine Fahrdaten nicht. Falls du deine Dokumente mit einem Cloud-Dienst wie OneDrive synchronisierst, landet auch das Rundenarchiv dort.

| Was | Wofür |
|---|---|
| Liest `Dokumente\iRacing\telemetry` | Auswertung deiner Fahrten. Die Aufzeichnungen werden nicht verändert. |
| Liest die Live-Daten des iRacing-SDK | Zählen während der Fahrt |
| Liest `Dokumente\iRacing\app.ini` | Prüfen, ob die Aufzeichnung an ist. Geändert wird die Datei nur mit deiner Zustimmung und nach einer Sicherung. |
| Speichert in `Dokumente\Saubere Runden` | Rundenarchiv mit Auto, Strecke, Datum und Rundenzeiten. Es bleibt nach der Deinstallation erhalten, du kannst den Ordner selbst löschen. |
| Speichert in `%LOCALAPPDATA%\SaubereRunden` | Bericht, zweite Kopie des Archivs, Einstellungen und Zählerstand. Die Deinstallation entfernt sie. Live gezählte Fahrten ohne Aufzeichnung bleiben dort erhalten. |

**Verbindung ins Internet:** Die App verbindet sich nur mit GitHub, um nach Updates zu suchen und sie auf Wunsch zu laden. Dabei erhält GitHub technisch bedingt deine IP-Adresse und den Namen der App. Mehr dazu steht in der [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## Haftung und Marken

Dies ist ein privates Fanprojekt. Es steht in keiner Verbindung zu iRacing und wird von iRacing weder unterstützt noch geprüft. „iRacing“ ist eine Marke der iRacing.com Motorsport Simulations, LLC.

Die App wird kostenlos und ohne Gewähr bereitgestellt. Für die Richtigkeit der Zahlen gibt es keine Garantie, maßgeblich sind immer die offiziellen Ergebnisse von iRacing. Du benutzt die App auf eigenes Risiko. Die gesetzliche Haftung, etwa bei Vorsatz und grober Fahrlässigkeit, bleibt davon unberührt.

## Fehler melden

Etwas stimmt nicht, oder dir fehlt etwas? Schreib ein [Issue](https://github.com/peterklein/saubere-rennen-iracing/issues). Hilfreich sind die Version der App (steht im Menü), was du gemacht hast und was stattdessen passiert ist. Issues sind öffentlich, hänge also keine Dateien mit persönlichen Daten an.

## Lizenz

Copyright © 2026 Peter Klein. Alle Rechte vorbehalten.

Du darfst die App kostenlos benutzen. Der Quellcode ist nicht öffentlich. Die App zu verändern oder an anderer Stelle anzubieten, ist ohne Erlaubnis nicht gestattet, Links auf diese Seite sind willkommen. Die Einzelheiten stehen in der [Lizenz](LICENSE).
