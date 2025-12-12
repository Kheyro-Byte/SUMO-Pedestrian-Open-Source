# Test Assets Package

Self-contained character assets: Girl1, Male1, OldLady with meshes, textures, audio, animations, and prefabs.

## Contents
- `Runtime/PedestrianModel/Prefabs`: Girl1.prefab, Male1.prefab, OldLady.prefab, SumoPedestrian.prefab
- `Runtime/PedestrianModel/Meshes`, `Materials`, `Character`: FBX, textures, materials, audio, animations
- `Runtime/PedestrianModel/Scripts`: third-person controller scripts
- `Runtime/PedestrianModel/Scenes/Playground`: sample scene

## How to use (supported way)
1) Copy the entire `Packages/com.tumvt.testassets/Runtime` folder into your project `Assets/` (keep subfolders).
2) Open `VehicleCompositionsScriptableObject` (VehicleComposition asset) and assign `Girl1.prefab`, `Male1.prefab`, `OldLady.prefab` to the appropriate slots (Passenger/Person, etc.).
3) Drag the prefabs into your scene. All dependencies are included in the copied Runtime folder.

> Note: Using the prefabs directly from `Packages/` causes runtime errors in this project. Always copy `Runtime` into `Assets` first.***
