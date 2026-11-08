# FAQ

**Do I need Phosphor installed?**
No. Resonance is its own app, with Phosphor's engine built in, and it downloads HVSC itself.

**Do I need my own copy of HVSC?**
No. Click the download arrow next to Collection in the sidebar. Already have a copy? Choose it in Settings → HVSC. See [[Getting the Collection]].

**Can I play my own SID files?**
Yes. Drop SID files, folders or M3U playlists onto the window, or press ⌘O.

**Can it play through a USBSID-Pico or an Ultimate 64?**
No. Resonance plays through software emulation. For real hardware, use [Phosphor](https://github.com/sandlbn/Phosphor).

**Which Macs does it run on?**
Macs with Apple silicon, running macOS 27 or later.

**How long does fingerprinting take?**
Hardly any time: Resonance imports the published fingerprint set first, so Sounds Like works straight away. A background scan fills in the rest.

**Why does the sound stop for a moment when I scrub?**
A SID tune is a little C64 program, not a recording. Resonance runs it to the point you chose, silently, about sixty times faster than it plays. SIDLite and reSID can't scrub. See [Playing Music](Playing-Music#scrubbing).

**My favourites and playlists disappeared after updating to alpha.6.**
alpha.6 is the first sandboxed release and starts fresh. Your old files are still in `~/Library/Application Support/Resonance`. See [[Files and Privacy]].

**A tune in my playlist shows but won't play.**
Its folder isn't one you've given Resonance. Add the folder with ⌘O or choose it in Settings.

**Where do I report a bug?**
[Open an issue](https://github.com/ErikLuimes/resonance/issues). For security problems, see the [security policy](https://github.com/ErikLuimes/resonance/security/policy).
