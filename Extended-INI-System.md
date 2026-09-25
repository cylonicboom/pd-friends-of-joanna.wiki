# Extended INI System

Friends of Joanna extends the upstream PC-port `pd.ini` system with boot selectors and per-profile settings. These settings sit on top of the normal `port`/`master` behavior rather than replacing it.

The goal is to emulate the Xbox Live Arcade-style profile experience: settings belong to an MP profile, and the same profile-backed preferences can persist across Combat Simulator, solo play, and Team Missions. The extended INI system is what lets Friends of Joanna keep those profile settings outside the original save-file limits.

## Active `pd.ini`

On macOS and Linux, Friends of Joanna prefers a `pd.ini` next to the executable or basedir bundle when present, then `./pd.ini`, then the platform save/config directory.

In the standard workspace and release layout, check this file first:

```text
pd-fojo-basedir/pd.ini
```

If a setting appears ignored, check `pd.log` for the active `base dir` and `save dir`.

## Global Boot Selectors

Global settings live under `[Game]`.

```ini
[Game]
DefaultProfile=catherine
DefaultReality=catherine
```

### `DefaultProfile`

`DefaultProfile` tries to load an existing MP player/profile file for player 1 at boot. If the name is empty or not found, the normal profile selection menu appears.

### `DefaultReality`

`DefaultReality` tries to load an existing single-player game/reality file at the CI Training file-select step. If it succeeds, the later Perfect Menu is skipped for that auto-load path. If the name is empty or not found, the normal reality selection appears.

### Boot Selector Notes

- Names are matched case-insensitively.
- Trailing whitespace in decoded save names is ignored.
- `DefaultProfile` targets MP player/profile files.
- `DefaultReality` targets game/reality files.
- `SkipIntro=1` can bypass the normal title profile moment, so test boot automation with the same launch settings you plan to ship.

## Extended MP Profile Settings

Friends of Joanna stores extra settings per MP profile. Stable profile-backed sections use the save file's device serial and file ID:

```ini
[MpPlayer.12345678-9]
Handicap=128
ShowLives=1
TeamAgentIndex=2
ShowMissionTime=1
```

Fallback sections such as `MpPlayer.Player1` can be used before a profile has a stable save identity, but real profile-backed sections are preferred once profiles exist.

## Supported Keys

| Key | Range | Meaning |
|---|---:|---|
| `Handicap` | `0` to `255` | Player handicap. `128` is normal. |
| `ShowLives` | `0` or `1` | Show Team Missions lives on the HUD when lives are enabled. |
| `TeamAgentIndex` | `-1` to `10` | Remember the selected Team Missions operative model. |
| `ShowMissionTime` | `0` or `1` | Show mission time where supported. |

Menus update these values during normal play. Hand-editing is mostly useful for release defaults, testing, or recovery. The important user-facing idea is that a player profile carries its preferences with it instead of forcing the player to rebuild the same setup in every mode.

## Saved Combat Simulator Setups

A saved setup (`mpsetups.bin`) records its level and each simulant's head and body as small numbers. For anything a mod added, those numbers are allocations the loader hands out at boot and they can differ from one install to the next, so every setup also carries a guid and `pd.ini` keeps a section for it with the same things by name:

```ini
[MpSetup.1d6a9f03]
stage=gex_arec
bot0head=head_mikado
bot0body=
bot1head=
...
```

`stage` is the level's own name from its `stage "..."` block; `botNhead` / `botNbody` are head and body `name`s from `HeadsAndBodies`. An empty value means the setup uses a base-game level or face, and the saved number is used as-is.

When a setup loads, a name wins over the number whenever a mounted mod declares it. A name that no mounted mod declares means the mod is not installed, and the setup falls back to the default arena or default face rather than loading whatever happens to hold that number now; the log names the setup and the missing name.

Setups saved before this existed get a guid the first time the file is read, and their names are filled in the first time each setup is loaded. `--mpsetup-probe` loads the file after the mods are mounted, applies every setup, prints what each resolved to, and exits without touching `pd.ini`.

## Mod Mission Progress

The game file has room for exactly the 21 campaign missions the base game ships, so a mission a mod adds keeps its best times and coop pips in `pd.ini`, per reality:

```ini
[Solo.1aba-10.mod_example.5e]
t0=0
c0=0
t1=123
c1=0
t2=0
c2=1
```

The section is the reality's save identity, the mod's directory name and the stage number; `tN` is the best time in seconds per difficulty (0 = not done) and `cN` whether coop has been completed. It is bound when that reality is selected, for every stage block that says `kind solo` or `kind both`. A section for a reality or a mod that is not loaded is written back untouched.

## Keys Nothing Owns Yet

Any key in `pd.ini` that no running code has claimed keeps its value across a save. That is what lets a profile, a saved setup or a mod mission that is absent this session come back intact - and it means a stale key never goes away on its own; the code that owns it drops it deliberately (the slot tables do this for claim spellings).

## Team Missions Interaction

Team Missions uses extended profile settings for each local player. A profile can remember its name, selected operative model, handicap, lives display preference, and mission timer display preference. Those same profile-backed settings can also apply when the player returns to Combat Simulator or solo-facing menus that expose the same options.

See [Team Missions](Team-Missions).

## Troubleshooting

1. Check `pd.log` for the active `base dir` and `save dir`.
2. Edit the `pd.ini` in that active location.
3. Confirm the named profile or reality file already exists in-game.
4. Restart after changing boot selectors.
5. Load or save an MP profile once so profile-backed `MpPlayer.<serial>-<fileid>` keys can be created.
