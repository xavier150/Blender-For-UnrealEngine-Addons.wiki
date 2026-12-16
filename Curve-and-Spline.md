Like cameras, it is possible to import splines into Unreal Engine.
You can use copy/paste

## Import with copy/paste
You can copy/paste splines and curves with the buttons: 
- "Copy active spline for Unreal" or "Copy selected spline(s) for Unreal"  
- Use CTRL+V in Unreal actor components to paste it as a component. You can also paste it in a Blueprint actor.
![Copy Spline Button](images/curve-spline/copy_spline_button.webp)

## Notes
 - Bezier and Poly curves work natively in Unreal Engine, but NURBS curves will be resampled.
Resampled curves require a lot more points. The addon resample the curve at export using a resolution of 12 between the points.  
So if you can, I recommend not using NURBS curves to avoid altering the optimization of your game.

Bezier in Blender|NURBS curves in Blender|Poly curves in Blender
:-------------------------:|:-------------------------:|:-------------------------:
![Bezier Blender](images/curve-spline/bezier_blender.webp)|![NURBS Blender](images/curve-spline/nurbs_blender.webp)|![Poly Curves Blender](images/curve-spline/poly_curves_blender.webp)
Bezier in Unreal Engine|NURBS curves in Unreal Engine|Poly curves in Unreal Engine
![Bezier Unreal](images/curve-spline/bezier_unreal.webp)|![NURBS Unreal](images/curve-spline/nurbs_unreal.webp)|![Poly Curves Unreal](images/curve-spline/poly_curves_unreal.webp)

- The addon cannot calculate the constant length with the same precision as in Unreal Engine.  
    So I recommend you to calculate it with a simple edit as in this gif:
![Simple Spline Edit](images/curve-spline/simple_spline_edit.webp)


## Example Files
- [Example_Splines.blend](https://github.com/xavier150/Blender-For-UnrealEngine-Examples/raw/main/blender_files/Example_Splines.blend)

You can find other files in the example files repository: [Example files repository](https://github.com/xavier150/Blender-For-UnrealEngine-Examples)

![Asset Example Splines](images/curve-spline/asset_example_splines.webp)


