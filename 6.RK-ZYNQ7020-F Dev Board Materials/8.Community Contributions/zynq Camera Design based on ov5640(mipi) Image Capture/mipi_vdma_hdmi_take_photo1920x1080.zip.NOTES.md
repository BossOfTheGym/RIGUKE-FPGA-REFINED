# mipi_vdma_hdmi_take_photo1920x1080.zip

The archive in the unfiltered (PROCESSED) edition has 245,117,643 bytes, SHA-256 `bd5a7222e53658c5667e2227c87ef6dc7b7751c9c0ebdd9b929c796beb432045`. This edition keeps the project inputs and omits generated files. REGENERATE.md in the archive lists the omitted files, sizes, checksums and recovery steps.

The packaged camera, HDMI, DMA and DVI cores are in `project_1/ipdefine`. Some small IP-packager projects (under `project_1/project_1.tmp` and `ipdefine`) point to folders on the author's computer. Open `project_1/project_1.xpr` as the main project. Vivado IP folders such as `ila_0` and the FIFO cores keep their .xci configuration and memory files; generate their output products before synthesis. Comments of the camera IP were translated, so Vivado may report a changed IP definition. Repackage the IP and run Upgrade IP if needed. The hardware export (.xsa) is kept, so software can be developed without rebuilding the Vivado design.
