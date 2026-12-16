# Setting up Blender and the add-on

You need Blender 4.2 or newer. These steps were run on Blender 5.3 on a Mac.

## 1. Get the fork

Use the Friends of Joanna fork of rafccq's add-on, on its `fojo` branch.
The original doesn't have the fixes these pages rely on.

In Terminal:

```sh
git clone -b fojo https://github.com/cylonicboom/pd_blendtools.git ~/src/pd_blendtools
```

## 2. Link it into Blender

Blender has to find the add-on in a folder named exactly `pd_blendtools`,
because the add-on's code expects that name.

On a Mac, for Blender 5.3:

```sh
mkdir -p ~/Library/Application\ Support/Blender/5.3/scripts/addons
ln -s ~/src/pd_blendtools ~/Library/Application\ Support/Blender/5.3/scripts/addons/pd_blendtools
```

Change `5.3` to your Blender version. On Windows the folder is
`%APPDATA%\Blender Foundation\Blender\<version>\scripts\addons\`, and on
Linux it's `~/.config/blender/<version>/scripts/addons/` (untested on both).

Don't use **Install from Disk** with the folder. Blender refuses it with
"is a directory".

## 3. Turn it on

1. Start Blender (quit and reopen it if it was already running).
2. **Edit > Preferences > Add-ons**.
3. Type `Perfect Dark` in the search box and tick **Perfect Dark Blender
   Editor**.
4. Open the 3D view's sidebar with **N**. A **PD Tools** tab should be there.

## 4. Point it at the ROM

1. In the same Add-ons list, click the arrow next to the add-on to open its
   settings.
2. **Rom Path**: pick the ROM inside your Friends of Joanna checkout's
   `basedir/data/` folder (for the US version, `pd.ntsc-final.z64`).
3. Click **Load Rom**.

Use that ROM, not another copy you have lying around. Another US ROM in this
setting broke level import with `KeyError: 318`.

You can import a model from a file without a ROM, but game textures then
show as grid placeholders, and level import always needs one.

## 5. Check "UVs for new texture ids"

In the same settings, **UVs for new texture ids** should say **Friends of
Joanna**. That's the default and the right choice for Friends of Joanna
mods. Leave **Extended textures** alone unless someone asks you to change it.

## 6. Turn on texture display

Blender shows textures only in **Material Preview** shading. In **Solid**
shading the model is plain grey, which looks like a bug but isn't.

- Click the sphere buttons at the top right of the 3D view (the third one is
  Material Preview), or
- with the mouse over the 3D view, press **Z** and pick **Material Preview**.

## Updating

Update the fork with git, not from inside Blender:

```sh
cd ~/src/pd_blendtools && git pull
```

Then restart Blender. Don't install updates from the add-on's own update
check: it looks at rafccq's original, not the fork.
