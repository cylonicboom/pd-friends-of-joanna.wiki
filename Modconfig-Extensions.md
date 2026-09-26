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

There is no table to rebuild after changing heads or bodies. The engine reads `HeadsAndBodies` from every mounted modconfig at boot and allocates the Combat Simulator slots itself, persisting them in `pd.ini` under `[MpHeadSlots]` and `[MpBodySlots]`.

## Stage Overrides

```text
stage 0x26 {
    setupfile "UsetupdishZ"
}
```

Common keys include `setupfile`, `bgfile`, `tilesfile`, `padsfile`, `mpsetupfile`, `music`, `weather`, `alarm`, `extragunmem`, `allocation`, `langbank` and `env`.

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
absent. `kind mp` lists the stage in the Combat Simulator. `kind solo` lists it
under Mod Missions in the campaign list, with its best times and coop pips kept
in `pd.ini` (see [Extended INI System](Extended-INI-System)). `kind both` does
both. `arenaname` is the display string for either list, 63 characters maximum.

A kind promises a setup to run with: `kind solo` or `both` needs `setupfile`,
`kind mp` or `both` needs `mpsetupfile`. On a level of the mod's own (a named
stage, or a claimed `STAGE_EXTRA` row) a missing one is logged and that kind
is dropped rather than listing a level that would run the row's placeholder
setup; a block that replaces a shipped level may still lean on that level's
own setups.

**These keys require a build from merge `4a398d592` or later.** An older loader
does not ignore them — it abandons the whole modconfig at the first one. Full
treatment, including how to recognise that failure:
[Stage Kinds and Arenas](Stage-Kinds-And-Arenas).

### The row-keyed keys: `langbank`, `env`, and `allocation` / `music` on any row

The engine keeps some per-level tuning in tables keyed by stage row — the sky
and fog (`env.c`), which text bank loads (`lang.c`), the memory budget
(`pdmain.c`) and the music tracks. A level the loader placed on a free
`STAGE_EXTRA` row inherits whatever those tables hold for that row, which is
some *other* level's sky and text. These keys let the level carry its own:

```text
stage "gex_arec" {
    bgfile "bgdata/bg_arec_gex.seg"
    tilesfile "bgdata/bg_arec_tiles_gexZ"
    padsfile "bgdata/bg_arec_pads_gexZ"
    mpsetupfile "Ump_setuparec_gexZ"
    kind mp
    arenaname "Frigate"
    langbank AREC
    allocation "-ml0 -me0 -mgfx200 -mvtx200 -ma400"
    env {
        fog 996 1000
        near 10
        far 5000
        distfade 0 0 0
        sky 0x280000
        suns none
        clouds 1 10000 0 0xdc0014
        water 0 -1000 0 0x000000
        cloudsheight 0
    }
}
```

`langbank` names an existing text bank by its `LANGBANK_` suffix — the L-file
base name: `AREC`, `REF`, `MP13`, `AZT`. Only existing banks; there are 69 and
text ids bake the bank index in, so a new bank is an engine change.

`env` is one row of the environment tables. `fog MIN MAX` present makes it a
fog row; absent, a no-fog row (which may then set `transparency 0|1`). The
rest: `near`, `far`, `distfade OPA XLU REF`, `sky 0xRRGGBB`, `suns` naming one
of the engine's sun arrays (`none default area51 villa ci skedar crashsite
airbase`), `clouds ENABLED SCALE TYPE 0xRRGGBB`, `water ENABLED SCALE TYPE
0xRRGGBB`, `cloudsheight N`. Every key is optional; an absent key takes the
value of the engine's default row (black sky, no clouds, no water).

`allocation` and `music` existed before but were refused on any row without a
table entry — every `STAGE_EXTRA` row, so every placed level. They now work on
any row. A `music` key the block omits keeps the table row's value, or `-1`
where there is none. A level on a row with no allocation entry and no key gets
the MP string (`-ma400`), or the solo string (`-ma700`) when its `kind` is
`solo` or `both`.

The shipped packs carry these keys with the values GoldenEye:X, Kakariko and
Goldfinger 64 authored for their rows in the AIO build; `stage-row-params.json`
at the repo root is where those values were read from, and
`tools/lift-stage-params.py` is what wrote them.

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

### Why a stage mod usually needs one

`g_ModelStates` maps a model number to a model file and a scale. `objInitWithModelDef`
gives every prop `g_ModelStates[modelnum].scale * (1/4096)` as its `model->scale`
(`src/game/propobj.c:2129`), and that is the only scale the renderer has for it.

Replacing a prop model file does **not** replace that row. A mod whose filetable says
`Pbarrel_gexZ` *replaces* `PbarrelZ` still gets the scale vanilla chose for the vanilla
barrel, so a replacement authored at a different size renders at the wrong size. The
only self-correcting case is a prop whose setup entry carries `OBJFLAG_*TOPADBOUNDS`:
there `setup.c:494-580` divides by `obj->model->scale` and multiplies it back, and the
term cancels. Doors are **not** a self-correcting case — `doorInit` multiplies the
door's matrix by `g_ModelStates[n].scale / 4096` (`src/game/propobj.c:19670`) and
`setupCreateDoor` then sets `model->scale = model->scale * max(pad/bbox)`
(`src/game/setup.c:1176`), with no cancelling term.

`ModelStates` is how a mod fixes that without a second table in C.

### Syntax, exactly as the parser reads it

`modConfigParseModelStates` is at `port/src/mod.c:1175`.

| Element | Rule |
|---|---|
| Model ID | A bare number read with `strtol(token, NULL, 0)`. `0x0042` and `66` both work; a `FILE_*` or model constant name does **not**. |
| Nesting | One `{ ... }` per model ID. The block itself is `ModelStates { ... }` at top level. |
| `File` | Value goes through `modConfigParseFileValue`, so it is a quoted name that must exist in this mod's filetable. |
| `Scale` | Matched with `strcasecmp`, so `scale` works too. A trailing colon (`Scale:`) is stripped. |
| Value | A bare float read with `strtof`. Must be `> 0`. |
| Separators | `{`, `}`, `[`, `]`, `(`, `)`, `,`, `'` and `=` are their own tokens (`port/src/utils.c:12`) — never put a comma in the block. |
| Comments | `#`, `;` and `//` run to end of line, anywhere inside the block. |
| Unknown keys | Warned once and skipped; they do not fail the block. |

