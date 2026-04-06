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

For the moment I don't have a true API.  
If you have some tips and suggestions don't hesitate to contact me.