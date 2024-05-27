This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

Any VirtualCam node has all the properties of a regular camera as dummy data. \
They won't do anything, but a CineCam can copy these data, using the apply_vcam2D_data() / apply_vcam3D_data() method. \
\
The method will return a log as a String.

```gdscript
extends CineCam3D

var vcam3d : VirtualCam3D

func _ready():
    vcam3d = %VirtualCam3D
    var log = apply_vcam3d_data(vcam3d)
    ## This method will return a log of the applied data, as a string.
    print(log)
```