Previous:  [[02 CMake Project]]

Estimated Completion Time:

Most of the Squeak Game Engine is designed to be a dynamic library (Windows `.dll`, Linux `.so`), which can be shared between several games or other applications, including the editor.  This has the following advantages:
* Less duplication of code.
* Smaller game executables.
* Library can be swapped out easily.

This design requires at least two binaries for development:  The dynamic library and a test application to demonstrate the library's features.  Building multiple binaries means we must use multiple build targets in CMake.

# Root-level CMakeLists.txt
A new `CMakeLists.txt` in the project root directory delegates the build to the `CMakeLists.txt` in each of two new subdirectories, `sge-lib` and `test-app`:

```cmake
# work in progress lol
```

The `add_subdirectory()` function tells CMake to process the `CMakeLists.txt` in the given directory, which will create the build target.

# sge-lib
Here is the `CMakeLists.txt` in `sge-lib`:

```cmake

```

# test-app
Here is the `CMakeLists.txt` in `test-app`:

```cmake

```

Next: [[04]]