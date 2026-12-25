# DungeonMania — Java game engine

[Project overview](https://ammarhannun.github.io/projects/dungeonmania.html) · [Portfolio](https://ammarhannun.github.io/)

A source-code snapshot from a collaborative university dungeon-crawler project. The repository name is historical; the code implements DungeonMania game mechanics.

## Engineering work

- Strategy classes for hostile, allied, random, fleeing and invincible enemy movement.
- An entity factory for creating game objects.
- Battle resolution, inventory, crafting recipes, potions and equipment durability.
- Blue, green and red slime behaviours and absorption rules.
- A controller coordinating dungeon creation, player actions and game state.

The original project used Java, object-oriented design, SOLID principles and JUnit. The portfolio page describes my contributions.

## Snapshot limitations

The Java files are stored at the repository root while retaining their original package declarations. This snapshot does **not** include all original supporting packages, maps, configurations, resources, build files or JUnit tests. For example, `Game.java` imports `dungeonmania.map.GameMap` and `dungeonmania.goals.Goal`, which are absent here.

This repository is useful for reviewing the published implementations; it is not currently a complete runnable game. Reproducing the original application requires the original supporting project files. No replacement code or test results are implied.
