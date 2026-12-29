# atlas-145-vane

**Breath ribbon** · Control a reed instrument with breath and slide.

![Atlas 145 Breath ribbon CLAP editor with Column, Reed, Noise and Breath controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Enkerli/Vane](https://github.com/Enkerli/Vane) (Unlicense) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Rare public-domain MPE/MTS-ESP synth built specifically for wind/gestural controllers (EWI, Sylphyo)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-145-vane/releases) page:

- **Linux (`x86_64`)**: `atlas-145-vane-linux-x86_64.clap.tar.gz` — extract `atlas-145-vane.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-145-vane-macos-arm64.clap.tar.gz` — extract `atlas-145-vane.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=145 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_145_vane.so` to `atlas-145-vane.clap`.
On macOS, package `target/release/libatlas_145_vane.dylib` into `atlas-145-vane.clap/Contents/MacOS/atlas-145-vane`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
