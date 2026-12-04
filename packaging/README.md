# BattleArena v1.0 — Player Guide

A small, turn-based fantasy combat game by Douglas Atkinson.

Help **Bob the Knight** survive a battle against **Grub the Goblin**, **Brak the Ogre**, **Bones the Skeleton**, and **Squeak the Bat**. Each encounter can play out differently—Bob does not always win!

## Install and play

1. On a **64-bit Windows** computer, extract the *entire* `BattleArena-v1.0-Windows-x64.zip` archive to a folder of your choice.
2. Open that extracted folder and double-click **`BattleArenaGUI.exe`**.
3. Play! No installer, Visual Studio, CMake, or separate SFML setup is required.

**Important:** Keep the `assets/` folder next to `BattleArenaGUI.exe`. Do not try to run the game directly from inside the ZIP.

## Controls

| Input | What it does |
| --- | --- |
| `W`, `A`, `S`, `D` | Enter movement directions; you can type a sequence within Bob's speed limit |
| `R` | Rest |
| `F` | Fight |
| `Enter` | Submit the current command and play the next round |
| `Backspace` | Remove the last command character |
| `Escape` | Exit |
| Mouse | Inspect combatants; scroll through the combat log |
| `F8` | Export the combat log to a text file |

Combat logs are saved under your Windows **Documents/BattleArena/BattleLogs** folder (including when Documents is redirected to OneDrive).

## Source code and credits

BattleArena was originally created as an educational C++ object-oriented programming demonstration. Its source is available at:

https://github.com/douglas-atkinson/BattleArena

The game is licensed under the MIT License; see `LICENSE.txt`. Notices and full third-party licenses are included in `THIRD_PARTY_NOTICES.md`, `THIRD_PARTY_LICENSES/`, and `assets/fonts/tuffy-LICENSE.txt`.

## The music

BattleArena inspired the fictional band **Bob and the Monsters** and their debut album, *Git Happens*:

https://dougatkinson.org/git-happens/
