This section explains software functionality and menu system of the light controller. All flows and messages describe in this section are based on firmware release 1.0.

The PCB components use in this section are illustrated below. Refer [Components of light controller](https://github.com/dilshan/programmable-light/wiki/Components-of-light-controller) section to get more details about each component which explain in below image.

[[images/light-controller.svg]]

In all the below sections, I assume that light controller is connected to the 7W LED module and in power on state. 

## Idle state

In the idle state, seven segment display of the light controller is not active. SLEEP indicator is active in the idle state except if 7W master LED is turned on. 

The firmware is designed to switch to the idle state if the user is not involved with the system for a long period of time.    

## Check current system time

* Press **MODE** button in the system idle state. 

## Check light on time

* Press **UP** button in the system idle state.

## Check light off time

* Press **DOWN** button in the system idle state.

## Modify system time

* Press and hold the **MODE** button until seven segment display change to "SYS".
* Press **MODE** button again to enter the _System Time_ option.
* Change each digit in seven segment display by pressing **UP** and **DOWN** buttons. Press **MODE** button to switch to the next digit. At the end of the edit, the system returns to the main menu. 
* Press **UP** or **DOWN** button until seven segment display change to "--".
* Press **MODE** button and close the menu system.

## Modify light on time

* Press and hold the **MODE** button until seven segment display change to "SYS".
* Press **UP** or **DOWN** button until seven segment display change to "ON".
* Press **MODE** button to change the light on time option.
* Change each digit in seven segment display by pressing **UP** and **DOWN** buttons. Press **MODE** button to switch to the next digit. At the end of the edit, the system returns to the main menu. 
* Press **UP** or **DOWN** button until seven segment display change to "--".
* Press **MODE** button and close the menu system.

## Modify light off time

* Press and hold the **MODE** button until seven segment display change to "SYS".
* Press **UP** or **DOWN** button until seven segment display change to "OFF".
* Press **MODE** button to change the light off time option.
* Change each digit in seven segment display by pressing **UP** and **DOWN** buttons. Press **MODE** button to switch to the next digit. At the end of the edit, the system returns to the main menu. 
* Press **UP** or **DOWN** button until seven segment display change to "--".
* Press **MODE** button and close the menu system.

## Tutorial video

Following video also demonstrate the steps explained above topics:

[![How to configure a programmable light controller](https://img.youtube.com/vi/xRbHHeLgk-Y/0.jpg)](https://www.youtube.com/watch?v=xRbHHeLgk-Y)