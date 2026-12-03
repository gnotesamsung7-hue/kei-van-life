# Kei Van Life: notes

Source of truth for decisions and status. Update on every change.

## Basics
- Repo: `gnotesamsung7-hue/kei-van-life` (public). Package name `com.markdave.keivanlife`. Do not change it: that would make Android treat it as a different app.
- Version: 3.1. Web build shows `3.1 (web)`; the APK shows `3.1.<run number>` from `versionName` in `app/build.gradle`. Bump both on every change (`VERSION` near the top of the game script, and `versionName`).
- APK link used by every QR code: `https://github.com/gnotesamsung7-hue/kei-van-life/releases/latest/download/KeiVanLife.apk`. The release asset is named `KeiVanLife.apk` (not `kei-van-life.apk`) because QR codes already printed and shared use that name. Keep it.
- Layout differs from the starter template on purpose: `index.html` sits at the repo root (not `www/`) so the existing GitHub Pages link keeps working; the Android project is `app/` at the root.

## Signing (changed in 3.1)
- Until 3.0 the keystore and its password were committed to the public repo. From 3.1 the workflow builds a signed **release** APK with the key from GitHub Secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
- Two options were given: a new private key (recommended; phones with 3.0 must uninstall once and lose saved progress) or the old key (installs over 3.0, but it stays public in git history). Record which one was chosen here: **not chosen yet**.
- Keep a private backup of the key file and passwords.

## Modes
- City drive: relaxed free roam around Quezon City (roads traced from the player's map picture), gas station, Dali store groceries, trip stamps.
- Dust Rally (3.1): three procedural closed dirt tracks (Paoay Sand Dunes, Pinatubo Lahar Trail, Rizal Red Dirt Loop), 1 to 3 laps, 3 AI rival vans (Relaxed/Normal/Fast, mild catch-up), dust particles, tyre ruts, sliding physics on dirt, results, best laps saved, stamps for finishing, winning, and winning on all tracks.
- Controls (rally): auto accelerate; hold left or right half of the screen to steer; one Brake button (hold when stopped to reverse); keyboard arrows/Space. "Help me steer" assist on by default.

## Standard features
- QR share in-game (Extras > Share the game) and `qr-card.html`; both decode to the APK link above.
- Wi-Fi race (rally only): WebRTC data channel, no STUN/TURN. Offer and answer are packed into short `KV1|...` codes and swapped by scanning QR codes (BarcodeDetector if present, otherwise jsQR), or by copy and paste. Host runs the AI vans and the start; both send their van 15 times a second.
- Sound studio: mic recordings (MediaRecorder, saved in IndexedDB `keivanlife/sounds`) for horn, go, lap, finish, bump, stamp.
- Art prompts: in game (Extras > Art prompts, copy buttons) and `ART_PROMPTS.md`.

## Tested (headless Chromium, software graphics)
- All three rally tracks finish with steering help on, and with it off using a simple steering bot. No console errors.
- Two separate browsers host and join a Wi-Fi race, connect, start together and see each other's van.
- Host QR and printable card QR decode correctly.
- Mic recording with a fake microphone saves, survives a reload and plays back.
- Android wrapper compiles against API 34; workflow YAML and manifest parse.

## Not tested yet
- Real phones: frame rate, touch steering feel, sound.
- Two real phones on Wi-Fi or a hotspot; the camera scanning a code from another phone's screen.
- Camera and microphone prompts inside the APK (the page runs from `file:///android_asset`, which Chromium treats as a secure origin).
- The GitHub Actions release build with secrets (first run after setup).

## Known leftovers
- In-game art prompts still include backdrops and pickups for the old Manila/Rizal/Batangas/Baguio expeditions (removed in 3.0).
