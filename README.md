# atlas-147-londonclockt

**Cross clock** · Clock multiple rhythms from one transport.

![Atlas 147 Cross clock CLAP editor with Cycles, Offset, Length and Accent controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [morukutsu/LondonClockT](https://github.com/morukutsu/LondonClockT) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Polyrhythm MIDI clock/pattern generator plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-147-londonclockt/releases) page:

- **Linux (`x86_64`)**: `atlas-147-londonclockt-linux-x86_64.clap.tar.gz` — extract `atlas-147-londonclockt.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-147-londonclockt-macos-arm64.clap.tar.gz` — extract `atlas-147-londonclockt.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=147 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_147_londonclockt.so` to `atlas-147-londonclockt.clap`.
On macOS, package `target/release/libatlas_147_londonclockt.dylib` into `atlas-147-londonclockt.clap/Contents/MacOS/atlas-147-londonclockt`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
