# Import Blender camera to Unreal with copy/paste
It is possible to import camera into unreal engine via a simple copy paste.
![ExportAssetDocCopyCamera](https://user-images.githubusercontent.com/7216958/168479189-29c0d147-4893-4653-809f-ff21147a7580.png)


# Import Blender camera to Unreal Sequencer with python
It is possible to import complete sequence from blender to unreal with camera cut management and animations on special tracks like FOV (FocalLength), Aperture (F-stop), and Focus Distance. The Camera cuts are generated with Markers https://docs.blender.org/manual/en/dev/animation/markers.html#bind-camera-to-marker

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ImportAssetDocSequencerScriptExample.gif">

1. Blender Setup
    - Open Blender and navigate to the Import Script panel.
    - Define the location where you want to import the sequencer into Unreal Engine with a name.
2. Export Cameras
    - Select your scene camera and set the Export type property to "Export recursive".
    - Repeat this step for all the cameras you want to export.
3. Error Check and Export
    - Check for potential errors in your setup.
    - Process the export.
4. Clipboard Copy
    - Open the Clipboard Copy panel.
    - Click the button "Copy import script (sequencer)" to copy the import command.
5. Unreal Engine Setup
    - In Unreal Engine open Output Log. Window > Output Log
    - In the Output Log, use CTRL+V and run the command (Cmd type)  
	`py "C:\[Folder]\ImportSequencerScript.py"`  
	Use  Replace [Folder] with the actual file location of your ImportSequencerScript.

Please note that the sequencer will be overridden on each import.
We strongly recommend using a separate sequencer for your cameras to manage your assets effectively.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/d9d42f92-494b-4d11-94cb-5ccdf7bf5aad)

### Optimization
To optimize the export time, there is an option to bake only the frames in the visible cuts. This option is enabled by default but can be disabled in the addon preferences.

![CamerasDocBakeOnlyVisibleCutsOffOn](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c45c5478-959b-43fd-a826-2f1f3c999a08)

### Additional Tips

- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).

## Asset Exemple
- Download: 
- [AssetsExample_Cameras.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_Cameras.blend)
- [AssetsExample_CameraRatioTest.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CameraRatioTest.blend)
- [AssetsExample_CarScene.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CarScene.blend)
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_CarScene_preview.gif">