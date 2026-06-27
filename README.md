# STM32 Smart Security and Home Automation

## Overview

This project demonstrates a simple smart security and home automation system developed using an STM32 microcontroller and STM32 HAL libraries.

The system uses a 4×3 matrix keypad for password authentication, push buttons for LED control, and a touch sensor to activate multiple outputs simultaneously. A buzzer and LEDs provide visual and audio feedback based on user input.

---

## Features

* 4×3 matrix keypad interface
* Password authentication
* Default password: **1234**
* Green LED indication for correct password
* Red LED and buzzer for incorrect password
* Push-button based LED control
* Touch sensor based automation
* Developed using STM32 HAL

---

## Hardware Used

* STM32 Nucleo Board
* 4×3 Matrix Keypad
* Touch Sensor
* Push Buttons
* Green LED
* Red LED
* Buzzer
* Breadboard
* Jumper Wires

---

## Software Used

* STM32CubeIDE
* STM32 HAL Library
* Embedded C

---

## Working

1. The user enters a 4-digit password through the keypad.
2. The system compares the entered password with the stored password (**1234**).
3. If the password is correct:

   * Green LED turns ON for two seconds.
   * Buzzer remains OFF.
4. If the password is incorrect:

   * Red LED turns ON.
   * Buzzer sounds for two seconds.
5. Four push buttons are used to control four LEDs independently.
6. When the touch sensor is activated, multiple outputs are switched ON simultaneously.

---

## Project Structure

```
Core/
 ├── Inc/
 └── Src/

Drivers/

STM32_Project.ioc
README.md
```

---

## Future Improvements

* Change password using keypad
* Store password in EEPROM or Flash memory
* Add LCD or OLED display
* UART monitoring
* Bluetooth or Wi-Fi control
* Mobile application support

---

## Author

Aishwarya Shetty
Electronics and Communication Engineering
