# Modloader Workflow

Friends of Joanna adds a folder-based v4 modloader on top of the upstream PC `port` branch. The original game data and most engine behavior remain the `port`/`master` baseline; launch-time mod folders overlay additional or replacement content at runtime.

## Player Workflow

Players normally use a prepared release. A player should only need to:

1. Put the required Perfect Dark `.z64` ROM in the release `data/` folder.
2. Keep the shipped `data/mods` folder intact.
3. Run the launcher, script, or platform binary.
4. Check `pd.log` if a mod does not appear to load.

In the standard Friends of Joanna basedir, the port uses its default/hardcoded mod directory list when no `--moddir` is passed. That default points at `data/mods/mod_fojo`. Custom `--moddir` arguments replace or define the launch-time mod list and are mainly for launchers, advanced users, testers, and mod authors.

There is no in-game pool of mod directories. A run has the mod directories it was launched with.

## Mod Author Workflow

A mod folder can contain:

| Path | Purpose |
|---|---|
| `modconfig.txt` | Runtime declarations for the mod. |
| `filetable.dat` | Built runtime filetable fragment loaded by the port. |
| `files/` | Loose setup, model, pads, hand, and other game files. |
| `textures/` | Encoded texture `.bin` files. |
| `ext_tex/` | PNG texture override content. |
| `<mod>_filetable.json` | Source manifest used to build `filetable.dat`. |
| `<mod>_texmap.json` | Persistent texture ID map for model textures. |

Source files are for authors. Built files are for players.

## Current Status

The modloader is still a work in progress. The design goal is for most provider-style mods — things like new stages, heads, bodies, or other additive content — to be mostly stackable so a player can combine several compatible mods without a custom integration package.

The intended long-term model is to support both PC-port mods and N64 mods under a shared compatibility layer: a mod should be describable with a compatibility manifest, and the runtime should be able to treat the same mod as either a port-side or ROM-side content package without requiring a bespoke fork for every small content addition.

That said, some packs are not just additive. Integration mods or fork-specific packs may need special behavior, custom ordering, or hardcoded mod-list rules. In those cases, it is acceptable to treat the pack as a deliberate integration and lock the mod list to match that specific setup.

This is a practical compatibility rule: if a mod is purely additive and does not need cross-mod special cases, it should try to be stackable. If it needs custom behavior, it should be treated as a bespoke integration bundle rather than pretending to be a general-purpose provider mod.

A related design goal is to make engine-level modding support available through the Perfect Dark KAI Lua framework so that mod authors do not need to fork the whole game just to add behavior that belongs in the engine layer. The intent is to reduce the environmental pressure that causes so many mods to become forks in the first place.

## What Actually Collides

"Mods have to stay out of each other's way" is true of less than it sounds like,
and being precise about it is the difference between a rule authors can follow
and a warning they ignore. There are three kinds of collision and they have
three different owners.

**Addresses do not collide, by design.** A mod's model bytes carry texture ids
that are local to that mod, and the loader remaps them per mod when the model
loads. File ids carry their owner in their high bits. So two mods can pick the
same numbers, neither needs to know the other exists at build time, and nothing
has to be coordinated. This is what the folder-based loader bought, and it is the
thing most often assumed to be a problem when it is not.

**Names do collide, and nothing tells you.** Head and body names, stage claims
and ROM source ids are matched by string, and none of those tables carries an
owner column. A repeat is a **silent replace** — the later mount wins, and there
is no warning and no log line. Source ids are worse than they look: they are
compared on their first 15 characters only, so two ids that differ after that are
one id, and the second mod's entries then read from the first mod's ROM. This is
the only place where authors genuinely do have to coordinate, and it stays true
until the engine carries owners on those tables.

**The texture budget collides and no coordination can fix it.** Texture slots
come from one shared pool of 496. An author cannot know at build time whether
their pack fits, because it depends on what else is loaded. Only the engine can
change that.

Which is why the person assembling a distribution carries the last two: they are
the only one who sees the combination. [Checking a Set of Mods](Modset-Check)
is the tool for it.

## Responsibility Split

Players are responsible for supplying their ROM, installing complete mod folders, and reporting logs when something fails.

Mod authors are responsible for registering every runtime file, rebuilding artifacts after source changes, keeping texture maps stable, and documenting required companion ROMs or extra data files.

Release maintainers are responsible for choosing mod order, testing the packaged `data/mods` layout as a player would receive it, and shipping working launch arguments.

## How Loading Works

At startup, the port scans the launch-time mod directory list for `modconfig.txt`. A lightweight pass reads `modname` and `modversion`; the full parse applies runtime declarations.

