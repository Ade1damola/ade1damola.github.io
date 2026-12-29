---
layout: page
title: Smart Gate Access Control
description: Number plate recognition with dual-path driver verification.
importance: 1
category: research
---

My final-year project, _A Smart Gate Vehicle Access Control System Using Automatic Number Plate Recognition and Dual-Path Driver Verification_, supervised by Professor O.S. Asaolu at the University of Lagos.

The system pairs Automatic Number Plate Recognition (ANPR) with a second driver-verification step (fingerprint or keypad PIN), so a plate match alone is not enough to open the gate.

- Developed the ANPR pipeline on a Raspberry Pi Zero 2W, covering image capture, plate localisation and character recognition on low-power embedded hardware.
- Integrated an ESP32 with an A608 fingerprint sensor, 4×4 keypad, OLED display, buzzer and SG90 servo for verification, user feedback and gate actuation.
- Simulated and tested the ESP32 logic in Wokwi before hardware integration, which reduced debugging time on the physical build.
- Structured the system as a decision flow with defined outcomes for plate match and verification pass and fail states, documented with flow diagrams.
