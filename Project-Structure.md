X3D has seen several rewrites and changes in project structure. This file will be kept up to date with the current structure and file naming conventions.

### Directory Structure

* docs
  * Doxygen configuration file for generating documentation from the source code
* src
  * C
    * Platform-independent source files
    * platform
      * Platform-dependent source files
  * headers
    * C header files
* test
  * pc
    * test-pc
      * Manual tests (tests that require human interaction)
  * unit
    * Unit tests (automated tests)
* tools
  * (not currently used)
* Makefile

### File Header
Every file in the project **must** begin with this GNU GPL header (comments adapted to whatever language the file is written in):
```C
// This file is part of X3D.
//
// X3D is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// X3D is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
// GNU General Public License for more details.
//
// You should have received a copy of the GNU General Public License
// along with X3D. If not, see <http://www.gnu.org/licenses/>.
```

### Master Makefile
The master Makefile is in the top level directory. It has useful commands, such as building the project, running the test suite, and generating the documentation.

### Platform-Dependent Code
Any C code that is platform-dependent should go in `src/C/platform`. Files in this directory following the naming convention of `platform_[name in lower case].c` e.g. `platform_assert.c`. There are certain functions that all X3D ports are required to implement; such interface functions are given the tag `X3D_PLATFORM` to indicate they are implemented in a platform-specific manor. As an example, all ports are required to implement these functions for the screen:
```C
X3D_PLATFORM void x3d_screen_clear(X3D_Color color);
X3D_PLATFORM void x3d_screen_draw_pix(int16 x, int16 y, X3D_Color color);
X3D_PLATFORM void x3d_screen_flip();
```

###Engine Core (Platform-Independent Code)
Any code that is part of the engine core should be written to be platform-independent. These files go in the `src/C/` folder, but **not** in the `src/C/platform` folder. Source files follow the naming convention of `[name in lower case].c`.

### Header Files
C header files go in `src/headers`. All header files should be included by the master include file, `X3D.h`. To prevent duplicate inclusions, header files should have this line under the GPL header:
```C
#pragma once
```
Header files follow the following naming convention: `X3D_[name in lower case].h` e.g. `X3D_freelist.h`. If a header file has a corresponding C file, the two should share the same name. Note that header files should include any other header files that they depend on, as files can be included individually.