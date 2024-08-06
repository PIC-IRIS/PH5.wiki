# Creating a PH5 Experiment

Refer to the documentation below to learn how to create a PH5 experiment. If you have not yet installed PH5, you must first follow the [Installation Instructions](https://github.com/PIC-IRIS/PH5/wiki/Installation-Instructions). Always update to the [latest release of PH5](https://github.com/PIC-IRIS/PH5/releases/tag/v4.1.2) if you have an older version installed.

| Document      | Description   | 
| ------------- |-------------|
| [PH5 Long Documentation](https://www.passcal.nmt.edu/webfm_send/3065) | This complete guide will walk you through generating a PH5 archive for both active and mixed mode experiments. |
| [PH5 in a Nutshell](https://www.passcal.nmt.edu/webfm_send/3040) | This abbreviated guide will walk you through creating the directories and adding data to the PH5 archive, formatting and loading metadata, calculating derived tables and loading responses and validating |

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

Please refer to the instructions below for archiving PH5 experiments at the IRIS DMC. Before archiving, please review PASSCAL's guidelines for [archiving active source datasets](https://www.passcal.nmt.edu/content/what-needed-archive-your-active-source-data-set).

### Archiving a new PH5 Experiment at the IRIS DMC

1.) Validate your experiment by following [these steps](https://github.com/PIC-IRIS/PH5/wiki/PH5-Creating-Validating-and-Archiving#validating-a-ph5-experiment). Failure to submit a complete PH5 experiment will delay the archiving of your experiment.

2.) Contact the IRIS DMC Data Group at engine_room@iris.washington.edu to coordinate how you are going to send your data to the DMC. Large experiments (>100GB) are normally mailed to the DMC on a disk or uploaded using [BBCP](https://www.slac.stanford.edu/~abh/bbcp/). Smaller experiments may be uploaded using FTP.

3.) Once your experiment arrives at the DMC it will be further tested for compatibility with the PH5 Web Services. If your experiment required additional changes by DMC staff, then you may be asked to verify the accuracy of any required changes. Once your experiment is deemed archive ready, it will be made available through the [PH5 Web Services](https://github.com/PIC-IRIS/PH5/wiki/PH5-Web-Services).

### Archiving Data Service Runs

Data sometimes needs to be collected from the field incrementally due to the limited storage capacity of nodal instruments. This process is often referred to as a service run.

For each service run, users may send the IRIS DMC an updated master.ph5 file that includes any metadata changes, as well as, the new time-series data (miniPH5_#####.ph5 files) that are associated with the coverage of the updated metadata. Please coordinate this by contacting the IRIS DMC Data Group at engine_room@iris.washington.edu.

The process for updating metadata and adding new timeseries data to an existing experiment is outlined below:

#### Adding timeseries data from a service run:

New timeseries data for service runs should be added to an existing master.ph5 file using the following processes.

<u>Loading Fairfield SEG-D files</u>

`segdtoph5 -f <file_list> -n master.ph5 -U <UTM_zone> -M <num_mini> -S <first_mini>`

`-U <UTM_zone>` flag: Specifies which UTM zone the data were collected in so that the converted latitude/longitude will be correct. For UTM zone, you just need the number (no N or S). The <file_list> should contain the complete absolute path to the .rg16 files created after you run unsimpleton (page 5 of the [PH5 Long Documentation](https://www.passcal.nmt.edu/webfm_send/2936)).

`-M <num_mini>` flag: The -M flag will create the specified number of miniPH5_#####.ph5 files. If each additional raw data file is greater than 2Gb, specify the -M flag to equal the number of raw data files. Otherwise, specify the -M flag to equal 1/2 the data volume to be loaded, in integer GB.

`-S <first_mini>` flag: The -S flag specifies the index of the first miniPH5_#####.ph5 file. Set the -S flag to one greater than the last miniPH5_#####.ph5 file that is already in your archive. For example, if the last miniPH5_#####.ph5 file in your archive before adding new data is named miniPH5_00036.ph5, use '-S 37' in your segdtoph5 command.

The `segdtoph5` command loads the raw waveform data into miniPH5_*****.ph5 files and creates references in the master.ph5 that associate the metadata to the timeseries waveform data.

#### Updating metadata to include new data from a service run:

> _Below is the process for updating the array table since it is most likely to change during a service run. Please note that the `Experiment_t` table may also need to updated using this procedure if the network start and end times also need to be adjusted._

1.) Dump the arrays table to a KEF file

  `ph5tokef -p <ph5-directory-path> -n master.ph5 —all_arrays > all_arrays.kef`


2.) Make any edits to the network and/or station metadata.

Station start and end times often need to be adjusted to include the addition of new timeseries data that was collected during the latest service run. Additionally, new epochs may have to be created if other instrument info was changed, such as station latitude/longitudes. The bottom line is that the metadata should reflect in full detail how the instruments were deployed in the field.

KEF files may be edited directly or converted to CSV in order to make edits in Microsoft Excel or 
another spreadsheet editor (recommended).

To convert KEF file to CSV for editing use:

`keftocsv -f all_arrays.kef -o all_arrays.csv`

To updated metadata in the CSV file back to to a KEF file use:

`csvtokef -f all_arrays.csv -o all_arrays_new.kef`

3.) Use the `nuke_table` (alias to `delete_table`) command to remove the old metadata.
```
nuke_table -p <ph5-directory-path> -n master.ph5 -A 1 // deletes array 1 metadata from PH5
nuke_table -p <ph5-directory-path> -n master.ph5 -A 2 // deletes array 2 metadata from PH5
…etc for all arrays
```

4.) Load the updated metadata into the master.ph5 file

`keftoph5 -p <ph5-directory-path> -n master.ph5 -k all_arrays_new.kef`

5.) After updating the array tables/metadata, the event metadata may also be updated using `keftoph5`. Also if additional sources or instruments are added, the offset table needs to be replaced by re-running `geo_kef_gen`.

