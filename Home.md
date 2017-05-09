# STOP LIGHT SYSTEM

![Project](https://raw.githubusercontent.com/brumfijd/387_StopLight/master/IMG_1185.jpg)

## ECE 387 Embedded System Design Project by Jacob Brumfield


For the Final Project of ECE 387, I decided to work on the famous stoplight problem. Going in, I planned on using multiple ultrasonic sensors, multiple push buttons, and colored LEDs that match the stoplight. For the project, the LEDs would ultimately determine what direct cars would be allowed to go, the push buttons would indicate that there is a pedestrian, and finally the ultrasonic sensor would indicate there is a car stopped at the light. The ultrasonic sensors would be there to control the flow of the traffic. To make sure I had my own and unique stoplight problem, I decided to come up with my own algorithm for it that would be different from any one else that had code or examples online. To start, I listed out multiple rules and guidelines to the stoplight that I wanted to implement that included having a left turn signal, timers, and a distance that triggered the ultrasonic sensor to detect cars. I always included how the push buttons effected the timers to the stoplight.


[Link to the Stop Light video on youtube](https://www.youtube.com/watch?v=Oozgo6RZr7o&feature=youtu.be)


## PARTS
+ UltraSonic Sensor
+ LEDs (Green, Yellow, Red)
+ push buttons
+ Wires
+ 330 Ohm Resistors
+ 10k Ohm Resistors

### THE EVOLUTION

My first idea was very ambition in terms of code, functions, and parts. I wanted four ultrasonic sensor, four push buttons, and piezo speakers to indicate when pedestrians can walk. However, like every project, I had to adapt to the limitations I dealt with. To go further into what the original plan was, I was going to make this stoplight with interrupts and a finite state machine. The pushbuttons would trigger the interrupts from the pedestrians and the finite state machine would be controlled by a timer. Due to coding issues and restrictions, I ended up using just one really large finite state machine. From here, I made multiple states that did minor tasks to keep things simple and organized. There was a state that set up conditions; for example, it would set the correct LEDs on and off and it would set a timer variable up. The next state would be full of if statements and constantly check a timer. This finite state machine ended up being 15 states long and ran through multiple scenarios. It dealt with red lights, green lights, yellow lights, pedestrians, and a left turn signal. 

Since I ran out of digital pins in the Arduino, I was forced to include a second micro controller. I had to relay data over from the second Arduino to the first one. I ultimately ended up with 12 LEDs, 2 push buttons, and 1 UltraSonic sensor. I decided to make one main road and one side road. In the code, the main road is considered to be the north and south direction. This direction would be in charge of the ultrasonic sensor sending data if there was a car still present. All this was change to the project was mainly based upon available digital pins and convenience to the bread board positioning. 


![top view](https://raw.githubusercontent.com/brumfijd/387_StopLight/master/IMG_1184.jpg)


### LIMITATIONS TO THE PROJECT

Unfortunately, I had to deal with multiple limitations to this project that I did not originally account for. The project demanded multiple functionalities and wires. One of the most basic challenges to this project was the architecture of the pieces on a bread board. I had a very difficult time placing LEDs, PushButtons, and UltraSonic sensors around on breadboards that would make the project physically look like a stop light. Another challenge I faced early on, was digital pins on the Arduino Uno, micro controller. I first planned on wiring 12 different LEDs to the Arduino Uno because each direction needed 3 LEDs and each LED needs a signal pin connected to the micro controller. With this strategy, I ran out of space on the Arduino Uno extremely quickly. To fix this problem, I hooked up the north and south lights together and the east and west lights together. This cut the digital pin usage in half and opened up pins for the push buttons and UltraSonic sensor. Another limitation was my failed attempt to work an interrupt. I found it very difficult to use the interrupts and the state machines together. There may be a simple solution; however, I could not code it correctly and had to get rid of the interrupts completely. The final problem I had was receiving false data from the push buttons which cause the stoplight to move to wrong states at wrong times. 