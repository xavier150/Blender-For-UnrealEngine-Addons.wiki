You can use python scripts to set up and export.

Example:
```python
import bpy

# Export only the static mehes
bpy.context.scene.bfu_use_static_export = True
bpy.context.scene.bfu_use_static_collection_export = False
bpy.context.scene.bfu_use_skeletal_export = False
bpy.context.scene.bfu_use_animation_export = False
bpy.context.scene.bfu_use_alembic_export = False
bpy.context.scene.bfu_use_groom_simulation_export = False
bpy.context.scene.bfu_use_camera_export = False
bpy.context.scene.bfu_use_spline_export = False

bpy.context.scene.bfu_use_text_export_log = True
bpy.context.scene.bfu_use_text_import_asset_script = True
bpy.context.scene.bfu_use_text_import_sequence_script = True
bpy.context.scene.bfu_use_text_additional_data = True

# Ignore selection filter
bpy.context.scene.bfu_export_selection_filter = "default"

# Process the export
bpy.ops.object.exportforunreal()
```

To know the properties and operators of the addon, you can enable the developer extras and python tooltips in the preferences.
- In Blender -> Edit -> Preferences -> Interfaces. Check the "Developer Extras" and "Python Tooltips".

Then in the buttons you can right click -> "Copy Python Command" to have the python command for the button you want to use.  
And for the properties: right click -> "Copy Full Data Path" to have the data path of the property you want to use.

## Operators for external scripts

Version 4.4.9 adds operators that can be called from external Python scripts:

```python
# Check for potential issues without opening the popup
bpy.ops.object.checkpotentialissues(show_popup=False)

# Print the absolute paths used by the Unreal import scripts
bpy.ops.object.print_import_asset_data_path()
bpy.ops.object.print_import_asset_script_path()

# Print import paths or preview the planned export and Unreal import paths as JSON
bpy.ops.object.get_export_paths()
bpy.ops.object.preview_export_paths()
```

`get_export_paths()` prints both import file paths as JSON. `preview_export_paths()` prints the planned asset export and Unreal import paths as JSON.

## Resolved export procedures (version 5.0.0+)

Starting with version **5.0.0**, read-only properties expose the procedure that
will be used for a particular export type. When the saved procedure is `auto`,
the result follows the corresponding add-on preference; otherwise it is the
explicitly selected procedure.

```python
import bpy

cube = bpy.data.objects["Cube"]
print(cube.bfu_static_export_procedure)           # e.g. "auto"
print(cube.bfu_resolved_static_export_procedure)  # e.g. "standard_gltf"

collection = bpy.data.collections["Collection"]
print(collection.bfu_resolved_static_collection_export_procedure)
```

| Export type | Read-only property | Data |
| --- | --- | --- |
| Static Mesh | `bfu_resolved_static_export_procedure` | Object |
| Skeletal Mesh and Animation | `bfu_resolved_skeleton_export_procedure` | Object |
| Camera | `bfu_resolved_camera_export_procedure` | Object |
| Spline | `bfu_resolved_spline_export_procedure` | Object |
| Alembic Animation | `bfu_resolved_alembic_export_procedure` | Object |
| Groom | `bfu_resolved_groom_export_procedure` | Object |
| Static Mesh Collection | `bfu_resolved_static_collection_export_procedure` | Collection |

Possible results depend on the export type: `standard_gltf`, `standard_fbx`,
`standard_alembic`, or `additional_data_only`. These properties do not determine
the asset type or whether the data is exportable. If a getter fails, Blender
reports the error in its console and returns an empty string.