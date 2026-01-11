We will see how to prepare and export the assets.

## Prepare assets

1. Select the object you want to export.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".  
![image](https://user-images.githubusercontent.com/7216958/235932648-e07a19a5-8155-4114-81e1-f9ed47c70f99.png)


5. Now repeat the task for all the objects you want to export.  
Please note, each object with the property "Export Recursive" will export with all its children in a Fbx file.  
If you don't want to export a child, select it and then set Export Type to "Not Exported"

Note: You can hold **Alt** and **left-click** on the field when changing a value, this applies the change to all selected objects, not just the active one.  
So **Alt** and **left-click** on the "Export Type" then click "Export Recursive" will set all selected objects to "Export Recursive".




## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](https://user-images.githubusercontent.com/7216958/235933414-a6de54c3-df9a-4528-9020-cee5ccaa0258.png)  
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](https://user-images.githubusercontent.com/7216958/235933825-f562351f-b5a2-49a1-a0c6-0f68b3db8985.png)
  
Tada!  
![image](https://user-images.githubusercontent.com/7216958/235934078-22029e20-dc51-4ec3-ad3f-4e581a130da2.png)


Please note that the addon does not manage materials.

## Other

Read the wiki for more info. [Home](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki)