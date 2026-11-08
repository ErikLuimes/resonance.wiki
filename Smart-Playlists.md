# Smart Playlists

Say what you'd like to hear, in your own words, and Resonance builds a playlist from all of HVSC by how each tune actually sounds. The sentence is read on your Mac.

## Try

- "Intense dual SID from the 2020s"
- "Chill Hermit"
- "Like Second Reality but calmer"
- "Calm music until midnight"
- "fast arpeggios from 1987"

Resonance says what it understood, and what it can't tell. For example, "with speech" finds tunes with plenty of samples, since drums are samples too.

## Ready-made recipes

Besides Describe, there are cards for **New to Me**, **Never Heard**, **Similar to a Tune** and **Slow to Intense**.

## How "similar" works

Similarity is a rank, not a score: Very Close, Close and Loose are the closest 50, 200 and 1,000 tunes, and the count is always on screen. Other versions of a tune are found by title ("Second Reality" finds "2nd Reality"), since covers rarely sound alike.

## Elsewhere

- The terminal app's Describe row reads sentences just as the app does.
- `resonance describe fast arpeggios from 1987` on the command line.
- **Describe Sound** in Raycast.

The reasoning and checks are in [`design/smart-playlists`](https://github.com/ErikLuimes/resonance/tree/main/design/smart-playlists).
