## Overview

<p align="justify">
This page is dedicated to library usage that is linkded with compilation options. This page contains a generic documentation that apply for several FOXEL developments.
</p>

## Compilation options

<p align="justify">
By default, library compilation trigger static library building. Shared library can be built by editing the following line in the <i>Version</i> file : 
</p>

    STATIC=[true|false]

<p align="justify">
setting the <i>static</i> flag to <i>false</i>. In both cases, the installation copies the library header files in the following directory : 
</p>

    /usr/include/example/X.Y.Z

<p align="justify">
where <i>X</i>, <i>Y</i> and <i>Z</i> are the major, minor and revision increments, revision increment being omitted when zero. The library itself is installed in : 
</p> 

    /usr/lib/libexample.[a|so].X.Y.Z

<p align="justify">
Soft link edition is left to end user according to its necessities.
</p>

## Library usage

<p align="justify">
After library installation, its usage involves library main header inclusion in client modules : 
</p>

```c
# include <example-all.[h|hpp]>
```

<p align="justify">
depending on <i>C</i> or <i>C++</i> library. The compilation of a <i>C</i> library client code is made as follows : 
</p>

    gcc -o client client.c -l:libexample.[a|so].X.Y.Z

<p align="justify">
This way of linking the library is due to the <i>soname</i> of the built shared library that is identical to the installation name. In order to use standard linkage specification : 
</p>

    gcc -o client client.c -lexample

<p align="justify">
the following soft link has to be created : 
</p>

    ln -sf /usr/lib/libexample.[a|so].X.Y.Z /usr/lib/libexample.[a|so]

<p align="justify">
Those practices of library versioning can differ from a distribution to another.
</p>