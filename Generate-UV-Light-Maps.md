Unreal Engine can auto generate Light Maps UVs using the first UV map of you mesh.  

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/93075275-1e92-42e3-9fdc-3c6fde4ffeec)

If your mesh don't have UV map you need create one.  
You can create the UV map at hand or use "Smart UV Project" tools for generate it. "Lightmap Pack" is not recommended.


Here three UV Maps for light map use, from left to right: hand made, Smart UV Project and Lightmap Pack.  
(You can use Right click -> Open in new tab)

Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/14bd06be-00ce-4a55-908e-b55d6c76a362) | ![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/59121ef8-ff66-4f89-be00-4af6d9c79522) | ![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/769e55ad-8f31-4cc9-855e-cb0fc170a330)


Generated light map uv by Unreal Engine with min res at 128:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/a59714c9-96f7-4e9d-8f8c-9628905654cb) | ![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/a4e3f166-7986-4db6-aca3-29ad98cb86a8) | ![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/49f78fbe-3e40-4426-8e4c-710fd11ebf14)

Result with CPU Lightmass, static lights and 128px res:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![A_128](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/b7af5bc5-ca1c-4273-bdd0-49d320853ac9) | ![B_128](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/d49c7d13-65ab-45f8-9def-d8a8684355ac) | ![C_128](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c09bcb9f-7f82-4c09-a6cc-3775b6527d37)

Result with CPU Lightmass, static lights and 512px res:
Hand UV Map|Smart UV Poject|Lightmap Pack
:-------------------------:|:-------------------------:|:-------------------------:
![A_512](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/fb5a702d-f6fc-4e67-a758-dd162769863a) | ![B_512](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/5a55498b-5bec-4979-80a5-add952bc0bd9) | ![C_512](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/dc4b5512-78cd-43e5-91f6-f1a37e3ffbff)


## Notes


- UE Docs: [Generating Lightmap UVs](https://dev.epicgames.com/documentation/en-us/unreal-engine/generating-lightmap-uvs-in-unreal-engine)
- UE Docs: [Understanding Lightmapping in Unreal Engine](https://docs.unrealengine.com/5.3/en-US/understanding-lightmapping-in-unreal-engine/)
- BFU Docs: [UV Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/UV-Maps)
- BFU Docs: [Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Light-Maps)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Asset Exemple
Download: 
- [AssetsExample_LightMap.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_LightMap.blend)
- [AssetsExample_UVForLightMapGenerate.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_UVForLightMapGenerate.blend)