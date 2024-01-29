## Add root bone
By default Blender standard fbx I/O api exports the armature object like a root bone.  
My addon remove this armature root bone by default. You change this in Addon Preferences.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/1f261c65-b3c1-4227-be99-fab2b5487031)

You can also set the desired root bone name and scale.  
Warning: If the name used is "Armature", Unreal Engine will remove the root bone.

Please note you will have to re import the skeletal meshs and animations at everyone change on this page.