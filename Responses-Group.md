### Responses Group ###

The responses group contains information about instrument response including both data logger and sensor

* Responses_g [The responses contains response information for the sensor data logger combinations.]
    * Response_a_xxxxx [The response array is a textural array holding response information in RESP format.]
    * Response_t [The response table holds, bit weight, gain, and a reference to the RESP files.]
        * response_file_a [string 32]
        * response_file_das_a [string 32]
        * response_file_sensor_a [string 32]
        * n_i [int 32]
        * bit_weight
            * value_d [float 64]
            * units_s [string 16]
        * gain
            * value_i [int 32]
            * units_s [string 16]
  
