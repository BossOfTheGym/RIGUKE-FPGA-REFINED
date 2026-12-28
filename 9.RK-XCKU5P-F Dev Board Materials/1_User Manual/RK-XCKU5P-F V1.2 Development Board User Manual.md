---
title: "RK-XCKU5P-F V1.2 Development Board User Manual"
lang: en
---

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description                                                 |
|---------|------------|-------------------------------------------------------------|
| V0.1    | 2025.05.10 | Initial release                                             |
| V0.2    | 2025.08.07 | The ALIENTEK IMX415 camera requires no resistor change      |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of this
document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. Development Board Overview {#sec-1}

The RK-XCKU5P-F development board uses the XILINX Kintex UltraScale+ device xcku5p-2ffvb676I. It is a single-board
design that provides a rich set of peripheral interfaces.

The core part consists of the xcku5p-2ffvb676I, two 1GB DDR4 devices and one 512Mb QSPI FLASH.

The expansion interfaces are: one Gigabit Ethernet port, one QSFP28 100G optical port, one SD card slot, on-board
JTAG, one PCIe 3.0 x4 interface, MIPI CSI (4 lane), FMC HPC, 40-pin IO, and four LEDs and keys.

```{=typst}
#block(breakable: false)[
```

RK-XCKU5P-F development board block diagram:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p4_img1.png>){width=92%}

```{=typst}
]
```

[]{#p5}

## 1.1 FPGA {#sec-1-1}

The board uses the XILINX Kintex UltraScale+ device xcku5p-2ffvb676I. Its main parameters are as follows:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p5_img1.png>){width=92%}

## 1.2 DDR4 {#sec-1-2}

The board carries two Micron 1GB DDR4 devices, part number **MT40A512M16LY-062E**, connected to the HP banks of the FPGA.
Together they form a 32-bit data bus and 2GB of capacity. The maximum DDR4 data rate on the FPGA side is 2666Mbps.

## 1.3 QSPI {#sec-1-3}

The core board is equipped with one 512MBit QSPI FLASH, part number **MX25U51245GZ4I00**, which uses the 1.8V CMOS voltage
standard. Because QSPI FLASH is non-volatile, it can store the FPGA configuration bin file as well as other user data
files. *(Translator's note: the original says "core board"; this board is a single-board design, so this refers to the
core part of the board.)*

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p5_img2.jpg>){width=92%}

[]{#p6}

## 1.4 SD CARD {#sec-1-4}

The board contains one Micro-type SD card interface, which lets users access SD card storage for user data files. The SDIO
signals are connected to FPGA IO pins and both SPI mode and SD mode are supported. The card used is a MicroSD card.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p6_img1.jpg>){width=92%}

## 1.5 DEBUG {#sec-1-5}

The board uses an **FT2232HQ** chip to provide one UART and one JTAG circuit. The FT2232HQ is a dual-channel downloader
chip. Through a single USB cable the computer recognizes several devices, including our serial port device and the JTAG
conversion device. The downloader supports up to 30M and can perform basic debugging functions such as online debugging of
Xilinx FPGAs.

[]{#p7}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p7_img1.jpg>){width=92%}

## 1.6 Gigabit Ethernet {#sec-1-6}

The board has one Gigabit Ethernet interface. The PHY is the REALTEK **RTL8211F-CG** Ethernet PHY chip, which provides
network communication services. The RTL8211F-CG supports 10/100/1000 Mbps network transfer rates and communicates with the
FPGA through an RGMII interface.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p7_img2.jpg>){width=92%}

