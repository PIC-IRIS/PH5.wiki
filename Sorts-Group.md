### Sorts Group ###

The sorts group is the heart of PH5. It contains the experiment and event geometry as well as all the metadata needed to tie everything together.


* Sorts_g
    * Array_t_xxx [The array tables contain receiver geometry and metadata.]
        * id_s [string 16]
        * channel_number_i [int 8]
        * description_s [string 1024]
        * seed_band_code_s [string 8]
        * seed_instrument_code_s [string 8]
        * seed_orientation_code_s [string 8]
        * seed_location_code_s [string 8]
        * seed_station_name_s [string 16]
        * sample_rate_i [int 16]
        * sample_rate_multiplier [int 16]
        * receiver_table_n_i [int 32]
        * response_table_n_i [int 32]
        * location
            * coordinate_system_s [string 32]
            * projection_s [string 32]
            * ellipsoid_s [string 32]
            * description_s [string 1024]
            * X
                * value_d [float 64]
                * units_s [string 16]
            * Y
                * value_d [float 64]
                * units_s [string 16]
            * Z
                * value_d [float 64]
                * units_s [string 16]
        * deploy_time
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]
        * pickup_time
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]
        * das
            * serial_number_s [string 64]
            * model_s [string 64]
            * manufacturer_s [string 64]
            * notes_s [string 1024]
        * sensor
            * serial_number_s [string 64]
            * model_s [string 64]
            * manufacturer_s [string 64]
            * notes_s [string 1024]
    * Event_t_XXX [The event table holds information about shots or other events. You may have multiple event tables]
        * id_s [string 16]
        * description_s [string 1024]
        * location
            * coordinate_system_s [string 32]
            * projection_s [string 32]
            * ellipsoid_s [string 32]
            * description_s [string 1024]
            * X
                * value_d [float 64]
                * units_s [string 16]
            * Y
                * value_d [float 64]
                * units_s [string 16]
            * Z
                * value_d [float 64]
                * units_s [string 16]
        * time
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]
        * size 
            * value_d [float 64]
            * units_s [string 16]
        * depth 
            * value_d [float 64]
            * units_s [string 16]
    * Offset_t_XXX_XXX [There should be an offset table for each array and event table combination]
        * event_id_s [string 16]
        * receiver_id_s [string 16]
        * azimuth
            * value_d [float 64]
            * units_s [string 16]
        * offset
            * value_d [float 64]
            * units_s [string 16]
    * Sort_t
        * event_id_s [string 16]
        * array_name_s [string 16]
        * array_t_name_s [string 16]
        * description_s [string 1024]
        * start_time
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]
        * end_time
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]
        * time_stamp
            * ascii_s [string 32]
            * epoch_l [int 64]
            * micro_seconds_i [int 32]
            * type_s [string 8]



        
  