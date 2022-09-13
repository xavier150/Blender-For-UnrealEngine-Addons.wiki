# Collisions

It possible to create collisions (StaticMesh) for your Assets directly in blender.

1. Create a new mesh, it will be your collider shape. 
	- An asset can contain multiple collider shapes but each collider must use a different object.
2. Select your collider Shape(s) and at the end select the owner object.
3. Open Collisions and Sockets panel and click on the appropriate button to convert the selection to either collider (Converted collider are green and now the child of the asset). 
	- About StaticMeshes: [collision docs](https://docs.unrealengine.com/en-US/WorkingWithContent/Importing/FBX/StaticMeshes/#collision).
	- If you want to create a capsule use 2 sphere in a same object.  
          <img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocCollisionCapsule.gif">
	- If a "Not exported" child contains a collider, the collider will not be exported as the child.
	- If you change the name of the object that contains the collider you will need to click on the Check potential errors button to update hierarchy name of all the colliders and sockets.
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocCollision.jpg">

# Collisions