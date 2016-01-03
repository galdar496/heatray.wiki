## Config file

_Heatray_ comes with a default config file titled _defaultconfig.xml_. This file stores default rendering options that _Heatray_ uses to configure itself such as the scene to load, what camera settings to use, and what rendering options to enable. By default, _Heatray_ will read _defaultconfig.xml_. However, _Heatray_ can be passed a config file as a command-line parameter which will be used instead, e.g.

`    Heatray.exe myNewConfig.xml`

## Controls
### Camera Movement
* _W_ moves forward
* _A_ moves to the left
* _S_ moves backwards
* _D_ moves to the right
* _E_ pan to the right
* _Q_ pan to the left
* _R_ rotate tup
* _F_ rotate down
* _Z_ rotate left
* _C_ rotate right

### Path Tracing
* _G_ enables/disables global illumination

### Depth of Field
* _]_ increases aperture width
* _[_ decrease aperture width
* _p_ increase focal width
* _o_ decrease focal width

### Misc
* _Enter_ save a screenshot to the current working directory titled _out.tiff_
* _Space_ saves the current scene config which can be used to recreate the scene in future _Heatray_ runs

## Model Formats

_Heatray_ currently only supports the OBJ model format. Additionally, _Heatray_ looks for the use of the word "_Light_" somewhere in one of the material present in the scene. If found, _Heatray_ will automatically turn that surface into a lightsource used to light the scene, e.g.

`    newmtl MyAwesomeLight`

Currently the code supports a maximum of five lights.