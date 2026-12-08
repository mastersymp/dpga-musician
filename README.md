# DPGA Musician

Chord charts, Nashville numbers, set lists and a chord builder for the Duhaney Park Gospel Assembly band. It runs in any phone, tablet or laptop browser and keeps working with no internet once it has been opened.

## For the band

1. Open the GitHub Pages link on your phone.
2. Add it to your home screen:
   - **iPhone (Safari):** Share → Add to Home Screen
   - **Android (Chrome):** ⋮ → Add to Home screen (or Install app)
3. Open it once while you're online. After that it works offline, at church too.

Songs and set lists update by themselves whenever you open the app with internet.

## For MSP: updating the band library

The band's songs and set lists live in `library.json` in this repo.

1. Make your changes in the app: import songs, edit them, build Sunday's set.
2. Tap **Back up / export** (bottom of the song list) → **Download library.json**.
3. In this repo on GitHub: open `library.json` → the pencil, or **Add file → Upload files**, and replace it with the new file → **Commit changes**.
4. Within a minute or two, everyone's app picks it up the next time they open it online.

Edits a musician makes on their own device stay on that device unless they export and send them to you.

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
