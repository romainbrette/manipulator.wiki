# Coordinate systems

* The reference coordinate system should be the microscope and XY stage (note: this could depend on the objective).
* Each manipulator has an XYZ coordinate system.
* Manipulator configuration is defined as an affine line (point + normalized vector).
* Pipette tip position depends on pipette length, defines a position along the X axis.
* It is not necessary to know the camera coordinate system.

# Manual calibration procedure

This works only for manipulators fixed on the XY stage.

1. Move the XY stage and microscope at a reference position (the zero; centered far above the coverslip).
2. User: move the pipette tip in focus, in the center of the field. Save XYZ position.
3. Move the pipette by 1 mm along X axis.
4. User: move the XY stage and focus to put the pipette tip back in focus and centered. Save XYZ position (stage/microscope).
5. Move the pipette by 1 mm along Y axis.
6. User: move pipette in focus. Save XYZ position.
7. Move the pipette by 1 mm along Z axis.
8. User: move pipette in focus. Save XYZ position.
9. Calculate affine coordinate transform.

When pipette is changed, repeat (1-2).

# Automatic calibration procedure

Automatic calibration is only used to calibrate the tip position after each pipette change. First there is one user intervention to take a photo with the pipette tip at the right position:

1. Move the XY stage and microscope at the reference position.
2. User (only once): move the pipette tip in focus, in the center of the field. Save XYZ position. Take a photo.

Then when the pipette is changed:

1. Move the XY stage and microscope at the reference position.
2. Move the pipette tip, using previously saved XYZ position. This will normally require fine tuning along X axis.
3. Move pipette along X axis and calculate template matching of camera image with the saved photo; move along the direction that increases the match, stop at maximum.

Step (3) could optionally be extended to movements along the 3 dimensions to allow for asymetrical changes in tip geometry.

# Safe movements

After a pipette change, assuming the pipette is far from the coverslip:

1. Calibrate pipette position. Microscope and manipulators are far above the preparation.
2. Move pipette to safe position: minimum position on X axis of manipulator.
3. User: move microscope and stage to desired position (possibly previous one); pipette will be moved to that position.
4. Move pipette along Z and Y axes to the intersection between the line going through the desired position and oriented as the X-axis of the manipulator, and the the plane X = 0.
5. Move pipette along X axis to desired position. Optionally: stop 10 um before.
6. (After experiment and break) Execute 5 and 4 in reverse.

# User controls

The goal is to minimize the number of user controls.
The typical user sequence is:

* Calibrate pipettes: free manipulator movements (hardware) then click "OK" when tip is centered. Manipulator number could be automatically detected from position changes.
* Possibly going down to previous position ("OK"?).
* Possibly free microscope movement (hardware).
* Select pipette (numbers or up/down).
* Move pipette to centered region (click "OK"?).
* Do the experimental protocol.
* Select and remove pipette (click "Remove/Cancel").
* Change pipette, recalibrate ("ok").
* Move microscope and pipette down ("ok", "ok")

Thus we need:
* OK/Next
* Cancel/Previous
* Pipette selection (1,2)

Alternatively (better?):
* OK
* Select and move (1 button per manipulator)
* Select and remove (1 button per manipulator)

With a keyboard:
* OK = Enter or space
* Select and move: A, Q, W (use colored stickers)
* Select and remove: Z, S, X

or A, Q for moving/removing manipulator 1; P, M for moving/removing manipulator 2.

Later we can add a "clean" button.