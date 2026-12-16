### Detail About UV Maps
The number of UV maps you can use is limited.

- **8** for In Blender.
- **8** for **Static Mesh** in Unreal Engine.
- **4** for **Skeletal Mesh** in Unreal Engine. 

## Geometry Node UV
Since v0.4 update it now possible to export Geometry Node attribute as Uv!  
![image](images/uv-maps/geometry_node_uv_1.webp)
![image](images/uv-maps/geometry_node_uv_2.webp)



## Extreme UV Scale
You can correct extreme UV for better quality in Unreal Engine.
This is useful if you use UVProject Modifier in Blender.

With correct button in Tools > UV Map  
![Fix Extreme UV Scale button](images/uv-maps/fix_extreme_uv_scale_button.webp)

With auto correct at export (Makes export slower))  
![image](images/uv-maps/auto_correct_uv_export.webp)

Result  
![image](images/uv-maps/uv_correction_result.webp)

<img src="images/uv-maps/export_asset_doc_uv_corrected.webp">

## Notes
- UE Docs: [Understanding Lightmapping in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-uv-channels-with-static-meshes-in-unreal-engine)
- BFU Docs: [Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Light-Maps)
- BFU Docs: [Generate UV Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Generate-UV-Light-Maps)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Example Files
Download: 
- [Example_LightMap.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_LightMap.blend)
- [Example_UVForLightMapGenerate.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_UVForLightMapGenerate.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

