# Roadmap

1. ~~Disassemble Ballistic's `sysram`; score it against the SDK oracle.~~
   Done: 100% of code packets (nuonrecomp#1). Code runs from 0x80010000 to
   about 0x800772b8; data follows.
2. ~~Discover functions and recompile them to C at build time.~~ Done.
3. ~~A host that loads `nuon.dat` from the user's disc and runs the game.~~
4. ~~Title screen, menus, play.~~ Level 1 plays.
5. ~~Ball colours, HUD text.~~ Done (nuonrecomp#8).
6. Audio.

Out of scope: distributing any game data or generated code.
