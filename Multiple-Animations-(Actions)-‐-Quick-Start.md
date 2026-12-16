We will see how to prepare and export Blender Actions as animations in Unreal Engine.

This page of for skeletal animations.  
You can found some details here for Alembic animations: [Alembic animations](Alembic)


## Prepare assets
First you need a skeletal mesh in Unreal Engine that can handle the animation.  
Follow the steps in [Skeletal Meshs ‐ Quick Start](Skeletal-Meshs-‐-Quick-Start) to prepare and export the skeletal mesh.

If you use simple animations with one per action you can use the action export.  
The addon automatically detect the actions that should be exported with the amature using the bone names.

You can found properties ine the Unreal Engine Panel > Object > Animation

![image](images/multiple-animations-actions-quick-start/actions_properties.webp)


## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](images/static-mesh-quick-start/copy_import_script_assets.webp)
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](images/static-mesh-quick-start/ue_paste_import_script.webp)
  
<!-- Image to add -->


## Other
[Example_SimpleArmatureWithActions.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_SimpleArmatureWithActions.blend) contains a simple armature with several actions.

Read the wiki for more info. [Home](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki)