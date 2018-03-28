Visit this [link](http://www.cryer.co.uk/file-types/s/sis/softwareinstallsis.pdf) for detail info. This page is just a recap.

## Initial view

The Symbian Package file (aka SIS) is a complex piece of design.
A SIS consists of a Header, mutiple Controllers and Data

## Header

The header contains **3 uid**: one is magic number, the second is for reserve use, and the third is the uid of the app.
EKA2L1 takes this UID and immediately create an app folder for the file. App is installed mostly on E: (SD Card), with exception of app required to be installed on Local Drive. App data folder is created with path: DVC:/Private/<UID>

## 
