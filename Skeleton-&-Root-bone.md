## Root Bone at Zero
Depending you may have to use Zero Location and Rotation in Unreal Engine.  
Here some preset to help you how place the root bone:
In progress...

## Add root bone
By default Blender standard fbx I/O api exports the armature object as an root bone.  
My addon remove this armature root bone by default. You can change this in Addon Preferences.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/1f261c65-b3c1-4227-be99-fab2b5487031)

You can also set the desired root bone name and scale.  
Warning: If the name used is "Armature", Unreal Engine will remove the root bone.

Please note you will have to re import the skeletal meshs and animations at every change.

## Notes
- BFU Docs: [Unit Scale](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Unit-Scale)
- BFU Docs: [UE Bone Structure and UE Mannequin](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/UE-Bone-Structure-and-UE-Mannequin)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).