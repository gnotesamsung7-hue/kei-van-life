# QC Minivan Owners (formerly Kei Van Life): notes

Source of truth for decisions and status. Update on every change.

## Basics
- Repo: `gnotesamsung7-hue/kei-van-life` (public). Package name `com.markdave.keivanlife`. Do not change it: that would make Android treat it as a different app.
- Name: **QC Minivan Owners** from 4.0 (was Kei Van Life: Every Generation). Only the display name changed (title screen, page title, Android label, QR card, share text). Package name, repo, save key and APK file name are unchanged on purpose, so updates install over the top and saves are kept.
- Version: 4.0. Web build shows `4.0 (web)`; the APK shows `4.0.<run number>` from `versionName` in `app/build.gradle`. Bump both on every change (`VERSION` near the top of the game script, and `versionName`).
- APK link used by every QR code: `https://github.com/gnotesamsung7-hue/kei-van-life/releases/latest/download/KeiVanLife.apk`. The release asset is named `KeiVanLife.apk` (not `kei-van-life.apk`) because QR codes already printed and shared use that name. Keep it.
- Layout differs from the starter template on purpose: `index.html` sits at the repo root (not `www/`) so the existing GitHub Pages link keeps working; the Android project is `app/` at the root.

## Signing (changed in 3.1)
- Until 3.0 the keystore and its password were committed to the public repo. From 3.1 the workflow builds a signed **release** APK with the key from GitHub Secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
- Two options were given: a new private key (recommended; phones with 3.0 must uninstall once and lose saved progress) or the old key (installs over 3.0, but it stays public in git history). Record which one was chosen here: **not chosen yet**.
- Keep a private backup of the key file and passwords.

