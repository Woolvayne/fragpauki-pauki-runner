# 🦉 Pauki Runner – Quiz Dash

![Screenshot](docs/screenshot.png)

**Genre:** 3D Endless Runner · **Engine:** Three.js (lokal, kein CDN) · **Plattform:** CrazyGames HTML5 / Browser · **Branding:** FragPauki.de (nur Text/Maskottchen, keine externen Links)

Renne über den Campus, weiche aus und laufe durch richtige Quiz-Tore.

## ▶️ Spielen
`index.html` im Browser öffnen (file:// geht) oder Ordner auf statischem Hosting/Vercel deployen. Kein Build, keine Installation.

## 🎮 Steuerung
◀▶/AD Spur, Space/W/▲ Springen, S/▼ Ducken, P/Esc Pause, M Ton, Touch Wischen/Tippen.

## ✨ Features
- 3 Spuren, Tempo 9→24 m/s
- Hindernisse springen/ducken/ausweichen
- Münzen, Bücher, Combo ×3
- Quiz-Tore A/B, Schild-Bonus
- 3 Leben, Highscore localStorage
- Campus Welt, Banner, Wolken, Nebel
- WebAudio + Mute, Auto-Pause

## 📚 Dokumentation
- [Gameplay & Balancing](docs/GAMEPLAY.md)
- [Steuerung](docs/CONTROLS.md)
- [CrazyGames SDK v3 & Einreichung](docs/CRAZYGAMES.md)
- [Entwicklung & Architektur](docs/DEVELOPMENT.md)
- [Changelog](CHANGELOG.md)

## 📦 CrazyGames ZIP
`pauki-runner-crazygames.zip` enthält `index.html` + `three.min.js`.
SHA256: `ca85bf12104edca4190bb9b5e04754df8707fcf2dddad292828e6e255967a896`

## 🧩 CrazyGames SDK v3
`<script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>` defensiv: `init()` try/catch, `gameplayStart()` Play/Resume, `gameplayStop()` Pause/Game Over, alle Aufrufe guarded. Ohne SDK läuft lokal alles.

## 🧪 Test
Headless Chromium/Puppeteer 1280×720, Play + Gameplay simuliert, Screenshot geprüft, keine JS-Fehler.

## 🤖 Entstehung
Design/Balancing mit Arena API Modell `gpt-6.3-astra`, Ergebnis geprüft/angepasst.

## 📄 Lizenz
Proprietär © FragPauki / Maximilian Diekmann. Keine Weiterverwendung ohne Erlaubnis.
