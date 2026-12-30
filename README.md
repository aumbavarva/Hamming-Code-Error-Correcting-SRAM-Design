# Design and Implementation of Hamming Code-Based Error-Correcting SRAM

A transistor-level SRAM and error-correction design study implementing a **4-row × 7-column memory array** protected by **Hamming (7,4)** coding. The project combines a custom 6T SRAM bitcell and peripheral circuitry with encoder, decoder, row-selection, read-register, and bit-flip-injection logic. This README is intended to serve as the project's technical report and repository guide.

> **Implementation scope:** The repository contains project documentation, hand-drawn design notes, Cadence schematic screenshots, simulation/characterization captures, and selected layout images. It does not contain the native Cadence Virtuoso database, editable cellviews, PDK, netlists, or ADE state files. Screenshots are evidence/reference material, not editable design sources.

## 1. Project objective

Design an error-correcting SRAM using Hamming code. A 4-bit information word is encoded into a 7-bit codeword, stored in a 4 × 7 SRAM array, and decoded after read. The decoder computes the syndrome and corrects a single-bit error. A bit-flip injection path deliberately toggles a selected stored bit so the single-bit correction mechanism can be evaluated.

The main goals were:

- Develop the Hamming (7,4) encoder and syndrome-based decoder.
- Design and test a transistor-level 6T SRAM cell for hold, read, and write behaviour.
- Design the SRAM peripherals: precharge, write driver, sense amplifier, row decoder, and read register.
- Integrate four rows and seven codeword bit-columns into a 4 × 7 memory architecture.
- Add a bit-flip injection path and examine single-bit error correction.
- Characterize read stability, bitline differential, decoder timing, and sense-amplifier sizing.

## 2. System architecture

The system flow is: 4-bit input → Hamming encoder → 7-bit codeword → SRAM write path → 4 × 7 SRAM array. During read, the selected seven-bit codeword is sensed and latched, passed to the Hamming decoder, and corrected data bits are presented at the output. The injection path selects one of the seven stored bits and toggles it for error-correction testing.

![Hand-drawn system block diagram](docs/handwritten_diagrams/system_block_diagram.jpg)

The original hand-drawn architecture and circuit illustrations are deliberately retained. They are not replaced by generic generated diagrams.

## 3. Hamming (7,4) coding

The encoder accepts four data bits and generates three parity bits. For the conventional even-parity placement `[P1, P2, D1, P4, D2, D3, D4]`, the parity equations are:

- `P1 = D1 ⊕ D2 ⊕ D4`
- `P2 = D1 ⊕ D3 ⊕ D4`
- `P4 = D2 ⊕ D3 ⊕ D4`

The parity-check results form a three-bit syndrome. A zero syndrome indicates no single-bit error; a non-zero syndrome identifies the bit position for single-bit correction under the assumed Hamming (7,4) convention. The decoder uses the syndrome to control correction XOR logic and recover the four information bits.

### Encoder design reference

![Hand-drawn Hamming encoder logic](docs/handwritten_diagrams/hamming_encoder_logic.jpg)

Cadence schematic: `images/schematics/slide_05_schematic_1.png`.

### Decoder design reference

![Hand-drawn Hamming decoder logic](docs/handwritten_diagrams/hamming_decoder_logic.jpg)

Cadence schematic: `images/schematics/slide_07_schematic_1.png`.

**Error-correction scope:** Hamming (7,4) provides single-bit error correction. This project description does not claim guaranteed correction of arbitrary multi-bit errors.

## 4. SRAM bitcell and peripheral circuits

### 4.1 Six-transistor SRAM cell

The bitcell is a conventional 6T SRAM cell consisting of two cross-coupled CMOS inverters and two access NMOS transistors controlled by the wordline. The cross-coupled inverters retain the state while the wordline is low. During read/write access, the access devices connect the internal storage nodes to BL and BLB.

![Hand-drawn 6T SRAM cell](docs/handwritten_diagrams/6t_sram_cell.jpg)

Cadence schematic: `images/schematics/slide_09_schematic_1.png`.

### 4.2 Precharge circuit

