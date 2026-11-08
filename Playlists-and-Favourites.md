# Playlists and Favourites

## Favourites

Heart a tune into Favourites: the heart in Now Playing or the menu bar player, Siri ("Favourite this tune in Resonance") or `resonance fav`.

## Playlists

- Make as many as you like and reorder them by hand.
- **Add to…** finds a playlist as you type, or makes a new one.
- Drag a tune, or a whole selection, onto a sidebar playlist.
- Playlists are plain M3U files that other players open too.

## My Playlist

Files and folders you drop on the window or add with ⌘O go into My Playlist (`session.m3u`).

## Curated playlists

HVSC's Top 100, the Grand Tour and the other curated playlists are on Home. They come from the [`playlists/`](https://github.com/ErikLuimes/resonance/tree/main/playlists) folder of this repository and update at launch.

## From the terminal

```sh
resonance playlist list | show NAME | play NAME
resonance playlist new NAME [files…] | rename NAME TO | delete NAME
resonance playlist add NAME [files…] | rm NAME [files…] | mv NAME FILE [--before FILE]
resonance search hubbard | resonance playlist add Hubbard
```

See [[Terminal App and Command Line]].
