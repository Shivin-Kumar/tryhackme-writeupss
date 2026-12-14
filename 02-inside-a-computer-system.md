# Inside a Computer System — TryHackMe

**Date Completed:** December 14, 2026  
**Focus Area:** Computer Fundamentals / Hardware Architecture

## 1. Core Hardware Components
* **Motherboard:** The main circuit board that connects every hardware component together and allows them to communicate and receive power.
* **CPU (Central Processing Unit):** The "brain" of the computer that executes instructions from software using the fetch-decode-execute cycle.
* **RAM (Random Access Memory):** Fast, temporary (volatile) memory that stores active programs and data while the computer is running; everything in RAM is wiped when power is turned off.
* **Storage (SSD / HDD):** Permanent (non-volatile) storage where the operating system, applications, and files are saved long-term even when powered off.
* **PSU (Power Supply Unit):** Converts electricity from the wall outlet into the specific voltages needed by the computer's internal parts.
* **GPU (Graphics Processing Unit):** Handles rendering images, video, and heavy parallel calculations.

## 2. How Everything Works Together
* **Boot Process:** When powered on, firmware (BIOS/UEFI) checks the hardware, loads the operating system from permanent storage (SSD/HDD) into fast memory (RAM), and the CPU begins executing instructions.
* **Buses & Ports:** Internal data pathways (buses) move data between the CPU, RAM, and storage, while external ports (USB, Ethernet, HDMI) connect outside devices.

## 3. Why This Matters for Cybersecurity
* **Memory Forensics:** Malware often hides in **RAM** to avoid leaving files on the hard drive, making memory analysis critical during incident response.
* **Firmware & Hardware Security:** Understanding how the motherboard, BIOS/UEFI, and storage interact helps defenders spot low-level persistence mechanisms and secure systems from the ground up.

## 4. Key Takeaway
Understanding the difference between temporary memory (RAM) and permanent storage (SSD/HDD)—and how the CPU processes instructions between them—is the foundation for understanding how both software and malware run on a system.
