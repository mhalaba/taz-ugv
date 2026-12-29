# TAZ

**Tough All-terrain Zero-emission carrier (300 kg payload UGV)**

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/) [![Docs](https://img.shields.io/badge/Docs-halaba.online-f4a623.svg)](https://halaba.online/en/projects/taz-ugv/) [![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-buycoffee.to%2Fmaha-ff813f.svg)](https://buycoffee.to/maha)

Author: [Matthew Halaba](https://halaba.online/en/) | Web version (PL / EN / UK / AR): [halaba.online/en/projects/taz-ugv](https://halaba.online/en/projects/taz-ugv/)

TAZ is a four-wheel-drive electric ground vehicle that carries up to 300 kg over rough ground. It is driven remotely over Starlink, LTE or radio and is meant for logistics and civil protection. This repository has the CAD files, cut and print files, bill of materials and build instructions.

![TAZ from the front left](docs/img/taz.png)

> **Performance figures come from simulation.** Have a mechanical engineer and an electrician review the design before building or using it. Read [docs/safety.md](docs/safety.md) first.

## Features

- Four driven 30 inch mud tyres and a rocking front axle that keeps the wheels on uneven ground
- About 34 cm of clearance under the belly, with a skid plate
- Quick-change mast plate for Starlink Mini, Standard or Performance
- Dual-antenna GNSS, wheel odometry and IMU, so short GNSS gaps do not stop the job at once
- Starlink, LTE and radio as separate links
- Front and rear cameras, six presence sensors, two full-width sensing bumpers, six emergency stops
- Sealed battery box with its own breather and relief valve
- Welded steel frame that a small workshop can make from standard tube and laser-cut plate

## Specification

| Item | Value |
|---|---|
| Payload | 300 kg |
| Weight | about 503 kg empty, about 803 kg loaded |
| Size | 2.11 m long, 1.47 m wide, 1.54 m high at the antenna tips |
| Wheelbase and track | 1.10 m and 1.20 m |
| Cargo bed | 612 x 1618 mm, side boards about 23 cm high, drop-down tailgate |
| Clearance | about 34 cm under the skid plate, 31 cm at the wheel flanges |
| Tyres | 30x10-14, mud tread |
| Drive | four 48 V wheel motors, at least 650 Nm peak and 250 Nm continuous each |
| Steering | skid steering |
| Brakes | spring-applied, at least 500 Nm per wheel |
| Battery | LiFePO4, 51.2 V 100 Ah |
| Front axle | rocks 11 degrees each way |
| Speed limit | 0.3 m/s; up to 1 m/s with the enable button held and nobody within 3 m |

## Simulated performance with 300 kg

| Obstacle | Result |
|---|---|
| Slope, dry | 28 degrees |
| Slope, wet | 15 degrees |
| Vertical step | 25 cm |
| Ditch | 55 cm |
| Side slope | stable at 32 degrees, tips over at 36 degrees |

These are limits of the simulation on firm ground with smooth tyres. In use, stay below 20 degrees (15 degrees on wet ground) and 30 cm of water, or 70 cm loaded after the leak test. Method, assumptions and open points are in [docs/testing.md](docs/testing.md).

## Contents

| Path | What it is |
|---|---|
| [docs/safety.md](docs/safety.md) | Limits, remaining hazards, checks before use |
| [docs/build-instructions.md](docs/build-instructions.md) | All steps from cutting to the first drive |
| [docs/shopping-list.md](docs/shopping-list.md), [docs/BOM.csv](docs/BOM.csv) | What to buy and make, with minimum requirements |
| [docs/cut-list.md](docs/cut-list.md) | Tube lengths and number of bars |
| [docs/electrical.md](docs/electrical.md) | Power path and safety chain |
| [docs/navigation-and-communication.md](docs/navigation-and-communication.md) | Starlink mount, positioning, links |
| [docs/testing.md](docs/testing.md) | Simulation and strength results |
| [cad/](cad/README.md) | STEP, DXF and editable sources |
| [print/](print/README.md) | STL and 3MF for the two printed parts |

## Getting started

1. Open `cad/taz-assembly.step` in any CAD program that reads STEP, for example FreeCAD.
2. Buy and measure the wheel motors, battery and controller box. Their sizes in the model are assumed.
3. Adjust the model if they differ, then order steel and follow the build instructions.

Software for driving and navigation is not included.

## More pictures

| | |
|---|---|
| ![Four views](docs/img/views.png) | ![Section along the centre](docs/img/section.png) |
| ![Front axle rocking by 11 degrees](docs/img/rocking-axle.png) | ![With the Starlink Performance terminal](docs/img/starlink-performance.png) |

## Licence

[CC BY-NC-SA 4.0](LICENSE). You may share and adapt the project with attribution, for non-commercial purposes and under the same licence.
