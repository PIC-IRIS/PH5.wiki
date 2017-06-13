# PH5 Requirements #
These requirements are specifically for centOS 7 as CentOS 7 is the recommended platform. If you are using ubuntu replace 'yum' commands with apt-get. The environment.yml file referenced should be used to create an Anaconda Python virtual environment.

### System Dependencies:
* yum install epel-release
* yum install python-devel
* yum install lapack-devel
* yum install atlas-devel
* yum install proj-devel
* yum install qt4
* yum install PyQt4-devel
* yum install cmake
* hdf5 (install from source)
* yum install qt-mobility
* yum install qtwebkit
* yum install PyQt4-webkit
* yum install geos-devel
* yum install libpng-devel
* yum install tk
* yum install tk-devel
* yum install tkinter
* yum install libxml2-devel
* yum install libxslt-devel

### Python Dependencies:
[environment.yml](https://github.com/PIC-IRIS/PH5/blob/master/environment.yml)

Hdfview can be downloaded from the hdfgroup website and can be useful (but very slow) in viewing PH5 files.

