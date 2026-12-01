# SFP Connector Pinout — Diagram

Standard SFP / SFP+ 20-pin electrical interface (SFF-8074i / SFF-8419). Looking at the
**contact side** of the module (the gold fingers), latch facing away from you. The MSA
splits the pads into two rows; pins 1–10 are the lower row, 11–20 the upper.

![SFP module pinout diagram: 20-pin edge of SFP and SFP+ modules, UART console on pins 2 and 7 on most GPON sticks, 3 and 6 on the Nokia G-010S-A, +3.3 V on pins 15 and 16](images/sfp-module-pinout-20-pins-uart.png)

*Diagram also published with the full write-up: [GPON SFP module pinout](https://tvi.al/gpon-sfp-module-pinout/?utm_source=github-pinout).*

```
  Module gold-finger edge (contact side up)
  ┌─────────────────────────────────────────────┐
  │ 11 12 13 14 15 16 17 18 19 20   (upper row) │
  │ 10  9  8  7  6  5  4  3  2  1    (lower row)│
  └───────────────────┬─────────────────────────┘
                      │  ← inserts into SFP cage / breakout
```

| Pin | Name        | 3.3 V? | Use when hunting for UART        |
|----:|-------------|:------:|----------------------------------|
| 1   | VeeT        | GND    | ground reference                 |
| 2   | TX_Fault    | LVTTL  | **console — most sticks (pair w/ 7)** |
| 3   | TX_Disable  | LVTTL  | UART candidate — **console on the Nokia G-010S-A (TX), pair w/ 6** |
| 4   | SDA         | LVTTL  | UART candidate (I²C-pin variant) |
| 5   | SCL         | LVTTL  | UART candidate (I²C-pin variant) |
| 6   | MOD_ABS     | LVTTL  | UART candidate — **console on the Nokia G-010S-A (RX), pair w/ 3** |
| 7   | RS0         | LVTTL  | **console — most sticks (pair w/ 2)** |
| 8   | RX_LOS      | LVTTL  | UART candidate                   |
| 9   | RS1         | LVTTL  | UART candidate                   |
| 10  | VeeR        | GND    | ground reference                 |
| 11  | VeeR        | GND    | ground reference                 |
| 12  | RD−         | HS     | high-speed diff — not UART       |
| 13  | RD+         | HS     | high-speed diff — not UART       |
| 14  | VeeR        | GND    | ground reference                 |
| 15  | VccR        | +3.3 V | **power in**                     |
| 16  | VccT        | +3.3 V | **power in**                     |
| 17  | VeeT        | GND    | ground reference                 |
| 18  | TD+         | HS     | high-speed diff — not UART       |
| 19  | TD−         | HS     | high-speed diff — not UART       |
| 20  | VeeT        | GND    | ground reference                 |

**Rules of thumb**
- Power: +3.3 V to pin 15 or 16, ground to any Vee pin (1/10/11/14/17/20).
- The console is on the **LVTTL low-speed pins** — never the high-speed differential pairs
  (RD±/TD±, pins 12/13/18/19).
- **Which** low-speed pins is vendor-specific: the MSA never defined a UART. 2 & 7 is the
  most common pairing, not a rule — check your module in
  [`README.md`](README.md#known-modules) before assuming.
- 3.3 V logic only. A 5 V adapter can damage the module — set USB-TTL adapters to 3.3 V.

## Getting to these pins

The pads above are on a 0.8 mm-pitch edge connector designed to slot into a cage, so
reaching them means either soldering to the edge, holding a pogo-pin jig steady, or using a
breakout board that presents the same 20 pins on 2.54 mm headers.

The pin numbering and the console pairings in this file were verified on the
modules listed in [`README.md`](README.md#known-modules) using the **SFP-to-TTL Adapter**,
a passive breakout PCB with a Molex SFP slot whose headers carry the same MSA numbering used
above ([tvi.al/sfp-to-ttl-adapter](https://tvi.al/sfp-to-ttl-adapter/)). Any breakout exposing
the full 20 pins works the same way — the table above is hardware-independent.

*(Disclosure: the same person wrote this guide and makes that board.)*

Sources: SFF-8074i (SFP MSA), SFF-8419 (low-speed electrical). Cross-checked against
multiple vendor SFP datasheets.
