# Drawbot Badge Assembly Instructions

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/DrawBot_01.jpg" width="250">

## Overview

You will be assembling one of the world's smallest drawing machines, so all the parts will be tight and have limited access for fingers. It is very important to follow the instructions. Out of sequence assembly is not possible in most steps and you will have to disassemble and restart. Most screws thread into 3D printed parts, so be careful not to over tighten and strip them. You only need to get them snug. The friction of the plastic will keep them from loosening.

Included in the kit is a card listing some access information and passwords unique to your badge. Try not to lose this, but I have a master list in case you do.

## Powering Badge (Important)

The DrawBot badge can be powered via USB, 9-24VDC (12V recommended) barrel connector or the 3 pin battery connector. The USB can always be connected, but only use one of the battery or barrel connector at a time. 

The battery connection and USB only supply low voltage power, so only the 3.3v and 5V stuff will work. The DrawBot is fine with that. If you want to use the stepper drivers, power FET or laser connectors, you must use a wall wart connector of 9-24VDC

The power draw maxes out a little about 200mA while drawing. The idle current is also pretty high with the ESP32 radios on. It is not best to leave it powered when not in use. The startup current cause some problems with  

The ESP32 gets slightly warm in use, so I added a few vents to prevent the enclosure from blocking all cooling.

## Build Instructions

**Label the Servos:** After everything is assembled, you will not be able to tell what connectors belong to what servos, so they need to be labeled.  Label the bottom of the servos and one side of the connectors with A, B and C using a silver Sharpie pen.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181010_094929.jpg" width="600">

**Prepare Servo Mounting Holes:** This step will use screws to cut threads into the mounting holes, which will make mounting the servos a lot easier.  Partially install (6) M2 x 8mm self tapping socket head screws into the servo mount locations of the servo box. Only need to screw them in about half way. There are (2) little slots in the side of the servo box for the tool to install the (2) horizontal screws. Now remove all the screws.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181010_160856.jpg" width="600">

**Route Servo A and B Cables:** Route the wires for Servos A & B through the servo box. They go under the horizontal bar in the center of the box, then out the slot in the side of the box. Do not install the servos yet.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181010_161232.jpg" width="600">
 
**Install Z Cam on Servo C:** The servo must be rotated to a specific location and the Z cam must be installed in a specific orientation on the servo. You will use the controller PCB to rotate the servo. Connect the servo C cable to the servo C location on the PCB. Be sure to get the color order right. See the image below. Power on the PCB and the servo should rotate to the correct location. While still powered, attach the cam and mounting screw so it points towards the other end of the servo. Don’t worry if you can’t get it exactly straight. When you tighten the screw hold the other end of the arm to prevent it from rotating and stressing the servo trying to hold the position. After you are done, disconnect from the controller.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181020_133905.jpg" width="600">
<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181010_162116.jpg" width="600">

**Install Servo C:** Route the cable out through the side of the box. While pulling the slack out of the cable, install the servo into the box. Be sure to note the orientation in the picture. The cam is towards the upper edge in the orientation shown. Install (2) M2 x 8mm screws. Be careful not to overtighten the screws or you could crack the box.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181010_162806.jpg" width="600">

**Install Servo A:** This is the trickiest part. Install the screw closest to the box edge first. Now install the one near the Z cam. It helps to have some good light shining in to see the hole.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181018_192805.jpg" width="600">

**Install Servo B:** Servo B is located towards the hinge boss side of the servo box. 

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181018_193007.jpg" width="600">

**Dress the A & B Cables:** Pull any excess cable out of the box and try to route away from the Z cam, because it is a moving part. It moves slowly and only a few degrees, so it is OK if the cables touch a little.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181016_104013.jpg" width="600">

**Install Hinge Bearings in Base:** With a vise or pair of pliers, press the 3mm bearings into the base from the inside: Note: This step may have already been done in the kits.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181018_193302.jpg" width="600">


**Attach Servo Box to Base:** Using (2) M3 x 14mm button head screws assemble the servo box to the base.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181018_193749.jpg" width="600">

**Attach Servo Arms:** Attach Like the Z cam, we need the controller to set the servo angle first. The cables from Servo A and B to the controller and power it up. Now attach the two arms as shown in the image with as close to the angles shown as possible. When you tighten the screw hold the other end of the arm to prevent it from rotating and stressing the servo trying to hold the position.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/20181018_144514.jpg" width="600">

**Attach Remaining Linkages:** Attach the rest of the linkages as shown in the image below using (2) M3x10mm, (1) M3x14mm and (1) M3 washer.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/10/linkages.jpg" width="600">

**Mount The PCB:** Use (6) M3 x 8mm self tapping screws to attach the PCB. Route the wires out the cut in the right side. Stuff the excess wire into the base after assembled.

[image of back]

## Calibration

The drawing machine will produce better results if it is calibrated. The calibration compensates for linkages not mounted to the servos at the proper angle and for the PWM/degree inaccuracies that servos have. You will send the machine to locations where the arms should be at known angles. Compensation values will be entered into the machine settings if the angles are not right. The values are hacked into existing but unused (for badge) settings in the Grbl firmware.

**Servo A:** This is the servo closest to the drawing area. Using a serial terminal send the following command. G0 X40.48 Y47.45 Z0. The arm attached to servo A should be pointing directly to the right (0 degrees). If it is not, send a command $100=xxx, where xxx is a compensation percentage. $100=101 would 101%, or a 1% positive (up) compensation. $100=99 would be a negative 1% (down) compensation. It should be between 85 to 115. Any more and it is better to remount the arm.

Send G0 X-28.7 Y56.9 Z0. The arm should point down. If not, send $130=xxx, where xxx is a compensation percentage. If the angle it moved is less than 90 degrees enter a number greater than 100, like $130=102. A number less than 100 would reduce the angle it moved. The goal is to get it to point directly down.

**Servo B:** Send G0 X4.8 Y 58.6 Z0 The arm should point directly to the right (0 degress). If not adjust with $101=xxx, where xxx is a percentage. Once that is good send G0 X53.8 Y 48.6 Z0. The servo should point up. If not send $131=xxx, where xxx is a percentage.









