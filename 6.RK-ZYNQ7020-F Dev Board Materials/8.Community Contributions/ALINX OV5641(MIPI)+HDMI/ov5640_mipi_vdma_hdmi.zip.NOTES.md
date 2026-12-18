# ov5640_mipi_vdma_hdmi.zip

The archive in the unfiltered (PROCESSED) edition has 346,055,653 bytes, SHA-256 `e0eedf8bf4a941d9af9aadcf184bbee523af3230962437f574e875a2160ae896`. This edition keeps the project inputs and omits generated files. REGENERATE.md in the archive lists the omitted files, sizes, checksums and recovery steps.

The packaged camera, HDMI, DMA and DVI cores are in `project_1/ipdefine`. Some small IP-packager projects (under `project_1/project_1.tmp` and `ipdefine`) point to folders on the author's computer. Open `project_1/project_1.xpr` as the main project. Vivado IP folders such as `ila_0` and the FIFO cores keep their .xci configuration and memory files; generate their output products before synthesis. Comments of the camera IP were translated, so Vivado may report a changed IP definition. Repackage the IP and run Upgrade IP if needed. The hardware export (.xsa) is kept, so software can be developed without rebuilding the Vivado design.
