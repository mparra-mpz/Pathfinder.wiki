* [Hardware Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hardware-components)
* [Software Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#software-components)
* [Hardware Assembly](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hadrware-assembly)
* [QRD1114 Library](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#qrd1114-library)
* [Line Follower Sketch](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#line-follower-sketch)
* [References](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#references)

In this section we will design and develop the hardware and software to detect a black line, then we will integrate the [Control Movements](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements) section, to build a rover able to follow a black line.

## Hardware Components
* [Control Movements Hardware Components](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements#harware-components)
* [QRD1114 Reflective Object Sensor](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf)
* 220[Ω] and 4,7[KΩ] resistances.

The [QRD1114 sensor](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) detect the infrared light reflect on an objec. A black object absorb the infrared light, so when a [QRD1114 sensor](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) pass over a black line no signal will be detect. We will use 2 resistances (220[Ω] and 4,7[KΩ]) to control the transmitter and the receptor.

## Software Components
* [Control Movements Software Components](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements#software-components)

## Hadrware Assembly

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/LineFollower2_bb.png)

The [QRD1114 sensor](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) had 2 components: an infrared emitting diode (transmitter) and a NPN silicon phototransistor (receptor). So if we use a 5[V] power supply, we need to use resistances to operate safely  the transmitter and the receptor. In the electronic diagram we can see that for the infrared emitting diode (transmitter) we use a 220[Ω] resistance and for the NPN silicon phototransistor (receptor) we use a 4,7[KΩ] resistance. Review the [datasheet](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) to know the optimal operation conditions.

In series to the 4,7[KΩ] resistance and parallel to the NPN silicon phototransistor (receptor) we connect a wire to the arduino analog port to detect the voltage fluctation, if the voltage reach near to 5[V] it means that a black object is absorbing the infrared light. Finally we duplicate this circuit, so we can detect when the black line is in the right or left side of the rover. So the final assembly will look similar to this image.

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/LineFollower_bb.png)

The shield assembly in home looks like this.

![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/LineFollowerShield.jpg)

## QRD1114 Library
To call the QRD1114 Library we need to include the following lines, according to our cabling A0 is the right sensor and A1 is the left sensor, the sensor tolerance was set to 10%, this value it depends of the sensor height from the floor.
```c
#include <QRD1114.h> 
QRD1114 detector = QRD1114(A0,A1,10);
```

To calibrate the sensors to avoid false positives, we use the line:
```c
detector.calibrateSensors();
```

Finally to read the sensor values and get the rover direction we use the following functions:
```c
detector.readSensors();
detector.getDirection();
```

## Line Follower Sketch
The [sketch](https://github.com/mparra-mpz/Pathfinder/blob/master/arduino/LineFollower/LineFollower.ino) have comments explaining the rover behaviour.In the [video](https://youtu.be/i-cvm-XD4x8) you can see how the rover complete the circuit following a black line. You can make several improvements in the sketch and in the Pirate 4WD library to to obtain fluid movements in the rover, but for the moment the objective was accomplished.

## References
* [MechaSolution](http://mechasolution-us.com/index.php?dispatch=products.view&product_id=309)
* [Bildr](http://bildr.org/2011/03/various-proximity-sensors-arduino/)