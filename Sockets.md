# Create Sockets in Blender
It is possible to create sockets (Static/SkeletalMesh) for your Assets directly in Blender.

Create an Empty object and follow the steps in Unreal Engine Panel > Tools > Socket.

![Socket Interface with Steps](images/sockets/socket_interface_with_steps.webp)

![Skeletal Mesh Socket Process](images/sockets/skeletal_mesh_socket_process.webp)

- About StaticMeshes: [Socket doc](https://docs.unrealengine.com/en-US/WorkingWithContent/Importing/FBX/StaticMeshes/#sockets).
- If a "Not exported" child contains a socket, the socket will not be exported as the child.
- If you change the name of the object that contains a socket you will need to click on the Check potential errors button to update hierarchy name of all the colliders and sockets.

<img src="images/sockets/export_asset_doc_collision.webp">

### Sockets Export

The addon will export the FBX Socket with +90 degrees on X to fix FBX transform issue.  
Depending your workflow you can disable that option in the addon preferences.

<img src="images/sockets/export_asset_doc_socket_90_degrees.webp">

### Sockets Settings

Blender does not allow multiple objects to have the same name. If you need multiple objects with the same socket names, you can set a custom name used at export in the Collisions and Sockets panel.  
For Skeletal Mesh sockets you can use the copy/paste generation in "Tool" -> "Collision and Socket" -> "Copy Skeletal Mesh socket for Unreal" 
And paste directly in your skeletal mesh.

![ExportAssetDocCopySkeletalMeshSocket](images/sockets/copy_skeletal_mesh_socket.webp)

For now, it is not possible to import the sockets directly with the Skeletal Mesh, so you need to use the copy/paste method. This is due to the Python implementation of Unreal Engine which no longer supports adding sockets for skeletal mesh.

## Example Files
- [Example_Socket_glTF.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Socket_glTF.blend) for glTF exports.
- [Example_Socket_fbx.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Socket_FBX_scale001.blend) for FBX exports (With unit scale 0.01).
- [Example_Socket_fbx.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Socket_FBX_scale1.blend) for FBX exports (With unit scale 1.0).

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

