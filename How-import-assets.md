# Import assets in Unreal engine with python
1. In Blender open the panel Import Script and enter the location where you want to import the assets.
2. Check potential errors and process the export.
3. Open the panel Clipboard Copy and click on appropriate button to easily copy the command for import asset.  
![image](images/how-import-assets/import_script_panel.webp)
4. In Unreal Engine paste and run the command.  
![image](images/how-import-assets/paste_import_command.webp)

# Import assets in Unreal engine (Interchange Pipline)

## Static and Skeletal Meshs
- For Static mesh assets you need to tick **Combine Static Meshs**.
- For Static mesh and Skeletal mesh assets you need to untick **Recompute Normals** and **Recompute Tangents**.

![Static and Skeletal Meshs Export](images/how-import-assets/static_skeletal_mesh_export.webp)


## Animations
- The animation assets should be imported after the skeletal mesh.
- For animations assets, tick **Import Only Animations** and select your Skeleton in Skeleton.
- If you use glTF animation you should set the Animation Sample Rate with the Blender scene animation rate.


![Animation Export](images/how-import-assets/animation_export.webp)


# Import assets in Unreal engine (Old FBX Import)
Depending on the object type, the import parameters are not the same.
- For Static mesh assets you need to tick **Combine Meshs**.
- For Skeletal mesh assets you need to tick Import Morph Targets if you use Shape Keys.
- For both, you need to use **Import Normal and Tangents** at Normal Import Method
- The animation assets should be imported after the skeletal mesh.
- For animations assets, untick **Import Mesh** and select your Skeleton in Skeleton.

![NewFBXDetails](images/how-import-assets/newfbxdetails.webp)

# Import alembic animation in Unreal engine
About alembic animation see the new page: [Alembic animation](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Alembic)

# Import Blender cameras in Unreal engine Sequencer with python
Please see this page: [Cameras](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Cameras)