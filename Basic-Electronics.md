# Basic Electronics

This is a very basic overview of the essentials that you should know when dealing with the robot electrics.

## Voltage, Current, Resistance

Voltage is comparable to water pressure. It's what pushes the electrons through the wires.
The most common voltages that we deal with are 12V from the main battery.
All the motors, the RoboRio, solenoids, etc. are connected to 12V.
The other voltage is 5V. The digital outputs of an Arduino, the PMW signals from the RoboRio,
many of the "control" signals are 5V.

Current is comparable to water flow. Measured in Ampere, it tells us how many electrons per second flow through a wire per second.
Common values are around 10 Ampere for the main robot motors, 1 Amp for a smaller lift motor, 0.020 A = 20mA for an LED, 5mA for some control signal.

Resistance is comparable to a restriction in a water pipe. Measured in Ohm, it determines how many Ampere will flow for a given Voltage.
Ohm's law tells us how to compute the relationships:
```
Voltage = Current * Resistance  
Current = Voltage / Resistance 
Resistance = Voltage / Current
```

## LEDs

LEDs are (usually small) lights which need about 20mA.
They are very efficient, and as a result they have almost no resistance.
So if you simply connected an LED to 5Volts, the result would be a current of
```
5V/(almost 0 Ohm) = very high
```
Such a high current would cause the LED to briefly light up very brightly, and then it pops and is dead.

So we usually add a resistor. The exact value is not too critical, it should be about
```
5V/0.020A = 250Ohm
```

[[images/LED.png]]


For the Arduino, there is an exception.
The digital outputs of the Arduino provide 5 Volts when the program commands them "on" or "HIGH".
But the Arduino already contains internal resistors to limit the current that the Arduino outputs can drive.
So it's OK to directly connect an LED to a digital output of an Arduino, no additional resistor required. 


## LED Strings

As mentioned, it's OK to directly connect an LED to an Arduino output.
In fact a single LED is about the only thing you can directly power with an Arduino output.
If you tried to connect a whole LED string, the Arduino would not have enough power to provide the required current.
The LED string would remain dark.

To control an LED string (or another device that needs more power) from an Arduino, we need to
add some simple electronics.
The LED string is connected to 12 Volts. If we connected the ground side of the LED string directly to ground,
it would light up. Instead, we insert a Transistor as shown in the diagram below.
The current for the LED string goes from the 12 V power source through the LEDs in the LED string, then into the 'Collector' C of the transistor, comes out of the 'Emitter' E of the transistor and into ground.
The 'Base' B of the transistor now allows us to turn the current through the transistor on or off.
If the base is at 0 V (i.e. Arduino digital output off), no current flows through the transistor.
If the base is at 5 V (i.e. Arduino digital output on), a current flows through the transistor.
In fact the transistor is a "current control" device. It takes the current flowing into the base,
amplifies that by a factor of about 100, and then allows that current to flow through collector and emitter.
Like an LED, a transistor is very effective, almost no resistance.
If we directly connected the base to 5 V, a very high current would flow into the base, the transistor would pop, smoke, and we would be very sad. So similar to an LED, a transistor needs a resistor at the base.
For the LED strip example, exact values don't matter. Something like R=1000 Ohm = 1kOhm would work.

[[images/LEDStrip.png]]