# Physical Layer Architecture — 10GbE over SFP+

This document describes the complete physical layer stack for the SFP ports on the XC7K325T NIC project, from the XGMII interface down to the optical fibre.

---

![Physical Layer Architecture](images/phy_layer_architecture.png)

---

## Layer Overview

The physical layer is split across three physical locations:

| Location | What lives there |
|----------|-----------------|
| FPGA fabric (LUTs) | PCS — 64b/66b encoder/decoder, elastic buffer |
| FPGA GTX hard block (GTXE2) | PMA — serialiser, deserialiser, CDR, DFE, TX pre-emphasis |
| SFP+ pluggable module | PMD — laser driver, photodetector, TIA, CTLE |
| SFP+ cage | Passive copper connector only — no active components |

---

## TX Path (XGMII → Fibre)

### 1. XGMII Interface
- 64-bit wide, clocked at 156.25 MHz
- Carries both data and control characters (using `TXC` byte-enable signals)
- Throughput: 64 × 156.25 MHz = **10 Gbps**
- Boundary between MAC layer and PCS

### 2. 64b/66b Encoder *(FPGA fabric — PCS)*
- Prepends a **2-bit sync header** to every 64-bit block:
  - `01` = data block
  - `10` = control block (idles, start/end of frame)
- Applies a **self-synchronising scrambler** (polynomial x⁵⁸ + x³⁹ + 1) to the 64 data bits to ensure DC balance and transition density
- The 2-bit header is never scrambled
- Output: 66-bit blocks at a rate that produces **10.3125 Gbps** line rate

### 3. Serialiser *(GTX GTXE2 hard block — PMA)*
- Converts the 64-bit parallel bus from the PCS into a **single-bit serial stream**
- Runs at 10.3125 Gbps
- Reference clock: **156.25 MHz** (for 10GbE), generated externally or via MMCM from the 125 MHz SFP refclk on D6/D5

### 4. TX Pre-emphasis *(GTX GTXE2 hard block — PMA)*
- Boosts high-frequency components of the serial signal to **pre-compensate for PCB trace loss**
- Configurable via Vivado GTX wizard attributes (`TXPREEMPHASIS`, `TXPOSTCURSOR`, `TXMAINCURSOR`)
- Output: CML (Current Mode Logic) differential pair → SFP+ cage pins

### 5. SFP+ Cage *(passive)*
- Routes the CML differential TX pair directly to the SFP+ module gold fingers
- No active components

### 6. TX Pre-emphasis *(inside SFP+ module — PMD)*
- Additional high-frequency boost applied inside the module
- Compensates for the electrical channel between the FPGA pin and the laser driver input

### 7. Laser Driver *(inside SFP+ module — PMD)*
- Converts the electrical serial signal into a **modulated optical signal**
- Drives the laser diode (VCSEL for multimode, DFB for single-mode)
- Output: **optical fibre or DAC twinax cable**

---

## RX Path (Fibre → XGMII)

### 1. Photodetector + TIA *(inside SFP+ module — PMD)*
- **Photodetector** converts incoming light pulses back to a tiny photocurrent
- **TIA (Trans-Impedance Amplifier)** converts the photocurrent to a voltage
- Output: electrical serial signal (still inside the module)

### 2. CTLE Equaliser *(inside SFP+ module — PMD)*
- **Continuous Time Linear Equaliser** — an analogue filter
- Compensates for high-frequency roll-off caused by cable/fibre loss
- Boosts high-frequency content attenuated during transmission
- Output: CML differential RX pair → SFP+ cage → FPGA pin

### 3. SFP+ Cage *(passive)*
- Routes the CML differential RX pair from the module gold fingers to the FPGA GTX RX pin

### 4. CDR — Clock Data Recovery *(GTX GTXE2 hard block — PMA)*
- The received serial stream carries **no separate clock** — the clock is embedded in the data transitions
- CDR uses a **PLL** to lock onto transition edges and regenerate the receive clock
- Produces a clean recovered clock aligned to the incoming data

### 5. DFE — Decision Feedback Equaliser *(GTX GTXE2 hard block — PMA)*
- A **digital adaptive equaliser** that cancels inter-symbol interference (ISI)
- Uses previously decided bits to subtract their contribution from the current sample
- Works with the CDR to produce clean binary decisions from the received waveform

### 6. Deserialiser *(GTX GTXE2 hard block — PMA)*
- Converts the recovered serial bit stream back into a **64-bit parallel word**
- Clocked by the recovered clock from the CDR
- Output goes to the PCS in the FPGA fabric

### 7. 64b/66b Decoder *(FPGA fabric — PCS)*
Two steps:

1. **Block sync** — scans the incoming bit stream for the sync header pattern (`01` or `10`), locks onto 66-bit block boundaries
2. **Descrambler** — applies the inverse of the transmit scrambler polynomial to recover the original 64 data bits

### 8. Elastic Buffer *(FPGA fabric — PCS)*
- The deserialiser is clocked by the **recovered RX clock** (slightly different frequency from the local TX clock due to PPM differences between oscillators)
- Small FIFO that **crosses from the recovered clock domain into the local fabric clock domain**
- Absorbs frequency offset of ±100 ppm between the two endpoints

### 9. XGMII Interface
- 64-bit data delivered to the MAC at **156.25 MHz** in the local clock domain
- Boundary between PCS and MAC layer

---

## Key Clocks

| Clock | Frequency | Source | Used by |
|-------|-----------|--------|---------|
| SFP GTX refclk | 125 MHz | Board pin D6/D5 (differential) | GTX PLL reference |
| XGMII / PCS clock | 156.25 MHz | MMCM from refclk (×1.25) | 64b/66b encoder/decoder |
| Recovered RX clock | ~156.25 MHz | CDR inside GTX | Deserialiser output |

---

## Board-Specific Pin Reference

| Signal | Pin | Notes |
|--------|-----|-------|
| GTX refclk P | D6 | 125 MHz differential |
| GTX refclk N | D5 | 125 MHz differential |
| SFP1 RXP | E4 | GTXE2_CHANNEL_X0Y5 |
| SFP2 RXP | C4 | GTXE2_CHANNEL_X0Y6 |
| SFP1 TX disable | H23 | Drive low to enable TX |
| SFP2 TX disable | H24 | Drive low to enable TX |

> Full schematic: `datasheets/03Kintex7_Base硬件资料/03Kintex7_Base硬件资料/原理图/Kintex7_BaseC_SCH.pdf`
> GTX reference: `datasheets/03Kintex7_Base硬件资料/03Kintex7_Base硬件资料/芯片手册/Kintex/ug476_7Series_Transceivers.pdf`
