# Hamming-Code-Based Error-Correcting SRAM

A transistor-level SRAM design study integrating a **4 × 7 SRAM array** with a **Hamming (7,4) single-bit error-correction path**. The repository is organized as a team hand-off/reference package: architecture sketches, schematic captures, characterization screenshots, and layout references are separated so collaborators can fork the project and add their own work.

> **Repository scope:** This package contains documentation and image evidence extracted from the project presentation/report. It does **not** contain the native Cadence Virtuoso libraries, cellviews, netlists, simulation state files, or editable source database. Schematic screenshots are not a substitute for those design files.

## Project overview

The project stores four information bits as a seven-bit Hamming codeword. The encoder generates three parity bits, the seven-bit word is stored in the SRAM, and the read path checks the parity syndrome and corrects a single-bit error before presenting the four information bits.

The project presentation describes these major blocks:

- Hamming (7,4) encoder
- 2:1 mux array / write-data selection
- 4-row × 7-column SRAM organization
- Row address decoder
- Precharge circuit, write driver, and sense amplifier
- Seven-bit read register / latch
- Hamming decoder, syndrome-based error-position logic, and correction XORs
- Bit-flip injection path for testing

## Architecture

The hand-drawn system block diagram is included below. It shows the encoder and input muxing before the 4 × 7 SRAM, row decoding, the seven-bit read path, and the error-injection connection.

![System block diagram](docs/handwritten_diagrams/system_block_diagram.jpg)

### Hamming encoder

The encoder maps four data bits into a seven-bit codeword by generating three parity bits. The hand-drawn logic and the corresponding Cadence schematic capture are included here.

![Hand-drawn Hamming encoder](docs/handwritten_diagrams/hamming_encoder_logic.jpg)

**Schematic capture:** `images/schematics/slide_05_schematic_1.png`

### Hamming decoder

The decoder computes the parity-check results (syndrome), identifies the erroneous bit position, and uses XOR correction logic to recover the data bits.

![Hand-drawn Hamming decoder](docs/handwritten_diagrams/hamming_decoder_logic.jpg)

**Schematic capture:** `images/schematics/slide_07_schematic_1.png`

## SRAM cell and peripheral circuits

### 6T SRAM cell

The project uses a conventional six-transistor SRAM bitcell with two cross-coupled inverters and two access transistors controlled by the wordline.

![6T SRAM cell sketch](docs/handwritten_diagrams/6t_sram_cell.jpg)

**Schematic capture:** `images/schematics/slide_09_schematic_1.png`

### Precharge circuit

The precharge block prepares the complementary bitlines before an access operation.

![Precharge circuit sketch](docs/handwritten_diagrams/precharge_circuit.jpg)

**Schematic capture:** `images/schematics/slide_11_schematic_1.png`

### Sense amplifier

The sense amplifier detects the small differential voltage developed between BL and BLB during a read.

![Sense amplifier sketch](docs/handwritten_diagrams/sense_amplifier.jpg)

**Schematic capture:** `images/schematics/slide_13_schematic_1.png`

### Write driver

The write driver drives complementary bitline values according to the input data during a write operation.

![Write driver sketch](docs/handwritten_diagrams/write_driver.jpg)

**Schematic capture:** `images/schematics/slide_15_schematic_1.png`

### Additional schematic captures

The following captures document the supporting blocks and integrated schematic views. They are provided as visual references; editable Cadence cellviews are not part of this ZIP.

| Block | Schematic capture |
|---|---|
| Row decoder | ![Row decoder schematic](images/schematics/slide_16_schematic_1.png) |
| 4 × 1 SRAM / column-level circuit | ![4x1 SRAM schematic](images/schematics/slide_20_schematic_1.png) |
| 4 × 1 SRAM peripheral view | ![4x1 SRAM schematic detail](images/schematics/slide_20_schematic_2.png) |
| 3 × 8 column decoder | ![Column decoder schematic](images/schematics/slide_26_schematic_1.png) |
| D flip-flop | ![D flip-flop schematic](images/schematics/slide_27_schematic_1.png) |
| D flip-flop register | ![DFF register schematic](images/schematics/slide_28_schematic_1.png) |
| Seven-bit injection register | ![Injection register schematic](images/schematics/slide_29_schematic_1.png) |
| Combined 4 × 7 SRAM | ![Combined SRAM schematic](images/schematics/slide_31_schematic_1.png) |
| Final integrated circuit | ![Final integrated circuit schematic](images/schematics/slide_32_schematic_1.png) |

## Design parameters and simulation setup

The table below records the project-level values available from the design work and accompanying notes. Values that depend on a specific testbench or sizing experiment should be treated as characterization settings, not universal design limits.

