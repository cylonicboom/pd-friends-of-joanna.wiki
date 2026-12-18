# Start here: making models for a mod

These pages are for artists. They take you from a model that already ships
with the game or a mod to your own version of it, running in Friends of
Joanna. You won't need to know how the files work inside.

## What you install

- **Blender** (these pages were written on Blender 5.3 on a Mac).
- **pd_blendtools**, the Perfect Dark add-on for Blender. It was written by
  rafccq ([rafccq/pd_blendtools](https://github.com/rafccq/pd_blendtools),
  GPL-3). Friends of Joanna uses a fork with fixes for this workflow:
  [cylonicboom/pd_blendtools](https://github.com/cylonicboom/pd_blendtools).
  Download it from the fork's
  [Releases](https://github.com/cylonicboom/pd_blendtools/releases); the
  fork keeps the same license and credit.
- **A Friends of Joanna checkout** with its game folder and ROM. The commands
  on these pages run from the top of the checkout. Only Python 3 is needed.

## The round trip

```text
 template model ──► Blender ──► export ──► pdhead install ──► mkfiletable ──► game
 (ROM or a mod)     edit mesh   new name    into your mod      filetable.dat
                    and PNGs                + PNGs             + modconfig.txt
```

1. Import a model that is close to what you want. It is your template.
2. Change the mesh and the textures.
3. Export it under a new name.
4. Install it into a mod with `tools/pdhead install`.
5. Rebuild the mod's file list with `tools/mkfiletable`, and paste one block
   into `modconfig.txt`.
6. Start the game and look at it.

The template decides what you get. A head template gives you a head, and a
gun template gives you a gun.

## Pages

1. [Setting up Blender and the add-on](Setting-Up-Blender-And-The-Add-on)
2. [Getting around a model or level in Blender](Getting-Around-In-Blender)
3. [Making a model from a template](Making-A-Model-From-A-Template)
4. [Installing a model into a mod](Installing-A-Model-Into-A-Mod)
5. [Model kinds](Model-Kinds): heads, bodies, hands, guns
6. [Editing textures as PNGs](Editing-Textures-As-PNGs)
7. [Seeing your model in game](Seeing-Your-Model-In-Game)
8. [Troubleshooting](Art-Troubleshooting)

## Where this stands

- A head made this way (import, export, install, mkfiletable) came out the
  same as the original: same 256 triangles, same PNGs. Nobody has looked at
  any of this in game yet.
- Exporting levels isn't covered here.
