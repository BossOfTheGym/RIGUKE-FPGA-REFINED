# JTAG-HS3 V0.2 - Altium Designer project (kept unchanged)

This folder holds the Altium Designer design data of the JTAG-HS3 V0.2 (FTDI-based JTAG programming cable compatible with the Digilent JTAG-HS3).

## Files

- `JTAG-HS3 V0.2.PcbDoc` - Altium PCB layout (binary)
- `JTAG-HS3 V0.2.PrjPCB` - Altium PCB project file (text; lists the project documents and settings)
- `JTAG-HS3 V0.2.SchDoc` - Altium schematic sheet (binary)

## Why the files are unchanged

- These are Altium binary design files (and their project file). Editing text inside them could corrupt the design, so the content is kept exactly as in the original (Chinese) distribution; the project rule for Altium data is "names only".
- All file names in this folder are already English, so no file was renamed and the document references inside the .PrjPCB file remain valid.
- To view or edit the design, open the .PrjPCB file in Altium Designer.

## Documents referenced by the .PrjPCB file

All `DocumentPath=` entries of the project file were checked against the files present.
Referenced but not included in the distribution:
- `JTAG-HS3 V0.2.OutJob` (Altium output job; listed twice, [Document3] and [Document4])
- `Project Outputs for JTAG-HS3 V0.2\Pick Place for JTAG-HS3 V0.2.csv` (generated pick-and-place file; [GeneratedDocument1])

## Chinese text contained in the files (translated)

Found by a UTF-8 text scan of each .PrjPCB/.SchDoc file (Altium stores each text both as a UTF-8 copy, marked `%UTF8%`, and as a GBK copy; the GBK copies duplicate the UTF-8 ones). Count = occurrences in the file. Chinese is given here only as a translation.

### JTAG-HS3 V0.2.PcbDoc

Binary PCB data; embedded text was not extracted (no deep analysis of PCB files - project rule: names only). 

### JTAG-HS3 V0.2.PrjPCB

| Count | Field | English translation |
|---:|---|---|
| 9 | TargetPrinter | `\\AD\<printer>` network printer share named "second-floor printer" (er lou da yin ji) |
| 1 | PrjPCB BOM view column | BOM column "manufacturer" |
| 1 | PrjPCB BOM view column | BOM column "generic description" |
| 1 | ComponentDesignItemID25 | HFD4/5-S relay |
| 1 | ComponentDesignItemID40 | inductor |
| 1 | ComponentDesignItemID47 | push button |
| 1 | ComponentLibraryIdentifier15 | library "Pin headers" |
| 1 | ComponentLibraryIdentifier52 | integrated library "Motor driver components" |
| 1 | ComponentLibraryIdentifier6 | library "3.1 - Resistors - Capacitors - Inductors" |
| 1 | ComponentSymbolReference25 | HFD4/5-S relay |
| 1 | ComponentSymbolReference40 | inductor |
| 1 | ComponentSymbolReference47 | push button |
| 1 | ParameterName12 | ERP code |
| 1 | ParameterName29 | manufacturer |
| 1 | ParameterName30 | footprint / package |
| 1 | ParameterName31 | specification / model |
| 1 | ParameterName32 | category |

### JTAG-HS3 V0.2.SchDoc

| Count | Field | English translation |
|---:|---|---|
| 30 | ComponentDescription | SMD X7R capacitor |
| 30 | Description | non-polarized SMD capacitor |
| 13 | Description | 1/16 W SMD resistor |
| 11 | SourceLibraryName | library "3.1 - Resistors - Capacitors - Inductors" |
| 6 | Description | 3 x 1.6 x 1.1 mm (length, width, height) |
| 5 | Description | plastic-package diode |
| 5 | Text | Nexperia (Chinese name "Anshi") |
| 4 | ComponentDescription | MARK point (fiducial) |
| 4 | Text | DIODES (Diodes Inc.; Chinese name "Meitai") |
| 3 | Description | low-power SMD ferrite bead |
| 2 | Description | 3 x 1.3 x 1 mm (length, width, height) |
| 2 | Text | LED, green |
| 1 | ComponentDescription | 8 MHz crystal |
| 1 | Description | 10-pin simple box header (shrouded IDC header) |
| 1 | FontName7 | SimSun (font name) |
| 1 | Name | manufacturer |
| 1 | Name | generic description |
| 1 | SourceLibraryName | library "Pin headers" |
| 1 | Text | HXY MOSFET (Huaxuanyang Electronics) |
| 1 | Text | fixed |
| 1 | Text | positive (+) |
| 1 | Text | input 8 V, output 3.3 V, 300 mA |
| 1 | Text | Hong Kong Crystal (HKC) |
