Before power on this light controller for the first time, you need to build and install firmware into ATmega8 microcontroller. The firmware of this light controller is available to clone at the [project page](https://github.com/dilshan/programmable-light). 

Light controller firmware is developed using [_Atmel AVR GNU Toolchain_](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers) and _Atmel Studio_. Atmel AVR GNU Toolchain 3.4.3 is used to build the version 1.1 of light controller firmware.

The compiled firmware file is also available to download at the [release section](https://github.com/dilshan/programmable-light/releases) of the project page. 

If you plan to build firmware using the source code, use Atmel Studio 7 or newer version. The Atmel AVR GNU Toolchain is now part of Atmel Studio, and you don't need to do any additional downloads. 

## Flash firmware into the microcontroller

AVR ISP adapter is required to upload the firmware into ATmega8 MCU. In given PCB design ISP header can use to connect those programmers. The connection layout may depend on the programmer model. For more information refer the documentation provided with the ISP. 

While at the prototyping stages I mainly used [USBasp](https://www.fischl.de/usbasp/) programmer to flash the light controller board. 

[[images/isp-header.jpg]]

Before upload firmware always make sure to verify the fuse settings of ATmega8 MCU. Improper fuse setting may induce unexpected behaviors and may sometimes lead to critical system failures. To work correctly with given firmware ATmega8 must have the following fuse settings:

* Fuse low byte: 0xEF
* Fuse high byte: 0xD9

While setting up the fuse bits make sure that bit 7 of the high fuse (_RSTDISBL_) is set to unprogrammed (1) state. If _RSTDISBL_ is programmed, you may not be able to flash the ATmega8 again using the ISP header. 

The generic steps to flash the light controller board are provided below:

1. Disconnect 24V power input from the light controller board.
2. Connect ISP header with AVR ISP programmer. Make sure to connect +5V and GND terminals in exact order. Wrong polarities may damage ATmega8 and other chips in the light controller board.
3. Connect the ISP adapter to the PC and start uploading firmware and fuse settings to the MCU.