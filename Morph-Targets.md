# Shape keys to Morph Targets
The shape keys need to use a driver linked to a bone property in the armature to be detected in the animation.

Additionally, since the shape keys are part of the mesh, the mesh needs to be exported with the skeletal animations.  
Keep the option "Export animation without mesh" disabled in the export settings.  
<img src="images/morph-targets/shape_keys_driver_export_settings.webp" />

If you want to reduce the export and import time you can use a dummy mesh like a plane with only the shape keys.

## Notes
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Example Files

- [Example_MorphTargets.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_MorphTargets.blend)  
<a href="https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_MorphTargets.blend">
  <img src="images/morph-targets/morph_targets_example_preview.webp" width="50%">

</a>

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

