### PH5 Data Structure ###

PH5 is built using multiple HDF5 files. It contains a master.ph5 file and a number of miniPH5_#####.ph5 files.

The master.ph5 file contains much of the metadata as well as links to the mini.ph5 files. The miniPH5_#####.ph5 files contain the actual timeseries data. The number of miniPH5_#####.ph5 files in a given archive depends on the data volume.

<u>A master.ph5 file contains 6 HDF5 groups:</u>
* master.ph5
    * [Experiment_g](https://github.com/PIC-IRIS/PH5/wiki/Experiment-group)
        * Experiment_t
          * Experiment level metadata
        * Maps_g
        * [Receivers_g](https://github.com/PIC-IRIS/PH5/wiki/Receivers-Group)
            * Holds trace data, metadata related to trace data, and links to the miniPH5_#####.ph5 files containing timeseries data.
        * [Reports_g](https://github.com/PIC-IRIS/PH5/wiki/Reports-Group)
           * Contains any documents and/or reports for the experiment. 
        * [Responses_g](https://github.com/PIC-IRIS/PH5/wiki/Responses-Group)
            * Contains information about instrument response including both data logger and sensor.
        * [Sorts_g](https://github.com/PIC-IRIS/PH5/wiki/Sorts-Group)
            * Contains the experiment geometry (array and event) as well as all the metadata needed to tie everything together.

    