Like cameras, it is possible to import splines into Unreal Engine.
You can use copy/paste

## Import with copy/paste
You can copy/paste splines and curves with the buttons: 
- "Copy active spline for Unreal" or "Copy selected spline(s) for Unreal"  
- Use CTRL+V in Unreal actor components to paste it as a component. You can also paste it in a Blueprint actor.
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/934c73ff-3d56-4d28-b871-e140b9012f1a)

## Notes
 - Bezier and Poly curves work natively in Unreal Engine, but NURBS curves will be resampled.
Resampled curves require a lot more points. The addon resample the curve at export using a resolution of 12 between the points.  
So if you can, I recommend not using NURBS curves to avoid altering the optimization of your game.

Bezier in Blender|NURBS curves in Blender|Poly curves in Blender
:-------------------------:|:-------------------------:|:-------------------------:
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/bd61e2a5-e9e4-41a2-b5cc-6c27fdc2f8b3)|![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c6837b79-efa4-42c2-88e7-d9a3fd84b23e)|![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/bddd31df-6c63-4ce5-a324-63b08d884f61)
Bezier in Unreal Engine|NURBS curves in Unreal Engine|Poly curves in Unreal Engine
![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c02880e5-440c-4a9d-9cec-4279c1b34ba8)|![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/1a394849-4146-4180-82e4-89b9ad9926aa)|![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/bb87d887-22fd-47ac-bd77-ba6dcf96306d)

- The addon cannot calculate the constant length with the same precision as in Unreal Engine.  
    So I recommend you to calculate it with a simple edit as in this gif:
![SimpleSplineEditToRecalculateLength](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/c7f31397-ff02-4595-8fc7-9bcd16b67db8)


## Asset Example
- Download: 
- [AssetsExample_Splines.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/raw/release/docs/Examples/AssetsExample_Splines.blend)

![image](https://github.com/xavier150/Blender-For-UnrealEngine-Addons/assets/7216958/29d2c4b0-8185-4a76-97d5-c5ab99688df1)
