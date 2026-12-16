# Installing a model into a mod

After [exporting from Blender](Making-A-Model-From-A-Template), three steps
put the model into a mod. Run them in Terminal, from the top of your Friends
of Joanna checkout. These pages write the game folder as `basedir/data/`; if
yours lives elsewhere, use your path.

The example installs `~/Downloads/CheadCetanaZ`, made from the head
`CheadWillowZ`, into `mod_fojo-characters-port4p`.

## 1. Install the model

```sh
tools/pdhead install ~/Downloads/CheadCetanaZ \
    --mod basedir/data/mods/mod_fojo-characters-port4p \
    --name CheadCetanaZ \
    --png-from basedir/data/mods/mod_fojo-characters-port4p/ext_tex/CheadWillowZ
```

- `--mod`: the mod folder.
- `--name`: the model's name in the mod. It must start with `C`, `G` or
  `P`, or the game never loads its PNGs.
- `--png-from`: a folder of the model's textures as `<id>.png`. Give your own
  folder of edited PNGs here, or the template's `ext_tex/` folder to keep its
  textures. You can give it more than once; the first folder with a picture
  wins. See [Editing textures as PNGs](Editing-Textures-As-PNGs).
- `--kind`: what the model is (`head`, `body`, `hand` or `gun`).
  Heads are the default. Guns and some others also need `--replaces`. See
  [Model kinds](Model-Kinds).

What it does:

- gives each texture that has a PNG a new texture id, clear of every id the
  mod already uses (never below `0x0db7`), so it can't clash;
- writes the model to `<mod>/files/CheadCetanaZ` and its PNGs to
  `<mod>/ext_tex/CheadCetanaZ/`;
- adds the model to the mod's file list, `<mod>_filetable.json`;
- prints what's left for you to do.

A texture with no PNG keeps its old id. If that id is the game's own (below
`0x0db7`), the model keeps using the game's texture.

`tools/pdhead install --help` lists every option.

## 2. Rebuild the mod's filetable

Build the tool once:

```sh
make -C tools/mkfiletable
```

Then rebuild the mod's `filetable.dat`:

```sh
tools/mkfiletable/mkfiletable basedir/data/mods/mod_fojo-characters-port4p --rom-dir basedir/data/
```

It ends with a line like
`wrote .../filetable.dat: v2, 65 files, ...`.

If the model replaces a game file (`--replaces`), the end of `pdhead
install` prints the command with
`--vanilla tools/share/pd-ntsc-final/files.json` added. Use the command it
prints.

## 3. Paste the modconfig.txt block

For a new head, body or hand, `pdhead install` prints a block to paste
into `<mod>/modconfig.txt`. For a head it looks like this:

```text
HeadsAndBodies {
    name "head_cetana"
    filenum "CheadCetanaZ"
    scale 1        # starting values: tune in game
    ismale 0
    type 1
    yoffset 0
}
```

Paste it at the end of the file (but keep any `ModelStates` block last).
Copy the template's `scale` and `yoffset` from its own block as a starting
point. You can add a `label "Cetana"` line for the name shown in game.

Install never edits `modconfig.txt` for you, because one broken block stops
everything after it from loading. Check that the braces match after you
paste. More on these blocks: [Modconfig Extensions](Modconfig-Extensions).

Next: [Seeing your model in game](Seeing-Your-Model-In-Game).
