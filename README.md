# Wall-Following Autonomous Robot

An embedded systems project that implements an autonomous robot capable of following walls inside a track, handling 90-degree turns, detecting turn direction, counting turns, and sending the final turn sequence to a PC.

The robot is designed using low-level embedded C with direct register manipulation instead of high-level Arduino APIs.

## Project Overview

This project focuses on building a real-time autonomous mobile robot that can navigate a constrained corridor track using ultrasonic sensors and motor control.

The robot follows the wall path, keeps itself centered between the walls using sensor feedback, detects sharp 90-degree turns, classifies each turn as either left or right, stores the turn sequence, and transmits the result to a PC.

## Features

- Autonomous wall following
- Real-time navigation
- Ultrasonic sensor-based distance measurement
- Motor control
- Maintaining the robot's position between walls
- Detection of 90-degree turns
- Left/right turn classification
- Turn counting
- Turn sequence storage
- Serial communication with a PC
- Low-level embedded C implementation
- Direct microcontroller register manipulation

## Example Output

```text
Turns: 5
Sequence: L, R, R, L, L
