It is possible in Blender, like on some real cameras, to offset the camera using Shift X/Y in camera data to get this effect.  
![BlenderCameraShift](https://user-images.githubusercontent.com/7216958/235893007-1c5440a1-2163-4639-a3c2-ecf304ea1f3d.gif)
It's not a rotation, it's a shift. Example of use: https://youtu.be/b1rUuvH3fs8

This effect is unfortunately not supported in Unreal Engine by default. 

To reproduce this effect in Unreal Engine it is possible to use the ArchViz Tools or trick the shift with a Post Process.

## Native support
Unreal Engine added support for camera shift in version 5.5. 
It is possible to use SensorVerticalOffset and SensorHorizontalOffset to control camera shift in Unreal Engine.
I updated my addon to support it, you need to use at least version 4.4.5.

Result in sequencer.
![CameraShift_2](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/28f37108-1822-4d92-a9f8-0c0b8f51604f)

## ArchViz Tools (Old method, not recommended)
The plugin [ArchViz Tools](https://www.unrealengine.com/marketplace/en-US/product/archvis-tools) Include a camera that can be shifted and animated in sequencer.  
My plugin supports it, you just need to set the camera type as "Archvis".  

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/ef568de5-d944-44be-98d7-06c56690029d)
Result in sequencer.
![CameraShift_2](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/28f37108-1822-4d92-a9f8-0c0b8f51604f)

## Post Process trick (Old method, not recommended)
The post process trick is a bad way because you will lose optimization, quality, and you need to animate the shift yourself.

- Duplicate your camera
- Reset the shift values
- And move the focal length away so that the previous camera is visible in the new camera  

![CameraUpdate](https://user-images.githubusercontent.com/7216958/235896346-26524260-2a06-4e08-ab4f-20b54078da5a.png)

Now all you have to do is reproduce the effect in Unreal Engine with a process material.
- Create this material  
![image](https://user-images.githubusercontent.com/7216958/235920297-a084039c-c11a-4b16-ad3e-1e831f0c64a7.png)
- Create an instance that you apply to your camera post process.  
![image](https://user-images.githubusercontent.com/7216958/235903659-f323e838-a350-4ac9-b8ee-312c55bdaedf.png)
- And now set the material instance properties to replicate the shift effect.

Here the result:  
![Render_BlenderToUnrealCameraShift](https://user-images.githubusercontent.com/7216958/235913101-0b0d620e-c7dc-4c3f-8e5e-dcf04fcd74d5.gif)  
Note: Since the post process will literally zoom you will have to render with a higher resolution so as not to lose definition.

## Post Process math part

If you want to have perfect precision you will have to do a little math, here is what I did in my case.
Property in my old camera: 
- Focal_Length: 34.8119 mm 
- Shift_X: -0.189763
- Shift_Y: -0.201715
- Video_Ratio: 16/9 = 1.7777

Property in my new camera: 
- Focal_Length: 20.272 mm
- Shift_X: 0.0
- Shift_Y: 0.0
- Video_Ratio: 16/9 = 1.7777

The value I need set in my post process material:
- Scale = 1.7172 = 34.8119 / 20.272
- Shift_X = -0.1104 = 0.5823*-0.189763
- Shift_Y = -0.2088 = 0.5823*-0.201715*1.7777  

![image](https://user-images.githubusercontent.com/7216958/235918897-6e7b569c-d04d-420e-9ab0-b7899831dced.png)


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