# AI Lists

Imported and adapted from the upstream decomp/port documentation.

AI lists are responsible for character programming and much of the logic used in each stage. Without AI lists, guards would not talk, move, patrol, attack, or react to the player.

Each character has an AI list assigned to it. An AI list is a command list interpreted by the game engine. Commands can move a character to a room, make a character shoot, display dialogue, test conditions, or jump to another part of the list.

Some AI lists are assigned to objects, such as hoverbots or vehicles. Other AI lists run automatically for level-wide logic without being attached to a visible character.

## IDs and Naming

Every AI list has a unique ID. The ID determines whether it is global, stage-local, cutscene-only, background logic, or environmental logic.

| Range | Type | Behavior |
|---|---|---|
| `00xx` | Global AI lists | Reusable lists for common behavior such as combat, patrol, or idle actions. |
| `04xx` except `0400` | Character AI lists | Stage-specific lists assigned to characters or called by other lists. |
| `0cxx` | Cutscene AI lists | Automatically started by the cinema menu for intro, middle, or outro cutscenes. |
| `10xx` | Background AI lists | Automatically started during gameplay for broad stage logic. |
| `14xx` | Environmental AI lists | Automatically started for gameplay and cutscenes, often for lighting or portals. |

Global lists commonly use names such as `GAILIST_ALERTED`. Stage-local lists commonly use names such as `AILIST_SCIENTIST`.

## Yielding

AI lists are cooperative scripts. Any loop must yield so the engine can continue rendering frames and updating other characters. A loop without a yield can soft-lock the game.

Useful macro concepts:

- `beginloop`: label plus yield.
- `endloop`: jump back to the first matching loop label.
- `reloop`: another readable jump back to the top of a loop.

## Labels and Branching

AI lists do not have normal C-style `if` or `while` statements. They use labels and conditional jumps:

- Labels mark destinations.
- Goto-next jumps to the next label with a matching ID.
- Goto-first jumps to the first matching label, usually for loops.
- If commands test a condition and branch on success.
- Try commands attempt an action and branch if it succeeds.

## Friends of Joanna Notes

Team Missions expands the number and role of possible player-controlled characters. Any AI command that refers to `CHR_BOND`, `CHR_COOP`, `CHR_ANTI`, or `CHR_P1P2` may need special handling so scripts operate on the correct operative, co-operative players, counter-operative players, or all mission-side players.

See [Team-Missions.md](Team-Missions.md) for player-facing behavior.
