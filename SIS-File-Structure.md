Visit this [link](http://www.cryer.co.uk/file-types/s/sis/softwareinstallsis.pdf) for detail info. This page is just a recap.

## Initial view

The Symbian Package file (aka SIS) is a complex piece of design.
A SIS consists of a Header, mutiple Controllers and Data

## Header

The header contains **3 uid**: one is magic number, the second is for reserve use, and the third is the uid of the app.

EKA2L1 takes this UID and immediately create an app folder for the file. App is installed mostly on E: (SD Card), with exception of app required to be installed on Local Drive. App data folder is created with path: DVC:/Private/<UID>

## Field

Every structure parsed from this file follow the same pattern. Structures are based on a class called SISField, which contains the hybrid field type and the physical size of data. The size is either 4 or 8 bits. To decide what to choose, first read 4 bytes and get the most significant bit ((num & 0xFFFFFFFF) << 31). If it's zero, continue reading. 

```c++
struct sis_field {
    sis_field_type type;
    uint32_t len_low, len_high;
}
```

EKA2L1 stores the length in two int, one is high and one is low. Each time you read any structure that based on this, you need to read those.

## Alignment

For fast IO operation, the file is padded with zero to align with 4. So each time you finished reading something, check your stream read pointer. If it's not aligned with 4, do something to fix it up!!!
EKA2L1 use this:

```c++
void sis_parser::valid_offset() {
    size_t crr = stream->tellg();

    if (crr % 4 != 0) {
        // Seek current
        jump_t(4 - crr %4);
    }
}
```

## Contents

SISContents contains all metadatas and app datas. 

```c++
struct sis_contents: public sis_type {
   sis_controller_checksum controller_checksum;
   sis_data_checksum data_checksum;

   sis_controller controller;
   sis_data data;
}
```
