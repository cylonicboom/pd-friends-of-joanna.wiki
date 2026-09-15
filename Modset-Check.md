# Checking a Set of Mods

`modsetcheck` is for whoever assembles a release. It takes the mod folders you
are about to ship, in the order they will mount, and tells you what they do to
each other.

```sh
( cd pd-fojo/tools/modsetcheck && make )

MODS=pd-fojo-basedir/data/mods
pd-fojo/tools/modsetcheck/modsetcheck \
    $MODS/mod_fojo $MODS/mod_gex_characters $MODS/mod_aio_characters
```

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

Mods draw their texture slots from one pool, and the pool is small. Slots run
from 3600 to 4095 inclusive — **496 of them** — because a texture id inside a
display list is 12 bits and 0xfff is the last one that can be named.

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
  an over-long source id, a mod folder with no `modconfig.txt`.
- **note** — informational. Two mods sharing one source id *and the same ROM
  file* is the normal case and is reported this way.

The exit code follows the errors only, so `modsetcheck … && package` is a
reasonable thing to put in a release script.

## See also

- [Modloader Workflow](Modloader-Workflow) — what a mod folder is and how one
  gets loaded.
- [Modconfig Extensions](Modconfig-Extensions) — the declarations the tool
  reads head, body and stage claims out of.
