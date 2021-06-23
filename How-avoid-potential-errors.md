Blender For Unreal Engine includes a error checker to prevent the all potential problems.
You have an explanation of the problem and how to solve it. In addition to the possibility in certain cases of correcting the problem automatically.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocPotentialErrors2.jpg">

This doc is just a list of potential error with explanations. In progress...

# Multiple Root Bones

Unreal Engine support only one root bone in a Skeletal Mesh.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/PotentialErrorDoc_MultipleRootBones.png" width="500">

If the armature is not named "Armature" Unreal Engine will create a new root bone. This is wrong because the root bone will have a scale of 100 and this produce physics errors.

Note: With my addon all skeletal mesh are exported with the name "Armature" for avoid physics errors. You can change this in Addon preferences.

# Bendy Bone
Bendy bones are not supported by Unreal Engine, so that better to disable it if you want the same animation preview in Unreal and blender.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/PotentialErrorDoc_BendyBone.gif" width="500">
