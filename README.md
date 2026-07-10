# 🐾 RoboDog Mechanical Design

This project is a simple 3D mechanical design and report for a 4-legged robot dog. I designed this robot using Tinkercad during the Smart Methods Summer Training in July 2026.

---

## 🔗 Interactive 3D Model View

How to see the design: You can check my full 3D design and rotate or zoom the model by clicking the link below:

https://www.tinkercad.com/things/fRYj4cMWEo3-robodog-mechanical-design

---

## 📐 Robot Specifications

### 1. Robot Body (Chassis)
The body is a simple rectangular box shape. It has enough space inside to hold the controller board like Arduino and the battery. In the front part, there is a special place to put an Ultrasonic sensor so the robot can see obstacles and stop before hitting them.

<img width="2388" height="1501" alt="IMG_5322" src="https://github.com/user-attachments/assets/a6d49e7a-e2e2-4307-b6e0-4346ba3a5e41" />



### 2. Legs and Joints (Degrees of Freedom)
The robot has 4 legs, and every leg is divided into two parts just like a real animal:
- Upper Leg (Thigh): Connected to the main body at the hip joint.
- Lower Leg (Shank): Connected to the upper leg at the knee joint, with a round foot at the bottom for better balance.

<img width="2388" height="1486" alt="IMG_5323" src="https://github.com/user-attachments/assets/2263eca7-40b0-4167-b5aa-35d2ce5812bf" />


Each leg moves using 2 servo motors, one for the hip and one for the knee. So the total joints for the robot are 8.

<img width="2388" height="1481" alt="IMG_5321" src="https://github.com/user-attachments/assets/13804396-d1b3-4eef-a4d2-de8b0e2c7086" />


---

## ⚡ Motors and Torque Analysis

I chose the MG996R Servo Motor because it has strong metal gears that do not break easily when the robot walks.

### Simple Torque Calculation
To make sure the robot can stand up without falling, we calculate the worst-case weight on the leg when it is fully extended.

Formula: Torque = Force x Distance

Where:
- Force = The weight on one leg.
- Distance = The total length of the leg (about 0.15 meters).

If the total weight of the robot is 1.2 kg, when it walks, the weight is shared between at least two legs (0.6 kg on each leg).

- Force = 0.6 kg x 9.81 = 5.88 N
- Distance = 0.15 meters
- Torque = 5.88 x 0.15 = 0.88 N.m (which is about 9 kg.cm)

Result: The MG996R motor can give up to 11 kg.cm of torque. Since our design needs only 9 kg.cm, these motors are strong enough and safe for the robot.

---

## 🚶‍♂️ How the Robot Walks

The robot uses a Static Crawl Gait to walk. This means the robot moves only one leg at a time, while keeping the other three legs firmly on the ground to form a stable triangle. This keeps the robot balanced and stops it from falling down while moving slowly.

---

## 🛠️ Main Problems and Solutions

| Problem | My Solution |
| :--- | :--- |
| Plastic gears break under weight | I used MG996R motors because they have strong metal gears. |
| The robot might slip on smooth floors | We can add small rubber pieces to the bottom of the feet for better grip. |

---

## 📂 Project Files
- RoboDog-Mechanical-Design.stl: The main 3D CAD design file.
- README.md: This file containing my report and project details.

---

## 👥 Designed By
- Name: Eng. Fajr Aldajani (Eng.Fajr)
- Training: Smart Methods Summer Training (July 2026)
- Project Status: Completed Successfully!
