# Alembic animation
Alembic export and import can take a lot of time.
1. Select the asset you want to export (Armature with child or Mesh).
2. Set the Export type property to "Export recursive".
3. Check the box Export as "Alembic animation".
4. Don't forget to check the box Alembic animation(s) in Asset types to export. Make sure that the animation was played at least once for baked cache. You can also use the command "bpy.ops.ptcache.bake_all()" to bake the physics. 
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocAlembic.jpg">

# Import Alembic assets in Unreal engine using Python
- After export Alembic copy the Import Script.  
![image](https://user-images.githubusercontent.com/7216958/216161521-8e6a27bb-f55f-4964-a45c-56d26049d660.png)
- Paste and run it in Unreal Engine.  
![image](https://user-images.githubusercontent.com/7216958/216166543-792bc282-6ca6-489a-991a-d29c0babfd80.png)

To avoid visibility issue you can create an Physics Asset.
- Right clic on the Skeletal Mesh -> Create -> Physics Asset -> Create and Assign  
![image](https://user-images.githubusercontent.com/7216958/216168305-9b6624ed-02b6-4bf1-b8d0-3af56906c7b8.png)


# Import Alembic assets in Unreal engine without Python

- For Alembic animations assets tick Merge Meshes.
- Set ImportType to Skeletal.
- Set FlipU to False and FlipV to True.
- Set Scale to 100,-100,100 (xyz).
- Set Rotation to 90,0,0 (xyz).<br>
Note: Alembic export and import can take a lot of time.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ImportAssetDocParametersByType2.jpg">
Alembic example:
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ImportAssetDocAlembicExample.gif">

To avoid visibility issue you can create an Physics Asset.
- Right clic on the Skeletal Mesh -> Create -> Physics Asset -> Create and Assign  
![image](https://user-images.githubusercontent.com/7216958/216168305-9b6624ed-02b6-4bf1-b8d0-3af56906c7b8.png)

# Note

You can try with the Exemple File: AssetsExample_Alembic.blend
-> https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Examples-files
![AlembicExportForUnrealEngine_Gif](https://user-images.githubusercontent.com/7216958/216207412-10a327d6-4614-4cd4-9395-e8a8795405d6.gif)


Nice to see about Alembic animation:
- Introduction to Alembic | Live Training | Unreal Engine - https://youtu.be/rDHxxk0y2D4
- Light and Shadow - https://polycount.com/discussion/185297/light-and-shadow-for-an-alembic-object-need-help