## Calibration

The drawing machine will produce better results if it is calibrated. The calibration compensates for linkages not mounted to the servos at the proper angle and for the PWM/degree inaccuracies that servos have. You will send the machine to locations where the arms should be at known angles. Compensation values will be entered into the machine settings if the angles are not right. The values are hacked into existing but unused (for badge) settings in the Grbl firmware when it is in badge mode.

### Servo A

This is the servo closest to the drawing area. Using a serial terminal send the following command. **G0 X40.48 Y47.45 Z0**. The arm attached to servo A should be pointing directly to the right (0 degrees). If it is not, send a command $100=xxx, where xxx is a compensation percentage. $100=101 would 101%, or a 1% positive (up) compensation. $100=99 would be a negative 1% (down) compensation. It should be between 85 to 115. Any more and it is better to remount the arm.

Send **G0 X-28.7 Y56.9 Z0**. The arm should point down. If not, send $130=xxx, where xxx is a compensation percentage. If the angle it moved is less than 90 degrees enter a number greater than 100, like $130=102. A number less than 100 would reduce the angle it moved. The goal is to get it to point directly down.

## Servo B

Send **G0 X4.8 Y 58.6 Z0** The arm should point directly to the right (0 degress). If not adjust with $101=xxx, where xxx is a percentage. Once that is good send **G0 X53.8 Y 48.6 Z0**. The servo should point up. If not send $131=xxx, where xxx is a percentage.