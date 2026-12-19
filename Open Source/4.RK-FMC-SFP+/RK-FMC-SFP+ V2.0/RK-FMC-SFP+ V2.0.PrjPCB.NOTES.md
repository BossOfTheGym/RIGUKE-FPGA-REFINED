# RK-FMC-SFP+ V2.0 - Altium Designer project (kept unchanged)

This folder holds the Altium Designer design data of the RK-FMC-SFP+ V2.0 FMC daughter card with SFP+ cages.

## Files

- `PAGE01-SFP+.SchDoc` - Altium schematic sheet (binary)
- `PAGE02-FMC1.SchDoc` - Altium schematic sheet (binary)
- `PAGE03-FMC2.SchDoc` - Altium schematic sheet (binary)
- `RK-FMC-SFP+ V2.0.PcbDoc` - Altium PCB layout (binary)
- `RK-FMC-SFP+ V2.0.PrjPCB` - Altium PCB project file (text; lists the project documents and settings)
- `RK-FMC-SFP+.PcbLib` - Altium PCB footprint library (binary)

## Why the files are unchanged

- These are Altium binary design files (and their project file). Editing text inside them could corrupt the design, so the content is kept exactly as in the original (Chinese) distribution; the project rule for Altium data is "names only".
- All file names in this folder are already English, so no file was renamed and the document references inside the .PrjPCB file remain valid.
- To view or edit the design, open the .PrjPCB file in Altium Designer.

## Documents referenced by the .PrjPCB file

All `DocumentPath=` entries of the project file were checked against the files present.
Referenced but not included in the distribution:
- `RK-FMC-SFP+ V0.2.SCHLIB` (schematic symbol library; [Document6])

## Chinese text contained in the files (translated)

Found by a UTF-8 text scan of each .PrjPCB/.SchDoc file (Altium stores each text both as a UTF-8 copy, marked `%UTF8%`, and as a GBK copy; the GBK copies duplicate the UTF-8 ones). Count = occurrences in the file. Chinese is given here only as a translation.

### PAGE01-SFP+.SchDoc

| Count | Field | English translation |
|---:|---|---|
| 28 | SourceLibraryName | library "3.1 - Resistors - Capacitors - Inductors" |
| 25 | ComponentDescription | SMD X7R capacitor |
| 4 | Text | SFP 0.8 mm, pin count: 20 |
| 4 | Text | TE Connectivity (Chinese name "Meiguo Taike", i.e. US Tyco) |
| 4 | Text | horizontal SMD mounting |
| 2 | ComponentDescription | MARK point (fiducial) |
| 2 | Description | test point 1mm |
| 2 | ModelDatafile0 | 3D-model / footprint source path on the original author's network share: `\\172.30.1.56\Kfine\Electrical\Share\<"footprint library" folder>\PCB_FZK.PcbLib` |
| 1 | FontName4 | SimSun (font name) |
| 1 | Text | MICROCHIP (Microchip Technology; Chinese name "Meiguo Weixin") |

### PAGE02-FMC1.SchDoc

| Count | Field | English translation |
|---:|---|---|
| 5 | ComponentDescription | SMD X7R capacitor |
| 2 | SourceLibraryName | library "AXU15EG carrier board schematic symbol/footprint library" |
| 1 | SourceLibraryName | library "3.1 - Resistors - Capacitors - Inductors" |
| 1 | Text | LED, emerald green |

### PAGE03-FMC2.SchDoc

| Count | Field | English translation |
|---:|---|---|
| 5 | ComponentDescription | SMD X7R capacitor |
| 3 | SourceLibraryName | library "AXU15EG carrier board schematic symbol/footprint library" |
| 1 | SourceLibraryName | library "3.1 - Resistors - Capacitors - Inductors" |

### RK-FMC-SFP+ V2.0.PcbDoc

Binary PCB data; embedded text was not extracted (no deep analysis of PCB files - project rule: names only). 

### RK-FMC-SFP+ V2.0.PrjPCB

| Count | Field | English translation |
|---:|---|---|
| 9 | TargetPrinter | `\\AD\<printer>` network printer share named "second-floor printer" (er lou da yin ji) |
| 1 | ComponentDesignItemID25 | HFD4/5-S relay |
| 1 | ComponentDesignItemID3 | HDMI-001 19-pin connector, board-insert pins, SMD |
| 1 | ComponentDesignItemID40 | inductor |
| 1 | ComponentDesignItemID47 | push button |
| 1 | ComponentLibraryIdentifier13 | library "4.6 - Connectors - 2.54 mm pitch" |
| 1 | ComponentLibraryIdentifier36 | library "XH, VH" (connector series; only the comma is a full-width Chinese character) |
| 1 | ComponentLibraryIdentifier45 | library "Diodes" |
| 1 | ComponentLibraryIdentifier46 | library "Crystal oscillators" |
| 1 | ComponentLibraryIdentifier52 | integrated library "Motor driver components" |
| 1 | ComponentSymbolReference25 | HFD4/5-S relay |
| 1 | ComponentSymbolReference3 | HDMI-001 19-pin connector, board-insert pins, SMD |
| 1 | ComponentSymbolReference40 | inductor |
| 1 | ComponentSymbolReference47 | push button |
| 1 | ParameterName12 | ERP code |
| 1 | ParameterName29 | manufacturer |
| 1 | ParameterName30 | footprint / package |
| 1 | ParameterName31 | specification / model |
| 1 | ParameterName32 | category |

### RK-FMC-SFP+.PcbLib

Binary PCB data; embedded text was not extracted (no deep analysis of PCB files - project rule: names only). 
