# Crown

Natural-language browser-tab switcher for macOS. Press ⌥T, type a few
words about the tab you want ("that hotel in lisbon", "the pricing
page", "email"), and Crown jumps to it in Chrome or Safari. It matches
by keyword instantly and by meaning, so the words don't need to be in
the tab's title.

Website: https://crown.withaifirst.com

## Download

- **[Crown.dmg](https://github.com/AIFirst-LLC/crown/releases/latest/download/Crown.dmg)** —
  download, double-click to mount, drag `Crown.app` onto the `Applications`
  folder.
- **[Crown.dmg.zip](https://github.com/AIFirst-LLC/crown/releases/latest/download/Crown.dmg.zip)** —
  the same disk image zipped, for web servers that strip the file's icon.

Both are signed with a Developer ID certificate and notarized by Apple.
The "Source code" archives GitHub attaches to every release are automatic
snapshots of this repository, which contains only this README.

## Requirements

- Apple silicon Mac (M1 or later). Intel Macs are not supported.
- macOS 14 Sonoma or newer.
- About 3 GB of disk for the on-device model, downloaded once on first
  launch. Keyword search works right away; matching by meaning switches
  on when the download finishes.

## How it works

1. Press `⌥T` anywhere.
2. Type a description of the tab you want.
3. Press `Return` on the highlighted result. Crown switches to that tab,
   crossing Spaces if needed.

Matching by meaning runs on your Mac with Google's Gemma 3n and a small
built-in tuning for picking tabs. Nothing you browse leaves the device:
beyond fetching a site's own icon for tabs Chrome hasn't cached, Crown's
only network requests are the one-time model download and a daily check
for a new version.

Crown needs Automation access to control your browser (macOS asks on
first use). For matching on page text, allow "JavaScript from Apple
Events" in the browser (Chrome: View → Developer; Safari: Settings →
Advanced → "Show features for web developers", then Settings →
Developer). Without it, tabs still match by title and address.

## Source

Source lives in a private repository. This repository hosts the
downloads.

## License

© 2026 AIFirst LLC. All rights reserved.
