# Shape keys to Morph Targets
The shape keys need to use a driver linked to a bone property in the armature to be detected in the animation.

Additionally, since the shape keys are part of the mesh, the mesh needs to be exported with the skeletal animations.  
Keep the option "Export animation without mesh" disabled in the export settings.  
<img src="images/morph-targets/shape_keys_driver_export_settings.png" />

If you want to reduce the export and import time you can use a dummy mesh like a plane with only the shape keys.

## Notes
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Asset Example

- Download: [AssetsExample_MorphTargets.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_MorphTargets.blend)  
<a href="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_MorphTargets.blend">
  <img src="images/morph-targets/morph_targets_example_preview.jpg" width="50%">

</a>