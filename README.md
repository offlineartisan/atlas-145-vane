# atlas-145-vane

**Breath ribbon** · Control a reed instrument with breath and slide.

![Atlas 145 Breath ribbon Deco Cabinet CLAP editor with Column, Reed, Noise and Breath controls](docs/screenshot.png)

[More in Voices and winds](https://github.com/offlineartisan/gedk-atlas#voices-and-winds) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Enkerli/Vane](https://github.com/Enkerli/Vane) (Unlicense) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Deco Cabinet UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Rare public-domain MPE/MTS-ESP synth built specifically for wind/gestural controllers (EWI, Sylphyo)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-145-vane/releases) page:

- **Linux (`x86_64`)**: `atlas-145-vane-linux-x86_64.clap.tar.gz` — extract `atlas-145-vane.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-145-vane-macos-arm64.clap.tar.gz` — extract `atlas-145-vane.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Deco Cabinet** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
