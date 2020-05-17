# Welcome to the AC-Controller wiki!
Hello!  OK, let's start with the PDF.  The default is to use a hall effect throttle.  You can use either needle nose pliers and a little dab of solder, or a proper crimping tool like this (there may be a cheap chinese equivalent, but I'm not sure):
https://www.amazon.com/Engineer-PA-09-Micro-Connector-Crimpers/dp/B002AVVO7K

For the power section, I would suggest plugging in your board to 3 IGBT half bridges, and then placing the IGBTs/board on an aluminum plate and then mark the 12 IGBT holes.  Then you can drill the 12 holes with a hand drill and once they are fixed, all you need to do is add a B+ and B- copper sheet that bolts to the 3 B+ and B- points on the IGBTs (see the PDF).  I recommend making the copper sheets so the cross section is like this:  ][.  Then put an isolation between the 2 sheets.  Something like Kapton tape, or nomex paper.  So it would be like this:  ]|[.  ] would be B+, [ would be B-, and | would be the nomex paper or Kapton tape.  The idea is to bolt on the capacitor(s) upside down to B+ and B- sheets, and also bolt the sheets to all 3 IGBT half bridges.

I would suggest these capacitors in terms of easiness to work with:
http://www.mouser.com/ProductDetail/Kemet/C4DEFPQ6380A8TK/?qs=%2fha2pyFaduirlwqMzJdHObEtto18oyxlysT8gAtZWUnxAPJA0UHMcQ%3d%3d

3 will fit, but It all depends on what power requirement you have.  Alternatively, I would get this:
http://www.sbelectronics.com/product/700d348-power-ring/
It's more mechanically awkward, but is capable of higher power.

next, decide what current sensors you are going to use.  What is the maximum current your motor will see?  I recommend Lem Hass 50-s, 100-s, 200-s, 300-s, 400-s current sensors.  Depending on the sort of current sensor and where you mount them, will determine how you will build your current sensor cables.  I suggest 3 of them for extra safety.

The board needs +24v for power.  To get that I would suggest this:
http://www.mouser.com/ProductDetail/Mean-Well/SD-15A-24/?qs=sGAEpiMZZMvGsmoEFRKS8N2RkxUSJnDinUf%252b7ghl12k%3d

Then you can use the car's +12v auxiliary battery for powering the DC-DC, which in turn powers the board.

 I'm putting together a video assembly, but it's not done.  One possible assembly process is here (specifically designed around the 16 tab ring capacitor):
http://www.instructables.com/id/200kW-AC-Motor-Controller-for-Electric-Car/


-Paul


# Programming the Board
programming the AC control/driver board:

1.  Using an AVR programmer, such as an AVRISP MKii, plug it into the 2x3 pin connector (with a 0.1" x 0.1" pitch) on the board.  The red stripe on the ribbon wire goes with the dot on the board. Using Atmel Studio (I use Atmel Studio 7), go to Tools -> Device Programming.  Under "Device", select ATTiny25. Under the "Memories" tab, select the ATTiny .hex code under the "flash" label.  Then program the chip (click "program").  Don't do anything with the "EEProm" area.

2. For the dsp30f4011 chip, plug in a pickit 3 into the 6 x 1 connector, with the dot on the board corresponding to the triangle on the pickit 3.  I use MPLAB IDE 8.83.  
If you also use that, click on File -> Import.  Then select the AC controller software .hex file.  Then go to Programmer -> Select Programmer -> Pickit 3.

3. Then, turn on the 24v power to the board, and then go to Programmer -> Program.

# Testing The Board
Testing your newly soldered board:

Connect the 3 current sensors.

Jumper together J2/J3/J14, J7/J8/J15, and J11/J12/J4 (this disables the desaturation detection circuit, to allow the PWM to get through for testing)

Connect an AVRISP MKii (or some other avr programmer) to J41.  

Attach +24v to J38, and the 24v ground to J39.  
Program the ATTiny25 with DC-DC-Converter.hex.  You will need Atmel Studio, which is free, and something like an AVR isp mkii, or some other AVR programmer.
With power still attached, measure the voltage between each pair of back metal tabs of Q3/Q4, Q5/Q6, Q7/Q8, Q9/Q10, Q11/Q12, Q13/Q14.
You should get around 24v (+/-) for each measurement.  If you don't, check your soldering!
Disconnect 24v power.  Remove the AVRISP MKii.
 

Attach PICKit3.  
**Optional Extra step if you have MPLab installed, and can compile the AC controller software**
uncomment the line "#define DEBUG_MODE" in ACController.h.
Compile and program (in release mode) the dsPIC30F4011.  Measure the voltage from 0v to each of "GATE" across the top of the board. You should get around 3v each time.
Now, comment out the line "define DEBUG_MODE", so it looks like this:
// #define DEBUG_MODE
rather than
#define DEBUG_MODE
And then recompile the code and program the chip.  You are done!
**End of optional extra step**

Program the dsPIC30F4011 with the provided .hex file.  It will be called something like ACController.hex. Put the negative
probe of the volt meter on any of the test points across the top labeled 0v.  They are all connected right now because of the jumper wires you added.
With the positive lead of the volt meter, measure all the test points labeled "GATE". It should alternate -8v & 15v as you go left to right, measuring
"GATE" of all 6 isolated supplies.

# Connecting the resolver board

Notice the writing for the pinouts for the resolver board.  The 7 pin connector goes:

See the attached ResolverToEncoder17Pinout.pdf.

The following goes to the resolver:
GND (this is optional, but would be connected to the shield of a 7 pin shielded cable).
!EX 
EX 
SIN+ 
SIN-
COS-
COS+

The following goes to the control/driver board:
+24v
+5v
GND
QEA
QEB
I (this is short of index)

On the control/driver board, see the pinout attached.  The view of the ACControlDriver26Pinout.pdf is of the top of the board, which is the surface mount components.  See the 6 connections on that board called:
Encoder +24v
Encoder +5v
Encoder GND
Encoder QEA
Encoder QEB
Encoder INDEX

Those pins go to the resolver to encoder board's 6 pin connector.

# Throttle Configuration
throttle configuration:

throttle fault < max regen < min regen < min positive torque < max positive torque

So, a possible configuration for a standard hall effect throttle would be:

throttle fault = 5
max regen = 50
min regen = 200
min positive torque = 250
max positive torque = 900

So, "zero torque command" is in 200-250.  Then, when you release the throttle completely, it might show 50 on the microcontroller, so you would get max regen until you come to a stop.
Full throttle would be around 900 (1023 would mean 5.0 volts for the analog signal).