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
a reference point (e.g. cross) on a coverslip put on the stage. When the pipette is changed, and in
case it has different length, recalibration can be done with just the first step.

3. Automatic calibration.
The same as manual calibration, but the MP is moved automatically with an image processing algorithm
that locates the pipette tip and puts it in focus. This could use for example a corner detector and an autofocus algorithm.
This is more difficult when the pipette is not in focus, but we could take an intermediate approach,
such as doing the first placement manually, then letting the automatic procedure take place.

## Coordinated movements and virtual axes

### Virtual axes

Typically, one wants to move the MP in a focal plane, but the X axis of the MP is not aligned with the focal plane.
Thus we want to allow movements along "virtual axes" that are within a focal plane. Or more simply, we want to constrain
movements within a focal plane. One way would be to have computer controls (keys) that puts the MPs in movement along
particular directions. But in fact it is simpler to let the user use the physical interface (knobs) and correct the movements so as stay in a fixed focal plane.

### Coordinated movements

These are movements that involved more than 1 MP. For example:

* Moving 1 or 2 MPs together with the microscope focus (Z).
* Moving the MPs (mounted on stage) in the opposite direction of stage movement, so as to keep them still relative to the microscope.

## Moving MPs to a pointed position

Once MPs are properly calibrated with respect to the stage, it is trivial to allow the user to click or touch a position of the screen, then move the MP to that position. The only issue is the Z dimension, which is not specified. It could be left unchanged.

## Control with gamepad

We could use a gamepad to control the manipulators, for example the [Xbox One controller](https://www.microsoft.com/accessories/fr-fr/products/gaming/xbox-360-controller-for-windows/52a-00002).
It features two joysticks plus a pad and several buttons.
In addition there is force feedback (vibration), which we could imagine to couple with either image processing tools
(eg vibrate when the pipette is in focus) or with manipulator measures (eg vibrate when the tip is at the same Z as the focal plane).

## Tracking

With moving cells (eg Paramecium), the XY stage (and possibly the MPs on it) are moved so as to keep the cell in focus and in the center.

## Wide-field view

We automatically scan the entire coverslip then build a large image by glueing the different views together.
One can then zoom in and out in that image, move the stage and/or MPs to a particular point, etc.

## Image processing aids

One could use various image processing tools to:
* increase contrast
* get 3D from stereoscopy
* get 3D from defocus
* make superresolution images from slightly shifted images
* locate cells or processes (eg axons) with segmentation ("virtual staining")

# Technical notes

Image processing can be done with [OpenCV](http://opencv.org/).
[Kivy](https://kivy.org/) allows writing multitouch GUIs in Python.
