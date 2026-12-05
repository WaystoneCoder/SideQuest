# Side Quest 2.4

Geheime Missionen für Partys. Bloß nicht auffliegen.

Eine einzige `index.html` ohne Backend und ohne externe Abhängigkeiten, als PWA auf einem gemeinsamen Tablet gedacht. Der Spielstand liegt lokal im Browser und lässt sich als JSON-Backup exportieren.

## Was 2.x bringt
- 112 neue Missionen und 16 neue Strafaufgaben
- Spieler-Code und Pixel-Figur pro Spieler
- Prämie für richtige Calls, Strafaufgabe oder Punktabzug für falsche
- Dauerquest, Finale mit doppelten Punkten, Awards vor dem Ranking
- Pixel-Fonts, Arcade-Startscreen, Animationen und Sound
- Pack-Opening beim Ziehen neuer Missionen, mit Effekten je Seltenheit (2.1)

Details stehen im `CHANGELOG.md`.

## Spielregeln in Kurzform
- Jeder hält bis zu drei aktive Missionen und löst sie am Tablet ein.
- Wirst du korrekt gecallt, verlierst du die vollen Punkte der Mission. Wer dich erwischt hat, bekommt die Hälfte.
- Ein falscher Call kostet eine Strafaufgabe oder 2 Punkte.
- Verwerfen und offene Missionen am Spielende kosten die Hälfte der Punkte, aufgerundet.
- Im 30-Minuten-Finale zählen Missionen und Boni doppelt.
- Jeder hat eine eigene Dauerquest. Sie bringt 1 Punkt pro Person und kann nicht gecallt werden.
- Callen: am Tablet auf CALL drücken, dann entscheidet die beschuldigte Person mit ihrem Code.

Die Werte stehen als Konstanten oben im Skript: `CALL_REWARD_SHARE`, `FALSE_CALL_COST`, `FINALE_MULTIPLIER`, `QUEST_POINTS`. Die Dauerquests stehen in `const QUESTS=[…]`.

## Missionen anpassen
Die Missionen stehen in `const templates=[…]` in der `index.html`. Felder: `id`, `category`, `difficulty` (`easy`, `medium`, `hard`, `very_hard`), `points`, `requiresTarget`, `requiresAnswer`, `textTemplate` (mit `{TARGET}`), `bonusText`, `bonusPoints`, optional `timerMinutes` und `timerMode` (`within` = innerhalb der Zeit, `hold` = mindestens so lange).

## Upload
Für GitHub Pages den Inhalt dieses Ordners hochladen, sodass `index.html`, `sw.js`, `manifest.webmanifest`, `icons/` und `fonts/` direkt im Repository-Root liegen.

Bei jeder Änderung an den Dateien den Cache-Namen in `sw.js` (`CACHE`) hochzählen, sonst liefern installierte Geräte weiter die alte Version aus.

## Ältere Dokumente
`README_PARTY_RELEASE.md` beschreibt Vorbereitung und Ablauf am Abend und gilt weiterhin, nennt aber noch die Zahlen von 1.0 (104 Missionen, 90 aktiv). `TEST_REPORT.md` enthält oben den Stand von 2.0.

## Lizenzen
Die Schriften Press Start 2P und VT323 stehen unter der SIL Open Font License 1.1, siehe `fonts/OFL-*.txt`.
