# Architecture

```
Resonance.app            SwiftUI (Swift 6)                  apple/Resonance/
  └ PhosphorCore.framework  UniFFI-generated Swift bindings  apple/PhosphorCore/Generated/
      └ libphosphor_apple.a Rust: session + FFI              apple/core/
          └ engine modules  compiled from src/ via #[path]   src/
```

- **Phosphor's engine**, in `src/`, is compiled in place with `#[path]`, unchanged, so upstream improvements flow in without merge conflicts.
- **`apple/core`** (`phosphor-apple`) adds the session state machine (play, auto-advance, subtunes, the play queue, Surprise Me), a driver thread that owns playback and publishes an immutable snapshot after every step, the HVSC library, fingerprints and Sounds Like, Smart Playlists, sharing, and `PlayerCore`, the UniFFI object Swift talks to.
- **reSIDfp and SIDLite direct** are Resonance's own player around libsidplayfp (`apple/residfp-sys`), rendered from the audio output callback. Elapsed time is samples rendered, and the chips report their real registers, envelopes and waveforms to the visualizers.
- **The app** polls `snapshot()` at 20 Hz and a visualizer frame every display frame. Library calls are `async`, run off the main thread in Rust.
- **`apple/cli`** is the `resonance` command and terminal app, talking to the app over a Unix socket. **`apple/raycast`** is the Raycast extension on the same socket.
- **`apple/share-server`** is a small Rust service in Docker that answers `useresonance.app/t/<code>` links with a preview card.
- **`apple/site`** is the GitHub Pages website.

## Design notes

| Topic | Folder |
|---|---|
| Sounds Like | [`design/similarity`](https://github.com/ErikLuimes/resonance/tree/main/design/similarity) |
| Smart Playlists | [`design/smart-playlists`](https://github.com/ErikLuimes/resonance/tree/main/design/smart-playlists) |
| Scrubbing | [`design/scrubbing`](https://github.com/ErikLuimes/resonance/tree/main/design/scrubbing) |
| Song lengths outside HVSC | [`design/songlengths`](https://github.com/ErikLuimes/resonance/tree/main/design/songlengths) |
| Visualizers | [`design/visualizers`](https://github.com/ErikLuimes/resonance/tree/main/design/visualizers) |
| STIL parser | [`design/stil`](https://github.com/ErikLuimes/resonance/tree/main/design/stil) |
| App Sandbox | [`design/sandbox`](https://github.com/ErikLuimes/resonance/tree/main/design/sandbox) |
| Credits | [`design/credits`](https://github.com/ErikLuimes/resonance/tree/main/design/credits) |

## License

Resonance's own code, under `apple/`, is MIT. Phosphor's engine keeps its MIT license. Built apps include GPL emulators (reSID, SIDLite, libsidplayfp), so builds are distributed under the GPL v3. The audio embeddings are CC BY-NC 4.0, in their own download.
