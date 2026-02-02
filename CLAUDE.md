# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Asteroids is a C++17 arcade-style game built with SDL2. It's a Windows desktop application using Visual Studio 2019 (v142 toolset).

## Build System

**Visual Studio Solution:** Open `Game.sln` in Visual Studio 2019+

- **Build:** Build > Build Solution (Ctrl+Shift+B)
- **Run Game:** Set `Game` as startup project, press F5
- **Run Tests:** Set `Tests` as startup project, press F5 (uses VS Test Explorer)

**Configurations:** Debug/Release, Win32/x64

**Dependencies:** SDL2, SDL2_image, SDL2_ttf, SDL2_mixer (DLLs in Game directory)

## Testing

- Framework: Microsoft CppUnitTest
- Test file: `Tests/Tests.cpp`
- Current tests cover QuadtreeNode data structure only

## Code Architecture

### Game Loop (Game.h/cpp)
```
main.cpp → Game::init() → loop { handleEvents() → update() → render() }
```

### Core Classes
- **Object** - Base class for all game entities (position, velocity, collision rect)
- **Player** - Ship with rotation, acceleration, mouse aiming
- **Asteroid/Bullet** - Game objects extending Object

### Manager Classes
- **BulletManager** - Pool of 30 pre-allocated bullets
- **AsteroidManager** - Manages large and small asteroids
- **CollisionManager** - All collision detection logic
- **AnimationManager** - Explosion animations
- **UIManager** - Text rendering (game over, win messages)
- **SoundManager** - Sound effects

### Spatial Optimization
- **QuadtreeNode<T>** - Template-based spatial partitioning for efficient collision detection (capacity: 8 objects per node)

### Observer Pattern
Event listeners defined in `Listener.h`: `PlayerKilledListener`, `AsteroidDestroyedListener`, `BulletSpawnListener`

## Code Style

Clang-format config at `Game/.clang-format`:
- 80-column limit
- 4-space indentation
- Allman brace style
- Pointer alignment: left (`int* ptr`)

**Naming conventions:**
- Classes: PascalCase (`CollisionManager`)
- Member variables: mCamelCase (`mPosition`, `mBullets`)
- Angles stored in radians, use macros for conversion: `DEGREES_FROM_RADIANS()`, `RADIANS_FROM_DEGREES()`

## Project Structure

```
Game/
├── code/           # All C++ source and headers
├── assets/
│   ├── textures/   # PNG sprites
│   ├── sounds/     # WAV audio files
│   ├── fonts/      # TTF fonts
│   └── settings/   # settings.json (window config)
└── Game.vcxproj

Tests/
├── Tests.cpp       # Unit tests
└── Tests.vcxproj
```

## Configuration

Window settings in `Game/assets/settings/settings.json`:
```json
{"width": 800, "height": 600, "fullscreen": false}
```
