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

| Sl. No. | Component | Qty. | Image | Mechanical Parts | Function / Working Principle | Reference |
|:---:|---|:---:|:---:|---|---|---|
| 1 | [**ESP32 Development Board**](https://documentation.espressif.com/) | 1 | ![ESP32](https://upload.wikimedia.org/wikipedia/commons/0/0f/ESP32-WROOM-32E_DevKitC_V4.jpg) | Controller mounting plate | Acts as the main controller. It receives sensor inputs and controls the motors, servo, LEDs and buzzer according to the programmed sequence. | [Espressif Documentation](https://documentation.espressif.com/) |
| 2 | [**Arduino Nano**](https://docs.arduino.cc/hardware/nano) | 1* | ![Arduino Nano](https://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Nano.jpg) | Controller mounting plate | Compact microcontroller board that can be used instead of the ESP32 for controlling the robot. | [Arduino Nano](https://docs.arduino.cc/hardware/nano) |
| 3 | **HC-SR501 PIR Motion Sensor** | 1 | ![HC-SR501](https://components101.com/sites/default/files/component_pin/PIR-Sensor-HC-SR501.jpg) | Sensor mounting bracket | Detects human movement near the robot. Motion detection triggers the programmed robot response. | [HC-SR501 Reference](https://components101.com/sensors/hc-sr501-pir-sensor) |
| 4 | **Metal Gear Servo Motor** | 1 | ![Servo Motor](https://upload.wikimedia.org/wikipedia/commons/0/0f/Servo_Motor.jpg) | Servo horn, rods, gears and linkages | Drives the rotating head/dome and arm mechanism through a mechanical linkage. | [Arduino Servo Guide](https://docs.arduino.cc/learn/electronics/servo-motors/) |
| 5 | **TB6612FNG Motor Driver** | 2 | ![TB6612FNG](https://cdn.sparkfun.com/assets/parts/1/3/6/8/9/14450-TB6612FNG_Motor_Driver_-_1A-04.jpg) | Motor brackets and wiring supports | Controls the speed and direction of the four DC geared motors. Two motors can be controlled by each driver. | [TB6612FNG Datasheet](https://toshiba.semicon-storage.com/info/docget.jsp?did=10660) |
| 6 | **N20 Geared DC Motor** | 4 | ![N20 Motor](https://upload.wikimedia.org/wikipedia/commons/8/8e/N20_gearmotor.jpg) | Wheels, axles and motor mounts | Provides wheel drive. All four motors work together for forward and backward motion and differential control enables rotation. | [N20 Motor Reference](https://www.pololu.com/category/115/25d-metal-gearmotors) |
| 7 | **Ultrasonic / ToF Distance Sensor** | 1 | ![Distance Sensor](https://upload.wikimedia.org/wikipedia/commons/4/4d/Hc-sr04.jpg) | Front sensor bracket | Measures the distance to nearby objects and helps prevent collisions. | [Sensor Reference](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html) |
| 8 | **Downward ToF / IR Sensor** | 1 | ![IR Sensor](https://upload.wikimedia.org/wikipedia/commons/3/3a/IR_sensor_module.jpg) | Bottom sensor mount | Detects the edge of the desk and helps prevent the robot from falling. | — |
| 9 | **Rechargeable Li-ion / LiPo Battery** | 1 | ![Battery](https://upload.wikimedia.org/wikipedia/commons/8/8b/18650_Lithium_ion_battery.jpg) | Battery holder / compartment | Provides electrical power to the controller, sensors, motor drivers and servo motor. | — |
| 10 | **5V Buck Converter / Voltage Regulator** | 1 | ![Buck Converter](https://upload.wikimedia.org/wikipedia/commons/5/5c/LM2596_DC-DC_Buck_Converter.jpg) | Regulator mounting support | Converts the battery voltage to a regulated voltage suitable for the controller, sensors and servo. | — |
| 11 | **Power Switch** | 1 | ![Power Switch](https://upload.wikimedia.org/wikipedia/commons/5/5c/Rocker_switch.jpg) | Switch mounting slot | Provides the main ON/OFF control for the robot. | — |
| 12 | **Buzzer / LED** | 1+ | ![Buzzer](https://upload.wikimedia.org/wikipedia/commons/8/8a/Piezoelectric_buzzer.jpg) | Buzzer and LED openings | Provides audio and visual feedback during motion detection and robot operation. | — |