[]{#p8}

## 1.7 MIPI {#sec-1-7}

The board contains one MIPI CSI (4 LANE) camera interface, which can be used to connect the ALIENTEK MIPI imx415 camera
module (**[see Quick Start](#sec-2) for details**). Together with the FH1159 daughter card, it enables 4K60 video capture and
display.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p8_img1.png>){width=92%}

## 1.8 PCIE {#sec-1-8}

The board has one PCIe 3.0 x4 interface (a PCIe x8 connector form is used to make the connection more secure). Four
transceiver pairs are connected to the PCIe edge (gold-finger) connector, enabling PCIe x4, PCIe x2 and PCIe x1 data
communication.

The PCIe transmit and receive signals are connected directly to the GTY transceivers of FPGA BANK224. The 4 TX signals and
4 RX signals are all connected to the FPGA transceivers as differential signals, and the single-lane communication rate can
reach 8 Gbit bandwidth.

[]{#p9}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p9_img1.jpg>){width=92%}

## 1.9 FMC HPC {#sec-1-9}

The board has one standard FMC HPC expansion connector, to which an FMC daughter card can be connected. The FMC connector
carries 34 differential IO pairs and 8 high-speed GTY transceiver lanes.

The FMC GTY transceivers support rates of 25Gbps.

The 34 differential pairs of the FMC are connected to the HP IOs of FPGA BANK67 67 (*sic*; per the schematic and the pin definitions table the FMC LA signals are on BANK66 and BANK67).
The IO level is determined by the BANK voltage VADJ1 (**default 1.8V**). This supply voltage can be changed by changing the FB
resistor of the DCDC chip (**see [1.16 Power](#sec-1-16) for details**). The other 8 GTY transceiver lanes and the reference
clock signals are connected to the GTY transceivers and clock inputs of FPGA BANK226 and BANK227, respectively.

## 1.10 40PIN IO {#sec-1-10}

The board provides one 2.54mm-pitch 40-pin expansion header (**compatible with ALINX (Heijin)**), used to connect ALINX
modules or peripheral circuits designed by the user. The header has 40 signals: 1 x 5V power, 2 x 3.3V power, 3 x GND, and
34 IOs (17 differential pairs, all length-matched).

The header IOs are connected to PL BANK86 and BANK87 of the FPGA. The level standard is 3.3V by default (**cannot be
changed**).

[]{#p10}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p10_img1.png>){width=92%}

## 1.11 QSFP28 {#sec-1-11}

The board has one QSFP28 optical fiber interface. Users can buy a 100G optical module and plug it into this interface for
optical fiber data communication.

The optical interface is connected to the 4 RX/TX lanes of the GTY transceivers of FPGA BANK225. The TX and RX signals are
connected between the FPGA and the optical module as differential signals, and each TX/RX lane supports a data rate of up to
25Gb/s. The reference clock is provided by the on-board 156.25M differential clock.

[]{#p11}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p11_img1.jpg>){width=92%}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p11_img2.png>){width=92%}

## 1.12 Clocks {#sec-1-12}

The board provides reference clocks for the FPGA: one single-ended clock (reserved) and one differential clock.

1.  One reserved active oscillator on an HD BANK;

    []{#p12}

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p12_img1.png>){width=92%}

2.  One 200MHz differential crystal oscillator, which can be used as the reference clock of the DDR4 or by user logic
    circuits;

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p12_img2.png>){width=92%}

## 1.13 FAN {#sec-1-13}

The FPGA generates a large amount of heat during normal operation, so a heatsink and a fan are added on the board for the
chip to prevent it from overheating.

The fan is a two-wire fan and does not support PWM speed control.

[]{#p13}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p13_img1.jpg>){width=75%}

## 1.14 LED {#sec-1-14}

The board has 4 user LEDs, one power indicator LED and one FPGA DONE LED.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p13_img2.png>){width=37%}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p13_img3.jpg>){width=43%}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p13_img4.png>){width=43%}

[]{#p14}

## 1.15 KEY {#sec-1-15}

The board has 4 user keys.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p14_img1.jpg>){width=37%}

## 1.16 Power {#sec-1-16}

The input power supply of the board is 12V (input range 10-14V), with a push-button switch to turn the power on and off. The
input has over-current, reverse-polarity and TVS over-voltage protection.

The board can also be powered through PCIe. The PCIe supply is 12V (**when powered through PCIe, the push-button switch has
no effect**).

The FMC voltage can be changed to 1.2V/1.8V simply by modifying the resistor marked RA (**for 1.2V, change RA to a 1K
resistor**).

[]{#p15}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p15_img1.png>){width=92%}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p15_img2.png>){width=92%}

[]{#p16}

## 1.17 Structure Drawing {#sec-1-17}

**Board dimensions: 131.064x107.62x39.5 (unit: mm)**

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p16_img1.png>){width=92%}

[]{#p17}

# Chapter 2. Quick Start {#sec-2}

## 2.1 Preparation Before Use {#sec-2-1}

**Before leaving the factory, the QSPI FLASH of the board has been programmed with the test bit file. For the xdma driver
please refer to the tutorial; it is not repeated here.**

Required items:

| No. | Name                | Quantity |
|-----|---------------------|----------|
| 1   | Test board card     | 1        |
| 2   | TYPE-C cable        | 1        |
| 3   | Computer            | 1        |
| 4   | 12V 3A power supply | 1        |

Optional items:

| No. | Name                                  | Quantity |
|-----|---------------------------------------|----------|
| 1   | Network cable                         | 1        |
| 2   | 100G optical module                   | 1        |
| 3   | ALIENTEK IMX415 camera                | 1        |
| 4   | SD card (2.0, 8G-32G)                 | 1        |
| 5   | FMC loopback card                     | 1        |

### Ethernet port {.unnumbered .unlisted}

```{=typst}
#block(breakable: false)[
```

The default IP address of the board is 192.168.1.10, so change the IP address in the network adapter settings to
192.168.1.102 to keep both in the same subnet;

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p17_img1.png>){width=57%}

```{=typst}
]
```

[]{#p18}

### 100G optical module {.unnumbered .unlisted}

The test uses an Intel CWDM4 100G optical module (about 90 yuan each on Xianyu, choose as you see fit) plus an LC fiber;

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p18_img1.jpg>){width=76%}

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p18_img2.jpg>){width=71%}

*Note (translation): the Chinese text of this Taobao order screenshot has been overpainted in English: shop "Taobao Cable King", status "Transaction successful", item "Deep orange-yellow [lc-lc single-mode patch cord];3m", "7-day no-reason returns", and on the thumbnail "Genuine / Direct / Custom" (genuine product, direct sale, custom made), "Single-mode duplex patch cord" and "Shanghai". No legible Chinese remains in the image.*

### ALIENTEK IMX415 camera {.unnumbered .unlisted}

The MIPI CSI (4 lane) interface is compatible with the ALIENTEK IMX415 camera and enables 4K 60 video capture. **To use this
function, you need to update the factory image yourself by following [Chapter 3: Flashing the Factory Bit](#sec-3).**

Note: Previously, because an IO pin output the CLK to the IMX415 and the I2C was abnormal, a resistor was changed so that the
crystal oscillator on the IMX415 board is used. This BUG has now been fixed and the resistor does not need to be changed (if
it has already been changed, it does not matter, as long as one clock is supplied to the IMX415; there is no need to change it
back). However, the factory image has not yet been updated on the boards; please bear with us.

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p18_img3.jpg>){width=92%}

*Note (translation): the silkscreen logo on the board reads "ALIENTEK" (brand name, Zhengdian Yuanzi). The rest of the silkscreen is in English (ATK-MCIMX415 V1.5, www.openedv.com, component designators).*

[]{#p19}

## 2.2 General Test {#sec-2-2}

Connect the board as shown in the figure below **(note that the MIPI camera is connected on the top side)**:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p19_img1.jpg>){width=92%}

Note: The test uses a Thunderbolt docking station. The board can also be plugged directly into the computer motherboard, in
which case no external power supply is needed.

1.  Press the power switch (if the power supply is plugged into the docking station, or the board is plugged into the
    motherboard, the power switch has no effect)
2.  Plug the board into the Thunderbolt port of the computer
3.  After the DONE LED (white) lights up, open the test tool from the cloud drive

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p19_img2.png>){width=92%}

4.  []{#p20}The camera image is displayed automatically by default, with the frame rate shown in the lower right corner. Click the
    Start button in the upper right corner

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p20_img1.jpg>){width=92%}

5.  Use the two tools in the cloud drive to test ETH and UART respectively. Both are loopback tests

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p20_img2.png>){width=92%}

    []{#p21}

    ```{=typst}
    #block(breakable: false)[
    ```

    ETH:

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p21_img1.png>){width=80%}

    ```{=typst}
    ]
    ```

    ```{=typst}
    #block(breakable: false)[
    ```

    UART:

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p21_img2.png>){width=80%}

    ```{=typst}
    ]
    ```

6.  []{#p22}SDCARD: The board writes 512 bytes of data to a specified sector address of the SD card, then reads the data back and
    verifies that it is correct
7.  KEY LED: After a key is pressed, the corresponding LED toggles. The test passes once all four keys have been pressed
8.  FMC LA and 40PIN are tools used at the factory to test the IOs with a fixture; please ignore the errors reported for them
    during user testing.

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p22_img1.jpg>){width=92%}

## 2.3 GTY Test {#sec-2-3}

```{=typst}
#block(breakable: false)[
```

Connect the board as shown in the figure below **(the loopback card is not required)**:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p22_img2.jpg>){width=92%}

