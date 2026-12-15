# ObstacleAssault (`ObstacleAssault_Complete`)

- **Unreal Engine Version:** `5.6`
- **Project File:** `ObstacleAssault.uproject`
- **Default Map:** `/Game/MyStuff/MainLevel`
- **Enabled Plugins:** `ModelingToolsEditorMode`, `StateTree`, `GameplayStateTree`

## Overview
A third-person 3D platformer / obstacle course game in Unreal Engine 5.6. Players navigate moving and rotating platforms (`AMovingPlatform`) across stylized environments. This `_Complete` version includes the `Asian_Village`, `Construction_VOL1`, and `Survival_Character` asset packs in addition to the UE 5.6 template variants.

## C++ Architecture (`Source/ObstacleAssault/`)
- **Gameplay:**
  - `AMovingPlatform` (`AActor`) — Handles linear oscillation (`MovePlatform`, `GetDistanceMoved`) and continuous rotation (`RotatePlatform`) with configurable velocity and distance properties.
- **Player & Core:**
  - `AObstacleAssaultCharacter` — Third-person Enhanced Input movement (`Move`, `Look`).
  - `AObstacleAssaultPlayerController`, `AObstacleAssaultGameMode`
- **Included Template Variants:** `Variant_Combat`, `Variant_Platforming`, `Variant_SideScrolling`

## Key Maps
- `Content/MyStuff/MainLevel.umap` (Default)
- `Content/MyStuff/TestLevel.umap`
- `Content/Asian_Village/maps/`, `Content/Construction_VOL1/Maps/`, `Content/Survival_Character/Maps/`
- `Content/ThirdPerson/Lvl_ThirdPerson.umap` & `Content/Variant_*/Lvl_*.umap`

## Build & Run
Open `ObstacleAssault.uproject` in Unreal Engine 5.6, or build via CLI:
```powershell
& "E:\Yash\Unreal\Engine\UE_5.6\Engine\Build\BatchFiles\Build.bat" ObstacleAssaultEditor Win64 Development -Project="E:\Yash\Unreal\Projects\ObstacleAssault_Complete\ObstacleAssault.uproject" -WaitMutex -NoHotReload
```
