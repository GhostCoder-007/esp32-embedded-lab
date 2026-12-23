# ESP32 Ultrasonic Distance Sensor with LED Indicator

## Overview

This project demonstrates the integration of an HC-SR04 ultrasonic distance sensor and an LED using the ESP-IDF framework on an ESP32-WROOM-32.

The ultrasonic sensor measures the distance to an object. The ESP32 processes the measurement and controls an LED based on a predefined distance threshold.

The project uses separate driver components for the ultrasonic sensor and LED, keeping hardware-specific functionality separate from the application logic.

## Features

- HC-SR04 ultrasonic distance measurement
- GPIO interrupt-based ECHO pulse capture
- Distance calculation in centimetres
- Periodic distance measurement using FreeRTOS
- LED activation based on a configurable distance threshold
- Separate ultrasonic and LED driver components
- Error handling for driver initialisation and measurement

## Hardware Requirements

- ESP32-WROOM-32 development board
- HC-SR04 ultrasonic sensor
- LED (onboard LED on GPIO2 or external LED with appropriate current limiting)
- Voltage divider for the HC-SR04 ECHO signal
- Jumper wires
- 5V supply for the ultrasonic sensor

## Hardware Connections

| HC-SR04 Pin | ESP32 Connection |
|---|---|
| VCC | 5V / VIN |
| GND | GND |
| TRIG | GPIO23 |
| ECHO | GPIO22 through voltage divider |

| LED | ESP32 Connection |
|---|---|
| LED control | GPIO2 |

**Important:** The HC-SR04 ECHO output is typically 5V. The ESP32 GPIO pins are not 5V tolerant. A voltage divider or suitable level shifter must be used to reduce the ECHO signal to a safe logic level.

Ensure the sensor and ESP32 share a common ground.

## Project Structure

```text
02-ultrasonic_sensor/
├── CMakeLists.txt
├── README.md
├── components/
│   ├── ultrasonic/
│   │   ├── CMakeLists.txt
│   │   ├── ultrasonic.c
│   │   └── include/
│   │       └── ultrasonic.h
│   └── led/
│       ├── CMakeLists.txt
│       ├── led.c
│       └── include/
│           └── led.h
├── main/
│   ├── CMakeLists.txt
│   └── main.c
├── pytest/
└── test_runner_app/
```

## Software Design

### Ultrasonic Driver

The ultrasonic driver is responsible for:

- Configuring the TRIG GPIO as an output
- Configuring the ECHO GPIO as an interrupt-enabled input
- Generating the trigger pulse
- Capturing rising and falling ECHO edges
- Calculating the distance from the captured pulse duration
- Returning measurement results and errors to the application

The driver uses GPIO interrupts to capture the ECHO pulse duration rather than continuously polling the input pin.

### LED Driver

The LED driver provides a simple interface for:

- Initialising the LED GPIO
- Turning the LED on
- Turning the LED off

The application controls the LED without needing to manage its GPIO configuration directly.

### Application Logic

The application:

1. Installs the GPIO ISR service.
2. Initialises the ultrasonic sensor.
3. Initialises the LED.
4. Periodically requests a distance measurement.
5. Prints the measured distance to the serial monitor.
6. Turns the LED on when the measured distance is below 10 cm.
7. Turns the LED off when the measured distance is 10 cm or greater.
8. Repeats the measurement cycle with a 200 ms FreeRTOS delay.

## Distance Calculation

The HC-SR04 measures the time taken for an ultrasonic pulse to travel to an object and return.

The distance is calculated using:

```c
distance_cm = pulse_duration_us / 58.0f;
```

The divisor accounts for the speed of sound and the round-trip nature of the measurement.

## Build and Flash

This project uses ESP-IDF.

From the project directory, run:

```bash
idf.py build
```

Flash the firmware to the ESP32:

```bash
idf.py -p PORT flash
```

Replace `PORT` with the appropriate serial port for your development board.

To flash and monitor the serial output:

```bash
idf.py -p PORT flash monitor
```

## Expected Behaviour

The serial monitor periodically displays the measured distance in centimetres.

When an object is detected closer than 10 cm:

- The LED turns on.

When the object is 10 cm or further away:

- The LED turns off.

## Learning Objectives

This project provides practical experience with:

- ESP-IDF project and component structure
- Embedded C and driver API design
- GPIO configuration and control
- GPIO interrupt handling
- ISR-to-task communication using FreeRTOS task notifications
- FreeRTOS critical sections and shared state
- Hardware timing and pulse capture
- Sensor integration and application-level control
- Error handling in embedded applications

## Future Improvements

Potential enhancements include:

- Filtering unstable distance measurements
- Configurable distance thresholds
- Improved handling of missing or invalid echoes
- Unit testing of the ultrasonic driver
- Hardware integration testing
- Replacing GPIO interrupt timing with ESP32 RMT pulse capture
- Adding hysteresis to prevent LED flickering near the threshold

## Development Environment

- Target: ESP32-WROOM-32
- Framework: ESP-IDF
- Language: C
- RTOS: FreeRTOS
- Sensor: HC-SR04
