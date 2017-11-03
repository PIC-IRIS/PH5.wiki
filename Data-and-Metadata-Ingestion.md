| Program       | Description   | 
| ------------- |-------------|
| pforma    | Load raw data files into a family of ph5 files. Works with texan raw, rt-130 raw, and fairfield SEG-D files. Runs conversions in parallel to process largish data sets. To process a small data set use the command line programs | 
| 125atoph5    | A command line program to load RefTek texan 125a TRD files into a family of ph5 files.      | 
| 130toph5 | A command line program to load raw RefTek rt-130 data into a family of ph5 files.     |
| graotoph5 | A command line program to load MSEED data into a family of ph5 files. Can also read using web services.      |
| seg2toph5 | A command line program to load SEG-2 files from Geometrics StrataVisors into a family of ph5 files.     |
| segdtoph5 | A command line program to load Fairfield nodal SEG-D files from 1-C and 3-C nodes into a family of ph5 files.|
| segytoph5 | A command line program to load SEG-Y data into a family of ph5 files.      |
| noven | Read in meta-data in csv format and perform initial quality control. Produces kitchen exchange format (KEF) files that can be loaded directly into a family of ph5 files.      |
| time_kef_gen | Calculate clock drift from texan data previously loaded into a family of ph5 files and produce a kitchen exchange format (KEF) file containing clock correction information. The KEF file can then be loaded directly into the family of ph5 files.      |
| geo_kef_gen | A command line program that calculates shot to receiver distances containing the sign from previously loaded station and shot geometries and produces a kitchen exchange format file (KEF).      |
| keftoph5 | A command line program to load a KEF file into a family of ph5 files.     |
| ph5_merge_helper | A utility program to aid merging multiple families of ph5 files possibly from multiple deployment and processing sites.     |
| sort_kef_gen | Create a cross reference KEF file between loaded time series data and station meta-data.      |
| initialize_ph5 | Create an empty ph5 family of files.      |
| recreate_external_references | Recreate external references in master ph5 file to time series data in external (mini) ph5 files from index of loaded data contained in master file.      |
| resp_load | Creates a CSV template for and loads RESP files into PH5      |

