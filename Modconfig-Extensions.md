# Modconfig Extensions

`modconfig.txt` is the runtime mod declaration file used by Friends of Joanna's PC-port modloader. It extends the upstream `port`/`master` baseline by letting mod folders declare content and behavior without recompiling the port.

## Location

Each launch-time mod directory can have its own config:

```text
data/mods/mod_fojo/modconfig.txt
data/mods/mod_custom/modconfig.txt
```

## Syntax

- Comments start with `#`.
- Strings use double quotes.
- Integers can be decimal or `0x` hex.
- Blocks use `{ ... }`.
- Unknown top-level tokens or invalid keys usually stop parsing.

Minimal header:

```text
modname "Friends of Joanna"
modversion "0.4.0"
```

## Supported Declarations

| Declaration | Purpose |
|---|---|
| `modname` | Human-readable mod name. |
| `modversion` | Human-readable mod version. |
| `stage` | Override stage files, music, weather, memory, or load flags. |
| `texture` | Set texture surface and sound-surface metadata. |
| `HeadsAndBodies` | Register or replace a head/body entry. |
| `MpHeads` | Append a multiplayer head slot. |
| `MpBodies` | Append a multiplayer body slot. |
| `MpArena` | Append a multiplayer arena. |
| `MpArenaGroup` | Register an arena group through the all-mod scan path. |
| `ModelStates` | Override a prop model file or scale. |
| `ExplosionTypes` | Override a prop model's explosion type. |

## Heads and Bodies

```text
HeadsAndBodies {
    name "head_mikado"
    filenum "CheadMikado_combatZ"
    ismale 0
    type 1
}
```

Important behavior:

- `name` is the mod slot name, such as `head_mikado`.
- `filenum` can be a quoted file name, but the name must exist in the mod's filetable.
- `slotnum` is optional in the v4 PC-port workflow; omitted entries can be appended.
- `bodyname` is a numeric language ID, not a quoted string.
- An unresolved `filenum` inside `HeadsAndBodies` skips that one block; unresolved stage or model files are harder failures.

After changing selectable heads or bodies, rebuild `mpHeadsAndBodiesTable.dat` for the release.

## Stage Overrides

```text
stage 0x26 {
    setupfile "UsetupdishZ"
}
```

Common keys include `setupfile`, `bgfile`, `tilesfile`, `padsfile`, `mpsetupfile`, `music`, `weather`, `alarm`, `extragunmem`, and `allocation`.

Any named file must resolve through the mod's filetable.

### Retired keys

`use_mod_files` and `force_vanilla` are **retired and have no effect**. Both were per-stage overrides of an engine-wide switch that fojo never sets, so neither has changed what loads for some time. They are still parsed and ignored with a warning so older configs keep loading. **The release they are surviving for is the next one.** After it ships they are removed outright, and a config that still names either will fail to parse — an unrecognised stage key aborts the whole file, not just that block. Update your configs now: deleting the line is the whole migration.

There is no replacement. A stage block that names no file already loads vanilla for that field.

## Arenas and Arena Groups

```text
MpArena {
    stagenum 0x26
    label "Villa"
    group "Missions"
}
```

`label` and `literalname` provide custom display text. `group` places the arena into a group. `requirefeature` can hide an entry unless a feature is available.

## Model States

```text
ModelStates {
    0x0042 {
        File "Pdatadyne1Z"
        Scale 1.25
    }
}
```

Use `ModelStates` when a model ID should use a different model file or scale.

## Explosion Types

```text
ExplosionTypes {
    0x0100 { Type: ROCKET }
}
```

The colon in `Type: ROCKET` is required. Accepted names include `NONE`, `BULLETHOLE`, `EYESPY`, `LAPTOP`, `ROCKET`, `GASBARREL`, `BONDEXPLODE`, `SDGRENADE`, `PHOENIX`, and `DRAGONBOMBSPY`.

## Texture Metadata

```text
texture 0x1a2b {
    surfacetype3
    soundsurfacetype2
}
```

The number is part of the key token. Use `surfacetype3`, not `surfacetype 3`.

## Common Failures

| Symptom | Likely Cause |
|---|---|
| Head does not appear | `filenum` is missing from `filetable.dat`, or required source content is absent. |
| Later blocks do not apply | A previous typo or malformed block stopped parsing. |
| Stage falls back | A named setup, pads, tiles, or background file is not registered. |
| Arena group is missing | The mod was not loaded through the all-mod scan path. |
| Texture surface metadata has no effect | The `texture` block used the wrong token shape. |

Check `pd.log` for `modconfig` messages before guessing.
