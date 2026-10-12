# TEAM Number - 4 



# TEAM INFORMATION:
| SL.NO. | NAME | USN | Email |
| ----- | ----- | ----- | ----- |
| 1 | Harshawardhan Shirke| 01fe26bbt044 | 01fe26bbt044@kletech.ac.in |
| 2 |  Kavya Shivaprakash Shettar | 01fe26bbt020 | 01fe26bbt020@kletech.ac.in |
| 3 | Disha Shetteppanavar | 01fe26bbt025 | 01fe26bbt025@kletech.ac.in |
| 4 | A Devashree | 01fe26bbt039| 01fe26bbt039@kletech.ac.in |
| 5 | PRANAVI LAXMESHWAR | 01fe26bbt024 | 01fe26bbt024@kletech.ac.in |




# PERTINENT INFORMATION:



## POOJARI BOT – Tradition + Technology = Devotion

### 1\. Introduction

Poojari Bot is a proposed robotic assistant designed to combine traditional rituals with modern technology. It aims to assist with activities such as aarti and devotional chanting using automation.

### 2\. Objectives

* To automate selected ritual activities.

* To control aarti plate movement using a servo motor.

* To play devotional chants through a speaker.

* To explore robotics, sensors and wireless control.

### 3\. Components and Their Functions

* Microcontroller: Controls the electronic components according to programmed instructions.

* Servo Motor: Moves the robotic arm and aarti plate.

* LED Lamp: Simulates the aarti flame safely.

* Speaker: Plays devotional chants and voice instructions.

* Ultrasonic Sensor: Detects obstacles.

* Wheeled Base: Allows movement if connected to motors and a motor driver.

* Rotating Platform: Rotates the upper structure using a suitable motor.

* Power Supply: Provides electrical energy to the system.

* Wireless Module: Enables remote control through a compatible device.

### 4\. Working Principle

* The user selects a ritual using a compatible mobile application or controller.

* The command reaches the microcontroller.

* The servo motor moves the robotic arm and aarti plate.

* The LED lamp lights up to simulate a flame.

* The speaker plays devotional chants.

* Sensors can detect obstacles if the appropriate hardware and programming are implemented.

* Manual control can be provided to stop or control the robot.

### 5\. Applications

* Educational robotics projects.

* Automation demonstrations.

* Ritual-support activities.

* Learning about sensors, motors and microcontrollers.

### 6\. Advantages

* Demonstrates practical engineering concepts.

* Automates selected repetitive movements.

* Combines movement, lighting and audio.

* Can be expanded with additional features.

### 7\. Limitations

* Requires a suitable power supply.

* Depends on proper construction and programming.

* Advanced features require additional hardware and testing.

### 8\. Future Scope

Future improvements may include voice control, autonomous navigation, improved obstacle detection and a mobile application.

### 9\. Conclusion

Poojari Bot demonstrates how robotics and automation can be applied to traditional ritual-support activities. It combines mechanical movement, electronic control, lighting and audio playback. Further development and testing are required to verify the complete system's functionality.

### 10\. Reference Videos

* Robotic arm: [https://www.youtube.com/results?search_query=Arduino+servo+motor+robotic+arm+tutorial](https://www.youtube.com/results?search_query=Arduino+servo+motor+robotic+arm+tutorial)

* Obstacle detection: [https://www.youtube.com/results?search_query=Arduino+ultrasonic+obstacle+avoiding+robot](https://www.youtube.com/results?search_query=Arduino+ultrasonic+obstacle+avoiding+robot)

* Bluetooth control: [https://www.youtube.com/results?search_query=Arduino+Bluetooth+controlled+robot](https://www.youtube.com/results?search_query=Arduino+Bluetooth+controlled+robot)

## EXPENSES

### Poojari Bot: Budget (approx.)

| Item                | ₹           |
|---------------------|-------------|
| MDF/Acrylic frame   | 300–500     |
| Arduino/ESP32       | 400–800     |
| Stepper + driver    | 700–1,000   |
| Mic module          | 300–500     |
| SD card module      | 150–300     |
| Battery 12V 7Ah     | 600–900     |
| Wheels (4)          | 200–400     |
| Wiring/switches     | 150–300     |
| Brass plate + lamp  | 300–600     |
| *Total*           | *3,700–5,000* |


# Activity1:

| # | Questions | Answers | Objective | Functions | Constraint |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | How does the bot hold and rotate the diya? | A detachable holder attached to a motor-driven arm holds and rotates the diya. |  | yes |  |
| **2** | Can I control the speed, direction, and number of rotations? | Yes. These can be programmed using the microcontroller. | yes |  |  |
| **3** | Does it move smoothly and stay stable while rotating? | Yes. A geared motor and stable base ensure smooth and stable rotation. | yes |  |  |
| **4** | How do I start, pause, and stop an aarti? | Push buttons provide Start, Pause, and Stop control. |  | yes |  |
| **5** | Can I control it with buttons, a remote, an app, or voice commands? | The prototype uses buttons; remote/app/voice can be added later. | yes |  |  |
| **6** | Can it perform aarti without playing audio? | Yes. The aarti motion works independently of audio. | yes |  |  |
| **7** | What is the maximum weight it can hold? | It can hold approximately 500 g–1 kg, depending on the design. |  |  | yes |
| **8** | How many songs can it play? | It can play preloaded aarti songs stored in memory. |  | yes |  |
| **9** | What is the size of it? | Approximately 30–40 cm tall and 20–30 cm wide. |  |  | yes |
| **10** | Is it rechargeable? | Using a rechargeable battery with USB/Type-C charging. | yes |  |  |
| **11** | Can it play songs when its offline? | Yes. Preloaded songs can play without internet. | yes |  |  |
| **12** | Can it indicate if there are any defaults(heating, weight load, distance)? | Yes. Sensors detect overload, overheating, and unsafe distance. |  | yes |  |
| **13** | Does it have an automatic shutdown? | Yes. It stops automatically after the cycle or during emergencies. |  | yes |  |
| **14** | Does it have have a bluetooth facility? | Yes, Bluetooth can be provided for audio control. | yes |  |  |
| **15** | How much is degree of rotation? | Up to 180° rotation for proper aarti movement. |  |  | yes |
| **16** | Can it ring a bell? | Yes, it can ring the bell automatically. |  | yes |  |
| **17** | Can its height or distance from the deity be adjusted? | Yes, the height and distance can be adjusted. | yes |  |  |
| **18** | Is it portable? | Yes, it is lightweight and portable. | yes |  |  |
| **19** | Is it budget friendly? | Yes, it is designed using low-cost components. |  |  | yes |
| **20** | What is the battery backup? | Approximately 2–3 hours, depending on usage. |  |  | yes |

---
# Problem Definition
## 1.Objectives
Design a Poojari Bot to automate the traditional aarti process, reduce human effort, and provide a safe, convenient, and reliable worship experience while preserving traditional practices.


## 2.Functions
Design a Poojari Bot that performs aarti plate rotation, diya lighting, bell ringing, and mantra playback, with speed control, start/pause/stop functions, and detachable plate handling.


## 3.Constraints
Design a Poojari Bot that is compact, lightweight, portable, rechargeable, and cost-effective, ensuring safe operation, stable rotation, proper spacing between the bell and aarti plate, and the use of easily available components.