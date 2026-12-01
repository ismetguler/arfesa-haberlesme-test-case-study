# Arfesa Rocket Telemetry Communication Test

A communication test I worked on as a member of the software team of the Arfesa rocket team (TEKNOFEST Rocket Competition).

The goal was to check that sensor data moves correctly between the STM32 boards of the rocket over **SPI, I2C and UART**.

## What's inside

- Reading sensor data over SPI and I2C
- Sending and receiving data between boards over UART
- Simple checks to see that the data arrives complete and in the right order

## Tech

- C (STM32 HAL)
- STM32 microcontroller
- SPI, I2C, UART

## How to run

Open the project in **STM32CubeIDE**, build it and flash it to the STM32 board.

---
[İsmet Güler](https://github.com/ismetguler) · [Portfolio](https://ismetguler.github.io)
