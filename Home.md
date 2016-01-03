# Heatray

## Overview

Heat Ray 3.0 is a raytracer/path tracer written in C++ and makes use of OpenRL (of which I was a developer) for all raytracing. It uses a progressive rendering algorithm that works in passes (with 1024 passes as the default).

Heat Ray 2.0 is a ray tracer/photon mapper written entirely in C++ with an OpenGL viewer. This version is still available under the original google code repository page.

## Developers

[Cody White](https://www.linkedin.com/in/cody-white-78476019)

## Images

***
![](https://lh5.googleusercontent.com/-Yevjl1IPymM/U7hDdS-P-XI/AAAAAAAAHYA/q_Njt318LGw/s680/awesomePredator.tiff)
![](https://lh5.googleusercontent.com/-xDmJ2rR8Md8/U9vKydAlXYI/AAAAAAAAHmE/52RNCHUQxrE/s1024-no/badAssPredator.tiff)
![](https://lh3.googleusercontent.com/-TmyNwL7NA4w/U-WorscWnPI/AAAAAAAAHo4/xPsXdBZiqnM/s1024-no/fairy2.tiff)
![](https://lh3.googleusercontent.com/-rzT02cdoTeQ/U-Wu7JtY3XI/AAAAAAAAHpQ/pmhmQgZUzTg/s1024-no/goldDragon.tiff)
![](https://lh3.googleusercontent.com/-HOE-8raS_9A/U_oihNOlDZI/AAAAAAAAHuE/U2VImo4XNf0/s1024-no/chess.tiff)
![](https://lh4.googleusercontent.com/-rK6-sIvhVLE/U9wKozHlaVI/AAAAAAAAHmU/yyqW9azUM60/s1024-no/coolBuddha.tiff)
![](https://lh4.googleusercontent.com/-cErJ_gs2A34/U-W7GtUpgdI/AAAAAAAAHpk/n6TmUzQlqlI/s1024-no/hellknight.tiff)
![](https://lh5.googleusercontent.com/-EfjP8qiW6LQ/U9qx-Lw0WzI/AAAAAAAAHko/evOBLkD53QY/s512-no/cornell2Caustic.tiff)

## Features

* Written entirely with OpenRL
* Interactive camera
* Up to 5 area light sources
* Diffuse, mirror reflective, glossy reflective, and refractive surfaces
* Depth of field via aperture width and focal length
* Texturing
* Normalmapping
* Multi-core/Multi-CPU support
* Anti-aliasing
* Written in C++ and RLSL
* Reads OBJ files
* Automatic shader generation based on the OBJ material file
* Full global illumination through path tracing
* Simple material modeling via RLSL shaders
* Take screenshots at anytime

## Usage

Move the camera using w, a, s, d, e, q, r, and f. To enable path tracing, press 'g'. At any time, press 'enter' to take a screenshot. The file will be saved to the same directory Heat Ray was ran from and be named "out.tiff". To adjust the depth of field, use ']' in increase the aperture width and '[' to decrease it. 'p' and 'o' increase and decrease the focal length of the lens, respectively.

## Notes

Heat Ray 3.0 was written and developed under Mac OSX 10.9 and XCode 5 as well as Microsoft Windows 10 and VS2015. All libraries required to run the code are included in the repository.
