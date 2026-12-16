# Getting around a model or level in Blender

Written for a Mac with a trackpad and no numpad. Where other machines
differ, it says so.

## Looking around

| To | Trackpad (Mac) | Mouse |
|---|---|---|
| Orbit | Two fingers | Middle button drag |
| Pan | Shift + two fingers | Shift + middle button drag |
| Zoom | Pinch | Scroll wheel |

## Walking through a level

Levels are big. Walk mode is easier than orbiting.

1. Put the mouse over the 3D view.
2. Press **Shift + \`** (the key under Esc), or use **View > Navigation >
   Walk Navigation**.
3. Move the mouse to look. **W A S D** move, **E** goes up, **Q** goes down.
   Scroll to change speed. Hold **Shift** for a burst of speed.
4. Click or press **Return** to stay where you are, or **Esc** to jump back
   to where you started.

## Jumping to an object

1. Click the object in the **Outliner** (the list at the top right).
2. With the mouse over the 3D view, choose **View > Frame Selected**.

Blender's tutorials often use numpad keys (numpad **.** frames the
selection, for example). On a laptop, turn on **Edit > Preferences > Input >
Emulate Numpad** and the number row does the numpad's job. With a real
numpad, you don't need this.

## Loading a level

1. In the 3D view's sidebar (**N**), open **PD Tools > Import/Export** and
   click **Import Level**.
2. Under **BG File**, keep **ROM** and pick the level in **Level**.
3. Leave **Pads**, **Setup** and **Tiles** on unless you don't want them.
   Check that their **Level** fields agree with the one you picked.
4. Click **OK**. A progress bar shows in the panel. It takes a while.
   **Esc** stops it.

It's finished when Blender's console prints `LV_IMPORT done` followed by a
number of seconds. (On a Mac, you only see that console if you started
Blender from Terminal.)

### Levels built on another level's map

Nine levels reuse another level's map, so their own files hold almost no
geometry. The list shows both names, for example
`Maian SOS (bg_sev on bg_lue)`. The add-on loads the right map for you.
These are Maian SOS, WAR!, A51 Escape, A51 Rescue, Retaking the Institute,
Datadyne Extraction, Datadyne Defense, Mr. Blonde Revenge and Duel.

If you change **Level** in the BG File box, pick it again so the Pads and
Tiles fields update too.

### If the level looks cut off

The add-on widens the view after an import, so the far side of a level
isn't clipped. If parts of it still vanish or flicker, open the sidebar
(**N**) > **View** tab and set **Clip End** to about `200000`.

## The Python console

Some fixes ask you to paste a line of Python. That means Blender's own
console, on the **Scripting** tab at the top of the window, not Terminal.
Paste plain lines, without a `>>>` in front.
