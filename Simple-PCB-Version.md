The Hackaday Workshop version is a full CNC controller with many features that are not needed for the badge. The original prototype was much simpler and looks like this.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/11/20181105_073108.jpg" width="250">

The I/O had to changed when going to the more complex badge, so you need to change this from the default. It should be this...

```
#define SERVO_A_PIN 		GPIO_NUM_16
#define SERVO_B_PIN 		GPIO_NUM_5
#define SERVO_C_PIN 		GPIO_NUM_19
```

## Parts

All parts are the same except for the base. You should use "drawbadge_base_simple.stl". This allows clearance for the USB connector.

## Errata: 

The silkscreen is incorrect on the servo pins. Ground is labeled correctly. 5V and PWM are swapped. Align the ground wire on your servo with pin labeled GND. The other pins are electrically correct, just labeled wrong.

<img src="http://www.buildlog.net/blog/wp-content/uploads/2018/11/20181105_080800.jpg" width="250">

