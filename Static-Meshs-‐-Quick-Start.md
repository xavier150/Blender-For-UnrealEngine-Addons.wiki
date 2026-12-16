We will see how to prepare and export the assets.

## Prepare assets

1. Select the object you want to export.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".  

![image](images/static-mesh-quick-start/export_type_export_recursive.webp)


5. Now repeat the task for all the objects you want to export.  
Please note, each object with the property "Export Recursive" will export with all its children in a Fbx file.  
If you don't want to export a child, select it and then set Export Type to "Not Exported"

Note: You can hold **Alt** and **left-click** on the field when changing a value, this applies the change to all selected objects, not just the active one.  
So **Alt** and **left-click** on the "Export Type" then click "Export Recursive" will set all selected objects to "Export Recursive".




## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](images/static-mesh-quick-start/copy_import_script_assets.webp)
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](images/static-mesh-quick-start/ue_paste_import_script.webp)
  
Tada!  
![image](images/static-mesh-quick-start/static_mesh_imported.webp)


## Other
[Example_ModularExport.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_ModularExport.blend) contains several static meshes.


Read the wiki for more info. [Home](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki)