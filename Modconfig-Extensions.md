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
| `stage` | Override stage files, music, weather, memory, or load flags, and declare what the stage is. |
| `texture` | Set texture surface and sound-surface metadata. |
| `HeadsAndBodies` | Register or replace a head/body entry. |
| `MpHeads` | Append a multiplayer head slot. |
| `MpBodies` | Append a multiplayer body slot. |
| `MpArena` | Declare a multiplayer arena. Superseded by `kind mp`; see [Stage Kinds and Arenas](Stage-Kinds-And-Arenas). |
| `MpArenaGroup` | **Retired and ignored.** Groups are derived from the arena list. |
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

### Stage kind and arena name

Two further keys say what the stage *is*, rather than what the block changes
about it:

```text
stage 0x24 {
    mpsetupfile "Ump_setupmp20Z"
    kind mp
    arenaname "Kakariko Village"
}
```

`kind` takes `solo`, `mp`, `both` or `none`, and defaults to `none` when
absent. `kind mp` lists the stage in the Combat Simulator. `kind solo` is
recorded but nothing lists it yet. `arenaname` is a raw display string, 63
characters maximum.

**These keys require a build from merge `4a398d592` or later.** An older loader
does not ignore them — it abandons the whole modconfig at the first one. Full
treatment, including how to recognise that failure:
[Stage Kinds and Arenas](Stage-Kinds-And-Arenas).

### Retired keys

`use_mod_files` and `force_vanilla` are **retired and have no effect**. Both were per-stage overrides of an engine-wide switch that fojo never sets, so neither has changed what loads for some time. They are still parsed and ignored with a warning so older configs keep loading. **The release they are surviving for is 0.4.0.** After it ships they are removed outright, and a config that still names either will fail to parse — an unrecognised stage key aborts the whole file, not just that block. Update your configs now: deleting the line is the whole migration.

There is no replacement. A stage block that names no file already loads vanilla for that field.

## Arenas and Arena Groups

```text
MpArena {
    stagenum 0x26
    label "Villa"
}
```

`label` and `literalname` provide custom display text; `name` takes a numeric
lang id. `requirefeature` can hide an entry unless a feature is available, and
is the only thing `MpArena` still does that `kind mp` does not.

`group` is retired along with `MpArenaGroup`: it is still parsed and its value
discarded. Arena groups are derived from the merged arena list instead.

Prefer `kind mp` inside the stage block — an `MpArena` block repeats a stagenum
the stage block already named, with nothing holding the two in step. See
[Stage Kinds and Arenas](Stage-Kinds-And-Arenas).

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
| Arena does not appear in Combat Simulator | The stage block has no `kind mp`, or the whole config was abandoned — check `pd.log` for `invalid key`. |
| Texture surface metadata has no effect | The `texture` block used the wrong token shape. |

Check `pd.log` for `modconfig` messages before guessing.
