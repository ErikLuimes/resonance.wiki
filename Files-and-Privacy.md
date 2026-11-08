# Files and Privacy

## Where Resonance keeps things

Resonance runs in the App Sandbox, so everything it writes is in its container:

```
~/Library/Containers/app.useresonance.resonance/Data/Library/Application Support/Resonance/
```

That holds My Playlist (`session.m3u`), your playlists (`Playlists/`, plain M3U files), favourites, play history, the fingerprints, the search index cache and a debug log. The HVSC folder is `Resonance/HVSC` in there unless you choose another. Settings are in Resonance's own preferences.

## The App Sandbox

Inside the sandbox, Resonance opens only its own container and what you hand it: a folder chosen in Settings or Welcome, files from ⌘O, Finder's Open With, or a drop. It remembers those, so they still work after a restart.

One thing that can't work: a playlist file that lists tunes from folders you never chose. They show, but don't play, until you add their folder.

## Upgrading from alpha.5 or earlier

Builds before 0.1.0-alpha.6 weren't sandboxed and kept everything in `~/Library/Application Support/Resonance`. The sandboxed app can't see that folder and doesn't move it. Reuse its HVSC copy by choosing it as the HVSC folder in Settings; anything else in it can go to the Trash.

## What goes over the network

- HVSC downloads, from an HVSC mirror
- The fingerprint set and audio embeddings, once, from this repository's releases
- The curated playlists, from this repository
- The daily update check
- A shared tune's card, when you share or open a link

Smart Playlist sentences are read on your Mac. Update checks send nothing about your Mac.
