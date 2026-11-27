# Solar-Powered Avian Telemetry Node (`solar-airtag`)

A compact, 4-layer KiCad 10 PCB design for a lightweight, solar-harvesting Sub-GHz avian wildlife telemetry tag. The hardware integrates an `STM32WL55JCIx` wireless SoC, an `e-peas AEM10941` solar MPPT PMIC, and an `LIS2DW12TR` ultra-low-power 3-axis accelerometer onto a single-sided `22.0 × 26.0 mm` board designed for JLCPCB fabrication.

> **Project Stage Notice:** The electrical schematic, custom footprints, 4-layer PCB layout, ERC/DRC checks, and JLCPCB manufacturing outputs (Gerbers, drills, BOM, and CPL) are complete. The board has **not yet been fabricated, assembled, programmed, or bench-tested**, and all numerical mass, power, and RF figures below are preliminary, approximate, AI-assisted design targets rather than measured hardware results.

---

## 1. Current Project Status

| Area | Status | Details & Repository Files |
| :--- | :--- | :--- |
| **Hardware Schematic & Layout** | **Complete (KiCad 10.0.5)** | Full schematic ([`solar-airtag-kicad.kicad_sch`](solar-airtag-kicad/solar-airtag-kicad.kicad_sch), [`solar-airtag-kicad.pdf`](solar-airtag-kicad/solar-airtag-kicad.pdf)), custom symbols/footprints/3D STEP models ([`libraries/`](solar-airtag-kicad/libraries)), and routed 4-layer PCB ([`solar-airtag-kicad.kicad_pcb`](solar-airtag-kicad/solar-airtag-kicad.kicad_pcb)) |
| **Design Rule & Fabrication Outputs** | **Complete (Pre-Order)** | `0`-error ERC ([`solar-airtag-kicad-erc.rpt`](solar-airtag-kicad-erc.rpt)) & DRC ([`solar-airtag-kicad-drc.rpt`](solar-airtag-kicad-drc.rpt)), 4-layer Gerbers + drills ([`gerber/`](solar-airtag-kicad/gerber), [`solar-airtag-gerbers.zip`](solar-airtag-kicad/solar-airtag-gerbers.zip)), LCSC BOM ([`solar-airtag-bom.csv`](solar-airtag-kicad/solar-airtag-bom.csv)), and CPL ([`solar-airtag-cpl.csv`](solar-airtag-kicad/solar-airtag-cpl.csv)) |
| **Mass, Power & RF Modeling** | **Preliminary / Unverified** | Approximate datasheet-based targets and preliminary AI-assisted design estimates; no bench or VNA measurements yet |
| **Firmware & Ground Receiver** | **Not Started** | STM32WL55 firmware, LIS2DW12 driver, and live RF ground receiver/TDoA backend have not yet been implemented |
| **Hardware Bring-Up & Field Testing** | **Not Started** | PCB fabrication/SMT assembly, power profiling, RF matching verification, SLA enclosure build, and range/field tests remain to be done |

---

## 2. Motivation & Design Targets

Wildlife tracking tags for small-to-medium birds (such as American Kestrels or migratory shorebirds) face tight payload mass limits—commonly cited around **3–5% of body mass**—to avoid impairing flight or foraging behavior. Many off-the-shelf GPS/satellite tags exceed 15 g, rely on primary (non-rechargeable) batteries, and cost well over \$1,000 per unit.

This hardware design explores an alternative approach built around three design goals:
* **Low Payload Mass:** Target an all-up assembled node under **8.0 g** (rough preliminary budget ~6.4 g) using a thin `0.8 mm` 4-layer PCB, small SMD passives, and solder pads instead of connectors.
* **Solar-Assisted Longevity:** Pair a small flexible solar cell and MPPT energy-harvesting PMIC with a miniature LiPo buffer and deep-sleep peripherals so short telemetry bursts can be sustained over long deployments.
* **Compact Fabrication-Ready Layout:** Fit the entire RF, sensing, and power-management electronics onto a single-sided SMT PCB manufacturable with standard JLCPCB 4-layer tolerances.

