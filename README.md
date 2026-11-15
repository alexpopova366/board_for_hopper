<h1 align="center">Board for Hopper</h1>

<p align="center">
  <b>Sensor board PCB for the Hopper project of the Space Team Aachen</b>
</p>

<p align="center">
  <img alt="Altium Designer" src="https://img.shields.io/badge/Altium%20Designer-PCB-A5915F?logo=altiumdesigner&logoColor=white">
  <img alt="STM32H7" src="https://img.shields.io/badge/MCU-STM32H743-03234B?logo=stmicroelectronics&logoColor=white">
  <img alt="Bus" src="https://img.shields.io/badge/Bus-CAN-555555">
</p>

<p align="center">
  <img src="board_for_hopper.jpg" alt="Board for Hopper" width="600">
</p>

## Overview

Hopper is a student-led aerospace project of the Space Team Aachen. This repository holds the Altium
Designer project of its sensor board: schematics, PCB layout, libraries, and manufacturing outputs.

## Hardware

| Block | Part / sheet |
|---|---|
| Microcontroller | STM32H743VIT6 (`STM32H743VIT6.IntLib`) |
| Motion sensor | BNO055 footprint (`BNO055PCB.PcbLib`) |
| Communication | CAN transceiver (`CAN_Transceiver.SchDoc`), antenna (`Antenna.SchDoc`) |
| Connector | Würth WR-USB (`Altium_WR-USB (rev24d).IntLib`) |

A later state of the same board, downloaded from Altium 365 in November 2026, is in the repository
[`DCM`](https://github.com/alexpopova366/DCM).

## Repository layout

```
board_for_hopper/
├── board_for_hopper.jpg
└── PCB_SensorBoard/
    ├── PCB_SensorBoard.PrjPcb                project (open this in Altium Designer)
    ├── TopSheet.SchDoc                       top-level schematic
    ├── Antenna.SchDoc, CAN_Transceiver.SchDoc
    ├── PCB_SensorBoard.PcbDoc                PCB layout
    ├── PCB_SensorBoard.BomDoc                bill of materials
    ├── *.PcbLib, *.SchLib, *.IntLib          component libraries
    ├── Constraints.xml, CAMtastic1.Cam
    └── Project Outputs for PCB_SensorBoard.zip   manufacturing files
```

## Getting started

```bash
git clone git@github.com:alexpopova366/board_for_hopper.git
```

Open `PCB_SensorBoard/PCB_SensorBoard.PrjPcb` in Altium Designer.

## Author

**Aleksandra Popova**, RWTH Aachen University, for the Space Team Aachen.
