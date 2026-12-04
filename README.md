# BattleArena

**A C++ programming adventure**
Created by Douglas Atkinson · © 2026 Douglas Atkinson

BattleArena is a small, turn-based fantasy combat game and an educational C++ project. Play as **Bob**, a knight facing four monsters: **Grub** the Goblin, **Brak** the Ogre, **Bones** the Skeleton, and **Squeak** the Bat.

The project began as a classroom demonstration of object-oriented programming. It later inspired the fictional rock band **Bob and the Monsters** and their debut album, *Git Happens*.

## Play the game (Windows x64)

Download the latest packaged Windows release from [GitHub Releases](https://github.com/douglas-atkinson/BattleArena/releases). Extract the **entire** ZIP archive, then double-click **`BattleArenaGUI.exe`**. Keep the `assets/` folder alongside the executable.

The release does not require Visual Studio, CMake, or a separate SFML installation. For the player-focused instructions included in the download, see [`packaging/README.md`](packaging/README.md).

### Controls

| Input | Action |
| --- | --- |
| `W`, `A`, `S`, `D` | Enter movement directions (several can be combined, within Bob's speed limit) |
| `R` | Rest |
| `F` | Fight |
| `Enter` | Submit a command |
| `Backspace` | Edit a command |
| `Escape` | Close the game |
| Mouse | Inspect characters and scroll the combat log |
| `F8` | Save the combat log as a text file in **Documents/BattleArena/BattleLogs** |

## For developers and students

BattleArena demonstrates C++20 class design, inheritance and polymorphism, a separation between game rules and presentation, and automated testing. The console and graphical versions use the **same core game model**; SFML is used only in the graphical presentation.

### Repository layout

```text
BattleArena/             C++ game model and console entry point
BattleArenaGUI/
  src/                  SFML graphical presentation
  assets/               Game assets, including the Tuffy font
  tests/                Automated tests
packaging/
  README.md             Player instructions used in the Windows ZIP
  THIRD_PARTY_NOTICES.md
  THIRD_PARTY_LICENSES/  Bundled dependency licenses
CMakeLists.txt           Unified CMake build and CPack release rules
CMakePresets.json        x64 Debug and Release configurations
LICENSE.txt             MIT license for BattleArena
```

### Building from source

**Requirements:** A C++20-capable MSVC toolchain (for example, Visual Studio 2026 with the Desktop development with C++ workload), CMake 3.28 or newer, Ninja, and Git/network access for the initial SFML source download. The CMake project fetches **SFML 3.1.0** automatically.

In Visual Studio, open the repository as a **folder** (not `BattleArena.sln`), select the `x64-release` CMake configuration, and build **BattleArenaGUI**. The classic `.sln` is for the separate console project.

Alternatively, from the repository root in an **x64 Visual Studio Developer Command Prompt**:

```bat
cmake --preset x64-release
cmake --build --preset x64-release
ctest --preset x64-release --output-on-failure
```

The graphical executable and its copied `assets/` folder are generated under `out/build/x64-release/bin/`. The two CTest tests are `LogScrollTests` and `TurnFlowTests`.

### Creating a Windows ZIP release

After a successful Release build and tests, run:

```bat
cpack --config out/build/x64-release/CPackConfig.cmake -G ZIP -B out/build/x64-release
```

This creates `out/build/x64-release/BattleArena-v1.0-Windows-x64.zip` for version 1.0, containing the graphical executable, game assets, player README, MIT license, and third-party notices/licenses. Build and test executables other than `BattleArenaGUI.exe` are not distributed.

## Artwork, AI assistance, and licenses

Character artwork and visual designs were developed with generative AI assistance; creative direction, selection, refinement, and integration were part of the development process.

BattleArena's own source code is released under the **MIT License**. See [`LICENSE.txt`](LICENSE.txt). Open-source dependencies are acknowledged in [`packaging/THIRD_PARTY_NOTICES.md`](packaging/THIRD_PARTY_NOTICES.md), with their license texts in [`packaging/THIRD_PARTY_LICENSES/`](packaging/THIRD_PARTY_LICENSES/). The bundled Tuffy font has its own notice in `BattleArenaGUI/assets/fonts/tuffy-LICENSE.txt`.

## The music

Meet Bob and the Monsters and hear *Git Happens*, the album that grew out of the game: **https://dougatkinson.org/git-happens/**
