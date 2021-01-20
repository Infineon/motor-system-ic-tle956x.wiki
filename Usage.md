Start with the example sketch **hallsensor_BLDCM.ino**.

Here I go through each function and variable used in this sketch and show up other control possibilities.

(picture 1)

Include the library and create an instance of the class **BLDCMcontrolIno**.

(picture 2)

Set up a GPIO interrupt routine bound to Pin 2 (the interrupt Pin of the TLE956x shield).
By default, the library configures the TLE to throw an interrupt if an error in one or more status register occurs.

**Important note:** In order to use the interrupt function properly, make sure the HSS switch of the board is in position _static_.
Otherwise the interrupt is bound to the PWM of HSS1 and thus called periodically if this HSS is used (e.g. the green LED is on).