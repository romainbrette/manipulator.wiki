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
Angles of the MPs are given by the user. Coordinates in a Cartesian system are calculated, but there will still be an offset between the different devices. In addition this will not be very accurate. We must also trust that the MPs very accurately aligned (eg Y axes are the same for all MPs and the stage). In summary, the simple approach is not great.

2. Manual calibration.
This procedure assumes that the MPs are mounted on the XY stage.
The XY stage and microscope are moved to a reference position.
Then the user brings the MP (with a pipette) in the center of the field and in focus.
The center is indicated by a cross on the screen.
We record the XYZ coordinates of the MP.
Then the stage is moved by a fixed amount (say 50 um) along the X axis. The user moves the MP back in
focus and in the center.
We repeat the procedure with a movement along the Y axis, and then the microscope along the Z axis.
Finally we have 4 measurements, from which can transform the MP coordinates into the reference system
of the stage. If the MPs are not mounted on the XY stage, then the same procedure can be done with
a reference point (e.g. cross) on a coverslip put on the stage.

3. Automatic calibration.

## Coordinated movements

# Technical notes

Image processing can be done with [OpenCV](http://opencv.org/).
[Kivy](https://kivy.org/) allows writing multitouch GUIs in Python.
