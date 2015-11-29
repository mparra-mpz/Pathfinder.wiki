* [Hardware Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hardware-components)
* [Software Components](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#software-components)
* [Hardware Assembly](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#hadrware-assembly)
* [QRD1114 Library and Line Follower Sketch](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#qrd1114-library-and-line-follower-sketch)
* [References](https://github.com/mparra-mpz/Pathfinder/wiki/Line-Follower#references)

In this section we will design and develop the hardware and software to detect a black line, then we will integrate the [Control Movements](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements) section, to build a rover able to follow a black line.

## Hardware Components
* [Control Movements Hardware Components](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements#harware-components)
* QRD1114 Reflective Object Sensor
* 220[Ω] and 4,7[KΩ] resistances.

The QRD1114 Sensor detect the infrared light reflect on an objec. A black object absorb the infrared light, so when a QRD1114 Sensor pass over a black line no signal will be detect. We will use 2 resistances (220[Ω] and 4,7[KΩ]) to control the transmitter and the receptor in the QRD1114 Sensor.

## Software Components
* [Control Movements Software Components](https://github.com/mparra-mpz/Pathfinder/wiki/Control-Movements#software-components)

## Hadrware Assembly
![baba](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/LineFollower2_bb.png)
## QRD1114 Library and Line Follower Sketch

## References
* [MechaSolution](http://mechasolution-us.com/index.php?dispatch=products.view&product_id=309)
* [Bildr](http://bildr.org/2011/03/various-proximity-sensors-arduino/)