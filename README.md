# Snake Game in Digital Logic

## Overview

This is a lab project from an introductory Digital Design class where I implemented a version of the classic Snake game on hardware — a **DE1-SoC Field Programmable Gate Array (FPGA)** — to test and demonstrate my system and digital design skills.

There are many ways to implement Snake on an FPGA. One of the most common approaches uses Finite State Machines (FSMs) at each coordinate on the grid to represent on/off states. Although this is an effective method, I chose a different approach: I implemented the snake using arrays and the secondary finite state machines required to support them.

I selected this method because I wanted to challenge myself by implementing the game in a more software-like manner (similar to how Snake is typically implemented with arrays and coordinates in software). However, this approach is inefficient due to the complexity of representing the arrays in hardware which limited the size of the snake - I learned this when I first compiled the project.

## DevTools

- Intel Quartus Prime 17.0
- ModelSim
- Notepad (used to write `.do` run files for ModelSim)

## Specs

### Hardware

1. **DE1-SoC Board** (primary platform — perhaps adaptable to other platforms )
2. Arduino 16x16 extension display board connected to the **GPIO_1** port
3. Original-style NES Game Controller
   - Most modern replicas can operate at 3.3V, although original controllers run at 5V.
   - **Important**: If using a 5V controller, **DO NOT** connect its data lines directly to the DE1-SoC I/O pins, as they are 3.3V tolerant and can be damaged.
4. **Teensy 4.1 Board** — used to regulate 5V power down to a stable 3.3V for the NES controller.
   - Not strictly necessary, but provides a reliable voltage regulator. A simple voltage divider was considered but rejected due to unstable voltage under varying current loads.

![Physical Layout](Assets/Physical%20Layout.png)

### Configuration

Hardware pin assignments were configured in Quartus Prime to properly map all peripherals. The display board is mounted 90 degrees rotated from its default orientation, requiring adjusted input mappings.

### Game Features

- Snake starts at length **3** (2 tail segments + head).
- Maximum snake length: **64** units (limited by the array implementation).
- Speed control via switches SW0–SW8 (binary value). SW9 is the system reset.
- Wall collision and self-collision detection (wrap-around walls were removed as they made the game too easy).
- Default speed: 4 ticks per second, adjustable from 1 to 255 ticks.
- Game state (score/length) displayed on the 7-segment HEX displays.

More information about the full architecture, top-level design, per-module decisions, finite state machines, and block diagrams can be found in the [Report](Assets/lab8_report.pdf).
