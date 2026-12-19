# gerber_FL4322 V0.1.zip - localization notes

## What changed

Only one member of this archive was modified:

- `gerber_FL4322 V0.1/FL4322 V0.1.pdf` is the PCB manufacturer's (Huaqiu HQDFM) stackup and impedance
  report, 3 pages. All Chinese text in it was replaced in place with English: page headers, titles, table
  headers, impedance-mode cells and the "Calculation information" blocks. The raster stackup diagram
  on page 1 was repainted with English labels. All numbers, units, layer names (L1-L6), notations such as
  `&L2` / `L5&`, the impedance model drawings and the page layout are unchanged.

The other entries (30 fabrication files: Gerber, drill, pick-and-place, test point reports etc., plus the
folder entry) are byte-identical to the original archive. All entry names are unchanged.

The untranslated report is in the original (Chinese) distribution. This archive does not contain an
untranslated copy of it.

## Report glossary

| Term used | Meaning |
|---|---|
| Stackup & Impedance Report | Layer stackup and controlled-impedance report from the PCB fab's DFM tool |
| Layer count | Number of copper layers (6) |
| Stackup design diagram | Cross-section of the layer build-up |
| Finished Cu thickness 1oz (0.33oz + plated Cu) | Outer-layer copper after plating: 0.33 oz base foil plus electroplated copper |
| Foil | Copper foil (outer layers) |
| Core | Core laminate; "0.6 incl. Cu H/H" / "w/ Cu" = 0.6 mm core thickness including copper, half-ounce copper on both sides |
| pp | Prepreg (glass style 1080 / 2313) |
| Residual Cu | Residual copper ratio (copper coverage) of the layer(s) |
| Finished board thickness | Board thickness after all processing, with tolerance |
| Pressed thickness | Laminated (pressed) stack thickness |
| Impedance mode | Outer/inner layer, single-ended or differential |
| Impedance layer / Controlled layer | Layer that carries the impedance-controlled trace |
| Upper / Lower reference layer, Reference layer | Plane(s) above / below the trace used as return reference |
| Original line width / spacing / copper clearance | Values requested in the design before fab adjustment |
| Line width / Line spacing / Copper clearance | Values after fab adjustment (mil) |
| Design trace width / Trace spacing | Trace width and pair spacing used in the calculation (mil) |
| Target impedance | Required impedance (ohm) with tolerance |
| Calculated result / Calculated impedance | Impedance computed by the fab's field solver (ohm) |
| Calculation model / parameters / information | Solver cross-section, its input dimensions (W1, W2, S1, H1, H2, T1, C1-C3, Er, CEr) and the summary |
