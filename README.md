Smart Botanix: Technical Documentation

1\. Project Overview \& Abstract

Project Name: Smart Botanix

System Type: Autonomous Environmental Monitoring and Actuation System

Core Architecture: ESP32 Microcontroller

Abstract:

Smart Botanix is an automated, closed-loop plant care system designed to monitor critical environmental metrics and autonomously manage irrigation and lighting. Utilizing an ESP32 microcontroller as the central processing unit, the system ingests real-time data from localized sensors (DHT11, analog soil moisture, and LDR). By processing this telemetry against hardcoded environmental thresholds, the system triggers active-low relays to drive a water pump and artificial grow lights, ensuring optimal botanical health without requiring human intervention.

Key Features:

&#x20;\* Autonomous Irrigation: Prevents under-watering and over-watering by triggering a water pump strictly between 25% (dry) and 80% (wet) soil moisture thresholds.

&#x20;\* Reactive Illumination: Supplements natural light by activating a high-power grow light when ambient lux levels drop below the required threshold.

&#x20;\* Real-Time Local Diagnostics: Features a 16x2 I2C LCD that cycles through real-time telemetry (Temperature, Humidity, Moisture %, and Light Status) alongside actuator states.

&#x20;\* Fail-Safe Actuation: Hardware relies on active-low logic for relays, ensuring stable states during boot and power-cycling.

2\. Hardware Architecture \& Wiring

The system utilizes an ESP32 microcontroller to process environmental data and trigger actuators via a 2-channel relay module. Both relays operate on an active-low configuration.

| Component | ESP32 Pin | Details |

|---|---|---|

| DHT11 Sensor | GPIO 14 | Measures ambient temperature and humidity. |

| Soil Moisture Sensor | GPIO 34 | Analog input. Raw values (0-4095) are mapped to 0-100%. |

| LDR Sensor | GPIO 33 | Digital input. Outputs 0 when dark. |

| Motor Relay (Water Pump) | GPIO 26 | Active LOW. Controls the water pump. |

| Light Relay (Grow Light) | GPIO 27 | Active LOW. Controls the artificial grow light. |

| 16x2 I2C LCD | SDA (21), SCL (22) | I2C Address: 0x27. Displays local system status. |

3\. Physical Assembly Guide

Prerequisites \& Tools

&#x20;\* ESP32 Development Board

&#x20;\* Breadboard and Assorted Jumper Wires

&#x20;\* Micro-USB or USB-C cable (for ESP32 power and programming)

&#x20;\* External Power Supply for actuators (e.g., 5V or 12V adapter)

&#x20;\* Small flathead screwdriver (for relay terminals)

Phase 1: Power Distribution

&#x20;\* Mount the ESP32: Place the ESP32 firmly onto the breadboard, straddling the center divider.

&#x20;\* Establish the Ground Rail: Connect a GND pin from the ESP32 to the blue (negative) rail on the breadboard.

&#x20;\* Establish the 3.3V Rail: Connect the 3V3 pin from the ESP32 to the red (positive) rail on one side of the breadboard (for 3.3V logic sensors).

&#x20;\* Establish the 5V Rail (VIN): Connect the VIN (or 5V) pin from the ESP32 to the red (positive) rail on the opposite side (for the Relay module and LCD).

Phase 2: Sensor Wiring (Inputs)

&#x20;\* DHT11: VCC to 3.3V rail, GND to Ground rail, DATA to GPIO 14.

&#x20;\* Soil Moisture: VCC to 3.3V rail, GND to Ground rail, A0 to GPIO 34.

&#x20;\* LDR Module: VCC to 3.3V rail, GND to Ground rail, D0 to GPIO 33. (Note: Tune the onboard potentiometer to set the exact darkness threshold).

Phase 3: Display \& Relay Wiring (Outputs)

&#x20;\* 16x2 I2C LCD: VCC to 5V rail, GND to Ground rail, SDA to GPIO 21, SCL to GPIO 22.

