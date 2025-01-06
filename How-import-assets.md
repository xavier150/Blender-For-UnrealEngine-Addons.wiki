# Import assets in Unreal engine (Interchange Pipline)
In Progress...


# Import assets in Unreal engine (Old FBX Import)
Depending on the object type, the import parameters are not the same.
- For Static mesh assets you need tick CombineMeshs.
- For Skeletal mesh assets you need tick Import Morph Targets if you use Shape Keys.
- For the both you need use **Import Normal and Tangents** at Normal Import Method
- The animation assets should be imported after the skeletal mesh.
- For animations assets untick Import Mesh and select you Skeleton in Skeleton.
![Import Options](https://user-images.githubusercontent.com/7216958/234401979-7ee030fb-02d2-4f53-832b-28e295258e25.png)


About alembic animation see the new page: [Alembic animation](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Alembic)

# Import assets in Unreal engine with python
1. In Blender open the panel Import Script and enter the location where you want to import the assets.
2. Check potential errors and process the export.
3. Open the panel Clipboard Copy and click on appropriate button to easily copy the command for import asset.  
![image](https://user-images.githubusercontent.com/7216958/234402903-30b54fc1-b7c6-4324-9932-23a4aa637aeb.png)
4. In Unreal Engine paste and run the command.  
![image](https://user-images.githubusercontent.com/7216958/234403363-873fce65-bbbe-4108-890c-3bceae495ac0.png)

# Import Blender camera to Unreal Sequencer with python
New page: [Cameras](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Cameras)