---

## 3. Hardware Architecture & Component Choices

```mermaid
flowchart LR
    SP["3V Flexible Solar Cell<br/>(TP_SOLAR_POS1 / NEG1)"] -->|"SRC"| PMIC["e-peas AEM10941<br/>MPPT Solar PMIC (U3, QFN-28)"]
    BAT["3.7V 35 mAh LiPo Buffer<br/>(TP_BATT_POS1 / NEG1)"] <-->|"BATT / VBAT"| PMIC
    PMIC -->|"+3V3 (HVOUT 3.3V LDO)"| MCU["STM32WL55JCIx SoC<br/>(U1, UFBGA-73 + Internal SMPS)"]
    PMIC -->|"+3V3"| IMU["LIS2DW12TR IMU<br/>(U2, LGA-12)"]
    IMU -->|"INT1 -> PA0 (Motion Wake)"| MCU
    IMU <-->|"SPI1 (PA4-PA7)"| MCU
    BAT -.->|"1M / 1M Divider -> PA1 ADC"| MCU
    MCU -->|"RFO_HP -> 100pF + Pi-Match"| ANT["TP_ANT1 SMD Pad<br/>(Wire Monopole)"]
```

### Key Components Selected

| Subsystem | Part / Value | Package / Footprint | Role in Design |
| :--- | :--- | :--- | :--- |
| **MCU & Sub-GHz Radio (`U1`)** | STMicroelectronics `STM32WL55JCIx` | `ST_UFBGA-73` (`5.0 × 5.0 mm`, `0.5 mm` pitch) | Dual-core Arm Cortex-M4/M0+ with integrated Sub-GHz (LoRa/FSK) radio and internal SMPS buck converter (`L2` `2.2 µH`) |
| **Solar Harvester / PMIC (`U3`)** | e-peas `AEM10941` | `QFN-28` (`5.0 × 5.0 mm`, custom library footprint) | MPPT boost harvester (`L1` `22 µH`, `C1` `22 µF` reservoir), LiPo charge/discharge protection, and regulated `3.3 V` `HVOUT` LDO (`ENLV` tied to `GND`) |
| **Motion Sensor (`U2`)** | STMicroelectronics `LIS2DW12TR` | `LGA-12` (`2.0 × 2.0 mm`, custom library footprint) | Ultra-low-power 3-axis MEMS accelerometer on `SPI1`, configured to trigger hardware wakeups via `INT1` → `PA0` |
| **Clocking (`Y1`, `Y2`)** | `32 MHz` 4-pin shielded crystal (`Y1`) & `32.768 kHz` crystal (`Y2`) | `3.2 × 2.5 mm` & `3.2 × 1.5 mm` SMD | Radio HSE timing (`10 pF` load caps `C21`/`C22`, shield pins grounded) and RTC LSE sleep timing (`6.8 pF` caps `C23`/`C24`) |
| **RF Front-End** | `100 pF` DC block (`C26`) + `3.3 nH` (`L3`) & `2 × 1.5 pF` (`C27`/`C28`) | `0402` SMD (`C0G` / RF inductor) | `50 Ω` microstrip feed from `RFO_HP` through a 3-element Π-matching network to wire monopole pad `TP_ANT1` |
| **Passives & Interfaces** | `25 × 0402`, `6 × 0603`, `3 × 0805`, `8` SMD pads | Top-side (`F.Cu`) SMD only | Decoupling banks, `1 MΩ / 1 MΩ` `VBAT` ADC divider (`R1`/`R2`), and zero-mass solder/SWD pads (`TP_*`) |

---

## 4. Engineering Trade-Offs

