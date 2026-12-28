---
title: "RK-XCZU19EG-F Development Board User Manual"
lang: en
---

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2025.10.05 | Initial release |

[]{#p3}

*Original pages 3–4 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

# Chapter 1. Development Board Overview {#ch1}

The RK-XCZU19EG-F development board uses a Xilinx Zynq UltraScale+ MPSoC device, part number XCZU19EG-2FFVC1760I.
Zynq UltraScale+ MPSoC is Xilinx's second-generation Zynq platform, integrating a powerful processing system (PS)
and user-programmable logic (PL) in a single device. The processing system features a flagship ARM® Cortex®-A53
64-bit quad-core or dual-core processor and a Cortex-R5 dual-core real-time processor.

The RK-XCZU19EG-F development board uses a core board + carrier board design; the core board and the carrier
board are connected by four 240-pin SAMTEC high-speed board-to-board connectors.

RK-XCZU19EG-F development board block diagram:

![](<RK-XCZU19EG-F Development Board User Manual.assets/p5_img1.png>){width=92%}

[]{#p6}

## 1.1 Core Board {#ch1-s1}

The core board measures 89.92mm x 74.93mm. Apart from the banks already used by the core board peripherals, all
other banks are brought out. The traces between the chip and the connectors on the core board are length-matched
and routed as differential pairs, and the carrier board schematic library, footprint library, reference design
and other materials are provided, which makes it very convenient for users who need to do their own (secondary)
development.

Core board block diagram:

![](<RK-XCZU19EG-F Development Board User Manual.assets/p6_img1.png>){width=92%}

[]{#p7}

### 1.1.1 MPSOC {#ch1-s1-1}

XCZU19EG resource overview:

![](<RK-XCZU19EG-F Development Board User Manual.assets/p7_img1.png>){width=92%}

### 1.1.2 DDR4 {#ch1-s1-2}

On the PS side, five DDR4 devices, part number **MT40A1G16KD-062E**, are attached via BANK504 at a data rate of
2400Mbps, forming a 72-bit data bus with a capacity of 8GB+ECC.

On the PL side, four DDR4 devices of the same type are attached via BANK69, 70 and 71 at a data rate of 2400Mbps,
forming a 64-bit data bus with a capacity of 8GB.

### 1.1.3 QSPI {#ch1-s1-3}

The core board carries two QSPI FLASH devices, part number **MX25U51245GZ4I00**, 512Mb each, 1Gb in total. They
are used in dual-device parallel mode, extended to 8 bits, at the 1.8V CMOS voltage standard.

Because QSPI FLASH is non-volatile, it can be used as the system boot device to store the system boot []{#p8}images. These images mainly
include the FPGA bit file, the ARM application code and other user data files.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p8_img1.png>){width=80%}

### 1.1.4 EMMC {#ch1-s1-4}

The core board carries one EMMC device connected to PS BANK500, part number **KLMCG4JETD-B041**, 64GB in total.
It supports the HS-MMC interface of the JEDEC e-MMC V5.0 standard, with 1.8V or 3.3V I/O levels. The data width
between the eMMC FLASH and the XCZU19EG is 8 bits.

Because eMMC FLASH has a large capacity and is non-volatile, in a ZYNQ system it can serve as the system's
mass-storage device, for example to store ARM applications, system files and other user data files.

### 1.1.5 Clocks {#ch1-s1-5}

The core board provides reference clocks for the PS system and for the PL logic, as well as the RTC real-time
clock, so that the PS system and the PL logic can work independently.

1.  A 32.768KHZ passive crystal serves as the clock input of the XCZU19EG RTC;

    ![](<RK-XCZU19EG-F Development Board User Manual.assets/p8_img2.png>){width=92%}

2.  []{#p9}A 33.333MHZ active oscillator serves as the clock input of the XCZU19EG PS system;

    ![](<RK-XCZU19EG-F Development Board User Manual.assets/p9_img1.png>){width=92%}

3.  The board provides a differential 200MHz PL system clock source, used as the reference clock of the DDR4
    controller. The oscillator output is connected to a global clock pin (MRCC) of PL BANK70; this global clock can
    drive the DDR4 controller and user logic inside the FPGA.

    ![](<RK-XCZU19EG-F Development Board User Manual.assets/p9_img2.png>){width=92%}

### 1.1.6 Connectors {#ch1-s1-6}

The core board provides four high-speed expansion ports, connected to the carrier board through four 240-pin
board-to-board connectors. The connectors are SAMTEC **ADM6-60-01.5-L-4-2-A-TR**; the mating connector on the
carrier board is **ADF6-60-03.5-L-4-2-A-TR**. Apart from the banks already used by the core board peripherals,
all other banks are brought out. For the connector pin definitions, refer to the schematic; for length matching,
see **XCZU19EG\_CORE V1.0 Core Board Length Matching Notes.xls**.

*Translator's note: the file supplied in this package is
`2_Hardware/1_Core Board/XCZU19EG-CORE V0.1 Core Board Length Matching Notes.xlsx`.*

### 1.1.7 LED {#ch1-s1-7}

The board has one power indicator LED.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p9_img3.png>){width=74%}

[]{#p10}

### 1.1.8 Power Supply {#ch1-s1-8}

The core board is powered from +12V, supplied through the carrier board. On the core board, two
**TPS543C20ARVFR** power regulators in parallel deliver up to 80A of output current and provide the 0.85V core
supply for the XCZU19EG PL VCCINT, and two LDOs (**TPS74801DRCR**) provide low-ripple supplies for PS-GTR.

The five bank supplies for BANK64–68 are provided by the carrier board, so they are easy to change.

In addition, a PMIC, **TPS6508640**, generates the other supplies required by the XCZU19EG. The block diagram of
the TPS6508640 design is shown below:

![](<RK-XCZU19EG-F Development Board User Manual.assets/p10_img1.png>){width=92%}

[]{#p11}

### 1.1.9 Mechanical Drawing {#ch1-s1-9}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p11_img1.png>){width=92%}

89.92mm x 74.93mm (3540mil x 2950mil); all 4 screw holes are 3.175mm (125mil) in diameter.

[]{#p12}

## 1.2 Carrier Board {#ch1-s2}

The carrier board measures 178.46mm x 168.43mm and extends the core board with a rich set of peripheral
interfaces, including MIPI, PL ETH, PL UART, EEPROM, reserved HD IO, M.2, USB3.0, DP, PS ETH, on-board JTAG,
RTC battery, QSFP28, PCIE3.0 x16, FMC HPC, LED and KEY, meeting the needs of most users.

RK-XCZU19EG-F development board block diagram:

![](<RK-XCZU19EG-F Development Board User Manual.assets/p5_img1.png>){width=92%}

[]{#p13}

### 1.2.1 DP {#ch1-s2-1}

The carrier board has one DisplayPort output interface for video display. The interface supports the VESA
DisplayPort V1.2a output standard, up to 4K x 2K\@30Fps output, and the Y-only, YCbCr444, YCbCr422, YCbCr420 and
RGB video formats, with 6, 8, 10 or 12 bits per color.

The DisplayPort data lanes are driven directly by the XCZU19EG BANK505 PS MGT; the MGT LANE2 and LANE3 TX signals
are connected to the DP connector as differential pairs. The DisplayPort auxiliary channel is connected to PS MIO
pins, and the clock is a 27MHZ differential clock output by the LMK03328 clock chip on the carrier board.
**Users without a DP monitor input should be careful when buying a DP-to-HDMI cable: the vast majority of
adapter cables on the market do not work with the XILINX DP interface.**

### 1.2.2 USB3.0 {#ch1-s2-2}

The carrier board has one USB3.0 port, supporting OTG mode, with data rates of up to 5.0Gb/s. USB3.0 is
connected via the PIPE3 interface, and USB2.0 via the ULPI interface to an external USB3320 chip; the clock is
a 26MHZ differential clock output by the LMK03328 clock chip on the carrier board. This provides high-speed
USB3.0 and USB2.0 data communication.

### 1.2.3 M.2 {#ch1-s2-3}

The carrier board has one M.2 interface (PCIE 2.0 x1) for an M.2 SSD, with communication speeds of up to 6Gbps.
The M.2 interface uses an M-key slot and supports only PCI-E, not SATA, so users must choose a PCIE-type SSD
**(the author uses a 970EVO; SN750 and SN850 do not work, for details see
[this link](https://support.xilinx.com/s/question/0D52E00006hpRQxSAM/nvme-timeout-completion-polled-vivado-20211-petalinux-202101?language=en_US))**.

The PCIE signals are connected directly to the BANK505 PS GTR transceivers, on PS GTR LANE1. The PS GTR and PCIE
clocks are both provided by the LMK03328, both at 100Mhz.

### 1.2.4 SDCARD {#ch1-s2-4}

The carrier board has a Micro SD card slot giving the user access to SD card storage, used to store the
XCZU19EG BOOT program, the Linux kernel, the file system and other user data files.

The SDIO signals are connected to XCZU19EG PS BANK501 through a TXS02612 level translator.

### 1.2.5 DEBUG {#ch1-s2-5}

The development board uses an **FT2232HQ** chip to provide one UART and one JTAG circuit. The FT2232HQ is a
dual-channel downloader chip: over a single USB cable the PC recognizes several devices, including our serial
port device and the JTAG adapter. The downloader supports up to 30M and can perform basic debugging functions
such as in-system debugging of Xilinx FPGAs.

[]{#p14}

### 1.2.6 RTC {#ch1-s2-6}

BAT1 on the carrier board is a 1.5V button cell (type LR44, 1.5V). When the system is powered off, the button
cell keeps powering the RTC, so continuous time information is available.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p14_img1.png>){width=58%}

### 1.2.7 DIP Switch {#ch1-s2-7}

The carrier board has a DIP switch used to select the boot mode (only the boot modes in the red boxes below
can be selected). **The ON side of the DIP switch is 0.**

![](<RK-XCZU19EG-F Development Board User Manual.assets/p14_img2.jpg>){width=92%}

### 1.2.8 Gigabit Ethernet {#ch1-s2-8}

The carrier board has 2 Gigabit Ethernet ports: one connected to the PS side and the other to the PL side. The
REALTEK RTL8211F-CG Ethernet PHY chip provides network communication. The RTL8211F-CG supports 10/100/1000 Mbps
transfer rates and communicates with the MAC layer (GEM3) of the XCZU19EG system over the RGMII interface.

[]{#p15}

### 1.2.9 MIPI {#ch1-s2-9}

The development board has one MIPI CSI (4 LANE) camera interface (the same as the MIPI interface of the
RK-XCKU5P-F), which can be used with the ALIENTEK MIPI imx415 camera module (**for details see the Quick Start
guide**).

![](<RK-XCZU19EG-F Development Board User Manual.assets/p15_img1.png>){width=92%}

### 1.2.10 PCIE {#ch1-s2-10}

The development board has one PCIe3.0 x16 interface: 16 transceiver pairs are connected to the PCIE edge
(gold-finger) connector, allowing PCIex16, PCIex8, PCIex4, PCIex2 and PCIex1 data communication.

The PCIe transmit and receive signals are connected directly to the GTH transceivers of FPGA BANK228–231; all 16
TX and RX lanes are connected to the FPGA transceivers as differential pairs, with up to 8G bit per lane.

In addition, PCIE can supply 12V to the development board. The board can be powered either from PCIE or from the
power adapter; connecting both at the same time is also allowed.

[]{#p16}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p16_img1.png>){width=92%}

### 1.2.11 EEPROM {#ch1-s2-11}

The carrier board carries one EEPROM, part number **AT24C256C-SSHL-T**, with a capacity of 256Kbit at address
0x50, connected to the PL side over the I2C bus.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p16_img2.png>){width=92%}

[]{#p17}

### 1.2.12 QSFP28 {#ch1-s2-12}

The development board has 4 QSFP28 optical ports; users can buy 100G optical modules and plug them into these
ports for optical data communication.

The optical ports are connected to the 4 RX/TX lanes of the four GTY transceiver quads in FPGA BANK128–131; TX and
RX signals are connected between the FPGA and the optical modules as differential pairs, with data rates of up
to 25Gb/s per TX and RX lane.

The LMK03328 clock chip on the carrier board outputs four 156.25MHZ differential clocks to the GTY transceivers.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p17_img1.png>){width=92%}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p17_img2.png>){width=92%}

### 1.2.13 4-Wire PWM Fan {#ch1-s2-13}

The FPGA generates a lot of heat in normal operation, so a heatsink and a fan are fitted on the board to keep
the chip from overheating. The fan is a 4-wire fan supporting PWM speed control and a tachometer (speed feedback)
signal.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p17_img3.png>){width=92%}

[]{#p18}

### 1.2.14 PL UART {#ch1-s2-14}

The carrier board has one UART-to-USB interface connected to the PL side. The converter chip is a **CH340K**,
and the USB connector is TYPE-C; it can be connected to a PC USB port with a USB cable for serial data
communication.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p18_img1.png>){width=92%}

### 1.2.15 HD IO x20 (Reserved Pin Header) {#ch1-s2-15}

The development board has a 26-pin expansion header with 2.54mm pitch for the user's own peripheral circuits.
It carries 20 signals: one 5V supply, two 3.3V supplies, 3 GND and 20 IO (10 differential pairs, all
length-matched).

The header IO is connected to BANK93 of the FPGA PL; the I/O standard is 3.3V by default **(cannot be changed)**.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p18_img2.png>){width=92%}

### 1.2.16 FMC {#ch1-s2-16}

The carrier board has two standard FMC HPC expansion ports, forming a dual-card array, compliant with the
**VITA 57.1 standard**, for external FMC modules. Each FMC port carries 36 differential IO pairs
**(all length-matched)** and 8 GTH transceiver pairs **(intra-pair length-matched)**.

The LA I/O standard is 1.8V by default **(can be changed to 1.2V with the DIP switch)** and supports LVDS data
communication. GTH runs at up to 16.3Gb/s.

[]{#p19}

### 1.2.17 PLL {#ch1-s2-17}

The carrier board has an **LMK03328RHSR** clock generator that outputs 8 differential clocks, providing the
clocks needed by the QSFP28 and PS GTR peripherals.

**Because the internal flash of the LMK03328 is rated for only slightly more than 100 write cycles, no tutorial
is provided for it and modifying it is not recommended; the factory configuration already meets the vast
majority of needs.**

![](<RK-XCZU19EG-F Development Board User Manual.assets/p19_img1.png>){width=92%}

Factory default clock configuration:

```{=typst}
#figure(kind: table, supplement: [Table], caption: [Factory default clock configuration],
table(columns: (auto, auto, 1fr, auto), align: left + horizon, stroke: 0.5pt,
  table.header([*Channel*], [*Target*], [*Purpose*], [*Frequency (MHZ)*]),
  [0], [QSFP2\_CLK], table.cell(rowspan: 4)[QSFP28 reference clock], table.cell(rowspan: 4)[156.25],
  [1], [QSFP3\_CLK],
  [3], [QSFP4\_CLK],
  [4], [QSFP1\_CLK],
  [5], [505\_USB\_CLK], [PS GTR USB clock], [26],
  [6], [505\_DP\_CLK], [PS GTR DP clock], [27],
  [7], [505\_PCIE\_REFCLK], [PS GTR PCIE clock], [100],
  [8], [PCIE\_REFCLK], [M.2 clock], [100],
)) <tbl-clocks>
```

### 1.2.18 LED {#ch1-s2-18}

2 PL-side LEDs (red/green): can be used for system running and status indication;\
2 PS-side LEDs (green), 2 PL-side LEDs (green);\
PS\_ERROR\_OUT (red): hardware error / PMU fault indicator;\
PS\_ERROR\_STATUS (red): security lockdown status indicator;\
FPGA\_DONE (white): PL configuration done indicator;\
POW\_LED (green): carrier board 3.3V power status indicator.

### 1.2.19 KEY {#ch1-s2-19}

1 system reset button;\
2 PS-side buttons, 2 PL-side buttons.

[]{#p20}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p20_img1.png>){width=92%}

[]{#p21}

### 1.2.20 Power Supply {#ch1-s2-20}

The development board's input supply is 12V **(compatible with PCI-E 6Pin, input range 10–14V)**, with a push
button switch (SW1) to switch the power on and off. The input has overcurrent, reverse-polarity and TVS
overvoltage protection.

The board can also be powered via PCIE; PCIE power is a direct 12V feed that does not go through the push button
switch. The LA I/O level of the two FMC interfaces can be switched between 1.2V and 1.8V.

![](<RK-XCZU19EG-F Development Board User Manual.assets/p21_img1.png>){width=92%}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p21_img2.png>){width=92%}

[]{#p22}

### 1.2.21 Mechanical Drawing {#ch1-s2-21}

![](<RK-XCZU19EG-F Development Board User Manual.assets/p22_img1.png>){width=92%}

178.46mm x 168.43mm;\
all 11 screw holes are 3.175mm (125mil) in diameter.
