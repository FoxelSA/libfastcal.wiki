## Overview - libfastcal 1.3

<p align="justify">
The <i>libfastcal</i> library provides camera calibration data access in the fastest and simplest possible way. The library expects a standardized directories structure and a key/value-files for each camera that contains the calibration data values that clients want to access.
</p>

## Presentation

<p align="justify">
The <i>libfastcal</i> library allows to perform queries on camera calibration data using methods for each data value. The library is built in order to decrease as much as possible the required operations for each value access using caches. The following page gives a demonstration of library usage : 
</p>

* [Queries on calibration data](Queries example_v1.3)

<p align="justify">
The library always answer queries using standard units. As a remainder, distance are given in meters, angles in radians and image positions and sizes are provided in pixels.
</p>

## Development

<p align="justify">
The <i>libfastcal</i> current release is 1.3 (v1.3). The master branch contains the state of the current beta version. Read the <a href="https://github.com/FoxelSA/libfastcal/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

<p align="justify">
The <i>libfastcal</i> comes with the following package (Ubuntu 14.04 LTS) dependencies : 
</p>

* __build-essential__

<p align="justify">
Documentation is built using doxygen.
</p>

## Compilation

<p align="justify">
To clone the repository, use the command : 
</p>

    $ git clone https://github.com/FoxelSA/libfastcal.git --recursive
    $ cd libfastcal
    $ git checkout v1.3

<p align="justify">
To build sub-modules and binaries with make, use the command : 
</p>

    $ make clean-all && make [OPENMP=false]

<p align="justify">
To rebuild the binaries without rebuilding sub-modules : 
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
To rebuild sub-modules only, use the command : 
</p>

    $ make clean-modules && make modules [OPENMP=false]

<p align="justify">
To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands : 
</p>

    # make install
    # make uninstall

<p align="justify">
More compilation options and an overview of library basic usage in client codes is provided by the <a href="https://github.com/FoxelSA/libfastcal/wiki/Library%20usage_v1.3">library usage</a> page.
</p>