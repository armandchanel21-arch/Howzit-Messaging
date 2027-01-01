# Howzit

A clean, Android-installable Progressive Web App (PWA) messaging interface with a dark slate and subtle blue theme, Google / Firebase Authentication support, voice notes, polls, media attachments, statuses, channels, communities, and local JSON backups.

## Features

- **Google Authentication (Firebase)**: Sign in with Google via Firebase Auth (or email fallback) — no phone numbers required.
- **Installable Android PWA**: Includes `manifest.json`, offline-caching `sw.js` service worker, and `192×192` / `512×512` PNG icons (standard + maskable).
- **Messaging UI**: Text, replies, reactions, starring, search-in-chat, pinning, muting, archiving, disappearing messages toggle, and polls.
- **Rich Media**: Real microphone voice note recording (`MediaRecorder`), photo/document attachments, geolocation sharing, and contact cards.
- **Updates, Channels & Communities**: Post status updates, create channels, and organize communities.
- **Dark Slate & Clean Light Themes**: Restrained blue accents tailored for readability.
- **Backup & Restore**: Export/import your local state as JSON anytime in Settings.

## Deploy to GitHub Pages (Free HTTPS Install Link)

1. Create a new **public** repository on GitHub (e.g., `howzit`).
2. Upload all files from this folder to the repository root (including `index.html`, `manifest.json`, `sw.js`, `icons/`, `.nojekyll`, and `.github/`).
3. Go to **Settings → Pages** in your GitHub repository.
4. Under **Build and deployment → Source**, select **GitHub Actions**.
5. Wait ~30–60 seconds for the workflow to finish. Your live HTTPS URL will be:
   `https://<your-username>.github.io/<repo-name>/`

## Install on Android (Chrome)

1. Open your GitHub Pages `https://` URL in **Chrome on Android**.
2. Tap **Install** on the in-app banner (or **⋮ Menu → Install app**).
3. Howzit installs as a standalone app on your home screen.

## Connect Firebase Google Sign-In (Optional)

1. Create a project at [Firebase Console](https://console.firebase.google.com/).
2. Enable **Authentication → Sign-in method → Google**.
3. Under **Authentication → Settings → Authorized domains**, add `<your-username>.github.io`.
4. Copy your Web App config JSON from **Project Settings → General → Your apps**.
5. Open Howzit, tap **Connect Firebase**, and paste your config JSON.

## Project Structure

```
.
├── index.html
├── manifest.json
├── sw.js
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
├── .github/
│   └── workflows/
│       └── deploy.yml
├── .nojekyll
├── .gitignore
└── README.md
```
