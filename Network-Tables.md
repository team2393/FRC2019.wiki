Network Tables
==============

We're dealing with a distributed system:

 * RoboRIO: Runs the robot code
 * Laptop: Dashboard or similar display
 * Raspberry Pi: Optionally, another computer that processes video

How can we display information from the RoboRIO on the laptop?

How can we send some information, for example a desired lift position, from the laptop to the RoboRIO?

How can the Pi send information to the RoboRIO or the laptop, for example suggestions where to go?

A `NetworkTable` is a table on the network where you can put named items, for example a
"DesiredPosition" with value 10.0.
Anybody using the network table can see all items,
and when somebody updates a part of the table, for example adds a new item or
changes its value, that change is sent to everybody.

Technically, a "server", by default the RoboRIO, holds the actual network table,
and sends a copy to all "clients".
When the robot code changes the table, the RoboRIO sends an updated table to all clients.
When one client changes the table, it sends the changes to the server, which then sends that
to all the other clients.


Smart Dashboard
===============

Outline Viewer
==============


Accessing the Network Tables
============================


Reading and Writing
===================
