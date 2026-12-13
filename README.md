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

**v0.2.0, pre-alpha. Playable.** Ballistic recompiles to C at build time
(1,419 functions in 187 units: the program on MPE 3, plus the resident loop,
overlays and rasteriser variants it copies to MPEs 1 and 2) and runs from
your disc image. It shows the title, the menus and Panic Mode, and plays
level 1 with the keyboard.

Not yet: audio; copies of a glass-sphere sprite stay on screen in play.
Needs nuonrecomp#5-#9 (open); the submodule points at #9.

## Screenshots

![Ballistic recompiled: title and menus](docs/img/hero.gif)

![Title](docs/img/title.png) ![Panic Mode, level 1](docs/img/level1.png)

## Getting Started

### Quick start

1. Download this repo (Code > Download ZIP, or clone it with submodules).
2. Double-click `Setup.cmd`. It checks for CMake and offers to install it,
   builds the toolkit, asks for your Ballistic disc image (it looks in `game\`
   and Downloads first), extracts the game's program to `work\`, recompiles
   it and starts the game.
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
4. Configure again so CMake sees the program, and build the game:
   ```
   cmake -S . -B build
   cmake --build build --config Release
   build\Release\ballistic.exe "game\Ballistic (USA, Europe).iso"
   ```

## Usage

```
build\Release\ballistic.exe "game\Ballistic (USA, Europe).iso"
```

| Key | Button |
|---|---|
| Enter or Space | Start |
| X / Z | A (fire) / B |
| arrows | d-pad |
| Q / E | L / R |

The window has to have focus. `MPE_HEADLESS=1`, `MPE_SHOT=f.bmp` and
`MPE_PAD` (scripted buttons) are described in
[the toolkit's RUNTIME.md](nuonrecomp/docs/RUNTIME.md).

## Building from source

Step by step, above.

## License

MIT, see [LICENSE](LICENSE). Ballistic is the property of its rights holders;
nothing from the disc is in this repo.
