# Gyroscope Controls

Moves the stick axes and the mouse with the phone's tilt. Each axis picks its own tilt, so the left stick, the right stick and the mouse can be used together.

Install it from Tuning Modules. Open Input Controls, pick a profile, and the Gyroscope card shows up.

![Gyroscope on the RTS profile, Rate mode](docs/input-controls.png)

- Hold keeps the stick deflected, and keeps moving the mouse, until you level the phone.
- Rate only has a value while the phone is rotating. Still, even if it stays tilted, that axis goes back to zero and the mouse stops.
- Left, Right and Mouse each have an X and a Y: Roll, Pitch, Yaw or None, and Invert when you want it the other way.
- Lowering the right side moves a stick to the right.
- Deadzone applies to the gyro. A physical stick keeps its own. Curve, on Hold sticks, softens a small tilt and still reaches full lock. Rate and the mouse stay linear.
- Calibrate Sticks saves your playing position as the center, then the tilt where each stick direction is full. The mouse keeps Sensitivity.
- Recalibrate, under the profile in the in-game Input panel, makes the current orientation the center. It does not change the angles from Calibrate Sticks, and it confirms with Recalibrated. If the profile moves the mouse, the pointer goes to the center of the screen.

A new profile starts with Pitch on the left stick and Roll on the right stick. Imported and exported profiles do not include these settings.
