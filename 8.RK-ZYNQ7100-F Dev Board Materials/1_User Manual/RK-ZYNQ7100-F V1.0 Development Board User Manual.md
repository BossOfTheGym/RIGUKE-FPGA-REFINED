---
title: "RK-ZYNQ7100-F V1.0 Development Board User Manual"
lang: en
---

[]{#p1}

*Original page 1 is the cover page; its title (RK-ZYNQ7100-F V1.0 Development Board User Manual) is the title of this document.*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.10.13 | Initial release |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. Development Board Overview {#ch1}

The RK-ZYNQ7100-F development board uses the XC7Z100-2FFG900 from the XILINX ZYNQ7000 series. Using ARM+FPGA SoC
technology, it integrates a dual-core ARM Cortex-A9 and FPGA programmable logic on a single chip.

The board is a full-board design with a rich set of peripheral interfaces.

The core part consists of the ZYNQ7100 + 4 DDR3 + eMMC + QSPI FLASH.

The expansion interfaces are: two SFP+, two SATA, one PS ETH, one PL ETH, onboard JTAG+UART two-in-one, one 4-wire
variable-speed fan, one EEPROM, one MIPI, one HDMI input, one HDMI output, one SD CARD, one FMC HPC interface, one
USB 2.0 HOST/SLAVE, six PL LEDs, four PL KEYs, one 40PIN IO interface, and one PCIE2.0 x4 interface.

RK-ZYNQ7100-F development board structure diagram:

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p4_img1.png>){width=92%}

*(sic: the diagram shows a "SATA x2" box twice, on the left and at the bottom; the text above lists two SATA
interfaces in total.)*

[]{#p5}

## 1.1 ZYNQ {#ch1-s1}

The board uses a chip from the Xilinx Zynq7000 series, model **XC7Z100-2FFG900**. The chip's PS system integrates
two ARM Cortex™-A9 processors, AMBA® interconnect, internal memory, external memory interfaces and peripherals. These
peripherals mainly include the USB bus interface, Ethernet interface, SD/SDIO interface, I2C bus interface, CAN bus
interface, UART interface, GPIO, etc. The PS can run independently and boots at power-up or reset. The overall block
diagram of the ZYNQ7000 chip is shown below:

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p5_img1.png>){width=92%}

The main parameters of the PS system part are as follows:

- Application processor based on the ARM dual-core CortexA9, ARM-v7 architecture, up to 800MHz
- 32KB level-1 instruction and data cache per CPU, 512KB level-2 cache shared by the 2 CPUs
- On-chip boot ROM and 256KB on-chip RAM
- External memory interface, supports 16/32 bit DDR2 and DDR3 interfaces
- Two Gigabit Ethernet controllers supporting: scatter-gather DMA, GMII, RGMII, SGMII interfaces
- Two USB2.0 OTG interfaces, each supporting up to 12 nodes
- Two CAN2.0B bus interfaces
- Two SD card, SDIO and MMC compatible controllers
- 2 SPI, 2 UARTs, 2 I2C interfaces
- 54 multi-function configurable IOs, which can be configured by software as general-purpose IO or peripheral
  control interfaces
- High-bandwidth connections within the PS and from the PS to the PL

The main parameters of the PL logic part are as follows:

- Logic Cells: 444K;
- Look-up tables (LUTs): 277400
- Flip-flops: 554,800
- Multipliers 18x25MACCs: 2020;
- Block RAM: 26.5Mb;
- 16 high-speed GTX transceivers, supporting PCIE Gen2x8;
- 2 AD converters, which can measure on-chip voltage and temperature sensing and up to 17 external differential
  input channels, 1MBPS

[]{#p6}

## 1.2 DDR3 {#ch1-s2}

The board carries four Micron DDR3 SDRAM chips (1GB each for PS and PL, 2GB in total), model
**MT41K256M16TW-107:P**. Two DDR3 SDRAM chips form a 32bit bus width.

The DDR3 SDRAM on the PS side runs at up to 533MHz (data rate 1066Mbps); the two DDR3 chips are connected directly
to the memory interface of BANK 502 of the ZYNQ processing system (PS).

The DDR3 SDRAM on the PL side runs at up to 800MHz (data rate 1600Mbps); the two DDR3 chips are connected to the
interfaces of BANK33 and BANK34 of the FPGA.

## 1.3 QSPI {#ch1-s3}

The board carries 2 Quad-SPI FLASH chips of 256MBit each, forming an 8-bit-wide data bus. The FLASH model is
**W25Q256FVEI**; it uses the 3.3V CMOS voltage standard.

Because QSPI FLASH is non-volatile, it can be used as the system boot device to store the system boot image. This
image mainly includes the FPGA bit file, the ARM application code and other user data files.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p6_img1.png>){width=92%}

[]{#p7}

## 1.4 EMMC {#ch1-s4}

The board carries one high-capacity 8GB eMMC FLASH chip, model **KLM8G1GETF-B041**. It supports the HS-MMC interface
of the JEDEC e-MMC V5.0 standard, with 1.8V or 3.3V I/O levels. The data width between the eMMC FLASH and the ZYNQ is
4bit.

Because eMMC FLASH has high capacity and is non-volatile, in a ZYNQ system it can be used as the system's
mass-storage device, for example to store ARM application programs, system files and other user data files.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p7_img1.png>){width=92%}

[]{#p8}

## 1.5 SD CARD {#ch1-s5}

The board includes one Micro SD card interface, giving the user access to SD card memory for storing the BOOT
program, the Linux operating system kernel, the file system and other user data files.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p8_img1.png>){width=92%}

## 1.6 EEPROM {#ch1-s6}

The board carries one EEPROM, model **AT24C256C-SSHL-T**, capacity 256Kbit, address 0x50. It communicates with the
FPGA over the I2C bus.

Note: it shares the same I2C bus with MIPI CSI.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p8_img2.png>){width=92%}

