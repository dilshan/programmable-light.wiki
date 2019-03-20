To reduce the size of the PCB and enclosures, I designed this controller using surface mounted components. All the resistors and capacitors in this controller are based on 0805 profile unless otherwise specified. 

_All the components listed below are based on version 1.1 of the schematic / PCB design._

| Designator                     | Component                                 | Quantity | Notes |
|--------------------------------|-------------------------------------------|----------|-------|
| C1, C2                         | 22pF                                      | 2        |       |
| C3                             | 100µF / 35V                               | 1        | 6.3mm×7.7mm aluminum electrolytic capacitor. |
| C4                             | 470pF                                     | 1        |       |
| C5                             | 470µF / 35V                               | 1        | 10mm×10mm aluminum electrolytic capacitor.      |
| C6, C7, C8                     | 0.1µF                                     | 3        |       |
| R1, R2, R3, R4, R5, R6, R7, R8 | 330Ω                                      | 8        |       |
| R9, R10, R11, R12, R20         | 10KΩ                                      | 5        |       |
| R13                            | 0.33Ω                                     | 1        | 2512 package.      |
| R14                            | 1.8KΩ                                     | 1        |       |
| R15                            | 5.6KΩ                                     | 1        |       |
| R16                            | 560Ω                                      | 1        |       |
| R17, R18                       | 4.7KΩ                                     | 2        |       |
| R19                            | 2.2Ω                                      | 1        | 2W through hole type resistor. |
| D1                             | SS14                                      | 1        |       |
| D2                             | Red LED                                   | 1        | 3528 package.      |
| Y1                             | 4.00MHz crystal                           | 1        | HC-49S SMD package.|
| Y2                             | 32.768kHz crystal                         | 1        | TC-38 package.      |
| U1                             | ATmega8L                                  | 1        | TQFP-32 SMD package. |
| U2                             | DS1307Z+T&R                               | 1        | SO-8 SMD package.    |
| U3                             | MC34063AD                                 | 1        | SO-8 SMD package.    |
| U4                             | 4 digit 7 segment Green LED, common anode | 1        |       |
| Q1, Q2, Q3, Q4, Q5             | MMBT3904                                  | 5        | SOT-23 SMD package.  |
| Q6                             | RF1S540SM                                 | 1        | TO-263 SMD package.  |
| BT1                            | CR2025 / CR2032 battery holder            | 1        |       |
| J1                             | 2×3 pin header                            | 1        |       |
| J2                             | 2 way screw terminal                      | 1        |       |
| J3                             | DC barrel jack base                       | 1        |       |
| L1                             | 220µH inductor                            | 1        | CD-54 SMD power inductor.      |
| SW1, SW2, SW3                  | Generic tactile push switch               | 3        |       |
| LED                            | 7W LED module and heatsink                | 1        |       |
| BT                             | 3V CR2025 / CR2032 battery                | 1        |       |

## Component datasheets

This section contains links to datasheets of the semiconductors which used in this project. To build this project feel free to use substitute components which are available from different manufacturers. For example, instead of RF1S540SM, you can use [IRF540NS](www.irf.com/product-info/datasheets/data/irf540ns.pdf) SMD version.

| Designator         | Component   | Vendor           | Description                                      | Product page                                                |
|--------------------|-------------|------------------|--------------------------------------------------|-------------------------------------------------------------|
| U1                 | ATmega8L    | Atmel            | 8MHz, 8kB Flash, 1kB SRAM, 512B EEPROM 8-bit MCU | https://www.microchip.com/wwwproducts/en/ATmega8            |
| U2                 | DS1307Z+T&R | Maxim Integrated | Low power, serial, real-time clock               | https://datasheets.maximintegrated.com/en/ds/DS1307.pdf     |
| U3                 | MC34063AD   | ON Semiconductor | 1.5A, step-up/down/inverting switching regulator | http://www.onsemi.com/pub_link/Collateral/MC34063A-D.PDF    |
| Q1, Q2, Q3, Q4, Q5 | MMBT3904    | ON Semiconductor | NPN general purpose amplifier                    | https://www.onsemi.com/pub/Collateral/PZT3904-D.pdf         |
| Q6                 | RF1S540SM   | Harris           | N-Channel power MOSFET                           | https://users.ece.utexas.edu/~valvano/Datasheets/IRF540.pdf |
| D1                 | SS14        | Vishay           | Schottky barrier rectifier                       | https://www.vishay.com/doc?88746   |