# QC Minivan Owners

A Suzuki Every game in 3D. Build your van in the garage, cruise around Quezon City (fill up, buy groceries, bring them home), race the **Dust Rally** against rival vans or a friend on Wi-Fi, or try **stealth camping**: park somewhere for the night and make it to sunrise without a knock on the window. `index.html` is the whole game (three.js and the QR tools are built in, so it runs offline); the rest of this repo turns it into an Android app.

The start screen shows the version. In the APK it reads `4.0.<build number>`, where the build number is the GitHub Actions run.

## Update the repo to version 4.0 (all in the browser)

The new name only changes what the app is called. The app ID, the repo and the QR link stay the same, so phones update over the top and keep their saved progress.

1. **Delete the old key from GitHub.** Open the `keystore` folder in the repo, open `keivanlife.jks`, click the three dots, choose *Delete file*, commit. Then open `kei_van_life_art_prompt.md` and delete it the same way (it is replaced by `ART_PROMPTS.md`).
2. **Add the signing key as secrets.** *Settings > Secrets and variables > Actions > New repository secret.* Make four secrets, `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD`, copying each value from the private file `signing-secrets-PRIVATE.txt` (sent separately, never put it in the repo). Use the values of one option only.
3. **Upload the new files.** Unzip this folder, then *Add file > Upload files* and drag in everything inside it. Commit to `main`.
4. If `.github/workflows/main.yml` did not come through (browsers often skip folders that start with a dot): *Add file > Create new file*, type `.github/workflows/main.yml` as the name, paste the contents of `main.yml` from the zip, commit.
5. Check *Settings > Actions > General > Workflow permissions* is set to **Read and write permissions**.
6. Open *Actions*. The **Build APK** run starts by itself after the commit and takes about 3 minutes. When it shows a green tick, the new APK is on the *Releases* page and the QR code gets it.

If the run fails at "Unpack the signing key", a secret is missing or misspelt: compare the four names in step 2.

## Links (these are what the QR codes point to)

- Android app: https://github.com/gnotesamsung7-hue/kei-van-life/releases/latest/download/KeiVanLife.apk
- Play in a browser: https://gnotesamsung7-hue.github.io/kei-van-life/ (turn on *Settings > Pages*, branch `main`, folder `/ (root)`)

Print `qr-card.html` (A6) to share the app. The same code is in the game under *Extras > Share the game*.

## Dust Rally

*Press Start > Dust Rally.* Pick a track (Paoay Sand Dunes, Pinatubo Lahar Trail, Rizal Red Dirt Loop), laps and rival speed.

- With **tilt steering** on (the default on phones): tip the phone away from you to go, towards you to brake and then reverse, and turn it like a steering wheel. Whatever angle you hold during the countdown counts as "stand still". *Level* resets that angle any time.
- With tilt steering off (*Options > Tilt steering*), or on a computer: the van accelerates by itself. Hold the left or right half of the screen to steer. Tap Brake before tight corners.
- *Help me steer* (on by default) keeps the van on the track and slows it for corners, so young drivers only need to steer a little. *I steer myself* turns that off.
- If the van gets stuck or goes far off the track, it is put back on the track after a few seconds.
- *View* switches between the diorama camera (tilted, toy-like view from above), chase camera and driver's seat. The city drive has the same three views.

### Race a friend on Wi-Fi (no internet needed)

Both phones on the same Wi-Fi, or one phone turns on its hotspot and the other joins it.

1. Both phones: *Dust Rally > Race a friend on Wi-Fi*, type your name.
2. Host phone: *Host a race*. A code appears.
3. Friend's phone: *Join a race*, point the camera at the host's code. A new code appears on the friend's phone.
4. Host phone: *Scan my friend's code* and point the camera at it. Both phones say **Connected**.
5. Host goes back to the rally menu, picks the track and taps *Start the race*. Both phones count down together.

If the camera won't scan, open *Camera not working?* and swap the codes by copy and paste instead.

## Tilt steering (city drive and Dust Rally)

Hold the phone sideways like a steering wheel. Tip the top edge away from you to drive forward, towards you to slow down (keep tipping to reverse), and turn the phone left or right to steer. The *Level* button (with the little dot) makes the way you are holding the phone right now the "stand still" angle. The steering and Brake buttons still work. Switch it off under *Options > Tilt steering*. If the phone has no tilt sensor, the game says so and uses the touch buttons.

## Custom build (Garage)

New tabs: **Lift** (stock, lowered, 1.5-inch, 3-inch), **Tyres** (city, all-terrain, mud-terrain), more **Decals** (flames, sun and stars, sampaguita, rally number, checker band, camo, swoosh), plus **your own text** and **your own picture** on the sides of the van. Lifts and off-road tyres grip better on dirt and rough ground, but are a bit slower and lean more in the city.

Parts unlock as you earn stamps. A locked part still shows on the van as a preview and says which stamp unlocks it. Your own text unlocks at 3 stamps and your own picture at 6.

## Stealth camping

*Press Start > Stealth camping.* Pick a spot: Academic Oval side street (easy), quiet subdivision street, 24-hour gas station, mountain viewpoint (medium) or mall rooftop parking (hard). Make it from 9 PM to 6 AM (about 2.5 to 3 minutes) without anyone knocking.

- The coloured cones on the ground show where people are looking: flashlights (yellow), neighbours at their windows (pink), car headlights (white), the CCTV camera (red). When someone sees the van, the **Suspicion** meter fills. At 100% you get a knock on the window.
- **Curtains** hide you inside, but the van heats up faster. **Window** cools you a little but you are easier to spot, and mosquitoes find you. **Aircon** cools you fast, but the engine is loud and guards come to check. **Hold to duck** when a cone sweeps towards you.
- If the **Heat** meter fills, you open the door for air, which everyone can see.
- Making it to sunrise earns stars (fewer close calls, more stars) and stamps that unlock lift kits, trail armour and camo.

## Your own sounds

*Options > Sound studio > Your own sounds.* Record your voice for the horn, race start, new lap, finish, bump, stamp, and for stealth camping: spotted, knock knock and sunrise. Recordings stay on the phone and replace the built-in sound until you tap *Use built-in*.

## What is where

| Path | What it is |
|---|---|
| `index.html` | The game (HTML, CSS, JavaScript in one file) |
| `qr-card.html` | Printable A6 card with the download QR code |
| `app/` | Android wrapper: one full-screen landscape WebView, with camera and microphone permission prompts |
| `.github/workflows/main.yml` | Builds the signed APK and publishes it as the latest release |
| `ART_PROMPTS.md` | One image-generator prompt per picture, with file name and size |
| `NOTES.md` | Decisions and status, kept up to date |
| `share/` | Older PNG QR cards (same link) |

The signing key is not in this repo. It lives only in GitHub Secrets and in your private copy.

## Matching your van's paint

Garage > Paint > *Photograph your van*, then tap the paint in the picture. In the APK this opens the phone's camera app, so the game itself needs no camera permission. *Choose a photo* uses a picture already on the phone.
