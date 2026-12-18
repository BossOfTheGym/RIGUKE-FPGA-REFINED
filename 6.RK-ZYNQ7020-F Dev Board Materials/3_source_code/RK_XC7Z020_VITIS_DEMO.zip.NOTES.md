# RK_XC7Z020_VITIS_DEMO.zip

The archive in the unfiltered (PROCESSED) edition has 889,455,897 bytes, SHA-256 `85a115dbb0e0ab956a14eb1de0ffce2cdda7451b03fb8bc5f56d44dac5ae217f`. This edition keeps the project inputs and omits generated files. The REGENERATE.md in each example folder lists the omitted files, sizes, checksums and recovery steps.

Custom IP is kept in the folders `Custom_IP`, `ip_repo`, `ip`, `DVI_TX_IP` and `DVI_Transmitter` of projects 07, 15, 17, 18, 19, 20 and 27. HDL comments in this IP were translated, so Vivado may report a changed IP definition. Repackage the IP and run Upgrade IP if needed.

In project 15 the vendor HDL reads set_en from slv_reg1 bit 1 while cpu1_led.c sets bit 31. This mismatch can prevent breathing levels 1, 3 and 5 from taking effect. Project 07 uses bit 31 correctly. The logic is preserved.

The network upgrade program of project 24 and iperf of project 22 were omitted. See their REMOVED notes.
