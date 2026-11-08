# Resonance

Resonance is a native Mac player for Commodore 64 music. It plays all 60,000 tunes of the [High Voltage SID Collection](https://www.hvsc.c64.org/) (HVSC), fingerprints each one by how it sounds, and draws the SID chip as it plays.

It's free and open source, for Macs with Apple silicon running macOS 27 or later. Download it from [useresonance.app](https://erikluimes.github.io/resonance/) or the [releases page](https://github.com/ErikLuimes/resonance/releases).

## Start here

- [[Installing]]: download, first launch and updates
- [[Getting the Collection]]: HVSC, your own SID files, new releases
- [[Playing Music]]: the four sound engines, scrubbing, Surprise Me, the menu bar player

## Finding music

- [[Sounds Like and Fingerprints]]: tunes that sound alike, Sound Drift, sound filters
- [[Smart Playlists]]: a playlist from a sentence
- [[Searching the Library]]: composers, games, demos and tunes, typos and all
- [[Playlists and Favourites]]

## Watching and sharing

- [[Visualizers]]: Now Playing, the inspector and Under the Hood
- [[Sharing Tunes]]: short links with a preview card

## Beyond the window

- [[Terminal App and Command Line]]
- [[Integrations]]: Siri and Shortcuts, Spotlight, Quick Look, Raycast, the Dock, Claude and other assistants
- [[Keyboard Shortcuts]]

## Help

- [[Files and Privacy]]: where Resonance keeps things, and the App Sandbox
- [[FAQ]]

## For developers

- [[Building from Source]]
- [[Architecture]]

Resonance runs the engine of [Phosphor](https://github.com/sandlbn/Phosphor), Marcin Spoczynski's open-source Rust SID player, unchanged, with its own player around libsidplayfp's reSIDfp.