The precharge circuit prepares BL and BLB before a read. In the project control convention, `PRE_EN` is active LOW: `PRE_EN = 0` enables precharge and `PRE_EN = 1` releases the precharge devices. The bitlines should be precharged before asserting the selected wordline.

![Hand-drawn precharge circuit](docs/handwritten_diagrams/precharge_circuit.jpg)

Cadence schematic: `images/schematics/slide_11_schematic_1.png`.

### 4.3 Sense amplifier

The design uses a **current-mirror-based differential sense amplifier**. It detects the small voltage difference developed between BL and BLB. `SE` is active HIGH. The amplifier is enabled after sufficient bitline differential has developed; the output is captured while valid.

![Hand-drawn sense amplifier](docs/handwritten_diagrams/sense_amplifier.jpg)

Cadence schematic: `images/schematics/slide_13_schematic_1.png`.

### 4.4 Write driver

The write driver drives complementary bitline values based on the input data. It must be disabled during a read. During a write, precharge and sense amplification remain disabled while the write driver establishes BL/BLB and the selected wordline is active.

![Hand-drawn write driver](docs/handwritten_diagrams/write_driver.jpg)

Cadence schematic: `images/schematics/slide_15_schematic_1.png`.

### 4.5 Column-level organization

![Hand-drawn SRAM column architecture](docs/handwritten_diagrams/sram_column_architecture.jpg)

The column-level schematic captures and combined system views are provided below as design evidence. Pin names and implementation details should be checked against the native Virtuoso cellviews when available.

| Block | Schematic reference |
|---|---|
| Row decoder | `images/schematics/slide_16_schematic_1.png` |
| 4 × 1 SRAM / column-level circuit | `images/schematics/slide_20_schematic_1.png` |
| 4 × 1 SRAM peripheral detail | `images/schematics/slide_20_schematic_2.png` |
| 3 × 8 column decoder | `images/schematics/slide_26_schematic_1.png` |
| D flip-flop | `images/schematics/slide_27_schematic_1.png` |
| D flip-flop register | `images/schematics/slide_28_schematic_1.png` |
| Seven-bit injection register | `images/schematics/slide_29_schematic_1.png` |
| Combined 4 × 7 SRAM | `images/schematics/slide_31_schematic_1.png` |
| Final integrated circuit | `images/schematics/slide_32_schematic_1.png` |

## 5. Design parameters

| Parameter | Project setting / description |
|---|---|
| Technology | Cadence gpdk090 |
| Supply voltage | 1.2 V |
| Memory organization | 4 rows × 7 columns |
| ECC | Hamming (7,4) |
| Information width | 4 bits |
| Parity width | 3 bits |
| Codeword width | 7 bits |
| SRAM bitcell | 6T cross-coupled cell |
| Bitline capacitance used in corrected characterization setup | 15 fF per bitline |
| Wordline | Active HIGH |
| Sense-amplifier enable | `SE` active HIGH |
| Precharge control | `PRE_EN` active LOW (`0` = precharge ON) |
| Write driver enable | `WE` controls write driver; keep disabled during read |
| Sense-amplifier topology | Current-mirror-based differential amplifier |

Transistor dimensions and timing depend on the specific schematic and testbench. The detailed sizing experiments and raw handwritten notes are transcribed in [SRAM characterization notes](docs/characterization_notes.md).

## 6. Read and write operation

### 6.1 Write operation

1. Apply the two-bit row address (`A1`, `A0`) and the four input data bits (`IN4`–`IN1`). The presentation specifies `EN = 0` for the normal memory access path; confirm the exact enable polarity at the integrated symbol.
2. The Hamming encoder generates three parity bits and forms a seven-bit codeword.
3. Precharge is released before writing (`PRE_EN = 1`).
4. Enable the write path (`WE` and the selected row/write control as named in the integrated schematic).
5. The write driver establishes complementary BL/BLB values.
6. Assert the selected wordline and allow the cell to settle to the new state.
7. Lower the wordline before disabling the write driver or re-enabling precharge.

### 6.2 Read operation

