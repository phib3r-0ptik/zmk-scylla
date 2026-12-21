# ZMK Firmware for Scylla

This is my personal ZMK firmware for the Scylla keyboard, built with Nice!Nano v2 microcontrollers, and a Seeed Xiao dongle.

## Features

This firmware includes support for a dongle and ZMK Studio.
You can toggle between them by commenting or uncommenting in `build.yaml`.
I haven't tested Bluetooth and ZMK Studio at the same time but I assume it works.

## Usage

To use this firmware for your own Scylla:
Just fork the repository, update the keymap to your needs, go the Actions and download the firmware.
It should work with minimal changes.

## Flashing
Flash the correct reset for each microcontroller. Then turn off the keyboards. Flash dongle firmware, then each half firmware. Then you should be able to turn on the keyboards and it should work.

## Battery Level
In windows it will only show the battery of the dongle. But if you use a program like this you can get both halves to show their battery: https://github.com/kot149/zmk-battery-center

## Reset Button
Solder Leg 1 to RST pin on dev-board, and silent leg (diagonally opposite Leg 1) to GND
 - Single-tap: Reboots the controller normally
 - Double-tap: Puts controller in bootloader mode

## Battery switch
Solder the LiPo battery's red (+) wire to the middle pin (common) of the 3-pin slide switch, solder a second piece of wire
from one outer pin of the switch to the B+ pin on the dev-board.
