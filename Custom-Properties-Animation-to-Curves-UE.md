Functionality added in v0.4.2.  
Thanks so much [SAM-tak](https://github.com/SAM-tak) for their work -> [Support exporting UE mannequin bone coordinate](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/pull/175)

## Export custom properties animation to Curves UE readable
You need to use "UE Standard" and Export Custom Properties to have the custom properties recognized in Unreal Engine
![UE Standard Custom Properties](images/custom-properties/ue_standard_custom_properties.png)

Result:

![Result UE Curve 1](images/custom-properties/result_ue_curve_1.png)
![Result UE Curve 2](images/custom-properties/result_ue_curve_2.png)

## Note
- Custom properties that can be recognized as Curve Value in UE need to be set on Pose Bone, not Object.

- Blender uses max and min in the property, don't forget to update the limits values.  
![Clamped EU Curve](images/custom-properties/clamped_eu_curve.png)

- For the moment only the Float custom properties are supported.
You can drive float properties that should be exported with non float properties.
![Float Properties](images/custom-properties/float_properties.png)



## Example Files
- [Example_CustomCurves.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CustomCurves.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

![Asset Example Preview](images/custom-properties/asset_example_preview.png)
Blender test file curves:
![Blender Test File Curves](images/custom-properties/blender_test_file_curves.png)
Result in Unreal:
![Result In Unreal](images/custom-properties/result_in_unreal.png)


