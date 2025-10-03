# Material
Blender for Unreal Engine uses the FBX to export static and skeletal mesh.
"Only basic materials are supported by Unreal's FBX pipeline. Uncommon map (texture) types will not be imported."
And Blender material nodes don't seem to transfer texture into the FBX when exporting.

I recommend to create your material in Unreal Engine and use Material Search Location to automatically link the materials to your mesh.
Material Search Location will link the materials that have the same name.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/e1055f80-f642-45a8-a977-fac19b13903b)

I'm looking to use [glTF](https://www.khronos.org/gltf/) in future instead of FBX

## Note
- UE Docs: [Importing Materials Reference](https://dev.epicgames.com/documentation/fr-fr/unreal-engine/importing-materials-reference-in-unreal-engine?application_version=5.3)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Asset Example
- Download: [AssetsExample_Material.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_Material.blend)