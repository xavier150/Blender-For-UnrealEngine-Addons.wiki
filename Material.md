# Material
Blender for Unreal Engine uses the FBX to export static and skeletal mesh.
"Only basic materials are supported by Unreal's FBX pipeline. Uncommon map (texture) types will not be imported."
And Blender material nodes don't seem to transfer texture into the FBX when exporting.

I recommend to create your material in Unreal Engine and use Material Search Location to automatically link the materials to your mesh.
Material Search Location will link the materials that have the same name.

![image](images/material/material_search_location.webp)

I'm looking to use [glTF](https://www.khronos.org/gltf/) in future instead of FBX

## Note
- UE Docs: [Importing Materials Reference](https://dev.epicgames.com/documentation/fr-fr/unreal-engine/importing-materials-reference-in-unreal-engine?application_version=5.3)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Example Files
- Download: [Example_Material.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Material.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

