# DigilentFTDIConfig.exe - third-party program (kept unchanged)

## What it is
A small Windows GUI tool (window title "Digilent - FTDI Config"; internal name FTDIConfig.exe) that
programs the EEPROM of an FTDI USB chip so that the device identifies itself as a Digilent JTAG
adapter or board. It is a mixed-mode C++/CLI .NET 2.0 program built with Visual C++ 2008 (it needs
the VC90 runtime) and uses the FTDI D2XX driver (FTD2XX.dll: FT_EE_Read, FT_EE_Program,
FT_EE_UAWrite, FT_CyclePort, ...). The file has no version resource.

Read from the program's strings (it was not run):
- Presets for Digilent device identities, e.g. JTAG-HS1, JTAG-HS2, **JTAG-HS3** (product ID 210299),
  JTAG-SMT1/SMT2, JTAG-ONB1..4, Analog Discovery / Analog Discovery 2, Digital Discovery, Zed,
  Anvyl, Nexys 4 / Nexys 4 DDR, Nexys Video, Zybo, Basys 3, Genesys 2, NetFPGA-10G, Arty, Cmod A7,
  PYNQ, DSDB, plus "Custom".
- Fields it writes: description, OEM ID, PDID, serial number (optionally random), user name,
  manufacturer, product name, Dcap private/public, USB VID/PID (with the warning "Channging USB ID
  might brick the device."), self-powered flag, VCP driver enable for channels A/B, power.
- A step-by-step UI: find devices (only one device may be listed; some appear as two virtual
  devices A and B), select the preset, program, cycle the port.

## Relation to this board
The "Must Read.txt" file in this folder links to a guide for the programming (flashing) tool and
states that the boards are programmed as HS3 by default at the factory. This tool is used to write
that JTAG-HS3 identity into the FTDI EEPROM of the JTAG-HS3 V0.2 board, so that Xilinx/Digilent
software recognises it as a Digilent JTAG-HS3.

## Why it is kept unchanged
It is a third-party compiled program. Its user interface is English; a text scan of the file found
no Chinese. It is kept byte-identical to the original (Chinese) distribution.

## Where to get it upstream
APPROXIMATE: no official download source was located. The tool is not part of the open-source
JTAG-HS3 repository linked in "Must Read.txt" (its file list was checked); the linked guide page was
not opened. The FTDI D2XX driver (FTD2XX.dll) is available from FTDI (ftdichip.com, D2XX drivers);
that page was not opened.
