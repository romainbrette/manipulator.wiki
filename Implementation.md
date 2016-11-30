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