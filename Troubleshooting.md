# Troubleshooting

This page covers the most common QuestLog issues.

## Steam Import Takes a Long Time

This is usually normal for large libraries.

What to check:

- Watch the progress bar in Settings
- Wait for the import to finish before assuming it restarted
- Try another import later to benefit from cached metadata

## Broken Cover Images

QuestLog already uses fallback logic, but some games still need repair.

Try this:

1. Open `Settings`
2. Click `Repair Broken Metadata`

This only targets games with broken or missing metadata instead of reimporting everything.

## Missing Series or Developer Collections

Try this:

1. Open `Settings`
2. Click `Auto-Fill Collections`

This adds missing `Series:` and `Developer:` collections where QuestLog can infer them.

## Desktop App Does Not Remember Data

If this happens on an old build, make sure you are using the newer desktop version with the fixed local port behavior.

For current builds, your data should persist across relaunches.

## PowerShell Blocks a Script

Run the launcher with execution policy bypass:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Start-QuestLog.ps1
```

Or for the desktop app:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Start-QuestLog-Desktop.ps1
```

## Windows SmartScreen Warning

Unsigned local installers may trigger SmartScreen.

If you trust the build:

1. Click `More info`
2. Click `Run anyway`

## Steam Data Not Available for a Game

Some Steam games do not provide:

- achievements
- full schema data
- consistent metadata

That is a limitation of the upstream game data, not always a QuestLog bug.
