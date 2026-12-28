---
title: "RK-ZYNQ7100-F V1.0 Development Board Quick Start"
lang: en
---

[]{#p1}

*Original page 1 is the cover page; its title (RK-ZYNQ7100-F V1.0 Development Board Quick Start) is the title of this document.*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.11.10 | Initial release |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. Quick Start {#ch1}

## 1.1 Preparation {#ch1-s1}

**Before leaving the factory, the LINUX system files have already been flashed to the board's QSPI and EMMC.**

### 1.1.1 Serial Port Tool {#ch1-s1-1}

MobaXterm download link:\
[MobaXterm Xserver with SSH, telnet, RDP, VNC and X11 - Download (mobatek.net)](https://mobaxterm.mobatek.net/download.html)\
The FT2232HQ driver is already installed together with Vivado.\
Installing the software above is simple: just click Install and Next.

Table: Required items {#tbl-required}

| No. | Item                                          | Qty |
|-----|-----------------------------------------------|-----|
| 1   | Board under test                              | 1   |
| 2   | Type-C cable                                  | 1   |
| 3   | Monitor with HDMI input                       | 1   |
| 4   | HDMI cable                                    | 2   |
| 5 | PC                                      | 1   |
| 6   | Mouse or keyboard (at least one)              | 1   |
| 7   | 12V3A power supply (5.5mm×2.1 or 2.5mm)       | 1   |

Table: Optional items {#tbl-optional}

| No. | Item                     | Qty |
|-----|--------------------------|-----|
| 1   | RJ45 network cable       | 2   |
| 2   | Dupont wires             | 4   |
| 3   | AN5641 camera            | 1   |
| 4   | SD card (2.0, 8G-32G)    | 1   |

### 1.1.2 Board Accessory Connections {#ch1-s1-2}

1.  Set the DIP switch to QSPI boot **(DIP switch 1:0 → 10, i.e. up, down; the ON side is 0)**

    []{#p5}

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p5_img1.jpg>){width=92%}

2.  Connect the other accessories as shown in the figure below **(note: the MIPI cable connects from above)**

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p5_img2.jpg>){width=92%}

[]{#p6}

## 1.2 Booting the Factory Image {#ch1-s2}

1.  On the PC, open the MobaXterm serial tool and open the serial port.

2.  Press the power switch to boot the factory image.

3.  When a command line appears in the serial tool and the test program is shown on the HDMI display, booting is complete.

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p6_img1.jpg>){width=92%}

4.  Press Enter on the keyboard connected to the board under test, or click Start with the mouse, to start the test.

Pass criteria for each item:

1.  HDMI: the test result is the monitor's ID.

2.  EMMC: the test result shows its capacity; the same applies to QSPI and SDCARD.

3.  PS-ETH: negotiation succeeds; if a DHCP host is connected, the IP address is shown; the same applies to PL-ETH.

4.  USB2.0: the test result shows the USB device information.

5.  EEPROM: first reads out the last test time, then writes the current test time and reads it back.

6.  SYSMON: reads the internal xdac temperature; the 4-wire fan speed is adjusted according to the current temperature, and the fan speed is measured.

7.  LED×4 KEY×4: pressing a key toggles the corresponding LED; the test passes once all four keys have been pressed once.

8.  PL DDR: the memory is tested with the memtester tool.

9.  **40PIN & FMC-HPC are production-fixture tests; ignore them.**

    []{#p7}

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p7_img1.jpg>){width=92%}

10. **MIPI: not yet included in the factory image.**

    To test it, copy the following firmware to an SD card formatted as FAT32 and set the board's DIP switch to SD boot;
    the procedure is not repeated here.

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p7_img2.jpg>){width=92%}

    The printed log is as follows:

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p7_img3.png>){width=92%}

    []{#p8}

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p8_img1.jpg>){width=92%}

11. **PCIE HDMI IN OUT**

    Use the files extracted from `pcie_hdmi_inout.zip` under "8.RK-ZYNQ7100-F Dev Board Materials - 5_Factory Image" to
    implement the HDMI input-to-output loopback and HDMI capture over PCIE.

    a.  SD card boot: copy the BOOT.BIN file to an SD card formatted as FAT32 **(if the board is tested in a PC
        motherboard slot, the SD card boots slowly, so the PC must be restarted once after it has finished booting before the
        host can detect the board; with a dock this is not necessary, just unplug and replug the laptop's Thunderbolt port)**;

    b.  QSPI boot: edit the `program_qspi dual.bat` file to match your Vivado directory, then connect the DEBUG Type-C
        port, set the DIP switch to JTAG boot mode, power on the board, and double-click the script to program the BOOT.BIN
        file into the board's QSPI flash;

        ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p8_img2.png>){width=92%}

        []{#p9}

        ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p9_img1.png>){width=92%}

    c.  Set the board to the corresponding boot mode, connect an HDMI input source and connect the output to a monitor,
        then insert the board into the PC motherboard or the dock.

    I used a set-top box as the HDMI input and a monitor as the HDMI output; the PC is connected to the board through a
    Thunderbolt PCIE dock, and the host software captures the image over PCIE, as shown below:

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p9_img2.jpg>){width=92%}

    []{#p10}

    The red LED on means PL DDR3 initialization succeeded; the green LED on means the PCIE link is up (LINK succeeded).

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p10_img1.jpg>){width=92%}

    Image captured by the host software over PCIE:

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p10_img2.jpg>){width=92%}

[]{#p11}

# Chapter 2. Flashing the Image to the SD Card {#ch2}

1.  Connect the SD card to the PC with a card reader and format it as **FAT32**;

2.  Download and open the imageUSB.exe tool from the Software Installers folder on the cloud drive;

3.  Flash the SD card image with the following steps:

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p11_img1.jpg>){width=92%}

The image can also be flashed to the SD card under Linux with the dd command (an SD card usually appears as the sdb
device; check this yourself):

```
dd if=image_7100.img of=/dev/sdb
```

[]{#p12}

# Chapter 3. Flashing the Image to QSPI Flash {#ch3}

1.  Boot Linux from the SD card flashed in [Chapter 2. Flashing the Image to the SD Card](#ch2).

2.  After booting completes, run the following command:

    ```
    . /opt/image/burn_qspi.sh
    ```

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p12_img1.png>){width=92%}

3.  It completes in about five minutes, when all four LEDs on the board light up. Switch off the power and set the DIP
    switch to QSPI boot; the factory image then boots from QSPI.

    ![](<RK-ZYNQ7100-F V1.0 Development Board Quick Start.assets/p12_img2.jpg>){width=92%}
