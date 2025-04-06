# Overview:
## Project Title: Accelerometer Character Device Driver

## Overview:
Real-Time Accelerometer Data Access via /dev/accel Character Device aims to develop a Linux kernel character device driver to interface with an I2C-based accelerometer sensor, enabling real-time access to 3-axis acceleration data. The driver will expose a custom device node, /dev/accel, providing user-space applications with efficient and flexible access to motion data via standard file operations like read(), mmap(), and ioctl().

## Goals:
Create a Character Device Driver that interfaces with an I2C accelerometer from kernel space.
Expose Acceleration Data via /dev/accel using:
read() for simple polling of current X, Y, Z values.
mmap() for fast, continuous streaming access.
ioctl() for configuration operations like setting data rates, thresholds, or filtering modes.

## Motivation:
Accessing sensor data efficiently and robustly is critical in embedded systems for applications such as motion detection, gesture recognition, or vibration monitoring. This project integrates key AESD concepts—character device drivers, memory-mapped I/O, and IOCTL interfaces—to build a reusable driver infrastructure. By interfacing directly with hardware from kernel space and exposing data to user space in a standard Linux manner, this project reinforces a deep understanding of kernel programming, device file operations, and I2C communication.
This project also opens avenues for performance optimization (e.g., mmap() over read()), showcasing trade-offs between simplicity and throughput, which are vital in real-time and resource-constrained embedded systems.

## Block diagram showing all hardware components and interactions:
![image](https://github.com/user-attachments/assets/ef7139a8-aca8-4df5-b1f1-6edeeb4a8957)

# Target Build System :
Custom Linux image built using Buildroot

# Hardware Platform : 
The project uses Raspberry Pi 4 Model B as the primary hardware platform.
I will use my personal RPi board for the project.

# Open Source Projects Used : 
Not yet confirmed on sources

# Previously Discussed Content : 
Buildroot - Knowledge from previous assignments on building custom Linux images for embedded devices

# New Content : 
I2C Sensor Data Retrieval: I2C Bus on RPi will be used to fetch data from the sensor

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