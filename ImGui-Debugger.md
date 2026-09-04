# ImGui Debugger

Friends of Joanna adds an in-game Dear ImGui debugger on top of the upstream PC `port` renderer. It opens inside the normal game window and is intended for inspection, mod troubleshooting, and bug reports.

## Opening The Debugger

Press `F12` while the game is running.

When debugger mode is active:

- The overlay uses the same SDL/OpenGL window as the game.
- Mouse and keyboard input can be captured by ImGui.
- Controller input continues to reach the game.
- Right-click empty game space to open the panel menu.
- Panel visibility, positions, and sizes are saved to `fojo-imgui.ini` in the active save directory.

Press `F12` again to close debugger mode.

## What It Shows

| Window | Contents |
|---|---|
| `Fojo Runtime` | Stage, mode, mod, window, frame, and time state. |
| `Fojo Memory` | Emulated heap and stage-pool information. |
| `Fojo Profiler` | Frame-time graph, history, and marker timings. |
| `Fojo Stage` | Stage table, setup state, and room table. |
| `Fojo Entities` | Props and character inspectors with search and focus jumps. |
| `Fojo Assets` | Mod folders, filesystem roots, ROM/file slots, and filetable metadata. |
| `Fojo Looking At` | Prop or background surface under the player's aim. |
| `Fojo Textures` | Model texture IDs, texture maps, PNG ownership, previews, UV inspection, and comparisons. |

## Texture Troubleshooting

Use `Fojo Textures` when a model has pink, black, missing, or wrong textures. It can show:

- The model file being inspected.
- Local texture IDs found in the model display list.
- Port texture IDs assigned by the mod texture map.
- The resolved native texture or PNG override source.
- Source and rendered previews.
- UV usage for a selected texture.
- Pixel comparison against a source or pinned reference.

For mod authors, this is usually faster than guessing from screenshots. Check the model context, local ID, port ID, resolved source, and rendered output in one place.

## Asset Troubleshooting

Use `Fojo Assets` when a setup, pads file, model, or texture appears to fall back to vanilla.

Good first checks:

1. Confirm the expected mod directory is listed.
2. Confirm the file slot exists.
3. Confirm the source path or companion ROM source is correct.
4. If needed, relaunch with `PD_DEBUG_FILETABLE=1` and compare the overlay with `pd.log`.

## Safety Model

The debugger is primarily read-only. Filtering, searching, previewing, and jumping between inspector rows affects the UI only.

When editing features appear, treat them as experimental unless the release notes say otherwise. The canonical mod workflow is still to inspect runtime state, then fix source files such as `modconfig.txt`, `_filetable.json`, textures, or model files outside the game.

## Bug Reports

Useful bug reports include:

- Release version or commit.
- OS and CPU architecture.
- ROM region.
- Active mod folder list.
- `pd.log`.
- Screenshots of relevant debugger windows.

For texture bugs, include the model file, local texture ID, port texture ID, resolved source, and preview rows from `Fojo Textures`.
