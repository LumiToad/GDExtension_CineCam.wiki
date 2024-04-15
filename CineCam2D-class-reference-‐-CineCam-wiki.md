### H_CineCam2D
> Inherits: Camera2D < Node2D < CanvasItem < Node < Object

#### Description

This help document refers to [CineCam2D] class! \
Main Camera for the CineCam2D. \
Features include camera shaking, camera scrolls to virtual cameras \
and tweened blending. 
 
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
| _void_ | [shake_cam(strength : float, duration : float)](#shake_cam) |

#### Signals
> * _signal_ shake_ended()\
\
> Emitted, wenn the camera shake is finished. \
> Has no parameter or return




#### Property Description

> * _float_ <a id="shake_strength">shake_strength<a/> \
> [SET] _set_shake_strength(value) \
> [GET] _get_shake_strength() \
\
> Last set shake strength. 

> * _float_ <a id="shake_duration">shake_duration<a/> \
> [SET] _set_shake_duration(value) \
> [GET] _get_shake_duration() \
\
> current timer of shake duration in seconds \
> will decrease over time 



#### Method Descriptions

> * _void_ <a id="shake_cam">shake_cam(strength : float, duration : float)</a>\
\
> Shakes the cam. \
> Takes a strength and a duration in seconds. \


