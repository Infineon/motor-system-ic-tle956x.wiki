
This library is designed for multiple platforms with Arduino/Genuino compatible headers and different SDKs. The following hardware platforms are compatible and tested:

| Hardware platform| Type      |  SDK        | file marker | tested |
|------------------|-----------|-------------|-------------|--------|
| Arduino/Genuino  | UNO       | Arduino IDE | -ino        | yes    |
|                  | MEGA 2560 | Arduino IDE | -ino        |        |

## TLE9563 BLDC motor control shield pinout

<img src="images/BLDC_Shield_TLE9563_Pinout.png" title="BLDC SHIELD with TLE9563 pinout diagram">

## Jumper settings

For plug & play operation with the provided example code, it's recommended to set the following jumpers:

* 3 jumpers on J2 to connect the RGB LED with the HSS of the TLE9563
* 1 jumper on P3 to enable green status LED, which indicates VCC1 is active
* 1 jumper on P5 to connect board supply voltages
* 1 jumper on P2 to enable software-development mode
