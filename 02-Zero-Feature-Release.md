After the [[01 Setup]] stage, here comes the "zero-feature release", where the goal is to get the project up to the point where the bare minimum skeleton of the project is constructed, ensuring "everything works right" so that new features may be easily added to it.  There are a few things needed for the ZFR:
* Libraries
* Build automation
* Test application that compiles and runs

# Libraries
This page will be updated (eventually) with any change in project library requirements, but as it stands the currently-needed libraries are:
* [glad](https://github.com/Dav1dde/glad) - OpenGL extension loading library comparable to GLEW (but a better option nowadays).
* [GLFW](https://www.glfw.org/) - OpenGL utility library needed for handling windows and keyboard/mouse input.

Since I want to avoid the headaches involved in building on different platforms, all libraries will be built from source code and no pre-made binaries will be used.

## glad
To download glad's source code, use [this website](https://glad.dav1d.de/).  Ensure the language is `C/C++`, the specification is `OpenGL`, and the profile is `Core`.  The GL API specifies the intended OpenGL version to use.  Newer versions have more new features but won't work on older machines. [This Reddit thread](https://www.reddit.com/r/emulation/comments/bk8gk4/melongl_matters_what_opengl_version_do_you_have/) suggests that 4.0+ is a safe bet for all machines except those, mostly laptops, with Intel i3 integrated graphics.  I can't seem to find reliable data on who has what versions, but 3.3 is a good absolute minimum (any lower might make the code not work), and computers bought in the past few years will all be over 4.0. Linux users can check their supported version with the command `glxinfo | grep "OpenGL core profile version string"`. With all this in mind, I chose 4.0. The "Generate loader" box was also checked. Extensions are unnecessary at this time.

Once the files are generated download and extract the ZIP archive.

## GLFW
GLFW's source can be downloaded from the [GLFW website](https://www.glfw.org/). Once downloaded extract the ZIP archive.


