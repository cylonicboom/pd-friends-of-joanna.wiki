# Tooling Reference

This page is the index for Friends of Joanna tooling. The tools live under
`pd-fojo/tools/` so a Fojo checkout carries its own build, modloader,
inspection, and container tooling.

## Activation

From a direct `pd-fojo` checkout:

```sh
source ./activate.sh
```

That puts `tools/bin` and `tools/pdtools/bin` on `PATH`, sets `PD` to the
current checkout, and sets `PDTOOLS` to `tools/pdtools`.

From the monorepo workspace:

```sh
source ./activate.sh
```

That puts `pd-fojo/tools/bin` and `pd-fojo/tools/pdtools/bin` on `PATH` and
sets `PD` to the local `pd-fojo` checkout.

For copied or symlinked tool installs, set the selected project explicitly:

```sh
source /path/to/fojo-tools/activate.sh
```

Or wire the environment manually:

```sh
export PD=/path/to/pd-fojo
export PDTOOLS=/path/to/pd-fojo/tools/pdtools
export PD_ROMFILE=/path/to/pd-fojo-basedir/data/pd.ntsc-final.z64
```

The `pdt` command also reads `.pdt.toml`, `.pdt.json`, and
`~/.config/pdt.toml`; real environment variables win over config-file values.

## Main Fojo CLI: pdt

`pdt` is the main dispatcher for Fojo build, modloader, ROM, texture, and
deployment workflows.

| Command | Purpose |
|---|---|
| `pdt build-port` | Build the PC port with CMake. |
| `pdt rom` | Inspect or extract data from a PD-format ROM. |
| `pdt rom tex-scan` | Texture scan alias reached through the ROM command. |
| `pdt tex-scan` | Scan a ROM or directory for textures. |
| `pdt tex2png` | Convert a Perfect Dark texture `.bin` to PNG. |
| `pdt png2tex` | Convert PNG to a Perfect Dark texture `.bin`. |
| `pdt text extract` | Extract text strings from a binary text file. |
| `pdt text build` | Pack text strings back into binary form. |
| `pdt build-mod-filetable` | Build a per-mod filetable fragment in Python. Being retired in favor of `mkfiletable`. |
| `pdt merge-filetables` | Merge multiple mod filetable manifests into release files. |
| `pdt gendat` | Convert filetable JSON to binary `filetable.dat`. |
| `pdt genjson` | Generate starter filetable JSON from ROM data. |
| `pdt snapshot-vanilla-names` | Refresh the cached vanilla filename map. |
| `pdt build-n64-remote` | Send an N64 build to a configured remote Linux host and fetch artifacts. |
| `pdt deploy-mod` | Deploy mod release artifacts to an install directory. |
| `pdt psake` | Run container-backed psake task lists. |
| `pdt bash` | Open a shell in the container-backed build environment. |

Some subcommands use hand-written parsing. If `pdt <command> --help` is not
useful, run the command with no arguments or check the workflow page that owns
the task.

## Modloader and Release Tools

| Tool | Current path | Purpose |
|---|---|---|
| `mkfiletable` | `pd-fojo/tools/mkfiletable/` | Canonical C writer for per-mod PDFT `filetable.dat` fragments. |
| `modsetcheck` | `pd-fojo/tools/modsetcheck/` | Validate a set of mod folders before packaging or release. |
| `merge-heads` | `pd-fojo/tools/bin/merge-heads` | Build `mpHeadsAndBodiesTable.dat` from vanilla and mod config data. |
| `mk-moddir` | `pd-fojo/tools/bin/mk-moddir` | Helper for creating or shaping mod directory layouts. |
| `pd-modfile` | `pd-fojo/tools/bin/pd-modfile` | Work with Fojo mod file metadata. |
| `mk-textureconfig` | `pd-fojo/tools/bin/mk-textureconfig` | Generate texture configuration data for mod assets. |
| `lowercase_bin_png.py` | `pd-fojo/tools/bin/lowercase_bin_png.py` | Normalize texture asset filename casing. |
| `missing-gexheads.py` | `pd-fojo/tools/bin/missing-gexheads.py` | Audit GoldenEye X character head coverage. |
| `dumpalltextures.py` | `pd-fojo/tools/bin/dumpalltextures.py` | Dump texture data for inspection or conversion workflows. |

See [Modloader Tool Usage](Modloader-Tool-Usage.md), [Modloader Workflow](Modloader-Workflow.md), and [Checking a Set of Mods](Modset-Check.md) for task-oriented examples.

## ROM, Model, and Binary Inspection

| Tool | Current path | Purpose |
|---|---|---|
| `rom-diff` | `pd-fojo/tools/bin/rom-diff` | Compare two ROMs by content hash. |
| `fdiff` | `pd-fojo/tools/bin/fdiff` | Function-level C diffing across PD trees or commits. |
| `pdheadedit` | `pd-fojo/tools/bin/pdheadedit` | Inspect, validate, or edit head/body/hand model files. |
| `pdheadtui` | `pd-fojo/tools/bin/pdheadtui` | Text UI for `pdheadedit` model workflows. |
| `pdsym` | `pd-fojo/tools/pdsym` | Inspect or symbolicate shipped Fojo/PD port binaries. |

