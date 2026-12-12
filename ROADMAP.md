# Roadmap

1. Disassemble Ballistic's `sysram` once nuonrecomp has a decoder; score it
   against the SDK disassembler oracle across the whole section.
2. Discover functions and recompile them to C in `generated/` (gitignored).
3. A host that loads `nuon.dat` from the user's disc and runs the game.
4. Title screen, then attract mode, then play.

Out of scope: distributing any game data or generated code.
