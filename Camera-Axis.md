Page in progress...

This is the camera axis curve when you animate the camera:  
![Camera Axis Curve Animated](images/cameras/camera_axis_curve_animated.webp)

As you can see, the curve is constrained to stay within the range of 180 and -180 because it wraps around and cuts the curve when exceeding these limits.
This creates an issue for the camera, as it can produce very heavy motion blur on a single frame when the axis flips from -180 to 180 (or vice versa).

To resolve this, my addon includes a feature called "Fix Camera Axis Flippings" (enabled by default).
![Fix Camera Axis Flippings](images/cameras/fix_camera_axis_flippings.webp)

When exporting, the addon automatically processes the rotation values and recreates a continuous curve for the camera axes, removing any abrupt cuts caused by the -180 to 180 wrapping.
For more detail see `fix_transform_axis_flippings()` in `bfu_camera_data.py`

This is the camera axis curve after applying the axis curve fix:  
![Camera Axis Curve Fixed](images/cameras/camera_axis_curve_fixed.webp)
As you can see, the curve now flows continuously from -90 to 630 without any cuts or wrapping issues. This ensures a clean and smooth animation.
 

## Example Files
- [Example_CameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraShift.blend)
- [Example_Cameras.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Cameras.blend)
- [Example_CamerasDepthOfField.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CamerasDepthOfField.blend)
- [Example_AnimatedCameraShift.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_AnimatedCameraShift.blend)
- [Example_CameraRatioTest.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraRatioTest.blend)
- [Example_CameraAxis.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CameraAxis.blend)
- [Example_CarScene.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_CarScene.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

![Assets Example Car Scene Preview](images/cameras/assets_example_car_scene_preview.webp)


