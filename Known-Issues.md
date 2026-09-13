# Known Issues and Caveats

This is the short, practical list for players and mod authors. The deep technical details live in the project docs and runtime debugger output.

## Current Caveats

- The modloader is still a work in progress. The goal is for provider-style mods — including new stages, heads, and similar additive content — to be mostly stackable.
- The long-term compatibility target is both PC-port and N64 mods, with a compatibility manifest layer that keeps the modconfig/filetable setup consistent across those runtime environments.
- Some packs still need to be treated as integrations: if a fork or pack depends on special ordering, custom behavior, or a hardcoded mod list, that is the correct place for an explicit integration setup rather than a general-purpose provider mod.
- The broader aim is to expose engine-level modding support through the Perfect Dark KAI Lua framework so authors can extend behavior without forking the entire project and creating a fresh environmental pressure for more forks.
- The active mod set is fixed at launch. There is no in-game mod browser or hot-reload. If a mod is missing, the usual cause is the wrong launch directory, wrong mod order, or a stale build artifact.
- `modconfig.txt` is strict. A typo, unknown token, or missing file registration can make part of the mod silently fail to load. Check `pd.log` before blaming the game.
- File names referenced by the config must be present in the mod's runtime filetable fragment. Loose files alone are not enough for name-based lookups.
- Model texture routing is sensitive to stable texmaps and ownership. Stale or mismatched texture maps can make assets render incorrectly, and PNG override content can be easy to assign to the wrong mod when multiple mods are involved.
- Companion ROM data is still a common source of “looks missing” bugs. If a mod expects content from a specific ROM source, that dependency has to be present and documented.
- The active `pd.ini` and save directory matter more than most people expect. A mod can appear “ignored” when the runtime is actually reading the wrong profile or default settings.
- Custom stages need spawn commands in their setup. Without them there is no
  spawn data for the stage at all; before 0.4.0 that crashed the game outright
  (see [Spawn Pad Crash](Spawn-Pad-Crash.md)), and it is now survivable rather
  than correct — you will be placed at the origin.
- Team Mission content is still the least mature area. Mixed-role or edge-case setups may work inconsistently, and some combinations should be treated as experimental until confirmed.

## Future Direction

The longer-term plan is to move more embedded-content routing toward the same pattern already used for texture mapping: stable, per-mod ownership data, coexistence-friendly routing, and explicit registration rather than one-off hardcoded assumptions. In practical terms, this means future work may include head/body fragments similar to filetable fragments, plus AI command mapping that follows the texture-map design pattern for embedded assets to coexist cleanly.

This is a technical direction, not a promise of a finished feature set, but it is a good thing to expect as the modloader matures and as compatibility manifests and engine-level hooks reduce the need for bespoke forks.

## When Something Seems Broken

- Check `pd.log` first.
- Confirm the exact mod folders and mod order used at launch.
- Confirm the runtime filetable fragment is rebuilt and shipped.
- Confirm the active `pd.ini` and save directory are the expected ones.
- Use the in-game debugger and asset/texture panels to verify what actually loaded.

## Best Practice

Use a single release layout, keep mod order stable, keep built assets under version control, and include the relevant runtime diagnostics when filing a bug report.
