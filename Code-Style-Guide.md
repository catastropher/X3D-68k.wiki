The goal of X3D is to create a high-quality 3D game engine for graphing calculators with a solid, maintainable, and extendible code base. To that end, we need to follow a consistent coding style. Now, let's write some awesome code!

###Basic Code Style
* Use spaces **not** tabs to indent (tab size of 2 spaces)
* There should be a space after curly brace, but no space after keywords nor function calls
* Curly braces begin on the same line as whatever started the block
* If at all possible, lines shouldn't be more than 80 characters and should be broken up at an operator
* Return type of functions should be on the same line as the name and parameter list
* Operators should have spaces between them
* Newlines should be used to keep code readable, and similar lines should be grouped together
* Use `int8`, `uint8`, `int16`, `uint16`, etc. instead of `int`, `short`, and `long` to keep code platform-independent

Example code:

```C
_Bool x3d_level_load(const char* file_name, uint16 size) {
  FILE* file;
  
  printf("Opening file %s\n", file_name);
  file = fopen(file_name, "rb");

  if(!file) {
    x3d_log(X3D_ERR, "Failed to open file!");
    return X3D_FALSE;
  }

  uint16 i;
  for(i = 0; i < size; ++i) {
    int16 c = fgetc(file);

    if(c == 1)
      printf("C is 1\n");
    else
      printf("C is not 1\n");
  }

  return X3D_TRUE;
}
```

###Documentation
All functions, macros, types (including structs and typedefs), global variables, etc. should be documented using Doxygen comments. For a function, this means documenting what it does, what each parameter is, what it returns, and any notes for it. In addition, code with a function should be commented to help the reader understand what's going on. For example:

```C
///////////////////////////////////////////////////////////////////////////////
/// Attempts to load a level.
///
/// @param file_name - name of the file to load
/// @param size      - size of the file in bytes
///
/// @return Whether the level was loaded successfully.
/// @note This function does absolutely nothing useful.
///////////////////////////////////////////////////////////////////////////////
_Bool x3d_level_load(const char* file_name, uint16 size) {
  FILE* file;
  
  printf("Opening file %s\n", file_name);
  file = fopen(file_name, "rb");

  if(!file) {
    x3d_log(X3D_ERR, "Failed to open file!");
    return X3D_FALSE;
  }

  // Print out whether every byte in the file is one or not
  // (Because we have nothing better to do)
  uint16 i;
  for(i = 0; i < size; ++i) {
    int16 c = fgetc(file);

    if(c == 1)
      printf("C is 1\n");
    else
      printf("C is not 1\n");
  }

  return X3D_TRUE;
}
```

###Creating a New File
When creating a new file:
* Add the GPL header to the top and follow the file naming conventions outlined in [[Project Structure]]
* If it's a C source file:
  * If it's part of the engine core:
    * Add it to the `src/CMakeLists.txt` file
  *
   * Otherwise, add it to the `src/platform/CMakeLists.txt` file
* If it's a C header file:
  * Don't forget the `#pragma once` directive under the GPL
  * Add an `#include` to X3D.h

###Naming Conventions
It is crucial to adhere to consistent naming conventions. To do so, here is a brief outline of naming things.

###Trivial Types

If a type is just a typedef of a built-in type, it should begin with a lowercase letter, but no prefix:
* `int16`
* `fp8x8`

###Structures

Structures should begin with the prefix "`X3D_`", followed by the name in Pascal Case:
* `X3D_Cube`
* `X3D_RenderContext`

If a structure has 2D/3D equivalents, put the dimension after the name with a capital 'D':
* `X3D_Polygon2D`
* `X3D_Polygon3D`

If a structure is used like a template i.e. the same member variables but with different types, put the template type after the name (without the "`X3D_`" prefix):
```C
typedef struct X3D_Vex3D_int16 {
  int16 x;
  int16 y;
  int16 z;
} X3D_Vex3D_int16;

typedef struct X3D_Vex3D_fp8x8 {
  fp8x8 x;
  fp8x8 y;
  fp8x8 z;
} X3D_Vex3D_fp8x8;
```

If most code uses one of the instantiations, it can provide a shortened version that excludes the "template type" e.g.
```C
typedef X3D_Vex3D_int16 X3D_Vex3D;  // X3D_Vex3D now refers to a 3D vector with int16 components
```

###Functions

#####Naming

Functions should begin with "x3d_" and be in all lowercase:
```C
_Bool x3d_init();
```

Since C doesn't support classes, we need a way to keep related functions organized. If a function _would_ have been a method of a class, indicate that after the "`x3d_`" prefix in the format `x3d_[struct name]_[method name]` For example, if `X3D_Vex3D` were a class for 3D vectors, it'd support `add()`, `sub()`, `scale()`, and `dot()` methods:
```C
X3D_Vex3D x3d_vex3d_add(X3D_Vex3D* a, X3D_Vex3D* b);
X3D_Vex3D x3d_vex3d_sub(X3D_Vex3D* a, X3D_Vex3D* b);
X3D_Vex3D x3d_vex3d_scale(X3D_Vex3D* v, int16 scale);
```
#####Parameter Naming

If a function does arithmetic on two values, the parameters should be named `a` and `b`:
```C
fp8x8 x3d_fp8x8_add(fp8x8 a, fp8x8 b);
```

If a function does something with a source and destination value, they should be named `src` and `dest`:
```C
void x3d_copy_cube(X3D_Cube* dest, X3D_Cube* src);
```

#####Parameter Ordering

If a function is a "method" for a structure, the object it's operating on should be the first parameter:
```C
void x3d_rendercontext_init(X3D_RenderContext* context, int16 w, int16 h);
```

When using `src` and `dest`, `dest` should come first:
```C
void x3d_copy_cube(X3D_Cube* dest, X3D_Cube* src);
```

If passing in an array and the size is needed, pass it right after the pointer:
```C
void x3d_frustum_adjust_planes(Plane* planes, int16 total_p);
```

#####Pointer vs. Passing by Value

Avoid passing structures by value to a function and returning structures (unless they're very small!) because it involves a copy. Instead, have your functions take a pointer to a struct.

