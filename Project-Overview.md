# Overview:
## Project Title: Accelerometer Character Device Driver with GPIO-Based Tilt Indication and Sampling Control

## Overview:
Real-Time Accelerometer Data Access via /dev/accel Character Device aims to develop a Linux kernel character device driver to interface with an I2C-based accelerometer sensor, enabling real-time access to 3-axis acceleration data. The driver will expose a custom device node, /dev/accel, providing user-space applications with efficient and flexible access to motion data via standard file operations like read(), mmap(), and ioctl().
To extend interactivity and system integration, the project also includes a GPIO-connected LED, which reflects tilt or motion conditions based on acceleration data, and a GPIO button that allows users to enable or disable sampling dynamically. These GPIO additions demonstrate real-world sensor-actuator interactions and event-driven control within the kernel.

## Goals:
#### Create a Character Device Driver that interfaces with an I2C accelerometer from kernel space.
#### Expose Acceleration Data via /dev/accel using:
read() for polling current X, Y, Z values.
mmap() for fast, continuous streaming access.
ioctl() for configuration operations like setting data rates, thresholds, or filtering modes.
#### Implement GPIO-Based Features:
Control an LED connected to a GPIO pin that turns on or blinks when tilt exceeds a set threshold.
Use a GPIO button to toggle data sampling, enabling user interaction with the sensor system from hardware.

## Working Status:
I²C communication with LSM9DS1 (read/write registers, data retrieval).

GPIO output (LED toggling on tilt threshold).

GPIO input (button press to start/stop sampling).

## Next Steps:
Implement and test mmap() streaming and ioctl() commands for runtime configuration.

Develop user-space demo application to showcase all features.

## Motivation:
Accessing sensor data efficiently and robustly is critical in embedded systems for applications such as motion detection, gesture recognition, or vibration monitoring. This project integrates key AESD concepts—character device drivers, memory-mapped I/O, and IOCTL interfaces—while also demonstrating practical hardware interaction using GPIOs.
The addition of real-time GPIO outputs and inputs shows how embedded Linux systems bridge the physical world (motion, buttons, LEDs) with software control and data access. This enhances the learning experience by combining kernel-space hardware communication, event-driven design, and interactive debugging—all essential skills for embedded systems engineers. It also provides a complete embedded feedback loop: sensor → driver → actuator, and user input → driver control.

## Block diagram showing all hardware components and interactions:(Used LSM9DS1 instead of BMA400)
![image](https://github.com/user-attachments/assets/5ae9f995-6767-4c7e-94b6-63861a69740c)

# Target Build System :
Custom Linux image built using Buildroot

# Hardware Platform : 
The project uses Raspberry Pi 4 Model B as the primary hardware platform.
I will use my personal RPi board for the project.

# Open Source Projects Used : 
Libgpiod: Referred https://github.com/brgl/libgpiod/tree/master/tools
          https://www.ics.com/blog/gpio-programming-exploring-libgpiod-library
          https://stackoverflow.com/questions/77222869/how-to-gracefully-cancel-gpiod-line-event-wait
Linux I2c: https://docs.kernel.org/i2c/dev-interface.html
Misc: https://github.com/torvalds/linux/blob/master/include/linux/miscdevice.h

# Previously Discussed Content : 
Buildroot - Knowledge from previous assignments on building custom Linux images for embedded devices

# New Content : 
I2C Sensor Data: I2C Bus on RPi will be used to fetch data from the sensor and to send data to it.
GPIO control: To input and output data

# Shared Material : 
N/A

# Source Code Organization : 
[Buildroot Repository](https://github.com/cu-ecen-aeld/final-project-IyonaLynn)

[Application Code Repository](https://github.com/IyonaLynn/final-project-assignment-accelerometer_char_dev_driver)

# Group Overview : 
N/A

## Team project members: 
Iyona Lynn Noronha

# Schedule Page : 
[Project Schedule](https://github.com/users/IyonaLynn/projects/2/views/1)