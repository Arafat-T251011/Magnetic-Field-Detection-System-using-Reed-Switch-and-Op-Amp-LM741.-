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

---

## Project Video (YouTube)
* [Click here to watch the project on YouTube](https://youtu.be/3FXlMVWGbrg?si=Uf-x08LQdkXDPtkN)

---

## Theory

The LM741 op-amp is used here in **open-loop comparator mode** (no feedback). The reference voltage at the non-inverting input (Pin 3) is compared with the signal voltage at the inverting input (Pin 2), which is controlled by the reed switch. The output (Pin 6) saturates to the positive or negative rail depending on which input is higher. The four theoretical equations of the circuit are given below.

### Equation 1: Reference Voltage (V<sub>ref</sub>) at Pin 3
A voltage divider made of R1 = R2 = 10 kΩ sets a constant threshold of 4.50 V at the non-inverting input.

![Theoretical Equation 1 - Reference Voltage](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20Referance%20voltage.jpeg?raw=true)
* [View Equation 1 Image Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20Referance%20voltage.jpeg)

### Equation 2: Input Voltage (V<sub>in</sub>) at Pin 2
The reed switch and pull-down resistor R3 = 10 kΩ decide the voltage at the inverting input: 0 V when the switch is open (no magnet) and 9 V when it is closed (magnet near).

![Theoretical Equation 2 - Input Voltage](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20input%20Voltage.jpeg?raw=true)
* [View Equation 2 Image Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20input%20Voltage.jpeg)

### Equation 3: Op-Amp Comparator Output (V<sub>out</sub>) at Pin 6
Because the open-loop gain is very large, the output saturates to +V<sub>sat</sub> when V<sub>in</sub> < V<sub>ref</sub> and to -V<sub>sat</sub> when V<sub>in</sub> > V<sub>ref</sub>.

![Theoretical Equation 3 - Comparator Output](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20Op-AMP%20Comparator%20OUTPUT.jpeg?raw=true)
* [View Equation 3 Image Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20Op-AMP%20Comparator%20OUTPUT.jpeg)

### Equation 4: LED Current (I<sub>LED</sub>)
The 220 Ω resistor limits the LED current to about 24.5 mA, which is within the safe limit of a 5 mm LED.

![Theoretical Equation 4 - LED Current](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20LED%20Current%20Calculation%20.jpeg?raw=true)
* [View Equation 4 Image Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Theoretical%20Equation%20LED%20Current%20Calculation%20.jpeg)

---

## Proteus Simulation and Node Voltage

The node voltages were measured using **Proteus 8 Simulation**.

* **Proteus Simulation File:** [Analog Project Proposal Simulation (Node V).pdsprj](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Analog%20Project%20Proposal%20Simulation%20%28Node%20V%29.pdsprj)

### Simulation Figures

#### Figure 1: Node & other important voltages (Reed Switch Open, No Magnet)
![Proteus Simulation - Reed Switch Open](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20voltage%20when%20reed%20switch%20is%20open.png?raw=true)
* [View Figure 1 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20voltage%20when%20reed%20switch%20is%20open.png)

#### Figure 2: Node & other important voltages (Reed Switch Closed, Magnet Near)
![Proteus Simulation - Reed Switch Closed](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20Voltage%20when%20reed%20switch%20is%20closed.png?raw=true)
* [View Figure 2 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/Node%20Voltage%20when%20reed%20switch%20is%20closed.png)

### Case 1: When the Reed Switch is Open (No Magnet)
* **Supply Voltage:** +9.00 V
* **Reference Voltage (Pin 3):** +4.45 V
* **Input Signal Voltage (Pin 2):** 0.00 V
* **Pin 4 Voltage (-Vcc):** -9.00 V
* **Pin 7 Voltage (+Vcc):** +9.00 V
* **Pin 6 Output Voltage:** +8.03 V

### Case 2: When the Reed Switch is Close (Magnet Near)
* **Supply Voltage:** +8.99 V
* **Reference Voltage (Pin 3):** +4.54 V
* **Input Signal Voltage (Pin 2):** +8.99 V
* **Pin 4 Voltage (-Vcc):** -9.00 V
* **Pin 7 Voltage (+Vcc):** +9.00 V
* **Pin 6 Output Voltage:** -8.03 V

---

## Hardware Implementation

### Description:
* First, power is supplied to the breadboard using a **9V battery**.
* The **LM741 Op-Amp IC** is placed on the breadboard, and proper connections are made to its pins (such as Pin 7 to +Vcc and Pin 4 to Ground / -Vcc).
* The **reed switch** and **resistors** form an input/voltage divider circuit connected to the input of the op-amp.
* The output pin of the op-amp (**Pin 6**) is connected to an **LED** and a **buzzer** through a current-limiting resistor (220 Ω).

### Hardware Photographs & Demonstration:

#### 1. Output State (When Reed Switch is Closed & LED is ON)
![Output State - LED ON](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210630.jpg?raw=true)
* [View Image 1 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210630.jpg)

#### 2. Hardware Diagram of the Project
![Hardware Diagram](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210842.jpg?raw=true)
* [View Image 2 Link](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/IMG_20261112_210842.jpg)

#### 3. Project Working Video
* [Click here to watch the Project Video (GitHub)](https://github.com/Arafat-T251011/Magnetic-Field-Detection-System-using-Reed-Switch-and-Op-Amp-LM741.-/blob/main/VID_20261104_181651.mp4)
* [Watch on YouTube](https://youtu.be/3FXlMVWGbrg?si=Uf-x08LQdkXDPtkN)

---

## Experimental Results

### Description:
* **Condition 1 (When the magnet is far away):** When no magnet is brought near the reed switch, the switch remains **OPEN**. Consequently, the op-amp output is low, the LED stays off, and the buzzer does not sound.
* **Condition 2 (When the magnet is brought close):** When a magnet is brought close to the reed switch, the magnetic field causes the switch contacts to **CLOSE**. The input voltage to the op-amp changes, making the output high. As a result, the LED turns **ON** and the buzzer starts beeping.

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
| 4 | Carbon Film Resistor | 220 Ω | 1 | 2 |
| 5 | Carbon Film Resistors | 10 kΩ | 3 | 3 |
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

---

### Submitted By:
* **Name:** Nesar Ahammad Arafat
* **ID No:** T251011
* **Semester:** 4th
* **Section:** A
* **Department:** ETE
