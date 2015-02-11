## Overview - libfastcal 1.2

The _libfastcal_ library provides camera calibration data access in the fastest and simplest possible way. The library expects a standardized directories structure and a key/value-files for each camera that contains the calibration data values that library clients want to access.

## Presentation

The _libfastcal_ library allows to perform queries on camera calibration data using methods for each data value. The library is built in order to minimize as much as possible the required operations for each value access using caches. The following page gives a demonstration of library usage : 

* [Queries on calibration data](Queries example_beta 1.2)

The library always answer queries using standard units. As a remainder, distance are given in meters, angles in radians and image positions and sizes are provided in pixels.

## Development

The _libfastcal_ current release is 1.2 (v1.2). The master branch contains the state of the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _libfastcal_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libfastcal.git --recursive
    $ cd libfastcal
    $ git checkout v1.2

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall

More compilation options and an overview of library basic usage in client codes is provided by the [library usage](Library usage_beta 1.2) page.