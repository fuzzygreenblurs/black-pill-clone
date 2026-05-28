# STM32 Black Pill Clone

A from-scratch clone of the popular STM32 "Black Pill" development board, designed end-to-end in KiCad. Built following [Phil's Lab's KiCad tutorial](https://www.youtube.com/watch?v=C7-8nUU6e3E) as a structured run through the full PCB workflow: schematic capture, footprint assignment, two-layer layout, routing, DRC, and manufacturing file generation.

A longer writeup lives on my [blog](https://fuzzygreenblurs.github.io/projects/black-pill-clone/).

## Overview

The board breaks out an **STM32F103C8T6** microcontroller with the peripherals needed to bring it up on a breadboard: USB-B Micro for power and communication, a 4-pin SWD header for programming and debugging, and 4-pin headers for UART and I²C. It runs off 5 V supplied over USB and regulates down to 3.3 V on-board via an AMS1117-3.3 LDO. A 16 MHz HSE crystal provides the timing reference, and a BOOT0 slide switch selects between running flashed firmware and the internal bootloader.

## Schematic

![Schematic: Power Supply (LDO), MCU & USB, Mounting Holes](schematic.png)

## PCB Layout

![Two-layer PCB layout with labeled headers and components](layout.png)

## 3D CAD Render

![3D render, top side](screenshot_front.png)

![3D render, bottom side](screenshot_back.png)

## Repo Contents

- `bp.kicad_pro`, `bp.kicad_sch`, `bp.kicad_pcb`: the KiCad 9 project, schematic, and PCB files
- `manufacturing/`: BOM, CPL, Gerbers, and drill files for fab
- `schematic.png`, `layout.png`, `screenshot_front.png`, `screenshot_back.png`: design captures
- `629105150521 (rev1).stp`: vendor 3D model used in the render
