# Full-Custom SRAM Design with Error Detection and Fault Injection

An academic full-custom VLSI project involving SRAM architecture, schematic-level circuit design and testing, peripheral circuits, error detection, and fault injection. The design work uses Cadence Virtuoso with the GPDK090 technology library.

> **Repository status:** Scaffold only. Schematics, simulation outputs, layout data, verification artifacts, measurements, and reports have not yet been added. Descriptions identify the project scope and do not claim unreported performance or results.

## Project Overview

The project studies a small SRAM subsystem at transistor level, including a 6T storage cell, memory organization, read/write support circuits, and fault-injection/error-detection concepts. It also documents how individual design work fits within the broader group project.

### Contribution boundaries

| Area | Contribution / attribution |
| --- | --- |
| SRAM architecture | Individual contribution, as described by the project owner; detailed design records pending |
| Schematic-level SRAM cell testing | Individual contribution; test conditions and evidence pending |
| Peripheral circuit design | Individual contribution; exact circuit scope and evidence pending |
| Fault-injection design decisions | Individual contribution; implemented details pending |
| Overall layout | Group work; individual layout contributions will be identified from the project records. No sole-ownership claim is made. |
| Hamming decoder | Group/project work; implementation and member-level contributions are to be documented accurately. No sole-ownership claim is made. |

This table records only the boundaries provided for this project. It does not assign unverified work to specific group members.

## SRAM Architecture

### 6T SRAM cell

A conventional 6T SRAM bit cell contains two cross-coupled inverters that form a bistable storage element and two access transistors controlled by a word line. The access devices connect the internal storage nodes to complementary bitlines (`BL` and `BLB`) during a selected read or write. The cell's stability and writability depend on transistor strengths, supply conditions, device models, and the surrounding bitline and wordline circuitry.

The specific cell schematic, device dimensions, and simulation conditions for this project will be added with the design artifacts.

### Memory organization

The memory is organized as an array of cells selected through word lines and bitlines, with row/column selection and peripheral circuits supporting access. Capacity, word width, depth, decoder topology, and error-detection organization are **TBD** until confirmed by the project schematics and documentation.

## Read and Write Operations

### Read operation and precharge

A common SRAM read sequence precharges the complementary bitlines, releases precharge, and asserts the selected word line. The stored state causes a small differential voltage to develop on `BL` and `BLB`; a sense amplifier detects and amplifies that differential. Precharge timing, bitline loading, wordline timing, and sense-amplifier enable timing must be coordinated to avoid disturbing the cell or sensing before sufficient differential develops.

The actual precharge circuit, sensing topology, timing sequence, and control signals used in this project are pending upload.

### Write operation

During a write, write drivers establish complementary bitline levels for the desired data and the selected word line enables access to the cell. The write must overcome the cell's feedback while preserving adequate operation across the intended conditions. The implemented write driver and write sequence are not yet documented here.

## Peripheral Circuit Design

This project includes peripheral circuit design work in the following areas:

- **Precharge:** prepare bitlines for a read and control their release before sensing.
- **Sense amplifier:** detect and amplify the small read differential.
- **Write driver:** drive bitlines with the data polarity needed to update the selected cell.
- **Address decoder:** select the target row and/or column for memory access.

Circuit topology, schematics, sizing, and simulation evidence will be documented from the actual design files.

## Cell Testing and Design Analysis

### Schematic-level cell testing

The project includes individual schematic-level SRAM cell testing. Testbenches, stimulus, initialization assumptions, process/voltage/temperature corners, and observed waveforms will be added when the original simulation materials are available.

### Read stability and write margin

Read stability concerns the cell's ability to retain its state while the access transistors connect it to precharged bitlines. Write margin concerns the ability of the write path to change the stored state. Both depend on device sizing, bias conditions, parasitics, and the chosen measurement definition. The analysis method, metrics, and results for this project are **TBD**; no margins or stability values are claimed.

### Bitline capacitance optimization

Bitline capacitance affects read delay, differential development, dynamic power, and the load seen by the cell and sense amplifier. The project will document the bitline loading assumptions and any optimization performed using extracted or estimated parasitics. No capacitance values or optimization gains are available yet.

### Transistor sizing

Sizing trade-offs among pull-up, pull-down, and access devices influence cell stability, writeability, area, and delay. Peripheral device sizing also affects bitline drive and sense behavior. Actual dimensions and the design rationale will be recorded from the schematics and reports rather than inferred.

### Timing analysis

Timing analysis should cover the relevant read and write paths and their control sequencing, including precharge, wordline, bitline development, sense enable, and write-driver timing. Simulation conditions, extracted parasitics, and timing results are pending.

## Fault-Injection Architecture

The project includes fault-injection design decisions and error-detection work. The exact injection points, fault models, control mechanism, protected data path, and detection behavior are **TBD** until verified from the design materials. The Hamming decoder is treated as group/project work; this repository will document individual contributions without implying sole ownership.

## Layout Contributions

Layout files and physical-design results are not included yet. The project involved group layout work; future documentation will identify the project owner's specific contributions and distinguish them from other members' work. No claim is made that the full layout is an individual contribution. Any reported layout metrics should include the relevant implementation and extraction conditions.

## Verification and Results

No simulation, extracted-layout, or measurement results have been added. Add reproducible evidence here as it becomes available, including tool/library versions, simulation conditions, measurement definitions, and the source artifact for each result.

| Metric / check | Result | Evidence |
| --- | --- | --- |
| Cell read stability | TBD | Pending |
| Cell write margin | TBD | Pending |
| Read / write timing | TBD | Pending |
| Bitline capacitance | TBD | Pending |
| Area / layout metrics | TBD | Pending |
| Fault detection behavior | TBD | Pending |

## Repository Layout

| Directory / file | Purpose |
| --- | --- |
| `sram_cell/` | Cell schematics, test setups, and related artifacts (to be added) |
| `peripheral_circuits/precharge/` | Precharge circuit artifacts (to be added) |
| `peripheral_circuits/sense_amplifier/` | Sense-amplifier artifacts (to be added) |
| `peripheral_circuits/write_driver/` | Write-driver artifacts (to be added) |
| `peripheral_circuits/address_decoder/` | Address-decoder artifacts (to be added) |
| `architecture/` | Memory organization and architecture notes (to be added) |
| `fault_injection/` | Fault-injection and error-detection materials (to be added) |
| `simulation/` | Simulation setup and generated outputs (to be added) |
| `layout/` | Layout artifacts and reports (to be added) |
| `verification/` | Verification plans, testbenches, and evidence (to be added) |
| `documentation/` | Project documentation and reports (to be added) |
| `results/` | Reproducible simulation and measurement results (to be added) |
| `images/` | Diagrams and project images (to be added) |

## Tooling and Technology

- **Schematic/layout environment:** Cadence Virtuoso
- **Technology library:** GPDK090
- **Design content:** Full-custom SRAM cell and supporting circuitry

This repository does not include licensed technology files or generated Cadence databases. Add project artifacts only when their redistribution is permitted by the relevant tool and library licenses.

## License

This project is released under the [MIT License](LICENSE).
