# Overview

It is assumed that motorized micromanipulators are connected to the PC. The code is primarily developed for the Luigs & Neumann SM-10 controller, which is connected through USB with serial communication protocol. A typical use case is two XYZ micromanipulators placed on an XY stage, with the Z axis of the microscope (focal plane) also motorized. In addition, a camera can be connected. Finally, one may also have a tactile screen.

An important point is that XYZ coordinates are relative to each device, and in fact to each device axis. For example, the X axis of micromanipulators is oblique.

# Features

## Basic features

The most basic features are:
* Displaying XYZ coordinates on screen.
* Saving coordinates in memory and on file.
* Moving the manipulators to saved coordinates.

## Coordinate transforms

Device coordinates can be mapped to a common coordinate system, typically the stage and microscope system.

1. Simple approach.
Angles of the MPs are given by the user. Coordinates in a Cartesian system are calculated, but there will still be an offset between the different devices. In addition this will not be very accurate. We must also trust that the MPs very accurately aligned (eg Y axes are the same for all MPs and the stage).

2. Manual calibration.
The

3. Automatic calibration.

## Coordinated movements

# Technical notes

Image processing can be done with [OpenCV](http://opencv.org/).
[Kivy](https://kivy.org/) allows writing multitouch GUIs in Python.
