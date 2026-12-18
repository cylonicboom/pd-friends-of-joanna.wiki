# Troubleshooting

Problems seen while building the art round trip, and their fixes. Several
were bugs fixed in the fork; if you see one of those, update the add-on
([Updating](Setting-Up-Blender-And-The-Add-on#updating)), then restart
Blender.

## In Blender

| What you see | Why | Fix |
|---|---|---|
| The model is plain grey | Blender is in Solid shading | Switch to **Material Preview** (**Z** menu, or the sphere buttons at the top right) |
| Some textures are a grid pattern | The add-on couldn't find that texture's PNG, or no ROM is set | Set the ROM in the add-on settings; for a mod file, check `<mod>/ext_tex/<ModelName>/`. The grid still exports at the right size |
| `KeyError: 318` on level import | The ROM in the add-on settings isn't the one Friends of Joanna uses | Point **Rom Path** at the ROM in `basedir/data/` |
| `OverflowError` mentioning `int16` while importing tiles | An old add-on with a newer numpy | Update the add-on |
| A level looks cut off, or surfaces flicker | The view's clip distance is too short | Update the add-on, or set **Clip End** to about `200000` (sidebar **N** > **View**) |
| Only props show for a level | The level is built on another level's map, and the add-on is old | Update the add-on. See [Getting around](Getting-Around-In-Blender#levels-built-on-another-levels-map) |
| `KeyError: 0` importing a head | An old add-on | Update the add-on |
| Export stops with "Not all vertices are assigned a matrix" | New vertices have no matrix | Assign one: [Rules for the mesh](Making-A-Model-From-A-Template#rules-for-the-mesh) |
| Export says "Model not exported:" | The rest of the message says why | Fix what it names. The full error is in Blender's console |
| **Install from Disk** says "is a directory" | It wants a zip, not a folder | Pick the release zip itself, not an unzipped folder: [Setting up](Setting-Up-Blender-And-The-Add-on#1-install-the-add-on) |
| `No module named 'pd_blendtools'` when ticking the add-on | The wrong zip: **Code > Download ZIP**, or an old one | Remove it, then install `pd_blendtools_<version>.zip` from the fork's [Releases](https://github.com/cylonicboom/pd_blendtools/releases): [Setting up](Setting-Up-Blender-And-The-Add-on#1-install-the-add-on) |

## Installing

| What you see | Why | Fix |
|---|---|---|
| `pdhead install` refuses the name | The name doesn't start with `C`, `G` or `P` | Rename it; the game only loads PNGs for those |
| "a gun goes in by taking over the game's own file" | Guns need `--replaces` | Add `--replaces <GameFileZ>` |
| "... is not a file in the game" | The `--replaces` name is wrong | Check the spelling and case; it ends in `Z` |
| The model is missing in game | The filetable wasn't rebuilt, or the modconfig block is broken | Rerun mkfiletable; check the braces in `modconfig.txt`. A broken block stops everything after it from loading |
| A PNG change doesn't show | The game keeps PNGs it has loaded | Restart the game |
| A browser saved a file as `name.data` | The browser renamed the download | Rename it to the real file name before using it |

## Applying patches with git am

If you're applying fork patches by hand and `git am` says "sha1 information
is lacking" or "does not match index", an earlier patch was applied but not
committed. Run `git stash`, then apply the patches again, in order.
