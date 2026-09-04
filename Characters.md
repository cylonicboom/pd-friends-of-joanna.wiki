# Characters

Imported and adapted from the upstream decomp/port documentation.

A chr is the game engine's character structure. Chrs represent more than visible people.

The game allocates chr structs for:

- Human guards and allies.
- Maians.
- Skedar.
- Players such as Joanna, Velvet, co-operative players, and counter-operative players.
- Multiplayer simulants.
- The eyespy.
- Background and environmental AI lists.

Background and environmental chrs are not visible characters. They exist so stage-wide AI logic has a chr-like structure to store state in.

## `g_ChrSlots`

`g_ChrSlots` stores normal chr structs for visible or gameplay characters. Its size is chosen when the stage loads and does not change until the stage unloads.

The allocation is based on:

- Chrs placed by the setup file.
- Player chr requirements.
- Co-operative, co-op buddy, or counter-operative requirements.
- Spare slots for runtime spawning.

Free slots have `chrnum == -1`. Chrs cannot spawn when no free slots remain.

## `g_Chrnums` and `g_ChrIndexes`

These arrays let the engine resolve a chr number to a chr struct quickly.

- `g_Chrnums` stores active chr numbers in ascending order.
- `g_ChrIndexes` mirrors that order and stores the slot index in `g_ChrSlots`.

To resolve a chr number, the game searches `g_Chrnums`, then uses the same index in `g_ChrIndexes` to find the actual chr slot.

## `g_BgChrs`

`g_BgChrs` stores background and environmental chrs. Its size is determined when the stage loads.

The allocation is based on:

- Background AI lists in the setup file.
- Environmental AI lists in the setup file.
- One reserved slot.

These slots are not used like normal visible chr slots.

## Chr Numbers

Chr numbers are signed shorts. Negative values mean the slot is free.

| Range | Meaning |
|---|---|
| `0` to `3999` | Manual allocation, mostly placed guards. |
| `4000` to `4899` | Background chrs. |
| `4900` | Reserved background chr. |
| `5000` to `32767` | Automatic allocation. |

Automatic chr numbers increase over time. If the counter wraps, the game checks for an unused number before assigning it.

## Friends of Joanna Notes

Team Missions increases the number of player-controlled chrs that scripts and systems may need to consider. Mod authors writing stage logic should be careful with assumptions that only one operative, one co-operative player, or one counter-operative player exists.
