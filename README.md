# TinyPocketRadioMod - Rechargeable FM Stereo Radio
A modified version of Stefan Wagner's [ATtiny13-TinyPocketRadio](https://github.com/wagiminator/ATtiny13-TinyPocketRadio) with a **redesigned PCB** built around widely available RDA5807M module instead of the hard to find RDA5807MP IC, that can be powered by a rechargeable LiPo or CR2032 coin battery.

**Please check the original project first.** This repository only shows what has changed. For the schematic basics, firmware, code explanation and usage, see the original.

![pic1.jpg](documentation/TinyPocketRadioMod_front1.jpg)

# What's Changed
| | Original | This mod |
|---|---|---|
| PCB | using RDA5807MP | **Redesigned for RDA5807M module** |
| Power source | CR2032 coin cell | LiPo battery (any capacity, 150mAh used here) |
| Power board | None | [CR2032-Battery-Holder-Conversion](https://github.com/valeriantora/CR2032-Battery-Holder-Conversion) |
| Regulation | None | Integrated with power board |
| Charging | No | Integrated with power board |
| Firmware | - | Original code, different fuse setting |

# Hardware and Software
The RDA5807MP is hard to find, but RDA5807M modules is widely available, so the PCB was **redesigned to fit the module** instead.

<p align="center">
  <img src="documentation/TinyPocketRadioMod_front2.jpg" width="49%">
  <img src="documentation/TinyPocketRadioMod_back2.jpg" width="49%">
</p>

## LiPo Power Board
The radio can be powered by a separate power board, documented in its own repository: **[CR2032-Battery-Holder-Conversion](https://github.com/valeriantora/CR2032-Battery-Holder-Conversion)**, *Just Another LiPo Charger (with a 3.3V LDO slapped on)*. It charges the LiPo and feeds the radio a stable 3.3V. The CR2032 holder pad on the PCB is unmodified, so you can use **either** a CR2032 **or** the power board.

The battery can be of any capacity. A 150mAh cell was chosen here to keep the radio small, and a larger cell will simply run longer.

![power.png](documentation/TinyPocketRadioMod_back3.jpg)

**Use only one power source at a time. Do not install a CR2032 while the LiPo power board is connected.** Never connect a bare LiPo directly to the radio board. Always go through the power board.

## Fuses and Programming
Upload the original code with this fuse setting. The only change is the high fuse, which enables the brown-out detector at 2.7V so the ATtiny resets cleanly when the LiPo is nearly empty.

| Fuse | Value |
|---|---|
| Low fuse | `0x2A` (1.2 MHz internal osc.) |
| High fuse | `0xFB` (BOD 2.7V, reset pin enabled) |

```
avrdude -c usbasp -p t13 -U lfuse:w:0x2a:m -U hfuse:w:0xfb:m -U flash:w:tinypocketradio.hex
```

# Battery Life
Tested with a 150mAh LiPo, lowest volume, good FM signal and the same station each time:

| High fuse | BOD level | Approx. runtime |
|---|---|---|
| `0xFD` | 1.8V | ~2.5 hours |
| `0xFB` | 2.7V | ~3+ hours |

These results come from a small number of tests and the longer runtime with the 2.7V BOD is probably because the RDA5807 becomes unreliable at low supply voltage, but this has not been confirmed with voltage logging.

# Safety
LiPo cells can catch fire if overcharged, punctured or shorted. Charge only with the power board, never leave a charging battery unattended, and stop using any swollen or damaged cell.

# 3D Printed Enclosure
Because the power board adds a USB-C plug and a LiPo battery (401228), I made a simple 3D printed enclosure that holds the PCB and the battery together. The files are in the [3dprint](3dprint/) folder.

<p align="center">
  <img src="documentation/TinyPocketRadioMod_casefront.jpg" width="33%">
  <img src="documentation/TinyPocketRadioMod_caseunder.jpg" width="33%">
  <img src="documentation/TinyPocketRadioMod_caseback.jpg" width="33%">
</p>

# References, Links and Notes
- [Original project: ATtiny13-TinyPocketRadio](https://github.com/wagiminator/ATtiny13-TinyPocketRadio)
- [CR2032-Battery-Holder-Conversion (LiPo power board)](https://github.com/valeriantora/CR2032-Battery-Holder-Conversion)

# Credits
Original design and firmware by **Stefan Wagner (wagiminator)**.

# License
![license.png](https://i.creativecommons.org/l/by-sa/3.0/88x31.png)

This work is licensed under Creative Commons Attribution-ShareAlike 3.0 Unported License.
(http://creativecommons.org/licenses/by-sa/3.0/)
Based on ATtiny13-TinyPocketRadio by Stefan Wagner, also licensed under CC BY-SA 3.0.
