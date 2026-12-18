# sd_axi_wm8731.zip

The archive in the unfiltered (PROCESSED) edition has 144,458,821 bytes, SHA-256 `a66071170cbefb8a14c2131560f7b6bbc0dfc4d07e6753f51b66f868ecf56f81`. This edition keeps the project inputs and omits generated files. REGENERATE.md in the archive lists the omitted files, sizes, checksums and recovery steps.

The audio core is in `project_1/ipdefine/axi_i2s_adi`. `1.wav` is the sample that the example plays from the SD card. Some small IP-packager projects under `project_1/project_1.tmp` point to folders on the author's computer. Open `project_1/project_1.xpr` as the main project. Vivado IP folders keep their .xci configuration; generate their output products before synthesis. The hardware export (.xsa) is kept, so software can be developed without rebuilding the Vivado design.