[]{#p9}

## 1.7 DEBUG {#ch1-s7}

The board uses one **FT2232HQ** chip, which provides one UART and one JTAG circuit. The FT2232HQ is a dual-channel
downloader chip. Over a single USB cable the PC recognises several devices, including our serial port device and
the JTAG adapter device. The downloader supports up to 30M and provides basic debug functions such as in-circuit
debugging of Xilinx FPGAs and ARM, and code breakpoints for ARM.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p9_img1.png>){width=92%}

## 1.8 USB2.0 HOST/SLAVE {#ch1-s8}

The board has 1 USB2.0 HOST/SLAVE interface. The USB2.0 transceiver is a 1.8V, high-speed **USB3320C-EZK** chip with
a standard ULPI interface. The ZYNQ's USB bus interface is connected to the USB3320C-EZK transceiver to implement
high-speed USB2.0 Host-mode data communication. The USB data and control signals of the USB3320C are connected to
the IOs of BANK501 on the PS side of the ZYNQ chip. A 24MHz crystal provides the system clock for the USB3320C chip.

The USB interfaces are flat USB connectors (USB Type A and TYPEC), so the user can connect different USB Slave
peripherals at the same time (for example a USB mouse and a USB keyboard); TYPEC can also be used to connect to a
host. In addition, the board provides +5V power for the USB HOST interface.

[]{#p10}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p10_img1.png>){width=92%}

*(LED colour in the figure: emerald green; the label is shortened to "green" for space.)*

## 1.9 Gigabit Ethernet {#ch1-s9}

The board has 2 Gigabit Ethernet interfaces: 1 is connected to the PS side and the other to the PL side. The PHY
chip is the REALTEK **RTL8211F-CG** Ethernet PHY, which provides network communication for the user. The RTL8211F-CG
supports 10/100/1000 Mbps network transfer rates and exchanges data with the MAC layer of the ZYNQ7100 system over
the RGMII interface.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p10_img2.png>){width=92%}

[]{#p11}

## 1.10 MIPI {#ch1-s10}

The board includes one MIPI (2 LANE) camera interface, which can be used to connect the ALINX MIPI OV5641 camera
module. *(sic: "OV5641"; the Quick Start lists this camera as "AN5641".)*

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p11_img1.png>){width=92%}

## 1.11 HDMI OUT {#ch1-s11}

The HDMI output interface is implemented with the ANALOG DEVICE **ADV7511** HDMI (DVI) encoder chip. It supports
output up to 1080P\@60Hz and supports 3D output.

[]{#p12}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p12_img1.png>){width=92%}

## 1.12 HDMI IN {#ch1-s12}

The HDMI input interface uses the ANALOG DEVICE **ADV7611** HDMI decoder chip. It supports input up to
1080P\@60Hz and supports data output in different formats.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p12_img2.png>){width=92%}

[]{#p13}

## 1.13 PCIE {#ch1-s13}

The board has one PCIe x4 interface (in the PCIe x8 connector form factor, for a more secure connection). 4
transceiver pairs are connected to the PCIE edge (gold-finger) connector, enabling PCIe x4, PCIe x2 and PCIe x1 data
communication. *(sic: the source writes "PCIEex4".)*

The transmit and receive signals of the PCIe interface are connected directly to the GTX transceivers of ZYNQ
BANK111. The 4 TX signals and the RX signals are all connected to the ZYNQ transceivers as differential signals; the
communication rate of a single lane is up to 5G bit.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p13_img1.png>){width=92%}

## 1.14 FMC HPC {#ch1-s14}

The board has one standard FMC HPC expansion port for connecting FMC daughter cards. The FMC expansion port carries
34 pairs of differential IO signals and 8 high-speed GTX transceiver signals.

