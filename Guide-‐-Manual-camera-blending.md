This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

You can blend manually towards a VirtualCam, using the blend_to() method.
If you do that, you have to provide a blend_data.
Either from an external source or you can use CineCam.blend_data / VirtualCam.blend_data

```gdscript
extends CineCam3D

var vcam3d : VirtualCam3D

func _ready():
    vcam3d = %VirtualCam3D
    blend_to(vcam3d, vcam3d.blend_data)
    ## if you want to use the CineCam default blend:
    ## blend_to(vcam3d, blend_data)
```