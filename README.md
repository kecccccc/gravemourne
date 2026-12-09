# Gravemourne

A 2D souls-like pixel art action platformer made in **Godot 4.6**.

> Once a thriving town, Gravemourne fell silent when darkness crept from beneath the earth. The dead rose. The living fled.
> You are a hunter, drawn here by whispers of something ancient. Find the source. End it. Or join the graves.

![Main menu](screenshots/main_menu.png)

## Screenshots

<p align="center">
  <img src="screenshots/level_1.png" alt="Level 1" width="49%">
  <img src="screenshots/attack.png" alt="Combat" width="49%">
</p>
<p align="center">
  <img src="screenshots/mini_boss.png" alt="Mini boss" width="49%">
  <img src="screenshots/final_boss.png" alt="Final boss" width="49%">
</p>

## Features

- **Three hand-built levels**: a graveyard town, connected by doors. Some doors are locked until you find the key.
- **Souls-like combat**: 10 HP, every hit hurts, and death sends you back to the start of the level.
- **Double jump** and a melee attack.
- **Enemies**
  - Flying skeletons that patrol the skies
  - Demons that fire projectiles
  - The Executioner and a giant skeleton that chase you down. The skeleton **enrages** below half health, getting faster and attacking more often.
- **Final boss** with 20 HP, melee attacks and a spell that opens a portal above your head
- Health potions, an animated health bar, a death screen with fade-out, a story intro and an ending screen
- Gothic UI using the Cinzel, Cinzel Decorative and Almendra fonts

## Controls

| Action   | Keys                 |
|----------|----------------------|
| Move     | `A` / `D` or `←` / `→` |
| Jump     | `Space` (press twice to double jump) |
| Attack   | `K` or left mouse button |
| Interact | `E` |

## Running the project

1. Install [Godot 4.6](https://godotengine.org/download) (standard version, not .NET).
2. Clone this repository:
   ```bash
   git clone https://github.com/kecccccc/gravemourne.git
   ```
3. Open Godot, click **Import**, and select `project.godot`.
4. Press **F5** to play.

## Project structure

```
MC/          player scene and script
scripts/     enemies, boss, doors, key, potion, portal, game manager
levels/      level scenes, HUD, kill zone, shared tileset
scenes/      pickups, projectile, portal, ending
assets/      sprites, tilesets, fonts, sounds
```

## Credits

Art and sound assets belong to their original creators (itch.io and freesound asset packs).

Made by Marko Mićović as a project for the Faculty of Technical Sciences in Čačak.
