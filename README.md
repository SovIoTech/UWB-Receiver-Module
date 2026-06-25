# UWB Receiver Module

A UWB receiver module with a custom antenna array and the switch logic for selecting between antennas using fewer control lines than antennas. Schematic, PCB, gerbers, BOM, pick and place, 3D model, the antenna testing proposal and the written design document.

Read `CASE_STUDY.pdf` first for the engineering write up.

## What it solves

The project sits in precision indoor positioning and asset location. A facility wanting centimetre level location for forklifts, for pallets or for staff badges uses UWB because WiFi and Bluetooth do not have the timing resolution. A practical UWB receiver needs more than one antenna to resolve angle of arrival, which means a switch fabric, which means control lines. The client had two GPIOs free on the host MCU. This design uses a logic decoder to drive three SPDT switches from two control lines instead of three, which keeps the GPIO budget intact and still gives the angle of arrival logic the antenna choices it needs.

## Files

| File | What it is |
|---|---|
| `SCH_Schematic1_2025-12-27.pdf` | Schematic. |
| `PCB_PCB1_2025-12-27.pdf` | PCB artwork. |
| `Gerber_PCB1_2025-12-27.zip` | Manufacturable gerber set. |
| `BOM_Board1_PCB1_2025-12-27.xlsx`, `PickAndPlace_PCB1_2025-12-27.xlsx` | BOM and pick and place. |
| `3D_PCB1_2025-12-27.step` | 3D model. |
| `Design Document UWB Receiver Module.docx` | The written design document. |
| `Logic Circuit for Controlling Three SPDT Switches Using Two IOs.docx` | The two GPIO to three switch decoder write up. |
| `Proposal for Antenna Testing.docx` | Antenna testing proposal for the client. |
| `Visuals/` | Renders and screenshots used in the case study. |

## Stack

UWB receiver IC, custom antenna array, RF SPDT switches with a logic level decoder for two GPIO control of three switches, EasyEDA Pro for schematic and PCB.
