# Desktop App Guide

QuestLog also runs as a desktop app using Electron.

## Why Use the Desktop App

- Standalone app window instead of a browser tab
- Local app storage that persists across relaunches
- Same QuestLog interface and behavior as the browser version

## Run the Desktop App from Source

```powershell
npm install
npm run desktop-start
```

## Launcher Options

- `.\scripts\Start-QuestLog-Desktop.ps1`
- `scripts\Launch-QuestLog-Desktop.cmd`

## Windows Installer

Packaged Windows installers are distributed through GitHub Releases.

If you install QuestLog through the packaged installer:

- use the Start Menu shortcut
- or use the desktop shortcut created by the installer

## Installer Build Notes

QuestLog uses:

- Electron
- Electron Builder
- NSIS for the Windows installer target

## Data Persistence

The desktop app uses a fixed local port so Electron keeps the same local origin between launches. That allows your saved data to persist correctly across restarts.

## When to Use Browser vs Desktop

Use the browser app if you want:

- the simplest local setup
- quick testing while editing the project

Use the desktop app if you want:

- a standalone installed app
- a more product-like experience
- a packaged Windows launcher
