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
	# Run this script in Blender to generate and install the addon.
	# Ensure the paths in `addon_directories` point to the correct addon directories.
	# For more details, visit the GitHub repository: https://github.com/xavier150/BBAM

	from pathlib import Path
	import sys
	import platform
	import importlib.util

	# ----------------------------------------------
	# Configuration
	current_only: bool = True # Set to build the addon for the current blender version.

	# Windows
	windows_GitHubBlenderAddon_path_win: str = r"Z:/GitHub Repos/Blender Addons"
	windows_MMVSOther_Path_win: str = r"M:/MMVS_ProjectFiles/Other"

	# Linux
	linux_GitHubBlenderAddon_path: str = r"/mnt/ProjectWorkingFiles/GitHub Repos/Blender Addons"
	linux_MMVSOther_Path: str = r"/media/bleuraven/Macro Micro VR Service/MMVS_ProjectFiles/Other"

	# Detect the current operating system
	current_system = platform.system()

	if current_system == "Windows":
		GitHubBlenderAddon_path = windows_GitHubBlenderAddon_path_win
		MMVSOther_Path = windows_MMVSOther_Path_win
	elif current_system == "Linux":
		GitHubBlenderAddon_path = linux_GitHubBlenderAddon_path
		MMVSOther_Path = linux_MMVSOther_Path
	else:
		raise OSError(f"Unsupported operating system: {current_system}")

	# List of addon directories as relative paths
	addon_directories = [
		(GitHubBlenderAddon_path, r"Blender-For-UnrealEngine-Addons/blender-for-unrealengine"),
	]
	# ----------------------------------------------

	def install_addon(
		base_path: str,
		relative_path: str
	):
		# Install or reinstall the addon
		addon_path = Path(base_path) / relative_path
		script_path = addon_path / "bbam" / "exec" / "install_from_blender.py"
		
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

	for base_path, relative_path in addon_directories:
		install_addon(base_path, relative_path)


   ```
7. Update the variable 'dir' with the correct location and run the script to install.

   ![image](https://github.com/user-attachments/assets/ae7903ef-8154-414b-80e2-5c60334361f0)

