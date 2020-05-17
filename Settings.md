This pages lists the common parameters you will need to change for a motor.

# current-sensor-amps-per-volt

The way you use this is, if your current sensor has a feedback of 2.5 volts + 1 volt at x amps, then you would type:
current-sensor-amps-per-volt x
So, in the case of the LEM Hass 300-s, the datasheet says that at 0 amps, the current sensor feedback is 2.5v, and at 300 amps, the voltage is about 2.5v + 0.625v.  So, the current sensor amps per volt is 300/0.625 amps = 480 amps.  So, if you are using a LEM Hass 300-s, you would type:
current-sensor-amps-per-volt 480

# run-pi-test2
This is the first test that must be done for the motor.  It works on all motor types.  Start with a battery pack voltage < 100vDC, but at least about 50vDC.  If you have no idea about the motors characteristics, type 
run-pi-test2

It will display a bunch of numbers that are from 0 to around 500.  The goal is for the numbers to fall to zero quickly.  So, the data might look like this (it always starts at zero.  Ignore that one!):
0,500,498,425,402,356,322,300,288,233,188,130,89,63,22,-30,15,-25,44,-12,34,-55,27,
That would be a good result.  It quickly converged, in less than like 30 iterations to around zero.  Its OK that it bounces back and forth once it hits zero. 

# kp/ki
To change the proportional gain of the PI control loop for the torque control, type:## 
## kp xxxxx
To change the integral gain of the PI control loop for torque control, type:
## Ki xxxxx
where xxxxx is a number from 1 up to 20000.  Heres an example of the usage:

kp 6200

ki 100

For best results, kp should be about 50 or 100 times bigger than ki.  Once you have changed kp and ki to a new value, if you want, you can run run-pi-test2 to see if the results are good.
current-angle-offset for motor type 2 (permanent magnet with encoder, with one index pulse per mechanical revolution), and motor type 3 (1 index pulse per electrical revolution, which is common when using a resolver.  I use this setting for the Nissan Leaf motor and the Remy).  The angle offset is the difference between the magnetic north of the motor and the index pulse of the position sensor.  You can change it to be in the range of 0 to 511, where the circle is divided up into 512 "degrees".

This is one of the configurations for the motor that has to be done once is to find the ideal angle offset.  Before doing this procedure, you should find good Kp and Ki values.  

To do this, follow this procedure:

angle-offset 0

attempt to turn the motor with throttle

angle-offset 20

attempt to turn motor with throttle

Keep going until the motor changes directions.  Then, reduce the angle offset until the motor no longer turns.  The motor may not turn for a range of angle offsets.  For example, like this:

angle-offset 138 makes the motor turn clockwise
angle-offset 139 makes the motor not turn at all
angle-offset 140 makes the motor not turn at all

angle-offset 163 makes the motor not turn at all
angle-offset 164 makes the motor turn COUNTER-clockwise.  

The ideal angle offset for the motor NOT MOVING in this case would be (139 + 163)/2 = 151.  What you have found is the absolute WORST angle offset for the motor.  Now, to find the ideal angle offset, either add or subtract 128 (the scale is 512 virtual degrees in a circle, so 128 virtual degrees is the same as 90 real degrees).   

So, you would type:

angle-offset 279

Or

angle-offset 23

#Throttle
max-regen-position

min-regen-position


min-throttle-position

max-throttle-position

The throttle feedback to the controller will be a signal in 0 to 5v.  The controller interprets that as a number from 0 to 1023.  The throttle is similar to how they do it on a Tesla and the Nissan Leaf.  For some range for the first few % of throttle, it is variable regenerative braking.  Somewhere in the middle is zero torque command, and the last bit of throttle is variable positive torque command.  So, it might be something like this:

max-regen-position 59

min-regen-position 150

min-throttle-position 220

max-throttle-position 942

100% throttle would be around 942 for the raw feedback, and 0% throttle would have a raw feedback of around 59.  Zero torque command would be any raw value in 150 up to 220 in this case.

## max-motor-amps

## max-motor-amps-regen
This basically sets the maximum torque producing current (Iq) for a permanent magnet motor, and it sets the maximum Id and Iq for an induction motor.  This is not battery current, but just current in the motor.  You would use it like this:

max-motor-amps 300

## max-motor-amps-regen
max-motor-amps-regen 75

With those settings, you would see 300 amps for Iq in the motor when the throttle is at max-throttle-position.  And at zero throttle, you would see -75amps for Iq.  So, if you want your car to have very strong regen braking at zero throttle, set the max-motor-amps-regen to something very high.  If you want to be thrown back in your seat at takeoff, set max-motor-amps to something very high.

## max-battery-amps

## max-battery-amps-regen

This sets the maximum current allowed to go into/out of the BATTERIES.  You would use it like this:
max-battery-amps 200
max-battery-amps-regen 50

## pole-pairs

This is the number of pole pairs of the motor.  One way to find out the number of pole pairs for a permanent magnet motor is to turn the motor shaft at 1 revolution per second, and then measure the Hz on 2 of the phases with a volt meter.  It is used for finding the mechanical RPM.  Usage:
pole-pairs 4

## max-rpm

This sets the maximum RPM of the motor shaft.  It will hit this, and then bounce against it like in a traditional car (rev rev rev rev).  Usage:
max-rpm 4500
That would set the max RPM to 4500 RPM.

## config

This just shows how the controller is currently configured.  Pole pairs, throttle settings, etc Usage:
config

## precharge-time
This set the time for the precharge delay, in tenths of a second.  Example usage:
precharge-time 59 That would set the delay to 5.9 seconds from the time of closing the precharge relay to closing the main contactor.

## data-stream-period

This starts the datastream.  You tell it the delay, in milliseconds.  Example of usage:
data-stream-period 100
That will start streaming the data that has been enabled for streaming, and will stream it at 100ms. To stop the datastream, type off.


## Streaming data
This is one example of enabling something for streaming.  This adds the raw throttle to the datastream.  Usage:

stream-raw-throttle 1

If you want to remove raw throttle from the datastream, type:

stream-raw-throttle 0

There are lots of things that can be added to the stream.  To see a list, type ?.

