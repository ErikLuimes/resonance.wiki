# Terminal App and Command Line

The `resonance` command is a remote control: the app plays everything, so the window, the terminal and every shortcut are the same player. If the app isn't running, it starts in the background.

Install it from **Settings → Integrations → Command Line Tool**.

## The terminal app

`resonance` on its own opens it. Press `?` for its keys.

- Playlists, the HVSC collection (Home, Musicians, Demos, Games), search, Sounds Like and Sound Drift.
- From 110 columns, a panel beside the list says how the tune under the cursor sounds and what it sounds like, with its [barcode](Sounds-Like-and-Fingerprints#the-barcode).
- **Describe** in the sidebar makes a [[Smart Playlist|Smart Playlists]] from a sentence.
- `u` slides up the tracker; `tab` steps to Registers, Sweeps and Pitch.
- `v` takes the music full screen: `s` the skull, `f` fire, `t` Tesla coils, `w` a pool, `o` the particle sphere. `c` colours flames and ripples by voice.
- `c` (or `resonance credits`) shows the credits.

It looks best in a terminal with millions of colours, such as iTerm2, Ghostty or Kitty. At 120 × 38 or more it shows the large header.

## Commands

```text
resonance play [files…]          resonance search commando [--play]
resonance pause | toggle | stop  resonance like [file] [--play]
resonance next | prev            resonance describe fast arpeggios from 1987
resonance surprise               resonance info file.sid
resonance fav [--off]            resonance show file.sid
resonance now                    resonance drift [file]
resonance guess [--practice]     resonance recent [--limit N]
resonance credits
```

```text
resonance playlist list | show NAME | play NAME
resonance playlist new NAME [files…] | rename NAME TO | delete NAME
resonance playlist add NAME [files…] | rm NAME [files…] | mv NAME FILE [--before FILE]
```

`resonance pick [--multi] [--playlist NAME] [search]` opens a small list to choose from and prints the paths:

```sh
resonance playlist add "Late Night" $(resonance pick --multi)
```

Piped, lists print tab-separated with the path first. Anything that answers takes `--json`. `playlist add`, `new` and `rm` read paths from a pipe:

```sh
resonance search hubbard | resonance playlist add Hubbard
```

## Vim and Emacs keys

Choose with `--keys`, or for good in your shell:

```sh
export RESONANCE_KEYS=vim    # or emacs, or normal
```

Without either, it goes by `$VISUAL`, then `$EDITOR`: Vim and Neovim mean Vim keys, Emacs means Emacs keys, and anything else gets Emacs keys, as macOS's own text fields have them.

| | Normal | Vim | Emacs |
|---|---|---|---|
| Move | `↑ ↓` `j k` | `j k` | `⌃N ⌃P` |
| Page up, down | `PgUp PgDn` | `⌃U ⌃D` `⌃B ⌃F` | `⌥V ⌃V` |
| Top, end | `Home End` | `gg G` | `⌥< ⌥>` |
| Sidebar, list | `← →` | `h l` | `⌃B ⌃F` |
| Search | `/` | `/` | `/` `⌃S` |
| Take out of a playlist | `x` | `x` `dd` | `x` `⌃D` |
| Sounds Like | `l` | `L` | `l` |
| Sound Drift | `d` | `D` | `d` |

`⌥` needs your terminal to send Option as Meta (Terminal: Settings → Profiles → Keyboard).

## zsh and Oh My Zsh

[`apple/cli/zsh/resonance.plugin.zsh`](https://github.com/ErikLuimes/resonance/blob/main/apple/cli/zsh/resonance.plugin.zsh) adds completions (playlist names too), short commands (`rn`, `rp`, `rs`, `rl`, `rf`, `rq`), `rdone make release` for a surprise when something slow ends, and `resonance_prompt_info` for your prompt.

## How it talks to the app

One JSON object per line over a Unix socket only you can reach:
`~/Library/Containers/app.useresonance.resonance/Data/control.sock`.
