# Modloader Tool Usage

These tools are for Friends of Joanna mod authors and release maintainers. Players using a prepared release should not need them.

The tools build on the upstream `port`/`master` workflow by producing runtime artifacts for the PC-port modloader.

For the full tool inventory, including build, ROM, container, binary-inspection,
and decomp helper commands, see [Tooling Reference](Tooling-Reference.md).

## Activate The Workspace

From the workspace root:

```sh
source ./activate.sh
```

Confirm the tools are active:

```sh
which pdt
```

It should point into `pd-fojo/tools/bin`.

## Tool Map

These live in two places. `mkfiletable` and `modsetcheck` are C, built with
plain `make` from `pd-fojo/tools/<name>/`; the migrated Python and shell tools
are in `pd-fojo/tools/bin`.

| Tool | Purpose |
|---|---|
| `mkfiletable` | Build one mod's `filetable.dat` fragment. **The canonical writer.** |
| `modsetcheck` | Check a whole set of mods before shipping — see [Checking a Set of Mods](Modset-Check.md). |
| `pdt build-mod-filetable` | The same build in Python. Being retired; see below. |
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
cd pd-fojo/tools/mkfiletable && make
./mkfiletable mod_fojo \
    --workspace <path>/data/mods/mod_fojo \
    --output   <path>/data/mods/mod_fojo \
    --vanilla  pd-fojo/tools/share/pd-<romid>/files.json \
    --rom-dir  <path>/data
```

Run this after changing `<mod>_filetable.json`, adding or removing registered files, changing companion ROM sources, or adding model texture IDs.

`--vanilla` is required as soon as any entry uses `replaces:`, and `--rom-dir` as soon as any entry sources bytes from a companion ROM. `mkfiletable` stops with a message naming the entry rather than quietly dropping it.

The Python equivalent still exists and does the same job:

```sh
pdt build-mod-filetable mod_fojo --workspace . --output ./mod_fojo --rom-search-dir ../..
```

Two things to know about it. `pdt build-mod-filetable --mod-dir <dir>` **silently
overrides `--output`** and writes into the live mod folder, so a run you meant to
send somewhere else will overwrite the fragment you were about to compare against
— use `--workspace` as above, or the C writer. And it will happily write fragments
`mkfiletable` refuses: ROM source ids past the engine's 15-character buffer, and
texture maps with holes or duplicate slots.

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