Each launch-time mod directory may also contain its own `filetable.dat`. In the v4 filetable style, these are per-mod PDFT fragments. The runtime loads the global filetable first, then overlays each mod fragment from the launch-time mod list. Fragment v3 tables can also carry mod-scoped texture maps, so a mod can package model texture routing without coordinating one shared global texture ID table by hand.

The source side normally looks like this:

```text
mod_foo/
	modconfig.txt
	filetable.dat              # built per-mod PDFT fragment
	files/
	textures/
	ext_tex/
mod_foo_filetable.json       # source manifest
mod_foo_texmap.json          # persistent source texture map
```

`pd-fojo/tools/mkfiletable` is the v4 build step for a standalone mod folder, and is the canonical writer. **The mod's name is its folder's name** — the engine reads it off the directory, and so do `mkfiletable`, `slugmod`, `pdt build-file-patches` and `pdt build-mod-filetable`: each takes the mod directory and derives the name from it, and a bare name that disagrees with the folder is an error rather than an override.

```sh
mkfiletable <mod-dir> --rom-dir <where your ROMs are>
```

`pdt build-mod-filetable` does the same job in Python and is being retired; two
producers of one format is exactly the duplication this pipeline is trying to
lose. Two differences while both exist: `mkfiletable` **stops** when a companion
ROM is missing where `pdt` dropped the entry and carried on, and
`pdt build-mod-filetable --mod-dir <dir>` **silently ignores `--output`** and
writes into the live mod folder, so point it at a scratch copy.

`mkfiletable` also refuses several things `pdt` will write without complaint — a
ROM source id longer than the engine's 15-character buffer, and texture maps with
holes or duplicate slots. If a fragment came from `pdt`, it may carry them.

`pdt merge-filetables` builds the global overlay table, which is being retired and
which nothing ships. It does not replace the per-mod fragment workflow.

### A ROM source that is a base ROM plus a patch

A `romSources` entry may declare a **patch** against a base instead of a file on
disk:

```json
"romSources": [
	{ "id": "coop4", "base": "base", "patch": "patches/coop4.xdelta",
	  "expectedSize": 33554432, "required": false, "fallbackBehavior": "skip" }
]
```

`base` is the ROM the port booted from (`base`) or another source declared
earlier in the same manifest; `patch` is a path inside the mod directory
(`<mod>/<patch>` or `<mod>/files/<patch>`). `filename` and `patch` are exclusive.
Entries source from it exactly as from any other ROM source (`byName`, `byId`).

At runtime the engine mounts it as an **overlay** over the player's own copy of
the base: the patch is decoded into a list of "these bytes are the base at
offset X" and "these bytes are literal" runs, so no patched image is ever built,
written out, or shipped. Memory held is about the patch's own size. A wrong base
ROM is refused at boot by the patch's own window checksums.

`mkfiletable` applies the same patch at build time, with the same decoder, so
the offsets it writes are offsets into the image the player's ROM will produce.
It therefore needs the base ROM (`--rom-dir` / `--base-rom`), and it writes the
patched image's crc32 into the fragment (PDFT v5).

**Authoring dependency.** The tree carries a decoder only. Making the patch is a
dev-side step with the real `xdelta3`, and it **must** be plain VCDIFF:

```sh
xdelta3 -S none -e -s pd.ntsc-final.z64 pd.patched.z64 patches/coop4.xdelta
```

`-S none` is required — the engine refuses secondary compression (djw, fgk, lzma)
by name rather than misreading it. `xdelta3` is never a player dependency; a
release ships the `.xdelta` and the manifest, and the player supplies the base
ROM. Keep the generator alongside the patch, so the delta can be rebuilt from
source rather than living as a binary blob.

### A file patched after inflate — the shape for modified setups

