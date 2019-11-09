Raspberry Pi
============

The Raspberry Pi is just a little larger than an Arduino, and also comparably affordable,
but runs a fully functional operating system (Linux), can connect to HDMI displays, keyboard, mouse,
WiFi.
Similar to the Arduino and RoboRIO it also offers some I/O pins for connecting LEDs etc.

It can be used for all sorts of hobby projects, for example
[DIY Bluetooth Speakers](https://www.balena.io/blog/turn-your-old-speakers-or-hi-fi-into-bluetooth-receivers-using-only-a-raspberry-pi)

FRC WPIlib supports [Using a Raspberry PI as a video coprocessor](https://wpilib.screenstepslive.com/s/currentCS/m/85074).


Standalone Setup
----------------

When directly connecting the Pi to a laptop via ethernet,
you may not be able to reach the Pi via http://frcvision.local
because there is no name server (DNS).

Connect the Pi to HDMI and keyboard.
Log in (pi, raspberry) and invoke `/sbin/ifconfig` to see what IP address the Pi is using.
Then, on the laptop, connect to that address via a web browser, e.g. http://169.254.68.53/

You can also reach its console via `ssh pi@169.254.68.53` from the git-bash.
On the console, run `usb-devices` to check for connected cameras. One camera might show up as two video interfaces, or even 2 video plus 2 audio interfaces.

Key steps on the FRCVision web page of the Pi:

 * Select "Writable" mode on top
 * Vision Settings:
   * Turn "Client" off when there's no RoboRIO
   * If no camera is listed, "Add Connected Camera" and select the first one, e.g. `/dev/video0`, in case a camera is listed with more than one `/dev/video` entries.
   * Press "Save".
   * Wait about 4 seconds, then "Open Stream". If the stream page fails to open, try again a little later. Camera setup after each "Save" needs some time.
   * The camera stream page should show controls, but might not show an image, yet. Note one of the supported video modes, like "YUYV 320 x 240 at 30 fps", and enter that in the camera config, save, wait a little, then "Open Stream".
   * On the stream page, adjust brightness etc., then use `Copy Source Config From Camera" and "Save" to persist these settings.
 * Select "Readable" mode before shutdown
 
Preferably, shut down via ssh console `sudo shutdown now`.
