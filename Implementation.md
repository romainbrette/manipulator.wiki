# Coordinate systems

* The reference coordinate system should be the microscope and XY stage (note: this could depend on the objective).
* Each manipulator has an XYZ coordinate system.
* The relation between pipette tip and reference system is determined by a normalized vector and tip position along the X axis.
* If calibration is manual, it is not necessary to know the camera coordinate system.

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

1-2 as in manual calibration procedure.
3. Take a photo.
3-9 as in manual calibration procedure.

 User: move the pipette tip in
Same as manual calibration procedure, except.