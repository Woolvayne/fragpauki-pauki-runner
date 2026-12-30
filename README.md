# Pauki Runner – Quiz Dash

3D Endless Runner mit Quiz-Toren für CrazyGames + FragPauki-Vermarktung.
Pauki, die Eule mit Schulranzen, rennt über den Schulcampus: ausweichen,
springen, ducken, Münzen & Bücher sammeln – und Mathe-/Englischfragen
beantworten, indem man durch das richtige Tor (A links / B rechts) läuft.

## Dateien

- `index.html` – komplettes Spiel (CSS + JS inline, keine externen Assets/Fonts/Bilder)
- `three.min.js` – Three.js lokal (kein CDN)

Einfach `index.html` im Browser öffnen oder den Ordner als HTML5-Game bei
CrazyGames hochladen (index.html + three.min.js ins ZIP).

## Gameplay

- **3 Spuren**, Auto-Run, Tempo steigt von 9 auf max. 24 m/s
- **Steuerung:** ◀ ▶ / A D Spurwechsel · Space / W / ▲ Springen · S / ▼ Ducken ·
  P / Esc Pause · M Ton an/aus · Touch: Wischen + Tippen links/rechts/Mitte
- **Hindernisse:** Bücherstapel (springen), Tische (ducken), großer Ranzen (nur ausweichen)
- **Sammeln:** Münzen (+10), Bücher (+50), Combo-Multiplikator bis ×3
- **Quiz-Tore:** Mathe (prozedural generiert) + Englisch (Fragenbank).
  Richtig = +250 × Combo + 🛡️ Schild (fängt einen Crash ab, 15 s),
  falsch/Mitte = Leben weg. Vor dem Tor wird das Tempo gedrosselt.
- **3 Leben**, Game Over + Restart, Highscore in `localStorage`
- **Sound:** WebAudio (synthetisiert, keine Audiodateien), Mute-Button
- **Pause** per P/Esc/Button und automatisch bei Tab-Wechsel
- Welt: Schulcampus mit Bäumen, Lampen, Bänken, Gebäuden und
  „FragPauki“-Bannern, Himmel, Wolken, Nebel, sparsame Schatten,
  responsive + Touch

## CrazyGames SDK v3

Eingebunden per
`<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>`
und komplett defensiv gekapselt:

- `SDK.init()` in try/catch (Promise-Fehler werden geschluckt)
- `game.gameplayStart()` bei Play/Resume/Restart
- `game.gameplayStop()` bei Pause/Game Over
- Alle Aufrufe guarded – ohne SDK (lokal, file://) läuft das Spiel normal

FragPauki.de erscheint nur als Text/Branding (Banner, Start-/Game-Over-Screen),
keine externen Links.

## Balancing

Design/Balancing mit Arena-Modell `gpt-6.3-astra` erarbeitet und geprüft
übernommen: Spuren ±2,6 m, Sprung ~2,15 m, Ducken 0,72 s, Unverwundbarkeit
nach Treffer 1,9 s, Spawn-Reihen immer mit erreichbarer freier Spur,
Quiz-freie Zone vor/nach den Toren, Schwierigkeit steigt über Distanz.

## Test

Headless-Chrome (Puppeteer, 1280×720, file://): Play geklickt, gelaufen,
Spurwechsel + Sprung simuliert, Screenshot geprüft, keine Konsolenfehler.
Screenshot: `~/workspace/your_files/fragpauki-games/pauki-runner.png`
