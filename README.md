SGW01 Hardware Design

This repository contains the hardware design files and schematics for the SGW01 board, a custom embedded system integrating the ESP32-S3-WROOM-1 module with GSM/4G connectivity, power management, SIM card interfaces, and communication ports. The board is designed for IoT and industrial applications requiring wireless communication, sensor interfacing, and robust power supply management.

Features

Point 1: Main MCU is ESP32-S3-WROOM-1-N16R8 with Wi-Fi + Bluetooth 5.0, dual-core Xtensa LX7 processor, and rich GPIO support (SPI, I2C, UART, RS-485).

Point 2: Cellular connectivity via Quectel EG915N-EA 4G LTE module, with Nano SIM support (J8 connector) and U.FL antenna connectors for LTE and Wi-Fi/Bluetooth.

Point 3: Power management includes TP5000-based battery charging circuit with selectable precharge and charge current, AMS1117-3.3 regulator for stable 3.3V supply, Schottky diodes (SS34) for reverse protection, and Li-ion/LiFePO4 battery compatibility.

Point 4: USB Type-C connector for power, programming, and communication.

Point 5: RS-485 support using MAX3485 transceivers with dual-channel capability and RJ45 connector for industrial bus integration.

Point 6: GPIO expansion with multiple connectors for SPI, I2C, UART, and general-purpose digital signals.

Point 7: Indicator LEDs for charge status, standby, and GSM network status.

Point 8: External interfaces for sensors, buzzer, and battery voltage monitoring.

Repository Contents

Point 1: SGW01.pdf – Complete schematic and design documentation.
Point 2: Bill of Materials (BOM) included inside schematic file.
Point 3: Netlist and component references for assembly and debugging.

Applications

Point 1: IoT gateways and edge computing nodes.
Point 2: Industrial automation and remote monitoring.
Point 3: Smart metering and utility control.
Point 4: Wireless sensor networks with GSM/4G fallback.