## Port Build and Asset Tools

These are existing `pd-fojo/tools` programs used by the port build or asset
pipeline. Most users reach them through `make`, CMake, or `pdt build-port`
rather than calling them directly.

| Tool | Purpose |
|---|---|
| `extract` | Extract binary segments or generated assets used by the build. |
| `extract-segment` | Extract one segment from a ROM or build artifact. |
| `gzip` | Project-local compression helper used by the asset pipeline. |
| `mkchrbios` | Build character BIOS data. |
| `mkrawobject` | Build raw object data. |
| `mksimpleelf` | Build simple ELF artifacts used by the toolchain. |
| `mktextures` | Build texture artifacts. |
| `patchmips3` | Patch MIPS3 code/data artifacts. |
| `rareunzip` | Rare-format decompression helper. |
| `rarezip` | Rare-format compression helper. |
| `release.py` | Build release packages using `release.config.json`. |
| `err.english.cc` | Error-message source data used by tooling. |

Subdirectories in `pd-fojo/tools` also include `asm_processor/`, `assetmgr/`,
`buildscripts/`, `mkrom/`, and `recomp/`; these are build-system support rather
than modder-facing commands.

Packaging metadata lives beside the commands: `activate.sh` sets up copied or
symlinked tool roots, `README.md` documents copied and symlinked installs,
`CREDITS.md` records contributor and derived-work attribution, `LICENSE` carries
the migrated MIT license text, and `pyproject.toml` describes the Python package
install metadata.

## Container and GEPD Tools

| Tool | Current path | Purpose |
|---|---|---|
| `mk-gepd` | `pd-fojo/tools/bin/mk-gepd` | Build or assemble GEPD-related bundles. |
| `gepd-session` | `pd-fojo/tools/bin/gepd-session` | Launch or manage a GEPD session. |
| `pdt psake` | `pd-fojo/tools/bin/pdt` | Run psake task lists in the container environment. |
| `pdt bash` | `pd-fojo/tools/bin/pdt` | Enter the container shell. |

Container files live under `pd-fojo/tools/docker/`, with psake scripts under
`pd-fojo/tools/scripts/psake/`. They live beside the CLI entry points so a
copied tool folder can still build by container.

## Decomp Helper Tools: pdtools

These come from the `pdtools` lineage and mostly assume `PD`, `PDTOOLS`, and
sometimes `ROMID` are set.

| Tool | Purpose |
|---|---|
| `pd-addr` | Resolve a memory address to a symbol and offset. |
| `pd-addrshort` | Resolve an address to compact `symbol+offset` form. |
| `pd-cleanup` | Clean up pasted Ghidra-style decompiled code. |
| `pd-const` | Search constants by prefix. |
| `pd-convtext` | Convert hex text IDs to language macros. |
| `pd-diff` | Disassemble and diff a function against the extracted ROM. |
| `pd-diffcount` | Count differing instructions for a function. |
| `pd-diffreload` | Refresh the active `pd-watch`/Meld diff. |
| `pd-dis` | Disassemble and annotate a function. |
| `pd-float` | Convert integer hex float values to decimal floats. |
| `pd-funcat` | Find the function at a segment/address. |
| `pd-gfx` | Convert Ghidra-style GBI words to GBI macros. |
| `pd-mkunk` | Generate placeholder struct fields. |
| `pd-parsemap` | Parse a build map file. |
| `pd-rename` | Rename decomp symbols/helpers. |
| `pd-resolveconstant` | Resolve constants from numeric values. |
| `pd-savemap` | Save map-derived data for helper scripts. |
| `pd-sound` | Inspect or work with sound data. |
| `pd-stats` | Show project/decomp statistics. |
| `pd-struct` | Help build or inspect struct layouts. |
| `pd-text` | Inspect or convert text data. |
| `pd-todo` | List decomp TODO markers. |
| `pd-watch` | Watch and refresh a function diff while editing. |
| `pd-wtf` | Miscellaneous decomp helper diagnostics. |

## Developer and Audit Helpers

These are mainly for maintainers auditing branches or creating new local
workspaces.

| Tool | Purpose |
|---|---|
| `audit-catherine-pre.sh` | Audit Catherine's pre-integration work over a selected range. |
| `audit-catherine-post.sh` | Audit Catherine's post-integration work over a selected range. |
| `audit-raf.sh` | Audit Raf-related changes over a selected range. |
| `audit-raf-rollup.sh` | Roll up Raf audit output. |
| `new-cfg` | Create a local config scaffold. |
| `new-pdmap` | Create or refresh PD map helper data. |
| `new-pdtree` | Create a new PD worktree/workspace layout. |
| `pdt-build-n64-remote` | Compatibility entry point for remote N64 builds. Prefer `pdt build-n64-remote`. |
| `mk-pdheader` | Generate or update PD header data. |

## Credits

The migrated tool folder should ship a consolidated `CREDITS.md`. At minimum it
needs to credit Catherine Reprobate for Fojo integration and workflow tooling,
Ryan Dwyer for the Perfect Dark decomp and `pdtools`/ROM extraction lineage,
and Raphael "Raf" Pinochet for texture codec work used by the PNG/N64 texture
conversion paths.

Keep source-near attribution comments in place; this page is only the user-facing
map.