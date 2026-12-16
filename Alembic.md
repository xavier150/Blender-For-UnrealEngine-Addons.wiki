# Alembic animation
Alembic export and import can take a lot of time.
1. Select the asset you want to export (Armature with child or Mesh).
2. Set the Export type property to "Export recursive".
3. Check the box Export as "Alembic animation".
4. Don't forget to check the box Alembic animation(s) in Asset types to export. Make sure that the animation was played at least once for baked cache. You can also use the command "bpy.ops.ptcache.bake_all()" to bake the physics.

![Export Asset Doc Alembic Export](images/alembic/export_asset_doc_alembic_export.webp)


# Import Alembic assets in Unreal engine using Python
- After exporting Alembic, copy the Import Script.  
![Copy Import Script Button](images/alembic/copy_import_script_button.webp)
- Paste and run it in Unreal Engine.  
![Paste and run the script](images/alembic/paste_and_run_script.webp)

To avoid visibility issues, you can create a Physics Asset.
- Right click on the Skeletal Mesh -> Create -> Physics Asset -> Create and Assign  
![New Physics Asset](images/alembic/new_physics_asset.webp)


# Import Alembic assets in Unreal engine without Python

- For Alembic animations assets tick Merge Meshes.
- Set ImportType to Skeletal.
- Set FlipU to False and FlipV to True.
- Set Scale to 100,-100,100 (xyz).
- Set Rotation to 90,0,0 (xyz).<br>
Note: Alembic export and import can take a lot of time.

![Import Asset Doc Alembic Import](images/alembic/import_asset_doc_alembic_import.webp)

Alembic example:

![Import Asset Doc Alembic Example](images/alembic/import_asset_doc_alembic_example.webp)


To avoid visibility issues, you can create a Physics Asset.
- Right click on the Skeletal Mesh -> Create -> Physics Asset -> Create and Assign  
![New Physics Asset](images/alembic/new_physics_asset.webp)

## Example Files
- [Example_Alembic.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Alembic.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

![Alembic Export For Unreal Engine](images/alembic/alembic_export_for_unreal_engine.webp)

## Note
Nice to see about Alembic animation:
- Introduction to Alembic | Live Training | Unreal Engine - https://youtu.be/rDHxxk0y2D4
- Light and Shadow - https://polycount.com/discussion/185297/light-and-shadow-for-an-alembic-object-need-help

