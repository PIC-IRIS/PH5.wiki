## Creating a PH5 Experiment

Refer to the documentation below to learn how to create a PH5 experiment for archiving at the [IRIS DMC](https://ds.iris.edu/ds/nodes/dmc/).

| Document      | Description   | 
| ------------- |-------------|
| [PH5 Long Documentation](https://www.passcal.nmt.edu/webfm_send/2924) | This complete guide will walk you through generating a PH5 archive for both active and mixed mode experiments. |
| [PH5 in a Nutshell](https://www.passcal.nmt.edu/webfm_send/2923) | This abbreviated guide will walk you through creating the directories and adding data to the PH5 archive, formatting and loading metadata, calculating derived tables and loading responses and validating |

## Steps for Archiving a Non-PASSCAL PH5 Experiment at the IRIS DMC

1.) Validate your  experiment using the PH5 validation command (ph5validate). PH5 validate is available in PH5 version v4.0.5 and later. Failure to submit a valid PH5 experiment will delay the archiving of your experiment.

2.) Run the ph5tostationxml, ph5event (if applicable), and ph5toms commands and manually confirm that outputted metadata and waveform data are accurate. Please run the ph5tostationxml command at the “response” level to view the maximum level of metadata details.

3.) Contact the IRIS DMC Data Group at engine_room@iris.washington.edu to coordinate how you are going to send your data to the DMC. Large experiments (>100GB) are normally mailed to the DMC on a disk or uploaded using BBCP (https://www.slac.stanford.edu/~abh/bbcp/). Smaller experiments may be uploaded using FTP.

4.) Once your experiment arrives at the DMC it will be further tested for compatibility with the PH5 Web Services. If your experiment required additional changes by DMC staff, then you may be asked to verify the accuracy of any required changes. Once your experiment is deemed archive ready, it will be made available through the [PH5 Web Services](https://github.com/PIC-IRIS/PH5/wiki/PH5-Web-Services).

