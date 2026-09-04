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

`pdt build-mod-filetable mod_foo --output ./mod_foo` is the important v4 build step for a standalone mod folder. `pdt merge-filetables` is still useful for combined release/global tables, but it does not replace the per-mod fragment workflow.

## Known Gaps and Issues

This is the short operational list. For a quick player-facing version, see [Known-Issues.md](Known-Issues.md).

- The modloader is a work in progress. The long-term goal is mostly stackable provider mods, while explicit integration packs remain the place for hardcoded ordering or special-case logic.
- The mod directory list is fixed at launch from hardcoded defaults or `--moddir`; there is no runtime mod browser or hot-reloadable mod pool.
- `modconfig.txt` parsing is strict. Unknown top-level tokens, misspelled keys, malformed blocks, or unresolved stage/model file names can stop the rest of the config from applying.
- `HeadsAndBodies` missing files soft-skip the affected block, which can look like a silent missing character unless you check `pd.log`.
- Any file name referenced by `modconfig.txt` must be registered in that mod's filetable fragment. Loose files alone are not enough for name-based lookup.
- `MpArenaGroup` is only picked up through the all-mod scan path; a plain modconfig load path can miss it.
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
