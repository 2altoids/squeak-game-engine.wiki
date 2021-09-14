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
[CMake](https://www.incredibuild.com/integrations/cmake) is a "meta build system" for C++ that takes instructions written in a file called "CMakeLists.txt" (or multiple, since a project can have sub-projects) and uses them to generate a build system, such as a makefile, a VisualStudio solution, or something else.  That build system can then be run to compile and link the code and produce the desired binaries.

In this project I will use CMake to generate and run makefiles.

In case extra reference on how to use CMake is needed, vector-of-bool's ["How to CMake Good"](https://www.youtube.com/watch?v=_yFPO1ofyF0&list=PLK6MXr8gasrGmIiSuVQXpfFuE1uPT615s) video series is quite helpful.

## CMakeLists.txt
Creating a `CMakeLists.txt` file in the root directory, I can now tell CMake how I want to build this thing.  Note that some of these functions are actually deprecated, but it at least does what I want now, so I can worry about fixing it later.  For detailed information see the [CMake documentation](https://cmake.org/documentation/). Here goes a line-by-line breakdown:

```cmake
# This version of CMake should work
cmake_minimum_required(VERSION 3.16)

# Name project
project(squeak-game-engine)

# Language and compiler options
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_definitions(-c -Wall)
```
The `cmake_minimum_required()` function enforces a minimum version of CMake that must be installed for CMake to even attempt to generate a build system.  This is useful for preventing old versions of CMake from failing or creating build systems that fail halfway through compilation due to compatibility issues.  You can check your CMake version with the command `cmake --version`.

The `project()` function saves the given string into the variable `PROJECT_NAME`.

The `set()` function allows us to assign values to variables, which have names in all caps with underscores.  Here we are setting built-in variables to enforce the C++11 standard so that the compiler will refuse to compile nonstandard code.

Here, `add_definitions()` is used to give command line options to the compiler.  I'm not quite sure if this is how it is supposed to be used, or if it works with compilers other than `gcc`, but it works well enough for me. `-c` keeps the compiler from linking as that is done later, and `-Wall` prints out all compiler warning messages.

```cmake
# Add source files
file(GLOB_RECURSE SOURCE_FILES
	${PROJECT_SOURCE_DIR}/src/*.c
	${PROJECT_SOURCE_DIR}/src/*.cpp)
	
# Add header files
file(GLOB_RECURSE HEADER_FILES
	${PROJECT_SOURCE_DIR}/src/*.h
	${PROJECT_SOURCE_DIR}/src/*.hpp)

# Copy shaders
file(GLOB SHADERS ${PROJECT_SOURCE_DIR}/res/shaders/*.glsl)
file(COPY ${SHADERS} DESTINATION ${CMAKE_CURRENT_BINARY_DIR}/res/shaders)
```
In CMake, `file()` is used to perform file operations such as renaming, moving, deletion, etc.  Here, they are being used to recursively add all source files and header files from the Squeak Engine's C++ code to two lists aptly named `SOURCE_FILES` and `HEADER_FILES`.  Adding multiple files in one line like this is called "globbing", and is probably considered the "bad" way to do it (as per this [Stack Overflow answer](https://stackoverflow.com/a/1060061)), but it also means I don't have to edit `CMakeLists.txt` every time I add a new file or rename/delete and old one.  The disadvantage is CMake doesn't automatically add new files to the glob, so whenever a file is added, moved, or removed CMake should be re-run (or, far less intensively, running `touch` on `CMakeLists.txt` with the glob).

After that, `file()` is used again to copy OpenGL shaders (which I write later) into the build directory where the executable can find them.

```cmake
# GLFW
# Don't build docs, tests, or examples
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
# Add GLFW to build
set(GLFW_DIR ${PROJECT_SOURCE_DIR}/lib/glfw)
add_subdirectory(${GLFW_DIR} ${CMAKE_CURRENT_BINARY_DIR}/glfw)
include_directories(${GLFW_DIR}/include)

# Glad
set(GLAD_DIR ${PROJECT_SOURCE_DIR}/lib/glad)
include_directories(${GLAD_DIR}/include)
# Prevent GLFW from defining gl symbols and conflicting with Glad if
# GLFW was included first
add_definitions(-DGLFW_INCLUDE_NONE)
```

Here, we deal with the libraries.  Following the [GLFW Build Guide](https://www.glfw.org/docs/3.3/build_guide.html), the first three set() lines turn off building all the unneeded bits of GLFW.

Next, `GLFW_DIR` is set to the glfw source directory, and then `add_subdirectory()` creates a folder `glfw` inside the build folder where glfw will be built. `include_directories()` adds GLFW header file directory to the include paths.  This will later be changed to `target_include_directories()` when we have multiple build targets that will include different things.

Glad does not need to be built as it is composed of one C source file and two header files. `GLAD_DIR` is defined for later use and the headers are added to the include paths with `include_directories()`.  The `add_definitions()` here defines the macro `GLFW_INCLUDE_NONE` which keeps GLFW from conflicting with glad as described in the [GLFW getting started guide](https://www.glfw.org/docs/3.3/quick.html#quick_steps)

```cmake
add_executable(${PROJECT_NAME} ${HEADER_FILES} ${SOURCE_FILES} ${GLAD_DIR}/src/glad.c)
# Link to libraries
target_link_libraries(${PROJECT_NAME} glfw -static-libstdc++ -static-libgcc ${GLFW_LIBRARIES})
```

The `add_executable()` creates an executable file called `squeak-game-engine` (as `PROJECT_NAME` was set way back in the `project()` function) by compiling using the previously specified headers, the engine's source files, and glad.c, the only source file from glad.

While glad is simply compiled with the rest of the code, GLFW is a separately-compiled library which must be linked to before it can be used.  `target_link_libraries()` statically links GLFW to the project, embedding it right into the executable file.