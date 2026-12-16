# Editing textures as PNGs

Friends of Joanna loads a model's textures from PNG files, so you paint them
in any image editor.

## Where they live

Each model has its own folder in its mod:

```text
<mod>/ext_tex/<ModelName>/<id>.png
```

For example `mod_fojo-characters-port4p/ext_tex/CheadWillowZ/0db7.png`. The
file name is the texture id in lowercase hex. It belongs to that mod; leave
the names alone and the tools keep them clear of each other.

## Repainting a template's textures

1. Make a working folder, for example `~/Downloads/CheadCetanaZ-tex/`.
2. Copy the PNGs you want to change into it from
   `<mod>/ext_tex/<Template>/`. Leave the template's own folder untouched.
3. Paint them. Keep each one the same size as the original (see below).
4. Install with your folder first and the template's second, so anything you
   didn't copy still comes from the template:

   ```sh
   tools/pdhead install ~/Downloads/CheadCetanaZ \
       --mod basedir/data/mods/mod_fojo-characters-port4p \
       --name CheadCetanaZ \
       --png-from ~/Downloads/CheadCetanaZ-tex \
       --png-from basedir/data/mods/mod_fojo-characters-port4p/ext_tex/CheadWillowZ
   ```

Install gives your model new ids and its own copies of the PNGs, so the
template doesn't change.

## Repainting a game texture

Textures the model borrows from the game (ids below `0x0db7`) have no PNG in
the mod. To repaint one, get it out of the ROM first:

```sh
tools/bin/pdt tex-scan basedir/data/pd.ntsc-final.z64 -o ~/Downloads/rom_textures
```

Copy the one you want into your working folder, paint it, and install as
above. The model then gets its own copy under a new id, and the game's
texture stays as it was everywhere else.

Untested here: `pdt tex-scan` needs the Python Pillow library
(`pip install Pillow`), and nobody has run it for this workflow yet.

## Changing a PNG after install

You can paint the installed PNG in `<mod>/ext_tex/<ModelName>/` directly.

- Restart the game afterwards: it keeps a PNG once it has loaded it.
- Changing a picture that's already there shouldn't need mkfiletable. Adding
  or removing PNGs does. (From reading the code; not tried.)

## Things to watch

- **Keep the size.** Make an edited PNG the same width and height as the
  original. Whether the model follows a resized PNG hasn't been checked: the
  add-on sizes UVs from the image while the model keeps the template's
  sizes.
- **Upside down?** If textures come out upside down, `tools/pdhead export`
  and `tools/pdhead build` both take `--flip-v`. Use it on both, or on
  neither.
- **Checking in game.** The ImGui debugger's `Fojo Textures` window shows
  model texture ids, which PNG each one came from and previews. See [ImGui
  Debugger](ImGui-Debugger).
