This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

A CineCam can follow a VirtualCam or blend towards it, using the priority property of the VirtualCam.


2D \
![prio_blend2D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/3e3142ef-dd92-4de6-94e2-6ec2e43444b0) \
3D \
![prio_blend3D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/0c7fa675-e806-4bc5-9c9c-70f727352005) 

The follow_mode property of the CineCam can be set to either OFF, PRIO, PRIO_ONESHOT, PRIO_BLEND, TARGET, TARGET_BLEND. \
For this feature, TARGET and TARGET_BLEND are irrelevant.

The selected VirtualCam is the VirtualCam with the highest priority.

* OFF = The CineCam won't follow anything.
* PRIO = Will teleport the CineCam to the selected VirtualCam each frame, without any blending.
* PRIO_ONESHOT = Will blend the CineCam to the selected VirtualCam once. \
The blend won't change, even if the VirtualCam moves during or after the blend.
* PRIO_BLEND = Will constantly blend the CineCam to the selected VirtualCam.

<b>3D ONLY!</b>
> If is_blend_rotation is set in blend_data, the blend will also rotate to match the selected VirtualCam. \
> The Z-Axis will be inverted, since the camera looking direction is the opposite.

<b>2D ONLY!</b>
> If is_blend_rotation is set in blend_data, the Camera2D ignore_rotation must be set to false!

If the priority of any VirtualCam changes, either because the priority actually changes, \
or because a VirtualCam was freed / instanced, the CineCam will instantly react on it, at given settings.