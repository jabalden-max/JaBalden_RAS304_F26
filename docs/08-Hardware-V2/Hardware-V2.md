---
title: Hardware V2.0
---

## Overview

Version 1.0 of my power board takes 9–12 V from a barrel jack, protects it with a polyfuse and Schottky diode, and supplies three outputs: 5 V logic, 5 V motor and the input voltage passed through. The PIC18F57Q43 measures motor current but cannot control any output. The changes below are what I would make in a Version 2.0, in order of priority.

![Version 1.0 power board schematic](../04-Schematic/New_Sch_JB.png){ width="100%" }

**Figure:** Version 1.0 schematic. Section numbers below refer to the numbered blocks in this figure.

## 1. Let the microcontroller switch the outputs off

In Version 1.0, J4, J5 and J6 (section 3) are on whenever the input is connected. The firmware can light the red LED and report an overcurrent over UART, but it cannot do anything to stop it. Version 2.0 would add a load switch or electronic fuse on each output, with its enable pin driven by the PIC. A fault on one team board could then be shut off while the others keep running.

## 2. Replace the linear logic regulator

The LM7805 (U1, section 2) turns the extra input voltage into heat. With a 12 V input and the 0.3 A logic limit, it dissipates about 2 W. A TO-220 package without a heat sink would run very hot at that load. A second buck converter, such as another TPS54302, would waste much less power, which matters for a portable system. It would also let both 5 V rails share one part number.

## 3. Move current sensing to the high side

The shunt R4 (section 5) sits in the motor board's ground return. At 3 A it lifts the motor ground 0.3 V above logic ground, and any other ground connection between the boards would let current bypass the shunt and make the reading wrong. A high-side amplifier such as the INA180, placed in the 5 V motor line, would keep all grounds common. I would also measure the other two outputs and the input voltage, so the firmware can detect a weak battery.

## 4. Protect each output separately

All three outputs depend on the single 3 A polyfuse F1 (section 1). A short on the 12 V output can trip it and shut down the whole system, including the microcontroller that should report the fault. Separate protection on each output would contain the failure. I would also replace the series diode D3 with a P-channel MOSFET reverse-polarity circuit, which drops much less voltage at high current.

## 5. Design in a rechargeable battery

Our project is meant to be portable and rechargeable, but Version 1.0 only has a barrel jack input. Version 2.0 would use a rechargeable lithium-ion pack with a charger and battery protection circuit, sized from the power budget.

## 6. Tighten the board layout

The 98 × 98 mm board has large unused areas. Version 2.0 could be smaller, with the current-sense circuit kept farther from the buck converter's switching parts to reduce noise on the ADC reading. I would also clean up the overlapping silkscreen labels so parts are easier to identify during soldering and testing.
