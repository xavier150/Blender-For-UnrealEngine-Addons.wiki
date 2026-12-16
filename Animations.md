# Animations
It is of course possible to export animations with your skeletal mesh. You can use the Action Editor in the Dope Sheet window to have multiple animations in one scene or use the NonLinearAnimation.

For the Action:
1. Select your SkeletalMesh and open the Animation Properties panel (Do not forget to set the Armature as Export recursive).
2. Inside the Dope Sheet window, select Action Editor mode and create your animations on actions.  
	(Don't forget to use fake user to not lose your animation!)

	![Export Actions With Fake User](images/animations/export_actions_with_fake_user.webp)

3. In the Animation panel Properties you can set the animations property of your skeletal mesh.  
	Like Animation time, Quality, Setup the animations to export, etc.

	![Export Animation Properties](images/animations/export_animation_properties.webp)



Note: if your animation is not a cycle, set 'Offset at start frame' to 0.
'Offset at start frame' is set to 1 by default because in the animation cycles, Unreal will play the first and the last frame, so twice the same.


With an offset of 0 in Unreal I have this:  
![Export Asset Doc Action Offset Cycle 0](images/animations/export_asset_doc_action_offset_cycle_0.webp)

With an offset of 1 in Unreal I have this:  
![Export Asset Doc Action Offset Cycle 1](images/animations/export_asset_doc_action_offset_cycle_1.webp)


For the NLA:
1. Select your SkeletalMesh and open Animation Properties panel (Do not forget to set the Armature as "Export recursive")
2. In Animation panel Properties you can set the animations property of your skeletal mesh like Animation time, Quality.
3. If you just want the NLAnimation set Action to export as Not exported and check the box Export Nla with your desired name.

### Drivers and shapes keys
For animate the shape keys (morph target in Unreal) you need to use a driver animated by a custom property of your armature.

More details here: [Morph Targets](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Morph-Targets)

# Export animation from linked library
Export from linked library is possible, you just need to be sure that everything is set up correctly in the library file.

- For a character I recommend to create an collection "[CharacterName]_Character_Collection" in the library file.  
	(With the Armature and the Mesh as children inside.)
- Set the Armature as "Export recursive". directly in the library file.  
	(Keep the default settings for the animation export.)
- Then in the animation file, link the collection.  
	(You can setup how you export the animation directly in the animation file)

Now you can export the animation directly from the animation file.