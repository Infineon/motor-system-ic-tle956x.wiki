Regarding the functionality, the Library can be split up in three main parts:

 #### 1. core BLDC functionality:
 * Block-commutation functions
 * BEMF-detection
 * hall-sensor-detection
 * RPM PI-regulator
 #### 2. TLE956x configuration
 * SPI configuration
 * interrupt modes
 * halfbridge-control functions
 * high-side-switch functions
 * gate-configuration functions
#### 3. Frontend for debug messages
 * decode error codes and print error messages in the serial bus
 * test functions that require user inputs (Find_Polepairs sketch)