1. Disable the write driver (`WE = 0`) and keep the sense amplifier disabled (`SE = 0`).
2. Precharge BL and BLB (`PRE_EN = 0`), then release precharge (`PRE_EN = 1`).
3. Assert the selected wordline. The stored data causes a small differential to develop on BL/BLB.
4. Enable the sense amplifier (`SE = 1`) after the bitline differential is sufficient.
5. Wait for a valid sense output and clock the read DFF/latch while the output is valid.
6. Disable the sense amplifier and lower the selected wordline in the required safe sequence.
7. Pass the captured seven-bit codeword to the Hamming decoder; the decoder checks the syndrome and corrects a single-bit error if present.
8. Present the four recovered data bits (`Q1`–`Q4`).

### 6.3 Bit-flip injection

1. Read the selected codeword and capture it in the seven-bit register.
2. Set the injection control (`EN = 1` as specified in the presentation) and select the bit using `C2`, `C1`, and `C0`.
3. The XOR-based injection logic toggles the selected bit.
4. Write the modified seven-bit word back to the SRAM through the write driver and selected row path.
5. On the next read, the captured codeword contains the injected bit error. The Hamming decoder should identify and correct the single-bit error so that the recovered four-bit data matches the original data.

## 7. Verification and characterization

### 7.1 Row decoder functional test

The 2-to-4 row decoder selects one of four rows from `A1` and `A0`. The truth table below assumes active-HIGH enable and active-HIGH row outputs; verify enable polarity against the actual Cadence symbol.

| Enable | A1 | A0 | S0 | S1 | S2 | S3 | Selected row |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | Row 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | Row 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | Row 2 |
| 1 | 1 | 1 | 0 | 0 | 0 | 1 | Row 3 |
| 0 | X | X | 0 | 0 | 0 | 0 | None |

The measured timing observations transcribed from the notebook are:

| Test | Address transition (transcribed) | Output transition | Recorded delay |
|---:|---|---|---:|
| 1 | Control/WE transition; address annotation unclear | `tPLH` entry | approx. 77.66 ps |
| 2 | `00 → 01` | `S0: 1 → 0` (`tPHL`) | approx. 82.34 ps |
| 2 | `00 → 01` | `S1: 0 → 1` (`tPLH`) | approx. 53.95 ps |
| 3 | `01 → 10` (interpreted from handwritten arrows) | `S1: 1 → 0` (`tPHL`) | approx. 61.9 ps |
| 3 | `01 → 10` (interpreted from handwritten arrows) | `S2: 0 → 1` (`tPLH`) | approx. 70.4 ps |

The first and third test address annotations are not fully legible. These values are preserved as approximate notebook transcriptions and should be rechecked against the original ADE waveform before being treated as final timing specifications. See [typed characterization notes](docs/characterization_notes.md) and the original notebook page at `docs/handwritten_diagrams/decoder_timing_notes.webp`.

**Decoder simulation capture:**

![2-to-4 decoder transient response](images/characterization/slide_17_capture_1.png)

### 7.2 Sense-amplifier sizing and bitline differential

The handwritten sizing notes compare two configurations:

| Configuration | NMOS width | PMOS width | Enable-device notes | Observation |
|---|---:|---:|---|---|
| Trial 1 | 360 nm | 240 nm | Not clearly recorded | Initial trial; note mentions small BL/BLB variation affecting bit-change behaviour. |
| Trial 2 | 240 nm | 120 nm | `SE NMOS = 480 nm`; `SE PMOS = 240 nm` | Used for the recorded 15 fF bitline-capacitance observations. |

The notes record the bitline differential as:

\[
\Delta V_{BL}=1.1956-1.1467=0.0489\;\text{V}=48.9\;\text{mV}
\]

Additional timing observations from the handwritten page are approximately 1.85 ps (240 nm label), 1.9 ps (280 nm label), and 10 ps (120 nm label). Because the exact device/edge mapping is not completely clear, these are reproduced as recorded observations rather than asserted as universal sense-amplifier delays. The notes also list approximately 0.1 ns before SE and 0.027 ns (27 ps) sensing time for the 15 fF setup.

![Handwritten sense-amplifier sizing and read-margin notes](docs/handwritten_diagrams/sense_amplifier_and_read_margin_notes.webp)

### 7.3 Butterfly curve and SRAM stability

The project presentation includes a DC butterfly-curve capture used in the SRAM stability investigation. The plot shows the two inverter transfer characteristics in the butterfly-style comparison. The figure is retained as captured from the presentation; no numerical SNM value is claimed here because the largest-square extraction is not explicitly documented in the available slide.

