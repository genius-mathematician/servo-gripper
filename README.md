# Servo gripper

A parallel-jaw gripper driven by one MG996R servo, designed in FreeCAD by Allan Kiplagat. A pinion on the servo moves two racks in opposite directions, so both jaws open and close together.

| Assembled | Cover and jaws removed |
|---|---|
| ![Gripper](gripper.png) | ![Rack and pinion](gripper_open.png) |

**Status:** CAD model with drawings, not released for manufacture.

## Main specifications

| Item | Value |
|---|---|
| Jaw opening | 4 to 54 mm |
| Gears | module 1, 20° pressure angle, 30-tooth pinion, two 14-tooth racks |
| Backlash allowance | 0.1 mm |
| Servo rotation for full stroke | 95.5° |
| Grip force | about 33 N per jaw at servo stall (calculated, friction ignored) |
| Base size | 96 x 60 mm |

The grip force assumes a stall torque of 0.98 N m (10 kg cm at 6 V).

## Using the model

Open `Servo_Gripper.FCStd` in FreeCAD 26.3. If the 3D view is empty, select the parts inside **Gripper Assembly** in the model tree and press the space bar to show them.

- All dimensions are in the **Parameters** object. Change `opening` to move the jaws.
- Servos vary, so measure yours and update the values in the servo group before making parts.
- The file includes three drawing sheets: the assembly with a parts list, the base, and the rack, jaw and pinion.

## Parts

| Part | Quantity | Material |
|---|---|---|
| Base, cover | 1 each | 6061 aluminium or printed PETG |
| Pinion | 1 | POM or printed PETG |
| Rack | 2 | POM or printed PETG |
| Jaw | 2 | Printed PETG |
| MG996R servo | 1 | Bought |
| Rubber pad, 30 x 23 x 2 mm | 2 | |

Screws are listed on the assembly drawing.

## Checks and limits

In the CAD model, no parts overlap at seven openings from 4 to 54 mm. Strength, wear and real grip force have not been tested.
