# Root Bone at Zero
Depending on your use case, you may need to set the root bone's location and rotation to zero in Unreal Engine.  
Below are some presets to help you position the root bone correctly in Blender:

**Note**: You will need to re-import the skeletal meshes and animations after every change.


## Default Blender Root
- **Head**: X=0, Y=0, Z=0  
- **Tail**: X=0, Y=0, Z=1  
- **Roll**: 0°  

![Default Blender Root](https://github.com/user-attachments/assets/b55e6e89-0ad3-4d4f-8dca-9218be4e9370)


### Result in Unreal Engine
**Standard FBX**:  
  - Rotation: (Pitch=0.0, Yaw=0.0, Roll=90.0)  

  ![Standard FBX](https://github.com/user-attachments/assets/7fa1cbe0-e99d-4326-a329-b16f61223267)

**Custom FBX**:  
  - Rotation: (Pitch=90.0, Yaw=-90.0, Roll=-90.0)  

  ![Custom FBX](https://github.com/user-attachments/assets/48fa2f85-b3fd-41a7-b046-390ddd9622d7)

**Standard glTF 2.0 (Recommended)**:
  - Rotation: (Pitch=0.0, Yaw=-00.0, Roll=0.0)  

  ![Custom FBX](https://github.com/user-attachments/assets/286f5856-3d56-4386-8d7e-0b52071590c0)



## Get Root at Zero (Standard FBX)
- **Head**: X=0, Y=0, Z=0  
- **Tail**: X=0, Y=1, Z=0  
- **Roll**: 0°  

![Standard FBX Root at Zero](https://github.com/user-attachments/assets/4e8aa34b-587e-4a1c-954b-61d0166064ff)


## Get Root at Zero (Custom FBX)
- **Head**: X=0, Y=0, Z=0  
- **Tail**: X=1, Y=0, Z=0  
- **Roll**: 90°  

![Custom FBX Root at Zero](https://github.com/user-attachments/assets/0b117c8f-e064-441b-8050-8164176dfc17)


## Get Root at Zero (Standard glTF 2.0 (Recommended))
- **Head**: X=0, Y=0, Z=0  
- **Tail**: X=0, Y=0, Z=1  
- **Roll**: 0°  

![Default Blender Root at Zero](https://github.com/user-attachments/assets/b55e6e89-0ad3-4d4f-8dca-9218be4e9370)


## Add Root Bone Option (Not Recommended)
By default, Blender's standard FBX I/O API exports the armature object as a root bone.  
This addon removes the armature root bone by default. You can modify this behavior in the Addon Preferences:

![Addon Preferences](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/1f261c65-b3c1-4227-be99-fab2b5487031)

You can also specify the desired root bone name and scale.  
**Warning**: If the root bone is named "Armature," Unreal Engine will remove it.

## Notes
- BFU Docs: [Unit Scale](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Unit-Scale)
- BFU Docs: [UE Bone Structure and UE Mannequin](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/UE-Bone-Structure-and-UE-Mannequin)
- For community support and discussions, join the Discord: [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa)