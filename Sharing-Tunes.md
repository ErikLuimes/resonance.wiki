# Sharing Tunes

**Share…** in Now Playing, the inspector and the menu bar player, and **Share** in a tune's right-click menu, make a short link to any tune in HVSC:

```
https://useresonance.app/t/bQGey6gxqfhT?s=2&v=85
```

Send it with Copy Link, Messages, Mail or any other app.

## What your friend sees

- In Messages, Slack, Discord and the like, the link shows the tune's card: title, composer, year, length and its sound fingerprint.
- **Open in Resonance** opens the tune in Resonance at the same subtune. If their collection is older and doesn't have it, Resonance offers the HVSC update; with no collection yet, the download.
- Without Resonance, they get a page with the tune's card, its fingerprint turning, and a download link.

## What's in the link

The code is the first 72 bits of the tune's MD5, the same key HVSC's Songlengths uses, so the link names the same tune in every HVSC release. `s` is the subtune (left out for the tune's start song) and `v` is the sender's HVSC release. Nothing else about you is in it.
