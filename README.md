# AGB-Flash

AGB-Flash is a reprogrammable 256 Mbit (32 MiB) Game Boy Advance cartridge. The main PCB holds the NOR flash and a MachXO2 FPGA that handles the address lines for the flash. Save memory and optional features such as an RTC are provided by a separate add-on PCB that plugs into the onboard mezzanine connector.

<img src="Photos/cartridge.jpg" alt="Assembled AGB-Flash cartridge" width="440">

## Ordering PCBs

Upload [AGB-Flash.zip](Gerbers/AGB-Flash.zip) to JLCPCB and use these settings for the main board.

| Setting | Value |
|---|---|
| Layers | 4 |
| PCB thickness | 0.8 mm |
| Surface finish | ENIG |
| Gold fingers | Yes |

The PCB is too small for JLCPCB to bevel, so I've always added a light bevel myself with fine sandpaper. Be careful not to damage any of the contacts when doing this. A custom panel might make factory beveling possible, but I haven't tried it.

## Assembly

Part numbers, quantities and supplier links are in the [BOM](AGB-Flash_BOM.xlsx).

- **With EEPROM support** — Fit the parts marked **Optional (EEPROM)** and leave JP1 open.
- **Without EEPROM support** — Leave the EEPROM parts unpopulated and close JP1 with solder. The cartridge is then always set up for games that do not use EEPROM for saving.

If you fitted the slide switch (S1), set the position according to the game + addon PCB you want to use.

| Switch position (seen from the component side) | Use for |
|---|---|
| Left | Games with EEPROM saves and a ROM up to 16 MiB |
| Middle | Games with EEPROM saves and a 32 MiB ROM |
| Right | Any game without EEPROM saves |

## Programming the FPGA

The BOM lists alternatives for U2 if the default FPGA is hard to find. Use the JEDEC file that matches the full part number of the FPGA you install. The files are in [Firmware](Firmware/).

Use the onboard JTAG pads to program the FPGA. You can hold a [1x6, 2.54 mm pin header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PBC06SABN/859663) in the holes while programming.

In Lattice Diamond Programmer, select **Flash Programming Mode** and **FLASH Erase, Program, Verify**, then load the `.jed` file and program the FPGA.

[OpenFPGALoader](https://github.com/trabucayre/openFPGALoader) with an FT232H cable has also been tested and works for programming the FPGA. Example for the `-4SG48I` FPGA:

```sh
openFPGALoader -c ft232 --freq 1000000 -f Firmware/AGB_Flash_LCMXO2-256HC-4SG48I.jed
```

## Compatible add-on PCBs

- [AGBSUBS1-01](https://github.com/Infinest/AGBSUBS1-01) supports 4 kbit or 64 kbit EEPROM, 256 kbit SRAM saves via FRAM, and 512 kbit or 1 Mbit Flash saves.
- [AGBSUBS3-01](https://github.com/Infinest/AGBSUBS3-01) provides 1 Mbit Flash save memory and a battery-backed RTC. Mainly used for Pokémon Emerald and Pokémon ROM hacks that use a real-time clock.

<img src="Photos/cartridge_with_pcb_and_rtc_addon.jpg" alt="AGB-Flash cartridge with an RTC add-on installed" width="700">

## Cartridge shell

The STL files are in [Shell](Shell/). Print the [bottom](Shell/AGB%20Flash%20Cartridge%20Bottom.stl) and one of the two tops.

- [Top with GBA logo](Shell/AGB%20Flash%20Cartridge%20Top%20%28GBA%20Logo%29.stl)
- [Top with neutral logo](Shell/AGB%20Flash%20Cartridge%20Top%20%28Neutral%20Logo%29.stl)

JLC3DP may reject the GBA-logo top due to it being a trademarked logo. You can try ordering that version and then give them the neutral top version if they do reject it.

I recommend MJF printing with PA12S-HP Nylon by [JLC3DP](https://jlc3dp.com/). Use an **M2 × 5 mm self-tapping round-head screw** to close the shell.

## PCB photos

<img src="Photos/kicad_render_front.jpg" alt="KiCad render of the front of the current PCB" width="390">
<img src="Photos/kicad_render_back.jpg" alt="KiCad render of the back of the current PCB" width="390">

<img src="Photos/prototype_pcb.jpg" alt="Assembled AGB-Flash prototype PCB" width="440">

Earlier assembled prototype without JP1.
