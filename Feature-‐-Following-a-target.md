This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

CamTarget:
* [CamTarget2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CamTarget2D-class-reference-%E2%80%90-CineCam-wiki)
* [CamTarget3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CamTarget3D-class-reference-%E2%80%90-CineCam-wiki)

A CineCam can follow a CamTarget. CamTarget nodes are a little bit different from VirtualCam nodes. \
Imagine them as a "carrot on a stick". \
While a VirtualCam is supposed to be a "future setup" of a CineCam, a CamTarget is just a target.

2D \
![target2D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/0bc18a10-e634-425c-a87d-13405fbddf3c) \
3D \
![target3D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/2a728dc9-9588-42a5-bf3f-fbc30210304e)

A CamTarget has an offset and blend speed values from 0.0% to 100.0%. (won't move, if 0.0% on any axis!) \
When a CamTarget is assigned to the target property of a CineCam and follow_mode is set to either TARGET or TARGET_BLEND, the follow is active. \
\
The follow_mode property of the CineCam can be set to either OFF, PRIO, PRIO_ONESHOT, PRIO_BLEND, TARGET, TARGET_BLEND. \
\
For this feature, PRIO, PRIO_ONESHOT and PRIO_BLEND are irrelevant. 

* OFF = The CineCam won't follow anything.
* TARGET = Will constantly teleport the CineCam to the assigned CamTarget.
* TARGET_BLEND = Will constantly blend the CineCam towards assigned CamTarget.

<b>3D ONLY!</b>
> In 3D space you have the option to assign a CamTarget to the CineCam3D target or look_at_target property! \
> If look_at_target is assigned, the camera will look towards the assigned target and the rotation will blend! \
> Set the speed on every axis to 100.0% to disable rotation blending instantly!