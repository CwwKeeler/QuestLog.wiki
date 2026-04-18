
# QuestLog Wiki

Welcome to the QuestLog wiki.

QuestLog is a beginner-friendly game tracker for managing your backlog, favorites, custom collections, notes, and Steam imports in one place. It runs both as a browser app and as a desktop app built with Electron.

## What QuestLog Does

- Track games by status: `Backlog`, `Playing`, `Finished`, `Paused`, or `Dropped`
- Add ratings, notes, favorites, custom tags, and collections
- Import your Steam library with playtime and achievement support
- Pull game metadata and artwork from RAWG
- Repair broken metadata without reimporting everything
- Export and import JSON backups
- Run in the browser or as a packaged desktop app

## Quick Links

- [Getting Started](Getting-Started)
- [Steam Import Guide](Steam-Import-Guide)
- [Desktop App Guide](Desktop-App-Guide)
- [Troubleshooting](Troubleshooting)

## Browser App Quick Start

1. Install [Node.js](https://nodejs.org/).
2. Open the QuestLog folder in a terminal.
3. Run `npm start`.
4. Open `http://localhost:3000` if it does not open automatically.
5. Add your RAWG key or Steam settings from the in-app Settings modal.

## Desktop App Quick Start

1. Install [Node.js](https://nodejs.org/).
2. Open the QuestLog folder in a terminal.
3. Run `npm install`.
4. Run `npm run desktop-start`.
5. Or install the packaged Windows build from the GitHub Releases page.

## Data Storage

QuestLog stores your library, preferences, and API settings locally on your machine.

- Browser version: uses browser `localStorage`
- Desktop version: uses the Electron app's local storage

QuestLog is designed as a personal/local-first app, not a cloud account service.

## APIs Used

- RAWG: metadata, genres, artwork, and related game details
- Steam Web API: owned games and achievements
- Steam Store metadata fallback: cover art and extra metadata when RAWG is missing or incomplete

## Notes

- Steam import requires the local QuestLog server because Steam requests are proxied through `server.js`
- Desktop builds and installers are distributed through GitHub Releases
- Installers should be attached as release assets, not committed into the repository
