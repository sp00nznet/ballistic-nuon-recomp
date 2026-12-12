# ballistic-nuon-recomp

**A static recompilation of *Ballistic* (VM Labs / Infogrames, NUON, 2000),
built on [nuonrecomp](https://github.com/sp00nznet/nuonrecomp).**

Ballistic is a marble-shooting puzzle game and the smallest retail NUON disc,
which makes it the bring-up title for the toolkit. The toolkit is a submodule;
this repo holds only what is specific to Ballistic. Same house style as the
other recomp game repos (e.g. [chipschallenge-lynx-recomp](https://github.com/sp00nznet/chipschallenge-lynx-recomp)).

> **No game data, no generated code.** Use your own disc image. It stays in
> the gitignored `game/` folder, and everything derived from it in `work/`.

## Status

**v0.1.0, pre-alpha.** The toolkit reads Ballistic's executable from the disc
(one 3.4 MB `sysram` section at 0x80010000, entry 0x80010000, inside a
1,136-byte signature wrapper) and **disassembles all of its code**: 119,525
packets, matching the SDK disassembler on every one (nuonrecomp#1). Nothing
is recompiled or running yet; function discovery and the C emitter are next
([nuonrecomp ROADMAP](nuonrecomp/ROADMAP.md)).

## Getting Started

### Quick start

1. Download this repo (Code > Download ZIP, or clone it with submodules).
2. Double-click `Setup.cmd`. It checks for CMake and offers to install it,
   builds the toolkit, asks for your Ballistic disc image (it looks in `game\`
   and Downloads first) and extracts the game's program to `work\`.
   Problems are explained in one line; details go to `setup.log`.

### Step by step

Prerequisites: Git, CMake 3.16+, Visual Studio 2022 Build Tools (C++).

1. ```
   git clone --recursive https://github.com/sp00nznet/ballistic-nuon-recomp
   cd ballistic-nuon-recomp
   ```
   Forgot `--recursive`? Run `git submodule update --init --recursive`.
2. ```
   cmake -S . -B build
   cmake --build build --config Release
   ```
3. Put your disc image at `game\Ballistic (USA, Europe).iso`, then:
   ```
   build\nuonrecomp\Release\mperecomp.exe extract "game\Ballistic (USA, Europe).iso" work\ballistic.cof
   ```
   Expected: `wrote work\ballistic.cof (3561394 bytes, entry 0x80010000)`.
   (With Ninja the exe is at `build\nuonrecomp\mperecomp.exe`.)

## Usage

`mperecomp info work\ballistic.cof` describes the program. Recompiling and
running come with the next toolkit milestones.

## Building from source

Step by step, above.

## License

MIT, see [LICENSE](LICENSE). Ballistic is the property of its rights holders;
nothing from the disc is in this repo.
