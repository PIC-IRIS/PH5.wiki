### PH5 Data Structure ###

PH5 is built using multiple hdf5 files. It contains a master.ph5 file and a number of mini.ph5 files. The master.ph5 file contains much of the metadata as well as links to the mini.ph5 files. The mini files contain the actual trace data and the number of mini.ph5 files in a given archive depends on the data volume.


* Master.ph5
    * [Experiment_g](https://github.com/PIC-IRIS/PH5/wiki/Experiment-group)
    * Maps_g
    * [Receivers_g](https://github.com/PIC-IRIS/PH5/wiki/Receivers-Group)
    * [Reports_g](https://github.com/PIC-IRIS/PH5/wiki/Reports-Group)
    * [Responses_g](https://github.com/PIC-IRIS/PH5/wiki/Responses-Group)
    * [Sorts_g](https://github.com/PIC-IRIS/PH5/wiki/Sorts-Group)

    