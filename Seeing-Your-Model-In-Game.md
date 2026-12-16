# Seeing your model in game

Nobody has looked at a model made this way in game yet. These steps say
where it should show up; if you're the first to try, please report what you
see.

Before starting the game, check that you've done all three install steps:
`pdhead install`, mkfiletable, and the `modconfig.txt` block if install
printed one. See [Installing a model into a mod](Installing-A-Model-Into-A-Mod).

## Heads and bodies

Your `HeadsAndBodies` entry adds a new choice to the Combat Simulator's
character list. Pick it there. The `label` line, if you added one, is the
name shown.

To adjust size and position, change `scale` and `yoffset` in the block and
restart the game.

## Guns and hands that replace a game file

Nothing to pick: wherever the game would load the file you replaced, it
loads yours.

## Props

Props aren't enabled yet.

## After changing textures

The game keeps a PNG once it has loaded it. Restart the game after editing
one.
