# Getting Started

This page covers the fastest way to get QuestLog running.

## Requirements

- [Node.js](https://nodejs.org/)
- Windows PowerShell if you want to use the provided launcher scripts

## Run in the Browser

1. Open the project folder in a terminal.
2. Run:

```powershell
npm start
```

3. Open `http://localhost:3000` if it does not launch automatically.

### Optional Browser Launcher

You can also run:

```powershell
.\scripts\Start-QuestLog.ps1
```

That launcher mirrors startup output into the local `logs/` folder.

## Run as a Desktop App

1. Open the project folder in a terminal.
2. Run:

```powershell
npm install
npm run desktop-start
```

### Optional Desktop Launchers

- PowerShell launcher:

```powershell
.\scripts\Start-QuestLog-Desktop.ps1
```

- Windows launcher:

Double-click `scripts\Launch-QuestLog-Desktop.cmd`

## First-Time Setup

After QuestLog opens:

1. Open `Settings`
2. Add your RAWG API key if you want automatic metadata lookup
3. Add your Steam API key and Steam ID if you want Steam import
4. Save your settings

## Recommended First Actions

- Add one manual game to confirm your library is saving correctly
- Import a JSON backup if you already have one
- Try a Steam import if your Steam settings are configured

## Updating the App

If you pulled newer code:

```powershell
npm install
```

Then start the app again as usual.
