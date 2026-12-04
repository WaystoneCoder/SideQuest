# Changelog

## 2.0

### Aufgaben
- Missionsliste komplett ersetzt: 112 neue Missionen (Sag's, Mach's, Falle, Intel, Gruppe, Langzeit, Starter) statt 104 alter.
- 16 neue Strafaufgaben für falsche Calls.
- Keine Mission ist mehr standardmäßig deaktiviert; abschalten weiterhin unter Admin → Missionen verwalten.

### Mechanik
- Spieler-Code: Jeder Spieler vergibt beim ersten Login einen vierstelligen Code und wählt eine Pixel-Figur. Zurücksetzen unter Admin → Spieler & Punkte.
- Call-Prämie: Wer richtig callt, bekommt die Hälfte der Missionspunkte (aufgerundet). Beim Call wird abgefragt, wer erwischt hat.
- Falscher Call: Strafaufgabe oder 2 Punkte Abzug.
- Got-you-Screen nach erfüllten Missionen mit Zielperson, zum Vorzeigen.
- Anonymer Ticker auf dem Startscreen.
- Finale: Missionen und Boni zählen doppelt; Strafen bleiben einfach.
- Dauerquest: immer verfügbar, 1 Punkt pro Person, nicht callbar.
- Mindestens-Timer für Missionen, die eine Mindestdauer verlangen (`timerMode: "hold"`).
- Awards vor dem finalen Ranking (Top-Agent, Adlerauge, Geist, Pechvogel, Fehlalarm, High Roller, Händesammler).
- Undo eines Calls nimmt auch die Prämie zurück; Dauerquest-Treffer und Freikauf sind einzeln rückgängig zu machen.

### Fehlerkorrekturen
- Admin-Login zeigt die Standard-PIN nur noch, solange sie nicht geändert wurde.
- Schwierigkeit wird als „Leicht/Mittel/Schwer/Sehr schwer“ angezeigt statt als interner Schlüssel.
- Namen mit Apostroph (z. B. D'Angelo) funktionieren in Spielerauswahl und Adminbereich.
- Neuer Cache-Name im Service Worker, damit installierte Geräte das Update laden.

## 1.1
- Fix: Antwortfelder wurden durch den Auto-Logout-Aktivitätslistener bei Touch/Tastatur-Eingaben neu gerendert.
- Fix: virtuelle Tastatureingaben zählen nun als Aktivität, ohne den Screen zu ersetzen.
- Feature: persistente persönliche Countdown-Timer für zeitkritische Missionen.
- Feature: nach abgelaufenem/nicht gestartetem Timer wird beim Einlösen nachgefragt, ob die Mission innerhalb des Zeitfensters geschafft wurde.
- Feature: bei `Nein` kann ein neuer Versuch mit neuem Timer gestartet werden.
- Packaging: Manifest, Service Worker und lokale App-Icons im Party-Build enthalten.
