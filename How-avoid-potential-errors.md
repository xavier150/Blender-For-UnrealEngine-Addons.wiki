Blender For Unreal Engine includes an error checker to prevent all potential problems.
You have an explanation of the problem and how to solve it. In addition to the possibility in certain cases of correcting the problem automatically.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/ExportAssetDocPotentialErrors2.jpg">

This doc is just a list of potential error with explanations. In progress...

# Multiple Root Bones

Unreal Engine supports only one root bone in a Skeletal Mesh.
If the armature is not named "Armature", Unreal Engine will create a new root bone. This is wrong because the root bone will have a scale of 100 and this produces physics errors.

To fix the multiple root bones: Add a new bone to the Armature and name it "Root" then attach the other root bones to the new bone.

Note: With my addon, all skeletal meshes are exported with the name "Armature" to avoid physics errors. You can change this in Addon preferences.

More info here: [Skeleton & Root bone](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/How-export-assets#skeleton--root-bone)


<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/PotentialErrorDoc_MultipleRootBones.png" width="900">

# Bendy Bone
Bendy bones are not supported by Unreal Engine, so it's better to disable it if you want the same animation in Unreal Engine and Blender.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/PotentialErrorDoc_BendyBone.gif" width="500">

# Non Relative Scale 
In Unreal Engine you can't do extremes scaling like zero scale or non relative scale.  
![NonRelativeScaleBreakInUE](https://user-images.githubusercontent.com/7216958/188718562-dc6f86ed-be66-447c-95ad-d47439619654.gif)


# Armature Child With Bone Parent
If you use Parent Bone to parent your mesh to your armature, the import will fail. Unreal Engine uses the vertex groups, so you need to use vertex groups to parent your mesh.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/PotentialErrorDoc_ArmatureChildWithBoneParent.png">

# Scene Frame rate
Frame rate denominator and numerator must be an int32 over zero.  
Float denominator and numerator is not supported in Unreal Engine Sequencer.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/30dd640c-5fbd-4c0a-bca4-6ea681d1464f)



# More info:
- https://docs.blender.org/manual/en/latest/sculpt_paint/weight_paint/usage.html
- https://www.youtube.com/watch?v=dKZrzG5r13g
