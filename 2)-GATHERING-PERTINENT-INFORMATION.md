# 📌 GESTURE OF TOY

The Gesture Robot is a compact cylindrical desktop toy designed for interactive human–robot interaction. The robot detects human motion using a motion sensor and responds through coordinated movements of its arms and body. It is equipped with four wheels that allow it to move forward, backward, and rotate 360° in place. When human motion is detected around the robot, it activates its programmed response, including arm movement and body/head movement, creating a simple gesture-based interaction. The cylindrical body provides a compact and stable structure suitable for use on a desktop. The robot combines sensors, motors, a servo mechanism, a motor driver, and a microcontroller to achieve responsive movement and interaction.

# 📌 FUNCTIONS  OF TOY

The desktop toy robot is designed to detect human motion and respond through programmed movements. It can move forward and backward and rotate 360 degrees using its four-wheel drive system. When human motion is detected around the robot, it activates its interactive functions, including arm movement and body/head movement. Its cylindrical body provides a compact and stable structure for desktop operation. A microcontroller coordinates the motion sensor, motors, servo mechanism, and motor driver to ensure synchronized movement. The robot provides a simple and engaging human–robot interaction experience through motion detection and responsive gestures.

# 📌 APPLICATION OF TOY

Applications

1] Educational Tool: Demonstrates robotics, sensors, motors, and microcontroller programming.

2] STEM Learning: Helps students understand motion control, automation, and human–robot interaction.

3] Interactive Toy: Responds to human motion with arm and body movements.

4] Science Exhibitions: Can be presented as an interactive robotics project.

5] Robotics Projects: Demonstrates forward, backward, and 360° rotational movement.

6] Entertainment: Can be used as an engaging desktop companion.

# 📌 SOME BASIC COMPONENTS OF TOY

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/Dell/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl66
	{font-weight:700;
	text-align:center;
	vertical-align:middle;
	white-space:normal;}
.xl67
	{vertical-align:middle;
	white-space:normal;}
.xl68
	{font-weight:700;
	vertical-align:middle;
	white-space:normal;}
.xl69
	{color:#0563C1;
	text-decoration:underline;
	text-underline-style:single;
	vertical-align:middle;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


Sl. No. | Component | Qty. | Mechanical Parts | Function / Working Principle | Reference
-- | -- | -- | -- | -- | --
1 | ESP32 Development Board | 1 | Controller mounting plate | Acts as the main controller. It   receives sensor inputs and controls the motors, servo, LEDs and buzzer   according to the programmed sequence. | Espressif Documentation
2 | Arduino Nano | 1* | Controller mounting plate | Compact microcontroller board   that can be used instead of the ESP32 for controlling the robot. | Arduino Nano
3 | HC-SR501 PIR Motion Sensor | 1 | Sensor mounting bracket | Detects human movement near the   robot. Motion detection triggers the programmed robot response. | HC-SR501   Reference
4 | Metal Gear Servo Motor | 1 | Servo horn, rods, gears and   linkages | Drives the rotating head/dome and   arm mechanism through a mechanical linkage. | Arduino Servo   Guide
5 | TB6612FNG Motor Driver | 2 | Motor brackets and wiring   supports | Controls the speed and direction   of the four DC geared motors. Two motors can be controlled by each driver. | TB6612FNG   Datasheet
6 | N20 Geared DC Motor | 4 | Wheels, axles and motor mounts | Provides wheel drive. All four   motors work together for forward and backward motion, while differential   control enables rotation. | N20 Motor   Reference
7 | Ultrasonic / ToF Distance Sensor | 1 | Front sensor bracket | Measures the distance to nearby   objects and helps prevent collisions. | Sensor   Reference
8 | Downward ToF / IR Sensor | 1 | Bottom sensor mount | Detects the edge of the desk and   helps prevent the robot from falling. | —
9 | Rechargeable Li-ion / LiPo Battery | 1 | Battery holder / compartment | Provides electrical power to the   controller, sensors, motor drivers and servo motor. | —
10 | 5V Buck Converter / Voltage   Regulator | 1 | Regulator mounting support | Converts the battery voltage to a   regulated voltage suitable for the controller, sensors and servo. | —
11 | Power Switch | 1 | Switch mounting slot | Provides the main ON/OFF control   for the robot. | —
12 | Buzzer / LED | 1+ | Buzzer and LED openings | Provides audio and visual   feedback during motion detection and robot operation. | —
  |   |   |   |   |  



</body>

</html>
Sl. No.	Component	Qty.	Mechanical Parts	Function / Working Principle	Reference
1	[ESP32 Development Board](https://documentation.espressif.com/)	1	Controller mounting plate	Acts as the main controller. It receives sensor inputs and controls the motors, servo, LEDs and buzzer according to the programmed sequence.	[Espressif Documentation](https://documentation.espressif.com/)
2	[Arduino Nano](https://docs.arduino.cc/hardware/nano)	1*	Controller mounting plate	Compact microcontroller board that can be used instead of the ESP32 for controlling the robot.	[Arduino Nano](https://docs.arduino.cc/hardware/nano)
3	HC-SR501 PIR Motion Sensor	1	Sensor mounting bracket	Detects human movement near the robot. Motion detection triggers the programmed robot response.	[HC-SR501 Reference](https://components101.com/sensors/hc-sr501-pir-sensor)
4	Metal Gear Servo Motor	1	Servo horn, rods, gears and linkages	Drives the rotating head/dome and arm mechanism through a mechanical linkage.	[Arduino Servo Guide](https://docs.arduino.cc/learn/electronics/servo-motors/)
5	TB6612FNG Motor Driver	2	Motor brackets and wiring supports	Controls the speed and direction of the four DC geared motors. Two motors can be controlled by each driver.	[TB6612FNG Datasheet](https://toshiba.semicon-storage.com/info/docget.jsp?did=10660)
6	N20 Geared DC Motor	4	Wheels, axles and motor mounts	Provides wheel drive. All four motors work together for forward and backward motion, while differential control enables rotation.	[N20 Motor Reference](https://www.pololu.com/category/115/25d-metal-gearmotors)
7	Ultrasonic / ToF Distance Sensor	1	Front sensor bracket	Measures the distance to nearby objects and helps prevent collisions.	[Sensor Reference](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html)
8	Downward ToF / IR Sensor	1	Bottom sensor mount	Detects the edge of the desk and helps prevent the robot from falling.	—
9	Rechargeable Li-ion / LiPo Battery	1	Battery holder / compartment	Provides electrical power to the controller, sensors, motor drivers and servo motor.	—
10	5V Buck Converter / Voltage Regulator	1	Regulator mounting support	Converts the battery voltage to a regulated voltage suitable for the controller, sensors and servo.	—
11	Power Switch	1	Switch mounting slot	Provides the main ON/OFF control for the robot.	—
12	Buzzer / LED	1+	Buzzer and LED openings	Provides audio and visual feedback during motion detection and robot operation.	—