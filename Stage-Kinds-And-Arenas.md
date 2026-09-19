# Stage Kinds and Arenas

Two keys inside a modconfig `stage` block say what a stage *is*, as opposed to
what the block changes about one:

```text
stage 0x24 {
  setupfile "Usetupmp20Z"
  mpsetupfile "Ump_setupmp20Z"
  kind mp
  arenaname "Kakariko Village"
}
```

`kind mp` puts the stage in the Combat Simulator list. `arenaname` is the text
the list draws for it. Everything below is read out of
`port/src/mod.c`, `port/include/mod.h` and `src/game/mplayer/setup.c` as they
stand after `wt/stagereg` (merge `4a398d592`).

**These keys need a build from `4a398d592` or later.** On an older build they
do not just fail to work — they throw away the whole modconfig. See
[What Happens on an Older Build](#what-happens-on-an-older-build), which is the
part of this page most worth reading.

## `kind`

| | |
|---|---|
| Accepted values | `solo`, `mp`, `both`, `none` |
| Default when absent | `none` |
| Quoting | optional — the value is unquoted before comparison, and the shipped configs write it bare |
| Invalid value | logs `modconfig: stage 0x..: invalid kind: <value>` and **abandons the entire modconfig** |

`none` is the default because it is what the existing configs mean. A block
that names `setupfile` on a stage already in the mission list is changing that
stage, not adding a list entry; inferring `kind` from the keys present would
have injected 17 missions from `mod_fojo` and an arena from
`mod_kakariko_stages` that nobody asked for. So a missing `kind` means "changes
something about a stage that is already wherever it already is".

`solo` and `mp` are bits, and `both` is their union, so a consumer asks "is
this MP-capable" with one mask test.

Two things about repeats, both worth knowing before you debug one:

- Within a block, the **last** `kind` line wins.
- Across blocks — and one modconfig is parsed several times per boot — kind is
  **OR-ed into** the existing registry row. `kind none` therefore cannot clear
  an earlier `kind mp`. There is no way to un-declare a stage from a config.

The stage number itself must be greater than `0x01` and less than `0x5d`
(`STAGE_4MBMENU`, the size of `g_ModStageNums`), and must have a `g_Stages`
row. A stage number with no stage table row is refused at registration with
`no stage table row; not registered`, because nothing could load it anyway.

## Naming the stage instead of numbering it

A `stage` block can say which stage it means by name:

```text
stage "STAGE_TEST_MP8" {
  bgfile "bgdata/bg_mp8.seg"
  kind mp
  arenaname "Felicity"
}
```

The name is the `STAGE_*` identifier from `src/include/constants.h` — the same
spelling the shipped stage mods already print in their own ownership comment
tables (`#   0x40  STAGE_TEST_MP8`). Quotes are optional and matching is
case-insensitive, so `stage STAGE_TEST_MP8` and `stage stage_test_mp8` are the
same declaration. The full list is `g_StageNames` in `src/game/stagetable.c`,
one entry per `g_Stages` row.

**The number still works and is not deprecated.** `stage 0x40 { … }` is the
same declaration with the lookup already done by hand; nothing warns about it
and no existing modconfig needs changing.

Write the name anyway, for one reason: a number is a guess at an integer, and
two mods that guess the same integer used to collapse into one claim decided by
`--moddir` order with nothing said about it. Two mods that write the same *name*
are asking for the same stage, which is a real conflict, and the log says so:

```text
modstage: mod_gex_stages and mod_fojo both declare stage STAGE_DEFECTION (0x30);
2 claims, and the later one's fields win by parse order
```

A name with **no** `g_Stages` row is not a new stage yet. It logs
`no stage is named '…'; skipping the block` and the rest of the modconfig is
read normally. Appending a new stage needs a stage number that has a table row
behind it, and there is no spare one — the 87 rows carry 87 distinct ids inside
`0x01`–`0x5b`, `0x02`–`0x04` are the `MP_RANDOM` pseudo-stages, `0x5c`–`0x5e`
are title/bootpak/credits, and `0x5f` up is past the end of `g_ModStageNums`.
Allocating one means growing `g_Stages` first, and persisting the
name → number map, because `g_MpSetup.stagenum` is saved in seven bits and a
number that moves between runs loads a different level out of a saved setup.

## `arenaname`

A quoted string, copied into a fixed 64-byte buffer, so **63 characters
maximum**. Anything longer is truncated silently — there is no warning.

It is used **raw**. The string is duplicated into the registry row and lent
straight to `struct mparena`'s `customname`, which the menu prefers over the
langid. No lang file, no lookup, no id. That is the whole point of the key: a
mod names an arena without shipping localisation.

It is `arenaname` and not `stagename` because nothing on the solo side reads a
display string at all. `struct solostage` carries three lang ids and no
`customname`.

If you declare `kind mp` and give no `arenaname`, the appended row has a NULL
`customname` and a lang id of 0, and the menu falls through to `langGet(0)`.
What that draws is not something this page measured. Name your arenas.

## What `kind mp` Actually Does

`mpArenasRebuild` in `src/game/mplayer/setup.c` rebuilds the Combat Simulator
list from the registry. `pdmain` calls it once, after every modconfig has been
read.

**With no mod-declared MP stage it returns before touching anything.** Not "it
rebuilds an identical list" — it counts zero and returns, leaving
`g_MpArenas == g_MpArenas_Vanilla` and `g_NumMpArenaGroups == 0`. Those two
conditions are exactly what every vanilla branch in that file tests:
`mpGetNumStages`, the Classic-group hiding at `MENUOP_GETOPTGROUPCOUNT` and
`MENUOP_GETOPTGROUPTEXT`, and the choice between `groups_vanilla` and the
dynamic group table. A player with no mods runs the same code over the same 17
rows as before.

With at least one, the merged list is:

| Rows | Contents |
|---|---|
| 0–15 | the 16 vanilla arenas, at their vanilla indices |
| 16… | mod arenas, in registry order |
| last | the vanilla "Random" row |

Both ends of that order are load-bearing. `mpChooseRandomMultiStage` and
`mpChooseRandomSoloStage` pick by index window (`i <= 12` and `i >= 27`), so
the vanilla rows have to stay put. And "Random" is the row whose stagenum `1`
gets written into `g_MpSetup.stagenum`; the menu has always drawn it last.

A `kind mp` stage whose stagenum is **already in the vanilla arena table is a
rename, not a new arena.** Its `arenaname` overwrites that row's `customname`
in the merged copy and nothing is appended, because appending would list the
stage twice. The Random row is excluded from this.

Arena groups are now derived here rather than declared. The table is at most
four entries:

| Group | Start index | Condition |
|---|---|---|
| Dark | 0 | always |
| Classic | 13 | always |
| Custom | 16 | only when at least one arena was appended |
| Random | last | always |

"Custom" is a literal string in the engine. It is not configurable, and the
dynamic path carries no Classic-hiding rule — that rule exists to hide an
unearned vanilla group, and a list a mod has extended is not that list.

One gotcha: a stage block always registers `requirefeature` 0, so **a mod arena
declared with `kind mp` is always unlocked.** Only the legacy `MpArena` block
can set a feature gate.

If the merge allocation fails the function stays on the vanilla list — a
smaller menu rather than one pointing at nothing.

## `kind solo` Does Nothing Visible Yet

It parses, it is recorded in the registry, it is counted, and it is reported.
Nothing lists it. Grepping the tree for `MODSTAGE_KIND_SOLO` finds the enum,
the parser arm, the counter and the warning — and no consumer. The only kind
`setup.c` reads is `MODSTAGE_KIND_MP`.

So a mod author writing `kind solo` today gets a registry row and a log line
and no menu entry. Rather than leave that to be discovered, the engine says it
out loud at boot, ungated:

```text
modconfig: N stage(s) declared 'kind solo'; recorded in the stage registry
but not yet listed - the mission list is indexed by save-file stage index
```

The reason it is not implemented alongside the arena side: `g_SoloStages` is
`NUM_SOLOSTAGES` = 21 rows indexed straight by the mission list's
`data->list.value`, and that same index is the index of
`g_GameFile.besttimes[21][3]` and of the coopcompletions bitmask in the save
file. It also carries three lang ids and no `customname`, and picks its
thumbnail as `g_TexGeneralConfigs + 13 + stageindex`. Growing it is a save
format change, not a menu change.

Write `kind solo` if it describes the stage — it costs nothing and it will be
correct when there is something to list it. Just do not expect a mission entry.

## The Registry

One row per stagenum, in `g_ModStageReg` / `g_NumModStageReg`:

```c
struct modStageRegEntry {
	s16 stagenum;
	s8 modnum;          /* mod whose block last declared this stage */
	u8 kind;            /* enum modStageKind, unioned across blocks */
	u8 requirefeature;  /* challengeIsFeatureUnlocked arg; 0 = always unlocked */
	u16 langid;         /* legacy MpArena name; 0 when there is none */
	char *name;         /* owned display string, or NULL - see arenaname */
};
```

There is **no capacity**. The array is `realloc`-ed one row at a time as new
stagenums appear, so there is no cap to hit and no limit to document.

A row is written only after its block has parsed cleanly, so a malformed block
cannot put a half-read stage in a menu.

Recording the same stagenum twice updates the existing row in place rather than
appending — which is what makes the several-parses-per-boot behaviour harmless.
Field by field:

| Field | On a repeat |
|---|---|
| `modnum` | last writer wins |
| `kind` | OR-ed in; never cleared |
| `arenaname` | replaced, if the new one is non-empty |
| `requirefeature` | replaced only if greater than 0 |
| `langid` | replaced only if greater than 0 |

**Two different mods declaring the same stagenum share one row.** They do not
produce two arenas; they produce one, owned by whichever mod was parsed last,
carrying the union of both kinds and the last non-empty name. This is the same
silent-replace rule that stage claims already follow — see
[Modloader Workflow](Modloader-Workflow).

### Seeing It

```sh
PD_DEBUG_MODSTAGE=1 ./pd.arm64 --log --basedir data --savedir data \
    --rom-file data/pd.ntsc-final.z64
grep '^MODSTAGE ' pd.log
```

Every registry row is dumped with its kind, owning mod, feature and name,
followed by a summary line with the entry, solo and MP counts. The `kind solo`
warning above is *not* gated on this — it prints either way.

## `MpArena` and `MpArenaGroup`

`MpArena` still parses and still works. It now feeds the same registry as
`kind mp` instead of appending to the arena list directly, so there is one
collector rather than two. Prefer `kind mp`: an `MpArena` block repeats a
stagenum that a `stage` block already named, and nothing holds the two in step.
`MpArena` remains the only way to set `requirefeature` or a numeric lang id.

`MpArenaGroup` is **retired**. Its parser was defined and called from nowhere,
so no config could ever have used it, and groups are now derived in
`mpArenasRebuild` as described above. A config that still contains one is not
rejected — the block is skipped and the load continues:

```text
modconfig: 'MpArenaGroup' is retired and ignored
```

The `group` key inside an `MpArena` block goes the same way: still parsed,
value discarded. Delete both from your configs; there is nothing to migrate to.

## What Happens on an Older Build

This is the failure mode that actually bit, so it gets its own section.

Before `4a398d592`, an unrecognised key anywhere in a modconfig returned NULL
all the way up to `modConfigLoad`, which broke out of its parse loop. Not "that
key is ignored". Not "that block is skipped". **The entire file is abandoned at
the first unknown key.**

So a config whose first stage block spells `kind`, read by a loader that
predates `kind`, contributes nothing at all: no heads, no bodies, no stage
claims, no model states, no texture metadata — including everything declared
*before* the unknown key, because the arrays are populated as the file is read
and the parse never reaches the rest.

What makes it hard to recognise is that the mod does not look unloaded. Its
`filetable.dat` is loaded on a completely separate path, so the folder stays
mounted and its files still resolve by name. What you lose is every
*declaration*. The visible symptom is assets from the wrong mod: with no stage
claim recorded, a file name that two mods both ship resolves to whichever mod
is still claiming it, and geometry or setups you did not install show up in a
stage you thought was yours.

Checking for it:

| Check | Result on a build that is too old |
|---|---|
| `grep 'invalid key' pd.log` | `modconfig: stage 0x..: invalid key: kind` |
| `grep 'malformed stage block' pd.log` | `modconfig: malformed stage block at offset N` |
| Heads or bodies the mod declares | absent |
| Files the mod ships | still present, still resolving |

The minimum build is the merge of `wt/stagereg`, `4a398d592`. There is no
version string to test against — `pd.log` is the check.

### Forthcoming: Unknown Keys Warn and Skip

Commit `8f5f65597` changes an unknown key from fatal to a warn-and-skip, so a
newer config read by an older-but-not-that-old loader loses one feature rather
than the whole file. **It is not merged at the time of writing.** What stays
fatal there is a malformed value for a key the loader *does* know, and any
unbalanced brace.

Until it lands, treat "does this build know `kind`?" as a hard compatibility
boundary and check `pd.log` before assuming a config loaded.

## Worked Examples

A new arena. The stage is in neither the vanilla arena table nor the mission
list, so it is unreachable until something lists it; the block declares full
geometry plus both setups, so it can actually start a match. From
`mod_kakariko_stages`:

```text
stage 0x24 {
  bgfile "bgdata/bg_mp20.seg"
  tilesfile "bgdata/bg_mp20_tilesZ"
  padsfile "bgdata/bg_mp20_padsZ"
  setupfile "Usetupmp20Z"
  mpsetupfile "Ump_setupmp20Z"
  allocation "-ml0 -me0 -mgfx200 -mvtx200 -ma400"
  kind mp
  arenaname "Kakariko Village"
}
```

The same shape with redirected geometry, from `mod_gex_stages`:

```text
stage 0x10 {
  bgfile "bgdata/bg_tra.seg"
  tilesfile "bgdata/bg_tra_tilesZ"
  kind mp
  arenaname "Bunker"
}
```

A stage that is already reachable and is only being changed. From `mod_fojo`,
which spells `kind none` on all 17 of its stage blocks:

```text
stage 0x30 {
    setupfile "UsetupameZ"
    kind none
}
```

That `kind none` is redundant — it is the default — but writing it makes the
block say what it means, and it is the difference between "I decided this adds
no list entry" and "I did not think about it".

Before you declare `kind mp`, check that the stage can start a match: an MP
setup with spawn pads. A stage that reaches player placement with none used to
crash — see [Spawn Pad Crash](Spawn-Pad-Crash).
