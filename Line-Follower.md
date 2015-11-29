* [Hardware Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hardware-components)
* [Software Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#software-components)
* [Hardware Assembly](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hadrware-assembly)
* [QRD1114 Library and Line Follower Sketch](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#qrd1114-library-and-line-follower-sketch)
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
## QRD1114 Library and Line Follower Sketch

The [QRD1114 sensor](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) had 2 components: an infrared emitting diode (transmitter) and a NPN silicon phototransistor (receptor). So if we use a 5[V] power supply, we need to use resistances to operate safely  the transmitter and the receptor. In the electronic diagram we can see that for the infrared emitting diode (transmitter) we use a 220[Ω] resistance and for the NPN silicon phototransistor (receptor) we use a 4,7[KΩ] resistance. Review the [datasheet](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/QRD1114.pdf) to know the optimal operation conditions.

## References
* [MechaSolution](http://mechasolution-us.com/index.php?dispatch=products.view&product_id=309)
* [Bildr](http://bildr.org/2011/03/various-proximity-sensors-arduino/)