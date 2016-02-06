## Config file

_Heatray_ comes with a default config file titled _defaultconfig.xml_. This file stores default rendering options that _Heatray_ uses to configure itself such as the scene to load, what camera settings to use, and what rendering options to enable. By default, _Heatray_ will read _defaultconfig.xml_. However, _Heatray_ can be passed a config file as a command-line parameter which will be used instead, e.g.

`    Heatray.exe myNewConfig.xml`

### Config File Options

The config file is organized into chunks of similar options:

* **_Mesh_**
   * **_ModelPath_** Relative path to the model file to load (must be an OBJ file)
   * **_Scale_** Scale to supply to the mesh (a value of 1 means no scaling is applied)
* **_Camera_**
   * **_PositionX/Y/Z_** Set the _X_, _Y_, and _Z_ of the camera position in 3D space. Note that the camera looks down the positive Z axis.
   * **_OrientationX/Y/Z/Angle_** Specify the orientation (rotation) of the camera. This is supplied as a quaternion value and therefore exposes _X_, _Y_, _Z_, and _Angle_ as parameters.
   * **_MovementSpeed_** Scale the movement speed of the camera
   * **_RotationSpeed_** Scale the rotation speed of the camera
   * **_LensFocalLength_** Specify the focal length of the camera lens
   * **_ApertureRadius_** Specify the radius of the aperture of the camera opening
* **_Render_**
   * **_FramebufferWidth/Height_** Specify the width and height of the renderable framebuffer
   * **_RaysPerPixel_** The number of rays to fire per-pixel before rendering has finished. Since _Heatray_ works in a one-ray per-pass manner, this determines how many passes are rendered.
   * **_GIOn_** If true, GI is enabled (via pathtracing)
   * **_MaxRayDepth_** The maximum number of bounces for a ray before it is considered dead. _Heatray_ can kill a ray earlier that this value if the total energy of the ray has reached 0.
   * **_ExposureCompensation_** Exposure compensation to apply to the image (measured in stops).

## Controls
### Camera Movement
* _W_ moves forward
* _A_ moves to the left
* _S_ moves backwards
* _D_ moves to the right
* _E_ rotate to the right
* _Q_ rotate to the left
* _R_ rotate up
* _F_ rotate down
* _Z_ roll left
* _C_ roll right

### Path Tracing
* _G_ enables/disables global illumination

### Depth of Field
* _]_ increases aperture width
* _[_ decrease aperture width
* _p_ increase focal length
* _o_ decrease focal length

### Misc
* _Enter_ save a screenshot to the current working directory titled _out.tiff_
* _Space_ saves the current scene config which can be used to recreate the scene in future _Heatray_ runs. This file will be called _scene.xml_ and will be saved to the same directory that _Heatray_ was ran from.
* _K_ Increase the exposure compensation
* _L_ Decrease the exposure compensation

## Model Formats

_Heatray_ supports many model formats via [Assimp](http://www.assimp.org/). Please consult the Assimp documentation for a full list of supported formats. Additionally, _Heatray_ looks for the use of the word "_Light_" somewhere in one of the materials present in the scene. If found, it will automatically turn that surface into a lightsource used to light the scene, e.g.

`    newmtl MyAwesomeLight`

With any light source, Heatray will automatically convert the geometry into a point cloud which is used for lighting during rendering. Currently the code supports a maximum of five lights.