The 34 differential pairs of the FMC expansion port are connected to the IOs of BANK12 and 13 of the ZYNQ chip. The
IO level standard is determined by the BANK voltage VADJ1 (default 2.5V); this supply voltage can be changed by
changing the FB resistor of the DCDC chip. In addition, the 8 GTX transceiver signals and the reference clock
signals are connected to the GTX transceivers and clock inputs of ZYNQ BANK109 and BANK110.

## 1.15 40PIN IO {#ch1-s15}

The board provides one 40-pin expansion port with 2.54mm pitch **(compatible with ALINX)**, used to connect the
various ALINX modules or the user's own peripheral circuits. The expansion port has 40 signals: 1 × 5V power, 2 ×
3.3V power, 3 × GND and 34 IOs (17 differential pairs, all length-matched).

The IOs of the expansion port are connected to BANK10 of the FPGA chip PL; the level standard defaults to 3.3V
**(changeable)**.

[]{#p14}

## 1.16 SFP+ {#ch1-s16}

The board has 2 optical fibre interfaces. The user can buy SFP optical modules (1.25G, 2.5G and 10G modules on the
market) and plug them into these 4 optical interfaces for optical fibre data communication. *(sic: "4"; the board
has 2 optical interfaces.)*

The 2 optical interfaces are connected to 2 RX/TX lanes of the GTX transceivers of ZYNQ BANK112. The TX and RX
signals connect the ZYNQ and the optical modules as differential signals; the data rate of each TX transmit and RX
receive lane is up to 10Gb/s. The reference clock is provided by the onboard 156.25M differential clock.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p14_img1.png>){width=92%}

## 1.17 SATA {#ch1-s17}

The board has 2 SATA interfaces (**no SATA-related technical materials or support are provided for the time
being**).

The 2 SATA interfaces are connected to 2 RX/TX lanes of the GTX transceivers of ZYNQ BANK112; the TX and RX signals
are all connected as differential signals. The reference clock is provided by the onboard 150M differential clock.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p14_img2.png>){width=92%}

[]{#p15}

## 1.18 Clocks {#ch1-s18}

The board provides separate reference clocks for the PS system and the PL logic, so that the PS system and the PL
logic can work independently.

1.  One 33.333MHZ active crystal oscillator as the clock input of the ZYNQ7100 PS system;

    ![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p15_img1.png>){width=92%}

2.  One 50MHZ active crystal oscillator as the clock input of the ZYNQ7100 PL system;

    ![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p15_img2.png>){width=92%}

3.  Three differential oscillators: 200MHZ: PL system clock source, used as the reference clock of the DDR3
    controller; 156.25MHZ: SFP+ reference clock; 150MHZ: SATA reference clock.

    []{#p16}

    ![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p16_img1.png>){width=92%}

## 1.19 FAN {#ch1-s19}

The ZYNQ7100 generates a lot of heat in normal operation, so a heatsink and a fan have been added to the chip on the
board to prevent it from overheating.

The fan is a 4-wire fan and supports PWM speed control and a speed feedback signal.

[]{#p17}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p17_img1.png>){width=92%}

## 1.20 LED {#ch1-s20}

The board includes 4 PL-side LEDs and 2 PL-side status indicator LEDs, one power indicator and one FPGA DONE LED.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p17_img2.png>){width=43%}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p17_img3.png>){width=48%}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p17_img4.png>){width=48%}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p17_img5.png>){width=48%}

[]{#p18}

## 1.21 KEY {#ch1-s21}

The board includes 4 PL-side push buttons and one reset button.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p18_img1.png>){width=43%}

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p18_img2.png>){width=48%}

## 1.22 DIP Switch {#ch1-s22}

The two-position DIP switch on the board is used to select the boot mode (only the boot modes in the red boxes in
the figure below can be selected). The ON side of the DIP switch is 0.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p18_img3.png>){width=92%}

[]{#p19}

## 1.23 Power Supply {#ch1-s23}

The board's input power is 12V (input range 10-14V), with a push-button switch to switch the power on and off. The
input has overcurrent, reverse-polarity and TVS overvoltage protection.

The board can also be powered through PCIE; the PCIE supply is a direct 12V feed and does not go through the
push-button switch.

The FMC and 40PIN IO voltages can be changed to 1.8V/2.5V/3.3V; only the resistors marked RA need to be changed.

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p19_img1.jpg>){width=92%}

*(LED colour in the figure: emerald green; the label is shortened to "green" for space.)*

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p19_img2.png>){width=92%}

[]{#p20}

## 1.24 Structure Drawing {#ch1-s24}

**The board dimensions are: 202.844x106.655x39.5 (unit: mm)**

![](<RK-ZYNQ7100-F V1.0 Development Board User Manual.assets/p20_img1.png>){width=92%}
