---
title: "RK-XCZU15EG-F V1.0 Development Board User Manual"
lang: en
---

```{=typst}
#set figure(numbering: none, gap: 0.6em)
#show figure: set block(above: 1.1em, below: 1.2em)
#show figure.caption: set text(size: 9.5pt)
// code: shrink only listings with long lines, keep short ones in one piece
#show raw.where(block: true): it => {
  let n = calc.max(..it.text.replace("\t", "    ").split("\n").map(l => l.clusters().len()))
  set text(size: calc.max(6.4pt, calc.min(8.4pt, 399pt / (calc.max(n, 1) * 0.6021))))
  set block(breakable: it.lines.len() > 14)
  set par(leading: 0.54em)
  it
}
// picture without a caption: centred; lead-in ending in a colon: kept with what follows
#let tail(c) = if type(c) != content { "" } else if c.has("text") { c.text } else if c.has("children") {
  let k = c.children.filter(x => x != [ ])
  if k.len() > 0 { tail(k.last()) } else { "" }
} else if c.has("body") { tail(c.body) } else { "" }
#let plain(c) = if type(c) != content { "" } else if c.has("text") { c.text } else if c.has("children") {
  c.children.map(plain).join("") } else if c.has("body") { plain(c.body) } else if c == [ ] { " " } else { "" }
// "(12) Linux": a step label standing alone, stays with its text
#let label-like(c) = { let t = plain(c); t != none and t.len() < 60 and t.match(regex("^\\(\\d+\\)[^.:;!?]*$")) != none }
// numbered steps stay with the picture or command that follows them
#let pic(p) = p.body.func() == box and p.body.body.func() == image
#show enum: it => {
  show par: p => if pic(p) { p } else { block(sticky: true, p) }
  if it.children.len() <= 2 and not repr(it.children.last().body).contains("image(") { block(sticky: true, it) } else { it }
}
#show par: it => {
  if it.body.func() == box and it.body.body.func() == image { align(center, it.body.body) }
  else if tail(it.body).trim().ends-with(":") or label-like(it.body) { block(sticky: true, it) } else { it }
}
```

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.04.20 | Initial release |

[]{#p3}

*Original pages 3–4 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

# Chapter 1. Development Board Overview {#ch-1}

The RK-XCZU15EG-F V1.0 development board uses a Xilinx Zynq UltraScale+ MPSoC device, part number
XCZU15EG-2FFVB1156I. Zynq UltraScale+ MPSoC is Xilinx's second-generation Zynq platform, integrating a powerful
processing system (PS) and user-programmable logic (PL) in a single device. The processing system features a
flagship ARM® Cortex®-A53 64-bit quad-core or dual-core processor and a Cortex-R5 dual-core real-time processor.

The RK-XCZU15EG-F V1.0 development board uses a core board + carrier board design; the core board and the carrier
board are connected by five 120-pin Panasonic high-speed board-to-board connectors.

RK-XCZU15EG-F V1.0 development board block diagram:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p5_img1.png>){width=87%}

[]{#p6}

## 1.1 Core Board {#s-1-1}

The core board measures 85.09mm x 85.09mm (3350mil x 3350mil). Apart from BANK44 and the banks already used by the
core board peripherals, all other banks are brought out. The traces between the chip and the connectors on the core
board are length-matched and routed as differential pairs, and the carrier board schematic library, footprint
library, reference design and other materials are provided, which makes it very convenient for users who need to do
their own (secondary) development.

Core board block diagram:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p6_img1.png>){width=74%}

[]{#p7}

### 1.1.1 MPSOC {#s-1-1-1}

XCZU15EG resource overview:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p7_img1.png>){width=91%}

**Note: the ZU15EG PL has no PCIE or SATA hard cores.**

### 1.1.2 DDR4 {#s-1-1-2}

On the PS side, four DDR4 devices, part number **MT40A512M16LY-062E**, are attached via BANK504 at a data rate of
2400Mbps, forming a 64-bit data bus with a capacity of 4GB.

On the PL side, two DDR4 devices of the same type are attached via BANK64 and 65 at a data rate of 2400Mbps,
forming a 32-bit data bus with a capacity of 2GB.

### 1.1.3 QSPI {#s-1-1-3}

The core board carries two QSPI FLASH devices, part number **MX25U51245GZ4I00**, 512Mb each, 1Gb in total. They
are used in dual-device parallel mode, extended to 8 bits, at the 1.8V CMOS voltage standard.

Because QSPI FLASH is non-volatile, it can be used as the system boot device to store the system boot images. These
images mainly include the FPGA bit file, the ARM application code and other user data files.

[]{#p8}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p8_img1.png>){width=80%}

### 1.1.4 EMMC {#s-1-1-4}

The core board carries one EMMC device connected to PS BANK500, part number **KLM8G1GETF-B041**, 8GB in total.
It supports the HS-MMC interface of the JEDEC e-MMC V5.0 standard, with 1.8V or 3.3V I/O levels. The data width
between the eMMC FLASH and the XCZU15EG is 8 bits.

Because eMMC FLASH has a large capacity and is non-volatile, in a ZYNQ system it can serve as the system's
mass-storage device, for example to store ARM applications, system files and other user data files.

### 1.1.5 I2C {#s-1-1-5}

The PS side brings out an I2C interface through MIO24 and 25 of BANK500 (1.8V). The core board carries a level
translator chip that converts it to 3.3V levels; the interface is connected to the PMIC chip and brought out.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p8_img2.png>){width=92%}

[]{#p9}

### 1.1.6 Clocks {#s-1-1-6}

The core board provides reference clocks for the PS system and for the PL logic, as well as the RTC real-time
clock, so that the PS system and the PL logic can work independently.

1.  A 32.768KHZ passive crystal serves as the clock input of the XCZU15EG RTC;

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p9_img1.png>){width=92%}

2.  A 33.333MHZ active oscillator serves as the clock input of the XCZU15EG PS system;

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p9_img2.png>){width=92%}

3.  The board provides a differential 200MHz PL system clock source, used as the reference clock of the DDR4
    controller. The oscillator output is connected to a global clock pin (MRCC) of PL BANK64; this global clock can
    drive the DDR4 controller and user logic inside the FPGA.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p9_img3.png>){width=92%}

### 1.1.7 Connectors {#s-1-1-7}

The core board provides five high-speed expansion ports, connected to the carrier board through five 120-pin
board-to-board connectors. The connectors are Panasonic **AXK5A2137YG**; the mating connector on the carrier board
is **AXK6A2337YG**. Apart from BANK44 and the banks already used by the core board peripherals, all other banks are
brought out. For the connector pin definitions, refer to the schematic; for length matching, see
**XCZU15EG\_CORE V1.0 Core Board Length Matching Notes.xls**.

[]{#p10}

### 1.1.8 Power Supply {#s-1-1-8}

The core board is powered from +12V, supplied through the carrier board. On the core board, a **TPS543C20ARVFR**
power regulator delivers 40A and provides the 0.85V core supply for the XCZU15EG PL VCCINT, and two LDOs
(**TPS74801DRCR**) provide low-ripple supplies for PS-GTR. In addition, a PMIC, **TPS6508640**, generates the other
supplies required by the XCZU15EG. The block diagram of the TPS6508640 design is shown below:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p10_img1.png>){width=60%}

[]{#p11}

### 1.1.9 Other {#s-1-1-9}

1.  LED: the core board has three PL-side LEDs (red, green and yellow) and one FPGA DONE indicator (white);

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p11_img1.png>){width=66%}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p11_img2.png>){width=62%}

2.  DIP switch: the core board has a DIP switch used to select the boot mode (only the boot modes in the red boxes
    below can be selected). **The ON side of the DIP switch is 0**;

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p11_img3.jpg>){width=92%}

3.  []{#p12}JTAG: the core board has a reserved 1 x 6P, 2.54mm JTAG header at 3.3V levels;

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p12_img1.png>){width=56%}

4.  HD BANK voltage selection: the voltage of BANK47, 48, 49 and 50 can be set to 1.8V or 3.3V (default) by changing
    where the ferrite beads are soldered on the core board. **When used with the RK-XCZU15EG-F V1.0 carrier board, only
    the voltage of BANK47 and 48 may be changed; the other banks all stay at 3.3V to match the carrier board.**

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p12_img2.jpg>){width=56%}

5.  Reset button: the core board has a reset button (K1) that resets the XCZU15EG chip.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p12_img3.png>){width=92%}

[]{#p13}

### 1.1.10 Mechanical Drawing {#s-1-1-10}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p13_img1.png>){width=73%}

85.09mm x 85.09mm (3350mil x 3350mil);\
all 4 screw holes are 3.175mm (125mil) in diameter.

[]{#p14}

## 1.2 Carrier Board {#s-1-2}

The carrier board measures 178.562mm x 151.892mm (7030mil x 5980mil) and extends the core board with a rich set of
peripheral interfaces, including USB3.0 x 4, SFP+ x 4, SATA x 4, M.2, DP, PS KEYx2&LEDx4, PS ETH, SDCARD, PS UART,
PS CANx2, EEPROM, PL ETH, MIPI, FMC HPC, PL RS485 x2, PL KEYx2&LEDx2, PL UART, 40PIN IO and PLL AD9523-1, meeting the
needs of most users.

RK-XCZU15EG-F V1.0 development board block diagram:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p14_img1.png>){width=87%}

[]{#p15}

### 1.2.1 SFP+ {#s-1-2-1}

The carrier board has 4 optical ports; users can buy SFP optical modules (1.25G, 2.5G and 10G modules are available
on the market) and plug them into these 4 ports for optical data communication. The 4 optical ports are connected to
the 4 RX/TX lanes of the GTH transceivers in XCZU15EG BANK129, with data rates of up to 12.5Gb/s per TX and RX lane.
The GTH transceiver clock is provided by a 156.25MHZ differential oscillator on the carrier board (if you need a
clock of another frequency, such as 100MHZ or 125MHZ, configure the [AD9523-1](#s-1-2-21) and use 129\_CLK1).

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p15_img1.png>){width=81%}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p15_img2.png>){width=92%}

[]{#p16}

### 1.2.2 SATA {#s-1-2-2}

The carrier board has 4 SATA ports, connected to the 4 RX/TX lanes of the GTH transceivers in XCZU15EG BANK128.
**Because the XCZU15EG has no SATA hard core, no materials for the SATA interface are provided for now.**

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p16_img1.png>){width=60%}

[]{#p17}

### 1.2.3 DP {#s-1-2-3}

The carrier board has one DisplayPort output interface for video display. The interface supports the VESA
DisplayPort V1.2a output standard, up to 4K x 2K\@30Fps output, and the Y-only, YCbCr444, YCbCr422, YCbCr420 and
RGB video formats, with 6, 8, 10 or 12 bits per color.

The DisplayPort data lanes are driven directly by the XCZU15EG BANK505 PS MGT; the MGT LANE2 and LANE3 TX signals
are connected to the DP connector as differential pairs. The DisplayPort auxiliary channel is connected to PS MIO
pins, and the clock is provided by a 27MHZ differential oscillator on the carrier board.

**Users without a DP monitor input should be careful when buying a DP-to-HDMI cable: the vast majority of adapter
cables on the market do not work with the XILINX DP interface.**

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p17_img1.png>){width=92%}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p17_img2.png>){width=92%}

### 1.2.4 LED {#s-1-2-4}

2 PS-side LEDs (red/green, MIO31 and 41): can be used for system running and status indication;\
2 PS-side LEDs (green, MIO26 and 35), 2 PL-side LEDs (green, B49\_L2);\
PS\_ERROR\_OUT (red): hardware error / PMU fault indicator;\
PS\_ERROR\_STATUS (red): security lockdown status indicator;\
FPGA\_DONE (white): PL configuration done indicator;\
POW\_LED (green): carrier board 3.3V power status indicator.

[]{#p18}

### 1.2.5 KEY {#s-1-2-5}

1 system reset button;\
2 PS-side buttons (MIO34 and 40), 2 PL-side buttons (B49\_L1).

### 1.2.6 USB3.0 {#s-1-2-6}

The carrier board has 4 USB3.0 ports, supporting HOST mode, with data rates of up to 5.0Gb/s. USB3.0 is connected
via the PIPE3 interface, and USB2.0 via the ULPI interface to an external USB3320 chip; **the clock is the 100M
differential clock from output OUT1 of the AD9523-1 on the carrier board**. This provides high-speed USB3.0 and
USB2.0 data communication.

The ports are flat USB connectors (USB Type A), so that users can connect several USB Slave peripherals at the same
time (such as a USB mouse, keyboard or flash drive).

### 1.2.7 Gigabit Ethernet {#s-1-2-7}

The carrier board has 2 Gigabit Ethernet ports: one connected to the PS side and the other to the PL side. The
REALTEK RTL8211F-CG Ethernet PHY chip provides network communication. The RTL8211F-CG supports 10/100/1000 Mbps
transfer rates and communicates with the MAC layer (GEM3) of the XCZU15EG system over the RGMII interface.

**Note: R56 in the figure below is soldered when the AXI 1G/2.5G Ethernet Subsystem IP core is used.**

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p18_img1.png>){width=58%}

[]{#p19}

### 1.2.8 SDCARD {#s-1-2-8}

The carrier board has a Micro SD card slot giving the user access to SD card storage, used to store the XCZU15EG
BOOT program, the Linux kernel, the file system and other user data files.

The SDIO signals are connected to XCZU15EG PS BANK501 through a TXS02612 level translator.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p19_img1.jpg>){width=92%}

### 1.2.9 DIP Switch {#s-1-2-9}

The DIP switch on the carrier board has the same function as the one on the core board: it is used to select the
boot mode (only the boot modes in the red boxes below can be selected). **The ON side of the DIP switch is 0.**

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p19_img2.jpg>){width=92%}

[]{#p20}

### 1.2.10 CAN {#s-1-2-10}

The carrier board has 2 CAN interfaces, connected to BANK501. The CAN transceiver chip is the **SN65HVD230DR**,
which provides CAN communication.

### 1.2.11 RS485 {#s-1-2-11}

The carrier board has 2 RS485 interfaces, connected to BANK49. The RS485 transceiver chip is the
**SP3485EN-L/TR**, which provides RS485 communication.

### 1.2.12 RTC Real-Time Clock {#s-1-2-12}

BAT1 on the carrier board is a 1.5V button cell (type LR44, 1.5V). When the system is powered off, the button
cell keeps powering the RTC, so continuous time information is available.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p20_img1.jpg>){width=70%}

### 1.2.13 EEPROM {#s-1-2-13}

The carrier board carries one EEPROM, part number **AT24C256C-SSHL-T**, with a capacity of 256Kbit at address
0x50, connected to the PS side over the I2C1 bus.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p20_img2.jpg>){width=70%}

[]{#p21}

### 1.2.14 JTAG {#s-1-2-14}

The carrier board has a standard 2 x 5P JTAG header, used to download XCZU15EG programs or to program them into
FLASH.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p21_img1.png>){width=62%}

### 1.2.15 UART {#s-1-2-15}

The carrier board has 2 UART-to-USB interfaces, one connected to the PS side and one to the PL side. The converter
chip is a **CH340K**, and the USB connector is TYPE-C; it can be connected to a PC USB port with a USB cable for
serial data communication.

[]{#p22}

### 1.2.16 MIPI {#s-1-2-16}

The carrier board has one MIPI camera interface, which can be used to connect a MIPI OV5640 camera module. The MIPI
interface is a 15-pin FPC connector carrying 2 data LANEs and 1 clock pair, connected to differential IO pins of
BANK67; the other control signals are connected to the IO of BANK50.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p22_img1.png>){width=92%}

### 1.2.17 FMC HPC {#s-1-2-17}

The carrier board has one standard FMC HPC expansion port, to which various FMC modules can be connected. The FMC
port carries 36 differential IO pairs **(all length-matched)** and 8 GTH transceiver pairs **(intra-pair
length-matched)**.

The 36 differential pairs of the FMC port are connected to the IO of XCZU15EG BANK66 and 67; the I/O standard is
1.8V **(cannot be changed)**, and the differential signals support LVDS data communication. The 8 GTH transceiver
pairs are connected to BANK228 and BANK229.

[]{#p23}

### 1.2.18 M.2 {#s-1-2-18}

The carrier board has one M.2 interface (PCIE 2.0 x1) for an M.2 SSD, with communication speeds of up to 6Gbps
(sic: PCIe 2.0 x1 runs at 5 GT/s). The M.2 interface uses an M-key slot and supports only PCI-E, not SATA, so users
must choose a PCIE-type SSD **(the author uses a 970EVO; SN750 and SN850 do not work, for details see
[this link](https://support.xilinx.com/s/question/0D52E00006hpRQxSAM/nvme-timeout-completion-polled-vivado-20211-petalinux-202101?language=en_US))**.

The PCIE signals are connected directly to the BANK505 PS GTR transceivers, on PS GTR LANE1. The PS GTR and PCIE
clocks are both provided by the AD9523-1, both at 100Mhz.

*Translator's note: the source text says LANE1, but the schematic below (505\_RX0/505\_TX0) and the pin definition
spreadsheet assign the M.2 PCIE signals to PS GTR LANE0; LANE1 is used by USB3.0. Use LANE0 for PCIE when configuring
the PS in Vivado.*

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p23_img1.png>){width=92%}

### 1.2.19 40PIN IO {#s-1-2-19}

The carrier board has one reserved 40-pin expansion header with 2.54mm pitch **(ALINX-compatible)**, used to connect
ALINX modules or the user's own peripheral circuits. The header carries 40 signals: one 5V supply, two 3.3V supplies,
3 GND and 34 IO **(17 differential pairs, all length-matched)**.

The header IO is connected to BANK47 and 48 of the XCZU15EG PL; the I/O standard is 3.3V by default **(1.8V can be
selected by changing the ferrite beads on the core board)**.

[]{#p24}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p24_img1.png>){width=92%}

### 1.2.20 Fan {#s-1-2-20}

The custom heatsink of the core board has a fan with a 2P 2.54mm connector, controlled by an IO of BANK50; a high
level turns it on **(this fan does not support PWM speed control; using PWM may damage the fan)**.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p24_img2.png>){width=64%}

[]{#p25}

### 1.2.21 AD9523-1 {#s-1-2-21}

The carrier board has an **AD9523-1BCPZ** low-jitter clock generator that can output 14 single-ended or
differential clocks, with an output frequency range of \<1 MHz to 1 GHz. The J7 jumper cap is used when configuring
the internal EEPROM of the AD9523-1.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p25_img1.png>){width=62%}

Factory default clock configuration:

| Channel | Target         | Purpose                                                           | Frequency (MHZ) |
|:-------------|:--------------------|:--------------------------------------------|:----------------|
| 0       | 505\_CLK0      | PS GTR PCIE clock                                                 | 100             |
| 1       | 505\_CLK1      | PS GTR USB3.0 clock                                               | 100             |
| 3       | 128\_CLK0      | SATA clock                                                        | Reserved        |
| 4       | 129\_CLK1      | SFP+ clock                                                        | Reserved        |
| 5       | USB\_CLK       | USB2.0 (USB3320) clock                                            | 24              |
| 6       | 229\_CLK1      | FMC DP clock                                                      | Reserved        |
| 7       | 228\_CLK1      | FMC DP clock                                                      | Reserved        |
| 9       | B67\_L13\_CLK  | For IP cores that require a differential clock input              | Reserved        |
| 10      | PCIE\_REFCLK   | M.2 clock                                                         | 100             |
| 11      | PHY2\_CLK      | PL ETH PHY (RTL8211F-CG) clock                                    | 25              |
| 12      | PHY1\_CLK      | PS ETH PHY (RTL8211F-CG) clock                                    | 25              |
| 13      | USBHUB\_CLK    | USB 3.0 HUB (GL3523-OTY30) clock                                  | 25              |

Frequencies that can be configured on the reserved channels:

Channels 4–9 can output 1G, 750M or 600M divided by an integer (1 to 1024);\
the other channels can output 600M divided by an integer (1 to 1024).

For how to configure it, see the tutorial.

[]{#p26}

### 1.2.22 Power Supply {#s-1-2-22}

The development board's input supply is 12V **(input range 10–14V)**, with a push button switch (SW1) to switch the
power on and off. The carrier board has 2 power input ports in parallel **(do not connect both at the same time)**.
The input has overcurrent, reverse-polarity and TVS overvoltage protection.

DC1 (DC-005-5A-2.5) is for the supplied power adapter;

J25 (KF2EDGR-Y-3.81-2P-1G) can be used with an adjustable power supply **(it must deliver >2A; connect the positive
and negative terminals correctly, following the silkscreen on the carrier board)**, for evaluating the power
consumption of the development board. If you later set out to write a SATA soft core, this connector can also be used
to tap the DC-005-5A-2.5 supply and feed a voltage converter module that powers the SATA drives.

On the carrier board, TPS54821 regulators output 5V, 3.3V and 1.8V for the carrier board's system supplies.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p26_img1.jpg>){width=92%}

[]{#p27}

### 1.2.23 Mechanical Drawing {#s-1-2-23}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p27_img1.png>){width=86%}

178.562mm x 151.892mm (7030mil x 5980mil);\
all 8 screw holes are 3.175mm (125mil) in diameter.

[]{#p28}

# Chapter 2. Quick Start {#ch-2}

## 2.1 Preparation {#s-2-1}

### 2.1.1 Serial Port Tools {#s-2-1-1}

MobaXterm download link:\
[MobaXterm Xserver with SSH, telnet, RDP, VNC and X11 - Download (mobatek.net)](https://mobaxterm.mobatek.net/download.html)\
Serial port (CH340) driver download link:\
[CH341SER.EXE - Nanjing Qinheng Microelectronics Co., Ltd. (wch.cn)](https://www.wch.cn/download/CH341SER_EXE.html)

Installing the software above is simple: just click Install and Next.

Table: Required items {#tbl-required}

| No. | Item                                              | Qty |
|:---:|:-------------------------------------------------:|:---:|
| 1   | Board under test                                  | 1   |
| 2   | **SD card (2.0, 8G–32G)**                         | 1   |
| 3   | Type-C cable                                      | 1   |
| 4   | DP monitor + DP cable                             | 1   |
| 5   | PC                                                | 1   |
| 6   | Mouse or keyboard (at least one)                  | 1   |
| 7   | **12V 5A power supply (5.5mm × 2.5mm connector)** | 1   |

Table: Optional items {#tbl-optional}

| No. | Item                | Qty |
|:---:|:-------------------:|:---:|
| 1   | RJ45 network cable  | 2   |
| 2   | Dupont wires        | 4   |
| 3   | Type-C cable        | 1   |
| 4   | NVMe SSD            | 1   |
| 5   | USB 3.0 devices     | 4   |
| 6   | FMC loopback card   | 1   |
| 7   | 10G optical modules | 4   |
| 8   | Xilinx JTAG         | 1   |
| 9   | AN5641 camera       | 1   |

```{=typst}
#pagebreak(weak: true)
```

#### Notes on purchasing accessories {.unnumbered .unlisted}

1.  **NVMe SSD: Western Digital drives do not work at all. Brands known to work: Samsung, Great Wall (really
    solid), Intel.**

2.  **DP-to-HDMI cable: the cable below is known to work (but not in the VDMA MIPI camera display experiment).**

    []{#p29}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p29_img1.jpg>){width=70%}

### 2.1.2 Connecting the Board and Accessories {#s-2-1-2}

1.  Set the DIP switch for SD card boot **(DIP switch 4321 → 0101, i.e. down-up-down-up; the ON side is 0)**.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p29_img2.jpg>){width=71%}

2.  []{#p30}Short the RS485 terminals as shown below, using Dupont wires or the supplied male connector; likewise for CAN.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p30_img1.jpg>){width=70%}

3.  Connect the other accessories as shown in the figure below **(note that the MIPI connector is top-contact)**.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p30_img2.jpg>){width=70%}

[]{#p31}

## 2.2 Flashing the Factory Image to the SD Card {#s-2-2}

1.  Connect the SD card to the PC with a card reader and format it as **FAT32**;

2.  Download and open the imageUSB.exe tool from the software installation package on the cloud drive;

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p31_img1.png>){width=92%}

Flash the SD card image with the following steps:

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p31_img2.jpg>){width=71%}

[]{#p32}

You can also flash the SD card with the `dd` command under Linux. The author's SD card is the `sdb` device;
check which device yours is:

```bash
dd if=image_rk15eg.img of=/dev/sdb
```

## 2.3 Booting the Factory Image {#s-2-3}

1.  On the PC, open the MobaXterm serial tool for the PS UART, and open the serial assistant for the PL UART.

2.  Insert the flashed SD card, press the power switch, and boot the factory image.

3.  When the command line appears and the DP display shows the test program, booting is complete.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p32_img1.png>){width=92%}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p32_img2.jpg>){width=92%}

4.  Press Enter on the keyboard connected to the board under test, or click Start with the mouse, to begin
    testing.

    Pass criteria for each item:

    a.  USB3.0: all ports must be populated with USB devices.

    b.  PS-ETH: link negotiation succeeds; if connected to a DHCP host, the IP address is displayed. Likewise for
        PL-ETH.

    c.  SDCARD: already inserted at boot; the test result shows its capacity. Likewise for EMMC and M.2.

    d.  CAN×2: loopback test; it passes once the two ports are shorted together. Likewise for RS485×2.

    e.  DP: the test result lists the resolutions supported by the monitor.

    f.  PSDDR: read/write test with the memtester tool. Likewise for PLDDR.

    g.  EEPROM: first reads the previous test time, writes the current test time, then reads it back.

    h.  SFP: to be determined.

    i.  SYSMON: monitors the system temperature. If the RTC battery is missing or there is another power supply fault,
        an error is reported. The fan turns on when the average of the PS and PL temperatures is above 45° and turns
        off when it is below 40° (**PWM speed control is not supported**).

    j.  QSPI: a string is written, then read back and compared.

    k.  LED×4 KEY×4: pressing a key toggles the corresponding LED; passes once each of the four keys has been pressed
        once.

    l.  []{#p33}PL-UART: after the serial assistant receives "THIS IS RS485-1" (sic: the serial assistant screenshot below shows "THIS IS PL_UART"),
        send "riguke" from the serial assistant; the test then passes.

        ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p33_img1.png>){width=81%}

    m.  40PIN & FMC-HPC: these are production-fixture tests; ignore them.

        ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p33_img2.jpg>){width=92%}

    n.  **MIPI: not yet included in the factory image.**

        Copy the following firmware to an SD card formatted as FAT32 and test with it; the details are not repeated
        here.

        ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p33_img3.png>){width=92%}

        The printed log is as follows:

        ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p33_img4.png>){width=92%}

        []{#p34}

        ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p34_img1.jpg>){width=70%}

**Note: SFP+ is tested in the FPGA GTH ibert loopback tutorial.**

[]{#p35}

## 2.4 Testing from the Serial Terminal {#s-2-4}

### 2.4.1 LED Test {#s-2-4-1}

The board under test has three PL LEDs on the core board, and four PS LEDs and two PL LEDs on the carrier board.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p35_img1.jpg>){width=71%}

List the LED devices:

```bash
ls /sys/class/leds/
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p35_img2.png>){width=92%}

Taking PL LED1 as an example, turn PL_LED1 on:

```bash
echo 1 > /sys/class/leds/pl_led1/brightness
```

Turn PL_LED1 off:

```bash
echo 0 > /sys/class/leds/pl_led1/brightness
```

Set PL_LED1 to heartbeat mode:

```bash
echo heartbeat > /sys/class/leds/pl_led1/trigger
```

Set PL_LED1 to timer mode:

```bash
echo timer > /sys/class/leds/pl_led1/trigger
```

[]{#p36}

### 2.4.2 Key Test {#s-2-4-2}

The carrier board has four keys, two on the PS side and two on the PL side.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p36_img1.jpg>){width=71%}

Use the `hexdump` command to capture key events:

```bash
hexdump /dev/input/event0
```

When a key is pressed, binary data is printed in the terminal. Press Ctrl+C to stop capturing.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p36_img2.png>){width=92%}

[]{#p37}

### 2.4.3 RTC Test {#s-2-4-3}

View the system clock (sic: the original text prints the command as `data`; the screenshot shows the correct `date`):

```bash
date
```

View the hardware clock:

```bash
hwclock
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p37_img1.png>){width=92%}

Set the system clock to 08:08:08 on October 1, 2024:

```bash
date -s "2024-10-1 08:08:08"
```

Write the system clock to the RTC:

```bash
hwclock -w
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p37_img2.png>){width=92%}

Synchronize the time over NTP (an NTP service must be installed on the host):

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p37_img3.png>){width=92%}

### 2.4.4 Serial Port Test {#s-2-4-4}

The development board has two USB serial ports: PS_UART, connected to PS pins, and PL_UART, connected to PL pins.
Here we only test PL_UART, which is connected to the PL pins.

Open the serial port debugging assistant, select the corresponding port number, and set 115200/N/8/1.

[]{#p38}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p38_img1.png>){width=84%}

Set the PL_UART parameters:

```bash
stty -F /dev/ttyPS3 ispeed 115200 ospeed 115200 cs8
```

Send data from PL_UART:

```bash
echo "RIGUKE" >/dev/ttyPS3
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p38_img2.png>){width=92%}

**Because the serial port is already occupied by the factory test program, receiving is not possible for now;
likewise for RS485.**

[]{#p39}

### 2.4.5 EEPROM Test {#s-2-4-5}

The carrier board carries one EEPROM, part number **AT24C256C-SSHL-T**, with a capacity of 256Kbit and address 0x50.
It communicates with the PS over the I2C1 bus.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p39_img1.jpg>){width=71%}

Read the EEPROM:

```bash
cat /sys/bus/i2c/devices/1-0050/eeprom
```

The stored date is the factory test date.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p39_img2.png>){width=92%}

Write the EEPROM:

```bash
echo "AABBCCDDEEFF" >/sys/bus/i2c/devices/1-0050/eeprom
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p39_img3.png>){width=92%}

[]{#p40}

### 2.4.6 DP Test {#s-2-4-6}

Enter the following command to get the monitor information through the DP interface:

```bash
xrandr
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p40_img1.png>){width=92%}

### 2.4.7 USB Test {#s-2-4-7}

The development board has four USB3.0 HOST ports. The simplest way to test a USB HOST port is to plug in a USB
device, such as a USB keyboard, USB mouse or USB storage device.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p40_img2.jpg>){width=78%}

View detailed USB device information:

```bash
lsusb
cat /sys/kernel/debug/usb/devices
```

[]{#p41}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p41_img1.png>){width=60%}

### 2.4.8 PS DDR Test {#s-2-4-8}

View memory information:

```bash
cat /proc/meminfo
```

[]{#p42}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p42_img1.png>){width=89%}

Test 100M of PS DDR memory space once:

```bash
memtester 100M 1
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p42_img2.png>){width=92%}

### 2.4.9 PL DDR Test {#s-2-4-9}

View the PL DDR physical address:

```bash
ls -l /proc/device-tree/amba_pl\@0/
```

[]{#p43}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p43_img1.png>){width=92%}

Test 1M of PL DDR memory space once:

```bash
memtester -p 0x400000000 1M 1
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p43_img2.png>){width=92%}

### 2.4.10 EMMC, SD CARD and NVMe Tests {#s-2-4-10}

The factory image is not flashed to the EMMC, so it must be partitioned, formatted and mounted before testing.

Partition it:

```bash
fdisk /dev/mmcblk0
```

Enter `d` to delete the existing partition. Enter the command `n`, then the command `p`, to create a partition,
and press Enter twice to confirm. Enter the command `w` to save and write the newly created EMMC partition
information. (Translator's note: in the screenshot, partition number `1` is also entered before the two Enter
presses.)

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p43_img3.png>){width=92%}

Format the partition, and enter `y`. (Translator's note: if the partition is already mounted, unmount it first, as in the
screenshot: `umount /media/sd-mmcblk0p1/`.)

[]{#p44}

```bash
mke2fs /dev/mmcblk0p1
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img1.png>){width=92%}

Create a new folder under the /media/ directory and mount mmcblk0p1 on it:

```bash
mount /dev/mmcblk0p1 /media/sd-mmcblk0p1/
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img2.png>){width=92%}

View the mount points:

```bash
df -hT
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img3.png>){width=92%}

EMMC write speed test:

```bash
time dd if=/dev/zero of=/media/sd-mmcblk0p1/test bs=1M count=1024
```

This writes bs×count=1GB of data in 12 seconds, so the speed is about 1024/12=85 MB/sec.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img4.png>){width=92%}

EMMC read speed test:

```bash
hdparm -t /dev/mmcblk0
```

The speed is 142.45 MB/sec.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img5.png>){width=92%}

SD CARD write speed test:

```bash
time dd if=/dev/zero of=/media/sd-mmcblk1p2/test bs=1M count=200
```

The speed is about 200/15=13MB/s.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p44_img6.png>){width=92%}

[]{#p45}

SD CARD read speed test:

```bash
hdparm -t /dev/mmcblk1
```

The speed is 22.76 MB/sec.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p45_img1.png>){width=92%}

NVMe write speed test:

```bash
time dd if=/dev/zero of=/run/media/nvme0n1p1/test bs=1M count=1024
```

The speed is 170 MB/sec.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p45_img2.png>){width=92%}

NVMe read speed test:

```bash
hdparm -t /dev/nvme0n1p1
```

The speed is 199 MB/sec.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p45_img3.png>){width=92%}

### 2.4.11 ETH Test {#s-2-4-11}

The development board has one Ethernet port on the PS side and one on the PL side.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p45_img4.jpg>){width=54%}

[]{#p46}

List all network devices in the system; eth0 is PL ETH and eth1 is PS ETH:

```bash
ifconfig -a
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p46_img1.png>){width=86%}

