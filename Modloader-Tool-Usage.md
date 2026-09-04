# Modloader Tool Usage

These tools are for Friends of Joanna mod authors and release maintainers. Players using a prepared release should not need them.

The tools build on the upstream `port`/`master` workflow by producing runtime artifacts for the PC-port modloader.

## Activate The Workspace

From the workspace root:

```sh
source ./activate.sh
```

Confirm the tools are active:

```sh
which pdt
```

It should point into `docker-caroll/bin`.

## Tool Map

| Tool | Purpose |
|---|---|
| `pdt build-mod-filetable` | Build one mod's `filetable.dat` fragment. |
| `pdt merge-filetables` | Merge several mod manifests into a release table. |
| `pdt gendat` | Convert filetable JSON directly to binary `.dat`. |
| `pdt genjson` | Generate starter filetable JSON from a ROM. |
| `pdt snapshot-vanilla-names` | Refresh the cached vanilla filename map. |
| `merge-heads` | Build `mpHeadsAndBodiesTable.dat`. |
| `pdt png2tex` | Convert PNG to Perfect Dark texture `.bin`. |
| `pdt tex2png` | Convert texture `.bin` to PNG. |
| `pdt rom` | Inspect a PD-format ROM. |
| `rom-diff` | Compare two ROMs by content hash. |
| `pdheadedit` | Inspect or edit head/body/hand models. |
| `pdheadtui` | Text UI for model workflows. |

## Build One Mod Fragment

This is the normal v4 modloader build path for a standalone mod folder. It produces the per-mod PDFT fragment that the runtime loads from `<moddir>/filetable.dat`.

```sh
cd pd-fojo-basedir/data/mods
pdt build-mod-filetable mod_fojo \
    --workspace . \
    --output ./mod_fojo \
    --rom-search-dir ../..
```

Run this after changing `<mod>_filetable.json`, adding/removing registered files, changing companion ROM sources, or adding model texture IDs.

Use `--output ./mod_fojo` so the runtime loads `mod_fojo/filetable.dat`. Without `--output`, it is easy to write to a nested directory that the game will not read.

## Merge Mods For A Release

Use this when producing a combined/global release table. It complements the per-mod fragment workflow; it is not the only way v4 mods are represented at runtime.

```sh
cd pd-fojo-basedir/data/mods
pdt merge-filetables . \
    --mods-root . \
    --mod-order mod_fojo,mod_gex_characters,mod_aio_characters \
    --output ..
```

This writes merged `filetable.json` and `filetable.dat` files. Keep `--mod-order` stable so IDs and release behavior stay predictable.

## Rebuild Heads and Bodies

Run `merge-heads` after changing `HeadsAndBodies`, `MpHeads`, or `MpBodies`. This produces `mpHeadsAndBodiesTable.dat`, which is separate from `filetable.dat`.

## Convert Textures

PNG to game texture:

```sh
pdt png2tex art/T_example.png files/textures/T_example.bin --format RGBA16
```

Game texture to PNG:

```sh
pdt tex2png files/textures/T_example.bin art/T_example.png
```

For model textures, use runtime GDL texture IDs in the filetable manifest and keep the generated texmap file under version control.

## Inspect ROMs

List ROM files:

```sh
pdt rom pd-fojo-basedir/data/pd.ntsc-final.z64 files --simple
```

Compare a modded ROM against vanilla:

```sh
rom-diff modded.z64 vanilla.z64
```

## Debug Runtime Loading

Launch with filetable tracing:

```sh
PD_DEBUG_FILETABLE=1 ./pd.arm64 --log --basedir data --savedir data --rom-file data/pd.ntsc-final.z64
```

Then inspect `pd.log` for `PDFT` lines. Use the ImGui Assets and Textures windows for an in-game view of loaded mod folders, file slots, texture maps, and resolved sources.

## Help Caveat

Some `pdt` commands have hand-written argument parsing. If `pdt <command> --help` is not useful, run the command with no arguments or use the examples above.
