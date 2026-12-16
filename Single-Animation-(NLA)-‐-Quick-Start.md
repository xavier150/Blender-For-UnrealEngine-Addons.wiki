We will see how to prepare and export Blender Non Linear Animation as animation in Unreal Engine.

This page of for skeletal animations.  
You can found some details here for Alembic animations: [Alembic animations](Alembic)


## Prepare assets
First you need a skeletal mesh in Unreal Engine that can handle the animation.  
Follow the steps in [Skeletal Meshs ‐ Quick Start](Skeletal-Meshs-‐-Quick-Start) to prepare and export the skeletal mesh.

If you use advanced animation with NLA, you can use the NLA export. (One animation per file)

1. Select the Armature that play the animation.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > Animation.
4. In Action Properties set "Action to export" to "Not exported" to disable the export from actions.
5. In NLA Properties set "Export NLA" to True to enable the export from NLA.
6. You can also set the "NLA Export Name". (In general I recomend to use the blender file name.)

Starting with version 4.4.9, per-object NLA settings include an export prefix and a naming choice: Custom, File Name, or Scene Name. NLA glTF exports also have an option to include object transforms; it is disabled by default.


## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](images/static-mesh-quick-start/copy_import_script_assets.png)  
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](images/static-mesh-quick-start/ue_paste_import_script.png)
  
<!-- Image to add -->


## Other
[Example_CarScene.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CarScene.blend) contains an armature with NLA animation.

Read the wiki for more info. [Home](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki)