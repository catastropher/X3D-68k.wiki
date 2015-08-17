**Note**: this style guide is out of date and needs to be updated.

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
* `X3D_Vex3D_int16`
* `X3D_Vex3D_fp8x8`

###Functions

#####Naming

Functions should begin with "x3d_" and be in all lowercase:
* `x3d_init()`

Since C doesn't support classes, we need a way to keep related functions organized. If a function _would_ have been a method of a class, indicate that after the "`x3d_`" prefix in the format `x3d_[struct name]_[method name]` For example, if Vex3D_int16 were a class, it'd support `add()`, `sub()`, `scale()`, and `dot()` methods:
* `Vex3D_int16 x3d_vex3d_int16_add(Vex3D* a, Vex3D* b)`
* `Vex3D_int16 x3d_vex3d_int16_sub(Vex3D* a, Vex3D* b)`
* `Vex3D_int16 x3d_vex3d_int16_scale(Vex3D* v, int16 scale)`

#####Parameter Naming

If a function does arithmetic on two values, the parameters should be named `a` and `b`:
* `fp8x8 x3d_fp8x8_add(fp8x8 a, fp8x8 b)`

If a function does something with a source and destination value, they should be named `src` and `dest`:
* `void x3d_copy_cube(X3D_Cube* dest, X3D_Cube* src)`

#####Parameter Ordering

If a function is a "method" for a structure, the object it's operating on should be the first parameter:
* `void x3d_rendercontext_init(X3D_RenderContext* context, int16 w, int16 h)`

When using `src` and `dest`, `dest` should come first:
* `void x3d_copy_cube(X3D_Cube* dest, X3D_Cube* src)`

If passing in an array and the size is needed, pass it right after the pointer:
* `void x3d_frustum_adjust_planes(Plane* planes, int16 total_p)`

#####Pointer vs. Passing by Value

Avoid passing structures by value to a function and returning structures (unless they're very small!) because it involves a copy.

[Under construction]

