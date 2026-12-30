# EV3 library

The EV3 library lets you control the LEGO Mindstorms EV3 robot. Every function has the same name, arguments and behaviour in Source (JavaScript) and in Python.

To set up a robot and run programs on it, see the [guide for Source](./) or the [guide for Python](python/).

A value of type `peripheral` stands for a motor, sensor or LED of the robot.

- **Motors:** [`ev3_motorA`](#ev3_motorA), [`ev3_motorB`](#ev3_motorB), [`ev3_motorC`](#ev3_motorC), [`ev3_motorD`](#ev3_motorD), [`ev3_runForTime`](#ev3_runForTime), [`ev3_runToAbsolutePosition`](#ev3_runToAbsolutePosition), [`ev3_runToRelativePosition`](#ev3_runToRelativePosition), [`ev3_motorGetPosition`](#ev3_motorGetPosition), [`ev3_motorGetSpeed`](#ev3_motorGetSpeed), [`ev3_motorSetSpeed`](#ev3_motorSetSpeed), [`ev3_motorStart`](#ev3_motorStart), [`ev3_motorStop`](#ev3_motorStop), [`ev3_motorSetStopAction`](#ev3_motorSetStopAction)
- **Colour sensor:** [`ev3_colorSensor`](#ev3_colorSensor), [`ev3_colorSensorRed`](#ev3_colorSensorRed), [`ev3_colorSensorGreen`](#ev3_colorSensorGreen), [`ev3_colorSensorBlue`](#ev3_colorSensorBlue), [`ev3_colorSensorGetColor`](#ev3_colorSensorGetColor), [`ev3_reflectedLightIntensity`](#ev3_reflectedLightIntensity), [`ev3_ambientLightIntensity`](#ev3_ambientLightIntensity)
- **Touch sensors:** [`ev3_touchSensor1`](#ev3_touchSensor1), [`ev3_touchSensor2`](#ev3_touchSensor2), [`ev3_touchSensor3`](#ev3_touchSensor3), [`ev3_touchSensor4`](#ev3_touchSensor4), [`ev3_touchSensorPressed`](#ev3_touchSensorPressed)
- **Ultrasonic sensor:** [`ev3_ultrasonicSensor`](#ev3_ultrasonicSensor), [`ev3_ultrasonicSensorDistance`](#ev3_ultrasonicSensorDistance)
- **Gyro sensor:** [`ev3_gyroSensor`](#ev3_gyroSensor), [`ev3_gyroSensorRate`](#ev3_gyroSensorRate), [`ev3_gyroSensorAngle`](#ev3_gyroSensorAngle)
- **LEDs:** [`ev3_ledLeftGreen`](#ev3_ledLeftGreen), [`ev3_ledLeftRed`](#ev3_ledLeftRed), [`ev3_ledRightGreen`](#ev3_ledRightGreen), [`ev3_ledRightRed`](#ev3_ledRightRed), [`ev3_ledGetBrightness`](#ev3_ledGetBrightness), [`ev3_ledSetBrightness`](#ev3_ledSetBrightness)
- **Sound:** [`ev3_speak`](#ev3_speak), [`ev3_playSequence`](#ev3_playSequence)
- **Buttons, timing and connections:** [`ev3_connected`](#ev3_connected), [`ev3_pause`](#ev3_pause), [`ev3_hello`](#ev3_hello), [`ev3_waitForButtonPress`](#ev3_waitForButtonPress)

## Motors

### ev3_motorA
{: #ev3_motorA}

`ev3_motorA()`

Gets the motor connected to port A.

Returns (peripheral): The motor connected to port A

### ev3_motorB
{: #ev3_motorB}

`ev3_motorB()`

Gets the motor connected to port B.

Returns (peripheral): The motor connected to port B

### ev3_motorC
{: #ev3_motorC}

`ev3_motorC()`

Gets the motor connected to port C.

Returns (peripheral): The motor connected to port C

### ev3_motorD
{: #ev3_motorD}

`ev3_motorD()`

Gets the motor connected to port D.

Returns (peripheral): The motor connected to port D

### ev3_runForTime
{: #ev3_runForTime}

`ev3_runForTime(motor, time, speed)`

Causes the motor to rotate for a specified duration at the specified speed.

Note: this works by sending instructions to the motors. This will return almost immediately, without waiting for the motor to actually run for the specified duration. If you wish to wait, use [`ev3_pause`](#ev3_pause).

Parameters:

- `motor` (peripheral): The motor
- `time` (number): The duration to turn, in milliseconds
- `speed` (number): The speed to run at, in tacho counts per second

### ev3_runToAbsolutePosition
{: #ev3_runToAbsolutePosition}

`ev3_runToAbsolutePosition(motor, position, speed)`

Causes the motor to rotate to the given absolute position (as reported by [`ev3_motorGetPosition`](#ev3_motorGetPosition)) with the given speed.

Note: this works by sending instructions to the motors. This will return almost immediately, without waiting for the motor to reach the given absolute position. If you wish to wait, use [`ev3_pause`](#ev3_pause).

Parameters:

- `motor` (peripheral): The motor
- `position` (number): The absolute position to turn to
- `speed` (number): The speed to run at, in tacho counts per second

### ev3_runToRelativePosition
{: #ev3_runToRelativePosition}

`ev3_runToRelativePosition(motor, position, speed)`

Causes the motor to rotate until the position reaches [`ev3_motorGetPosition`](#ev3_motorGetPosition)() + position with the given speed.

Note: this works by sending instructions to the motors. This will return almost immediately, without waiting for the motor to reach the given absolute position. If you wish to wait, use [`ev3_pause`](#ev3_pause).

Parameters:

- `motor` (peripheral): The motor
- `position` (number): The amount to turn
- `speed` (number): The speed to run at, in tacho counts per second

### ev3_motorGetPosition
{: #ev3_motorGetPosition}

`ev3_motorGetPosition(motor)`

Gets the motor's current position, in pulses of the rotary encoder.

Parameters:

- `motor` (peripheral): The motor

Returns (number): The current position.

### ev3_motorGetSpeed
{: #ev3_motorGetSpeed}

`ev3_motorGetSpeed(motor)`

Gets the motor's current speed, in tacho counts per second.

Parameters:

- `motor` (peripheral): The motor

Returns (number): The current speed.

### ev3_motorSetSpeed
{: #ev3_motorSetSpeed}

`ev3_motorSetSpeed(motor, speed)`

Sets the speed the motor will run at the next time [`ev3_motorStart`](#ev3_motorStart) is called.

Parameters:

- `motor` (peripheral): The motor
- `speed` (number): The speed to run at, in tacho counts per second

### ev3_motorStart
{: #ev3_motorStart}

`ev3_motorStart(motor)`

Causes the motor to start with the previously set speed and stop action (see [`ev3_motorSetSpeed`](#ev3_motorSetSpeed) and [`ev3_motorSetStopAction`](#ev3_motorSetStopAction)).

Parameters:

- `motor` (peripheral): The motor

### ev3_motorStop
{: #ev3_motorStop}

`ev3_motorStop(motor)`

Causes the motor to stop using the previously set stop action.

Parameters:

- `motor` (peripheral): The motor

### ev3_motorSetStopAction
{: #ev3_motorSetStopAction}

`ev3_motorSetStopAction(motor, stopAction)`

Sets the stop action of the motor.

Possible stop actions are:

- `"coast"`: power will be removed from the motor and it will freely coast to a stop.
- `"brake"`: power will be removed from the motor and a passive electrical load will be placed on the motor. This load will absorb the energy from the rotation of the motors and cause the motor to stop more quickly than coasting.
- `"hold"`: actively try to hold the motor at the current position. If an external force tries to turn the motor, the motor will ‘push back’ to maintain its position.

Parameters:

- `motor` (peripheral): The motor.
- `stopAction` (string): The stop action to use.

## Colour sensor

### ev3_colorSensor
{: #ev3_colorSensor}

`ev3_colorSensor()`

Gets the colour sensor connected any of ports 1, 2, 3 or 4.

Returns (peripheral): The colour sensor.

### ev3_colorSensorRed
{: #ev3_colorSensorRed}

`ev3_colorSensorRed(colorSensor)`

Gets the amount of red seen by the colour sensor.

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): The amount of red, in sensor-specific units.

### ev3_colorSensorGreen
{: #ev3_colorSensorGreen}

`ev3_colorSensorGreen(colorSensor)`

Gets the amount of green seen by the colour sensor.

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): The amount of green, in sensor-specific units.

### ev3_colorSensorBlue
{: #ev3_colorSensorBlue}

`ev3_colorSensorBlue(colorSensor)`

Gets the amount of blue seen by the colour sensor.

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): The amount of blue, in sensor-specific units.

### ev3_colorSensorGetColor
{: #ev3_colorSensorGetColor}

`ev3_colorSensorGetColor(colorSensor)`

Gets the colour as seen by the colour sensor.

Possible colour return values are:

- 0 none
- 1 black
- 2 blue
- 3 green
- 4 yellow
- 5 red
- 6 white
- 7 brown

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): A number representing the colour observed by the device.

### ev3_reflectedLightIntensity
{: #ev3_reflectedLightIntensity}

`ev3_reflectedLightIntensity(colorSensor)`

Gets the reflected light intensity seen by the colour sensor.

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): The reflected light intensity, as a percentage from 0 to 100.

### ev3_ambientLightIntensity
{: #ev3_ambientLightIntensity}

`ev3_ambientLightIntensity(colorSensor)`

Gets the ambient light intensity seen by the colour sensor.

Parameters:

- `colorSensor` (peripheral): The colour sensor.

Returns (number): The ambient light intensity, as a percentage from 0 to 100.

## Touch sensors

### ev3_touchSensor1
{: #ev3_touchSensor1}

`ev3_touchSensor1()`

Gets the touch sensor connected to port 1.

Returns (peripheral): The touch sensor.

### ev3_touchSensor2
{: #ev3_touchSensor2}

`ev3_touchSensor2()`

Gets the touch sensor connected to port 2.

Returns (peripheral): The touch sensor.

### ev3_touchSensor3
{: #ev3_touchSensor3}

`ev3_touchSensor3()`

Gets the touch sensor connected to port 3.

Returns (peripheral): The touch sensor.

### ev3_touchSensor4
{: #ev3_touchSensor4}

`ev3_touchSensor4()`

Gets the touch sensor connected to port 4.

Returns (peripheral): The touch sensor.

### ev3_touchSensorPressed
{: #ev3_touchSensorPressed}

`ev3_touchSensorPressed(touchSensor)`

Gets whether the touch sensor is pressed.

Parameters:

- `touchSensor` (peripheral): The touch sensor.

Returns (boolean): true when the touch sensor is pressed, false otherwise.

## Ultrasonic sensor

### ev3_ultrasonicSensor
{: #ev3_ultrasonicSensor}

`ev3_ultrasonicSensor()`

Gets the ultrasonic sensor connected any of ports 1, 2, 3 or 4.

Returns (peripheral): The ultrasonic sensor.

### ev3_ultrasonicSensorDistance
{: #ev3_ultrasonicSensorDistance}

`ev3_ultrasonicSensorDistance(ultrasonicSensor)`

Gets the distance read by the ultrasonic sensor in centimeters.

Parameters:

- `ultrasonicSensor` (peripheral): The ultrasonic sensor.

Returns (number): The distance, in centimeters.

## Gyro sensor

### ev3_gyroSensor
{: #ev3_gyroSensor}

`ev3_gyroSensor()`

Gets the gyro sensor connected any of ports 1, 2, 3 or 4.

Returns (peripheral): The gyro sensor.

### ev3_gyroSensorRate
{: #ev3_gyroSensorRate}

`ev3_gyroSensorRate(gyroSensor)`

Gets the rate of rotation detected by the gyro sensor.

Parameters:

- `gyroSensor` (peripheral): The gyro sensor.

Returns (number): The rate of rotation, in degrees per second.

### ev3_gyroSensorAngle
{: #ev3_gyroSensorAngle}

`ev3_gyroSensorAngle(gyroSensor)`

Gets the absolute angle detected by the gyro sensor, measured from when the sensor was last switched to angle mode from sensor rate mode.

Parameters:

- `gyroSensor` (peripheral): The gyro sensor.

Returns (number): The angle, in degrees.

## LEDs

### ev3_ledLeftGreen
{: #ev3_ledLeftGreen}

`ev3_ledLeftGreen()`

Gets the left green LED.

Note that the four LEDs on the EV3 are laid out in two pairs of green and red. If both in a pair are turned on, you can vary the colours in a small spectrum between red and green.

Returns (peripheral): The left green LED

### ev3_ledLeftRed
{: #ev3_ledLeftRed}

`ev3_ledLeftRed()`

Gets the left red LED.

Note that the four LEDs on the EV3 are laid out in two pairs of green and red. If both in a pair are turned on, you can vary the colours in a small spectrum between red and green.

Returns (peripheral): The left red LED

### ev3_ledRightGreen
{: #ev3_ledRightGreen}

`ev3_ledRightGreen()`

Gets the right green LED.

Note that the four LEDs on the EV3 are laid out in two pairs of green and red. If both in a pair are turned on, you can vary the colours in a small spectrum between red and green.

Returns (peripheral): The right green LED

### ev3_ledRightRed
{: #ev3_ledRightRed}

`ev3_ledRightRed()`

Gets the right red LED.

Note that the four LEDs on the EV3 are laid out in two pairs of green and red. If both in a pair are turned on, you can vary the colours in a small spectrum between red and green.

Returns (peripheral): The right red LED

### ev3_ledGetBrightness
{: #ev3_ledGetBrightness}

`ev3_ledGetBrightness(led)`

Gets the brightness of the given LED.

The brightness is a number ranging from 0 (off) to 255 (maximum).

Parameters:

- `led` (peripheral): The LED

Returns (number): The brightness of the given LED

### ev3_ledSetBrightness
{: #ev3_ledSetBrightness}

`ev3_ledSetBrightness(led, brightness)`

Sets the brightness of the given LED.

The brightness is a number ranging from 0 (off) to 255 (maximum).

Parameters:

- `led` (peripheral): The LED
- `brightness` (number): The desired brightness

## Sound

### ev3_speak
{: #ev3_speak}

`ev3_speak(words)`

Makes the robot speak the given words through its speaker. Returns after the words are spoken.

Parameters:

- `words` (string): The words to speak.

### ev3_playSequence
{: #ev3_playSequence}

`ev3_playSequence(beeps)`

Causes the robot to emit a sequence of beeps. Returns after the beeps are emitted.

The beep sequence is an array of `[frequency, length (ms), delay (ms), ...]`. For example, `[1000, 500, 500, 250, 500, 0]` will cause the robot to emit a 1000 Hz beep for 500 ms, wait 500 ms, then emit a 250 Hz beep for 500 ms.

Parameters:

- `beeps` (Array): The beep sequence.

## Buttons, timing and connections

### ev3_connected
{: #ev3_connected}

`ev3_connected(obj)`

Checks if the peripheral is connected.

Parameters:

- `obj` (peripheral): The peripheral to check.

Returns (boolean): true if the peripheral is connected, false otherwise

### ev3_pause
{: #ev3_pause}

`ev3_pause(time)`

Pauses for a period of time.

Parameters:

- `time` (number): The time to wait, in milliseconds.

### ev3_hello
{: #ev3_hello}

`ev3_hello()`

Returns a hello world message.

Returns (string): A hello world message.

### ev3_waitForButtonPress
{: #ev3_waitForButtonPress}

`ev3_waitForButtonPress()`

Waits for one of the buttons on the EV3's control face to be pressed, then returns a value corresponding to the button that was pressed:

- 0 enter (the middle button)
- 1 back (the top left button)
- 2 left
- 3 right
- 4 up
- 5 down

Returns (number): A number corresponding to the button that was pressed
