The [IRIS DMC](http://ds.iris.edu/ds/nodes/dmc/) in collaboration with the [IRIS PASSCAL Information Center](https://www.passcal.nmt.edu/) maintain three FDSN compliant PH5 web service interfaces. These services are designed to provide an interface for access to time series PH5 datasets, related station metadata, and active (controlled) source event information stored at the IRIS DMC in Seattle WA.

| Service        | Web Service Location                       | Description                                 |
| -------------- | ------------------------------------------ | ------------------------------------------- |
| ph5-dataselect | http://service.iris.edu/ph5ws/dataselect/1 | Return time series data in miniSEED and SAC format |
| ph5-station    | http://service.iris.edu/ph5/station/1      | Return station metadata in FDSN StationXML version 1.0 and IRIS Text format |
| ph5-event      | http://service.iris.edu/ph5/event/1        | Return controlled source event metadata in QuakeML version 1.2 and IRIS ShotText format |

For accessing station and event metadata, the PH5 Station and PH5 Event Web Services are provided. The PH5 Station Web Service offers station metadata formatted as FDSN StationXML or IRIS StationTXT. Similarly, the PH5 Event Web Service offers event metadata in both QuakeML and in a new pipe delimited IRIS ShotText format. 

The PH5 Dataselect Web Service can stream waveform data in both miniSEED or as a compressed-zip of SAC formatted files. Users who require data in SEG-Y format will need to use a legacy PH5 Web Form, which will remain active for this purpose. 

For active source experiments, the PH5 Dataselect service also provides a new request type for requesting data in the order that shots (events) occurred.

## DMC data access tools
The PH5 Web Services are designed to work with the majority of existing FDSN web service clients, such as [irisFetch.m](http://ds.iris.edu/ds/nodes/dmc/software/downloads/irisFetch.m/), [FetchData](https://seiscode.iris.washington.edu/projects/ws-fetch-scripts/wiki), [FetchMetadata](https://seiscode.iris.washington.edu/projects/ws-fetch-scripts/wiki) and [ObsPy](https://github.com/obspy/obspy/wiki).

## Running on a local experiment
At the lowest level the PH5 Dataselect, Station, and Event Web Services use the /ph5/clients/ph5tomsAPI.py, /ph5/clients/ph5tostationxml.py, and /ph5/clients/ph5toevent.py modules. These python modules can be imported or run as command line scripts to implement the core web services extraction code on a local PH5 experiment.










