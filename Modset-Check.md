# Checking a Set of Mods

`modsetcheck` is for whoever assembles a release. It takes the mod folders you
are about to ship, in the order they will mount, and tells you what they do to
each other.

```sh
# the roster that ships, in the order fs.c mounts it
tools/checkmods

# or by hand
( cd pd-fojo/tools/modsetcheck && make )
MODS=pd-fojo-basedir/data/mods
pd-fojo/tools/modsetcheck/modsetcheck \
    $MODS/mod_fojo $MODS/mod_gex_characters $MODS/mod_aio_characters
```

`tools/checkmods` reads the mount order out of `port/src/fs.c` rather than
restating it, and passes any further arguments through — so
`tools/checkmods --ini pd-fojo-basedir/pd.ini --list-stages` is the whole-set
stage check against what your last boot actually allocated.

It exits 0 when the set is clean, 1 when it found something, and 2 when you gave
it something it could not read. It reads each folder's built `filetable.dat` and
its `modconfig.txt` — the files that actually ship, not the manifests they were
built from — so it checks the thing a player will install.

**A note on one word.** This page says texture **slot**. The engine's source
calls the same thing a texture *port* (`MOD_TEX_PORT_BASE`,
`g_NextGlobalTexPort`, and the reader's own log lines), so you will see both.
They are the same number.

## Why this exists

A mod author can see their own mod. Whoever assembles a distribution sees the
combination — and some problems only exist in the combination. That makes the
assembler the only person who *can* catch them, and until this tool the only
instrument was launching the game and reading `pd.log`. Every other tool in the
pipeline takes one mod at a time.

Choosing `--moddir` order is part of the same job: order decides which mod wins
a repeated name, so picking it is making resolution decisions on everyone's
behalf.

## What it checks

### Texture slots — the shared budget

Mods draw their texture slots from one pool. Slots run from 4096 to 32767
inclusive — **28672 of them** — because a texture slot inside a display-list
command is 15 bits wide, and 4096 is one past anything a mod could have authored
itself. (The pool was 3600..4095, 496 slots, until the slot field was widened;
the figures under *0.4.0* below are from then.)

Each mod is given a base, its slots map to base + its own slot index, and the
base for the next mod moves past the highest slot this one used. The tool walks
that exactly as the engine does and prints the range each mod lands in:

```
texture slots, in mount order (base 3600, ceiling 4095, 496 available)
  mod_fojo                  3600..3619     20 slot(s)
  mod_gex_characters        3620..4142    523 slot(s)   PAST THE CEILING
  mod_aio_characters        4143..4232     90 slot(s)   PAST THE CEILING
                             633 total demanded, 496 available
```

A mod past the ceiling loses the textures above it — they do not draw, and the
models wearing them come out wrong. Note what the numbers above say: this is
**not** an ordering problem. The set wants 633 slots and there are 496, so
reordering only chooses which mod loses.

Nothing enforces the ceiling at build time. The engine logs an error when a mod
maps past 4095; this tool is how you find out before you ship.

### Where the shipped 0.4.0 set stands

Run against the three mods Friends of Joanna ships, in mount order, this is what
the tool says today:

```
  mod_fojo                  3600..3619     20 slot(s)
  mod_aio_characters        3620..3709     90 slot(s)
  mod_gex_characters        3710..4232    523 slot(s)   PAST THE CEILING
                             633 total demanded, 496 available
```

Two separate problems, and it is worth keeping them apart:

**The set is over budget.** 633 demanded against 496 available. `mod_gex_characters`
crosses the ceiling at slot 4095 and its last 137 textures cannot draw. This is
not an ordering problem — reordering only chooses which mod loses.

**The shipped `mod_gex_characters` fragment is itself malformed.** It carries 707
texmap entries over only 523 distinct slots — 184 entries share 92 slots with
another entry, and two local ids on one slot means one texture draws for both.
`mkfiletable` refuses to *write* that, which is why the shipped table is one the
canonical writer would not have produced.

It does rebuild, though: `mkfiletable` builds it cleanly today and densifies
those 707 entries down to 523, which removes the aliasing. All three shipped
mods rebuild — the other two byte-identically, and gex deliberately differently
because it is fixing that defect.

Rebuilding does not fix the budget. 523 is still more than is left after the
other two mods, so the ceiling error stays. The two problems are independent:
one is a bad fragment, the other is not enough room.

Both are expected to be addressed after 0.4.0. Until then, run this tool over
any set before it ships.

### Names — the ones that are silently replaced

Head and body names, stage claims and ROM source ids are all matched by string
and none of them carries an owner. So when two mods use the same one, the later
mount wins and **nothing reports it**. Not a warning, not a log line.

```
ERROR   head/body name "head_willow" is claimed by mod_alpha (modconfig.txt:4)
        and mod_beta (:5). The later mount wins silently
```

ROM source ids have an extra trap: they are stored in a 16-byte buffer and
compared on their **first 15 characters**. Two ids that differ only after that
are one id to the engine, and the first declaration wins outright — the second
mod's entries then resolve against the *first* mod's ROM, at offsets computed
for a different file. The bounds check passes, the sizes look plausible, and you
get wrong bytes with nothing in the log. Keep source ids short and distinctive.
There are also only eight source slots, shared across every loaded mod.

### Stages — the second budget

A `stage` block can say three things, and the tool tells them apart the way the
loader does:

| spelling | what it means |
|---|---|
| `stage 0x26 { … }` | *put me on row 0x26* — the modconfig chose the row |
| `stage "STAGE_28" { … }` | the same, by the row's name |
| `stage "gex_arec" { … }` | *this is a stage, find it a row* — the loader picks a free `STAGE_EXTRA` row and records `gex_arec=<row>` under `[MpStageSlots]` in `pd.ini`, so the same name gets the same row on every later boot |

The first two are positional. Only the third is orthogonal — two mods can each
carry their own and neither needs to know the other exists. The summary line
says how the set splits:

```
stages: 78 declared - 23 by number, 33 by row name, 22 by the mod's own name
        58 STAGE_EXTRA rows exist; 15 are claimed outright and 22 names need one, leaving 21
```

That second line is the budget. Only `STAGE_EXTRA` rows are ever handed out —
every other row is a level the base game ships, and giving one away would
replace it silently — and the whole space is capped at 128 by the seven bits
the MP setup save stores a stagenum in. When more names need rows than are
free, the tool says which ones the loader will refuse.

What it reports:

- **a row with two occupants**, whichever spelling reached it — `stage 0x40`
  in one mod and `stage "STAGE_TEST_MP8"` in another are the same row. One
  `g_Stages` entry, two writers, and the later parse wins each field.
- **the same own-name in two mods** — one `[MpStageSlots]` reservation shared
  by both, which is the head/body name collision again.
- **a file the block names that resolves nowhere** (the loader drops the
  block), or that resolves in *another* mod (legal, and noted, as the loader
  notes it).
- **a stub background** — a `bgfile` under 2 KB. Three of these shipped once;
  each is a fatal the moment a player enters the stage, and nothing before that
  point complains.
- **an omitted geometry key on a `STAGE_EXTRA` row.** Leaving out `tilesfile`
  or `padsfile` does not mean "vanilla": the row keeps whatever it had, and on
  an extra row that is some other level's file. The finding names the file
  that would be inherited so you can judge whether that was the intent. It was
  once a black void you fell straight out of. Name the vanilla file explicitly
  when the stock one is what you mean.
- **the same level declared twice** in one mod — two blocks with the same
  `bgfile` *and* the same `padsfile`. Same geometry under different pads is a
  different arena and is not reported.

With `--ini pd.ini` it also reads `[MpStageSlots]` and reports reservations
nothing in the set declares any more (the row stays held across boots — whether
to release it is a policy question the tool does not answer), a reservation
sitting on a row some block now claims outright (the loader honours the
reservation first, so both write the row), and anything past the save field.

`[MpStageSlots]` holds one kind of key: a level's own name and the
`STAGE_EXTRA` row the loader allocated it. That row lives nowhere else — a
saved MP setup stores the row number, not the name — which is what makes the
section worth keeping. Everything else about the level is in its modconfig.
Older builds also wrote explicit claims into it under the spec as written
(`STAGE_28=40`, `0x10=16`); those said nothing the modconfig did not, and
outlived the blocks that made them. The loader now drops any key spelled as a
number or a row constant when it reads the section and the next save prunes
it; the tool notes each one it finds.

`--stage-table FILE` writes the whole picture as JSON — every stage block, the
row it lands on (from the modconfig, or from `[MpStageSlots]` when `--ini` is
given), its kind and arena name, and where each of its five files comes from.
`pd-fojo-basedir/data/mpStagesTable.json` is that file for the shipped roster:
the stage twin of `mpHeadsAndBodiesTable.json`, generated from the packs rather
than typed. Regenerate it and diff to see what a pack change did to the set.

### Fragment health

Per mod, it also reports texture maps with duplicate slots (two local ids
answering to one slot, so one texture draws for both) or holes (slots reserved
and never used), and entries that source from a ROM the fragment never declared.

## What it does not check, on purpose

**Two mods using the same local texture id, or the same file id, is not a
collision.** A mod's model bytes carry local ids and the loader remaps them per
mod at load; file ids carry their owner in their high bits. Two mods can pick
the same numbers and neither needs to know the other exists. That is what the
multi-mount design bought, and it is worth stating plainly because it looks like
the thing that would collide and is the one thing that does not.

The tool says so in its own source, so that nobody adds a check for it later.

It also does not compare a folder's built `filetable.dat` against the manifest it
came from. If you have edited a manifest and not rebuilt, this will not notice.

## Reading the output

Findings are `ERROR`, `WARNING` or `note`.

- **ERROR** — a player will see this. Textures that do not draw, a character
  replaced by another mod's, a stage that is not the one you packaged.
- **WARNING** — worth understanding before shipping. Reserved-and-unused slots,
  an over-long source id, a mod folder with no `modconfig.txt`, a stage row
  held in `pd.ini` by a level that no longer exists.
- **note** — informational. Two mods sharing one source id *and the same ROM
  file* is the normal case and is reported this way.

The exit code follows the errors only, so `modsetcheck … && package` is a
reasonable thing to put in a release script.

## See also

- [Modloader Workflow](Modloader-Workflow) — what a mod folder is and how one
  gets loaded.
- [Modconfig Extensions](Modconfig-Extensions) — the declarations the tool
  reads head, body and stage claims out of.
