Unreal Engine can auto generate Light Maps UVs using the first UV map of you mesh.  

![Auto Generate Light Maps](images/generate-uv-light-maps/auto_generate_light_maps.webp)

If your mesh don't have UV map you need create one.  
You can create the UV map at hand or use "Smart UV Project" tools for generate it. "Lightmap Pack" is not recommended.


Here three UV Maps for light map use, from left to right: hand made, Smart UV Project and Lightmap Pack.  
(You can use Right click -> Open in new tab)

Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![Hand UV Map](images/generate-uv-light-maps/hand_uv_map.webp) | ![Smart UV Project](images/generate-uv-light-maps/smart_uv_project.webp) | ![Lightmap Pack](images/generate-uv-light-maps/lightmap_pack.webp)


Generated light map uv by Unreal Engine with min res at 128:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![Generated Hand UV Map](images/generate-uv-light-maps/generated_hand_uv_map.webp) | ![Generated Smart UV Project](images/generate-uv-light-maps/generated_smart_uv_project.webp) | ![Generated Lightmap Pack](images/generate-uv-light-maps/generated_lightmap_pack.webp)

Result with CPU Lightmass, static lights and 128px res:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![Result Hand 128](images/generate-uv-light-maps/result_hand_128.webp) | ![Result Smart 128](images/generate-uv-light-maps/result_smart_128.webp) | ![Result Lightmap 128](images/generate-uv-light-maps/result_lightmap_128.webp)

Result with CPU Lightmass, static lights and 512px res:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![Result Hand 512](images/generate-uv-light-maps/result_hand_512.webp) | ![Result Smart 512](images/generate-uv-light-maps/result_smart_512.webp) | ![Result Lightmap 512](images/generate-uv-light-maps/result_lightmap_512.webp)


## Notes


- UE Docs: [Generating Lightmap UVs](https://dev.epicgames.com/documentation/en-us/unreal-engine/generating-lightmap-uvs-in-unreal-engine)
- UE Docs: [Understanding Lightmapping in Unreal Engine](https://docs.unrealengine.com/5.3/en-US/understanding-lightmapping-in-unreal-engine/)
- BFU Docs: [UV Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/UV-Maps)
- BFU Docs: [Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Light-Maps)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Example Files
Download: 
- [Example_LightMap.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_LightMap.blend)
- [Example_UVForLightMapGenerate.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_UVForLightMapGenerate.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)
