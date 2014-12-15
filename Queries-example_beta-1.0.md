## Overview

This page gives an example of usage for calibration data access through _libfastcal_. In order to perform queries on data, the library has to load the key/value-file that contains the calibration data. The library builds the key/value-file descriptor that is requested by the query methods. When queries are made, the library provides a function to delete the descriptor.

Moreover, the calibration key/value-file has to be located as defined by the Foxel data storage standards.

## Prototypes

Depending on queried calibration data, the method prototype is different. Considering query on calibration data that does not belong to a camera sensor : 

```c
lf_query_[data_name]( 
    lf_Descriptor_t const * const lfDesc 
);
```

If the queried calibration data is made on sensor calibration values, the prototype is : 

```c
lf_query_[data_name]( 
    lf_Size_t const lfChannel, 
    lf_Descriptor_t const * const lfDesc
);
```

The returned type depends on queried calibration data value. The _methods_ section below gives the list of available methods.

## Demonstration

Considering an [Elphel](http://www3.elphel.com/) camera device implemented in the standard storage structure with MAC address _AA:BB:CC:DD:EE:FF_, the following code gives an example of calibration data access through _libfastcal_ and a standard data structure mount point _/data/_ : 

```c
/* Key/value-file descriptor */
lf_Descriptor_t lfDesc;

/* Value that recieve queried calibration data */
lf_Size_t lfValue1 = 0;
lf_Real_t lfValue2 = 0.0;

/* Creation and verification of the descriptor */
if ( lf_parse( "AA:BB:CC:DD:EE:FF", "/data/", & lfDesc ) == LF_TRUE ) {

    /* Query number of camera modules */
    lfValue1 = lf_query_modules( & lfDesc );

    /* Query focal length of channel 8 */
    lfValue2 = lf_query_focalLength( 8, & lfDesc );

    /* Release descriptor */
    lf_release( & lfDesc );

}
```

## Methods

This section gives the list of implemented methods. Starting with calibration data of type string that does not belong to a camera sensor : 

    lf_query_camera                Camera MAC address
    lf_query_model                 Camera model
    lf_query_imu                   Camera IMU device model
    lf_query_gps                   Camera GPS reciever model

and the integer methods : 

    lf_query_modules               Camera module count
    lf_query_channels              Camera sensor count

The calibration data that belong to a camera sensor and in floating point values : 

    lf_query_focalLength           Sensor lense focal length
    lf_query_azimuth               Sight azimuth angle
    lf_query_elevation             Sight elevation angle
    lf_query_heading               Sight azimuth angle correction
    lf_query_pixelSize             Pixel size
    lf_query_px0                   Principal point on equirectangular tile
    lf_query_py0                   Principal point on equirectangular tile
    lf_query_roll                  Sight roll angle
    lf_query_radius                Radius of lense center in camera frame
    lf_query_height                Height of lense center in camera frame
    lf_query_entrancePupilForward  Sensor distance to focal point