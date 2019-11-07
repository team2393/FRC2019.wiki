Raspberry Pi
============

The Raspberry Pi is just a little larger than an Arduino, and also comparably cheap,
but runs a Linux operating system, can connect to HDMI displays, keyboard, mouse,
WiFi. Similar to the Arduino and RoboRIO it also offers some I/O pins for connecting
LEDs etc.

FRC WPIlib supports using the Pi as a video coprocessor, see
https://wpilib.screenstepslive.com/s/currentCS/m/85074 for loading the FRCVision
software onto the Pi.


Standalone Setup
----------------

When directly connecting the Pi to a laptop via ethernet,
you may not be able to reach the Pi via http://frcvision.local
because there is no name server (DNS).

Connect the Pi to HDMI and keyboard.
Log in (pi, raspberry) and type `/sbin/ifconfig` to see what IP address the Pi is using.
Then, on the laptop, connect to that address via a web browser, e.g. http://169.254.68.53/
