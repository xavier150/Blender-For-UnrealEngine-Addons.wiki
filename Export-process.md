# Export process

1. Open the Export panel.
	- You can choose the type of object to export.
2. Click on Check potential errors button.
	- This will update all hierarchy names, correct the bad properties and show the potential errors.
![Export Asset Doc Potential Errors](images/export-process/export_asset_doc_potential_errors.webp)
3. Now click on the Export for UnrealEngine 4 button.
	- Animations, Poses and cameras can take a long time to export.
	- See in the blender system console for more info.
	- At each new export the old files will be overwritten.
![Export Asset Doc Console Log](images/export-process/export_asset_doc_console_log.webp)
4. The files are placed by default at the location of the blender(.blend) file in the folder ExportedFbx.