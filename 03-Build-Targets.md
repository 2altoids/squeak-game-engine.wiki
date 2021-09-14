Previous:  [[02 Zero-Feature Release]]

Estimated Completion Time:

Most of the Squeak Game Engine is designed to be a dynamically-linked library (Windows `.dll`, Linux `.so`), which can be shared between several games or other applications, including the editor.  This has the following advantages:
* Less duplication of code.
* Smaller game executables.
* Library can be swapped out easily.

This design requires at least two binaries for development:  The dynamic library and a test application to demonstrate the library's features.  Building multiple binaries means we must use multiple build targets in CMake.

# Root-level CMakeLists.txt
A new `CMakeLists.txt` in the project root directory delegates the build to the `CMakeLists.txt` in each of two new subdirectories, `sge-lib` and `test-app`:

```cmake
cmake_minimum_required(VERSION 3.16)
project(squeak-game-engine)
#library must be built first
add_subdirectory(sge-lib)
add_subdirectory(test-app)
```

The `add_subdirectory()` function tells CMake to process the `CMakeLists.txt` in the given directory, which will create the build target.

# sge-lib
Here is the `CMakeLists.txt` in `sge-lib`:

```cmake
add_library(
   say-hello SHARED
   src/say-hello/hello.cpp
   src/say-hello/hello.h
)
# Add directory say-hello/src/ to the include path of the say-hello target (the library this file is responsible for building)
# PUBLIC means any other target using this library needs to have the library's include path added to it.
# CMAKE_CURRENT_SOURCE_DIR refers to the folder containing the currently-being-processed CMakeLists (say-hello, in this example)
target_include_directories(say-hello PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}/src")
```

# test-app
Here is the `CMakeLists.txt` in `test-app`:

```cmake

```

Next: [[04]]