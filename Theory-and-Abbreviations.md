## Theory

### BEMF position feedback
BEMF means **Back-Electromotive Force** and is a common way, to drive a brushless motor **without a sensor**. Every motor has in fact three coils (can be more but they are wired together internal) and thus for each coil one wire. When driving the motor, always two wires provide the voltage, while the third wire is floating. Once the motor spins fast enough, a voltage will be inducted in the third coil and since the corresponding wire is floating, the inducted voltage can be measured by the on-board analog comparator. Thus the comparator delivers three digital output signals, that behave a bit similar to a hall-sensor signal. However this signal is only available, when the motor already turns, what is the reason, why you need an open-loop commutation to start the motor.

### Hall-sensor position feedback

For more accurate BLDC-control, you need to use a motor with built-in hall-sensors. These motors are typically more expensive, have more wires (3 for Phases + 5 for hall-sensor), but they provide accurate position feedback, even when they don't move. Another advantage is, to be able to drive the BLDC motor in field-weakening range. This means the motor turns with its double speed but less torque.

## Abbreviations

|      |                           |
|------|---------------------------|
|BEMF  |Back-Electromotive Force   |
|BLDCM |Brushless DC Motor         |
|HAL   |Hardware Abstracted Layer  |
|HSS   |High-Side-Switch           |
|PAL   |Platform Abstracted Layer  |
|PWM   |Pulse-Width Modulation     |
|RPM   |Rounds Per Minute          |
|SBC   |System Basis Chip          |
|SPI   |Serial Peripheral Interface|