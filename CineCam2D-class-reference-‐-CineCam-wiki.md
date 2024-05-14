### H_CineCam2D
> Inherits: Camera2D < Node2D < CanvasItem < Node < Object

#### Description

This help document refers to [CineCam2D] class! \
Main Camera for the [CineCam2D]. \
Features include camera shaking, camera blending to [H_VirtualCam2D], targeting [H_CamTarget2D] and more. 
 
#### Links
[Link1](https://lnk.bio/LumiToad) \
[Link2](https://www.linkedin.com/in/LumiToad/) \
[Link3](https://github.com/LumiToad)

#### Properties

| Type | Property | Hint | 
| :-- | :-- | :-- | 
| _float_ | [shake_strength](#shake_strength) | - |
| _float_ | [shake_duration](#shake_duration) | - |

#### Methods

| Return | Method | 
| :-- | :-- |
| _void_ | [shake_offset(strength : float, duration : float, ease : Tween.EaseType, trans : Tween.TransitionType)](#shake_offset) |
| _void_ | [shake_zoom(strength : float, duration : float, ease : Tween.EaseType, trans : Tween.TransitionType)](#shake_zoom) |

#### Signals
> * _signal_ blend_completed()\
\
> Emitted when a blend is completed. \
> Will not be emitted for [enum H_CineCam2D.FollowMode] [constant H_CineCam2D.TARGET_BLEND]

> * _signal_ blend_paused()\
\
> Emitted when a blend is paused. \
> Will not be emitted for [enum H_CineCam2D.FollowMode] [constant H_CineCam2D.TARGET_BLEND]

> * _signal_ blend_resumed()\
\
> Emitted when a blend is resumed. \
> Will not be emitted for [enum H_CineCam2D.FollowMode] [constant H_CineCam2D.TARGET_BLEND]

> * _signal_ blend_started()\
\
> Emitted when a blend is completed. \
> Will not be emitted for [enum H_CineCam2D.FollowMode] [constant H_CineCam2D.TARGET_BLEND].

> * _signal_ prioritized_vcam2d_changed(vcam2d: Object, priority: int)()\
\
> Emitted when any registered [H_VirtualCam2D] priority became higher than the previously highest priority [H_VirtualCam2D]. \
 > Returns the [H_VirtualCam2D] with the now highest priority as an integer. \
> See [member H_VirtualCam2D.priority]. \
> \
> It doesn't matter, if this [CineCam2D] acts on it.

> * _signal_ sequence_completed()\
\
> Emitted when a sequence of blends, using [CamSequence2D] was completed. \


> * _signal_ sequence_paused()\
\
> Emitted when a sequence of blends, using [CamSequence2D] was paused. \
> See [method H_CineCam2D.seq_pause]

> * _signal_ sequence_resumed()\
\
> Emitted when a sequence of blends, using [CamSequence2D] was resumed. \
> See [method H_CineCam2D.seq_resume]

> * _signal_ sequence_started()\
\
> Emitted when a sequence of blends, using [CamSequence2D] was started. See: \
> - [method H_CineCam2D.start_sequence] \
> - [method H_CineCam2D.start_sequence_at] \
> - [method H_CineCam2D.seq_blend_to] \
> - [method H_CineCam2D.seq_blend_prev] \
> - [method H_CineCam2D.seq_blend_prev

> * _signal_ sequence_stopped()\
\
> Emitted when a sequence of blends, using [CamSequence2D] was stopped. \
> See [method H_CineCam2D.seq_stop]

> * _signal_ shake_offset_ended()\
\
> Emitted, when the camera shake, using its offset, is finished. See [method H_CineCam2D.shake_offset()]. \
> Has no parameter or return

> * _signal_ shake_offset_started()

> * _signal_ shake_rotation_ended()

> * _signal_ shake_rotation_started()

> * _signal_ shake_zoom_ended()

> * _signal_ shake_zoom_started()



#### Enumerations

> * _enum_  FollowMode: \
> \
> Setings for [member H_CineCam2D.follow_mode]. \
> PRIO refers to the [H_VirtualCam2D] with the highest priority in the [SceneTree] only! \
> TARGET is for [H_CamTarget2D] if it is set in [member H_CineCam2D.target]! \
> \
\
> ' OFF = 0, \
\
> ' PRIO = 1, \
> Will constantly follow the it. \
\
> ' PRIO_ONESHOT = 2, \
> Will follow it once. \
\
> ' PRIO_BLEND = 3, \
> Will blend towards it once, using the data from [member H_VirtualCam2D.blend_data]. \
> If none are given, [member H_CineCam2D.blend_data] will be used. \
\
> ' TARGET = 4, \
\
> ' TARGET_BLEND = 5 \
> Will constantly blend towards the target. \



#### Property Description

> * _float_ <a id="shake_strength">shake_strength<a/> \
> [SET] _set_shake_strength(value) \
> [GET] _get_shake_strength() \
\
> Last set shake strength. \
 

> * _float_ <a id="shake_duration">shake_duration<a/> \
> [SET] _set_shake_duration(value) \
> [GET] _get_shake_duration() \
\
> current timer of shake duration in seconds. \
> will decrease over time 



#### Method Descriptions

> * _void_ <a id="shake_offset">shake_offset(strength : float, duration : float, ease : Tween.EaseType, trans : Tween.TransitionType)</a>\
\
> Shakes the cam. \
> Takes a strength and a duration in seconds. \


> * _void_ <a id="shake_zoom">shake_zoom(strength : float, duration : float, ease : Tween.EaseType, trans : Tween.TransitionType)</a>\
\
> Shakes the cam zoom. \
> \


