## Overview

This page gives an example of usage for calibration data access through _libfastcal_. In order to perform queries on data, the library has to load the key/value-file that contains the calibration data. The library builds the key/value-file descriptor that is requested by the query methods. When queries are made, the library provides a function to delete the descriptor.

Moreover, the calibration key/value-file has to be located as defined by the Foxel data storage standards.

## Demonstration

Considering an [Elphel](http://www3.elphel.com/) camera device implemented in the standard storage structure with MAC address _AA:BB:CC:DD:EE:FF_, the following code gives an example of calibration data access through _libfastcal_ and a standard data structure mount point _/data/_ : 

```c
lf_Descriptor_t lfDesc;

if ( lf_parse( "AA:BB:CC:DD:EE:FF", "/data/", & lfDesc ) == LF_TRUE ) {

    lf_release( & lfDesc );

}
```