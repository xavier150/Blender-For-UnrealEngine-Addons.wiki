# Videos
- [How Import Blender assets to Unreal Engine](https://youtu.be/2ehb2Ih3Nbg)
- [How Import Blender camera to Unreal Sequencer](https://youtu.be/Xx_9MQu2EkM)

# Prepare assets to export

We will see how to prepare the assets to export.

1. Open the Tool panel in 3D View (T), enlarge it, open Unreal engine 4 main panel and go to the Object Properties panel.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocScreen1.jpg">

|Value|Description|
|---|---|
|Export recursive |Export self object and all children|
|Auto|Export with the parent if the parents is "Export recursive".|
|Not exported|Will never export.|

2. Select the asset you want to export and set the Export type property to "Export recursive". Now repeat the task for all the objects you want to export:
	- Each object having this property will export with all its children in a Fbx file. If you don't want to export the child set "Not exported" for Export type in Object Properties of the child, or else keep "Auto".
	- By default the center of the scene of the Fbx file will be equal to the origin point location of the object in blender. So the position of the object in the Blender scene does not matter. go in 'Advanced object properties panel' for change this. [Example video](https://youtu.be/rbW5NcyNoK0)
	- For a Skeletal mesh you need to set the Export type for Armature as Export recursive.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocScreen2.jpg">

3. In the export panel click on the Export for UnrealEngine 4 button.

# Export collection like a StaticMesh
Exporting with collection will only export your collection like a StaticMesh.

1. Open the Tool panel in 3D View (T), enlarge it, open Unreal engine 4 main panel and go to the Collection Properties panel.
2. Click on the update button then select the collections that you want to export.
3. In the export panel click on the Export for UnrealEngine 4 button.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocExportCollection.jpg">

Example file: [City parts in collections](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Examples-files#city-parts-in-collections)


# Import properties
It is possible to define parameters for importing your assets in Unreal Engine in the Object Import Properties panel. This works only with importing via UnrealEnginePython.
About UnrealEnginePython: https://github.com/20tab/UnrealEnginePython </br>
How to import assets in Unreal Engine [Doc](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/How%20import%20assets%20from%20Blender%20to%20Unreal.md)


# Collisions and Sockets 
It possible to create collisions (StaticMesh) and sockets (Static/SkeletalMesh) for your Assets directly in blender.

1. Create a new mesh, it will be your collider shape (For a socket create a Empty object). 
	- An asset can contain multiple collider shapes but each collider must use a different object.
2. Select your collider Shape(s) or Empty(s) and at the end select the owner object.
	- For the SkeletalMesh select the Empty(s) then the owner bone in PoseMode.
3. Open Collisions and Sockets panel and click on the appropriate button to convert the selection to either collider or socket (Converted collider are green are now the child of the asset). 
	- About StaticMeshes: [collision docs](https://docs.unrealengine.com/en-US/WorkingWithContent/Importing/FBX/StaticMeshes/#collision). [Socket doc](https://docs.unrealengine.com/en-US/WorkingWithContent/Importing/FBX/StaticMeshes/#sockets).
	- If you want to create a capsule use 2 sphere in a same object. <img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocCollisionCapsule.gif">
	- If a "Not exported" child contains a collider, the collider will not be exported as the child.
	- If you change the name of the object that contains the collider you will need to click on the Check potential errors button to update hierarchy name of all the colliders.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocCollision.jpg">

The addon will export the socket with +90 degrees on X. You have an option for this in addon preferences

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocSocket90degrees.jpg">

Blender not allowing you to have multiple objects having the same name. If you need multiple objects with the same socketnames you can set a custom name used at export in Collisions and Sockets panel.

For Skeletal Mesh sockets you can use the generate copy / paste in "Tool" -> "Collision and Socket" -> "Copy Skeletal Mesh socket for Unreal" 
And paste directly in your skeletal mesh.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocCopySkeletalMeshSocket.png"> 
For the moment it is not possible to import the sockets directly with the Skeletal Mesh so you need use the copy / paste. This is due to the python implementation of Unreal Engine which no longer supports adding sockets for skeletal mesh.



# Level of details
This works only on StaticMesh with importing.
1. Select the asset you want to export and set the Export type property to "Export recursive". 
2. Now repeat the task for all LODs but also check the box "Export as lod?".
3. Select your main asset and open the panel Object Import Properties.
4. Set LOD1, LOD2, [...] to your desired LODs.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocLods.jpg"> 


# Animations
It is of course possible to export animations with your skeletal. You can use the Action Editor in the Dope Sheet window to have multiple animations in one scene or use the NonLinearAnimation.

For the Action:
1. Select your SkeletalMesh and open the Animation Properties panel (Do not forget to set the Armature as Export recursive).
2. Inside the Dope Sheet window select Action Editor mode and create your animations on actions ( /!\ Don't forget to use fake user to not lose your animation ! )
	- You can use driver for the Morph Target.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocAction.jpg"> 

3. In the Animation panel Properties you can set the animations property of your skeletal mesh like Animation time, Quality, and select the animations to export. 



Note if your animation is not a cycle set 'Offset at start frame' on 0
'Offset at start frame' are set on 1 by default because in the animation cycles, unreal will play the first and the last frame so twice the same.


With a offset of 0 in Unreal I have this:
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocActionOffsetCycle0.gif">

With a offset of 1 in Unreal I have this:
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocActionOffsetCycle1.gif"> 


For the NLA:
1. Select your SkeletalMesh and open Animation Properties panel (Do not forget to set the Armature as "Export recursive")
2. In Animation panel Properties you can set the animations property of your skeletal mesh like Animation time, Quality.
3. If you just want the NLAnimation set Action to export as Not exported and check the box Export Nla with your desired name.

# Export animation with Proxys
If you want export the animations of a Skeletal Mesh with Proxys you should set 'Export recursive' on the proxy.
Tick 'The armature is a Proxy ?' and select the child proxy.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocActionWithProxyV2.jpg"> 

For importing animations with import script Blender For Unreal Engine Need know the skeleton name in Ue4. 
This is detected automatically but for the proxy since the armature don't have the same name it will have to be defined manually.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocSkeletonName.jpg"> 



# Alembic animation
Alembic export and import can take a lot of time.
1. Select the asset you want to export (Armature with child or Mesh).
2. Set the Export type property to "Export recursive".
3. Check the box Export as "Alembic animation".
4. Don't forget to check the box Alembic animation(s) in Asset types to export. Make sure that the animation was played at least once for baked cache. You can also use the command "bpy.ops.ptcache.bake_all()" to bake the physics. 
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocAlembic.jpg">


# Change export transform
You can set specific transform options at export in the Advanced object properties panel. Example video: https://youtu.be/rbW5NcyNoK0


# Material
Materials are not imported, you must create them in Unreal Engine.
1. Create your material in Unreal Engine .
2. Create a basic material in Blender with the same name.
3. If you use the import script set the Material Search Location with your desired search location.
4. If you don't use the import script, you need to set the Material > Search Location in Unreal with your desired location when you import.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocMaterial.jpg">

# Vertex Color
Unreal suport only one Vertex Color per mesh. With my addon you can choose the vertex color to use and use a custom color.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocVertexColor.jpg">
Video: https://youtu.be/ef5UYbgptSc

# LightMap
You can specify how the light map resolution will be generated
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocLightMapType.jpg">
- Default: Has no effect on light maps
- Custom map: Set the custom light map resolution
- surface Area: Set light map resolution depending on the surface Area

With surface area you need click first on "Calculate surface area" button.
This will calculate the object with all modifiers for update the calculated surface of the object.
This value will then be used to calculate the lightmap taking into account the size of the object and your desired settings.



# Skeleton & Root bone
By default Blender exports the armature like a root bone. To remove this armature root bone Uncheck the box "Add root bone" in Addon Preferences.
(Done by default with my addon)

If you want add a custom root bone it you can set the desired root bone name. If the name used is "Armature", Unreal Engine will remove the root bone. You can set the root bone scale too.
If you modify this you will have to reimport the animation.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocSkeletonTree.jpg">

Sine v0.2.7 the addon are adapted to the all workflows. You can work with Unreal unit scale: 0.01 with Blender Unit scale: 1.00 or custom unit scale depending on your production. 

This is automatically managed by the addon but if you need you can choose the how the rig need be scaled at the export.

Note: To optimize export time and avoid physics problems I recommend using unit scale at 0.01.

# Modular skeletal mesh
In the case you need to export several skeletal mesh with the same Skeleton you will have to export earch skeletal mesh with a new armature in Blender.
Exemple with modular character:

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocModularSkeletalMesh.jpg">
Them in Unreal after export just remplace the skeletal asset of the modular parts by the main skeletal asset. 
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocModularSkeletalMesh02.jpg">

You will not need to redo this manipulation when you have to reimport the skeletal mesh.
I plan to make an option to simplify this and have to export a single armature with the all sets.

# UV
You can correct extreme UV for better quality in Unreal Engine.
This is useful if you use UVProject Modifier in Blender.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocUVcorrected.jpg">


# Nomenclature 
The nomenclature is by default defined in correlation with the Unreal Engine Pipeline but you can change it if you use another pipeline.
By default all assets are exported to the location of the blender(.blend) which can be changed if you want. 
Depending on the assets you can also set a sub folder in Object Properties panel > Sub folder.
The nomenclature also contains the name of the script and additional file.

The option to change the destination are in the Blender Save not the object. You have to set one time per blender file not per object.
The nomenclature system was made to be as flexible as possible for all projects, you can modify the nomenclature as you want and share with other files with presets.

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocNomenclatureColored.jpg">

# Addon Preferences
Don't forget to look in Addon Preferences.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocPreferences.jpg">

# Export process
Now we can export all assets.

1. Open the Export panel.
	- You can choose the type of object to export.
2. Click on Check potential errors button.
	- This will update all hierarchy name, correct the bad properties and show the potential errors.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocPotentialErrors.jpg">
3. Now click on the Export for UnrealEngine 4 button.
	- Animations, Poses and cameras can take a long time to export.
	- See in the blender system console for more info.
	- At each new export the old files will be overwritten.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocConsoleLog.jpg">
4. The files are placed by default at the location of the blender(.blend) file in the folder ExportedFbx.