```{=typst}
]
```

[]{#p23}

1.  Use Vivado 2023.1 (written "vivado23.1" in the original) to open the project from the cloud drive

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p23_img1.png>){width=92%}

2.  Click Open Target - Auto Connect

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p23_img2.png>){width=92%}

3.  Close this prompt

    []{#p24}

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p24_img1.png>){width=92%}

4.  Press the power switch; the JTAG chain recognizes the chip

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p24_img2.png>){width=92%}

5.  Click Program flash *(Translator's note: the screenshot below highlights "Program device".)*

    []{#p25}

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p25_img1.jpg>){width=92%}

6.  Click Auto-detect links; 12 links can be seen (if no loopback card is inserted, only the 4 links of the QSFP28)

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p25_img2.png>){width=92%}

    []{#p26}

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p26_img1.png>){width=92%}

### Eye diagram test {.unnumbered .unlisted}

```{=typst}
#block(breakable: false)[
```

QSFP28 eye diagram:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p26_img2.jpg>){width=92%}

```{=typst}
]
```

```{=typst}
#block(breakable: false)[
```

FMC GTY eye diagram:

![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p26_img3.jpg>){width=92%}

```{=typst}
]
```

[]{#p27}

# Chapter 3. Flashing the Factory Bit {#sec-3}

1.  Use the bat script in the cloud drive to program the FLASH. Edit the bat script so that it points to the Vivado path on the
    user's computer

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p27_img1.png>){width=92%}

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p27_img2.png>){width=92%}

2.  Connect the board's JTAG and power supply
3.  Double-click the bat script to start programming; it takes about five minutes
4.  When programming is complete, restart the board to boot the factory bit

    ![](<RK-XCKU5P-F V1.2 Development Board User Manual.assets/p27_img3.png>){width=92%}
