# Introduction
There are three stages to assembling a Pendulum kit: soldering, stopper assembly, and enclosure assembly.

## Soldering
It may look a little daunting, but the Pendulum PCB can be assembled without special tools beyond a soldering iron and a set of tweezers.

### Introduction to SMD soldering
Most of the electronic components in the Pendulum kit are surface-mount. To solder these to the board, start by melting a bit of solder onto one of the component's pads.

(picture goes here)

Then, pick up the SMD component in fine-tipped tweezers. Touch it to the cooled solder, then touch the cooled solder with the tip of the soldering iron.

(picture goes here)

The solder will melt, and the component will sink into place. For components with more than two pads, ensure that all the pads are correctly aligned. Remove the iron, then solder the other side (or other pads) of the SMD component by touching the iron to it and its pad (or pads) and adding solder.

### Standard component values
Unlabeled capacitors have a value of 1uF. Unlabeled resistors have a value of 10kohm. Pads for other resistors and capacitors are labeled with the correct value.

Note that Q1 (the battery cutout transistor) and VREG (the voltage regulator) are identically shaped, but emphatically not functionally identical. Don't confuse them.

### Step by step
1. Attach the Flash and Reset switches.
2. Attach R7, C1, and R4.
3. Attach R5, R6, and R1.
4. Attach R8.
5. Attach C3.
6. Attach Q1.
7. Attach VREG.
8. Working from the TP4056 side of the board, attach C2, C5, and C7.
9. Attach R3 and R2.
10. Attach D1.
11. Attach C6 and C4.
12. Attach the ESP12 module.
13. Place the breakout board pin headers on the board, with the spacers on the top side. Turn the board over, and solder the pin headers to the bottom of the board. Using flush cutters, trim the bottom of the pin headers to the top of the solder join.
14. If using connectors for the battery, load cell, and DS18B20, attach them now.
15. Place the breakout boards on the appropriate pin headers and solder them on.
16. If not using a connector for the battery, solder the battery tray wires to the BAT+ and BAT- pads.