1. **Sub-GHz Beacon (Ground TDoA Concept) vs. Onboard GPS**
   * Onboard GNSS receivers typically require sustained tens of milliamps for many seconds during cold-start fixes plus a bulky ceramic patch antenna, which pushes both battery size and hardware mass well past an 8 g budget.
   * This design eliminates GPS silicon entirely in favor of short Sub-GHz RF bursts aimed at a future ground-based Time-Difference-of-Arrival (TDoA) receiver network. *(Note: the ground receiver array and TDoA backend have not been built yet.)*
2. **Integrated `STM32WL55JCIx` (`UFBGA-73`) vs. Discrete MCU + Transceiver / Larger Package**
   * Combining the MCU and Sub-GHz transceiver in one SoC removes external SPI radio routing, duplicate decoupling, and extra crystal area.
   * Selecting the `5 × 5 mm` `UFBGA-73` package instead of a `7 × 7 mm` `UFQFPN-48` cuts the MCU footprint area roughly in half (`25 mm²` vs. `49 mm²`) and provides dedicated RF/SMPS ground balls near the matching network.
3. **MPPT Solar PMIC (`AEM10941`) + Internal SMPS vs. Linear Regulation**
   * Miniature flexible solar panels produce low, rapidly varying voltages under partial sun or canopy shade where standard linear battery chargers cannot harvest effectively.
   * The `AEM10941` handles MPPT boost harvesting (`L1` `22 µH`), hardwired LiPo overcharge/overdischarge limits (`CFG[2:0]`), and `+3V3` regulation (`HVOUT`, with the unused `1.8 V` `LVOUT` regulator disabled), while the STM32WL55's internal SMPS buck (`L2` `2.2 µH`) reduces active core supply draw.
4. **Hardware Motion Interrupt (`INT1` → `PA0`) vs. Periodic Sensor Polling**
   * Polling an accelerometer over SPI on a frequent timer wakes the MCU unnecessarily. Connecting `LIS2DW12TR` `INT1` directly to `PA0` lets the MCU remain in deep sleep until a motion threshold is crossed, supplemented only by low-frequency RTC heartbeats.
5. **Single-Sided `0402`/`0603` Passives & Zero-Mass SMD Pads vs. Connectors**
   * Every component (`38` BOM parts + `8` pads = `46` footprints) is placed on the top layer (`F.Cu`) for single-pass SMT assembly.
   * `1.5 mm` SMD solder pads (`TP_SOLAR_POS1/NEG1`, `TP_BATT_POS1/NEG1`, `TP_ANT1`) and `1.0 mm` SWD programming pads (`TP_SWCLK1`, `TP_SWDIO1`, `TP_NRST1`) replace JST sockets and 2.54 mm headers to save mass, Z-height, and board area.

---

## 5. PCB Layout, Stackup & EDA Verification

### Physical Board & Routing Summary
* **Dimensions & Stackup:** **4-layer**, **22.0 × 26.0 mm** routed outline (`Edge.Cuts` with `2 mm` corner radii; `22.2 × 26.2 mm` outer bounding box in [`.gbrjob`](solar-airtag-kicad/gerber/solar-airtag-kicad-job.gbrjob)), `0.8 mm` nominal FR4 thickness targeting JLCPCB 4-layer tolerances. *(An earlier `20 × 25 mm` target was expanded to `22 × 26 mm` during layout to accommodate clean routing and edge clearances.)*
* **Layer Assignment:**
  * `F.Cu` (L1): Single-sided SMD components, `0.09 mm` BGA escape routing, `0.187 mm` `RF_50OHM` trace, and wider `0.30–0.35 mm` power/switching nets (`+3V3`, `/VBAT`, `/SMPS_LX`, `SRC`, `BOOST`, `SWBOOST`).
  * `In1.Cu` (L2): Solid `GND` reference plane beneath the top layer.
  * `In2.Cu` (L3): `+3V3` power distribution plane.
  * `B.Cu` (L4): Secondary signal escapes (`39` trace segments) and `GND` copper pour.
