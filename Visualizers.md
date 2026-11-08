# Visualizers

Every visualizer is driven by the SID's own registers, frame by frame, not by the audio.

## Now Playing

Press ⇧⌘F. Four views:

- **Halo**: a glowing ring per voice that swells with its envelope and wobbles with its waveform's harmonics.
- **Particles**: 24,000 points on a turning sphere, a third per voice, rippling with its envelope and sending a wave across on every new note.
- **Radial**: a ring of spectrum bars per voice, lows meeting at the top and highs at the bottom, the rings turning opposite ways.
- **Sound Map**: every note becomes a point in 3D, placed by its timbre, so the tune draws its own map as it plays.

Colour the voices in every visualizer with a preset (Resonance, C64, Noir, Ember, Abyss, Phosphor, Greyscale) or your own three colours and background.

## The inspector

Shows each voice's level, note and waveform: as a scope, as level bars with peak hold, or as its envelope.

## Under the Hood

⌥⌘U slides up the tracker, registers and sweeps, every chip at once for multi-SID tunes.

- **Tracker**: what the player writes to the chip, rebuilt by running the tune once: notes, instruments, arpeggios, slides, vibrato and the filter. Some tunes have no steady beat, and it says so.
- **Registers**: bytes light up as the player writes them.
- **Sweeps**: pulse width, the filter and gates over the last few seconds.
- **Pitch**: where each voice has been.

The terminal app has its own full-screen visuals too: a skull, fire, Tesla coils, a pool and the particle sphere. See [[Terminal App and Command Line]].
