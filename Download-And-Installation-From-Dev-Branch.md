I work on this addon often, and add a lot of functionality.  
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
# Run this script in Blender to generate and install the addon Blender-For-UnrealEngine.
# Ensure the paths in `addon_directories` point to the correct addon directories.
# For more details: https://github.com/xavier150/Blender-For-UnrealEngine-Addons/wiki/Download-And-Installation-From-Dev-Branch

from pathlib import Path
import sys
import importlib.util

# ----------------------------------------------
# Configuration
current_only: bool = True # Set to build the addon for the current blender version.
addon_source_path: Path = Path("/home/bleuraven/Téléchargements/Blender-For-UnrealEngine-Addons-Dev/blender-for-unrealengine")

# ----------------------------------------------
def install_addon(addon_path: Path):
    script_path = addon_path / "bbam" / "exec" / "install_from_blender.py" # Path to the install script
    
    # Prepare arguments for the script
    old_argv = sys.argv.copy()
    sys.argv = [str(script_path), "--current_only", str(current_only)]

    # Run module
    try:
        spec = importlib.util.spec_from_file_location("install_from_blender", str(script_path))
        if spec is None or spec.loader is None:
            raise ImportError(f"Could not load spec or loader for {script_path}")
        module = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(module)
    except Exception as e:
        raise ImportError(f"Failed to execute module from {script_path}: {e}")
    
    # Restore original sys.argv
    sys.argv = old_argv

install_addon(addon_source_path)
```
7. Update the variable 'dir' with the correct location and run the script to install.

   ![image](https://github.com/user-attachments/assets/ae7903ef-8154-414b-80e2-5c60334361f0)

