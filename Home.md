## Intro ##

Welcome to the Kiss Brigham Hackathon! The goal is to build a self-driving car to be able to drive autonomously across campus and back.

## Hardware ##

The vehicles consist of an [Exceed-RC Short Course Truck 1/16](https://www.amazon.com/Exceed-Racing-Desert-Course-2-4ghz/dp/9269802108/ref=sr_1_9?ie=UTF8&qid=1527876564&sr=8-9&keywords=exceed+rc) truck with a 3D printed equipment platform.

The processing is done with an on-board Jetson TX2, and the only sensors available are an Intel Realsense D400 series depth camera, a wheel encoder (mounted upstream of the differential), and a rear-facing sonar.

The TX2 interfaces to the car (including the encoder and sonar) via a Teensy 3.2 microcontroller, programmed using the Arduino IDE for simplicity.

## ROS Wrapper ##

The Python script "kb_driver.py" is a ROS node that translates between ROS and the Teensy. You shouldn't need to mess with the following protocol. Instead, this node listens to **Command** messages and publishes **Encoder** and **Sonar** messages when it receives data from the Teensy (currently 50Hz).

## Teensy Communication ##

For simplicity, the Teensy is controlled using ASCII commands and provides sensor data via ASCII as well. Here is a description of the commands using Python's f-string syntax for clarity:

| Command            | Description                         | Arguments                                                                                                                    |
|--------------------|-------------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| f"\<r\>"             | Reset the encoder distance counter. | None                                                                                                                         |
| f"\<c:{str},{thr}\>" | Command new servo/throttle values.  | str: Steering command, 1.0 is full right, -1.0 is full left<br>thr: Throttle command, 1.0 is full forward, -1.0 is full reverse |

Sensor data is streamed at 50 Hz and is formatted as (again using Python f-string syntax):
```
f"[{dist:.3f},{vel:.3f},{sonar:.3f},{steer_pwm},{throttle_pwm},{checksum:03d}]"
```
 - dist: Distance, measured in meters, since last encoder reset
 - vel: Velocity, in m/s
 - sonar: Distance to rear obstacles, measured in meters, accurate to about 0.05 m. Usable range of about 0.2 m to 4 m.
 - steer_pwm: Pulse width measured from the on-board RC receiver, steering channel, measured in microseconds.
 - throttle_pwm: Pulse width measured from the on-board RC receiver, throttle channel, measured in microseconds.
 - checksum: Byte-wise xor of all of the bytes of the values.



## Speed Control ##

It is left up to the teams to implement their own speed control. The only logic in the Teensy is a state-machine that circumvents the "brake" feature of the car's ESC, so that when you command reverse, the car will actually start to go backward.

## Breakout Board ##

The breakout board the Teensy is plugged into is used to interface to the rest of the car.

[[https://github.com/byu-magicc/kbhackathon.wiki/blob/master/img/teensy_pinout.png|alt=teensy pinout]]