# Magnetic Field Detection System Using LM741 Op-Amp

**International Islamic University Chittagong (IIUC)**  
**Department of Electronic and Telecommunication Engineering (ETE)**

---

### Course & Project Details
* **Course Code:** ETE-2342
* **Course Title:** Analog Electronics Sessional
* **Project Name:** Magnetic Field Detection System Using LM741 Op-Amp
* **Date of Submission:** 01.12.2026

### Submitted To:
* **Engr. Showkot Hosen**  
  Adjunct Lecturer, Department of ETE, IIUC
* **Teacher Assistant:** Ali Kaisar

### Submitted By:
* **Name:** Nesar Ahammad Arafat
* **ID No:** T251011
* **Semester:** 4th
* **Section:** A
* **Department:** ETE

---

## Hardware Implementation

### Description:
* First, power is supplied to the breadboard using a **9V battery**.
* The **LM741 Op-Amp IC** is placed on the breadboard, and proper connections are made to its pins (such as Pin 7 to $+V_{cc}$ and Pin 4 to Ground $-V_{cc}$).
* The **reed switch** and **resistors** form an input/voltage divider circuit connected to the input of the op-amp.
* The output pin of the op-amp (**Pin 6**) is connected to an **LED** and a **buzzer** through a current-limiting resistor ($220\Omega$).

### Hardware Photographs & Demonstration:

#### 1. Output State (When Reed Switch is Closed & LED is ON)
![Output State - LED ON](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210630.jpg?raw=true)
* [View Image 1 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210630.jpg)

#### 2. Hardware Diagram of the Project
![Hardware Diagram](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210842.jpg?raw=true)
* [View Image 2 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210842.jpg)

#### 3. Project Working Video
* [Click here to watch the Project Video](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/VID_20261104_181651.mp4)

---

## Experimental Results

### Description:
* **Condition 1 (When the magnet is far away):** When no magnet is brought near the reed switch, the switch remains **OPEN**. Consequently, the op-amp output is low, the LED stays off, and the buzzer does not sound.
* **Condition 2 (When the magnet is brought close):** When a magnet is brought close to the reed switch, the magnetic field causes the switch contacts to **CLOSE**. The input voltage to the op-amp changes, making the output high. As a result, the LED turns **ON** and the buzzer starts beeping.

---

## Proteus Simulation and Node Voltage

The node voltages measured using **Proteus Simulation**:

### Simulation Figures

#### Figure 1: Node & other important voltages (Reed Switch Open, No Magnet)
![Proteus Simulation - Reed Switch Open](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20voltage%20when%20reed%20switch%20is%20open.png?raw=true)
* [View Figure 1 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20voltage%20when%20reed%20switch%20is%20open.png)

#### Figure 2: Node & other important voltages (Reed Switch Closed, Magnet Near)
![Proteus Simulation - Reed Switch Closed](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20Voltage%20when%20reed%20switch%20is%20closed.png?raw=true)
* [View Figure 2 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20Voltage%20when%20reed%20switch%20is%20closed.png)

### Case 1: When the Reed Switch is Open (No Magnet)
* **Supply Voltage:** $+9.00\text{ V}$
* **Reference Voltage (Pin 3):** $+4.45\text{ V}$
* **Input Signal Voltage (Pin 2):** $0.00\text{ V}$
* **Pin 4 Voltage ($-V_{cc}$):** $-9.00\text{ V}$
* **Pin 7 Voltage ($+V_{cc}$):** $+9.00\text{ V}$
* **Pin 6 Output Voltage:** $+8.03\text{ V}$

### Case 2: When the Reed Switch is Close (Magnet Near)
* **Supply Voltage:** $+8.99\text{ V}$
* **Reference Voltage (Pin 3):** $+4.54\text{ V}$
* **Input Signal Voltage (Pin 2):** $+8.99\text{ V}$
* **Pin 4 Voltage ($-V_{cc}$):** $-9.00\text{ V}$
* **Pin 7 Voltage ($+V_{cc}$):** $+9.00\text{ V}$
* **Pin 6 Output Voltage:** $-8.03\text{ V}$

---

## Project Limitations
* **Short Range:** The magnet must be brought very close to the reed switch to trigger it, because it does not work from a distance.
* **Battery Dependency:** It relies on a 9V battery, so if the battery drains, the circuit stops working.

---

## Actual Cost Analysis

| Item No | Component Description | Specification | Quantity | Estimated Unit Cost (BDT) |
| :--- | :--- | :--- | :---: | :---: |
| 1 | OP-AMP IC | LM741 DIP-8 | 1 | 30 |
| 2 | Magnetic Sensor | Reed Switch | 1 | 20 |
| 3 | Light Emitting Diode | 5mm Green LED | 1 | 5 |
| 4 | Carbon Film Resistor | $220\Omega$ | 1 | 2 |
| 5 | Carbon Film Resistors | $10\text{k}\Omega$ | 3 | 3 |
| 6 | Power Source | 9V Battery | 1 | 75 |
| 7 | Battery Connector | Battery Snap Clip | 1 | 15 |
| 8 | Breadboard | Solderless | 1 | 150 |
| 9 | Jumper Wires | Hook Up Wires | 1 set | 70 |
| 10 | Testing Magnet | Any type of Magnet | 1 | 30 |
| 11 | Buzzer | 5V Active Buzzer | 1 | 20 |
| **Total** | | | | **420 TK** |

---

## Conclusion
A functional Magnetic Field Detector was successfully built using purely analog components (**LM741 Op-Amp**) without any microcontroller. It reliably detects the presence of a magnetic field and triggers an LED and buzzer indicator. This project provided a practical understanding of op-amp comparator modes and sensor interfacing.