* **Vias & Decoupling:** `54` through-vias (`0.4 mm` diameter / `0.2 mm` drill) stitching `GND`, `+3V3`, and signal escapes; split decoupling capacitors (`13 × 100 nF`, `1 × 1 µF`, `3 × 4.7 µF`, `3 × 10 µF`, `1 × 22 µF`) placed locally around the digital `VDD`, RF/analog (`VDDRF`, `VDDPA`, `VDDA`), and PMIC rails.

### ERC, DRC & Fabrication Artifacts

| Check / Deliverable | Result | Details & File |
| :--- | :--- | :--- |
| **Electrical Rules Check (ERC)** | **0 Errors** | `6` benign pin-to-pin warnings from hardwired `U3` configuration pins (`CFG[2]`, `CFG[0]`, `SELMPP[1:0]`, `PRIM`, `BAL`) connected to `GND` via `#FLG02` ([`solar-airtag-kicad-erc.rpt`](solar-airtag-kicad-erc.rpt)) |
| **Design Rules Check (DRC)** | **0 Errors** | `0` unconnected pads, `0` footprint errors (`2` minor warnings for `0.4–0.5 mm` silkscreen text height vs. `0.8 mm` minimum rule) against `0.09 mm` min track/clearance and `0.2 mm` drill rules ([`solar-airtag-kicad-drc.rpt`](solar-airtag-kicad-drc.rpt)) |
| **Gerbers & Drill Files** | **Generated** | 4-layer copper/mask/paste/silk/outline Gerbers + `PTH`/`NPTH` Excellon drills ([`gerber/`](solar-airtag-kicad/gerber), [`solar-airtag-gerbers.zip`](solar-airtag-kicad/solar-airtag-gerbers.zip)) |
| **Assembly Files (BOM / CPL)** | **Generated** | `38` LCSC-indexed SMD components in [`solar-airtag-bom.csv`](solar-airtag-kicad/solar-airtag-bom.csv) and centroid placement in [`solar-airtag-cpl.csv`](solar-airtag-kicad/solar-airtag-cpl.csv) |
| **Schematic PDF** | **Generated** | Full single-sheet KiCad 10.0.5 export ([`solar-airtag-kicad.pdf`](solar-airtag-kicad/solar-airtag-kicad.pdf)) |

---

## 6. Preliminary Design Estimates (Approximate / AI-Assisted — Unverified)

> **Important Note:** All numbers in this section are **preliminary, approximate design estimates** based on component datasheet specifications and AI-assisted design estimation tools. I did not personally derive the underlying microstrip or energy-balance equations by hand, and **none of these numbers have been measured on physical hardware**.

### Rough Mass Budget Target (Not Yet Weighed)

| Subsystem | Planned / Estimated Item | Preliminary Estimate |
| :--- | :--- | :--- |
| Bare PCB | 4-layer `0.8 mm` FR4 (`22 × 26 mm`) | ~0.8 g |
| Onboard Electronics | `STM32WL55`, `LIS2DW12`, crystals, passives | ~0.6 g |
| Solar Harvester + Cell | `AEM10941` + `3 V` flexible solar panel (e.g., PowerFilm MP3-37) | ~0.7 g |
| Battery Buffer | `3.7 V` `35 mAh` miniature LiPo pouch cell | ~1.8 g |
| Wire Antenna | Short quarter-wave wire soldered to `TP_ANT1` | ~0.3 g |
| Protective Housing | Planned thin-wall SLA 3D-printed resin enclosure | ~2.2 g |
| **Estimated Total** | **Pre-fabrication target (vs. `<8.0 g` avian payload goal)** | **~6.4 g** |

