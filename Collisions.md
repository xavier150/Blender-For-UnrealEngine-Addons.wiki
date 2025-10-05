# Collisions

# Create Collisions in Blender
It is possible to create collisions (StaticMesh) for your Assets directly in Blender.

1. Select the mesh you want to add a collision to.
2. Go in Unreal Engine Panel > Object > Collisions.
3. Click "Create [Type] Collision from selection". (This will add created a child object that will be recognized as a collider by Unreal Engine.)
<img width="844" height="518" alt="image" src="https://github.com/user-attachments/assets/e6631bb7-07cf-4d2e-a22a-de5fe1768350" />

You can also directly convert an existing object to a collider.
1. Create a new mesh, it will be your collider shape. 
	- An asset can contain multiple collider shapes but each collider must use a different object.
2. Select your collider Shape(s) and at the end select the owner object.
3. Go in Unreal Engine Panel > Object > Collisions.
4. Click "Convert to [Type]" (This will convert the selected object to collision except the last selected that the collision owner).
	- If you want to create a capsule, use 2 spheres in the same object.  
          <img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/ExportAssetDocCollisionCapsule.gif">
	- If a "Not exported" child contains a collider, the collider will not be exported as the child.
	- If you change the name of the object that contains the collider, you will need to click on the Check potential errors button to update hierarchy name of all the colliders.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/release/docs/ExportAssetDocCollision.jpg">

### Collision Settings
In the collisions settings you can chose if you want keep the original geometry and if you want use world space for specific colliders like the Box.
<img width="945" height="319" alt="image" src="https://github.com/user-attachments/assets/b8f88ac5-eb04-4b36-9331-585deae0ca75" />
<img width="909" height="428" alt="image" src="https://github.com/user-attachments/assets/5b4667e3-4486-4e85-9894-aa57e1503583" />

Here en example video: https://youtu.be/pfeWQfl3ACs

### Note about the box algorithms
To be detected as collider in Unreal Engine the box must be perfect box. So when you create a box collider or convert a mesh as box the addon will create a minimal bounding box.
For this the addon use two algorithms:
- Principal Component Analysis (PCA) oriented bounding box  
	very fast and in the most of cases this algorithm give very good results.  
	But you need to align your mesh with local axis or world axis when use world space or you will have this kind of result:  
	<img width="561" height="239" alt="image" src="https://github.com/user-attachments/assets/06c83974-48db-4c4b-8360-0ac279de015c" />

- Minimum Volume Bounding Box (MVBB) computation  
	This algorithm always give the perfect bounding box but it is exponential slower with the number of faces...
	- 6 faces: <0MS
	- 56 faces: ~0.1MS
	- 4000 faces: 92 seconds...  
	<img width="496" height="212" alt="image" src="https://github.com/user-attachments/assets/d9a986a9-9b6c-4dd2-94d6-6891a8a09c79" />


# Collision Complexity

Simple versus Complex Collision Reference about collision complexity flags and when to use them.
In Unreal Engine, you have access to simple and complex collision shapes. Simple Collision are primitives like cubes, spheres, capsules, and convex hulls. Complex Collision is the trimesh of a given object. By default, Unreal Engine creates both simple and complex shapes, then, based on what the user wants (complex query versus simple query), the physics solver will use the corresponding shape for scene queries and collision tests.

### Usage

In the Static Mesh Collision panel, you can find the settings for Collision Complexity in the Collision category.
![image](https://user-images.githubusercontent.com/7216958/189809972-a3110e32-e77c-4c05-a725-79af2181f4ed.png)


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


## Asset Example
- Download: [AssetsExample_Collisions](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_Collisions)