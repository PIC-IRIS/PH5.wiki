# Creating a PH5 Experiment

Refer to the documentation below to learn how to create a PH5 experiment. If you have not yet installed PH5, you must first follow the [Installation Instructions](https://github.com/PIC-IRIS/PH5/wiki/Installation-Instructions). Always update to the [latest release of PH5](https://github.com/PIC-IRIS/PH5/releases/tag/v4.1.2) if you have an older version installed.

| Document      | Description   | 
| ------------- |-------------|
| [PH5 Long Documentation](https://www.passcal.nmt.edu/webfm_send/2936) | This complete guide will walk you through generating a PH5 archive for both active and mixed mode experiments. |
| [PH5 in a Nutshell](https://www.passcal.nmt.edu/webfm_send/2935) | This abbreviated guide will walk you through creating the directories and adding data to the PH5 archive, formatting and loading metadata, calculating derived tables and loading responses and validating |

# Validating a PH5 Experiment

Please validate your PH5 experiment before submitting it the IRIS DMC for achiving. Failure to submit a complete PH5 experiment will delay the archiving of your experiment.

1.) Check your experiment for completeness using the PH5 validation command (`ph5_validate`):

* **ph5_validate** - Runs a suite of tests to check for metadata accuracy and completeness. PH5 validate is available in PH5 version v4.0.5 and later. Always update to the [latest release of PH5](https://github.com/PIC-IRIS/PH5/releases/tag/v4.1.2).
  * Example: `ph5_validate -p <path/to/ph5/dataset/directory/> -n master.ph5 --level info`

2.) Run the the following extraction commands and confirm that outputted metadata and waveform data are accurate:

* **ph5tostationxml** - extracts station metadata from PH5
  * Example: `ph5tostationxml -p <path/to/ph5/dataset/directory/> -n master.ph5 --level response`

  * Please run the ph5tostationxml command at the “response” level to ensure that both sensor and digitizer responses are able to be extracted.
* **ph5toms** - extracts timeseries data from PH5
  * Example: `ph5toms -p <path/to/ph5/dataset/directory/> -n master.ph5 --starttime <YYYY-mm-ddTHH:MM:SS.ss> --stoptime <YYYY-mm-ddTHH:MM:SS.ss>`
* **ph5toexml (if applicable)** - extracts event (shot) metadata from PH5
  * Example: `ph5toexml -p <path/to/ph5/dataset/directory/> -n master.ph5`

# Archiving a PH5 Experiment

Please refer to the instructions below for archiving PH5 experiments at the IRIS DMC.

### Steps for Archiving a PASSCAL PH5 Experiment

Refer to the following page for information about archiving a PASSCAL PH5 experiment: https://www.passcal.nmt.edu/content/what-needed-archive-your-active-source-data-set

### Steps for Archiving a Non-PASSCAL PH5 Experiment

1.) Validate your experiment by following [these steps](https://github.com/PIC-IRIS/PH5/wiki/PH5-Creating-Validating-and-Archiving#validating-a-ph5-experiment). Failure to submit a complete PH5 experiment will delay the archiving of your experiment.

2.) Contact the IRIS DMC Data Group at engine_room@iris.washington.edu to coordinate how you are going to send your data to the DMC. Large experiments (>100GB) are normally mailed to the DMC on a disk or uploaded using [BBCP](https://www.slac.stanford.edu/~abh/bbcp/). Smaller experiments may be uploaded using FTP.

3.) Once your experiment arrives at the DMC it will be further tested for compatibility with the PH5 Web Services. If your experiment required additional changes by DMC staff, then you may be asked to verify the accuracy of any required changes. Once your experiment is deemed archive ready, it will be made available through the [PH5 Web Services](https://github.com/PIC-IRIS/PH5/wiki/PH5-Web-Services).

