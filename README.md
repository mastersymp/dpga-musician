# DPGA Musician

Chord charts, Nashville numbers, set lists and a chord builder for the Duhaney Park Gospel Assembly band. It runs in any phone, tablet or laptop browser and keeps working with no internet once it has been opened.

## For the band

1. Open the GitHub Pages link on your phone.
2. Add it to your home screen:
   - **iPhone (Safari):** Share → Add to Home Screen
   - **Android (Chrome):** ⋮ → Add to Home screen (or Install app)
3. Open it once while you're online. After that it works offline, at church too.

Songs and set lists update by themselves whenever you open the app with internet.

## Band library and My charts

The song list has two sections:

- **Band library**: the songs and set lists in `library.json` in this repo. They update by themselves when someone opens the app online. Nobody can change them in the app.
- **My charts**: anything a musician imports, pastes or creates, saved on their own device.

Tapping **Edit a copy** on a band song makes the musician's own copy under My charts. The band's version stays as it is and keeps updating. Changing the key on a band song (**Make … my key**) is saved for that person only, without making a copy. Band set lists work the same way: **Make my copy** to change one.

## For MSP: updating the band library

1. Make your changes in the app: import songs (they go to My charts), or **Edit a copy** of band songs. To set the key DPGA plays a song in, use the **DPGA plays it in** field in the editor.
2. Tap **Back up / publish** (bottom of the song list) → **Publish band library** → **Download library.json**. It merges your copies into the band versions (same songs, no duplicates) and adds your new charts.
3. In this repo on GitHub, replace `library.json` with the new file and commit.
4. Everyone's app picks it up the next time they open it online.

Each musician can use **Back up / publish → My charts backup** to save their own charts, and **Restore / import** to bring them back on another device.

## Updating the app itself

When `index.html` changes, also change `VERSION` at the top of `sw.js` (for example `musician-v2`). That tells phones to download the new version instead of using the saved one.

## Turning on GitHub Pages

Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder: `/ (root)` (or `/docs` if the app lives there) → **Save**. GitHub shows the link after a minute.

## What's inside

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `library.json` | The band's songs and set lists |
| `sw.js`, `manifest.webmanifest`, `icons/` | Offline support and home-screen icon |
| `lib/` | PDF reader (pdf.js, Apache 2.0) and scan reader (Tesseract.js, Apache 2.0), kept here so imports work offline |
| `ocr/` | English data for the scan reader |

**Note:** if this repo is public, anyone with the link can read `library.json`. That's fine for public-domain hymns. For copyrighted songs, make the repo private. GitHub Pages on a private repo needs a paid GitHub plan; the other option is to keep those songs off GitHub and share them by sending people a library backup file.
