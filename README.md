# 🐾 RoboDog Mechanical Design

![CAD Design](https://img.shields.io/badge/Design-Tinkercad-blue?style=flat-square&logo=autodesk)
![Robotics](https://img.shields.io/badge/Domain-Quadruped%20Robotics-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

A 3D mechanical design and simulation report for a 4-legged (quadruped) robot dog. Designed and modeled using **Tinkercad** as part of the **Smart Methods Summer Training (July 2026)**.

---

## 🔗 Interactive 3D Model View

Explore the complete 3D mechanical assembly, rotate, and zoom into the model components:

👉🏻 **[View Interactive 3D Design on Tinkercad](https://www.tinkercad.com/things/fRYj4cMWEo3-robodog-mechanical-design)**


<img width="1498" height="941" alt="IMG_7394" src="https://github.com/user-attachments/assets/19297d7b-88e7-4b9e-9b43-51c2e422e063" />


---

## 📐 Robot Specifications & Kinematics

### 1. Robot Chassis (Body)
* **Structure:** Enclosed rectangular frame acting as the main structural support in the CAD model.
* **Internal Layout:** Designed with sufficient internal volume to accommodate space for an **Arduino Uno/Nano** board and power supply placement.
* **Sensor Integration:** Front-facing mounting bracket specifically dimensioned for an **Ultrasonic Distance Sensor (HC-SR04)** for virtual obstacle detection.


<img width="1500" height="931" alt="IMG_7396" src="https://github.com/user-attachments/assets/55b16dff-3427-4ede-b0c3-94f44037a28a" />


### 2. Leg Architecture & Degrees of Freedom (DOF)
The robot utilizes a **4-leg quadruped structure**, modeled after natural quadruped kinematics:
* **Upper Leg (Thigh):** Connected to the main body via a hip joint (1 DOF).
* **Lower Leg (Shank):** Connected to the upper leg via a knee joint (1 DOF).
* **Foot Design:** Curved base modeled to optimize virtual contact geometry during motion.
* **Total Degrees of Freedom:** $8\text{ Joints } (4 \text{ legs} \times 2 \text{ High-Torque Servos per leg})$.


<img width="1502" height="936" alt="IMG_7395" src="https://github.com/user-attachments/assets/c8bba990-8733-4998-a4de-0a589638e72b" />


---

## ⚡ Actuators & Theoretical Torque Analysis

### Motor Selection Criteria
Selected **MG996R Metal-Gear Servo Motors** in the design specification to meet the theoretical torque demands and ensure long-term mechanical reliability.

### Static Torque Calculation
To verify that the chosen motor specifications can support the structure in a static horizontal posture, theoretical torque was calculated as follows:

$$\text{Torque } (\tau) = \text{Force } (F) \times \text{Perpendicular Distance } (d)$$

Where:
* Estimated Total Mass ($m$) = $1.2\text{ kg}$
* Static Load per Leg (2-leg support phase) = $\frac{1.2\text{ kg}}{2} = 0.6\text{ kg}$
* Acceleration due to gravity ($g$) = $9.81\text{ m/s}^2$
* Leg Moment Arm ($d$) = $0.15\text{ m}$

$$\text{Force } (F) = 0.6\text{ kg} \times 9.81\text{ m/s}^2 = 5.88\text{ N}$$
$$\text{Required Torque } (\tau) = 5.88\text{ N} \times 0.15\text{ m} = 0.882\text{ N}\cdot\text{m} \approx 9\text{ kg}\cdot\text{cm}$$

> **Design Verification:** The MG996R motor provides up to $11\text{ kg}\cdot\text{cm}$ of stall torque. Since the calculated requirement is $9\text{ kg}\cdot\text{cm}$, the motor choice is theoretically validated for this mechanical design.

---

## 🚶🏻‍♀️ Gait Strategy (Locomotion Concept)

The design models a **Static Crawl Gait** logic:
* **Sequence:** One leg moves at a time while three legs remain anchored to form a stable support triangle.
* **Center of Mass (CoM):** Arranged to keep the CoM projection within the support polygon to maintain equilibrium.

---

## 🛠🏻 Design Considerations & Potential Solutions

| Theoretical Challenge | Design Risk | Proposed Engineering Solution |
| :--- | :--- | :--- |
| **High Joint Stress** | Gear wear under dynamic loading. | Specified **MG996R metal-gear servos** instead of plastic-gear alternatives. |
| **Virtual Foot Traction** | Potential slipping in real-world surface conditions. | Included recommendations for adding high-grip rubber pads to foot bases. |
| **Balance Control** | Mass displacement during single-leg lift. | Positioned internal battery compartment at the geometric center of the chassis. |

---

## 📁 Repository Structure

```text
.
├── RoboDog-Mechanical-Design.stl   # Master 3D CAD Assembly File
└── README.md                       # Technical Documentation & Engineering Report

```
---

## 🌸 Lead Engineer Info

* 👩🏻‍💻 **Designer:** Eng. Fajr Aldajani
* 🎓 **Context:** Smart Methods Summer Training Program (July 2026)
* 🏅 **Project Status:** Completed & Validated ✨