A whole-ROM delta is the wrong tool for a **modified setup file**: setups are
1173-compressed in the ROM, a recompressed setup shares almost nothing
byte-wise with the original, and the "delta" is the whole file (measured on
fojo's setups: 5363 of 5437 bytes). The delta of the *inflated* bytes is the
actual change — 146 to 648 bytes on the same files. So a file entry may carry a
patch of its own, applied after inflate, whatever its bytes' source:

```json
{ "name": "UsetupameZ", "replaces": "UsetupameZ", "patch": "patches/UsetupameZ.xdelta" }
```

The engine inflates the player's own vanilla file on first load, applies the
xdelta, and re-packs it so the 1173 header carries the patched size; nothing
downstream changes. `mkfiletable` proves each patch applies (against the
inflated vanilla file, or the inflated rom-sourced file) before it writes the
table, so a patch that would fail at a player's first load fails the build.

The commands, from the port tree with `brew install llvm lld xdelta`:

```sh
pdt build-setups --patches --mod-dir data/mods/mod_fojo setupame setupsev
mkfiletable data/mods/mod_fojo --rom-dir <roms>
```

`--patches` chains `build-file-patches` on the same names (or every setup
built, when no names are given; a build identical to the vanilla file gets no
patch and no row). The tree is `--root`, else `$PD_SETUPS`, else `$PD`. The two
verbs can also be run separately:

```sh
pdt build-setups setupame setupsev                       # raw .bin under <root>/build/<romid>/files/setup/
pdt build-file-patches --mod-dir data/mods/mod_fojo setupame setupsev
```

`build-file-patches` inflates the vanilla file out of the base ROM, runs
`xdelta3 -S none` against the raw build, writes `<mod-dir>/patches/U<name>Z.xdelta`,
and upserts the manifest row. Nothing of the setup ships; the player's ROM
supplies it and the patch supplies the change.

Before packaging a release, run [modsetcheck](Modset-Check) over the mod
folders as a set.

## Known Gaps and Issues

This is the short operational list. For a quick player-facing version, see [Known Issues](Known-Issues).

- The modloader is a work in progress. The long-term goal is mostly stackable provider mods, while explicit integration packs remain the place for hardcoded ordering or special-case logic.
- The mod directory list is fixed at launch from hardcoded defaults or `--moddir`; there is no runtime mod browser or hot-reloadable mod pool.
- `modconfig.txt` parsing is strict. Unknown top-level tokens, misspelled keys, malformed blocks, or unresolved stage/model file names can stop the rest of the config from applying.
- `HeadsAndBodies` missing files soft-skip the affected block, which can look like a silent missing character unless you check `pd.log`.
- Any file name referenced by `modconfig.txt` must be registered in that mod's filetable fragment. Loose files alone are not enough for name-based lookup.
- `MpArenaGroup` is only picked up through the all-mod scan path; a plain modconfig load path can miss it.
- **0.4.0: registering a character is a distribution-level job, not mod data.** Three things have to line up and only one is the mod's: its filetable fragment, which has to be rebuilt against the actual set because texture slots depend on what is mounted first; the engine's roster — index constants, the index-to-config-name mapping, display names, and the bio table and its resolver are all hand-written C, so a roster change needs a rebuilt binary; and the head or body name it registers under, which carries no owner and so silently replaces a same-named one from another mod. The set this release ships is already over budget at 633 slots against 496, and `mod_gex_characters`' shipped fragment is additionally malformed — 707 texmap entries over 523 distinct slots, so 184 of them alias. Run [modsetcheck](Modset-Check) before shipping any set. Expected to be addressed after 0.4.0.
- Per-mod texture routing depends on stable `<mod>_texmap.json` data. Rebuilding without preserving the texmap can make model display-list texture IDs stale.
- The modloader does not fully solve cross-mod ownership for every asset class. Prefer registering assets in the owning mod and avoid relying on another mod's loose files unless the release layout explicitly supports that.
- Companion ROM-backed entries require the expected ROM source to be present and documented. Missing optional sources may skip content; missing required sources can make the mod unusable.

## Future Direction

The longer-term plan is to move more of the embedded-asset and content-routing logic toward patterns already used for texture mapping. That means head/body fragments may eventually behave more like the filetable fragments used for runtime asset registration, and AI command mapping may get a similar coexistence strategy so embedded content can stack without manual one-off cases.

This is a technical direction, not a promise of a finished feature set. It is useful to know it is coming because it explains why the current modloader still has a few hardcoded and integration-style rules.

## Practical Rules

- If `modconfig.txt` names a file, that file must be registered in the mod's filetable.
- If a file replaces a vanilla file, declare the replacement in the filetable manifest.
- If a mod extracts data from another ROM, declare the ROM source and document it for users.
- If multiple mods are launched or merged into one release, keep the mod order stable.
- If model textures are involved, commit the generated `<mod>_texmap.json`.

## Troubleshooting Installs

1. Confirm `data/mods/mod_fojo/modconfig.txt` exists.
2. Confirm active asset mods include `filetable.dat`.
3. Check `pd.log` for `base dir`, `save dir`, `mod dir`, `modconfig`, and `PDFT` messages.
4. Press `F12` and open the Runtime or Assets debugger panels if the game starts.
5. If settings seem ignored, verify which `pd.ini` the active save directory is using.
