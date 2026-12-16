
It is possible to import cameras into Unreal Engine including all tracks like FocalLength or F-stop.  
You can use copy/paste or import script for animated cameras.

## Import with copy/paste
You can copy/paste cameras with the buttons: "Copy active camera for Unreal" or "Copy selected camera(s) for Unreal"  
(Use CTRL+V in Unreal viewport)  
![Export Asset Doc Copy Camera](images/cameras/export_asset_doc_copy_camera.webp)

## Prepare assets for import script.
If you want animated cameras, you need to use the import script to create a sequencer.
![Import Asset Doc Sequencer Script Example](images/cameras/import_asset_doc_sequencer_script_example.webp)

1. Select the camera you want to export.
2. Open the Sidebar panel in 3D View (N), enlarge it.
3. Open Unreal Engine Panel > Object > General.
4. Set the Export Type property to "Export Recursive".
5. Repeat this step for all the cameras you want to export.

![Unreal Engine Panel General](images/cameras/unreal_engine_panel_general.webp)

## Export
1. In the export panel click on "Export For Unreal Engine" 
2. Copy import script with "Copy import script (Assets)"  
![Copy Import Script](images/cameras/copy_import_script.webp)
3. In Unreal Engine paste with Ctrl+V in console and press enter.  
![Paste Script Unreal](images/cameras/paste_script_unreal.webp)

Tada!
![Sequencer Imported](images/cameras/sequencer_imported.webp)

### Notes
- The sequencer will be overridden on each import.  
I strongly recommend using a separate sequencer for your cameras to manage your assets effectively.

- To optimize the export time, there is an option to bake only the frames in the visible cuts. 
This option is enabled by default but can be disabled in the addon preferences.

![Bake Only Visible Cuts](images/cameras/bake_only_visible_cuts.webp)

- The Camera cuts are generated with blender Markers https://docs.blender.org/manual/en/dev/animation/markers.html#bind-camera-to-marker

- More info about unit scale and Depth of Field here: [Camera Depth of Field](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Camera-Depth-of-Field)

- More info about camera shift here: [Camera Shift](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Camera-Shift)

- Test animated camera in Blender and Unreal Engine [Render Blender vs Unreal (Youtube)](https://youtu.be/XAj37R-GOXM)

- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).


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

