# Automated Parking Garage Digital Twin

A small digital twin of a one-level automated office parking garage, built for ITAI 4371 (Digital Twins and Virtual Simulation in AI) at Houston City College, Fall 2026.

**Author:** Nicole Marcial

## The question

> If one of the two robotic shuttles breaks down during the morning rush (7:30 to 9:00 AM), does the line of cars at the entry bay go over 3 cars?

**Who uses it:** the facility manager. **Decision it supports:** whether to keep both shuttles ready during the rush and schedule maintenance and charging outside it.

## The system

- One-level garage: 20 spots, 1 entry bay, 1 exit bay, shuttle aisle, charging pad (31 m x 23 m)
- 2 robotic shuttles that slide under a car, grip its tires, and park it
- Scope: morning arrivals only. Evening departures, payment, pedestrians, and car-size differences are left out on purpose.

> **Note on team work:** My partner Trevon Woods and I chose the same capstone idea, an automated robotic parking garage, but completed the labs separately. This repo is my version: a one-level office garage with 20 spots and 2 robotic shuttles. Our team presentation (Smart Valet) showed Trevon's three-level garage with a 30-robot fleet. My individual slides include a comparison of both versions, with Trevon's results credited to him.

## Results (AnyLogic, fixed seed, 120 minutes)

| Metric | Baseline: 2 shuttles | Fault: 1 shuttle |
|---|---|---|
| Cars parked | 20 | 20 |
| Avg time, arrival to parked | 3.15 min | 5.65 min (+80%) |
| Worst single car | 5.46 min | 12.42 min |
| Avg cars waiting | 0.026 | 0.431 |
| Max cars waiting | 1 | 3 |
| Shuttle utilization | 24.9% | 51% |

**Answer:** with one shuttle, the line reaches 3 cars but does not go over. One shuttle barely copes, so both should be ready during the rush.

## Files in this repo

| File | What it is |
|---|---|
| `Capstone_Slides_Individual_NicoleMarcial_ITAI4371.pdf` | My individual capstone slides, with a comparison to Trevon's version |
| `Capstone_Slides_Team_ITAI4371.pptx` | Team presentation (Smart Valet, built by Trevon Woods) |
| `Capstone_AnyLogic_NicoleMarcial_ITAI4371.zip` | AnyLogic `GarageTwin` model |
| `Capstone_usda_NicoleMarcial_ITAI4371.usda` | Lab 3 shuttle asset in OpenUSD |
| `Capstone_Shuttle_NicoleMarcial_ITAI4371.blend` | Lab 3 shuttle Blender file |
| `Capstone_Garage_NicoleMarcial_ITAI4371.blend` | Lab 2 garage Blender file |
| `Capstone_ResponsibleAI_NicoleMarcial_ITAI4371.pdf` | One-page privacy and security note |

## How the simulation works

`Source -> TimeMeasureStart -> Service (ResourcePool: shuttles) -> TimeMeasureEnd -> Sink`

- 20 cars arrive at 20 per hour
- Parking takes `triangular(2, 3, 4)` minutes
- Fault test: ResourcePool capacity changed from 2 to 1

Open the model in AnyLogic PLE 8.9 (free) or AnyLogic Cloud.

## Verification and limits

- 20 cars in and 20 parked in both runs
- Hand check: 20 cars x 3 min / (2 shuttles x 120 min) = 25%; model gave 24.9%
- Halving capacity doubled utilization (24.9% to 51%)
- Little's Law: waiting integral / 120 min = 3.1 / 120 = 0.026 and 51.7 / 120 = 0.431, matching avgLine
- Limits: one run with one seed; arrival and parking times are assumptions; no travel distance, aisle blocking, or mid-rush breakdown

## Tools

draw.io, Blender 5.2 and 5.3, OpenUSD (.usda), AnyLogic PLE 8.9

## Sources

- Shuttle body size: [Kantum Ushikata, Drifting Combo 2nd specifications](https://pr.mono.ipros.com/en/kantum/product/detail/2001661827/)
- Shuttle movement: [Kantum Ushikata, Drifting COMBO](https://pr.mono.ipros.com/en/kantum/product/detail/2001555967/)
- Small car: [Mitsubishi 2017 Mirage technical features](https://media.mitsubishicars.com/en-US/releases/2017-mirage-technical-and-mechanical-features)
- Sedan: [CarExpert, 2025 Toyota Camry dimensions](https://www.carexpert.com.au/toyota/camry/2025/dimensions)
- Pickup: [Ford F-150 specs](https://www.ford.com/trucks/f150/)

## AI use

Claude (Anthropic) helped plan the layout and model, find specs, troubleshoot Blender and AnyLogic, and draft text. I built the diagram, 3D models, and simulation, ran every test, and reviewed all writing.
