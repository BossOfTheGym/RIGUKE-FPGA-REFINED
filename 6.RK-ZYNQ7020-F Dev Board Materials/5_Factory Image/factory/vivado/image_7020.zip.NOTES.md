# image_7020.zip

The archive in the unfiltered (PROCESSED) edition has 185,236,874 bytes, SHA-256 `424b1c839e80c9a5ea99d4e35b2062d049730d9ac46e4fac40f0a0848730491b`. This edition keeps the project inputs and omits generated files. REGENERATE.md in the archive lists the omitted files, sizes, checksums and recovery steps.

The project refers to an external IP folder (VIVADO22/IP) that the vendor did not supply. The HDL of its rgb2dvi 1.3 and axi_dynclk 1.2 cores is kept under `ipshared`. The packaged cores are published by Digilent; a matching repository must be restored before IP generation. The hardware export (.xsa) is kept, so software can be developed without rebuilding the Vivado design.
