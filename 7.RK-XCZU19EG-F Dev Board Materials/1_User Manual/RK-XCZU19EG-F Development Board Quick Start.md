---
title: "RK-XCZU19EG-F Development Board Quick Start"
lang: en
---

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2025.10.11 | Initial release |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. Quick Start {#ch1}

## 1.1 Preparation {#ch1-s1}

### 1.1.1 Serial Port Tools {#ch1-s1-1}

MobaXterm download link:\
[MobaXterm Xserver with SSH, telnet, RDP, VNC and X11 - Download (mobatek.net)](https://mobaxterm.mobatek.net/download.html)\
Serial port (CH340) driver download link:\
[CH341SER.EXE - Nanjing Qinheng Microelectronics Co., Ltd. (wch.cn)](https://www.wch.cn/download/CH341SER_EXE.html)

The FT2232HQ driver is already installed together with Vivado. If the device is not recognized, install the
JTAG driver from the cloud drive.

![](<RK-XCZU19EG-F Development Board Quick Start.assets/p4_img1.png>){width=85%}

Installing the software above is simple: just click Install and Next.

Table: Required items {#tbl-required}

| No. | Item                                  | Qty |
|:---:|:-------------------------------------:|:---:|
| 1   | Board under test                      | 1   |
| 2   | **SD card (2.0, 8G–32G)**             | 1   |
| 3   | Type-C cable                          | 1   |
| 4   | DP monitor + DP cable                 | 1   |
| 5   | PC                                    | 1   |
| 6   | Type-C hub, or C-to-B adapter         | 1   |
| 7   | Mouse or keyboard (at least one)      | 1   |
| 8   | **12V 5A power supply**               | 1   |

Table: Optional items {#tbl-optional}

| No. | Item                   | Qty |
|:---:|:----------------------:|:---:|
| 1   | RJ45 network cable     | 2   |
| 2   | Type-C cable           | 1   |
| 3   | NVMe SSD               | 1   |
| 4   | USB 3.0 devices        | 4   |
| 5   | FMC loopback card      | 1   |
| 6   | 100G optical module    | 4   |
| 7   | AN5641 camera          | 1   |

[]{#p5}

#### Notes on purchasing accessories {.unnumbered .unlisted}

1.  **NVMe SSD: Western Digital drives do not work at all. Brands known to work: Samsung, Great Wall, Intel.**

2.  **DP-to-HDMI cable: the cable below is known to work (but not in the VDMA MIPI camera display experiment).
    It is best not to use an adapter at all.**

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p5_img1.jpg>){width=92%}

3.  **Recommended QSFP28 100G optical modules (do not use domestic Chinese modules; their ibert eye diagrams are
    relatively small):**

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p5_img2.jpg>){width=75%}

    []{#p6}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p6_img1.jpg>){width=55%}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p6_img2.jpg>){width=59%}

[]{#p7}

### 1.1.2 Connecting the Board and Accessories {#ch1-s1-2}

1.  Set the DIP switch for SD boot **(DIP switch 3:0 → 0101, i.e. down-up-down-up; the ON side is 0)**.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p7_img1.jpg>){width=70%}

2.  Connect the other accessories as shown in the figure below.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p7_img2.jpg>){width=92%}

[]{#p8}

## 1.2 Flashing the Factory Image to the SD Card {#ch1-s2}

1.  Connect the SD card to the PC with a card reader and format it as **FAT32**;

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p8_img1.png>){width=92%}

2.  Download the img image file from the cloud drive, and open the imageUSB.exe tool;

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p8_img2.png>){width=92%}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p8_img3.png>){width=92%}

Flash the SD card image with the following steps:

[]{#p9}

![](<RK-XCZU19EG-F Development Board Quick Start.assets/p9_img1.jpg>){width=75%}

**After flashing, Windows prompts you to format the disk. This is because Windows cannot recognize ext4
partitions (i.e. the root file system inside our image). Be sure to click Cancel.**

![](<RK-XCZU19EG-F Development Board Quick Start.assets/p9_img2.png>){width=40%}

You can also flash the SD card with the `dd` command under Linux. The author's SD card is the `sdb` device;
check which device yours is:

```
dd if=image_19eg.img of=/dev/sdb
```

[]{#p10}

## 1.3 Booting the Factory Image {#ch1-s3}

1.  On the PC, open the MobaXterm serial tool for the PS UART, and open the serial assistant for the PL UART.\
    Note: all serial ports are set to 115200 8 N 1; CH340K is the PL UART.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p10_img1.png>){width=92%}

2.  Insert the flashed SD card, press the power switch, and boot the factory image.

3.  When the command line appears and the DP display shows the test program, booting is complete.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p10_img2.jpg>){width=92%}

4.  Press Enter on the keyboard connected to the board under test, or click Start with the mouse, to begin
    testing.

    Pass criteria for each item:

    a.  SDCARD: the test result shows its capacity; likewise for EMMC and M.2.

    b.  USB3.0: more than 2 USB devices are required.

    c.  PL DDR: the memory is tested with the memtester tool.

    d.  QSPI: a string is written, then read back and compared.

    e.  PS-ETH: link negotiation succeeds; if connected to a DHCP host, the IP address is displayed. Likewise for
        PL-ETH.

    f.  PL-UART: after the serial assistant receives "THIS IS RS485-1" (sic: the serial assistant screenshot below shows "THIS IS PL_UART"),
        send "riguke" from the serial assistant; the test then passes.

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p10_img3.png>){width=48%}

    g.  []{#p11}EEPROM: first reads the previous test time, writes the current test time, then reads it back.

    h.  SYSMON&FAN: reads the internal xdac temperature; the 4-wire fan adjusts its speed according to the current
        temperature, and the speed is measured.

    i.  LED×4 KEY×4: pressing a key toggles the corresponding LED; passes once each of the four keys has been
        pressed once.

    j.  **FMC-HPC is a production-fixture test; ignore it.**

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p11_img1.jpg>){width=92%}

    k.  **GTY 25G ibert test**

        Open the ibert project with Vivado 2023.1.

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p11_img2.png>){width=92%}

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p11_img3.png>){width=80%}

        Set the DIP switch to 0000 (JTAG boot mode).

        []{#p12}

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p12_img1.jpg>){width=62%}

        Press the power switch, program the bit file over JTAG, press reset, and then observe the bit errors.

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p12_img2.jpg>){width=92%}

        In PRBS 31-bit mode, because the board uses a core board + carrier board design, TX-POST-Cursor must be set
        to 3.99 dB. You can also use a deep scan to find the optimal GT parameters; this will be explained in more
        detail in a later tutorial.

        ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p12_img3.png>){width=92%}

