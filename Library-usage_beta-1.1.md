## Overview

This page is dedicated to library usage that is linkded with compilation options. This page contains a generic documentation about _libexample_ that apply for several FOXEL developments.

## Advanced compilation options

By default, library compilation trigger static library building. Shared library can be built remplacing the following line in the _Version_ file : 

    STATIC=true

by the following line : 

    STATIC=false

In both cases, the installation copies the library header files in the following directory : 

    /usr/include/example/X.Y.Z

where _X_, _Y_ and _Z_ are the major, minor and revision increments, revision increment being omitted when zero. The library itself is installed in : 

    /usr/lib/libexample.[a|so].X.Y.Z

Contrary to the _openmp_ flag, the _static_ flag is not broadcasted to library sub-modules.

## Library usage

After library installation, its usage involves library main header inclusion in module that uses the library : 

```c
# include <example-all.h>
```

for _C_ library and : 

```cpp
# include <example-all.hpp>
```

for _C++_ libaries. The compilation of a _C_ library client code is made as follows : 

    gcc -o client client.c -l:libexample.[a|so].X.Y.Z

This way of linking the library is due to the _soname_ of the builded shared library that is identical to the installation name. In order to use the following compilation line : 

    gcc -o client client.c -lexample

soft link have to be manually set : 

    ln -sf /usr/lib/libexample.[a|so].X.Y.Z /usr/lib/libexample.[a|so]

These practices can differs from a distribution to another.