Both ETH ports are enabled by default. When they are connected to a host that provides a DHCP server, you can also
use the following command after boot to have the corresponding port obtain an address through DHCP:

```bash
udhcpc -i eth1
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p46_img2.png>){width=92%}

Next, iperf3 is used to test the Ethernet port speed.

1.  Turn off the Windows firewall.

    []{#p47}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p47_img1.png>){width=92%}

2.  Download the iperf3 tool from the cloud drive and extract it to a disk.

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p47_img2.png>){width=92%}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p47_img3.png>){width=92%}

3.  Test the speed from the PC down to the development board:

    The development board acts as the server and the PC as the client. Run the following command in the development
    board's serial terminal:

    ```bash
    iperf3 -s
    ```

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p47_img4.png>){width=92%}

    Run the following commands in the PC's cmd command prompt (sic: the second command is `iperf3` in the screenshot,
    and the extracted file is iperf3.exe):

    ```text
    cd /d D:\iperf-3.1.3-win64
    iperf -c 192.168.0.100
    ```

    []{#p48}

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p48_img1.png>){width=92%}

    The command above prints 10 bandwidth reports in total, one per second, taking 10 seconds. The average bandwidth is
    the mean of the 10 bandwidth reports and includes the upload bandwidth (sender) and the download bandwidth
    (receiver).

    Note: the bandwidth value here depends on the PC and differs from one PC to another; generally, anything above
    500Mb/s is fine.

    This shows that the PS Ethernet port on the development board is a Gigabit Ethernet interface (1000Mbits > bandwidth
    > 100Mbits). When the test is finished, press "Ctrl+C" in the serial terminal to stop iperf3.

4.  Test the upload speed from the development board to the PC:

    The PC acts as the server and the development board as the client. Run the following command in the PC's cmd command
    prompt:

    ```text
    iperf3 -s
    ```

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p48_img2.png>){width=92%}

    Then run the following command in the development board's serial terminal:

    ```bash
    iperf3 -c 192.168.0.103
    ```

    ![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p48_img3.png>){width=92%}

PL ETH is tested in the same way:

The development board acts as the server and the PC as the client. Run the following command in the development
board's serial terminal:

```bash
iperf3 -s
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p48_img4.png>){width=92%}

Run the following command in the PC's cmd command prompt (sic: `iperf3` in the screenshot):

[]{#p49}

```text
iperf -c 192.168.1.101
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p49_img1.png>){width=92%}

The PC acts as the server and the development board as the client. Run the following command in the PC's cmd command
prompt:

```text
iperf3 -s
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p49_img2.png>){width=92%}

Then run the following command in the development board's serial terminal:

```bash
iperf3 -c 192.168.1.111
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p49_img3.png>){width=92%}

### 2.4.12 CAN Test {#s-2-4-12}

Short CAN1 and CAN2 together to run a loopback test.

[]{#p50}

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p50_img1.jpg>){width=70%}

#### Test with the built-in script {.unnumbered .unlisted}

First go to the root directory:

```bash
cd /
```

Run the script built into the system:

```bash
./shells-for-testing-peripheral-devices/files/can_test.sh
```

The printed information shows that the CAN test succeeded.

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p50_img2.png>){width=92%}

#### Test from the serial terminal command line {.unnumbered .unlisted}

Bring the CAN interfaces down:

```bash
ip link set can0 down
ip link set can1 down
```

Set the bit rate and bring them up:

```bash
ip link set can0 up type can bitrate 1000000
ip link set can1 up type can bitrate 1000000
```

Start receiving:

```bash
candump can0 &
candump can1 &
```

Send data:

```bash
cansend can0 5A1#11.2233.4455
cansend can1 5A1#11.2233.4455
```

[]{#p51}

Stop receiving:

```bash
killall candump
```

![](<RK-XCZU15EG-F V1.0 Development Board User Manual.assets/p51_img1.png>){width=92%}