### `Scale` is truncated, not rounded

The field is a `u16` of 4096ths, and the parser stores:

```c
u16 fixedScale = (u16)(scale * 4096.0f);
```

That is a truncation toward zero. Near misses are silent — nothing logs a warning for
landing one step low, and the prop is simply the wrong size. Reference points:

| Literal | `* 4096.0f` | Stored |
|---|---|---|
| `0.09985` | 408.9856 | 408 = `0x0198` |
| `0.099853515625` | 409.0 | 409 = `0x0199` |
| `0.1` | 409.6001 | 409 = `0x0199` |
| `1.0` | 4096.0 | 4096 = `0x1000` (vanilla default) |

To hit an exact stored value *n*, write `n / 4096` in full. Those are dyadic rationals
with at most 16 significant bits, so `strtof` returns them exactly, multiplying by
`4096.0f` is an exact power-of-two scaling, and the cast has nothing to round away.
`0.099853515625` is `409/4096`; `1.25` is `5120/4096`. Anything rounder than that is
a guess that happens to fall on the right side of a truncation.

### When the block is applied

- **Skipped entirely while `g_MainIsBooting`** (`port/src/mod.c:3016`). The boot-time
  `modConfigLoad` passes in `pdmain` do nothing with it.
- **`modCacheAllConfigs`** (`port/src/mod.c:2789`) is the pass that takes. `mainProc`
  calls it after `mainInit` has cleared the flag (`port/src/pdmain.c:344`, `:350`). It
  copies vanilla into `g_ModelStates_PerMod[i]`, parses mod *i*'s config, and caches
  the result.
- **`modSwitch`** memcpys `g_ModelStates_PerMod[g_ModNum]` over `g_ModelStates`
  (`port/src/mod.c:3516`). Scales are therefore per-mod and live.

Re-parsing is safe. `Scale` assigns an absolute value rather than accumulating, and
`modConfigLoad` memcpys `g_ModelStatesOriginal` back over `g_ModelStates` before every
parse (`port/src/mod.c:2906`).

### A bad value abandons the rest of the file

`modConfigParseModelStates` returns `NULL` on a bad model ID, a missing brace, or a
scale `<= 0`. `modConfigLoad` then sets `success = false` and **breaks out of its
parse loop** (`port/src/mod.c:3015-3025`). There is no rollback: what was applied
before the failure stays applied, and every later declaration in that file — stage
blocks included — is abandoned. Put a `ModelStates` block near the end of the file
so a typo in it cannot cost the mod its stage declarations.

### What it logs

Grep `pd.log` for these:

```text
modconfig: Parsing ModelStates block for mod <n>
  Parsing model ID: <token> -> 0x<id>
modconfig: ModelStates: parsed <n> model overrides
objInit: model 0x<id> scale from g_ModelStates: 0x<scale> (<f>), def scale: <f>, effective: <f>
```

The last one is per prop instance at stage load (`src/game/propobj.c:2132`) and is the
one that says whether a declared scale actually reached a prop.

### Worked example

`data/mods/mod_gex_stages/modconfig.txt` carries the first shipped `ModelStates` block:
19 models moved from `0x1000` to `0x0199`, ported from the `g_GexModelStates` table in
jonaeru's GoldenEye X build. Its header comment records the derivation.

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
| Prop is one step off the size you asked for | `Scale` is truncated, not rounded. Write the value as *n*/4096 in full. |
| Replaced prop model renders at the wrong size | No `ModelStates` block — the mod inherited the vanilla row's scale. |

Check `pd.log` for `modconfig` messages before guessing.
