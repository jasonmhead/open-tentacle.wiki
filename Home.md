Welcome to the open-tentacle wiki!

# Current Status

## 8/23/2022 update
- Opto-isolation boards have been added to protect the Arduino board on start up
- springs on the cable tension sensors have been replaced with rubber bands (more tension / easier)
- Controller Arduino board now mounted on standoffs on a plastic base

- TODO: circuit needed to detect open/closed connection for the cable tension switches that won't damage the Arduino


![0 1 2 3 4_pre](https://user-images.githubusercontent.com/6140151/186164200-5a2a6c7a-984e-409b-a5b0-81a7c4f09c1a.jpeg)

## 0.1.2.3 preview

Things are in alpha stage but are progressing.

### Hardware

- Instead of the standalone motor position sensor boards with 3D printed holders
I found an integrated solution:
MKS Stepper Motor Servo Stepping Controller SMT32 Step PCB Board Nema17 SERVO42C PCBA OLED CNC Closed Loop
https://www.aliexpress.com/item/1005004149466760.html?spm=a2g0o.order_list.0.0.354418029ptywh

- Driver connection boards
Stepper Motor A4988/DRV8825 Driver Control Extension Shield Boards
https://www.aliexpress.com/item/32641758432.html?spm=a2g0o.order_list.0.0.354418029ptywh

- (pending) will be working on integrating the Opto-isolator IC Modules so if the motors are powered up before the Arduino board the Arduino board doesn't get damaged. That happened to me I think and I had to swap out the Arduino.

- installed tendon slack sensors; but stronger springs probably needed:

   https://www.instagram.com/p/CfT1iZyv8hZ/

   https://www.instagram.com/p/CfW8Df5PNQN/

- A functional but pretty useful upgrade are the NEMA 17 brackets
NEMA 17 Steppr Motor Accessories Plastic Bracket Support Mounting L Type Bracket
https://www.aliexpress.com/item/1005002788453321.html?spm=a2g0o.order_list.0.0.354418029ptywh


### Software
I have moved away from pyfirmata and have adapted some code directly written on the Arduino due to serial communication issues.
I'll be thinking about and exploring JSON or ROS directly if feasible -- I'll see what custom driver code is needed.
The motors move on command, but movement relationship between tendon and arm endpoint has not been established yet on the system.


Image of the current setup:
![0 1 2 3_pre](https://user-images.githubusercontent.com/6140151/176640860-e7bf9754-9e0b-4ed6-ba1b-384f6baffa14.jpg)

