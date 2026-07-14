# Snake Game in Digital Logic

## Overview

This is a lab project from an introductory Digital Design Class where I implemented a version of the classic snake game on hardware - a DE1-SoC Field Programmable Gate Array - to test and demonstrate my system and digital design skills.

There are many ways to implement snake on an FPGA, one of the most common ways being using Finite State Machines at each coordinate on the grid to represent on/off states.
Although this is a good way to implement a game in digital logic, I opted to try something different - I implemented my snake through arrays and the secondary finite state machines that were necessitated because of it. I chose this approach because I wanted to challendge myself by implementing this game in a unique way and problem-solve my way through implementing snake on hardware in a more software-like manner (snake game is implemented using arrays and coordinates in software) - discovered inefficiencies in this approach.

## DevTools

1. Intel Quartus Prime 17.0
2. ModelSim
3. Notepad - to write the runlab files for ModelSim

## Specs

### **Harware**

1. DE1-SoC Board (Built on this hardware, can be adapted if desired)
2. Arduino 16x16 extension display board connected to GPIO_1 port
3. Original-style NES Game Controller
    - Most modern replicas can run at 3.3V, although originals run at 5V
        - IF RUNNING CONTROLLER AT 5V, DO NOT CONNECT its data ports directly to DE1-SoC ports because they will be over-volted and get destroyed because they are designed to run at 5V
4. Teensy 4.1 Board - regulates 5 volt power rails on the breadboard attached to DE1-SoC down to 3.3V to power NES Controller
    - Not necessary for proper operation, I chose to use this because I had it lying around and the board has built-in voltage regulator which steps down 5V to stable 3.3V - any voltage regulator should be able to handle this function
    - I initially considered using a basic voltage divider circuit, but the varying current and voltage demands of the controller when the controller is idling and when there inputs meant that the voltage divider circuit would not provide a stable 3.3 volts and could end up overvolting and undervolting, resulting in a poor input capturing and perhaps even damage especially in over-volt scenarios

![Physical Picture](Assets/Physical%20Layout.png)

### **Configuration**

1. I had to set configuration info such as hardware pins and their associations so that the custom hardware assignments were recognized by the FPGA design in the design
2. Experimented with inputs to determine what inputs did what - the display board is oriented 90 degrees off of its acutal positioning, so I had to adjust input assignments accordingly

### **Basic Game Info**

The snake in this game starts off with a bare length of 3 (2 tail pieces and 1 head), and can grow upto being 64 units (tail pieces + initial body including head) in length at the highest setting, the 64 length being a limitation of the array implementation method - a discovery I did not not realize until after implementation unfortunately.

The game can be sped up by using the switches on a DE1-SoC and count up in binary from SW0 to SW8. SW9 is the button to reset the game.

This version of snake did initially have wrap-around walls, but that did make the game too simple, so there is a wall-collision and self-snake collision checking as well - the customizable speed by default runs at 4 ticks (4 head moves in head movement direction per second) and can be adjusted down to 1 and upto 255 (unplayable, but interesting).

Game state is displayed on the 7-segment hex display on the DE1-SoC.

### More?

More information about the functioning and full architecture of the design, including top-level and per-module design choices (finite state machines and block diagrams) are available in the [Report](Assets/lab8_report.pdf)
