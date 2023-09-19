We will see how to prepare and export an assets.

## Prepare assets

1. Select the object you want to export.
2. Open the Tool panel in 3D View (T), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".

![image](https://user-images.githubusercontent.com/7216958/235932648-e07a19a5-8155-4114-81e1-f9ed47c70f99.png)

|Value|Description|
|---|---|
|Export recursive |Export self object and all children|
|Auto|Export with the parent if the parents is "Export Recursive".|
|Not exported|Will never export.|



5. Now repeat the task for all the objects you want to export.  
Please note each object having the property "Export Recursive" will export with all its children in a Fbx file.  
If you don't want to export a child select it and set Export Type to "Not Exported"

## About Skeletal Meshs
For a Skeletal mesh it the **Armature** you need to set as "Export Recursive".  
You can keep the childs meshs on "Auto" or set "Not Exported"

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/6355b08b-d362-4f15-894c-3c5322fa6644)  
Note on the child meshes you can use one armature modifier or armature constraints.  


## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](https://user-images.githubusercontent.com/7216958/235933414-a6de54c3-df9a-4528-9020-cee5ccaa0258.png)  
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](https://user-images.githubusercontent.com/7216958/235933825-f562351f-b5a2-49a1-a0c6-0f68b3db8985.png)
  
Tada!  
![image](https://user-images.githubusercontent.com/7216958/235934078-22029e20-dc51-4ec3-ad3f-4e581a130da2.png)
