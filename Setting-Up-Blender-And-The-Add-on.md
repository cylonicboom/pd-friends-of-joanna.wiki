# Setting up Blender and the add-on

Blender 4.2 or newer (these steps use 4.2's Add-ons menu; tested on
Blender 5.3). The steps are the same on Windows, Mac and Linux.

Friends of Joanna uses a fork of rafccq's add-on,
[cylonicboom/pd_blendtools](https://github.com/cylonicboom/pd_blendtools).
The original doesn't have the fixes these pages rely on.

## 1. Install the add-on

1. Go to the fork's
   [Releases](https://github.com/cylonicboom/pd_blendtools/releases) and,
   under the latest release's **Assets**, download
   `pd_blendtools_<version>.zip`. Don't use the green **Code > Download
   ZIP** button: that zip doesn't load ("No module named
   'pd_blendtools'").
2. If rafccq's original add-on is installed, remove it first: in **Edit >
   Preferences > Add-ons**, open **Perfect Dark Blender Editor**, click
   **Uninstall**, and restart Blender.
3. In Blender, go to **Edit > Preferences > Add-ons**.
4. Click the dropdown arrow at the top right and choose **Install from
   Disk**.
5. Pick the zip you downloaded. Don't unzip it first.
6. Tick **Perfect Dark Blender Editor** (type `Perfect Dark` in the search
   box to find it).

Open the 3D view's sidebar with **N**. A **PD Tools** tab should be there.

## 2. Point it at the ROM

1. In the same Add-ons list, click the arrow next to the add-on to open its
   settings.
2. **Rom Path**: pick the ROM inside your Friends of Joanna checkout's
   `basedir/data/` folder (for the US version, `pd.ntsc-final.z64`).
3. Click **Load Rom**.

Use that ROM, not another copy you have lying around. Another US ROM in this
setting broke level import with `KeyError: 318`.

You can import a model from a file without a ROM, but game textures then
show as grid placeholders, and level import always needs one.

## 3. Check "UVs for new texture ids"

In the same settings, **UVs for new texture ids** should say **Friends of
Joanna**. That's the default and the right choice for Friends of Joanna
mods. Leave **Extended textures** alone unless someone asks you to change it.

## 4. Turn on texture display

Blender shows textures only in **Material Preview** shading. In **Solid**
shading the model is plain grey, which looks like a bug but isn't.

- Click the sphere buttons at the top right of the 3D view (the third one is
  Material Preview), or
- with the mouse over the 3D view, press **Z** and pick **Material Preview**.

## Updating

The add-on's own update check looks at the fork's releases. In its
settings, under **Updater Settings**, click **Check now**, then **Update
now** if there's a newer version, and restart Blender. Or download the new
zip and install it the same way as above.

## Working on the add-on itself

Only for changing the add-on's code: clone the fork's `fojo` branch and
link the clone into Blender's add-ons folder as `pd_blendtools`. The
commands for Mac, Linux and Windows are in the fork's
[README](https://github.com/cylonicboom/pd_blendtools#for-developers). In a
clone the update check never installs anything; update it with `git pull`.
