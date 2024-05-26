### CamSequence2D
> Inherits: < [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html) < [CanvasItem](https://docs.godotengine.org/en/stable/classes/class_canvasitem.html) < [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

#### Description

This help document refers to [CamSequence2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CamSequence2D-class-reference-%E2%80%90-CineCam-wiki/) class! \
This node is only useful in combination with [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) and [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki). \
Attach [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) nodes to this sequence. Then a [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki) can access it using various methods. \
Will automatically reload the internal array of virtual cameras on [Node.NOTIFICATION_CHILD_ORDER_CHANGED](https://docs.godotengine.org/en/stable/classes/class_node.html#class-node-constant-notification-child-order-changed). 
 
#### Links
[Link1](https://lnk.bio/LumiToad) \
[Link2](https://www.linkedin.com/in/LumiToad/) \
[Link3](https://github.com/LumiToad)

#### Properties

| Type | Property | Hint | 
| :-- | :-- | :-- | 
| _int_ | [current_idx](#current_idx) | default: 0 |

#### Methods

| Return | | 
| :-- | :-- |
| _[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)_ | [current_vcam()](#current_vcam) |
| _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)]_ | [get_vcam2d_array()](#get_vcam2d_array) |
| _[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)_ | [vcam2d_at(index: int)](#vcam2d_at) |
| _int_ | [get_current_idx()](#get_current_idx) |
| _void_ | [set_current_idx(value : int)](#set_current_idx) |

#### Signals
> * _signal_ index_changed(vcam2d : Object, index : int)\
\
> Will be emitted, when the index of the currently selected virtual camera has changed. \
> Returns [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) and the current index




#### Property Description

> * _int_ <a id="current_idx">current_idx<a/> \
> [SET] set_current_idx(value) \
> [GET] get_current_idx() \
\
> Getter / Setter for the current index of the sequence. 
 



#### Descriptions

> * _[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)_ <a id="current_vcam">current_vcam()</a>\
\
> Returns the currently selected [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki). \
> That means, that if the sequence is running, the target for the currently running blend is returned. 


> * _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)[[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)]_ <a id="get_vcam2d_array">get_vcam2d_array()</a>\
\
> Returns all [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) that are registred to this node. \
> This is basically the [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) children of this node. \
> When virtual cams are added, removed or changed in order, the internal array will changed automatically. \
> You can use this after such a change to get the new array. 


> * _[VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)_ <a id="vcam2d_at">vcam2d_at(index: int)</a>\
\
> Returns the [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki) at given index of the internal array. 


> * _int_ <a id="get_current_idx">get_current_idx()</a>\
\
> Getter for current_idx. 


> * _void_ <a id="set_current_idx">set_current_idx(value : int)</a>\
\
> Setter for current_idx. 


