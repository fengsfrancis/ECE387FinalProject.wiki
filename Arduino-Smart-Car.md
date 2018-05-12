
By Shuhan Feng

**Introduction** 

For this final project, the goal is to make a smart by using the Arduino Uno Board to achieve the obstacle avoiding mode which is to make it never hit anything. Also, I choose to use Bluetooth module, HC-06, to control the Arduino car by using the APP on Android smart phone as the challenge point of this project. Although it did not work very well. 

**Purpose**

To help finishing the group project, , I did obstacle avoiding car with the Ultrasonic sensor. The car will be drove by motor driver and run independently. Also, I choose to add Bluetooth module to Arduino car to control the direction on the Android smart phone by using Bluetooth controller application.

**Functions**
* Driving the motors and running the car independently
* Detect the obstacles which in front of the car by using ultrasonic sensor
* HC-06 Bluetooth module control the direction on the 
* L298n motor driver allows speed and direction control of two DC motors at the same time 

**Main Equipments**
1. Arduino Uno board
2. 4 1.5 Volts batteries and case
3. 9 Volts 1A battery for Uno board
4. DIY toy car with 2 DC motors 
5. L298N motor driver
6. Ultrasonic sensor HC SR-04
7. HC-06 Bluetooth module
8. Wires, black tape, Android smart phone

**Design(details see wiring diagram)**

For driving the Arduino smart car, first we need to set a car model to fit with the two DC motors. The motors need to be soldered with the wires than connect to the L298n motor driver. Set up the battery case with 4 1.5 Volts batteries on the car. Connect the battery, motor driver, bluetooth module and Arduino Uno board to the corresponding pin that set in the code of Arduino.  

**Connection**

*Ultrasonic Sensor
1. VCC – VCC terminal of Arduino.
2. GND – GND terminal of Arduino.
3. Trigpin – digital pin 9 on Arduino.
4. Echo pin – digital pin 10 on Arduino.

*Bluetooth Module HC-06
1. VCC – VCC terminal of Arduino.
2. GND – GND terminal of Arduino.
3. TX - RX of Arduino
4. RX - TX of Arduino

*L298n moter driver
1. +12V – Positive of the battery.
2. GND – a)Negative of battery.   
       b)GND of Arduino
3. Input terminal 1 – Pin 4
4. Input terminal 2 – Pin 5
5. Input terminal 3 – Pin 6
6. Input terminal 4 – Pin 7
7. Output terminal 1 – Positive of A motor.
8. Output terminal 2 – Negative of A motor.
9. Output terminal 3 – Positive of B motor.
10. Output terminal 4 – Negative of B motor.

**How does it work**

Through the test, L298n motor driver can successfully drive 2 motors with batteries
The Bluetooth module could pair with the Android Bluetooth controller APP and drive with one wheel
During the demo, the Arduino smart car could run, detect the obstacles and avoid obstacles successfully

**Known Issues**

The bluetooth can only drive one wheel which was not well working.
The batteries provides a little bit higher power than the motors needed.

**Conclusion**

The Arduino smart car is a very potential project to build and achieve. Through this project, learning much knowledge of different module and have more understanding of the functional car construction. Currently, the car only with ultrasonic sensor and bluetooth module. In the group project, I set more functions with group members to achieve Arduino smart car goal. 

**Reference**

*Ultrasonic sensor
https://howtomechatronics.com/tutorials/arduino/ultrasonic-sensor-hc-sr04/

*L298n motor driver
https://tronixlabs.com.au/news/tutorial-l298n-dual-motor-controller-module-2a-and-arduino

*HC-06 Bluetooth module
https://mcuoneclipse.com/2013/06/19/using-the-hc-06-bluetooth-module/