### Preliminary Power, Energy & RF Targets
* **Sleep & Energy Balance:** Using rough datasheet and assumed operational placeholders (`~2.5 µA` target sleep draw, `50` short `20 mA / 50 ms` TX bursts/day, and an assumed `350 µA` peak solar input over a `6 h` window at `85%` PMIC efficiency), preliminary AI-assisted calculations suggest ~`74 µAh/day` consumed vs. ~`1,136 µAh/day` harvested, leaving substantial margin on paper for a `35 mAh` LiPo cell. Actual sleep current, quiescent losses, solar yield under real feather/canopy shading, and TX energy remain to be profiled on a bench power analyzer.
* **RF Trace & Matching:** Based on an AI-assisted microstrip estimate for a thin `0.8 mm` 4-layer JLCPCB stackup (`L1` to `L2` prepreg ~`0.10 mm`), the `RF_50OHM` net class in KiCad was routed at `0.187 mm` trace width (`0.2 mm` clearance), and the wire monopole target length for `915 MHz` is approximately `~8.2 cm`. The Π-network values currently on the BOM (`100 pF` DC block, `3.3 nH` series `L3`, `1.5 pF` shunt `C27`/`C28`) are **initial starting placeholders** and will require VNA `S11` tuning once boards are fabricated.

---

## 7. Repository Structure

```text
solar-airtag/
├── README.md                                  # Project overview, trade-offs, layout summary, and verification status
├── solar-airtag-kicad-erc.rpt                 # KiCad ERC report (0 errors, 6 grounded-config pin warnings)
├── solar-airtag-kicad-drc.rpt                 # KiCad DRC report (0 errors, 2 silkscreen height warnings)
└── solar-airtag-kicad/                        # KiCad 10.0.5 project & fabrication package
    ├── solar-airtag-kicad.kicad_sch           # Electrical schematic
    ├── solar-airtag-kicad.kicad_pcb           # Routed 4-layer PCB (22.0 x 26.0 mm)
    ├── solar-airtag-kicad.kicad_pro           # KiCad project settings, net classes & design rules
    ├── solar-airtag-kicad.pdf                 # Exported schematic PDF
    ├── solar-airtag-bom.csv                   # LCSC-indexed Bill of Materials (38 SMD parts)
    ├── solar-airtag-cpl.csv                   # Component Placement List (centroid file)
    ├── solar-airtag-gerbers.zip               # Packaged Gerber + drill files for JLCPCB
    ├── gerber/                                # Individual 4-layer Gerber, Excellon drill, and .gbrjob files
    └── libraries/                             # Custom symbols, footprints, and 3D STEP models (AEM10941, LIS2DW12TR)
```

---

## 8. Next Steps

1. **Fabrication & SMT Assembly:** Order `0.8 mm` 4-layer ENIG/HASL prototypes and top-side assembly from JLCPCB using [`solar-airtag-gerbers.zip`](solar-airtag-kicad/solar-airtag-gerbers.zip), [`solar-airtag-bom.csv`](solar-airtag-kicad/solar-airtag-bom.csv), and [`solar-airtag-cpl.csv`](solar-airtag-kicad/solar-airtag-cpl.csv) (optionally bumping the two `0.4–0.5 mm` silkscreen labels in a minor revision).
2. **Firmware Bring-Up:** Create an STM32CubeIDE / HAL project for `STM32WL55JCIx` to implement the `LIS2DW12TR` SPI1 driver, `EXTI0` motion wakeup, `Stop2` low-power sleep, `VBAT` ADC sampling, and Sub-GHz packet TX.
3. **Bench Characterization & Tuning:**
   * Measure actual sleep and TX burst current profiles (e.g., with a Nordic PPK2).
   * Verify `AEM10941` solar harvesting, MPPT behavior, and LiPo overcharge/discharge cutoffs.
   * Measure antenna/board return loss (`S11`) on a VNA and retune `C27`, `L3`, and `C28` as needed.
   * Design and weigh the SLA resin enclosure and verify total assembled payload mass.
