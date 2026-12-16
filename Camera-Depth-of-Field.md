## Unit Scale issue
For export to Unreal Engine, it is recommended to set scene Unit Scale at 0.01 and therefore to scale your objects and environments.  
In the case of cameras, it will also be necessary to scale the Depth of Field variables such as Focal Length and F-Stop.  
In addon preferences, you can choose to rescale DOF vars at the export with unit scale.  

![Rescale DOF Vars](images/cameras/rescale_dof_vars.webp)

(I recommend you to keep on True)

### DOF Test
Here the results, first in Unreal Engine:
```
[Unreal Engine]
Focus Distance: 1600 (1600cm)
Aperture: 0.2
```
![DOF 0000 Unreal Engine](images/cameras/dof_0000_unreal_engine.webp)

DOF in blender before export. Good but do not use unit scale at 0.01
```
[Blender]
Focus Distance: 16.0 (16 m)
F-Stop: 0.2
----------------
Unit Scale: 1.0
Scene Scale: 1.0
Scale F-Stop and Focus Distance with Unit Scale: On

[Unreal Engine]
Focus Distance: 1600 (1600cm)
Aperture: 0.2
```
![DOF 0001 Unit Scale 0.01](images/cameras/dof_0001_unit_scale_0_01.webp)

Unit scale at 0.01 and bigger values but keep the same result in Blender and Unreal Engine. <-- RECOMMENDED
```
[Blender]
Focus Distance: 1600.0 (16m)
F-Stop: 0.002
----------------
Unit Scale: 0.01
Scene Scale: 100.0
Scale F-Stop and Focus Distance with Unit Scale: ON

[Unreal Engine]
Focus Distance: 1600 (1600cm)
Aperture: 0.2
```
![DOF 0002 Recommended](images/cameras/dof_0002_recommended.webp)

Unit scale at 0.01 and keep default values but wrong result in Blender before import.
```
[Blender]
Focus Distance: 16.0 (0.16m)
F-Stop: 0.2
----------------
Unit Scale: 0.01
Scene Scale: 100.0
Scale F-Stop and Focus Distance with Unit Scale: OFF

[Unreal Engine]
Focus Distance: 1600 (1600cm)
Aperture: 0.2
```
![DOF 0003 Unit Scale Off](images/cameras/dof_0003_unit_scale_off.webp)


## Example Files
- Download: 
- [Example_CameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraShift.blend)
- [Example_Cameras.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Cameras.blend)
- [Example_CamerasDepthOfField.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CamerasDepthOfField.blend)
- [Example_AnimatedCameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_AnimatedCameraShift.blend)
- [Example_CameraRatioTest.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraRatioTest.blend)
- [Example_CameraAxis.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraAxis.blend)
- [Example_CarScene.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CarScene.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

![Assets Example Car Scene Preview](images/cameras/assets_example_car_scene_preview.webp)
