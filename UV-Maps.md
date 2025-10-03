### Detail About UV Maps
The number of UV maps you can use is limited.

- **8** for In Blender.
- **8** for **Static Mesh** in Unreal Engine.
- **4** for **Skeletal Mesh** in Unreal Engine. 

## Geometry Node UV
Since v0.4 update it now possible to export Geometry Node attribute as Uv!  
![image](https://user-images.githubusercontent.com/7216958/209091314-3b326f96-9cf4-4fee-a60d-18e1c8e7480a.png)
![image](https://user-images.githubusercontent.com/7216958/209091405-9ad7d526-ae37-4799-8b51-62ea84dde793.png)



## Extreme UV Scale
You can correct extreme UV for better quality in Unreal Engine.
This is useful if you use UVProject Modifier in Blender.

With correct button in Tools > UV Map  
![Fix Extreme UV Scale button](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/dfdb63c7-552e-402d-8479-316286993ec1)

With auto correct at export (Makes export slower))  
![image](https://user-images.githubusercontent.com/7216958/209090993-691818b7-e628-48a6-900c-050dcf327b89.png)

Result  
![image](https://github.com/user-attachments/assets/2125aea2-fcda-4aea-bd43-3d25335d45ec)

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/ExportAssetDocUVcorrected.jpg">

## Notes
- UE Docs: [Understanding Lightmapping in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-uv-channels-with-static-meshes-in-unreal-engine)
- BFU Docs: [Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Light-Maps)
- BFU Docs: [Generate UV Light Maps](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Generate-UV-Light-Maps)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Asset Example
Download: 
- [AssetsExample_LightMap.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_LightMap.blend)
- [AssetsExample_UVForLightMapGenerate.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_UVForLightMapGenerate.blend)