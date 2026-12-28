---
title: "RK-ZYNQ7020-F V1.0 Development Board User Manual"
lang: en
---

```{=typst}
#set figure(numbering: none)
```

[]{#p1}

*(Page 1 of the original is the cover page: "RK-ZYNQ7020-F V1.0 Development Board User Manual". The title is used as the document title above.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date | Description |
|:---|:---|:---|
| V0.1 | 2024.09.17 | Initial release |

[]{#p3}

[]{#p4}

*(Pages 3–4 of the original hold the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

# Chapter 1. Board overview {#ch1}

[]{#p5}

The RK-ZYNQ7020-F uses a Xilinx Zynq-7000 XC7Z020-CLG484-2. The device combines a processing system (PS) and programmable logic (PL).

The single-board design includes DDR3, eMMC, QSPI flash, a combined JTAG/UART adapter, a microSD slot, USB 2.0 host/device connectivity, PS and PL Gigabit Ethernet, two RS-485 ports, an FMC LPC connector, two CAN ports, HDMI, MIPI, EEPROM, an RTC, an SPI LCD, a 40-pin I/O header and separate LEDs and pushbuttons for the PS and PL.

![Board block diagram](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p5_img1.jpg>){#img-5-1 width=97%}

[]{#p6}

## 1.1 Zynq {#ch1-s1}

The PS in the XC7Z020-CLG484-2 integrates two ARM Cortex™-A9 processors, an AMBA® interconnect, internal memory, external memory interfaces and peripherals for USB, Ethernet, SD/SDIO, I2C, CAN, UART and GPIO. It can run independently and boots at power-up or reset.

![Zynq-7000 architecture](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p6_img1.png>){#img-6-1 width=97%}

### Processing system {.unnumbered .unlisted}

- Dual-core ARM Cortex-A9 application processor, ARMv7 architecture, up to 1 GHz as specified in the manual
- 32 KB each of L1 instruction and data cache per CPU, with 512 KB of shared L2 cache
- On-chip boot ROM and 256 KB of RAM
- 16- or 32-bit DDR2 and DDR3 external memory interfaces
- Two Gigabit Ethernet controllers with scatter-gather DMA and GMII, RGMII and SGMII interfaces
- Two USB 2.0 OTG interfaces supporting up to 12 nodes each
- Two CAN 2.0B interfaces and two SD/SDIO/MMC controllers
- Two interfaces each for SPI, UART and I2C
- Four 32-bit GPIO banks with 54 PS pins (32 + 22) and 64 connections to the PL
- High-bandwidth interconnects within the PS and between the PS and PL

### Programmable logic {.unnumbered .unlisted}

- 85K logic cells, 53,200 lookup tables and 106,400 flip-flops
- 220 multiply-accumulate units (18 × 25 bits)
- 4.9 Mb of block RAM
- Two analog-to-digital converters for on-chip voltage and temperature monitoring and up to 17 external differential input channels. The manual lists the rate as “1MBPS”.

[]{#p7}

## 1.2 DDR3 {#ch1-s2}

Two Micron MT41K256M16TW-107:P DDR3 SDRAM devices provide 1 GB of memory on a 32-bit bus. The memory runs at up to 533 MHz (1,066 Mb/s per data line) and connects directly to the PS memory interface in bank 502.

*Revision note.* The manual lists the part above. The V1.0 schematic labels the devices MT41J256M16.

![DDR3 connections](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p7_img1.png>){#img-7-1 width=97%}

## 1.3 QSPI {#ch1-s3}

The W25Q256FVEI is a 256 Mbit Quad SPI flash device with 3.3 V CMOS signaling. Its nonvolatile storage can hold a boot image containing the FPGA bitstream, ARM application code and other user data.

![QSPI flash](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p7_img2.png>){#img-7-2 width=97%}

[]{#p8}

## 1.4 eMMC {#ch1-s4}

The 8 GB KLM8G1GETF-B041 eMMC flash device supports the JEDEC e-MMC v5.0 HS-MMC interface at 1.8 V or 3.3 V. It connects to the Zynq over a 4-bit data bus and provides nonvolatile mass storage for ARM applications, system files and user data.

![eMMC connections](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p8_img1.png>){#img-8-1 width=97%}

## 1.5 Debug interface {#ch1-s5}

The FT2232HQ dual-channel adapter provides one UART and one JTAG interface. The computer detects multiple devices over a single USB cable, including the serial port and JTAG adapter. The adapter supports in-system debugging of Xilinx FPGA and ARM designs, including breakpoints in ARM code. The manual gives a maximum speed of “30M” without specifying the unit.

[]{#p9}

![JTAG and UART circuitry](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p9_img1.png>){#img-9-1 width=97%}

## 1.6 SD card {#ch1-s6}

The microSD slot provides access to card storage for boot software, the Linux kernel, the file system and user data.

![microSD interface](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p9_img2.png>){#img-9-2 width=97%}

[]{#p10}

## 1.7 USB 2.0 host/device interface {#ch1-s7}

A 1.8 V USB3320C-EZK high-speed ULPI transceiver connects to the Zynq USB bus for high-speed USB 2.0 host communication. Its data and control lines connect to PS bank 501. A 24 MHz crystal supplies the reference clock.

The board has Type-A and Type-C connectors for USB peripherals such as a mouse and keyboard. The Type-C connector also supports connection to a host. The board supplies +5 V to the host port.

![USB interface](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p10_img1.png>){#img-10-1 width=97%}

## 1.8 Gigabit Ethernet {#ch1-s8}

One Ethernet port connects to the PS and the other to the PL. The Realtek RTL8211F-CG PHYs support 10, 100 and 1,000 Mb/s and communicate with the Zynq MACs over RGMII.

[]{#p11}

![PS and PL Ethernet circuits](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p11_img1.png>){#img-11-1 width=97%}

## 1.9 RS-485 {#ch1-s9}

The two RS-485 ports use SP3485EN-L/TR transceivers and connect to bank 33.

## 1.10 CAN {#ch1-s10}

The two CAN ports use SN65HVD230DR transceivers and connect to bank 33.

## 1.11 FMC LPC {#ch1-s11}

The standard low-pin-count FMC connector accepts a range of mezzanine cards. Its 36 length-matched differential pairs connect to banks 34 and 35 and support LVDS. The default I/O voltage is 2.5 V and can be changed. The manual specifies full compatibility with the ZedBoard FMC interface.

## 1.12 HDMI output {#ch1-s12}

The HDMI data and clock pairs connect directly to differential Zynq I/O pins. The Zynq handles conversion to parallel data and video encoding and decoding for DVI digital video output. The manual mentions input and output up to 1080p at 60 Hz. The board connector is labeled **HDMI OUT**.

[]{#p12}

![HDMI output circuit](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p12_img1.png>){#img-12-1 width=97%}

## 1.13 MIPI {#ch1-s13}

The two-lane MIPI camera interface accepts an ALINX MIPI OV5641 camera module.

![MIPI CSI interface](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p12_img2.png>){#img-12-2 width=97%}

## 1.14 EEPROM {#ch1-s14}

The AT24C256C-SSHL-T EEPROM has a capacity of 256 Kbit and uses I2C address `0x50`. It connects to the Zynq via PS I2C0, as detailed in the [EEPROM test](#ch2-s3-6).

[]{#p13}

![EEPROM circuit](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p13_img1.png>){#img-13-1 width=97%}

## 1.15 Real-time clock {#ch1-s15}

The PCF8563T_5,518 real-time clock (RTC) uses an external 32.768 kHz crystal as its time reference. Install a 3 V CR1220 coin cell to keep the RTC running when board power is off.

![RTC and backup supply](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p13_img2.png>){#img-13-2 width=97%}

## 1.16 Reset button {#ch1-s16}

Press the reset button to reset the device.

![Reset circuit](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p13_img3.png>){#img-13-3 width=97%}

[]{#p14}

## 1.17 LCD {#ch1-s17}

The 1.47-inch SPI LCD has a resolution of 320 × 172 pixels. It connects to the PL and can also be used by the PS.

![LCD interface](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p14_img1.png>){#img-14-1 width=97%}

## 1.18 Clocks {#ch1-s18}

Independent reference clocks allow the PS and PL to operate separately. A 33.333 MHz oscillator drives the PS clock input.

![PS reference clock](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p14_img2.png>){#img-14-2 width=97%}

A 50 MHz oscillator drives the PL clock input.

[]{#p15}

![PL reference clock](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p15_img1.png>){#img-15-1 width=97%}

## 1.19 40-pin I/O header {#ch1-s19}

The 2.54 mm pitch header accepts ALINX modules and custom peripheral circuits. It provides one 5 V pin, two 3.3 V pins, three ground pins and 34 I/O lines routed as 17 length-matched differential pairs. The I/O lines connect to PL bank 13. The default I/O voltage is 3.3 V and can be changed.

![Expansion header](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p15_img2.png>){#img-15-2 width=97%}

## 1.20 Boot mode switch {#ch1-s20}

The two-bit DIP switch selects the boot mode. Only the modes outlined in red in the table are available. **ON corresponds to logic 0.**

[]{#p16}

![Boot mode strap settings](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p16_img1.png>){#img-16-1 width=97%}

## 1.21 Pushbuttons {#ch1-s21}

The PS and PL each have two user buttons.

## 1.22 LEDs {#ch1-s22}

The board has two PS LEDs, two PL LEDs and a power indicator.

## 1.23 Power supply {#ch1-s23}

The nominal input is 12 V (10–14 V range). A pushbutton switches power on and off. The input circuit provides overcurrent protection, reverse-polarity protection and transient voltage suppression (TVS).

The resistors marked RA select the FMC and 40-pin header I/O voltages. Available settings are 1.8 V, 2.5 V and 3.3 V.

[]{#p17}

![Power rails and voltage selection](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p17_img1.png>){#img-17-1 width=97%}

[]{#p18}

## 1.24 Mechanical drawing {#ch1-s24}

**Board dimensions** — 129.54 × 102.36 × 35.3 mm.

![Board outline and mounting dimensions](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p18_img1.png>){#img-18-1 width=97%}

[]{#p19}

# Chapter 2. Quick start {#ch2}

## 2.1 Before you begin {#ch2-s1}

**The board ships with Linux system files already programmed into QSPI flash and eMMC.**

### 2.1.1 Serial terminal and equipment {#ch2-s1-1}

[Download MobaXterm for Windows](https://mobaxterm.mobatek.net/download.html) and follow the installer prompts. Vivado installation also installs the FT2232HQ driver.

Table: Required equipment

| No. | Item | Quantity |
|---:|:---|---:|
| 1 | Development board under test | 1 |
| 2 | USB Type-C cable | 1 |
| 3 | HDMI monitor and HDMI cable | 1 set |
| 4 | Computer | 1 |
| 5 | Mouse or keyboard | At least 1 |
| 6 | 12 V, 3 A supply with a 5.5 × 2.1 mm or 5.5 × 2.5 mm plug | 1 |

Table: Optional equipment

| No. | Item | Quantity |
|---:|:---|---:|
| 1 | RJ45 Ethernet cable | 2 |
| 2 | Dupont jumper wire | 4 |
| 3 | AN5641 camera | 1 |
| 4 | SD 2.0 card, 8–32 GB | 1 |

### 2.1.2 Connecting the board {#ch2-s1-2}

1.  **Select QSPI boot.** Set BOOT bits 1:0 to `10` (up, down in the orientation shown). The ON side is 0. See the [boot mode table](#ch1-s20).

    []{#p20}

    ![QSPI boot setting](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p20_img1.jpg>){#img-20-1 width=88%}

2.  **Connect the two CAN ports** with jumper wires or the supplied male plug as shown. Link the two RS-485 ports in the same way.

    ![Loopback wiring](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p20_img2.jpg>){#img-20-2 width=88%}

3.  []{#p21}**Connect the other accessories** as shown. The MIPI ribbon cable connector has contacts on the top.

    ![Board with peripherals attached](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p21_img1.jpg>){#img-21-1 width=97%}

[]{#p22}

## 2.2 Booting the factory image {#ch2-s2}

1.  Open a serial session in MobaXterm on the computer.

2.  Press the board power button to boot the factory image.

3.  Wait for the command prompt in the serial terminal and the test application on the HDMI monitor.

    ![Factory test application ready](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p22_img1.jpg>){#img-22-1 width=97%}

4.  **Start the tests.** Press Enter on the keyboard connected to the board or click **Start** with the mouse.

### Interpreting the results {.unnumbered .unlisted}

1.  **PS-ETH and PL-ETH.** Each Ethernet port must negotiate a link. If a DHCP server is available, the application also displays the assigned IP address.

2.  **CAN × 2 and RS-485 × 2.** Each pair runs a loopback test. Use the [loopback wiring](#ch2-s1-2).

3.  **USB 2.0.** The application displays information about the attached USB device.

4.  **eMMC, QSPI and SD card.** The application shows the capacity of each device.

5.  **EEPROM.** The application reads the previous test time, writes the current test time and reads it back.

6.  **HDMI.** The monitor ID appears.

7.  **Four LEDs and four buttons.** Press each button once. Each press toggles the corresponding LED. The test passes when all four buttons have been pressed.

8.  **RTC.** The application reads the clock in UTC, eight hours behind China Standard Time.

9.  **40PIN and FMC-HPC.** Ignore these fixture-only tests. The original text says FMC-HPC. The board and the test screen use FMC LPC.

    []{#p23}

    ![Example test results](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p23_img1.jpg>){#img-23-1 width=97%}

10. **MIPI.** The factory image does not include this test. Copy the firmware shown below from the `vdma_mipi` folder to a FAT32-formatted SD card for the camera test.

    ![MIPI test firmware (BOOT.BIN)](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p23_img2.png>){#img-23-2 width=97%}

    ![Camera test log](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p23_img3.png>){#img-23-3 width=97%}

    []{#p24}

    ![Camera output on the monitor](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p24_img1.jpg>){#img-24-1 width=97%}

[]{#p25}

## 2.3 Testing from the serial terminal {#ch2-s3}

Close the factory test application first to release the ports. Find its process ID and substitute that value for `569` in the example.

```sh
ps | grep qt
kill 569
```

![Finding and stopping the test process](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p25_img1.png>){#img-25-1 width=97%}

### 2.3.1 Ethernet {#ch2-s3-1}

Connect each Ethernet port to a host or router that provides DHCP service. List all network interfaces with `ifconfig -a`. The PS port is `eth0` and the PL port is `eth1`.

![Network interfaces](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p25_img2.png>){#img-25-2 width=97%}

Both interfaces are enabled by default. With a DHCP server connected, you can also request an address after startup. For the PL port, run `udhcpc -i eth1`.

[]{#p26}

![DHCP request on eth1](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p26_img1.png>){#img-26-1 width=97%}

#### Throughput test with iperf3 {.unnumbered .unlisted}

1.  The original procedure turns off Windows Firewall. On an isolated test network, prefer allowing only the required iperf3 traffic. Restore the original settings after testing.

    ![Windows Firewall settings in the example](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p26_img2.png>){#img-26-2 width=97%}

2.  Download the iperf3 archive from the supplied file share and extract it to a local drive.

    ![iperf3 archive](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p26_img3.png>){#img-26-3 width=97%}

    ![Extracted files](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p26_img4.png>){#img-26-4 width=97%}

3.  **Computer to board.** Use the board as the server and the computer as the client. Start the server in the board's serial terminal with `iperf3 -s`.

    ![Server listening on the board](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p26_img5.png>){#img-26-5 width=97%}

    []{#p27}

    In Windows Command Prompt, run the following commands. Substitute your installation directory and the board's IP address. The original text says `iperf`, but its screenshot uses `iperf3`.

    ```text
    cd /d D:\iperf-3.1.3-win64
    iperf3 -c 192.168.1.100
    ```

    ![Computer-to-board throughput](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p27_img1.png>){#img-27-1 width=97%}

    The ten-second test reports bandwidth once per second. The sender and receiver lines summarize the average transmit and receive rates. Results vary with the computer. The manual considers over 500 Mb/s satisfactory and identifies the PS link as Gigabit Ethernet because throughput exceeds 100 Mb/s and is below 1,000 Mb/s.

    Press **Ctrl+C** in the serial terminal to stop the server.

4.  **Board to computer.** Reverse the roles. Run `iperf3 -s` in Windows Command Prompt.

    ![Server listening on the computer](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p27_img2.png>){#img-27-2 width=97%}

    Run `iperf3 -c 192.168.1.111` in the serial terminal, replacing the example address with the computer's IP address.

    ![Board-to-computer throughput](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p27_img3.png>){#img-27-3 width=97%}

Repeat both tests for PL Ethernet.

[]{#p28}

![PL Ethernet throughput, first direction](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p28_img1.png>){#img-28-1 width=97%}

![PL Ethernet throughput, reverse direction](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p28_img2.png>){#img-28-2 width=97%}

### 2.3.2 RS-485 {#ch2-s3-2}

Connect the two RS-485 ports in parallel as shown in [Section 2.1.2](#ch2-s1-2). Run `dmesg | grep tty` to identify the two ports as `ttyS1` and `ttyS2`.

[]{#p29}

![Serial port identification](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p29_img1.png>){#img-29-1 width=97%}

**Use the factory application for the RS-485 test.** It takes control of these ports when running.

### 2.3.3 CAN {#ch2-s3-3}

Run `ifconfig -a` to display the two CAN interfaces, `can0` and `can1`.

![CAN interfaces](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p29_img2.png>){#img-29-2 width=97%}

Connect CAN1 to CAN2 for loopback and run the supplied script with `./can_test.sh`.

![CAN loopback test](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p29_img3.png>){#img-29-3 width=97%}

[]{#p30}

### 2.3.4 Flash storage {#ch2-s3-4}

Check the mounted file systems with `df -hT`.

![Mounted file systems](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p30_img1.png>){#img-30-1 width=97%}

**Check the destination before writing.** The write tests overwrite the named test files and each requires 1 GiB of free space. The rates below are the approximate values reported in the manual.

**eMMC write.** The example writes 1 GiB in 40 seconds, about 25 MB/s.

```sh
time dd if=/dev/zero of=/test bs=1M count=1024
```

![eMMC write test](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p30_img2.png>){#img-30-2 width=97%}

**eMMC read.** Reading 1 GiB takes 44 seconds, about 23 MB/s.

```sh
time dd if=/test of=/dev/zero bs=1M count=1024
```

![eMMC read test](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p30_img3.png>){#img-30-3 width=97%}

**SD card write.** Writing 1 GiB takes 43 seconds, about 23 MB/s.

```sh
time dd if=/dev/zero of=/media/sd-mmcblk1p1/test bs=1M count=1024
```

![SD card write test](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p30_img4.png>){#img-30-4 width=97%}

**SD card read.** Reading 1 GiB takes 44 seconds, about 23 MB/s.

```sh
time dd if=/media/sd-mmcblk1p1/test of=/dev/zero bs=1M count=1024
```

![SD card read test](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p30_img5.png>){#img-30-5 width=97%}

### 2.3.5 QSPI {#ch2-s3-5}

Display the QSPI partitions with `cat /proc/mtd`.

[]{#p31}

![QSPI partition map](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p31_img1.png>){#img-31-1 width=97%}

Skip read and write tests because this flash contains the boot files.

### 2.3.6 EEPROM {#ch2-s3-6}

The board's 256 Kbit AT24C256C-SSHL-T EEPROM uses address `0x50` on PS I2C0.

![EEPROM location](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p31_img2.jpg>){#img-31-2 width=97%}

Read the stored factory test date.

```sh
cat /sys/bus/i2c/devices/0-0050/eeprom
```

![Reading the EEPROM](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p31_img3.png>){#img-31-3 width=97%}

The following example overwrites the stored data at the beginning of the EEPROM.

```sh
echo "AABBCCDDEEFF" >/sys/bus/i2c/devices/0-0050/eeprom
```

![Writing to the EEPROM](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p31_img4.png>){#img-31-4 width=97%}

```{=typst}
#pagebreak(weak: true)
```

[]{#p32}

### 2.3.7 LEDs {#ch2-s3-7}

The board has two PS LEDs and two PL LEDs.

![User LEDs](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p32_img1.jpg>){#img-32-1 width=97%}

List the LED devices with `ls /sys/class/leds/`.

![LED device names](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p32_img2.png>){#img-32-2 width=97%}

Use PL_LED1 for the following examples.

```sh
# Turn on
echo 1 > /sys/class/leds/pl_led1/brightness
# Turn off
echo 0 > /sys/class/leds/pl_led1/brightness
# Select heartbeat mode
echo heartbeat > /sys/class/leds/pl_led1/trigger
# Select timer mode
echo timer > /sys/class/leds/pl_led1/trigger
```

```{=typst}
#pagebreak(weak: true)
```

[]{#p33}

### 2.3.8 Pushbuttons {#ch2-s3-8}

The board has four user buttons, two on the PS and two on the PL.

![User buttons](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p33_img1.jpg>){#img-33-1 width=97%}

Run `hexdump /dev/input/event0` to capture button events. Each press produces a hexadecimal dump of the binary event data in the terminal. Press **Ctrl+C** to stop.

![Captured button events](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p33_img2.png>){#img-33-2 width=97%}

```{=typst}
#pagebreak(weak: true)
```

[]{#p34}

### 2.3.9 RTC {#ch2-s3-9}

Read the system clock with `date` and the hardware clock with `hwclock`. The original text prints `data` for the first command.

![System and hardware clocks](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p34_img1.png>){#img-34-1 width=97%}

Set the system clock to October 1, 2024 at 08:08:08 and write it to the RTC.

```sh
date -s "2024-10-1 08:08:08"
hwclock -w
```

![Updating the RTC](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p34_img2.png>){#img-34-2 width=97%}

To synchronize over NTP, run `ntpdate -u 192.168.1.1`. The host at the specified address must provide NTP service.

![NTP synchronization](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p34_img3.png>){#img-34-3 width=97%}

```{=typst}
#pagebreak(weak: true)
```

[]{#p35}

# Chapter 3. Writing the SD card image {#ch3}

**Formatting or writing an image erases the selected drive. Verify the target device and back up any data you need.**

1.  Connect the SD card to the computer through a card reader and format it as FAT32.

2.  Download and open `imageUSB.exe` from the software installation package on the supplied file share.

3.  Follow the numbered steps below to select the card, choose the write operation, browse to the image and start writing.

    ![Writing the image with imageUSB](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p35_img1.jpg>){#img-35-1 width=80%}

On Linux, you can use `dd` instead. The example uses `/dev/sdb`. Check the device name on your computer and substitute the whole SD card device.

```sh
dd if=image_7020.img of=/dev/sdb
```

```{=typst}
#pagebreak(weak: true)
```

[]{#p36}

# Chapter 4. Programming QSPI flash {#ch4}

1.  Boot Linux from the [SD card prepared in Chapter 3](#ch3). Select SD boot (`11`) on the [boot mode switch](#ch1-s20).

2.  Once Linux starts, run `./burn_qspi.sh` to program the flash.

    ![QSPI programming log](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p36_img1.png>){#img-36-1 width=91%}

3.  **Wait for all four user LEDs to light**, which takes about five minutes. Turn off the power and set the switch to [QSPI boot](#ch2-s1-2) (`10`). On the next power-up, the board boots the factory image from QSPI.

    ![All four LEDs lit after programming](<RK-ZYNQ7020-F V1.0 Development Board User Manual.assets/p36_img2.jpg>){#img-36-2 width=91%}
