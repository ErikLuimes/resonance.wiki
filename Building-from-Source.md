# Building from Source

You'll need Xcode 27 and Rust:

```sh
brew install rustup && rustup default stable
```

## Build and run

```sh
git clone https://github.com/ErikLuimes/resonance.git
cd resonance
xcodebuild -project apple/Resonance.xcodeproj -scheme Resonance -derivedDataPath apple/build/DD build
open apple/build/DD/Build/Products/Debug/Resonance.app
```

Or open `apple/Resonance.xcodeproj` and run the **Resonance** scheme. The first build compiles the Rust engine and takes a few minutes; after that Xcode rebuilds it incrementally.

Debug builds are ad-hoc signed, so anyone can build them. Siri and Shortcuts need a team: `apple/Config/Signing-Debug.xcconfig` explains how to sign Debug builds with a git-ignored `Signing.local.xcconfig`.

## Tests

```sh
cd apple && cargo test -p phosphor-apple
```

```sh
xcodebuild test -project apple/Resonance.xcodeproj -scheme Resonance -destination 'platform=macOS,arch=arm64' -derivedDataPath apple/build/DD
```

## Without the UI

```sh
cd apple && cargo run -p phosphor-apple --example headless -- path/to/tune.sid
cd apple && cargo run -p phosphor-apple --example library -- search commando
```

The library example also takes `authors [category]`, `tunes <author folder>` and `surprise [category]`.

## The website

```sh
python3 -m http.server 8642 --directory apple/site
```

## More

[`apple/README.md`](https://github.com/ErikLuimes/resonance/blob/main/apple/README.md) covers releases, signing, updates, the share server and the fingerprint set in full. See also [[Architecture]].