| Parameter | Value / description |
|---|---|
| Technology library | Cadence gpdk090 |
| Supply voltage, VDD | 1.2 V |
| Memory organization | 4 rows × 7 columns |
| ECC scheme | Hamming (7,4) |
| Information bits per codeword | 4 |
| Parity bits per codeword | 3 |
| Stored codeword width | 7 bits |
| Bitline capacitance used in the corrected characterization setup | 15 fF per bitline |
| Sense-amplifier PMOS differential-device sizing | W/L = 120 nm / 100 nm |
| Sense-amplifier NMOS differential-device sizing | W/L = 240 nm / 100 nm |
| SRAM cell | 6T cross-coupled bitcell |
| Access control | Wordline active HIGH |
| Sense-amplifier enable | SE active HIGH |
| Precharge control | PRE_EN active LOW (0 = precharge enabled) |

**Sizing note:** transistor dimensions and timing are dependent on the specific cellview and testbench. Check the native Virtuoso schematic and ADE test setup before reusing these values. The handwritten characterization notes are preserved in `docs/handwritten_diagrams/` for reference.

## Operation

The operation sequence below follows the project presentation's integrated-circuit operation slide.

### 1. Write operation

1. Apply the two-bit word address (`A1`, `A0`) and the four input data bits (`IN4`–`IN1`), with `EN = 0`.
2. The Hamming encoder generates three parity bits and forms a seven-bit codeword.
3. Precharge the bitlines.
4. Enable the write path (`WE` and `WED` go HIGH, as described in the presentation).
5. Store the seven-bit codeword in the selected SRAM row.

### 2. Read operation

1. Select the required word address with `EN = 0`.
2. Precharge the bitlines.
3. Activate the selected row through the row/wordline decode path (`WED` in the presentation).
4. Enable the sense amplifiers using `SE` to read the seven stored bits.
5. Assert the latch control (`LAT`) to capture the seven-bit result in the register (`SO0`–`SO6`).
6. Pass the registered codeword to the Hamming decoder.
7. The decoder checks the syndrome, corrects a single-bit error if present, and outputs the four data bits (`Q1`–`Q4`).

### 3. Bit-flip injection

1. Read the selected word and capture its seven-bit codeword in the register.
2. Set `EN = 1` and select the bit position using `C2`, `C1`, and `C0`.
3. The XOR-based injection logic flips the selected bit.
4. Write the modified seven-bit word back to the SRAM using the write path (`WE` and `WED`).
5. On the next read, the stored seven-bit word contains the injected error; the Hamming decoder is expected to identify and correct a single-bit error so that the four-bit output remains correct.

**Correction capability:** the documented Hamming (7,4) implementation is intended for single-bit error correction. Do not interpret it as guaranteed correction of arbitrary multi-bit errors.

## Characterization and verification evidence

The repository includes screenshots for the row decoder test, SRAM test circuit, simulation waveforms, butterfly-curve work, and read-stability investigation under `images/characterization/`.

The presentation/report states that the encoder and decoder layouts passed DRC and LVS verification. A capture of the report's DRC/LVS evidence page is included as `images/characterization/drc_lvs_verification_page_10.png`. The actual DRC/LVS reports and native verification databases are not included.

## Repository structure

```text
.
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   └── handwritten_diagrams/
│       ├── system_block_diagram.jpg
│       ├── hamming_encoder_logic.jpg
│       ├── hamming_decoder_logic.jpg
│       ├── 6t_sram_cell.jpg
│       ├── precharge_circuit.jpg
│       ├── sense_amplifier.jpg
│       ├── write_driver.jpg
│       └── ...characterization notes
├── images/
│   ├── schematics/
│   └── characterization/
└── layouts/
    ├── encoder_layout_page_6.png
    ├── decoder_layout_page_9.png
    └── additional_layout_*.png
```

Layout images are intentionally **not embedded in this README**. They are retained separately in `layouts/` for team reference.

## Team and contribution

Project team:
- Aum Bavarva
- Om Hirapara
- Preet Patel

The following contribution summary describes Aum's work and is included as a contribution reference; it is not intended to replace the contribution statements of other team members:

- Architected and critically evaluated the top-level schematic of the complete SRAM system; worked on SRAM cell implementation and schematic-level testing of hold, read, and write behaviour.
- Designed and simulated SRAM peripheral circuitry, investigating read stability, write margin, bitline capacitance, transistor sizing, precharge timing, and sense-amplifier operation to improve read/write behaviour.
- Contributed to the overall memory architecture and design decisions for the bit-flip injection circuit used to evaluate single-bit error correction; assisted with selected layout gates and verification activities.

## Working with this repository

1. Fork the repository.
2. Clone your fork using GitHub Desktop.
3. Add native design files only if they can legally and safely be shared, and document the Cadence version, PDK setup, and dependencies.
4. Keep new screenshots in the appropriate `images/` subfolder; put layout-only material in `layouts/`.
5. Update this README when a block, parameter, test, or verification result changes. Clearly label simulated, measured, and planned results.

## Important reproducibility note

Cadence gpdk090 is a technology library and may be subject to separate licensing and access restrictions. This repository does not redistribute the PDK. Collaborators must obtain authorized access to the required PDK and recreate/open the native design database separately.

