# VFD-LV-3PH: Low-Voltage Three-Phase Inverter (KiCad 10)

A three-phase inverter board for a low-voltage induction motor drive with V/f control. It runs from a 12 to 36 V bus and is sized for 5 A per phase.

> **Status: design only. The board has not been fabricated or tested.**
> This is a portfolio project. Every figure below is a design target or a result of a design-rule check, not a measurement.

**Author:** Abderrahmane Messaoudi

![Board top](images/board-top.png)
![Board bottom](images/board-bottom.png)

---

## Specifications (design targets)

| Item | Value |
|---|---|
| Bus voltage | 24 V nominal, 12 to 36 V |
| Phase current | 5 A per phase |
| Control | V/f (scalar) |
| Microcontroller | STM32G431CBT6 (LQFP-48) |
| Gate driver | DRV8323SRTAR (SPI interface), 3 half-bridges |
| Power switches | 1 P-channel MOSFET (input stage), 6 N-channel MOSFETs (inverter), all TO-252 |
| Current sensing | 3 low-side shunts, 10 mΩ, 3 W, 2512 |
| Logic supplies | 5 V buck (LM5164DDAR), 3.3 V LDO (AP2112K-3.3) |
| Board | 100 x 70 mm, 4 layers |
| Tools | KiCad 10.0.8 |

---

## Schematic structure

The schematic has four sheets.

| Sheet | Content |
|---|---|
| Power | Input connector, 10 A fuse, input protection stage, 5 V buck, 3.3 V LDO |
| MCU | STM32G431CBT6, SWD and UART headers, reset and boot, run button |
| GateDrive_PowerStage | DRV8323S, gate resistors, six N-channel MOSFETs, three shunts |
| Sensing_IO | DC bus sense, NTC, speed potentiometer, status LEDs |

A custom symbol for the DRV8323S is in `libs/VFD_Custom.kicad_sym`.

### Input stage

10 A fuse (5 x 20 mm), SMBJ36CA TVS diode, and a P-channel MOSFET (Q1, SQD50P06-15L) with a 12 V Zener gate clamp (D1).

### 5 V buck

LM5164DDAR with a 33 µH inductor (Bourns SRR1260 series). On-time resistor 41.2 kΩ. Feedback divider 100 kΩ / 31.6 kΩ. Ripple injection network of 187 kΩ, 3.3 nF and 330 pF. Under-voltage lockout divider 100 kΩ / 20 kΩ.

### MCU pin map

| Function | Pins |
|---|---|
| PWM high side A, B, C | PA8, PA9, PA10 (TIM1 CH1, CH2, CH3) |
| PWM low side A, B, C | PC13, PA12, PB15 (TIM1 CH1N, CH2N, CH3N) |
| Phase current sense A, B, C | PA1, PB1, PB0 |
| DC bus sense | PA0 |
| Speed potentiometer | PB12 |
| NTC | PB14 |
| DRV8323S SPI | PA4, PA5, PA6, PA7 (SPI1) |
| UART | PA2, PA3 (USART2) |
| Driver enable, calibrate | PB5, PB6 |
| Driver fault, buck power-good | PB2, PB7 |
| Run button, fault LED | PB10, PB11 |

The alternate-function assignments for SPI1 (PA4 to PA7) and USART2 (PA2, PA3) were checked against the STM32G431 datasheet.

---

## Board

- 100 x 70 mm, outline (50, 50) to (150, 120).
- Four layers: F.Cu (signal), In1.Cu (GND plane), In2.Cu (+24 V plane, with a +3V3 area on the right edge), B.Cu (signal and phase wiring).
- Design rules: clearance 0.2 mm, track 0.2 mm, via 0.6 / 0.3 mm (0.15 mm annular ring), edge clearance 0.3 mm.
- Net classes:

| Class | Clearance | Track | Via |
|---|---|---|---|
| Default | 0.2 mm | 0.25 mm | 0.6 / 0.3 mm |
| HV_Power | 0.25 mm | 1.0 mm (2.0 mm on the phase and input paths) | 0.8 / 0.4 mm |
| Power_LV | 0.2 mm | 0.6 mm | 0.6 / 0.3 mm |
| Gate | 0.2 mm | 0.5 mm | 0.6 / 0.3 mm |

- Phase outputs (SHA, SHB, SHC) run on B.Cu at 2.0 mm width to the motor terminal. The shunt connections (SPA, SPB, SPC) and the input path (J1, F1, Q1) are 2.0 mm.
- Fine-pitch gate and sense wires are 0.25 mm.

### Motor terminal order

