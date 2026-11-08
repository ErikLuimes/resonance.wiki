# Integrations

All of these reach the same player, so the window, the terminal and every shortcut stay in step.

## Siri and Shortcuts

Say "Surprise me in Resonance", "Play something like this in Resonance", "Drift from this tune in Resonance", "Favourite this tune in Resonance" or "Play Favourites in Resonance". The Shortcuts app has the same actions, for your own shortcuts and automations.

## Spotlight and Quick Look

Spotlight finds the collection's tunes by title and composer: click one to play it. In Finder, select a SID file and press Space to see its title, composer, release and subtunes.

## The Dock

Control-click the Dock icon for the tune and its controls, including Drift From This Tune. The icon shows how far a download or scan has got, and a notification says when it ends while Resonance is in the background.

## Raycast

The [Raycast extension](https://github.com/ErikLuimes/resonance/tree/main/apple/raycast) has Search Tunes, Sounds Like This, Describe Sound, Now Playing, Playlists, Recently Played, Play or Pause, Next and Previous Tune, Surprise Me and Favourite Tune. In a list, `⌘L` shows what sounds like a tune and `⌘D` shows how it sounds. It doesn't need the command line tool.

## Claude and other assistants

`resonance mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) server. An assistant can search, play, make playlists, open HVSC's own playlists and start a drift, so you can ask for "something like Commando but darker". It can add tunes to playlists and take them out, but it can't delete a playlist.

Install the [[command line tool|Terminal App and Command Line]] first, then for Claude Code:

```sh
claude mcp add resonance -- resonance mcp
```

## The command line

See [[Terminal App and Command Line]].
