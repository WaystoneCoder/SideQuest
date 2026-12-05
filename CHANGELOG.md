# Changelog

## 2.4

- Selbst-Anmeldung: Auf der Spielerauswahl gibt es „Neu dabei? Selbst eintragen“. Name eingeben, dann Kennenlernen, Code und Figur wie gewohnt. Doppelte Namen werden abgelehnt. Der Gastgeber kann die Funktion in den Admin-Einstellungen abschalten.
- Pack-Opening: Nach dem Aufreißen decken sich die Karten von selbst nacheinander auf, das Seltenste zuletzt. Antippen deckt weiterhin sofort auf.
- Einlösen: Der Erfolgs-Screen reagiert auf die Seltenheit. Gewöhnlich bleibt schlicht, Selten bringt blaue Münzen und Funken, Episch Blitz und Wackeln, Legendär Strahlen, Goldregen, Banner und Fanfare. Die Punkte zählen hoch.
- Aus der Prüfung: Wer beim Aufdecken kurz zurück und wieder ins Pack geht, sieht keine hängende verdeckte Karte mehr. Die Selbst-Anmeldung lehnt Namen mit < oder > und interne Schlüsselwörter ab.

## 2.3

- Update-Fix: Neue Versionen kommen jetzt zuverlässig auf Tablet und im Browser an. Die App-Seite wird bei Internet immer frisch geladen (offline weiter aus dem Cache), der Cache umgeht den HTTP-Cache, und die offene App lädt sich nach einem Update einmal selbst neu.
- Kleine Versionsanzeige „v2.3“ unten auf dem Startscreen.

## 2.2

### Call
- Eigener, auffälliger Call-Button auf dem Startscreen (ersetzt „Falscher Call?“) und im Dashboard.
- Ablauf: Wer callt? → Wen? → Die beschuldigte Person gibt ihren Code ein und entscheidet allein am Tablet: „Getroffen“ bei der passenden Mission oder „Nein, falscher Call“.
- Treffer bucht Abzug und Prämie, ein Fehlgriff führt den Caller zur Strafaufgabe (oder 2 Punkte).
- „Ich wurde gecallt“ im Missionsdetail bleibt als zweiter Weg.

### Dauerquests
- 20 verschiedene Dauerquests statt einer. Jeder Spieler bekommt eine eigene; jede ist nur einmal im Spiel. Erst ab dem 21. Spieler wird eine doppelt vergeben.
- Die Dauerquest erscheint in der Endabrechnung unter „Missionen ansehen“.
- Award heißt jetzt „Dauerbrenner“.

### Weniger doppelte Missionen
- Missionen, die schon jemand genommen hat, kommen erst wieder in ein Pack, wenn alle anderen aufgebraucht sind.
- Nur angebotene, nicht gewählte Missionen dürfen später bei anderen wieder auftauchen.

## 2.1

### Pack-Opening
- Neue Missionen kommen als Pack: antippen, das Pack wackelt, reißt auf und teilt drei verdeckte Karten aus.
- Karten werden einzeln durch Antippen aufgedeckt, oder der Reihe nach über „Alle aufdecken“ (das Seltenste zuletzt).
- Effekte je Seltenheit: Gewöhnlich dreht sich um, Selten bekommt eine Aura und Funken, Episch dazu Screen-Shake, Legendär eine lange Spannungsphase, goldenen Blitz, Strahlen, Partikel, Banner und Fanfare.
- Legendäre Karten glänzen dauerhaft, epische pulsieren – auch auf dem Dashboard.
- Das Pack deutet an, was drin ist: Bei Episch oder Legendär funkelt es.
- Ein gezogenes Pack bleibt liegen, bis daraus Missionen genommen wurden. „Zurück“ würfelt nicht mehr neu. Karten, die inzwischen nicht mehr spielbar sind, fallen heraus.

### Fehlerkorrekturen
- Bei nur einem freien Missionsplatz ließ sich die vorausgewählte Karte nicht wechseln.
- Auf dem Handy bekam der Missionstext in der Auswahl zu wenig Breite.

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

### Look & Feel
- Pixel-Fonts: Press Start 2P für Überschriften, Buttons und Zahlen, VT323 für Fließtext. Beide liegen unverändert unter `fonts/` (SIL Open Font License) und werden offline gecacht.
- Arcade-Startscreen mit Sternen, „Press Start“, Laufband-Ticker und dezenten Scanlines.
- Pixel-Icons statt Unicode-Zeichen und Emojis.
- Seltenheitsstufen (Gewöhnlich, Selten, Episch, Legendär) als Farbcode an den Missionskarten.
- Animationen in Stufen: Screenwechsel, Karten-Flip beim Ziehen, Münzen und hochzählender Score bei Erfolg, Screen-Shake bei „Erwischt“, Ranking von hinten mit Podium.
- Sound per WebAudio (keine Dateien), abschaltbar auf dem Startscreen.
- Timer und Finale-Uhr aktualisieren nur noch die Anzeige statt den ganzen Screen neu aufzubauen.
- `prefers-reduced-motion` schaltet die Animationen ab.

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
