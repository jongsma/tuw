# TUW: Totally Useless Wavetables

TUW is a family of open-source wavetable tools. **TUWE** is the wavetable editor, and
**TUWS** is the synthesizer plugin built on the same engine. Both are written in Rust. Together they introduce
**TUW3**, an open file format for *3D wavetables*: tables with two independent morph axes
(Y and Z), played back with bilinear interpolation between four neighbouring frames.

A wavetable can play two roles in TUWS: it can drive an **oscillator**, and it can shape a
**filter**, with each frame acting as a spectral envelope, for effects like morphing vowel
formants.

> **Status:** early development (Phase 1). Nothing is usable yet. Ideas and contributions are welcome.

## Goals

- **TUWE**: an editor for creating and editing 3D wavetables
- **TUW3**: an open, documented file format ([`docs/SPEC.md`](docs/SPEC.md)) that any tool can implement
- **TUWS**: a free VST3/CLAP synthesizer plugin (macOS first, Windows later) built on the same engine
- Import/export of Serum-style WAV wavetables for compatibility with existing tools

## Why open source?

TUWE and TUWS are, and will remain, free of charge. The project's goal is to share knowledge
openly, develop the software collaboratively, and deliver a synthesizer whose inner workings
are fully transparent. Everyone is welcome to study, learn from, modify and improve the code.

## Roadmap

1. TUWE editor core and the TUW3 format spec
2. Algorithmic wavetable generation (FFT analysis of existing wavetable libraries)
3. Stabilise the `tuw-core` and `tuw3` APIs for use by TUWS
4. TUWS, the VST3/CLAP plugin
5. Cross-platform CI and releases

## Repository layout

| Path | Contents |
|---|---|
| `crates/tuw3` | Converts between TUW3 file bytes and validated wavetables; no file I/O, no DSP or GUI dependencies |
| `crates/tuw-core` | Wavetable engine shared by TUWE and TUWS |
| `crates/tuwe` | TUWE, the editor application |
| `crates/tuws` | TUWS, the synthesizer plugin (Phase 4, not created yet) |
| `docs/SPEC.md` | TUW3 file format specification |
| `docs/DECISIONS.md` | Decision log: what was decided and why |
| `docs/DESIGN-NOTES.md` | Design concepts, DSP notes and research |
| `docs/WORKFLOW.md` | Way of working: issues, feature docs, branches, PRs |
| `docs/features/` | One spec-and-plan doc per larger feature |

## Building

```sh
cargo build --workspace
cargo test --workspace
```

## Where to find it

- **GitHub** (main repository): `https://github.com/jongsma/tuw`. Issues, pull requests,
  discussions and releases all happen here.
- **Codeberg** (read-only mirror): `https://codeberg.org/jongsma/tuw`. Automatically kept
  in sync, for those who prefer not to use GitHub.

## Contributing

Please open issues and pull requests on **GitHub**, so everything stays in one place.
See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

TUWE and TUWS are licensed under the **GNU General Public License v3.0 or later**.
See [LICENSE](LICENSE).

You may use, study, change and share them. If you distribute a modified version, it must
also be released under the GPLv3 with its source code.

TUWS will be built with [nice-plug](https://codeberg.org/RustAudio/nice-plug), a community-led
fork of NIH-plug (D18 in [`docs/DECISIONS.md`](docs/DECISIONS.md)). The whole project uses GPLv3
so that it and everything derived from it stays open (D2).
