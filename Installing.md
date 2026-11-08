# Installing

## What you need

- A Mac with Apple silicon
- macOS 27 or later

## Install

1. Download the `.dmg` from the [latest release](https://github.com/ErikLuimes/resonance/releases) or the [website](https://erikluimes.github.io/resonance/).
2. Open it and drag Resonance into Applications.
3. Open Resonance. Welcome walks you through the collection, Sounds Like and the visualizers.

From 0.1.0-alpha.6 on, Resonance is signed and notarized by Apple, so it opens like any other app. Run it from Applications, not from the disk image, or it can't update itself.

## Updates

Resonance keeps itself up to date with [Sparkle](https://sparkle-project.org).

- It checks once a day. **Check for Updates…** in the Resonance menu checks right away.
- Settings → Advanced → Updates turns the daily check off, or lets it download and install updates when you quit.
- Every update is checked against Resonance's signing key before it's installed. Nothing about your Mac is sent.

What's new in each version is shown in the update dialog, and in [`apple/release-notes`](https://github.com/ErikLuimes/resonance/tree/main/apple/release-notes).

## Coming from alpha.5 or earlier

alpha.6 is the first release in the App Sandbox, and it starts fresh: Welcome opens again, and your earlier favourites, playlists and settings aren't seen. They're still in `~/Library/Application Support/Resonance`. To keep the HVSC copy you already have, choose its folder there when Welcome asks, instead of downloading it again. See [[Files and Privacy]].

## Next

[[Getting the Collection]]
