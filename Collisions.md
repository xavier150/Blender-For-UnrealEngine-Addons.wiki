# Create Collisions in Blender
It is possible to create collisions (StaticMesh) for your Assets directly in Blender.

Create an Empty object and follow the steps in Unreal Engine Panel > Tools > Collision.

![Collision Interface with Steps](images/collisions/collision_interface_with_steps.webp)

- You can create collision: (This will add a child object that will be recognized as a collider by Unreal Engine.)

![Create Collision Interface](images/collisions/create_collision_interface.webp)

- Or convert an existing mesh to a collision.

![Export Asset Doc Collision Capsule](images/collisions/export_asset_doc_collision_capsule.webp)

- If you want to create a capsule, use 2 spheres in the same object.  
- If a "Not exported" child contains a collider, the collider will not be exported as the child.
- If you change the name of the object that contains the collider, you will need to click on the Check potential errors button to update hierarchy name of all the colliders.

![Export Asset Doc Collision](images/collisions/export_asset_doc_collision.webp)

### Collision Settings

In the collisions settings you can chose if you want keep the original geometry and if you want use world space for specific colliders like the Box.

![Collision Settings 1](images/collisions/collision_settings_1.webp)

![Collision Settings 2](images/collisions/collision_settings_2.webp)

Here en example video: https://youtu.be/pfeWQfl3ACs

### Note about the box algorithms
To be detected as a collider in Unreal Engine, the box must be a perfect box. So when you create a box collider or convert a mesh as box the addon will create a minimal bounding box.
For this the addon use two algorithms:
- Principal Component Analysis (PCA) oriented bounding box  
	Very fast and in most cases this algorithm gives very good results.  
	But you need to align your mesh with local axis or world axis when using world space or you will have this kind of result:  

	![PCA Bounding Box](images/collisions/pca_bounding_box.webp)

- Minimum Volume Bounding Box (MVBB) computation  
	This algorithm always gives the perfect bounding box but it is exponentially slower with the number of faces...
	- 6 faces: <0MS
	- 56 faces: ~0.1MS
	- 4000 faces: 92 seconds...  

	![MVBB Computation](images/collisions/mvbb_computation.webp)


# Collision Complexity

Simple versus Complex Collision Reference about collision complexity flags and when to use them.
In Unreal Engine, you have access to simple and complex collision shapes. Simple Collision are primitives like cubes, spheres, capsules, and convex hulls. Complex Collision is the trimesh of a given object. By default, Unreal Engine creates both simple and complex shapes, then, based on what the user wants (complex query versus simple query), the physics solver will use the corresponding shape for scene queries and collision tests.

### Usage

In the Static Mesh Collision panel, you can find the settings for Collision Complexity in the Collision category.

![Static Mesh Collision Panel](images/collisions/static_mesh_collision_panel.webp)


Setting | Description
-- | --
Project Default | Using the project's physics settings, this will cause simple collision requests to use simple collision, and complex requests to use complex collision; the "default" behavior.
Simple And Complex | This flag enables the creation of simple and complex shapes, using simple shapes for regular scene queries and collision tests, and using complex (per poly) shapes for complex scene queries.
Use Simple Collision As Complex | This means that if a complex query is requested, the engine will still query against simple shapes; basically ignoring the trimesh. This helps save memory since we don't need to bake the trimesh and can improve performance if the collision geometry is simpler.
Use Complex Collision As Simple | This means that if a simple query is requested, the engine will query against complex shapes; basically ignoring the simple collision. This allows us to use the trimesh for the physics simulation collision. Note that if you are using UseComplexAsSimple you cannot simulate the object, but you can use it to collide with other simulated (simple) objects.

For example, in the image below the chair on the left has simple collision, and when the Pawn above it falls onto it, it will slide off the large angled surface that covers the seat. However; the chair on the right is using Use Complex Collision As Simple, and when the Pawn above it falls, it will land on the seat of the chair and stay there.

![SimpleVsComplex](https://docs.unrealengine.com/4.27/Images/InteractiveExperiences/Physics/SimpleVsComplex/exImage.png)

## Notes
- UE Docs: [FBX Collision](https://dev.epicgames.com/documentation/en-us/unreal-engine/fbx-static-mesh-pipeline-in-unreal-engine)
- UE Docs: [Interchange Collision](https://dev.epicgames.com/documentation/en-us/unreal-engine/interchange-import-reference-in-unreal-engine)
- UE Docs: [Simple versus Complex Collision](https://dev.epicgames.com/documentation/en-us/unreal-engine/simple-versus-complex-collision-in-unreal-engine)
- For community support and discussions, join the discord [BleuRaven Side Projects](https://discord.com/invite/XuYeGCFtxa).


## Example Files
- Download: [Example_Collisions.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Collisions.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)


