# 3D Printed Desktop Robotic Arm

A compact, 3D printed robotic arm designed in Fusion 360 and driven by an ESP32 and three 28BYJ-48 stepper motors. It was built as a learning project to get hands-on experience with mechanical design, from the first CAD sketch through printing, assembly, and motion testing.

> **Status:** Complete. This repo is a portfolio record of the design and what I learned building it.

---

## Project Overview

The goal was to design and build a custom, modular robotic arm that can reach and manipulate small objects on a desk. I designed every structural part myself and made all of them on an FDM 3D printer.

I also wanted to take a design all the way through the process: CAD, printing, fitting the parts together, wiring, and getting the arm to move. Most of the learning happened in the gap between what looked right in CAD and what actually worked once printed.

---

## Key Features

- **Fully custom 3D printed structure.** I designed all structural parts in Fusion 360 and printed them with FDM.
- **Three stepper-driven axes.** Three 28BYJ-48 stepper motors drive the arm.
- **ESP32 control.** An ESP32 microcontroller handles motor control.
- **Modular end effector mount.** The end of the arm has a standard mounting interface, so different tools (a gripper, a magnet, a pen holder, and so on) can be designed and swapped in without redesigning the arm.

---

## Design Overview

| Category        | Details                                   |
|-----------------|-------------------------------------------|
| Actuation       | 3× 28BYJ-48 stepper motors                |
| Control         | ESP32 microcontroller                     |
| CAD             | Autodesk Fusion 360                       |
| Manufacturing   | FDM 3D printing                           |
| End Effector    | Modular mount for interchangeable tools   |

### Modular End Effector Mount

I made the end effector a separate, swappable module instead of building one fixed gripper into the arm. This has several advantages:

- New tools can be designed against one fixed interface.
- A broken or redesigned tool only means reprinting one small part.
- The arm can be reused for different tasks.

---

## What I Learned

### CAD (Fusion 360)
- Building parametric models so dimensions can be changed without rebuilding parts
- Designing multi-part assemblies and checking how the parts fit and move together
- Designing parts with printing in mind: orientation, overhangs, and supports

### Tolerances
- Printed parts don't come out at their exact CAD dimensions, so holes, pegs, and motor mounts need clearance
- Telling apart press fits, slip fits, and loose fits, and designing for each on purpose
- Printing small test pieces to dial in fits before printing large parts

### Mechanical Movement
- How joint layout and link lengths set the arm's reach and range of motion
- How load and leverage affect the motors, especially at full extension
- Working within the low torque of small stepper motors, and how part weight and arm length affect what the arm can lift

---

## Project Media

**Full Assembly**

<img width="604" height="709" alt="FullAssembly" src="https://github.com/user-attachments/assets/4a3af190-ba30-4dce-964b-b09683d6fb80" />

**Base**

<img width="682" height="590" alt="BaseRobotArm" src="https://github.com/user-attachments/assets/faad24b7-3fbd-4868-bc5e-35503dea5c9f" />

**Base Rotator**

<img width="706" height="672" alt="BaseRotatorRobotArm" src="https://github.com/user-attachments/assets/bc936160-cced-4388-a81d-046404f2de63" />

---

## Possible Future Improvements

- Design additional end effectors (gripper, suction cup, electromagnet)
- Add limit switches for automatic homing
- Use higher-torque motors for more payload and reach

---
