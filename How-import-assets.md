# Import assets in Unreal engine with python
1. In Blender open the panel Import Script and enter the location where you want to import the assets.
2. Check potential errors and process the export.
3. Open the panel Clipboard Copy and click on appropriate button to easily copy the command for import asset.  
![image](https://user-images.githubusercontent.com/7216958/234402903-30b54fc1-b7c6-4324-9932-23a4aa637aeb.png)
4. In Unreal Engine paste and run the command.  
![image](https://user-images.githubusercontent.com/7216958/234403363-873fce65-bbbe-4108-890c-3bceae495ac0.png)

# Import assets in Unreal engine (Interchange Pipline)

## Static and Skeletal Meshs
- For Static mesh assets you need to tick **Combine Static Meshs**.
- For Static mesh and Skeletal mesh assets you need to untick **Recompute Normals** and **Recompute Tangents**.

![Static and Skeletal Meshs Export](https://github.com/user-attachments/assets/2e461223-471a-45b7-8495-a2ca6b8643f4)


## Animations
- The animation assets should be imported after the skeletal mesh.
- For animations assets, tick **Import Only Animations** and select your Skeleton in Skeleton.
- If you use glTF animation you should set the Animation Sample Rate with the Blender scene animation rate.


![Animation Export](https://github.com/user-attachments/assets/f009f368-d90e-4f2b-9b32-07d56bf7308f)


# Import assets in Unreal engine (Old FBX Import)
Depending on the object type, the import parameters are not the same.
- For Static mesh assets you need to tick **Combine Meshs**.
- For Skeletal mesh assets you need to tick Import Morph Targets if you use Shape Keys.
- For both, you need to use **Import Normal and Tangents** at Normal Import Method
- The animation assets should be imported after the skeletal mesh.
- For animations assets, untick **Import Mesh** and select your Skeleton in Skeleton.

![NewFBXDetails](https://github.com/user-attachments/assets/7bb094ec-0494-4506-9f19-06dfc78803e5)

# Import alembic animation in Unreal engine
About alembic animation see the new page: [Alembic animation](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Alembic)

# Import Blender cameras in Unreal engine Sequencer with python
Please see this page: [Cameras](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Cameras)