J2 carries the phases in the order pin 1 = SHC, pin 2 = SHB, pin 3 = SHA. The order was swapped in the schematic so the three phase wires do not cross on the board. The motor direction is therefore reversed compared with the labels. To correct it, swap two motor wires or reverse the phase sequence in firmware.

### Test points

TP_5V1, TP_3V3, TP_GND1, TP_VBUS1.

---

## Verification

| Check | Result |
|---|---|
| ERC | Clean |
| DRC | 0 violations |
| Unconnected items | 2, both on the GND zone (see below) |
| Disabled DRC checks | 4: track endpoint not centered on via, tuning profile track geometries, footprint vs symbol footprint filters, footprint component type vs pads |
| Courtyard checks | On, no overlaps |
| 3D view | Checked top and bottom, all parts in place |

**GND zone items.** The two remaining items are zone-to-zone entries on the GND pour. They name the zone and no pad, so no pad is cut off from ground. They are stray fill pieces that the checker counts as unconnected. They are accepted.

---

## Design decisions and known limits

1. **Clearances.** Net clearances are 0.2 to 0.25 mm. For 31 to 50 V on uncoated outer layers, IPC-2221 tables ask for more. A fine-pitch layout does not allow it. A conformal coating is advised for harsh use.
2. **Phase current copper.** Phase and input paths use 2.0 mm tracks on outer layers. Thermal behaviour at 5 A has not been simulated or measured.
3. **No thermal vias under the DRV8323S.** The exposed pad is tied to GND through the F.Cu pour. The driver dissipates little in this design.
4. **PC13 is used as a PWM output (INLA).** It is a weak-drive pin. The DRV8323S input is high impedance and the PWM frequency is low, so this is acceptable. ST's B-G431B-ESC board uses the same low-side pins.
5. **Q1 loss.** Estimated at about 0.56 W at 6 A. Not measured.
6. **Capacitor voltage margins.** C4 to C6 use a 100 V part for a 63 V schematic value, because the TVS clamp is near 58 V. Several other capacitors use a part with a higher rating than the schematic value.
7. **D4 is a yellow-green LED.** A true green LED has a forward voltage near 3.1 V and would be too dim from the 3.3 V rail through 1 kΩ. The schematic value is `Y_GREEN`.
8. **Shunts.** R4, R7 and R10 are 3 W parts. Nominal dissipation at 5 A is about 0.25 W each.
9. **Tolerances.** The 41.2 kΩ on-time resistor (RRON1) is a 0.1 % thin-film part.

---

## Bill of materials

Part numbers are LCSC numbers looked up on 2026-12-01. Through-hole parts are hand-soldered and carry no number.