[]{#p13}

## 1.4 PCIE MIPI Test {#ch1-s4}

1.  Copy the BOOT.bin file of this project to an SD card that has been formatted as **FAT32**.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p13_img1.png>){width=92%}

2.  Insert the SD card into the board, remove the PCIe protective cover, set the DIP switch to SD card boot,
    and connect the ALIENTEK (Zhengdian Atom) IMX415 camera to the MIPI connector.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p13_img2.jpg>){width=92%}

    []{#p14}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p14_img1.jpg>){width=92%}

3.  Insert the board into a PCIe slot of the PC motherboard. **For the power consumption of this project, the
    board's PCI-E power connector does not need to be plugged in; the power supplied through the PCIe edge
    connector is sufficient.**

    **Note: if a PCIe x16 motherboard slot cannot be provided for the board, this project is also backward
    compatible (x8, x4 and x1 all work); a Thunderbolt dock can also be used.**

    If the CPU in your PC has no integrated graphics and a graphics card must be installed: on consumer
    motherboards, slots 1 and 2 usually share the PCIe x16 bandwidth, which can be split as 1×16 or 2×8, so the
    graphics card can only go in the third slot, which only uses the southbridge's PCIe x4. Insert the board in
    the first slot, and connect the graphics card to the third slot through a PCIe riser cable, as shown in the
    figure.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p14_img2.jpg>){width=92%}

    If the CPU in your PC has integrated graphics, plug the monitor into the integrated graphics output, remove
    the graphics card, and insert the board in the first slot.

4.  []{#p15}**Because the board currently boots from the SD card, its boot time does not meet the 100 ms requirement;
    after powering on the PC, click Restart.**

5.  After the restart, the green LED (PL DDR4 initialized successfully) and the red LED (PCIE LINK UP) at the
    board's bracket are both lit.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p15_img1.jpg>){width=92%}

6.  The XDMA device can be seen in Device Manager.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p15_img2.png>){width=92%}

7.  Open this host application, and the camera image is displayed.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p15_img3.png>){width=92%}

    []{#p16}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p16_img1.png>){width=70%}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p16_img2.jpg>){width=92%}

8.  In addition, this project can also measure the PCIe speed: close the mipi\_pcie host application and open
    this software.

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p16_img3.png>){width=92%}

    []{#p17}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p17_img1.png>){width=70%}

    Because the VDMA of the MIPI part is still writing, the speed does not reach the maximum. You can use this
    project instead:

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p17_img2.png>){width=92%}

    ![](<RK-XCZU19EG-F Development Board Quick Start.assets/p17_img3.jpg>){width=70%}
