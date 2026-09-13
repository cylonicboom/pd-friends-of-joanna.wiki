# Spawn Pad Crash

A stage that reaches the player-placement code with no spawn pads crashed the
game. On Windows this showed up as an access violation on entering the Combat
Simulator; it was reported against 0.3.1.1 and fixed for 0.4.0.

If you are hitting this on a build older than 0.4.0, there is nothing to
configure around it — update.

## Short Version

`g_SpawnPoints` is filled from exactly one place: the `INTROCMD_SPAWN` entries
in a stage's setup intro list. Nothing else writes it. A stage whose intro list
has none leaves `g_NumSpawnPoints` at zero, which means there is no spawn data
at all for that stage.

`playerReset` handles that by skipping the block that chooses a spawn location —
but it then passes the room list from that block to the collision code anyway.
The room list is a local array that was never initialised, so the collision code
walked whatever happened to be on the stack and used it to index the stage's
room table. The read lands wherever those numbers point, which is usually
nowhere valid, and the process dies.

## Why Windows and Not Linux

It is the same defect on both. Uninitialised stack is uninitialised everywhere;
what differs is what the compiler happens to leave sitting in those bytes. The
MinGW build's frame layout left values that indexed far enough out to fault,
while the Linux build's happened to survive. A platform that does not crash here
is getting away with it, not doing something different.

This is worth remembering generally: "works on Linux" is not evidence that a
stack-initialisation bug is fixed.

## The Signed Comparison

The collision code's only sanity check on a room number was `roomnum <
g_TileNumRooms`. Room numbers are signed 16-bit and the room count is a signed
32-bit integer, so that comparison has an upper bound and no lower one. A
negative room number passed the check and indexed *before* the room table. Seven
places in `collision.c` had the same test.

That is now a `ROOM_IN_RANGE` macro that checks both ends. It is defence in
depth rather than the fix — the bad numbers came from the caller — but it turns
a whole class of caller mistake from a wild read into a skipped room.

## What Else Was In The Same Path

Two more ways the no-spawn-pad case went wrong, neither of which produced the
reported crash but both of which were reachable:

- `playerStartNewLife` has the same uninitialised room array and no check at
  all before using it, so a respawn took the same route as a fresh spawn.
- `playerChooseSpawnLocation` ends with a random pick over the full pad list.
  With an empty list that is a modulo by zero, which is its own crash on most
  platforms.
- The collector that fills `g_SpawnPoints` had no bounds check against the
  array's 24 entries, so a setup with more spawn commands than that would have
  written past it.

## Friends of Joanna Relevance

All of this is vanilla decomp code — nothing in the fork appears anywhere on the
stack, and the fixes are candidates for upstream. The fixes sit under `AVOID_UB`,
which the PC port defines by default, so a build that deliberately reproduces
N64 behaviour still gets the original comparisons.

The reason it matters here is that custom stages are exactly the case that trips
it. A stage assembled without spawn commands in its setup is not doing anything
illegal — it just had no safe path through player placement.
