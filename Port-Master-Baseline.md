# Port/Master Baseline

Friends of Joanna is based on two upstream Perfect Dark lines:

| Baseline | What It Provides |
|---|---|
| PC `port` branch | SDL/OpenGL PC runtime, platform input, `pd.ini`, save/config paths, PC build system, and executable behavior. |
| Decomp `master` branch | Original game logic, assets, setup files, AI lists, file formats, and N64 ROM build reference. |

Friends of Joanna documentation describes changes on top of those baselines. If a behavior is not called out as a Friends of Joanna enhancement, assume normal upstream PC-port or decomp behavior.

## Runtime Requirements

A standard player install needs:

- A supported Friends of Joanna build for the platform.
- A GPU with OpenGL 3.0 or OpenGL ES 3.0 support.
- A Perfect Dark ROM in `.z64` byte order.
- The release `data/` folder and bundled mod folder layout.

Optional data can include `pd.gbc` in the `data/` folder to emulate a Transfer Pak unlock source.

## Known Perfect Dark ROM Versions

| ROM ID | Description |
|---|---|
| `ntsc-beta` | NTSC 6.4 beta. |
| `ntsc-1.0` | NTSC 8.7 initial final release. |
| `ntsc-final` | NTSC 8.7 final. |
| `pal-beta` | PAL 28.7 beta. |
| `pal-final` | PAL 8.7 final. |
| `jpn-final` | JPN 8.9 final. |

Most Friends of Joanna release layouts expect `pd.ntsc-final.z64` unless the release says otherwise.

## Controls Baseline

The PC port keeps Perfect Dark controls and adds PC/controller binding through `pd.ini`. Friends of Joanna builds commonly include 1964GEPD-style and Xbox-style bindings.

N64 pad buttons `X` and `Y` refer to reserved button values used by 1964GEPD-style layouts. Mouse aiming controls player 1.

## Imported Reference Pages

These pages are imported or adapted from the port/master documentation and are useful when reading Friends of Joanna behavior:

- [AI-Lists.md](AI-Lists.md)
- [Characters.md](Characters.md)
- [Intro-Commands.md](Intro-Commands.md)
- [Piracy-Checks.md](Piracy-Checks.md)
- [Challenge-7-Bug.md](Challenge-7-Bug.md)

## Friends of Joanna Pages

Start with [Friends-of-Joanna-Enhancements.md](Friends-of-Joanna-Enhancements.md) for behavior added beyond this baseline.
