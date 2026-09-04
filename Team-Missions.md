# Team Missions

Team Missions is Friends of Joanna's 2 to 4 player local mission mode. It extends the upstream `port`/`master` co-operative and counter-operative baseline with a shared setup flow, player roles, persistent operative models, lives options, and per-player tuning.

## Setup Flow

From `Team Missions Setup`, configure:

| Menu | Purpose |
|---|---|
| `Mission Select` | Choose the mission. |
| `Mission Options` | Set friendly fire, difficulty, lives, AI sliders, and handicaps. |
| `Operative Profile` | Load or save each player's MP profile. |
| `Operative Model` | Choose each player's mission character model. |
| `Player Roles` | Assign each slot as operative, co-operative, counter-operative, or disabled. |
| `Start Mission` | Begin the mission. |

If no valid mission is selected, Team Missions falls back to Defection. CI Training and Duel are not valid Team Missions stages.

## Player Roles

| Role | Meaning |
|---|---|
| `Operative` | Main mission-side player. Player 1 is normally the operative anchor. |
| `Co-Operative` | Allied player working toward the mission objectives. |
| `Counter-Operative` | Opposing player placed against the mission team. |
| `Disabled` | Slot is unused. |

Mixing co-operative and counter-operative roles in one Team Mission is marked experimental in the menu. It may work, but it is the least mature path and should be called out in bug reports.

## Operative Models

Team Missions can offer built-in and mod-provided operative models, including:

- Joanna Dark
- Velvet Dark
- Mikado Dark, when the required source content is mounted
- Poplin Dark
- Calico Dark
- The player's Combat Simulator profile head, converted to a compatible mission head when needed

The selected model is stored in the player's extended profile as `TeamAgentIndex`.

## Profiles

Each player can use an MP profile. Friends of Joanna extends those profiles with Team Missions data such as selected operative model, handicap, lives display, and mission time display.

See [Extended-INI-System.md](Extended-INI-System.md).

## Lives and Respawns

| Lives Setting | Behavior |
|---|---|
| `Unlimited` | Allied players can respawn without consuming lives. |
| `Standard FoJ` | Uses the shared-health style behavior from the earlier co-op implementation. |
| `1` to `100 Lives` | Each allied player has counted lives. The mission fails only when all allied players are dead or out of lives. |

In lives modes other than `Standard FoJ`, respawning restores full health and clears shield. Counter-operative players are not counted as allies for mission-failure checks.

## Difficulty, Handicaps, and Friendly Fire

Team Missions exposes mission tuning through:

- `AI Health`
- `AI Damage`
- `AI Accuracy`
- Per-player handicaps
- `Friendly Fire`

Per-player handicap values are profile-backed. Friendly fire controls whether allied players can damage each other.

## Current Status

The 2 to 4 player mode is intended to be completable with any surviving allied operative. AI-controlled co-op buddies are currently removed. Some graphics, gameplay, and mixed-role edge cases may still have issues.

For a useful bug report, include the mission, player roles, lives setting, active mod folders, `pd.log`, and whether the problem happens again after restarting the mission.
