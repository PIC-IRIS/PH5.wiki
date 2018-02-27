### Welcome to the PH5 wiki.

This wiki contains information on requirements, installation instructions, usage, as well as the underlying structure of PH5. To get started using PH5 please see the wiki page on [Creating, Validating, and Archiving a PH5 experiment](https://github.com/PIC-IRIS/PH5/wiki/PH5-Creating-Validating-and-Archiving).

### What is PH5
PH5 is the [PASSCAL Instrument Center](http://passcal.nmt.edu/) recommended archival format for active, passive, and mixed source seismological data sets. PASSCAL has transitioned to PH5, PASSCAL's implementation of the hierarchical data format, version 5 (HDF5) data model, as the preferred archival format. The strengths of HDF5 make it an attractive model for an active source archival data format.

HDF is:

* Extensible and portable, allowing it to evolve and operate on a variety of platforms through a number of programming interfaces
* Self describing and allows direct access to parts of the file without the need to parse the entire file
* Has been in use for two decades and is utilized in a variety of disciplines, from aerospace to the medical field.

PH5 is a unified archiving format designed to make archival and retrieval of data as simple as possible. PH5's architecture also allows for quick editing of experiment metadata. This is because metadata is separated from the rest of the data allowing the metadata data to be updated and edited without having to reprocess and transmit the entire dataset of an experiment.

### IRIS/PASSCAL PH5 Archive

View a listing of experiments currently archived as PH5:
* [PH5 Web Services (parital listing)](http://service.iris.edu/ph5ws/station/1/query?format=text&level=network&nodata=404)
* [PH5 Web Form (partial listing)](http://ds.iris.edu/pic-ph5/experiment_list.php)

View and interactive map of PH5 experiments:
* [IRIS GMAP (web services only)](http://ds.iris.edu/gmap/#network=*&planet=earth&datacenter=IRISPH5)




