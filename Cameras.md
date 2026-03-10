
It is possible to import cameras into Unreal Engine including all tracks like FocalLength or F-stop.  
You can use copy/paste or import script for animated cameras.

## Import with copy/paste
You can copy/paste cameras with the buttons: "Copy active camera for Unreal" or "Copy selected camera(s) for Unreal"  
(Use CTRL+V in Unreal viewport)  
![ExportAssetDocCopyCamera](https://user-images.githubusercontent.com/7216958/168479189-29c0d147-4893-4653-809f-ff21147a7580.png)

## Prepare assets for import script.
If you want animated cameras, you need to use the import script to create a sequencer.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/ImportAssetDocSequencerScriptExample.gif">

1. Select the camera you want to export.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".
5. Repeat this step for all the cameras you want to export.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/4f943858-297f-471a-a5e7-aa64ac466cf4)

## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![image](https://user-images.githubusercontent.com/7216958/235933414-a6de54c3-df9a-4528-9020-cee5ccaa0258.png)  
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![image](https://user-images.githubusercontent.com/7216958/235933825-f562351f-b5a2-49a1-a0c6-0f68b3db8985.png)

Tada!
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/d9d42f92-494b-4d11-94cb-5ccdf7bf5aad)

### Notes
- The sequencer will be overridden on each import.  
I strongly recommend using a separate sequencer for your cameras to manage your assets effectively.

- To optimize the export time, there is an option to bake only the frames in the visible cuts. 
This option is enabled by default but can be disabled in the addon preferences.

![CamerasDocBakeOnlyVisibleCutsOffOn](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c45c5478-959b-43fd-a826-2f1f3c999a08)

- The Camera cuts are generated with blender Markers https://docs.blender.org/manual/en/dev/animation/markers.html#bind-camera-to-marker

- More info about unit scale and Depth of Field here: [Camera Depth of Field](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Camera-Depth-of-Field)

- More info about camera shift here: [Camera Shift](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Camera-Shift)

- Test animated camera in Blender and Unreal Engine [Render Blender vs Unreal (Youtube)](https://youtu.be/XAj37R-GOXM)

- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).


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