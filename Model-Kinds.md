# Model kinds

The template you start from decides the kind of model you get. Each kind
goes into a mod a little differently.

| Kind | Name starts | How a mod uses it | `pdhead install` |
|---|---|---|---|
| Head | `Chead…` | A new `HeadsAndBodies` entry in `modconfig.txt` | `--kind head` (the default) |
| Body | `C…` | A new `HeadsAndBodies` entry. Bodies have a 15-joint skeleton | `--kind body` |
| Hand | `G…` | Each body names its hand file. Bare fists are the hand file too | `--kind hand`; add `--replaces <GameFileZ>` to change the game's hands with no modconfig change |
| Gun | `G…` | Takes over one of the game's gun files. Each gun has its own skeleton | `--kind gun --replaces <GameFileZ>` (required) |
| Prop | `P…` | Not enabled yet | |

`<GameFileZ>` is the name of the game file yours takes over, for example
`Gk7avengerZ`. Names are case sensitive and end in `Z`.
`pdhead install` checks it against the game's file list.

## Names

A model's file name must start with `C`, `G` or `P`. The game looks for PNG
textures under `ext_tex/` only for names starting with those letters.

## What install prints for each kind

- **Head**: a `HeadsAndBodies` block with `name`, `filenum`, `scale`,
  `ismale`, `type 1` and `yoffset`.
- **Body**: a `HeadsAndBodies` block with `handfilenum`, `type 0`, `height`,
  `scale` and `animscale`. Copy `height`, `scale` and `animscale` from the
  body you started from.
- **Hand** without `--replaces`: the `handfilenum` line to put in the body
  block that should use these hands.
- **Gun**, or anything with `--replaces`: nothing to paste. The game picks
  your file up in place of its own.

## Opening one outside the add-on

`tools/pdhead export` writes a head or a simple prop out as glTF with PNGs,
for Blender's own **File > Import > glTF 2.0**. Bodies, hands, guns and
jointed props sit on a skeleton; use the add-on for those.

Only heads have been through the whole round trip so far. The other kinds
follow the same steps but haven't been tried.
