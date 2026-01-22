# A1 (Unity Project)

Unity 6 project located in `A1/`. The current scripts focus on a player
controller with switchable camera modes, lighting toggles, and particle
trigger feedback.

## Requirements
- Unity 6000.0.30f1 (Unity 6) or compatible
- Unity Hub recommended

## Getting Started
1. Open Unity Hub and add the project from `A1/`.
2. Open `Assets/Scenes/SampleScene.unity`.
3. Press Play.

## Controls (SampleScene)
- Move: WASD or Arrow keys
- Look: Mouse
- Jump: Space
- Switch camera: `1` (first person), `2` (third person), `3` (top-down)
- Top-down zoom: `8` / `9` / `0`
- Flashlight: `F` toggles light, `C` toggles model (first person)
- Top-down spotlight: `F` (top-down only)
- Randomize material color: `X` (DynamicColor)

## Scripts Of Interest
- `A1/Assets/PlayerMovement.cs`: camera switching, movement, pushable objects
- `A1/Assets/ParticleTrigger.cs`: particle trigger with TMP message
- `A1/Assets/BlinkingLight.cs`: blinking light coroutine

## Project Structure
- `A1/Assets`: scenes, scripts, art packs
- `A1/Packages`: package manifest
- `A1/ProjectSettings`: Unity project settings

## Versions
- Product name: A1
- Bundle version: 0.1.0
- Render pipeline: URP (`com.unity.render-pipelines.universal` 17.0.3)
