# Modular skeletal mesh
In the case you need to export several skeletal mesh with the same Skeleton you will have to export earch skeletal mesh with a new armature in Blender.
Exemple with modular character:

<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocModularSkeletalMesh.jpg">
Them in Unreal after export just remplace the skeletal asset of the modular parts by the main skeletal asset. 
<img src="https://github.com/xavier150/Blender-For-UnrealEngine-Addons/blob/master/docs/ExportAssetDocModularSkeletalMesh02.jpg">

You will not need to redo this manipulation when you have to reimport the skeletal mesh.
I plan to make an option to simplify this and have to export a single armature with the all sets.