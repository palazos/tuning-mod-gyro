# Gyroscope Controls

Moves the stick axes and the mouse with the phone's tilt. Each axis picks its own tilt, so the left stick, the right stick and the mouse can be used together.

Install it from Tuning Modules. Open Input Controls, pick a profile, and the Gyroscope card shows up.

![Gyroscope on the RTS profile, Rate mode](docs/input-controls.png)

- Hold keeps the stick deflected, and keeps moving the mouse, until you level the phone.
- Rate only has a value while the phone is rotating. Still, even if it stays tilted, that axis goes back to zero and the mouse stops.
- Left, Right and Mouse each have an X and a Y: Roll, Pitch, Yaw or None, and Invert when you want it the other way.
- Deadzone and the angle to full deflection are shared. Deadzone applies to the gyro. A physical stick keeps its own.
- Recalibrate makes the current orientation the center. It confirms with Recalibrated. In a game the button is under the profile, in the Input panel, while that profile has the gyro on.

A new profile starts with Pitch on the left stick and Roll on the right stick. Imported and exported profiles do not include these settings.
