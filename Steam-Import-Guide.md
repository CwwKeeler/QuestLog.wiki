# Steam Import Guide

QuestLog can import your Steam library and enrich entries with playtime, achievements, and metadata.

## What Steam Import Pulls In

- Owned games from your Steam library
- Playtime values
- Achievement summaries when available
- Steam Store fallback metadata when RAWG is missing or incomplete

## What QuestLog Skips

QuestLog intentionally skips items like:

- demos
- playtests
- software
- tool or utility-style entries

This keeps your library focused on actual games.

## Steam Import Setup

1. Open `Settings`
2. Enter your Steam API key
3. Enter your Steam ID
4. Save settings
5. Start the import

## Import Progress

QuestLog shows:

- a live progress bar
- current import status text
- completed game count

This helps you tell the difference between a long-running import and a stuck one.

## Incremental Improvements

QuestLog includes several quality-of-life tools for Steam data:

- Faster repeat imports through caching
- `Repair Broken Metadata` for games with broken or missing art
- `Auto-Fill Collections` for missing developer or series collections

These tools avoid reimporting your whole library when you only need to patch problem entries.

## Common Steam Import Notes

- Some games do not expose achievement data through Steam
- Some games may have limited or inconsistent metadata
- Cover art may come from RAWG first, then Steam Store fallback if needed

## Best Practice

If you see missing or broken art after import:

1. Finish the Steam import
2. Open `Settings`
3. Run `Repair Broken Metadata`

If collections are missing:

1. Open `Settings`
2. Run `Auto-Fill Collections`
