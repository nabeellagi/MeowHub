# MeowHub

<p align="center">
  <img src="zine/zine.png" alt="MeowHub Zine" width="400"/>
</p>

A compact, carryable USB hub with a cat-shaped PCB and enclosure — purple, portable, and Oneshot-themed. MeowHub gives you **3 USB-C** and **4 USB-A** downstream ports in a package small enough to put in your bag! Two Niko stickers (the cat looking character from the indie game Oneshot) sit on the top and bottom of the enclosure, for more cuteness.

---

## Why I Made This

A few things came together at once.

I broke my USB hub. That was the practical push. But aside from that, I wanted do create a polished hardware project (PCB layout in KiCad and enclosure design in Onshape).
MeowHub was that project: real schematics and PCB design, with a real enclosure, that I could actually use. This was one of my early attempts on making hardware based projects!

And honestly? I just wanted to make something silly-looking. Functional hardware doesn't have to be boring.

---

## How to Use It

1. Look for the port marked with an arrow symbol — congrats, you've found the upstream port! Plug your USB-C cable from your laptop into that port.
2. Connect whatever peripherals you want to the remaining ports. You have 3 USB-C and 4 USB-A downstream ports to work with.
3. The LED indicator on the board will light up to confirm if there's an active connection.

---

## Hardware Overview

These are all the components that go into one MeowHub unit.

| Item | Description | Qty | Unit Price (USD) | Total (USD) | Link |
|---|---|---|---|---|---|
| 100nF Capacitor | C1, C10, C12, C3, C6, C8 | 6 | $0.0023 | $0.0138 | [JLCPCB](https://jlcpcb.com/partdetail/1877-CL05B104KO5NNNC/C1525) |
| 330Ω Resistor | R9-R16 | 8 | $0.0012 | $0.0096 | [JLCPCB](https://jlcpcb.com/partdetail/25847-0402WGF3300TCE/C25104) |
| 5.1KΩ Resistor | R1-R8 | 8 | $0.0009 | $0.0072 | [JLCPCB](https://jlcpcb.com/partdetail/26648-0402WGF5101TCE/C25905) |
| TYPE-C 16PIN 2MD | USB-C ports (upstream + downstream) | 4 | $0.0736 | $0.2944 | [JLCPCB](https://jlcpcb.com/partdetail/SHOUHAN-TYPE_C_16PIN_2MD_073/C2765186) |
| 1uF Capacitor | C2, C4, C5, C7, C9, C11, C13–C20 | 14 | $0.0069 | $0.0966 | [JLCPCB](https://jlcpcb.com/partdetail/53938-CL05A105KA5NQNC/C52923) |
| USB-A TH 10.0 QHHTZB6.3 | USB-A downstream ports | 4 | $0.0662 | $0.2648 | [JLCPCB](https://jlcpcb.com/partdetail/SHOUHAN-10_0_QHHTZB63/C668591) |
| SL2.1S | USB hub controller chip | 2 | $0.2506 | $0.5012 | [JLCPCB](https://jlcpcb.com/partdetail/CoreChips-SL21s/C2684433) |
| 19-217/BHC-ZL1M2RY/3T | LEDs for connection indicator | 8 | $0.0215 | $0.1720 | [JLCPCB](https://jlcpcb.com/partdetail/EverlightElec-19_217_BHC_ZL1M2RY3T/C72041) |
| PCB | Engineering fee + board | 1 | $4.30 | $4.30 | [JLCPCB](http://jlcpcb.com/) |
| PCBA | Assembly cost (excl. components) per board | 1 | $10.375 | $10.375 | [JLCPCB](http://jlcpcb.com/) |
| M2.5x8mm Screws | Attaching the enclosure and PCB | 12 | $0.051 | $0.612 | [Tokopedia](https://www.tokopedia.com/3dinjakarta/baut-m2-5-flat-low-profile-ss-4-6-8-10-m2-5x4-m2-5x6-m2-5x8-m2-5x10-m2-5x8-0244a) |

**Estimated total (with tax): ~$16.65 per unit**

---

## Assembly

<p align="center">
  <img src="enclosure/rawrenders/assemble1.png" alt="Assembly Step 1" width="45%" style="margin-right: 2%"/>
  <img src="enclosure/rawrenders/assemble2.png" alt="Assembly Step 2" width="45%"/>
</p>

Assembly is simple:

1. Screw the PCB into the 4 mounting holes on the bottom part of the enclosure using the M2.5x8mm screws.
2. Place the top enclosure over the PCB and screw the two halves together.

---

## PCB Design

<p align="center">
  <img src="PCB/rawrenders/top.png" alt="PCB Top View" width="45%" style="margin-right: 2%"/>
  <img src="PCB/rawrenders/bottom.png" alt="PCB Bottom View" width="45%"/>
</p>

The board was designed in KiCad. The PCB source files are included in this repo:

- [`PCB/PCB.kicad_pcb`](PCB/PCB.kicad_pcb) — Board layout
- [`PCB/PCB.kicad_sch`](PCB/PCB.kicad_sch) — Schematic

---

## Enclosure

Designed in Onshape.

[View the Onshape document](https://cad.onshape.com/documents/fadf103edfa2df66fb8fdc4f/w/ebff04d048dfb83f084f22ee/e/695f7891a4750bfb46bada24?renderMode=0&uiState=6a2d5ea4e069cc3c2fc1f4cd)

---

## Made for Fallout Hackathon

This project was submitted to the Fallout Hackathon.
Thanks for checking it out!