![Butterfly curve capture from the project presentation](images/characterization/slide_23_capture_1.jpg)

The read-stability DC response plots `Q`, `QB`, and `WL`. The marked values are approximately `Q = 198.279 mV` and `QB = 1.1529 V`. The handwritten notes calculate a dynamic read margin of approximately `0.710 − 0.1982 = 0.5118 V`. This is reported as the project's dynamic read-margin calculation, not relabelled as formal butterfly-derived RSNM.

![Read-operation cell stability DC response](images/characterization/slide_24_capture_1.png)

### 7.4 Hold, read, and write stability concepts

- **Hold SNM (HSNM):** static noise tolerance while the wordline is LOW and the cell is retaining data. It is extracted from the hold-mode butterfly curve using the largest square that fits between the two inverter VTCs.
- **Read SNM (RSNM):** static noise tolerance under read bias, with the wordline asserted and bitlines precharged. It is generally lower than HSNM because access transistors disturb the internal storage nodes.
- **Write margin / write trip:** indicates how readily the cell can be forced into the opposite state during a write. The recorded `V_trip = 0.710 V` is retained as a write-trip observation from the notebook.
- **Read-disturb check:** a transient or DC read-biased node-voltage observation can show how far Q/QB move during read. It complements, but does not replace, a formal RSNM butterfly extraction.

### 7.5 DRC/LVS and layout evidence

The presentation reports successful DRC and LVS verification for the encoder and decoder layouts. A screenshot of that evidence is included at `images/characterization/drc_lvs_verification_page_10.png`. The native DRC/LVS reports and databases are not included. Layout images are retained separately under `layouts/` and intentionally **not embedded in this README**.

## 8. Repository contents

```text
.
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── characterization_notes.md
│   └── handwritten_diagrams/
│       ├── system_block_diagram.jpg
│       ├── hamming_encoder_logic.jpg
│       ├── hamming_decoder_logic.jpg
│       ├── 6t_sram_cell.jpg
│       ├── precharge_circuit.jpg
│       ├── sense_amplifier.jpg
│       ├── write_driver.jpg
│       ├── sram_column_architecture.jpg
│       ├── decoder_timing_notes.webp
│       └── sense_amplifier_and_read_margin_notes.webp
├── images/
│   ├── schematics/
│   └── characterization/
└── layouts/                 # Layout images kept out of README
```

## 9. Team and contribution

Project team:
- Aum Bavarva
- Preet Patel
- Om Hirapara

The following is the contribution summary of all the team members.

### 1. Aum's work and contribution

- Architected and critically evaluated the top-level schematic of the complete SRAM system; worked on SRAM cell implementation and schematic-level testing of hold, read, and write behaviour.
- Designed and simulated SRAM peripheral circuitry, investigating read stability, write margin, bitline capacitance, transistor sizing, precharge timing, and sense-amplifier operation to improve read/write behaviour.
- Contributed to the overall memory architecture and design decisions for the bit-flip injection circuit used to evaluate single-bit error correction; assisted with selected layout gates and verification activities.

### 2. Preet's work and contribution

_To be completed by Preet._

### 3. Om's work and contribution

_To be completed by Om._

## 10. Repository use and collaboration

1. Fork the repository on GitHub.
2. Clone the fork using GitHub Desktop.
3. Keep new schematic captures under `images/schematics/` and simulation evidence under `images/characterization/`.
4. Keep layout screenshots and layout-only references in `layouts/`; do not embed layout images in the README.
5. Update `docs/characterization_notes.md` and this README whenever a measured parameter or test result is revised. Label simulated, measured, and estimated values clearly.
6. Do not commit licensed PDK files or confidential institutional design data.

## 11. Reproducibility and limitations

Cadence gpdk090 is a technology library and may be subject to licensing/access restrictions. This repository does not redistribute the PDK or native Virtuoso design database. To reproduce the design, collaborators need authorized access to the same or compatible PDK, Cadence Virtuoso, the original cellviews/netlists, and matching ADE testbenches. The screenshots and typed notes provide design context and evidence, but cannot independently reproduce transistor-level simulations.
