# Sounds Like and Fingerprints

In the background, Resonance plays every tune in HVSC silently and learns how it sounds: its waveforms, arpeggios and filter sweeps, its drums and bass, and how each instrument is shaped. That's its fingerprint. Sounds Like also compares how tunes actually sound, using audio embeddings made in advance and downloaded once.

## Sounds Like

Play a tune and Sounds Like shows the tunes across HVSC that sound most like it, a click away. The percentages rank the matches; they're relative, not an absolute score.

## Find Similar

Sorts any list by likeness to one tune.

## Sound Drift

**Drift From This Tune** starts an endless radio from the tune playing: each tune sounds like the one before, so the music wanders away from where it began. It's in the app, the Dock menu, Siri and Shortcuts, the terminal app (`d`) and `resonance drift`.

## Sound filters

Narrow a list to tunes with arpeggios, filter sweeps, noise drums, ring modulation, sync leads or digi samples.

## Composers who sound alike

Every composer's card names the composers who sound most like them.

## The barcode

In lists, the terminal app and Raycast, each tune's fingerprint is drawn as nine bars, always in the same order, so tunes that sound alike look alike down a list:

| Bar | Meaning |
|---|---|
| Nt | notes |
| Ar | arpeggios |
| Vb | vibrato |
| Fl | filter |
| Rm | ring modulation |
| Sy | hard sync |
| Dg | digi samples |
| Nz | noise |
| Pw | pulse width |

A row of dots means the tune has no fingerprint yet.

## Where fingerprints come from

The first time, Resonance downloads the published set (about 42 MB) and merges it in; it's keyed by each tune's MD5, so one set serves every HVSC release. A low-priority scan fills in the rest. The embeddings are a separate download, `embeddings-e1.zip`, released under CC BY-NC 4.0.

The method and its benchmark are in [`design/similarity`](https://github.com/ErikLuimes/resonance/tree/main/design/similarity).
