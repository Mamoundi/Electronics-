# ESP32 and Raspberry Pi Engineering Library

A collection of open-source hardware projects, PCB designs, embedded systems and IoT resources based on ESP32 and Raspberry Pi platforms.

The main objective is to develop modular electronic systems using ready-made modules and custom PCB integration.

---

# 1. ESP32 Hardware and PCB Projects

## 1.1 ESP32 Community Development Board

Source: https://github.com/digitalforger73/ESP32-modules-kicad

- ESP32-WROOM-32E
- KiCad schematic and PCB
- Component libraries
- Hardware documentation
- Firmware examples
- BOM and Gerber information

Purpose: Study ESP32 hardware design and custom development boards.

## 1.2 ESP32 Open Source Development Board

Source: https://github.com/OLIMEX/ESP32-DevKit-LiPo

- ESP32 development board
- LiPo battery charger
- KiCad hardware design
- Hardware documentation
- Open hardware license

Purpose: Study power management and ESP32 board design.

## 1.3 ESP32 Four Channel Relay Controller

Source: https://github.com/leomanangka/esp32-4-channel-relays

- ESP32 controller
- Four independent relay outputs
- 5V relay modules
- Screw terminal connections
- KiCad design files
- Gerber files

Purpose: Study relay control and modular automation PCB design.

---

# 2. Raspberry Pi Hardware and Development

## 2.1 Raspberry Pi Official Resources

Website: https://www.raspberrypi.com/documentation/

Purpose:
- Raspberry Pi hardware documentation
- GPIO interfaces
- Networking
- Operating systems
- Hardware development

## 2.2 Raspberry Pi Hardware Projects

GitHub: https://github.com/raspberrypi

Purpose:
- Official Raspberry Pi projects
- Hardware documentation
- Software and development resources

## 2.3 Raspberry Pi Pico Hardware

Website: https://www.raspberrypi.com/documentation/microcontrollers/

Purpose:
- RP2040 microcontroller
- Hardware interfaces
- Embedded development

Note: Raspberry Pi Pico is a microcontroller board, not a Linux-based Raspberry Pi computer.

---

# 3. IoT and Smart Building Platforms

## 3.1 ESPHome

Source: https://github.com/esphome/esphome

- ESP32 and ESP8266 support
- Sensor integration
- Relay control
- Wi-Fi communication
- Home Assistant integration

Purpose: Smart building and home automation.

## 3.2 ESP-IDF

Source: https://github.com/espressif/esp-idf

- Official Espressif development framework
- ESP32 firmware development
- Hardware drivers
- Networking and communication
- Industrial and IoT applications

Purpose: Professional ESP32 firmware development.

## 3.3 Eclipse Mosquitto MQTT

Source: https://github.com/eclipse-mosquitto/mosquitto

- MQTT messaging
- Device communication
- IoT integration
- Distributed control systems

Purpose: Communication between Raspberry Pi and ESP32 units.

---

# 4. Open Source PCB Design Libraries

## 4.1 ESP32 PCB Reference Designs

Website: https://www.hardlabs.io/boards/part/esp32

Purpose:
- Real ESP32 PCB examples
- KiCad design files
- Component lists
- PCB layouts
- Design comparisons

## 4.2 ESP32 PCB Design Collection

Website: https://pcbkit.io/boards/chip/esp32

Purpose:
- Search open-source ESP32 boards
- Explore different PCB layouts
- Study component selection
- Find original GitHub repositories

## 4.3 Awesome KiCad Projects

Source: https://github.com/way2pramil/awesome-kicad-projects

Purpose:
- Open-source PCB projects
- IoT hardware
- Automation
- Embedded systems
- Electronic development boards

---

# 5. Main Development Areas

Future projects will focus on:

