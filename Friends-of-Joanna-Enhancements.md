# Friends of Joanna Enhancements

Friends of Joanna is documented here as a set of additions on top of the upstream Perfect Dark PC port and decomp baseline: PC-port behavior comes from the upstream `port` branch, and original game/content behavior comes from upstream `master`. When this wiki says "Friends of Joanna", it means behavior added by this fork beyond that `port`/`master` baseline.

## What Stays From Port/Master

The normal renderer, input layer, ROM loading expectations, save data concepts, mission scripts, file formats, and most menu behavior are inherited from the upstream PC port and the upstream decomp. Players should assume standard Perfect Dark PC port behavior unless a Friends of Joanna page calls out an enhancement.

## Player-Facing Enhancements

### Team Missions

Team Missions extends co-operative and counter-operative play to a 2 to 4 player local mission setup. Each slot can be assigned as `Operative`, `Co-Operative`, `Counter-Operative`, or `Disabled`. The mode adds mission options for lives, friendly fire, AI tuning, per-player handicaps, profiles, and operative model selection.

See [Team-Missions.md](Team-Missions.md).

### Extended INI and Profiles

Friends of Joanna extends `pd.ini` with boot selectors and profile-backed player preferences. This emulates the Xbox Live Arcade-style experience where settings are associated with an MP profile and follow that profile across Combat Simulator, solo, and Team Missions instead of living only in one temporary menu session. Players can auto-load a profile or game file and persist Team Missions options such as selected operative model, lives display, mission timer display, and handicap.

See [Extended-INI-System.md](Extended-INI-System.md).

### In-Game ImGui Debugger

The port includes a Dear ImGui debugger inside the existing game window. It is mainly read-only and helps inspect runtime state, loaded mods, memory, stage data, props, characters, filetable entries, texture routing, and frame timing.

See [ImGui-Debugger.md](ImGui-Debugger.md).

## Modder-Facing Enhancements

### Folder-Based Modloader

Friends of Joanna loads a launch-time list of mod folders. That list is either the port's hardcoded/default mod directory list or the explicit `--moddir` arguments supplied by a launcher or advanced user. It is not an in-game pool of mod directories. In the standard basedir, no explicit `--moddir` is required for normal play because the default points at `data/mods/mod_fojo`.

The v4 modloader style is based on per-mod filetable fragments. Each mod can ship its own `filetable.dat` beside `modconfig.txt`, and the runtime overlays those fragments on top of the global filetable.

See [Modloader-Workflow.md](Modloader-Workflow.md).

### `modconfig.txt` Extensions

Each mod folder can ship a `modconfig.txt` that declares mod metadata, heads and bodies, multiplayer heads and bodies, arenas, stage overrides, model states, explosion types, and texture surface metadata.

See [Modconfig-Extensions.md](Modconfig-Extensions.md).

### Modloader Tools

The `pdt` tools and companion utilities build filetable fragments, merge release filetables, convert textures, inspect ROMs, compare ROMs, and rebuild head/body tables.

See [Modloader-Tool-Usage.md](Modloader-Tool-Usage.md).

## Audience Split

Players usually install a complete release, provide the required `.z64` ROM, and keep the supplied `data/mods` layout intact. They should not need to rebuild `filetable.dat`, edit manifests, or run modding tools.

Mod authors own the source side: `modconfig.txt`, `<mod>_filetable.json`, `<mod>_texmap.json`, `files/`, `textures/`, and `ext_tex/`. They are responsible for shipping the built runtime artifacts players need, especially `filetable.dat` and any generated head/body tables.
