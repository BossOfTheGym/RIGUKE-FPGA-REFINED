# image_ku5p Test Tool.zip - removed from REFINED

- Name: `image_ku5p Test Tool.zip` - folder `image_ku5p Test Tool/` with the Windows x64 program `image_ku5p.exe` (Qt 5 Widgets) and its runtime (Qt 5.12.10, OpenCV 4.11.0, Qt plugins and stock `qt_*.qm` catalogs); 50 entries.
- What it did: factory self-test tool for the RK-XCKU5P-F board running the factory image (`5_Factory Image/program ku5p/download.bit`). Over PCIe (XDMA driver) it shows the MIPI camera image with the frame rate; the Start button runs the board tests, including the key/LED test (User Manual section 2.2 "General Test").
- Original: PROCESSED `9.RK-XCKU5P-F Dev Board Materials/5_Factory Image/image_ku5p Test Tool.zip` (byte-identical to the removed file).
- Source in S09: no (`5_Factory Image/image_ku5p.zip` is the FPGA project of the factory image, not the source of this tool).
- UI strings already found (translated): "Start", "Refresh", "Software version: V1.0", "RK-XCKU5P-F development board".
- Runtime pages (not the tool): Qt 5.12.10 https://download.qt.io/archive/qt/5.12/5.12.10/ and OpenCV 4.11.0 https://github.com/opencv/opencv/releases/tag/4.11.0 (pages VERIFIED 2026-11-24; DLL identity not checked).
- Removed from REFINED by user ruling R-C (2026-12-03): compiled vendor programs are not carried into REFINED; PROCESSED keeps them unchanged.

| removed file | size (bytes) | sha256 |
|---|---|---|
| `5_Factory Image/image_ku5p Test Tool.zip` | 43095816 | 801ae93f1353360a394d9dbad4e29558985f5ebd2a09609d72df8f312f492c1f |
| `5_Factory Image/image_ku5p Test Tool.zip.NOTE.md` (old keep note, superseded by this file) | 1436 | a5f52ab97f5b0d1be48467e74212c79588303bec4c2b91998d79ab4617b3c8a2 |