1. ESP32 Relay Controllers
2. Raspberry Pi Central Controllers
3. Water Tank Monitoring Systems
4. Industrial Sensor Interfaces
5. RS485 Communication Modules
6. MQTT-Based Automation
7. Smart Building Controllers
8. Energy Monitoring Systems
9. Custom PCB Integration
10. Raspberry Pi and ESP32 Distributed Systems

---

# 6. Project Evaluation Criteria

Each project should be evaluated according to:

- Original editable hardware files.
- Schematic availability.
- PCB layout availability.
- Gerber and BOM availability.
- Firmware availability.
- Communication protocols.
- Hardware compatibility.
- Open-source license.
- Modification and manufacturing permissions.

---
---

# 10. Verified ESP32 PCB Hardware Projects

This section contains selected ESP32 hardware projects with original electronic design files.

## Project 01 - ESP32 8-Channel Relay Controller

Source: https://github.com/pasachan/ESP-32-RELAY-CONTROLLER

- Controller: ESP32-WROOM-32D
- Relay Outputs: 8 independent SPDT relays
- Communication: Wi-Fi, Bluetooth and RS485
- RS485 IC: MAX3485
- Power: 12V input, 5V and 3.3V regulators
- Connectors: Screw terminals
- EDA: KiCad 10
- Schematic: Available
- Editable PCB: Available
- Gerber and Drill: Available
- BOM: Available
- Pick-and-Place: Available
- License: CERN-OHL-P-2.0
- Manufacturing: Revision 1 manufactured

Evaluation: Excellent reference for relay control and distributed automation.

## Project 02 - ESP32 4-Channel Relay Board

Source: https://github.com/leomanangka/esp32-4-channel-relays

- Controller: ESP32-WROOM-32
- Relay Outputs: 4 independent 5V relays
- USB: Type-C
- Connectors: Terminal blocks
- EDA: KiCad
- Schematic: Available
- Editable PCB: Available
- Gerber: Mentioned in project documentation
- License: CERN-OHL-P-2.0

Evaluation: Useful for studying compact relay PCB design.

## Project 03 - ESP32 IoT Monitoring and Control Board

Source: https://github.com/Habib-creater/ESP32-IoT-Monitoring-Control-Board

- Controller: ESP32-WROOM-32D
- Sensor: Si7021 temperature and humidity
- Relay Output: Available
- USB: Type-C
- Expansion: Qwiic / I2C
- PCB: 4 layers
- EDA: KiCad
- Schematic: Available
- Editable PCB: Available
- Gerber and Drill: Available
- BOM: Available
- Pick-and-Place: Available

Evaluation: Useful for studying multi-function IoT hardware design.

## Project 04 - Tsumikoro ESP32 RS485 Bridge

Source: https://github.com/theatrus/tsumikoro

- Controller: ESP32-S3-MINI-1
- Communication: RS485
- PCB: 4 layers
- EDA: KiCad
- Schematic: Available
- Editable PCB: Available
- BOM: Available
- License: CERN-OHL-P-2.0

Evaluation: Useful for studying industrial communication interfaces.

## Project 05 - ESP32-C3 Smart Relay Controller

Source: https://github.com/X-zeed/UTAC-PCB

- Controller: ESP32-C3 SuperMini
- Relay Outputs: 4
- EDA: KiCad
- Editable PCB: Available
- Gerber: Available
- License: CERN-OHL-P-2.0

Evaluation: Useful for modular controller design using ready-made ESP32 modules.

---

## Important Engineering Notes

1. These projects are reference designs, not certified industrial products.
2. Check the original license before modifying or manufacturing any design.
3. Verify electrical specifications and PCB design rules before manufacturing.
4. Review isolation, creepage, clearance and enclosure requirements for relay boards.
5. Native KiCad files are not directly editable in Proteus 8.
6. Verify all manufacturing files against the actual PCB revision.

**Collection Goal:** Study professional ESP32 hardware designs and develop custom modular electronic controllers.
**Library Purpose:**

To study, develop and integrate modular embedded systems using Raspberry Pi, ESP32 and custom electronic hardware designs.
