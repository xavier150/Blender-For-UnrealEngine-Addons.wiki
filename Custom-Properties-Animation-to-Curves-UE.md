Functionaity added in v0.4.2.  
Thanks so much [SAM-tak](https://github.com/SAM-tak) for they works -> [Support exporting UE mannequin bone coordinate](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/pull/175)

## Export custom properties animation to Curves UE readable
You need use "UE Standard" to have the custom properties recognized in Unreal Engine

Add-ons > Object > Object Properties > Export Procedure

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/00f866ae-b652-48b4-9d3b-54a1021d5149)

Add-ons > Object > Object Advanced Properties > Export Custom Properties
Custom properties that can be recognized as Curve Value in UE need to be set on Pose Bone, not Object.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/713d081b-bbb1-4736-a93f-809a25fc7b15)

Result:

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/f4df5cc5-adf2-4bf0-81c2-c62f63b81fae)  
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/627eee3d-57d1-4b61-baee-3ddd7cb23c4a)

## Asset Exemple
- Download: [AssetsExample_CustomCurves.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CustomCurves.blend)

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/40dd582c-248e-4695-b8e1-4964d590fb32)