| Reference | Qty | Value | Footprint | Manufacturer part | LCSC |
|---|---|---|---|---|---|
| C1 | 1 | 470 µF 50 V | Radial D10.0 mm, P5.00 mm | | hand-soldered |
| C2, C10 | 2 | 1 µF 16 V | 0603 | Samsung CL10A105KB8NNNC | C15849 |
| C3 | 1 | 10 µF 16 V | 0805 | Samsung CL21A106KAYNNNE | C15850 |
| C4, C5, C6 | 3 | 4.7 µF 63 V | 1206 | Cal-Chip GMC31X7R475K100NT (100 V) | C3908529 |
| C7, C13 to C18, C22 to C24 | 10 | 100 nF 16 V | 0603 | YAGEO CC0603KRX7R9BB104 | C14663 |
| C8, C19, C20 | 3 | 1 µF 10 V | 0603 | Samsung CL10A105KB8NNNC | C15849 |
| C9 | 1 | 47 nF 100 V | 0603 | FH 0603B473K101NT | C43254 |
| C11 | 1 | 100 nF 100 V | 0603 | Samsung CL10B104KC8NNNC | C15725 |
| C12 | 1 | 10 µF 63 V | 1210 | SANYEAR C1210X5R106K630NT | C2892851 |
| C21 | 1 | 4.7 µF 10 V | 0805 | Samsung CL21A475KAQNNNE | C1779 |
| CA1 | 1 | 3.3 nF 50 V | 0603 | Samsung CL10B332KB8NNNC | C1613 |
| CB1 | 1 | 330 pF C0G 50 V | 0603 | Samsung CL10C331JB8NNNC | C1664 |
| CBST1 | 1 | 2.2 nF 50 V | 0603 | Samsung CL10C222JB8NFNC | C16194416 |
| CIN1, CIN2 | 2 | 4.7 µF 50 V | 1206 | FH 1206B475K500NT | C29823 |
| COUT1, COUT2 | 2 | 22 µF 16 V | 1206 | Samsung CL31A226KOHNNNE | C90146 |
| D1 | 1 | 12 V Zener | SOD-123 | BZT52C12 | C353560 |
| D2 | 1 | SMBJ36CA | SMB | Bourns SMBJ36CA | C1973103 |
| D3 | 1 | Red LED | 0603 | KT-0603R | C2286 |
| D4 | 1 | Y_GREEN (yellow-green LED) | 0603 | KT-0603YG | C2289 |
| F1 | 1 | 10 A | Fuse holder 5 x 20 mm | | hand-soldered |
| J1 | 1 | 24V_IN, 2 pin | Phoenix MKDS-3-2-5.08 | | hand-soldered |
| J2 | 1 | Motor, 3 pin | Phoenix MKDS-3-3-5.08 | | hand-soldered |
| J3 | 1 | SWD, 1x5 header | 2.54 mm | | hand-soldered |
| J4 | 1 | UART, 1x3 header | 2.54 mm | | hand-soldered |
| L1 | 1 | 33 µH | Bourns SRR1260 | Bourns SRR1260A-330M | C2042435 |
| Q1 | 1 | P-MOSFET | TO-252-2 | Vishay SQD50P06-15L_GE3 | C3281500 |
| Q2 to Q7 | 6 | N-MOSFET | TO-252-2 | Infineon IPD068N10N3G | C88066 |
| R1, R11, R12, R15, R17, R18, R19 | 7 | 10 kΩ | 0603 | UNI-ROYAL 0603WAF1002T5E | C25804 |
| R2, R3, R5, R6, R8, R9 | 6 | 10 Ω | 0603 | UNI-ROYAL 0603WAF100JT5E | C22859 |
| R4, R7, R10 | 3 | 10 mΩ 3 W | 2512 | Yageo PA2512FKE7T0R01E | C375691 |
| R13, R14, R16, RFB1, RPG1, RUV1 | 6 | 100 kΩ | 0603 | UNI-ROYAL 0603WAF1003T5E | C25803 |
| R20, R21 | 2 | 1 kΩ | 0603 | UNI-ROYAL 0603WAF1001T5E | C21190 |
| RA1 | 1 | 187 kΩ | 0603 | Yageo RC0603FR-07187KL | C165762 |
| RFB2 | 1 | 31.6 kΩ | 0603 | UNI-ROYAL 0603WAF3162T5E | C25967 |
| RRON1 | 1 | 41.2 kΩ 0.1 % | 0603 | Viking ARG03BTC4122 | C2684548 |
| RUV2 | 1 | 20 kΩ | 0603 | UNI-ROYAL 0603WAF2002T5E | C4184 |
| RV1 | 1 | 10 kΩ potentiometer | Alps RK09K | | hand-soldered |
| SW1 | 1 | Tactile switch | 6 mm THT | | hand-soldered |
| TH1 | 1 | NTC 10 kΩ, B 3950 | 0603 | KUU KNTC0603/10KF3950 | C2892547 |
| U1 | 1 | LM5164DDAR | HSOP-8-1EP | Texas Instruments LM5164DDAR | C477928 |
| U2 | 1 | AP2112K-3.3 | SOT-23-5 | Diodes AP2112K-3.3TRG1 | C51118 |
| U3 | 1 | DRV8323S | VQFN-40, 6 x 6 mm | Texas Instruments DRV8323SRTAR | C701784 |
| U4 | 1 | STM32G431CBT6 | LQFP-48, 7 x 7 mm | STMicroelectronics STM32G431CBT6 | C529355 |

---

## Safety

- Low voltage only. The design targets a bus of up to 36 V.
- The board is not isolated. The control side shares ground with the power stage.
- It is not meant for mains voltage.
- Nothing here has been built or tested. Anyone who builds it should start with a current-limited supply and no motor connected.

---

## What a build would need

1. Fabrication files (Gerbers, drill, position file) from the KiCad project.
2. Firmware for the V/f control, PWM generation and DRV8323S SPI configuration.
3. Bring-up with a current-limited supply, then a motor at low bus voltage.

---

## Repository layout

| Folder | Content |
|---|---|
| (root) | KiCad project: `VFD-LV-3PH.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, and the four sheet files |
| `libs/` | Custom symbol library |
| `docs/` | Schematic PDF: `docs/schematic.pdf` |
| `images/` | Board renders: `images/board-top.png`, `images/board-bottom.png` |
| `fab/` | Gerbers, drill file, BOM and position file, exported for completeness |
