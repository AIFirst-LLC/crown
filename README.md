# Crown

Natural-language browser-tab activator for macOS. Press a global hotkey,
type a fuzzy description of a tab ("article about the stock market on
cnn"), and Crown finds the matching tab and brings it to the foreground.

## Download

- **[Crown.dmg](https://github.com/AIFirst-LLC/crown/releases/latest/download/Crown.dmg)** —
  download, double-click to mount, drag `Crown.app` onto the `Applications`
  folder.
- **[Crown.dmg.zip](https://github.com/AIFirst-LLC/crown/releases/latest/download/Crown.dmg.zip)** —
  same DMG wrapped in a zip that preserves the custom Finder icon through
  HTTP transport. Use this if you care about the icon on the downloaded
  file; Safari auto-extracts it on download.

Requires macOS 14 or later. Signed with a Developer ID certificate and
notarized by Apple, so no Gatekeeper prompts.

## What it does

1. Press `⌥T` anywhere on macOS.
2. A small palette appears in the center of the screen.
3. Type a description of the tab you want — anything from a literal phrase
   from the title to a vague description of what's on the page.
4. Press `Return` on the highlighted result. Crown switches to that tab,
   crossing Spaces if needed.

Works with Chrome, Brave, Edge, Arc, and Safari. Falls back gracefully on
title + URL matching when content extraction isn't available.

## Source

Source lives in a private repo. This repo is the public download host.

## License

© 2026 AIFirst LLC. All rights reserved.
