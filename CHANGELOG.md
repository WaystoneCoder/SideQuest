# Changelog

## 2.0

### Aufgaben
- Missionsliste komplett ersetzt: 112 neue Missionen (Sag's, Mach's, Falle, Intel, Gruppe, Langzeit, Starter) statt 104 alter.
- 16 neue Strafaufgaben für falsche Calls.
- Keine Mission ist mehr standardmäßig deaktiviert; abschalten weiterhin unter Admin → Missionen verwalten.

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
