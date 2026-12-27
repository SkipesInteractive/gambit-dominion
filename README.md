# ♞ Gambit Dominion

**A sharp, modern chess game: play offline against Stockfish, or challenge real players online in real time.**

Built by **Skipes Interactive**.

[▶ Play in your browser](https://gambitdominion.netlify.app) · [⬇ Download the Android APK](../../releases/latest) · [🐞 Report a bug](../../issues)

---

## About

Gambit Dominion is a mobile-first chess game with a clean, premium interface and zero distractions. Practice against a strong offline engine, or jump into live matches with friends and players around the world. Create a quick guest account in one tap and upgrade it later with Google or email, and your permanent Player ID never changes.

## Features

**Play vs Bot (works fully offline)**
- Powered by Stockfish, running locally on your device
- Five difficulty levels, from Beginner to Expert
- Choose your color and time control, and undo moves anytime

**Play vs Player (online)**
- **Open requests:** post a game request and anyone online can accept it
- **Private invites:** share a temporary invite link or your Player ID
- **Spectate** ongoing games
- Real-time move sync, game clocks, resign and draw offers
- Report and block players

**Accounts**
- Instant **guest** account on first launch, no sign-up needed
- Link **Google** or **Email + Password** to keep your progress across devices
- A **permanent sequential Player ID** (1001, 1002, ...) that stays the same when you link an account

**Experience**
- Smooth tap-to-move and drag-and-drop
- Clean SVG pieces, board themes and sound settings
- Installable PWA: works on Android, iOS, Windows, macOS and Linux

## Installation

### Option 1: Android (APK)

1. Open the [**Releases**](../../releases/latest) page and download `GambitDominion.apk` on your phone.
2. Open the downloaded file. If Android blocks it, tap **Settings** and allow **Install unknown apps** for your browser or file manager.
3. Tap **Install**, then open **Gambit Dominion**.

> The APK is signed but not distributed through Google Play yet. Android may show a warning for apps installed outside the Play Store. This is normal.

### Option 2: Play in the browser (no install)

Open **https://gambitdominion.netlify.app** in any modern browser.

### Option 3: Install as an app (PWA)

- **Chrome / Edge (desktop and Android):** open the website, then click **Install App** (or the install icon in the address bar).
- **iPhone / iPad (Safari):** tap **Share → Add to Home Screen**.

## Quick Start

1. Open the app and tap **Continue as Guest** (or sign in).
2. Pick **Bot** to practice offline, or **Online** to play real people.
3. To play a friend: send them your **Player ID** or create an **invite link**.

## Run it yourself (developers)

**Requirements:** Node.js 18+ and a Firebase project.

```bash
# 1. Install dependencies
npm install --legacy-peer-deps

# 2. Add your Firebase web config to src/firebase.js

# 3. Start the dev server
npm run dev        # http://localhost:3000

# 4. Production build
npm run build      # output in /dist
```

**Firebase setup**
1. Create a Firebase project and add a **Web app**.
2. Enable **Authentication** providers: **Anonymous**, **Google**, **Email/Password**.
3. Create a **Firestore** database (production mode), then publish the included `firestore.rules` and create the indexes from `firestore.indexes.json`.
4. Add your domain to **Authentication → Settings → Authorized domains**.
5. Create the document `counters/users` with a numeric field `next` set to `1001`.

## Tech Stack

React · Vite · Tailwind CSS · TypeScript · chess.js · Stockfish (WASM) · Firebase (Auth + Firestore) · PWA

## Roadmap

- Rankings and ratings
- In-game chat
- Friends list
- Tournaments

## Support

Found a bug or have an idea? Please [open an issue](../../issues).

## License

All rights reserved © Skipes Interactive.
