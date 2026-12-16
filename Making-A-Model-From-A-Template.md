# Making a model from a template

You start from a model that already exists and make it yours. The model you
start from is the **template**. The add-on rebuilds your export on the
template's own structure, so the template decides the kind: a head template
gives a head, a gun template gives a gun. See [Model kinds](Model-Kinds).

Before you start, set up the add-on: [Setting up Blender and the
add-on](Setting-Up-Blender-And-The-Add-on).

## 1. Import the template

1. Open the sidebar in the 3D view (**N**) and go to **PD Tools >
   Import/Export**.
2. Click **Import Model**. A small window opens with two buttons at the top.
3. Choose where the template comes from:
   - **ROM**: a model from the game. Type part of its name in **Filter**, or
     use the **Props**, **Guns** and **Chars** buttons, then click it.
   - **File**: a model from a mod. Click **...** and pick the file in the
     mod's `files/` folder, for example
     `basedir/data/mods/mod_fojo-characters-port4p/files/CheadWillowZ`.
4. Click **OK**.

The model appears at the middle of the scene. Switch to **Material Preview**
to see its textures (**Z** menu, or the sphere buttons at the top right).

When you import from a mod's file, the add-on loads the mod's PNGs from
`<mod>/ext_tex/<ModelName>/`. Game textures come from the ROM. Any texture
it can't find shows as a grid at the right size, and still exports correctly.

## 2. Edit

- **Mesh**: select a part of the model (they're named `Node` and a number),
  press **Tab** for Edit Mode, and change it as you like.
- **Textures**: edit them as PNG files outside Blender. See [Editing textures
  as PNGs](Editing-Textures-As-PNGs).

### Rules for the mesh

- Export takes the mesh objects that sit directly under the model, the
  `Node` objects. Each needs a `UVMap` UV layer and a `Col` colour layer.
  Parts you get from the template already have both.
- Heads (and other models with a `matrices` colour layer) need a matrix on
  every vertex. For new vertices:
  1. In Edit Mode, switch to vertex select: the first of the three select
     buttons in the 3D view's header, or **1** on the number row (with
     Emulate Numpad on, **1** is a view key instead).
  2. Select the new vertices.
  3. Open the sidebar's **Tool** tab > **Matrices**, click a swatch, then
     click **Assign To Selected**.

  **Select Unassigned** selects any vertices you missed. Without this,
  export stops with "Not all vertices are assigned a matrix". Props (names
  starting with `P`) don't use matrices.
- Import doesn't rescale. A head spans roughly −81 to 81 across (X) and 14
  to 281 up (Blender's Z). Build new parts at that size.
- Untested: exporting with a `Node` left empty.

## 3. Export under a new name

1. Click any part of the model.
2. **PD Tools > Import/Export > Export Model**.
3. In the file window, pick a folder (for example Downloads) and type the
   new name, for example `CheadCetanaZ`. Keep the first letter of the
   template's kind (`C`, `G` or `P`) and end it in `Z`, like the game's own
   files.
4. Click **Export Model**. The status bar says "Model Exported".

If export fails, the status bar says "Model not exported:" and why. The
file is already compressed and ready for the next step.

Next: [Installing a model into a mod](Installing-A-Model-Into-A-Mod).
