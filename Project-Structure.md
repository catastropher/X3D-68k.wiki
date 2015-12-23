##Project Structure

This page is intended to explain the general directory structure of the project and the file naming conventions. Note that is page may change often (though we'll do our best to keep it up to date!)

###General Directory Structure

Here is a brief overview of the project directory structure (sorry, don't get overwhelmed!):

* docs
  * doxygen config file to generate documentation for the engine
* src (source files)
  * X3D.h (global engine include file - includes everything from `core`, `platform`, and `util`)
  * core
    * C (C source files)
    * headers (internal C header files for `core`)
    * CMakeLists.txt
  * util
    * C (C source files)
    * headers (internal C header files for `util`)
    * CMakeLists.txt
  * platform
    * 68k
      * asm (assembly files)
      * C
      * cmake
        * platform.cmake (platform-dependent CMake configuration for 68k)
      * headers (internal C header files for `platform`)
      * CMakeLists.txt
    * PC
      * ...
    * Any other supported platform platform...
  * headers (public header files)
    * common (common header files shared between the projects)
      * X3D_int.h
      * X3D_fix.h
      * ...
    * core (interface header files for `core`)
      * X3D_core.h (global include for `core)
      * ...
    * platform (interface header files for 'platform`)
      * X3D_platform.h (global include for 'platform')
      * ...
    * util (interface header files for `util`)
      * X3D_util.h (global include for `util`)
      * ...
    * TODO: interface bindings

###Library Structure

X3D is composed of three libraries: `core`, `platform`, and `util`. Each library has a number of components: a CMakeLists.txt file, source files, internal header files, interface header files, and interface binding header files.

####CMakeLists.txt

This is the CMake project file that includes instructions on how to generate a Makefile to build the project (see <https://cmake.org/>). Note that the project CMakeLists.txt's are written to be platform-independent. Any platform-dependent build information, such as toolchain information (name of the compiler, linker, etc.), is kept in a separate platform.cmake file that is automatically included based on the build target platform. TODO: provide link to building page.

####Source Files

Source files are written in C and can be found in the `C` directory of each project.

**Naming convention**: `[name].c` e.g. `test.c`

####Internal Header Files

Internal header files are header files that are only used internally in a project i.e. they should not be usable by anything outside the project. They can be found in the `headers` directory inside each project.

**Naming convention**: `X3D_[project name]_internal_[name].h` e.g. `X3D_core_internal_memory.h`

####Interface Headers Files

Interface headers files are used to define an interface for a project, which consists of any public types and a list of functions that must be implemented. As an example, the `platform` library requires a separate platform-dependent implementation for each platform. Each implementation of the library is required to implement e.g. `x3dplatform_init()`, but the actual implementation for each platform will be very different. By providing a common interface, `core` only has to call `x3dplatform_init()` without having to worry about the specific implementation for each platform.

**Naming convention**: `X3D_[project name]_[name].h` e.g. `X3D_platform_init.h`

####Interface Binding Header Files

The interface binding header files provide functionality to bind an interface function to an implementation function. `core` is setup somewhat differently than `util` and `platform`. Because of size constraints, the 68k calculators implement `core` as a DLL (albeit one without symbols). Since the 68k calc DLL's lack a symbol table, we have to direct `core` function calls into a global table of function pointers. Other platforms, on the other hand, implement `core` as a regular static library and need only call the implementation of the interface function. Take, for example, the function `x3d_core_init()`, which initializes the engine core. The interface declaration may look like this:

```C
X3D_INTERFACE _Bool x3d_core_init();
```

In the `core` library, we provide the implementation for this as:

```C
X3D_IMPLEMENTATION _Bool x3dcore_init() {
  // Initialize the engine core
  return X3D_TRUE;
}
```

However, we must bind the interface function to the implementation function. For e.g. PC, do this using the following static inline function:

```C
X3D_INTERFACE static inline _Bool x3d_core_init() {
  // Call the core implementation
  return x3dcore_init();
}
```

For the 68k calcs, however, we use this static inline function:

```C
X3D_INTERFACE static inline _Bool x3d_core_init() {
  // Call the core implementation via the function pointer table
  return x3d_engine_state->function_table[5]();
}
```

Thus, each platform must provide the bindings from the interface function to the implementation function. Note that this can be used to redirect the implementation of an interface function to any other implementation function that the platform desires (though this should be used with caution!)

**Naming convention:** [TODO: insert naming convention]

###Libraries

####Core

This is the core of the engine. It is written to be completely platform-independent.

####Platform

This is where all platform-dependent code goes (e.g. initializing the screen, drawing lines, etc). If it is specific to one platform, chances are it should go here.

####Util

This is the engine utility library. Right now, its main goal is in loading `core` (the 68k calculators need a DLL loader). This library may eventually be merged with `platform`.