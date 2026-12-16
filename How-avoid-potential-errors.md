Blender For Unreal Engine includes an error checker to prevent all potential problems.
You have an explanation of the problem and how to solve it. In addition to the possibility in certain cases of correcting the problem automatically.

![Export Asset Doc Potential Errors 2](images/error-prevention/export_asset_doc_potential_errors_2.webp)

This doc is just a list of potential error with explanations. In progress...

# Multiple Root Bones

Unreal Engine supports only one root bone in a Skeletal Mesh.
If the armature is not named "Armature", Unreal Engine will create a new root bone. This is wrong because the root bone will have a scale of 100 and this produces physics errors.

To fix the multiple root bones: Add a new bone to the Armature and name it "Root" then attach the other root bones to the new bone.

Note: With my addon, all skeletal meshes are exported with the name "Armature" to avoid physics errors. You can change this in Addon preferences.

More info here: [Skeleton & Root bone](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/How-export-assets#skeleton--root-bone)


![Potential Error Doc Multiple Root Bones](images/error-prevention/potential_error_doc_multiple_root_bones.webp)

# Bendy Bone
Bendy bones are not supported by Unreal Engine, so it's better to disable it if you want the same animation in Unreal Engine and Blender.

![Potential Error Doc Bendy Bone](images/error-prevention/potential_error_doc_bendy_bone.webp)

# Non Relative Scale 
In Unreal Engine you can't do extremes scaling like zero scale or non relative scale.  
![Non Relative Scale Break In UE](images/error-prevention/non_relative_scale_break_in_ue.webp)


# Armature Child With Bone Parent
If you use Parent Bone to parent your mesh to your armature, the import will fail. Unreal Engine uses the vertex groups, so you need to use vertex groups to parent your mesh.

![Potential Error Doc Armature Child With Bone Parent](images/error-prevention/potential_error_doc_armature_child_with_bone_parent.webp)

# Scene Frame rate
Frame rate denominator and numerator must be an int32 over zero.  
Float denominator and numerator is not supported in Unreal Engine Sequencer.

![Scene Frame Rate](images/error-prevention/scene_frame_rate.webp)



# More info:
- https://docs.blender.org/manual/en/latest/sculpt_paint/weight_paint/usage.html
- https://www.youtube.com/watch?v=dKZrzG5r13g
