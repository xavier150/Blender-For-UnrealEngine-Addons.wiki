We will see how to prepare and export the assets.

## Prepare assets

1. Select the Armature you want to export.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".  

![image](images/skeletal-mesh-quick-start/export_type_export_recursive.png)  
Note: on the child meshes you can use one armature modifier or armature constraints.  

5. Now repeat the task for all the objects you want to export.  
Please note, each object with the property "Export Recursive" will export with all its children in a Fbx file.  
If you don't want to export a child, select it and then set Export Type to "Not Exported"

Note: You can hold **Alt** and **left-click** on the field when changing a value, this applies the change to all selected objects, not just the active one.  
So **Alt** and **left-click** on the "Export Type" then click "Export Recursive" will set all selected objects to "Export Recursive".


## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](images/skeletal-mesh-quick-start/copy_import_script_assets.png)  

3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](images/skeletal-mesh-quick-start/ue_paste_import_script.png)
  
Tada!  
![image](images/skeletal-mesh-quick-start/skeletal_mesh_imported.png)


## Other
[Example_SimpleArmatureWithActions.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_SimpleArmatureWithActions.blend) contains a simple armature with several actions.

Read the wiki for more info. [Home](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki)