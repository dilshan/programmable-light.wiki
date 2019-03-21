Following tools are necessary to assemble the light controller PCB:

* Soldering iron with tiny tip (or SMD rework station)
* Solder 
* Solder flux
* Couple of tweezers
* Bench magnifying glass or microscope
* Nipper or cutting tool

During soldering try to solder small SMD components first. During the prototype construction, I solder SMD ICs first. After soldering ICs start with other SMD components such as resistors, capacitors, transistors, diodes, and crystals. 

After soldering SMD components, install the remaining component in the following order:

1. **Y2** - _32.768kHz crystal_
2. **R19** - _2.2Ω resistor_
3. **SW1, SW2, SW3** - _tactile push switches_
4. **J1** - _2×3 pin header_
5. **J2** - _2 way screw terminal_
6. **BT1** - _CR2025 / CR2032 battery holder_
7. **J3** - _DC barrel jack base_
8. **U4** - _Seven segment display_

After assembling board may look similar to the images in below:

[[images/top-board-small.png]]

[[images/bottom-board-small.png]]

Instead of using a built-in 7W LED driver, if you plan to use this controller with any other drive mechanism or circuitry then follow the below-mentioned steps:

1. Cut-open JP1 jumper located at the top layer of the PCB. 
2. Connect driver circuit to the Pin1 of JP1 jumper (this is the pin which connected to the _PB3_ terminal of ATmega8 MCU). 

[[images/jp1-open.jpg]]

As mentioned above if you plan to use this controller with an external drive circuitry then you don't need to solder following components into the PCB:

* R19, R20
* Q5, Q6
* J2

## Soldering 7W LED module

Before soldering 7W LED module, fix it to the given heatsink. To provide sufficient thermal transfer make sure to apply thermal grease between the LED module and heatsink. 

[[images/led-module.png]]

While LED lighting for long hours its temperature increase up to 70°C - 80°C. Because of this, make sure to take necessary action(s) to isolate _J2 to the LED_ wire line with temperature. To overcome this, in prototype build I drive this wire through a high-temperature resistant Basalt sleeve.