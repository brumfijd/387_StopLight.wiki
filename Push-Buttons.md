# Push Buttons

![button](https://electrosome.com/wp-content/uploads/2012/12/Push-Button-Switch.jpg)

The push button that is easily interfaced with the Arduino Uno is a fairly inexpensive part. It can be bought for less than 35 cents online at sparkfun. The button can act as an open circuit or a closed circuit to a system. The push button needs a 10k resistor to avoid to much current passing through it since it is connected to a 5V power supply. The push button is considered to be an open circuit when it isn't pressed down and a closed circuit when the button is pressed. It can have an input wire reading in whether on the the button is pressed. The button has 4 pins and is important to send in a power supply in one direction and the other direction should be connected to ground through a 10k resistor. 

The push button in this project acted as an indicator that there was a pedestrian that needed to cross the street. When the north/south red light was on, the button located behind the red LED could be pressed the lights would quick change over. When the east/west push button is pressed, a 2 second timer would start before the lights would begin to change. The reason behind this is to simply change up and bring a new element to the system. 

![schematic](http://playground.arduino.cc/uploads/Main/FGFS_basics_pushbutton.jpg)