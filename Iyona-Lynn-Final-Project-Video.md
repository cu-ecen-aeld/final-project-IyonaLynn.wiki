# Overview
I implemented a robust I²C interface to the LSM9DS1 accelerometer initializing the bus, reading and writing its control and data registers, and reliably retrieving raw X/Y/Z data at runtime. Building on that foundation, I added a GPIO‐driven LED output, the kernel module toggles the LED to provide immediate, visible feedback. I also wired in a GPIO push-button as an input device: pressing the button from userspace triggers an interrupt in the driver, allowing me to control the LED behavior interactively.

# Video Outline
See [Video here](https://youtu.be/-DnaxWBTBOU)

## The video demonstrates:
### The video walkthrough highlights these key steps:

Driver Initialization: Building and loading the custom module on the Raspberry Pi.

I²C Sensor Connection: Establishing communication with the LSM9DS1 accelerometer over the I²C bus and verifying data reads.

GPIO Interaction:

LED indicator toggling on tilt events when the axis threshold is exceeded.

Push-button control to enable or disable sensor sampling on demand.


# Challenges
### During implementation, the most difficult technical challenges included:

I²C Communication Reliability: Ensuring stable register reads/writes under varying bus speeds and handling transient ACK/NACK conditions.

Buildroot Integration: Customizing the Buildroot environment to include the kernel module, device tree overlays, and user-space utilities in a single reproducible image.

# Lessons Learned
### Key insights gained through the project:

GPIO Control in Kernel Space: Understanding how to register, manage, and respond to GPIO interrupts for both inputs (button) and outputs (LED) within a module.

I²C Protocol: Deepened knowledge of I²C timing, addressing, and error-handling methods critical for robust sensor interfacing.

Experience with Buildroot to automate cross-compilation, root filesystem generation, and kernel configuration for embedded targets.

Integration of hardware (sensor, LEDs, buttons), kernel code, and user-space tools into a embedded solution with real-time feedback.

