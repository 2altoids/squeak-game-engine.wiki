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

## Add Libraries to the Project
Rename the extracted GLFW folder to `glfw`, then move the extracted library folders to a new folder `lib` within the root directory of the repo. When finished, the project directory should look something like this:
```
squeak-game-engine/
├─ lib/
│  ├─ glfw/
│  │  ├─ tests/, src/, include/, examples/, etc.
│  ├─ glad/
│  │  ├─ src/
│  │  ├─ include/
├─ README.md
├─ .gitignore
├─ .git/
```

# Build automation
Build automation is useful for more complicated projects, particularly with lots of source files and libraries, as it makes it easy to turn a bunch of source code into useful finished binaries. It can also accomplish other per-build tasks like running tests (though this project does not have any).  Build automation tools like CMake are cross-platform and are not necessarily tied to any IDE, making the project source easier to collaborate on and distribute. Build automation scripts are also easily tracked by Git. The only real downsides I can see is that build automation tools are often clunky, and IDEs often need plugins to open projects made with them.

## To CMake or not to CMake
While it is probably fine to create a one-man project with nothing organizing it but the IDE's project file, the aforementioned advantages of build automation seem to be enough for me.  For anyone reading these development logs who doesn't want to use CMake there are other options.  TheCherno's [Game Engine YouTube series](https://www.youtube.com/playlist?list=PLlrATfBNZ98dC-V-N3m0Go4deliWHPFwT) uses a combination of a VisualStudio solution and [Premake](https://premake.github.io/).

This project involves creating a dynamically-linked library and an executable which uses this library. If whatever setup not described on this page can do this, then this page may be disregarded.

## CMake
[CMake](https://www.incredibuild.com/integrations/cmake) is a "meta build system" that takes instructions written in a file called "CMakeLists.txt" and uses them to generate a build system, such as a makefile, a VisualStudio solution, or something else.  That build system can then be run to compile and link the code and produce the desired binaries.

In this project I will use CMake to generate and run makefiles.

In case extra reference on how to use CMake is needed, vector-of-bool's ["How to CMake Good"](https://www.youtube.com/watch?v=_yFPO1ofyF0&list=PLK6MXr8gasrGmIiSuVQXpfFuE1uPT615s) video series is quite helpful.

