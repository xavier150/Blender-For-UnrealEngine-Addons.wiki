## Unit Scale issue
For export to Unreal Engine, it is recommended to set scene Unit Scale at 0.01 and therefore to scale your objects and environments.  
In the case of cameras, it will also be necessary to scale the Depth of Field variables such as Focal Length and F-Stop.  
In addon preferences, you can choose to rescale DOF vars at the export with unit scale.  

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/b1bd5b4c-33cf-4e3c-a671-d0e2f1b76481)

(I recommend you to keep on True)

### DOF Test
Here the results, first in Unreal Engine:
```
[Unreal Engine]
Focus Distance: 1600 (1600cm)
Aperture: 0.2
```
![0000](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/88b57bd2-9bc1-4498-ac2f-de912ad1a946)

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
![0001](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/52f1777b-b7cd-49c4-a879-7dc208121351)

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
![0002](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/6eeceacd-c281-4bad-80f7-e000ade322d3)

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
![0003](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/20b02ff2-7e8c-4f23-97fa-e864cea64234)


## Asset Example
- Download: 
- [AssetsExample_CameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CameraShift.blend)
- [AssetsExample_Cameras.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_Cameras.blend)
- [AssetsExample_CamerasDepthOfField.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CamerasDepthOfField.blend)
- [AssetsExample_AnimatedCameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_AnimatedCameraShift.blend)
- [AssetsExample_CameraRatioTest.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CameraRatioTest.blend)
- [AssetsExample_CameraAxis.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CameraAxis.blend)
- [AssetsExample_CarScene.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CarScene.blend)
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CarScene_preview.gif">