# Challenge 7 Bug

Imported and adapted from the upstream decomp/port documentation.

Perfect Dark's initial NTSC 1.0 release had a memory corruption bug that could crash Challenge 7 with three players. The decomp documentation explains the root cause by comparing the initial release against the fixed release.

## Short Version

During background file loading, one compressed section could be copied into a scratch area that was too small after alignment. In the unlucky Challenge 7 three-player layout, the overflow landed at the edge of the onboard memory bank and corrupted texture-related data.

The retail fix increased the extra allocation from `0x800` to `0x8000`. This did not directly correct the copy-size calculation; it moved the allocation so the overflow no longer hit live data in the dangerous case.

## Why Three Players Mattered

Additional players allocate player structures before background reset. With three players on Warehouse, the memory layout lined up so the overflowing section landed exactly where it could corrupt live data. One, two, or four players did not create the same dangerous layout.

## Friends of Joanna Relevance

This is useful background for anyone touching multiplayer memory, stage loading, or Challenge behavior. Friends of Joanna's Team Missions work increases the importance of understanding player-count-dependent allocations, but normal players do not need to do anything about this historical bug.
