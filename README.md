# Multilevel Security Based Access Control System

## Overview
A secure access control system developed using the ARM7 LPC2129 microcontroller. The system provides multi-level authentication through password verification and GSM-based One Time Password (OTP) authentication to prevent unauthorized access.

## Problem Statement
Traditional access control systems relying only on passwords provide limited security and are vulnerable to unauthorized access.

## Solution
Designed a two-level authentication system using password verification and GSM-based OTP security to enhance access control and user authentication.

## Hardware Components
- LPC2129 ARM7 Microcontroller
- GSM Module
- 4x4 Matrix Keypad
- 16x2 LCD Display
- EEPROM
- L293D Motor Driver
- DC Motor
- Power Supply

## Software Tools
- Embedded C
- Keil uVision
- Flash Magic

## Implementation
- Developed password validation system.
- Generated OTP using GSM communication.
- Implemented SMS communication using AT commands.
- Stored user data using EEPROM through I2C protocol.
- Controlled door access using DC motor and L293D driver.
- Displayed system status on LCD.

## Features
- Password Authentication
- GSM OTP Verification
- Multi-Level Security
- EEPROM Data Storage
- LCD User Interface
- Motor Controlled Door Access

## Concepts Used
- Embedded C Programming
- ARM7 Microcontroller
- UART Communication
- GSM Communication
- I2C Protocol
- EEPROM Interfacing
- LCD Interfacing
- Motor Control

## Applications
- Smart Door Locks
- Office Security Systems
- Industrial Access Control
- Restricted Area Monitoring
- Home Automation Security

## Author
Ashwini G.A.
BE -CSE
