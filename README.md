# atlas-065-chartchotic

**Note lanes** · Add ratchets and accents across MIDI lanes.

![Atlas 065 Note lanes CLAP editor with Lane, Span, Length and Accent controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [noahbaxter/chartchotic](https://github.com/noahbaxter/chartchotic) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Rhythm-game-style scrolling MIDI note visualizer

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-065-chartchotic/releases) page:

- **Linux (`x86_64`)**: `atlas-065-chartchotic-linux-x86_64.clap.tar.gz` — extract `atlas-065-chartchotic.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-065-chartchotic-macos-arm64.clap.tar.gz` — extract `atlas-065-chartchotic.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=65 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_065_chartchotic.so` to `atlas-065-chartchotic.clap`.
On macOS, package `target/release/libatlas_065_chartchotic.dylib` into `atlas-065-chartchotic.clap/Contents/MacOS/atlas-065-chartchotic`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
