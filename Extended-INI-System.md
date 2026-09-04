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

## Team Missions Interaction

Team Missions uses extended profile settings for each local player. A profile can remember its name, selected operative model, handicap, lives display preference, and mission timer display preference. Those same profile-backed settings can also apply when the player returns to Combat Simulator or solo-facing menus that expose the same options.

See [Team-Missions.md](Team-Missions.md).

## Troubleshooting

1. Check `pd.log` for the active `base dir` and `save dir`.
2. Edit the `pd.ini` in that active location.
3. Confirm the named profile or reality file already exists in-game.
4. Restart after changing boot selectors.
5. Load or save an MP profile once so profile-backed `MpPlayer.<serial>-<fileid>` keys can be created.
