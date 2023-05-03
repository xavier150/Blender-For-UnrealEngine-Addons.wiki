It is possible in Blender like on some real cameras to offset the camera using Shift X/Y in camera data for get this effect.  
![BlenderCameraShift](https://user-images.githubusercontent.com/7216958/235893007-1c5440a1-2163-4639-a3c2-ecf304ea1f3d.gif)
It not an rotation is a shift. Exemple of use: https://youtu.be/b1rUuvH3fs8

This effect is unfortunately not supported in Unreal Engine currently, so I recommend you not to use the shift.
That said, there are still ways to reproduce this effect in Unreal Engine.

- Duplicate your camera
- Reset the shift values
- And move the focal lenght away so that the previous camera is visible in the new camera  

![CameraUpdate](https://user-images.githubusercontent.com/7216958/235896346-26524260-2a06-4e08-ab4f-20b54078da5a.png)

Now all you have to do is reproduce the effect in Unreal Engine with a process material.
- Create this material  
![image](https://user-images.githubusercontent.com/7216958/235903220-70d6d0c8-a890-45eb-95a7-4dd87503aa5d.png)
- Create an instance that you apply to your camera post process.  
![image](https://user-images.githubusercontent.com/7216958/235903659-f323e838-a350-4ac9-b8ee-312c55bdaedf.png)
- And now set the material instance propertys to replicate the shift effect.  
![image](https://user-images.githubusercontent.com/7216958/235910015-35d0e2ce-ba55-437e-80eb-659caeeb0d00.png)

Here the result:  
![Render_BlenderToUnrealCameraShift](https://user-images.githubusercontent.com/7216958/235913101-0b0d620e-c7dc-4c3f-8e5e-dcf04fcd74d5.gif)  
Note: Since the post process will literally zoom you will have to render with a higher resolution so as not to lose definition.
