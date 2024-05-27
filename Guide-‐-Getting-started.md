This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

Every Feature of the CineCam GDExtension requires at least a CineCam and a VirtualCam. \
**_The CineCam has to be lower than at least one VirtualCam in the SceneTree at the start of the scene!_** \
\
A CineCam inherits from a normal camera. So you can use it as any normal camera. \
\
You can now setup VirtualCam nodes, either as a future setup for a camera, using the Camera dummy data of the VirtualCam, \
or as spots in the room, where the CineCam can either teleport or blend to. \
\
See the [example project](https://github.com/LumiToad/CineCam_Example) for reference! \