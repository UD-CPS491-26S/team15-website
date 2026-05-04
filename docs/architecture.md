# Architecture

## Architecture Overview

TurtleUp uses Godot's modular scene system. Each mini-game is built as a separate scene with its own scripts, assets, layout nodes, and mechanics. This helps the team work independently while still allowing all mini-games to connect into one full game.

The main game flow is:

```
Title Screen → Island Map → Mini-Game → Results/Completion → Island Map
```

## Main Systems

### Title Screen

The title screen is the first screen players see. It introduces the game and allows the player to begin.

### Island Map / GameMap

The island map acts as the main hub. Players use it to select mini-games and track progress.

The map is responsible for:

- Displaying available mini-games
- Showing locked or completed games
- Loading selected mini-games
- Returning players to the correct place after completion

### GameData

The `GameData` system stores information about the mini-games. The map can read from this data to display each mini-game's title, description, icon, and completion status.

Example information stored for each mini-game may include:

- Mini-game name
- Scene path
- Description
- Icon or preview image
- Lock status
- Completion status

### Mini-Game Scenes

Each mini-game is built as a self-contained scene. This helps prevent merge conflicts and keeps the project organized.

Each mini-game folder may include:

- Main scene file
- Scripts
- Sprites/assets
- UI elements
- Tutorial scene, if needed
- Audio or feedback effects, if needed

## Scene Organization

Recommended structure:

```
res://
├── scenes/
│   ├── TitleScreen/
│   ├── GameMap/
│   ├── HabitatHaven/
│   ├── SurfsUp/
│   ├── CleanMachine/
│   └── HatchlingDash/
├── scripts/
├── assets/
├── ui/
└── project.godot
```

## Integration Strategy

The project is designed so that mini-games can be developed separately and integrated through the map. This allows each team member to focus on their assigned mini-game while still connecting to the larger project.

Integration requirements:

- Each mini-game must have a scene path.
- Each mini-game must be registered in the shared game data system.
- Each mini-game must return to the map after completion.
- Each mini-game must update completion status when finished.

## Progression System

The game includes a progression system where completing one mini-game can unlock or mark progress toward the next part of the experience.

Progression may include:

- Completion flags
- Trophy awards
- Visual indicators on the island map
- Locked and unlocked states

## Design Benefits

This architecture provides several benefits:

- Team members can work independently.
- Mini-games are easier to debug.
- New mini-games can be added later.
- The map can manage progression in one central place.
- The project structure is easier to maintain.