## Digitally redrawn architecture and circuit notes

The following diagrams are clean, typed redraws of the handwritten architecture notes in the presentation. They are explanatory diagrams, not extracted Cadence netlists or transistor-level schematics.

### System architecture

![Digital system architecture](docs/digital_diagrams/system_architecture_digital.png)

### Hamming encoder

![Digital Hamming encoder](docs/digital_diagrams/hamming_encoder_digital.png)

The standard Hamming (7,4) placement used in this reference is `[P1, P2, D1, P4, D2, D3, D4]`. With even parity:

- `P1 = D1 XOR D2 XOR D4`
- `P2 = D1 XOR D3 XOR D4`
- `P4 = D2 XOR D3 XOR D4`

### Hamming decoder

![Digital Hamming decoder](docs/digital_diagrams/hamming_decoder_digital.png)

The syndrome is `S4 S2 S1`. A zero syndrome means no single-bit error is indicated; values 001 through 111 identify bit positions 1 through 7 for single-bit correction.

### 6T SRAM cell and column peripherals

![Digital 6T SRAM cell](docs/digital_diagrams/six_transistor_sram_digital.png)

![Digital SRAM peripheral operation](docs/digital_diagrams/sram_peripheral_operation_digital.png)

These redraws summarize the functional topology. Refer to the corresponding schematic captures for the actual transistor connections and pin names.

## 2-to-4 row decoder test

The row decoder takes address inputs `A1` and `A0`, along with the decoder enable, and selects one of four row outputs. The conventional active-HIGH truth table is:

| Enable | A1 | A0 | S0 | S1 | S2 | S3 | Selected row |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | Row 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | Row 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | Row 2 |
| 1 | 1 | 1 | 0 | 0 | 0 | 1 | Row 3 |
| 0 | X | X | 0 | 0 | 0 | 0 | None |

Boolean expressions (for active-HIGH outputs) are `S0 = EN·A1'·A0'`, `S1 = EN·A1'·A0`, `S2 = EN·A1·A0'`, and `S3 = EN·A1·A0`. Confirm the enable polarity against the actual Cadence symbol before reusing these equations: the project waveform labels and top-level control naming may use an active-LOW convention.

**Simulation evidence:** `images/characterization/slide_17_capture_1.png` is the Virtuoso transient response for the `AP_Labs_2X4_Row_Address_Decoder_V1` test. It displays `A0`, `A1`, `WE`, and the four row-select outputs over the test interval. The input address is stepped through its binary combinations and the output traces show the corresponding selection windows. The screenshot is retained as evidence; this table is the logical reference, not a numerical waveform measurement.

## Sense-amplifier sizing and characterization notes

| Device group / parameter | Recorded setting | Interpretation |
|---|---:|---|
| Technology | gpdk090 | Cadence educational process-design kit |
| Supply | 1.2 V | Project supply voltage |
| PMOS differential pair | W = 120 nm, L = 100 nm | Recorded schematic sizing |
| NMOS differential pair | W = 240 nm, L = 100 nm | Recorded schematic sizing |
| Sense enable | SE active HIGH | Enables the sensing stage |
| Bitline capacitance | 15 fF per bitline | Corrected characterization value; an earlier pF entry was erroneous |
| Sense-amplifier topology | Current-mirror-based differential amplifier | Do not describe it as a cross-coupled latch sense amplifier |
| Tail / enable device | Not specified in the available sizing record | Confirm from the Virtuoso schematic before documenting a width |

**How to interpret the sizing:** the PMOS and NMOS dimensions above are the recorded differential-pair dimensions, not a complete sizing table for every transistor in the amplifier. The bottom enable/tail device must be read from the actual schematic. When sweeping its width, keep the remaining devices, bitline load, input differential, and stimulus fixed; compare SE-to-output delay, peak supply current, and integrated energy rather than assuming a larger device is always better.

**Timing definition:** report the SE-to-output delay using consistent voltage thresholds (for example, 50% of VDD on both SE and SENSE_OUT). If measuring from bitline differential to output, separately state the differential threshold and the instant at which SE is asserted. These are different timing metrics.

## Other recorded SRAM settings

| Item | Setting / note |
|---|---|
| Bitcell | 6T SRAM |
| Array organization | 4 rows × 7 columns |
| Wordline | Active HIGH |
| Precharge | `PRE_EN` active LOW (0 enables precharge) |
| Write driver | `WE` controls the write driver; keep it disabled during read |
| Sense amplifier | `SE` active HIGH; keep it disabled during write |
| Read bitline preparation | Precharge BL and BLB before asserting the selected WL |
| Write sequence | Disable precharge and sensing, drive complementary BL/BLB, assert WL, then lower WL before disabling the write driver |

The repository records only values supported by the project notes and captures. Unspecified transistor dimensions, exact timing limits, and unreported simulation results are intentionally left blank rather than inferred.
