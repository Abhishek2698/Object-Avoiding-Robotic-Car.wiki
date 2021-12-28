![Project Image](https://www.google.com/url?sa=i&url=https%3A%2F%2Fcreate.arduino.cc%2Fprojecthub%2Ftanujdeeptds%2Farduino-obstacle-avoiding-car-using-servo-and-l298n-driver-c9a96d&psig=AOvVaw0OXdeQTTh_IR6ULX4ymhbI&ust=1640806949089000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCKirr7Ggh_UCFQAAAAAdAAAAABAD)

Abstract—The project is design to build an obstacle
avoidance robotic vehicle using ultrasonic sensors for its
movement. A microcontroller (ATmega328) is used to achieve
the desired operation. A robot is a machine that can perform
task automatically or with guidance. The project proposes
robotic vehicle that has an intelligence built in it such that it
directs itself whenever an obstacle comes in its path. This
robotic vehicle is built, using a micro-controller of AT mega 328
family. An ultrasonic sensor is used to detect any obstacle ahead
of it and sends a command to the micro-controller. Depending
on the input signal received, the micro-controller redirects the
robot to move in an alternate direction by actuating the motors
which are interfaced to it through a motor driver. Some of the
project is built with the IR sensors has its own application so in
our project those application is not compactable so we are using
ultrasonic sensor.
Key words – Arduino UNO, motor shield L293d, ultrasonic
sensor HC-SR04, DC Motor, servo motor

### Conclusion

This project developed an obstacle avoiding
robot to detect and avoid obstacles in its path. The
robot is built on the Arduino platform for data processing
and its software counterpart helped to communicate
with the robot to send parameters for guiding
movement. For obstacle detection, three ultrasonic
distance sensors were used that provided a wider field
of detection. The robot is fully autonomous and after the
initial loading of the code, it requires no user intervention
during its operation. When placed in unknown
environment with obstacles, it moved while avoiding all
obstacles with considerable accuracy.
The work done in this project can act as a base
for further improvements to increase accuracy and
adaptability of obstacle detection in diverse
environments. In future, the authors of this project intend
to test the feasibility of integrating different types of
sensors to complement each other’s disadvantages. For
instance, imaging sensor can be beneficial when
ultrasonic sensor may not correctly identify obstacles in
environment subjected to ambient noise and varying
temperature or air pressure. The accuracy of
determining the distance to the obstacles can be
increased by the inclusion of an electronic barometer for
automatic adjustment of the speed of sound in air. Also
the addition of a Bluetooth device can offer the flexibility
of remotely changing control parameters in the code.


# I. INTRODUCTION
Obstacle avoidance Robot is designed in order to navigate
the robot in unknown environment by avoiding collisions.
Obstacle avoiding robot senses obstacles in the path, avoid it
and resumes its running. There are some very popular
methods for robot navigation like wall-following, edge
detection, line following and many more. A more general and
commonly employed method for obstacle avoidance is based
on edge detection. A disadvantage with obstacle avoidance
based on edge detecting is the need of the robot to stop in
front of an obstacle in order to provide a more accurate
measurement. All mobile robots feature some kind of
collision avoidance, ranging from primitive algorithms that
detect an obstacle and stop the robot in order to avoid a
collision, using some sophisticated algorithms that enable the
robot to detour obstacles. The latter algorithms are more
complex, since they involve detection of an obstacle as well
as some kind of quantitative measurements concerning the
obstacle's dimensions.
Once these have been determined, the obstacle avoidance
algorithm needs to steer the robot around the obstacle and
resume motion toward the original target. The steering
algorithm ensures that the robot does not have to stop in front
of an obstacle during its navigation. An ultrasonic sensor is
used to detect any obstacle ahead of it and sends a command
to the micro-controller [10] Hence the robots may overcome
some of the problems during navigation, which are discussed
above and it can navigate smoothly during its operation
avoiding the collisions. if we were use the IR sensor Infrared
sensors detect the object's distance with infrared radiation.
When the beam detects an object, the light beam returns to
the receiver with an angle after reflection there is a
limitations in sensor those limitations are Performance of IR
sensors has been limited by their poor tolerance to light
reflections such as ambient light or bright object colors.
No object recognition at the dead zone area, for example
Sharp GP2D12 IR distance sensor dead zone between 0 to 4
cm. IR sensors also give inaccurate detection result with
transparent or bright color materials. Detection results also
depend on the weather conditions and the sensing reliability
of IR sensors decreases with moisture and humidity.
Furthermore, IR sensors can sense IR radiation from the
sunlight, which can cause correctable or non-correctable
errors at output. Besides that, if analogue IR sensor is used,
signal losses will occur at the amplifier circuit. Meanwhile,
PIR motion sensor needs a long calibration time and is
sensitive to thermal radiation. Besides that, PIR sensor is
insensitive to very slow motions or to objects in standing
mode [2].

## II. LITERATURE SURVEY
“line follower and obstacle avoidance bot using arduino”
has been designed and developed by Aamir attar, Aadilansari,
Abhishekdesai, Shahid khan, Dipashrisonawale to create an
autonomous robot which intelligently detects the obstacle in
its path and navigates according to the actions that user set
for it. So this system provides an alternate way to the existing
system by replacing skilled labor with robotic machinery,
which in turn can handle more patients in less time with
better accuracy and a lower per capita cost [1].
“Obstacle-avoiding robot with IR and PIR motion
Sensors” has been designed and developed by Aniket D.
Adhvaryu et al has proposed that developed robot platform
was not designed for specific task but as a general wheeled
autonomous platform. It can therefore be used for
educational, research or industrial implementation. Students
can use it to learn the microcontroller programming using
C++, Arduino Uno 1.6.5 compiler, IR and PIR sensors
characteristics, motor driving circuit and signal condition
circuit design. Research on obstacle avoidance robot at the
polytechnic level can help students to develop
communication, technical skills and teamwork. The design of
such robot is very flexible and various methods can be
adapted for another implementation. It shows that PIR
sensors are more sensitive compared to IR sensors while
detecting human being [2].

“Obstacle Avoidance Robotic Vehicle Using Ultrasonic
Sensor, Android and Bluetooth for Obstacle Detection” has
been designed and developed by Vaghela et.al has mentioned
that enormous amount of work has been done on wireless
gesture controlling of robots. Various methodologies have
been analyzed and reviewed with their merits and demerits
under various operational and functional strategies. Thus, it
can be concluded that features like user friendly interface, 
light weight and portability of android OS based smart phone
has overtaken the sophistication of technologies like
programmable glove, static cameras etc., making them
obsolete. Although recent researches in this field have made
wireless gesture controlling a ubiquitous phenomenon, it
needs to acquire more focus in relevant areas of applications
like home appliances, wheelchairs, artificial nurses, table top
screens etc. in a collaborative manner [3].

“Obstacle Avoidance Robot” has been designed and
developed by Paul Kinsky,Quan Zhou mentioned that robot
with a few mechanical components to add two more
functions to the main body, namely the laptop holder and the
camera holder. AT89S52 development board is designed,
developed and tested in a large scale, which was used to
control the motors smoothly. the cameras with relatively low
cost are fixed and adjusted on the camera holder for good
calibration of the computer vision.Users establish the serial
communication method between the upper laptop and the
lower development board with USB port. The laptop will
send out a signal of the motor condition to the development
board [4].
 “obstacle avoidance car” has been designed and
developed by FaizaTabassum, et.al has mentioned that
Obstacle Avoidance Car successfully detects and avoids
obstacles. Simple algorithms used to steer and reducing the
turning radius, successfully navigated the vehicle. In
conclusion, the group successfully interfaced every
component that was originally planned. Timer interrupts for
IR pulse generation. Obstacle detection using IR transceiver.
Servo mechanism using PWM. Steering system using Lego
and Servo. [5]
determine distance to an object like bats do. It offers
excellent non-contact range detection from about 2 cm to 400
cm or 1feet to 13 feet. Its operation is not affected by sunlight
or black material. The ultrasonic sensor emits the short and
high frequency signal. If they detect any object, then they
reflect back echo signal which is taken as input to the sensor
through Echo pin .Firstly user initialize Trigger and Echo pin
as low and push the robot in forward direction. When
obstacle is detected Echo pin will give input as high to microcontroller