&#x20;\* 2-Channel Relay Module: VCC to 5V rail, GND to Ground rail, IN1 (Motor) to GPIO 26, IN2 (Light) to GPIO 27.

Phase 4: Actuator Wiring (High-Current Load Side)

IMPORTANT: Ensure external power supplies are completely unplugged before wiring relays.

&#x20;\* Water Pump: Cut the positive wire of the pump's power supply. Insert one end into the COM terminal of Relay 1, and the other into the NO terminal. Connect the negative wire directly to the pump.

&#x20;\* Grow Light: Cut the positive wire of the light's power supply. Insert one end into the COM terminal of Relay 2, and the other into the NO terminal. Connect the negative wire directly to the light.

4\. Software \& Automated Control Logic

Dependencies

To compile this integrated system, the following Arduino IDE libraries are required:

&#x20;\* WiFi.h (If network features are re-enabled in the future)

&#x20;\* Wire.h: For I2C communication.

&#x20;\* LiquidCrystal\_I2C.h: To drive the 16x2 LCD interface.

&#x20;\* DHT.h: For reading the DHT11 temperature and humidity sensor.

Automated Logic

The system operates autonomously based on predefined environmental thresholds:

&#x20;\* Smart Irrigation (Soil Moisture):

&#x20;  \* The pump turns ON automatically when moisture drops below 25% (Dry).

&#x20;  \* The pump turns OFF automatically when moisture exceeds 80% (Wet).

&#x20;\* Smart Lighting (LDR):

&#x20;  \* The grow light turns ON automatically when the sensor detects a dark environment (digital read equals 0).

&#x20;  \* The grow light turns OFF when ambient brightness is sufficient.

5\. Local User Interface (LCD)

The 16x2 LCD rotates through five informational screens, updating every 2 seconds to provide a comprehensive local readout:

&#x20;\* Page 0: Temperature (°C) and Humidity (%).

&#x20;\* Page 1: Soil Moisture (%) and Water Motor Status (ON/OFF).

&#x20;\* Page 2: Light Level (Dark/Bright) and Grow Light Relay Status (ON/OFF).

&#x20;\* Page 3: Condensed view of Moisture, Light, Temperature, and Humidity.

&#x20;\* Page 4: Overall Actuator Status (Motor ON/OFF, Light ON/OFF).

6\. Hardware Troubleshooting Guide

A. Display (16x2 LCD) Issues

&#x20;\* Symptom: Screen is completely blank.

&#x20;  \* Fix: Verify VCC is connected to the 5V (VIN) rail, not 3.3V. Ensure lcd.backlight() is in the setup() code.

&#x20;\* Symptom: Screen shows solid white blocks on the top row.

&#x20;  \* Fix: Adjust the contrast potentiometer on the back of the I2C module. Verify SDA and SCL are not swapped.

&#x20;\* Symptom: Serial monitor shows an I2C error.

&#x20;  \* Fix: Confirm the I2C address (usually 0x27 or 0x3F). Run an I2C scanner sketch to verify.

B. Sensor (Input) Issues

&#x20;\* Symptom: DHT11 reads NaN.

&#x20;  \* Fix: Check DATA pin wiring to GPIO 14. Ensure a 10k resistor is installed if using a bare DHT11 sensor.

&#x20;\* Symptom: Soil Moisture always reads 0% or 100%.

&#x20;  \* Fix: Calibrate the analog mapping in the code (map(soilRaw, 4095, 0, 0, 100)). The dry air value might differ from 4095 on your specific hardware.

C. Actuator (Relay) Issues

&#x20;\* Symptom: Relays click, but actuators do not turn on.

&#x20;  \* Fix: Check the external power supply. Verify load wires are securely clamped in the COM and NO terminals.

&#x20;\* Symptom: Relays activate at the wrong times.

&#x20;  \* Fix: Confirm the logic. The relays are Active-Low. The code must use LOW to turn actuators ON and HIGH to turn them OFF. Ensure wiring is not connected to the NC terminal.

