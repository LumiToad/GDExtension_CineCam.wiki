This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

CamSequence:
* [CamSequence2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CamSequence2D-class-reference-%E2%80%90-CineCam-wiki)
* [CamSequence3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CamSequence3D-class-reference-%E2%80%90-CineCam-wiki)

You can use a CamSequence node in combination with VirtualCam nodes, to create a series of blends. \
Create a CamSequence node and attach VirtualCam nodes as children. \
They will automatically update the children, if they change in order or get freed / instanced. \
\
Then assign a CamSequence node to the current_sequence property of a CineCam. \
Using the cinecam start_sequence() method, you can start the sequence. \
See the corresponding methods in CineCam to see all your options.

```gdscript
extends CineCam2D

func _ready():
    current_sequence = %CamSequence2D
    start_sequence()
    ## You can start a sequence in reverse.
    ## start_sequence(true)
    ## Also you can start at a specified index. (also compatible with backwards)
    ## start_sequence_at(true, 3)
```