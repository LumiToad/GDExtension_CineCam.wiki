This guide applies to both 2D and 3D!

CineCam:
* [CineCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [CineCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/CineCam3D-class-reference-%E2%80%90-CineCam-wiki)

VirtualCam:
* [VirtualCam2D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam2D-class-reference-%E2%80%90-CineCam-wiki)
* [VirtualCam3D](https://github.com/LumiToad/GDExtension_CineCam/wiki/VirtualCam3D-class-reference-%E2%80%90-CineCam-wiki)

CineCam makes camera shaking easy! \
You can shake a camera by its offset, which allows it to shake even during movement. \
You can also shake using zoom (2D) / FOV (3D) or with the camera rotation. \
This allows for many effects, with configurable intensity, duration and interpolation.

2D \
![shake2D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/0645f7f7-64ff-49d6-bcb4-da0a04c026c4) \
3D \
![shake3D](https://github.com/LumiToad/GDExtension_CineCam/assets/129980440/3e5eddd0-e32d-4714-8111-67256ca49d4a)

<b>2D ONLY!</b>
```gdscript
extends CineCam2D

var intensity_vector_offset : Vector2
var intensity_vector_zoom : Vector2
var duration_in_seconds : float = 2.0

var intensity_float : float = 10.0

func _ready():
	var x_axis_offset : float = 5.0
	var y_axis_offset : float = 2.0
	intensity_vector_offset = Vector2(x_axis_offset, y_axis_offset)
	
	var x_axis_zoom : float = 0.15
	var y_axis_zoom : float = 0.15
	intensity_vector_zoom = Vector2(x_axis_zoom, y_axis_zoom)


func _input(event):
	if event.is_action_released("ui_up"):
		# Will shake the camera by its offset x and y, which means the camera can shake while moving.
		shake_offset(intensity_vector_offset, duration_in_seconds)
	if event.is_action_released("ui_down"):
		# Will shake the camera by its zoom x and y. VERY INTENSE, KEEP VALUES LOW!
		# The camera can shake while moving.
		shake_zoom(intensity_vector_zoom, duration_in_seconds)
	if event.is_action_released("ui_left"):
		# Will shake the camera by its rotation in degrees.
		# Camera2D "ignore_rotation" property must be set to false.
		# The camera can shake while moving.
		shake_rotation(intensity_float, duration_in_seconds)
	if event.is_action_released("ui_right"):
		# Same as before, but this time with other interpolation.
		shake_rotation(intensity_float, duration_in_seconds, Tween.EASE_IN, Tween.TRANS_ELASTIC)
```
<b>3D ONLY!</b>
```gdscript
extends CineCam3D

var intensity_vector_offset : Vector2
var intensity_vector_rotation : Vector3
var duration_in_seconds : float = 2.0

var intensity_float : float = 10.0

func _ready():
	var x_axis_offset : float = 5.0
	var y_axis_offset : float = 2.0
	intensity_vector_offset = Vector2(x_axis_offset, y_axis_offset)
	
	var x_axis_rotation : float = 2.0
	var y_axis_rotation : float = 2.5
	var z_axis_rotation : float = 3.5
	intensity_vector_rotation = Vector3(x_axis_rotation, y_axis_rotation, z_axis_rotation)

func _input(event):
	if event.is_action_released("ui_up"):
		# Will shake the camera by its offset h and v, which means the camera can shake while moving.
		shake_offset(intensity_vector_offset, duration_in_seconds)
	if event.is_action_released("ui_down"):
		# Will shake the camera by its fov. VERY INTENSE, KEEP VALUES LOW!
		# The camera can shake while moving.
		shake_fov(intensity_float, duration_in_seconds)
	if event.is_action_released("ui_left"):
		# Will shake the camera by its rotation in Vector3 euler angles.
		# The camera can shake while moving.
		shake_rotation(intensity_vector_rotation, duration_in_seconds)
	if event.is_action_released("ui_right"):
		# Same as before, but this time with other interpolation.
		shake_rotation(intensity_vector_rotation, duration_in_seconds, Tween.EASE_IN, Tween.TRANS_ELASTIC)
```