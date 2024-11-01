I work on this addon often and add a lot of functionality.  
If you want to test the work in progress, you can try the development branch.

## Get the dev addon files.
1. Go to the [Github page](https://github.com/xavier150/Blender-For-UnrealEngine-Addons) and switch the branch to "Dev".

   ![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/b582bf78-e91a-42c9-9cce-6c0483cf36d3)

2. Download the source files as a ZIP file.
3. Extract the content.

## Build and Install the Addon from Blender
4. Open Blender.
5. Go to the Scripting workspace and create a new text file.
6. Paste the following script:

   ```python
   # Run this script in Blender to build and install Blender For Unreal Engine.
   import os
   import importlib.util

   # /!\ Replace with the addon location /!\
   dir = r"C:\Users\BleuRaven\Downloads\Blender-For-UnrealEngine-Addons-Dev\blender-for-unrealengine"

   script_path = os.path.join(dir, "bbam/exec/install_from_blender.py")
   spec = importlib.util.spec_from_file_location("install_from_blender", script_path)
   module = importlib.util.module_from_spec(spec)
   spec.loader.exec_module(module)
   ```
7. Update the variable 'dir' with the correct location and run the script to install.

   ![image](https://github.com/user-attachments/assets/ae7903ef-8154-414b-80e2-5c60334361f0)

