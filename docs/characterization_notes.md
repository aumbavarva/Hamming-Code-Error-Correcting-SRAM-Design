# SRAM characterization notes (typed transcription)

This file is a typed transcription of the two handwritten test-note pages supplied with the project. The original handwritten pages are retained in `handwritten_diagrams/` for traceability. Values marked **approx.** should be checked against the original ADE calculator expressions or saved simulation data before being used as final specifications.

## 1. Sense-amplifier sizing experiments

The notes compare two sizing configurations. The first was recorded as a trial in which a small BL/BLB variation affected the bit-change behaviour. The second configuration was used for the subsequent 15 fF bitline-capacitance characterization.

| Configuration | NMOS width | PMOS width | Additional enable-device notes | Comment |
|---|---:|---:|---|---|
| Trial 1 | 360 nm | 240 nm | Not clearly specified | Initial sizing trial; handwritten note mentions minor BL/BLB variation affecting the bit change. |
| Trial 2 | 240 nm | 120 nm | `SE NMOS = 480 nm`; `SE PMOS = 240 nm` | Configuration associated with the 15 fF bitline-capacitance results below. |

**Common recorded setup:** gpdk090, `VDD = 1.2 V`, and `C_BL = C_BLB = 15 fF` (per-bitline load in the corrected setup). The amplifier is a current-mirror-based differential sense amplifier. The labels above are transcribed from the notes; confirm device identities and channel lengths from the Virtuoso schematic before treating the table as a complete transistor sizing specification.

### Bitline differential

The handwritten calculation is:

\[
\Delta V_{BL}=V_{BL}-V_{BLB}=1.1956-1.1467=0.0489\;\text{V}
\]

Therefore, the recorded input differential is approximately **48.9 mV**.

### Recorded timing observations

| Device-width label in notes | Recorded calculation / observation | Approximate delay |
|---|---|---:|
| 240 nm | `55.050 ns − 55.04815 ns` (handwritten result) | 1.85 ps |
| 280 nm | `55.085 ns − 55.0831 ns` (handwritten result) | 1.9 ps |
| 120 nm | `50.160 ns − 50.150 ns` (handwritten result) | 10 ps |

The handwritten labels do not fully identify which transistor terminal or output transition each timing row refers to. These are therefore retained as **recorded timing observations**, not generalized intrinsic delays. Confirm the exact measurement endpoints and the 280 nm entry against the original waveform/ADE expressions.

For the 15 fF setup, the notes additionally record:

| Timing quantity | Recorded value |
|---|---:|
| Bitline-development / wait interval before SE (handwritten as `two-to-SE`) | approx. 0.1 ns |
| Sensing time | approx. 0.027 ns (27 ps) |

Use consistent thresholds when re-measuring (for example, 50% of VDD for both SE and SENSE_OUT), and state whether the measurement starts at SE assertion or when the BL differential reaches its target value.

## 2. Read-node voltage observations and read margin

The handwritten read-node notes and the presentation's read-stability capture record the following values:

| Quantity | Recorded value |
|---|---:|
| Q node, low-state read observation (`ΔVQ`, as labelled in notes) | approx. 198.27 mV; presentation marker shows 198.279 mV |
| QB node, high-state read observation | approx. 1.1529 V |
| Write-trip voltage (`V_trip`) | 0.710 V |
| Dynamic read-margin calculation | `0.710 V − 0.1982 V = 0.5118 V` |

The notes call `0.710 V` the write margin / trip voltage and use the low-node rise of approximately `0.1982 V` to calculate a **dynamic read margin of approximately 0.5118 V**. This is the project's recorded calculation; it should not be relabelled as a formal butterfly-derived RSNM unless the corresponding DC read-mode SNM extraction has been performed.

### Read-stability waveform

The project presentation includes a DC read-stability plot with `Q`, `QB`, and `WL`. The cursor annotations show approximately `Q = 198.279 mV` and `QB = 1.1529 V` at the marked point. This is useful as a read-disturb voltage observation, but it is not by itself a formal RSNM butterfly extraction.

![Read stability DC response](../images/characterization/slide_24_capture_1.png)

## 3. 2-to-4 row-decoder timing test

The decoder test notes contain three address-transition cases. The following table separates the input transition, output transition, and the delay written in the notebook. The delay figures are transcribed as approximate values; the original waveform should be used to re-check exact cursor positions.

| Test | Address transition | Expected row transition | Output transition measured | Recorded propagation delay |
|---:|---|---|---|---:|
| 1 | `A1A0: 00 → 00` (WE changes 0 → 1 in the note) | Row 0 remains selected / control response | `tPLH` entry | approx. 0.07766 ns (77.66 ps) |
| 2 | `A1A0: 00 → 01` | `S0: 1 → 0`, `S1: 0 → 1` | `tPHL` on S0 | approx. 0.08234 ns (82.34 ps) |
| 2 | `A1A0: 00 → 01` | `S0: 1 → 0`, `S1: 0 → 1` | `tPLH` on S1 | approx. 0.05395 ns (53.95 ps) |
| 3 | `A1A0: 01 → 10` (as interpreted from the handwritten arrows) | `S1: 1 → 0`, `S2: 0 → 1` | `tPHL` on S1 | approx. 0.0619 ns (61.9 ps) |
| 3 | `A1A0: 01 → 10` (as interpreted from the handwritten arrows) | `S1: 1 → 0`, `S2: 0 → 1` | `tPLH` on S2 | approx. 0.0704 ns (70.4 ps) |

**Transcription caution:** Test 1's address annotations and the exact mapping of its `tPLH` measurement are overwritten/unclear in the handwritten image. It is intentionally marked as an uncertain control-response case rather than assigning it a definitive address transition. Test 3's address arrows are interpreted as `01 → 10`; verify against the source waveform before citing it as a measured decoder transition.

### 2-to-4 decoder logical truth table

For active-HIGH row-select outputs and an active-HIGH enable, the expected truth table is:

| Enable | A1 | A0 | S0 | S1 | S2 | S3 | Selected row |
|---:|---:|---:|---:|---:|---:|---:|---|
| 1 | 0 | 0 | 1 | 0 | 0 | 0 | Row 0 |
| 1 | 0 | 1 | 0 | 1 | 0 | 0 | Row 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 0 | Row 2 |
| 1 | 1 | 1 | 0 | 0 | 0 | 1 | Row 3 |
| 0 | X | X | 0 | 0 | 0 | 0 | None |

The exact enable polarity must be checked against the decoder symbol and testbench. The test waveform is retained at `../images/characterization/slide_17_capture_1.png`.
