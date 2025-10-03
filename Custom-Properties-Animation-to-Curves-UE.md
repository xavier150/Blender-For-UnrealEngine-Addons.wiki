Functionality added in v0.4.2.  
Thanks so much [SAM-tak](https://github.com/SAM-tak) for their work -> [Support exporting UE mannequin bone coordinate](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/pull/175)

## Export custom properties animation to Curves UE readable
You need to use "UE Standard" and Export Custom Properties to have the custom properties recognized in Unreal Engine
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c37bdd51-74f1-4066-83e8-c93dd97e922e)

Result:

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/f4df5cc5-adf2-4bf0-81c2-c62f63b81fae)
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/627eee3d-57d1-4b61-baee-3ddd7cb23c4a)

## Note
- Custom properties that can be recognized as Curve Value in UE need to be set on Pose Bone, not Object.

- Blender uses max and min in the property, don't forget to update the limits values.  
![ClampedEUCurve](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/b8e203f4-e20f-4dd2-afe4-00fe2774b707)

- For the moment only the Float custom properties are supported.
You can drive float properties that should be exported with non float properties.
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/008f5954-c158-4050-b10f-43ccda23bf3a)



## Asset Example
- Download: [AssetsExample_CustomCurves.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CustomCurves.blend)

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/40dd582c-248e-4695-b8e1-4964d590fb32)
Blender test file curves:
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/8cbcd80c-b4dc-4b79-b9cc-ea504214190a)
Result in Unreal:
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/f767c26c-91b9-4897-8e9c-620b477286d5)
