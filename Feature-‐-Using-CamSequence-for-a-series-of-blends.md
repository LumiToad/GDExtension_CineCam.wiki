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
They will automatically update the children, if they change in order or get freed / instanced.

2D \
![seq2D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/b66c4812-fb49-41b7-bf4a-49a8b89ebcdf)
![seq2D_backwards](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/ccc193a1-bc9f-4fb3-b22b-c5db7e1102f1) \
In 2D you can also setup debug lines, to see the order of the sequence in the editer. \
![seq_editor](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/ec1abe2c-3f60-4a16-bfa7-91814ed1fb1d) 

3D \
![seq3D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/d910341a-f03c-4996-a97c-5647e1531f76)
![seq3D_backwards](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/9c70005b-fb08-4049-a203-5106eecbad6b)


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