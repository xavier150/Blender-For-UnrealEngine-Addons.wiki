# Videos
- [How Import Blender assets to Unreal Engine](https://youtu.be/2ehb2Ih3Nbg)
- [How Import Blender camera to Unreal Sequencer](https://youtu.be/Xx_9MQu2EkM)

# Import Blender camera to Unreal with copy/paste
![ExportAssetDocCopyCamera](https://user-images.githubusercontent.com/7216958/168479189-29c0d147-4893-4653-809f-ff21147a7580.png)


# Import Blender camera to Unreal Sequencer with python
It is possible to import complete sequence from blender to unreal with camera cut management and animations on special tracks like FOV (FocalLength), Aperture (F-stop), and Focus Distance. The Camera cuts are generated with Markers https://docs.blender.org/manual/en/dev/animation/markers.html#bind-camera-to-marker

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ImportAssetDocSequencerScriptExample.gif">

1. In Blender open the panel Import Script and define the location where you want to import the sequencer into Unreal Engine with the name.
2. Select your scene camera and set the Export type property on "Export recursive". Now repeat the task for all the camera.
3. Check potential errors and process the export.
4. Open the panel Clipboard Copy and click on appropriate button to easily copy the command for import sequencer.

5. In Unreal Engine open Output Log. Window > Developer Tools > Output Log
6. In Output Log run the command (Cmd type): 
	- `py "C:\[Folder]\ImportSequencerScript.py"` with your ImportSequencerScript file location. 
	- The file ImportAssetScript.py is placed by default at the location of the blender file in folder ExportedFbx\
7. Please note that the sequencer will be override on each import. I strongly recommend to use a separate sequencer for your cameras
	- So you can manage your assets in a sequencer and keep another sequencer to override for your cameras.

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/d9d42f92-494b-4d11-94cb-5ccdf7bf5aad)

To optimize the export time, there is an option for bake only the frames in the visible cuts.

![CamerasDocBakeOnlyVisibleCutsOffOn](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c45c5478-959b-43fd-a826-2f1f3c999a08)

This is done by default but can be disabled in the addon preferences. Camera -> Bake Only Visible Cuts