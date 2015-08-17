###Supported OS's for Building
X3D will build natively on Linux. If you are building on Windows, then you will need Cygwin (see Tools below to see what you need from the package manager). Note that X3D can't be built with MinGW. As none of the team members own or currently have access to a Mac, we can't yet provide build instructions for it.

###Tools
To build X3D for the 68k calculators, you will need the following tools:

1. Cygwin (if building on Windows)
2. GCC (including a C++ compiler)
3. GNU Make
4. CMake
5. GCC4TI (https://github.com/debrouxl/gcc4ti/wiki/Download)
6. wget utility (for downloading dependencies)
7. git (of course!)
8. TiEmu, a 68k emulator for testing purposes (http://lpg.ticalc.org/prj_tiemu)

###Cloning the X3D-68k Repository
On the command line, cd to where you want the X3D-68k repo to go. Then:
```
git clone https://github.com/catastropher/X3D-68k.git
```

###Environment Variables
Make sure the environment variable $TIGCC is set to the GCC4TI directory. In addition, set the environment variable $X3D to X3D repo directory. E.g. for me, I'd run this:
```
export X3D=~/code/X3D-68k
```

###Project Makefile
X3D supports building for several platforms. To make this easier, X3D has a Makefile in the root directory that is used for managing the project builds. This Makefile has rules for:

* Configuring the build for a platform (by invoking CMake to generate a Makefile)
* Building X3D for a platform
* Building the test suite
* Building the additional tools

###Additional Tools

Because Cygwin uses unix paths but GCC4TI on Windows expects Windows paths, we have provided a tool that automatically does the necessary conversion. To build this tools (once the repo has been cloned):
```
make tools
```

###Extgraph

As an additional dependency, X3D requires the Extgraph library. To download the library and header file:
```
./fetch.sh
```

This will create a new directory named "lib" and download Extgraph.a and Extgraph.h into it.

**Note:** if you are on Windows using Cygwin and Git Bash, it may name the directory "lib?". If this is the case, type this command:
```
mv lib\r lib
```
This happens because Windows had to be different and use \r\n for newlines.

###Configuring the Build
To configure for one of the 68k calculators, run of the following commands:
```
make config-ti92plus
make config-ti89
make config-v200
```
Or, to configure all three:
```
make config-68k
```
It may report a few warnings, but there shouldn't be any errors (email Michael Wilder at mwilder.w@gmail.com if you get any errors!)

###Building X3D

To build X3D for individual calculator models, run one of these:
```
make ti92plus
make ti89
make v200
```
Or to build all three:
```
make 68k
```
These commands will build both the static and the shared library, both of which will be built in $X3D/lib/68k/<model>.

**Note**: on Windows, for some reason the extension of the the shared library and test programs may have the extension twice e.g. X3D.9xy.9xy. Though we're not 100% why this happens on Windows but not Linux, it doesn't cause any problems.

###Building the Test Programs

To build the test programs, first configure the build:
```
make config-test
```
Then, build them:
```
make test
```
Currently the output of the test programs is written to $X3D/lib. This will be changed in the future.

###Cleaning Builds

To clean a build, use of the these commands:
```
make clean-ti92plus
make clean-ti89
make clean-v200
make clean-68k
make clean-all
```
The last one will clean every build. To nuke the entire build:
```
make nuke-build
```
You'll need to rerun configuration after doing this.

###Running a Test Program

To run a test program, you will need to send the correct versions to your calculator of:

1. The test program
2. The X3D DLL (aka the shared library)

For example, if I'm sending "test" to my TI92+, I'd send X3D.9xy (the DLL) and test.9xz (the program executable).

**Note**: you only need one copy of the DLL on the calculator, even if you send multiple test programs. Furthermore, it doesn't matter which directory the DLL is in because the loader will search every directory for it.