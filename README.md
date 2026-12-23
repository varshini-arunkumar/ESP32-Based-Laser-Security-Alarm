# ESP32-Based-Laser-Security-Alarm
An ESP32-based smart intrusion detection system using laser beam interruption, photodiode sensing, threshold-based signal processing, audible alarms and NTP-based event timestamping. Developed collaboratively as a college Physics project at VIT Chennai.
# ESP32-Based Laser Security Alarm

## Project Overview

An ESP32-based smart security alarm that detects
intrusions through laser beam interruption using
a photodiode.

The system continuously monitors the received light
intensity, processes the sensor signal using an ESP32,
and activates an audible alarm when the laser beam
is interrupted.

It also incorporates Wi-Fi-enabled NTP timestamping
to record intrusion events.

This project was collaboratively developed as part
of our Engineering Physics coursework at VIT Chennai.

## Project Details

- Institution: VIT Chennai
- Department: Electronics and Communication Engineering
- Academic Year: 2026–27
- Project Type: College Physics Team Project
- Domain: Embedded Systems, Semiconductor Physics and IoT
- Platform: ESP32
- Programming Environment: Arduino IDE

## Problem Statement

Conventional security systems can be expensive or
complicated to install in small spaces.

This project explores an affordable, compact and
expandable intrusion detection system based on
light-beam interruption and semiconductor sensing.

## Objectives

- Detect unauthorized entry using laser beam interruption.
- Understand the practical operation of a photodiode.
- Interface an optical sensor with an ESP32.
- Implement threshold-based intrusion detection.
- Generate an audible alarm upon detection.
- Record intrusion events using NTP-based timestamps.
- Explore IoT-enabled security applications.

## Key Features

- Laser-based intrusion detection
- Photodiode-based optical sensing
- Real-time sensor monitoring
- Threshold-based signal processing
- Automatic buzzer activation
- Wi-Fi connectivity
- NTP-based event timestamping
- Compact hardware prototype
- Expandable IoT architecture

## Components Used

| Component | Purpose |
|-----------|---------|
| ESP32 | Sensor processing and system control |
| Photodiode | Light detection |
| Laser Source | Creates the detection beam |
| Buzzer | Audible intrusion alert |
| Resistors | Signal conditioning and current control |
| Breadboard | Hardware prototyping |
| Jumper Wires | Electrical connections |
| USB Power Supply | Powers the ESP32 |

## Physics Behind the Project

The photodiode is a semiconductor p-n junction device
that converts incident light into electrical current.

When photons with sufficient energy are absorbed,
electron-hole pairs are generated.

The photon energy is given by:

E = hc / lambda

For electron-hole pair generation:

E >= Eg

The total photodiode current is:

I = I_dark + I_ph

Where:

- I_dark: Dark current
- I_ph: Photocurrent

When the laser beam is interrupted, the photocurrent
decreases, resulting in a change in the electrical
signal measured by the ESP32.

This demonstrates the practical application of
semiconductor physics and the photoelectric
properties of a photodiode.

## Working Principle

1. The laser source directs a beam towards the photodiode.
2. The photodiode converts received light into an
   electrical signal.
3. The ESP32 continuously reads the sensor signal.
4. The measured value is compared with a predefined
   threshold.
5. When an object interrupts the beam, the sensor
   reading changes.
6. The ESP32 detects the intrusion and activates
   the buzzer.
7. NTP-based date and time information is used
   to timestamp the intrusion event.
8. The system continues monitoring the protected area.

## System Architecture

Laser Source
     |
     v
Photodiode
     |
     v
Signal Conditioning Circuit
     |
     v
ESP32 Microcontroller
     |
     +----> Buzzer Alarm
     |
     +----> Wi-Fi / NTP Timestamping

## Circuit Diagram and Hardware Prototype
<img width="1774" height="887" alt="image" src="https://github.com/user-attachments/assets/a52ed84b-7306-4004-b3af-a3b818abc8bf" />

## Results and Observations

| Operating Condition | System Response |
|---------------------|-----------------|
| Laser beam uninterrupted | Normal monitoring |
| Laser beam interrupted | Intrusion detected |
| Intrusion detected | Buzzer activated |
| Wi-Fi and NTP available | Event timestamping |

The prototype demonstrated successful light-beam
interruption detection and audible alarm activation.

NTP-based timestamping was implemented to support
intrusion event recording.

## Applications

- Home security
- Laboratory access monitoring
- Restricted area protection
- Doorway and window monitoring
- Small storage space security
- Educational semiconductor experiments

## Advantages

- Low-cost implementation
- Compact hardware design
- Contactless detection
- Automatic alarm activation
- Wireless connectivity
- Expandable security architecture

## Limitations

- Requires accurate laser and photodiode alignment.
- Ambient lighting may affect sensor readings.
- Requires appropriate threshold calibration.
- NTP synchronization requires network connectivity.
- Mobile notifications are not currently implemented.

## Future Enhancements

- MQTT-based intrusion notifications
- Mobile application integration
- Remote monitoring and control
- Cloud-based intrusion event logging
- Arming and disarming functionality
- Battery backup
- Improved ambient light immunity
- PCB-based implementation
- Multiple-zone intrusion detection

## Technical Skills

- ESP32 programming
- Embedded systems
- Photodiode interfacing
- Semiconductor devices
- Analog-to-digital conversion
- Threshold-based signal processing
- Circuit design
- Hardware prototyping
- Wi-Fi communication
- Network Time Protocol (NTP)
- Hardware debugging
- Technical documentation
- Team collaboration

## Demonstration

Add the working prototype demonstration video here.

## Team Project

Developed collaboratively as part of our Engineering
Physics coursework at VIT Chennai.

### Contributors

- Varshini Arunkumar
- Add other team members 

## References

1. D. A. Neamen, Semiconductor Physics and Devices:
   Basic Principles, 4th Edition, McGraw-Hill, 2012.

2. S. M. Sze and K. K. Ng, Physics of Semiconductor
   Devices, 3rd Edition, Wiley, 2007.

3. Espressif Systems, ESP32 Series Datasheet.

4. Smart Photodiode Security Alarm, Team Project
   Presentation, VIT Chennai, 2026.
