# Side Quest – Test Report 2.2 (Call, Dauerquests, Dopplungen)

Headless-Chrome gegen die echte `index.html`.

- **Call-Ablauf, 17 Prüfungen in Tablet- und Handygröße:** Treffer mit Punkteübertrag, falscher Code, Fehlgriff mit Strafaufgabe, Start aus dem Dashboard, beschuldigte Person ohne Code, ohne aktive Mission, Abbrechen, normaler Login unberührt.
- **Dauerquests und Dopplungen, 10 Prüfungen:** 20 Spieler bekommen 20 verschiedene Dauerquests, Zuteilung bleibt stabil, ab dem 21. Spieler höchstens doppelt; in 40 Packs keine einzige bereits genommene Mission, solange ungenutzte übrig sind; bei aufgebrauchtem Pool wird weiter ausgeteilt.
- Die 71 Prüfungen aus 2.0 und 2.1 laufen weiter durch.

Nicht geprüft: echtes Tablet, Ton, ein ganzer Abend.

---

# Side Quest – Test Report 2.1 (Pack-Opening)

Headless-Chrome gegen die echte `index.html`, in 820×1180 und 390×844: 16 Prüfungen, alle bestanden.
Pack-Screen, gleiches Pack nach „Zurück“, verdeckte Karten ohne sichtbaren Text, Aufdecken einzeln und über „Alle aufdecken“, Aufdeck-Stand übersteht einen Neustart, Auswahl erscheint erst nach den Effekten, Auswahlwechsel bei einem freien Platz, Pack wird nach dem Nehmen verbraucht, ungültig gewordene Karten fallen heraus. Die 55 Prüfungen von 2.0 laufen weiter durch.

Nicht geprüft: Ton, Vibration und Flüssigkeit der Animationen auf einem echten Tablet.

---

# Side Quest – Test Report 2.0

Geprüft in Headless-Chrome (Playwright) gegen die echte `index.html`.

## Kompletter Spielablauf: 44 Prüfungen, alle bestanden
Gäste anlegen (inklusive Name mit Apostroph), Intro, Spieler-Code setzen, Figur wählen, falscher und richtiger Code, Mission mit Zielperson samt Got-you-Screen, Mindestens-Timer (nicht gestartet, läuft noch, geschafft), Zeitlimit-Timer, Dauerquest (Punkt, jede Person nur einmal), Call mit Prämie, falscher Call mit Freikauf, Ticker, Finale mit doppelten Punkten, Undo eines Calls samt Prämie, Code-Reset im Admin, Spielende, Abrechnung, Awards, Ranking.

## Weitere Prüfungen: 11, alle bestanden
Ton an/aus bleibt gespeichert, echtes Ziehen von drei Missionen, kein Spieler ist sein eigenes Ziel, Verwerfen kostet die Hälfte, Call durch Nichtspieler ohne Prämie, Pre-Party-Check, Backup-Export.

## Offline
Über einen lokalen HTTP-Server: Service Worker cacht `index.html`, Manifest, Icons und beide Schriftdateien. Nach dem Trennen der Verbindung lädt die App samt Pixel-Fonts.

## Sichtprüfung
Screenshots in 820×1180 (Tablet) und 390×844 (Handy) für Start, Auswahl, Dashboard, Ziehen, Missionsdetail, Erfolg, Abrechnung, Awards und Ranking. Kein horizontaler Überlauf.

## Nicht geprüft
- Installation als PWA und Offline-Start auf einem echten Tablet
- Ton und Vibration auf einem echten Gerät
- Touch-Bedienung und Auto-Logout im echten Betrieb
- Ein ganzer Abend mit vielen Spielern; die Punktwerte der neuen Missionen sind geschätzt

Die Pflicht-Abnahme auf dem Zieltablet aus `README_PARTY_RELEASE.md` gilt deshalb weiter.

---

# Side Quest – Test Report 1.0

## Automatisierte / technische Prüfungen

### JavaScript-Syntax
- kompletter Standalone-Spielcode mit `node --check` geprüft: **PASS**
- Service Worker mit `node --check` geprüft: **PASS**

### React/TypeScript-Source
- alle `.ts` / `.tsx`-Dateien über TypeScript `transpileModule` syntaktisch geprüft: **0 Syntaxfehler**
- vollständiger npm/Vite-Build in dieser Umgebung nicht möglich: `npm install` läuft aufgrund Registry-/Netzwerkzugriff ins Timeout

### PWA-Struktur
Geprüft:
- `index.html`: vorhanden
- `manifest.webmanifest`: gültiges JSON
- `sw.js`: syntaktisch gültig
- 192×192 Icon: vorhanden
- 512×512 Icon: vorhanden
- `display: standalone`
- `start_url: ./`
- alle im Precache referenzierten Assets vorhanden
- keine externen HTTP-/HTTPS-Laufzeitressourcen in `index.html`

Ergebnis: **PASS**

### HTTP-Asset-Test
Über lokalen statischen HTTP-Server geprüft:
- `/` → 200
- `/index.html` → 200
- `/manifest.webmanifest` → 200
- `/sw.js` → 200
- `/icons/icon-192.png` → 200
- `/icons/icon-512.png` → 200

Ergebnis: **PASS**

## Logic Smoke Test – echter Party-Build-Code

Der tatsächliche Inline-Spielcode des Party-Builds wurde in einer isolierten JavaScript-VM ausgeführt.

Geprüft:
1. frischer Produktionsbuild startet ohne Demo-Gäste
2. Standard-Preset = 90 aktive Missionen
3. 14 Missionen standardmäßig optional/deaktiviert
4. Mehrfachimport von 8 Gästen
5. Admin-PIN ändern
6. Pre-Party-Check erkennt individuelle PIN
7. Missionsziehen liefert maximal 3 Optionen
8. nur aktive Missionsvorlagen werden gezogen
9. Spieler kann nie sein eigenes Target sein
10. Mission kann übernommen werden
11. erfüllte Mission schreibt korrekte Punkte
12. erfüllte Mission wird `safe`
13. erfolgreicher Call zieht vollen Missionswert ab
14. Discard zieht 50 %, aufgerundet, ab
15. offene Mission am Spielende zieht 50 %, aufgerundet, ab
16. mehrfaches Spielende erzeugt keine doppelte Strafe
17. Settlement-Snapshot wird erzeugt
18. Snapshot bleibt gegen spätere Punkteänderungen stabil
19. Backup besitzt gültige Envelope-Daten
20. Backup setzt `lastBackupAt`

Testergebnis:

```json
{"pass":true,"activeMissions":90,"optionalMissions":14,"guests":8,"finalAnna":-8}
```

**Ergebnis: PASS**

## Browser-/Device-Test

Ein Chromium-Browser ist in der Arbeitsumgebung vorhanden, jedoch blockiert die Umgebung Navigation zu `localhost`, Container-IP und `file://` per Administrator-Policy (`ERR_BLOCKED_BY_ADMINISTRATOR`). Daher konnte kein glaubwürdiger vollständiger Browser-Service-Worker-Test auf einem echten virtuellen Origin durchgeführt werden.

Dies wird nicht als bestanden ausgegeben.

### Noch notwendig auf dem Zieltablet
- HTTPS-URL online öffnen
- PWA installieren
- Flugmodus aktivieren
- PWA erneut starten
- Tablet offline neu starten
- PWA erneut starten
- Datenpersistenz kontrollieren

Siehe `08_PARTY_RELEASE.md`.
