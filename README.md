# IELTS Entrance Test Platform

Static frontend for IELTS Listening, Reading, and Writing entrance tests. Deploy to **GitHub Pages** or **Netlify**.

## Setup

1. **Audio (Listening):** The app expects the listening audio at `assets/audio/listening.mp3`. A copy of `TEST 4.mp3` has been placed there. To use a different file, replace it or set `audioUrl` in `content/listening.json`.

2. **Logo (Listening screen):** Place your PISA logo at `assets/logo.png` to show it in the Listening header. If the file is missing, the header still shows "Listening" and the hint text.

3. **Google Sheet:** Deploy the Apps Script (see project docs) and set the Web App URL in `js/app.js` (`APP_CONFIG.SHEET_URL`). Admin password is in the same file (`APP_CONFIG.ADMIN_PASSWORD`).

## Editing content

- **Listening:** Edit `content/listening.json` only (parts, instructions, questions, `answerKey`, `audioUrl`). Do not change `js/app.js` for new questions or keys.
- **Reading:** Add `content/reading.json` when ready; structure similar to listening.
- **Writing:** Optional `content/writing.json` for task prompts and word limits.

## Deploy (Netlify)

1. Push this folder to a GitHub repo.
2. In Netlify: New site from Git → choose the repo.
3. Build command: leave empty (or `echo "static"`). Publish directory: `.` (root).
4. Deploy. The site will be served over HTTPS so `fetch()` to the Apps Script URL works.

## Deploy (GitHub Pages)

1. Push to GitHub.
2. Settings → Pages → Source: Deploy from branch → main (or your branch) → / (root).
3. Save. The site will be at `https://<username>.github.io/<repo>/`. Use that base URL when opening the app so `content/listening.json` and `assets/audio/listening.mp3` load correctly.

## Run locally

Open `index.html` in a browser. For loading JSON and audio, use a local server (e.g. VS Code Live Server, or `npx serve .`) so paths resolve correctly.
