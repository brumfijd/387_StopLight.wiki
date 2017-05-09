# Algorithm to the StopLight

Here is the algorithm and rules to the stoplight used in the project. The Finite State Machine is based on the Main road, which is considered to be the busy road. 

### States to FSM

+ **redLight** -> This state sets all the LEDs to correct pattern and it sets up the timer variable. Next state = delayRed. 
+ **delayRed** -> This state set up the east/west direction lights up and checks for left turn signal, green light, or if there is a walker present. Next state = setWalkerTimer or next state = greenLight or next state = setSignalTimer.
+ **setSignalTimer** -> This state uses a variable counter to check how long whether the green LEDs should be on or off for the green arrow indicator and it sets up the timer variable. Next state = blinkOn or next state = blinkOff or next state = greenLight.
+ **blinkOn** -> This state sets up all the LEDs for the green arrow indicator. It then waits .5 seconds to go to the next state. Next state = setSignalTimer.
+ **blinkOff** -> This state also sets up all the LEDs for the green arrow indicator. It turns the green LED off and waits for .5 sec before the next state. Next state = setSignalTimer.
+ **setWalkerTimer** -> This state sets up the LEDs for the east/west direction and sets up the timer variable. Next state = walk.
+ **walk** -> This state only has a counter that lasts for 2 seconds before changing the LEDs for pedestrian. Next state = greenLight.
+ **greenLight** -> This state changes all the LEDs and sets up a timer variable. Next state = delayGreen.
+ **delayGreen** -> This state checks multiple variables and time stamps. Some variable this has to check is if the button was pressed for a pedestrian or if data is being sent over from the ultrasonic sensor to indicate cars are present. Next state = yellowLight or next state = walkerTimer or next state = carDetect.
+ **walkerTimer** -> This state sets up the timer variable. Next state = walk2.
+ **walk2** -> This state checks the walkTimer stamp which is 2 seconds before going to next state. Next state = yellowLight.
+ **yellowLight** -> This state sets up all the LEDs to the correct setting. It also sets up the timer variable before going to the next state. Next state = delayYellow.
+ **delayYellow** -> This state waits until the time stamp for the yellow light is over which is 3 seconds. The next state = redLight.
+ **carDetect** -> This state changes the LEDs to correct setting and sets up the time variable. The next state = carTimer.
+ **carTimer** -> Thus state is started because there was another car detected. It restarts the 6 seconds greenLight timer. The next state = yellowLight. 


![FSM](https://raw.githubusercontent.com/brumfijd/387_StopLight/master/FSM.jpg)


### Timer rules

+ Red light         = 9 seconds
+ yellow light      = 3 seconds
+ green light       = 6 seconds
+ walk timer        = 2 seconds
+ left turn signal  = .5 seconds
+ car detection     = 6 seconds