## Modes
- City drive: relaxed free roam around Quezon City (roads traced from the player's map picture), gas station, Dali store groceries, trip stamps.
- Dust Rally (3.1): three procedural closed dirt tracks (Paoay Sand Dunes, Pinatubo Lahar Trail, Rizal Red Dirt Loop), 1 to 3 laps, 3 AI rival vans (Relaxed/Normal/Fast, mild catch-up), dust particles, tyre ruts, sliding physics on dirt, results, best laps saved, stamps for finishing, winning, and winning on all tracks.
- Controls (rally): tilt steering by default (3.3). Without tilt: auto accelerate; hold left or right half of the screen to steer; one Brake button (hold when stopped to reverse); keyboard arrows/Space. "Help me steer" assist on by default and also works with tilt.
- Tilt steering (3.3, `tilt.js`): `devicemotion` accelerationIncludingGravity turned into screen axes with `screen.orientation.angle`. Roll (turn like a wheel): dead zone 3 degrees, full lock at 24. Pitch (top edge away = go, towards = brake then reverse): measured from the "level" angle, dead zone 5 degrees, full at 20. Level is taken at the start of a drive, during the rally countdown, and by the Level button. City: back tilt brakes, and below 2 units/s it shifts D to R by itself (and back). Touch and keys still override. Falls back to the buttons if no motion events arrive within 1.6 s (message on touch devices only). iPhone permission is asked once on a tap; Android WebView needs none.
- Custom build (4.0, `decals.js` plus garage): lift (stock, lowered -0.6, +1.3, +2.6 units), tyres (radius 2.9 / 3.2 / 3.5, wider, tread lugs). Effects in `stats()`: lift changes top speed, grip, rough-road and lean (`tip`); tyres add rough-road and a `dirt` grip factor used in the rally. Old saves with the "Offroad lift" body kit are moved to the 1.5-inch lift and all-terrain tyres; the kit becomes Trail armour (bars, snorkel, flaps). Decals 4 to 10 and own text/picture are drawn into a canvas per side (patterns mirrored on the far side so flames point backwards; text never mirrored), with the wheel arches cut out. Own pictures are resized to 220 px and saved in `S.dimg` under a random key, so a Wi-Fi rival never shows your picture on their van.
- Unlocks (4.0): lowered = 10 km driven; 1.5-inch lift = finish a rally; 3-inch lift = Seasoned stealth camper; all-terrain = rally win; mud-terrain = win all rally tracks; Trail armour and Camo = First night out; flames = rally win; sun and stars = Around the Circle; sampaguita = Grocery run; rally number = finish a rally; checker = all tracks; swoosh = 50 km; own text = 3 stamps; own picture = 6 stamps. Older parts stay free.
- Stealth camping (4.0, `camp.js`): five spots, night 9 PM to 6 AM in 150 to 180 s. Suspicion rises while the van is inside someone's cone: power x look x closeness. Look = 0.25 parked + 0.35 curtains open + 0.15 window + 0.3 aircon + 1.1 door open, x0.4 when ducking, x spot brightness. Decays 3%/s after 1.2 s unseen. Heat per second: spot base (0.14 to 0.75) + 0.3 curtains + 0.35 ducking - 0.6 window - 3.5 aircon; at 100 the door opens for 3 s. Aircon noise reaches 170 units: guards in range start to investigate (0.35/s) and walk over to inspect for 3.6 s. Mosquito slaps (window open, street spots) are a small noise. Watchers: guards/tanod/ranger on paths with flashlights (spot lights plus ground cones), joggers before dawn, nosy neighbours (window, then sometimes walk out to peek), cars with headlights, a sweeping CCTV. Stars: 3 if suspicion stayed under 35%, 2 under 70%. Stamps: camp1, camp3, campall, ghost.
- Balance check (simulated, 6 nights per spot): a careful bot (curtains closed, window when warm and nobody looking, duck when a cone is near, short aircon bursts when nobody is close) wins oval 6/6, subdivision 4/6, gas 6/6, mall 6/6, viewpoint 6/6. Doing nothing loses most nights except on the easy spot; curtains open with aircon on loses within the first hour everywhere.

## Look (3.2, rally and city drive)
- "Diorama" style from the player's Garbage Country notes: default camera tilted about 48 degrees down with a 38 degree lens (50 in portrait); warm sun (#ffe0ad) with soft PCF shadows that follow the van; cool sky (#8eb8d9) and moss (#4b5e3c) fill; one full-screen pass with tilt-shift blur at the top and bottom, ACES tone mapping, light bloom, warm highlights / cool shadows grade and vignette (`look.js` part of the game script).
- The scene renders into a half-float target when the phone supports it (otherwise 8-bit); the target asks for a stencil buffer only to get 24-bit depth (16-bit caused striped roads).
- Swaying grass tufts drawn as one instanced mesh per scene; patchy ground colours; dust drifts with the wind; contact shadow under the van.
- Garage and start screen keep their old look on purpose.
- Not done from the notes: grunge/rust textures on vans and props, ruins (the player chose to keep the Philippine tracks).

## Standard features
- QR share in-game (Extras > Share the game) and `qr-card.html`; both decode to the APK link above.
- Wi-Fi race (rally only): WebRTC data channel, no STUN/TURN. Offer and answer are packed into short `KV1|...` codes and swapped by scanning QR codes (BarcodeDetector if present, otherwise jsQR), or by copy and paste. Host runs the AI vans and the start; both send their van 15 times a second.
- Sound studio: mic recordings (MediaRecorder, saved in IndexedDB `keivanlife/sounds`) for horn, go, lap, finish, bump, stamp, and (4.0) spotted, knock, sunrise.
- Art prompts: in game (Extras > Art prompts, copy buttons) and `ART_PROMPTS.md`.

## Tested (headless Chromium, software graphics)
- All three rally tracks finish with steering help on, and with it off using a simple steering bot. No console errors.
- Two separate browsers host and join a Wi-Fi race, connect, start together and see each other's van.
- Host QR and printable card QR decode correctly.
- Mic recording with a fake microphone saves, survives a reload and plays back.
- Android wrapper compiles against API 34; workflow YAML and manifest parse.

- Tilt (3.3): synthetic motion events in landscape: tipping forward drives, rolling right turns the same way as the right arrow key, tipping back brakes then reverses (and shifts back to Drive), the rally van stands still at the level angle and runs at about 98 km/h tipped forward. Level button and tilt UI appear only while motion data arrives.
- Garage (4.0): locked parts preview but don't fit; lift, tyres, all decals, own text and own picture render with no errors.
- Stealth camping (4.0): all five spots render; balance simulation above; caught, sunrise and drive-off endings.

## Not tested yet
- Real phones: frame rate (shadows plus the full-screen pass cost more than 3.1; stealth camping adds up to 3 spot lights and 3 point lights), tilt feel and whether the angles suit how kids hold the phone, touch steering feel, sound.
- Choosing your own decal picture through the APK photo picker (works through the same bridge as the paint photo).
- Two real phones on Wi-Fi or a hotspot; the camera scanning a code from another phone's screen.
- Camera and microphone prompts inside the APK (the page runs from `file:///android_asset`, which Chromium treats as a secure origin).
- The GitHub Actions release build with secrets (first run after setup).

## Known leftovers
- The old `S.parts`/coins purchase code in the garage is unused now (everything is unlocked by stamps or free).
- In-game art prompts still include backdrops and pickups for the old Manila/Rizal/Batangas/Baguio expeditions (removed in 3.0).
