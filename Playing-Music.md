# Playing Music

## Sound engines

Settings → Playback lists four, with a line on what sets each apart. Changing the engine restarts the tune.

| Engine | What it is | Scrubbing |
|---|---|---|
| **reSIDfp** (default) | libsidplayfp's reference emulation, the most accurate available. Filter sweeps and digi samples sound closest to the real chip. | Yes |
| **SIDLite direct** | The compact SIDLite chip on the same libsidplayfp player. The lightest on the processor. | Yes |
| **SIDLite** | Phosphor's SIDLite player. | No |
| **reSID** | Phosphor's reSID player, through resid-rs. | No |

Resonance plays through software emulation only. For a USBSID-Pico or an Ultimate 64, use [Phosphor](https://github.com/sandlbn/Phosphor).

## Stereo

Resonance plays 2SID and 3SID tunes, mirrors 2SID tunes into stereo, and can widen mono tunes (Subtle, Medium or Wide). Widening doesn't apply to reSIDfp and SIDLite direct yet.

## Scrubbing

Drag or click the progress bar, in the player bar, Now Playing or the menu bar player. Control Center's position slider and its 15-second skips work too.

A SID tune is a small C64 program, not a recording, so there's nothing to jump to. Resonance runs the tune to that point silently at about sixty times its speed: about a second per minute of tune on reSIDfp, less on SIDLite direct. The bar shows where you're going in grey, and the sound comes back when it arrives.

## Subtunes

Many SID files hold several songs. ⌥⌘← and ⌥⌘→ step through them.

## Surprise Me

⇧⌘R starts a radio of random tunes from all of HVSC, never repeating anything you've heard since launch. Each pick plays its main subtune.

## Where the music comes from

Wherever you start playing, Resonance says so ("Playing from Rob Hubbard"), one click back to it. Tunes played from the library go into a temporary queue rather than My Playlist.

## Now Playing

⇧⌘F turns the window into a player: the tune, its composer, its fingerprint sphere and a [[visualizer|Visualizers]].

## The menu bar player

Click the icon in the menu bar, or press ⌃⌥⌘P in any app: the tune and its voices, the heart, the controls, what's next and Surprise Me. Close the main window and the music plays on.

## Media keys and Control Center

Your keyboard's media keys, Control Center's Now Playing, and every command in the Playback menu control the same player. See [[Keyboard Shortcuts]].
