
Regarding the functionality, the library can be split up in four main parts:

#### 1. BLDC motor control functionality

* block-commutation functions
* BEMF detection
* hall-sensor detection
* RPM PI-regulator
* related files: _/src/corelib/BLDCM-control.hpp, BLDCM-control.cpp_

#### 2. TLE956x configuration

* SPI configuration
* interrupt modes
* half-bridge-control functions
* high-side-switch functions
* gate-configuration functions
* related files: _/src/corelib/TLE9563.hpp, TLE9563-reg.hpp, TLE9563.cpp_

#### 3. Frontend for debug messages

* decode error codes and print error messages in the serial bus
* test functions that require user inputs (find_polepairs_BLDCM sketch)
* related files: _/src/corelib/BLDCM-control.hpp, BLDCM-frontend.cpp_

#### 4. Platform abstracted layer (PAL) files

* most files are related to this architecture
* _/src/config/..._ contains framework-selection defines
* _/src/framework/..._ contains PAL libs for every supported platform
* _/src/pal/..._ contains virtual function definitions
* _/src/util/..._ contains logger functions for debug message output
* _/src/..._ (e.g. BLDCM-control-ino.cpp) connects the platform independent core-library with a specific PAL framework 
* pin definitions are stored in e.g. _/src/framework/arduino/wrapper/pin-config-arduino.cpp_
