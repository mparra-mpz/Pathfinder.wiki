In this section we will design and develop the hardware and the software to control the rover movements.

## Harware Components
* [Arduino Uno R3](https://www.arduino.cc/en/Main/ArduinoBoardUno)
* [DFRobot DF-MD V1.3](http://www.dfrobot.com/wiki/index.php?title=MD1.3_2A_Dual_Motor_Controller_(SKU:_DRI0002))
* [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ)
* 9[V] battery (6LR61)
* [DC plug of 2.5[mm] soldered to a battery connector](http://www.learningaboutelectronics.com/images/9V-to-barrel-jack-adapter.png)

In my first draw of this project I plan to use a [H bridge](https://en.wikipedia.org/wiki/H_bridge) to control the motors, but for the [H bridge](https://en.wikipedia.org/wiki/H_bridge) I need 6 arduino pins instead of the 4 arduino pins use by the shield ([DFRobot DF-MD V1.3](http://www.dfrobot.com/wiki/index.php?)), in the future I will add more components and the arduino pins will be scarce. A good spin off of this project could be use a big toy car that can move 50[g] of extra weight instead of the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ) and control the motors with a [H bridge](https://en.wikipedia.org/wiki/H_bridge).

## Software Components
* [Fritzing](http://fritzing.org/home/)

All the electronic diagrams in this project were made using Fritzing, read Fritzing documentation to install the program in your operative system.

## Hadrware Assembly
In this wiki I will not talk about the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ) assembly and performance, but in this [great review](http://www.rugcommunity.org/page/dfrobot-4wd-arduino-mobile) you can find this information and several videos explaining clearly how to buid the [DFRobot Pirate 4WD](http://www.dfrobot.com/index.php?route=product/product&product_id=97#.Vk0P2iArLeQ). So we will concetrate in the motor cabling, please take 2 minutes and study the following image. 
![](https://github.com/mparra-mpz/Pathfinder/blob/master/doc/images/Pathfinder_bb.png)

## References.
* [RUG Community](http://www.rugcommunity.org/page/dfrobot-4wd-arduino-mobile)
* [BricoGeek](http://blog.bricogeek.com/noticias/tutoriales/tutorial-robot-4x4-con-arduino/)