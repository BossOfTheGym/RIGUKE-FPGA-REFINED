---
title: "RK-XCZU15EG Development Board PLL Configuration"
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
| V0.1    | 2024.06.23 | Initial release |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. Hardware Description {#ch1}

The carrier board of the RK-XCZU15EG-F development board uses one **AD9523-1BCPZ** low-jitter clock generator, which
can output 14 single-ended or differential clocks with an output frequency range of <1 MHz to 1 GHz.

The block diagram is as follows:

![](<RK-XCZU15EG Development Board PLL Configuration.assets/p4_img1.png>){width=92%}

The general approach to configuring the AD9523-1 is:

Emulate SPI over EMIO, use the chip's driver under PetaLinux, and configure the AD9523-1 EEPROM by modifying the
device tree.

The J7 jumper is used when configuring the internal EEPROM of the AD9523-1. With the jumper fitted, the user can
configure the EEPROM registers and save them; with it removed, the AD9523-1 loads its configuration from the EEPROM
after power-on.

![](<RK-XCZU15EG Development Board PLL Configuration.assets/p4_img2.jpg>){width=95%}

[]{#p5}

# Chapter 2. Creating the Vivado Project {#ch2}

1.  Create a project named "15eg_pll"; the procedure is not repeated here.

2.  Click Create Block Design to create a block design, i.e. a graphical design.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p5_img1.png>){width=88%}

3.  Keep the default Design name. The name should not be too long, otherwise an error is reported.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p5_img2.png>){width=61%}

4.  []{#p6}Click Add IP.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p6_img1.png>){width=92%}

5.  Search for zynq and select Zynq UltraScale+ MPSoC.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p6_img2.png>){width=92%}

6.  Double-click the Zynq core to configure its parameters.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p6_img3.png>){width=92%}

    a.  In the I/O Configuration window, set the voltage of BANK0–BANK2 to LVCMOS18 and that of BANK3 to LVCMOS33.
        Only SD1 is used for now: select MIO 46..51 and SD 2.0, and check CD, which defaults to MIO 45.

        []{#p7}

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p7_img1.png>){width=92%}

    b.  Check UART0 and select MIO 42..43.

        Check GPIO0, GPIO1 and GPIO2 MIO, and GPIO EMIO with the quantity set to 4, used to emulate four-wire SPI. Check
        TTC 0-3.

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p7_img2.png>){width=92%}

    c.  []{#p8}In the DDR Configuration window, select DDR4_MICRON_MT40A256M16GE_083E.

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p8_img1.png>){width=92%}

        Modify the following two parameters:

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p8_img2.png>){width=92%}

    d.  []{#p9}In the PS-PL Configuration window, uncheck the following two items and click OK. The configuration is
        complete.

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p9_img1.png>){width=92%}

    e.  As shown below, click GPIO_0 to select it and press Ctrl+T (or right-click and select Make External).

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p9_img2.png>){width=84%}

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p9_img3.png>){width=92%}

7.  In BLOCK DESIGN, right-click design_1 and select Create HDL Wrapper... to generate an HDL top-level file for the
    block design.

    []{#p10}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p10_img1.png>){width=70%}

8.  Keep the defaults and click OK.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p10_img2.png>){width=86%}

9.  []{#p11}Right-click and select Generate Output Products to generate the block's output files, including the IP,
    instantiation templates, RTL source files, XDC constraints, third-party synthesis source files and so on, for use
    in later steps.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p11_img1.jpg>){width=62%}

10. Click Generate.

    []{#p12}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p12_img1.png>){width=60%}

11. Click Run Linter. When it finishes, click Open Elaborated Design and start assigning the EMIO pins.

    []{#p13}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p13_img1.png>){width=73%}

12. Click I/O Ports under Window.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p13_img2.png>){width=92%}

13. []{#p14}Configure the EMIO pins as follows.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p14_img1.png>){width=92%}

14. Press Ctrl+S to save, with 15eg_pll as the File name.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p14_img2.png>){width=71%}

15. Click Generate Bitstream to generate the bitstream.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p14_img3.png>){width=41%}

16. []{#p15}Select File → Export → Export Hardware... to export the hardware information.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p15_img1.png>){width=74%}

17. Select Next.

    []{#p16}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p16_img1.png>){width=84%}

18. Select Include bitstream (because EMIO is used) and click Next.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p16_img2.png>){width=84%}

19. []{#p17}Select Next.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p17_img1.png>){width=84%}

20. Select Finish.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p17_img2.png>){width=84%}

[]{#p18}

# Chapter 3. Creating the PetaLinux Project {#ch3}

1.  Start the virtual machine and set the PetaLinux environment variables:

    ```bash
    source /opt/petalinux/settings.sh
    ```

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p18_img1.png>){width=92%}

2.  In the mpsoc/15eg directory, use petalinux-create to create a project named 15eg_pll:

    ```bash
    petalinux-create -t project -n 15eg_pll --template zynqMP
    ```

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p18_img2.png>){width=92%}

3.  Enter the project directory with `cd 15eg_pll/`, create a hardware folder, and copy the hardware description file
    generated by Vivado into it.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p18_img3.png>){width=92%}

4.  Download the Linux kernel file linux-ad9523-1-v2020.2.zip (with a modified AD9523-1 driver) from the cloud drive,
    and extract it to the project directory with the following command:

    ```bash
    unzip linux-ad9523-1-v2020.2.zip
    ```

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p18_img4.png>){width=92%}

5.  Configure the hardware information of the PetaLinux project:

    ```bash
    petalinux-config --get-hw-description hardware/
    ```

    Select Linux Components Selection and press Enter.

    []{#p19}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p19_img1.png>){width=92%}

    Select linux-kernel and press Enter.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p19_img2.png>){width=92%}

    Select ext-local-src and press Enter to use the local Linux kernel files.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p19_img3.png>){width=92%}

    Select External linux-kernel local source settings and press Enter.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p19_img4.png>){width=92%}

    Select External linux-kernel local source path and press Enter.

    []{#p20}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p20_img1.png>){width=92%}

    Enter the path **/home/riguke/mpsoc/15eg/15eg_pll/linux-xlnx-xilinx-v2020.2**.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p20_img2.png>){width=92%}

    Save and exit.

6.  Configure the Linux kernel with PetaLinux:

    ```bash
    petalinux-config -c kernel
    ```

    Go to > Device Drivers > SPI support and check:

    - **GPIO-based bitbanging SPI Master**: configuration option of the GPIO SPI master controller
    - **User mode SPI device driver support**: configuration option of the spidev device driver

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p20_img3.jpg>){width=92%}

    Press / to open the search, search for AD9523, and press 1.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p20_img4.png>){width=92%}

    []{#p21}

    Select Analog Devices AD9523 Low Jitter Clock Generator, then save and exit.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p21_img1.jpg>){width=92%}

7.  Edit the device tree.

    Edit the system-user.dtsi file under the path
    `/home/rk/mpsoc/15eg/15eg_pll/project-spec/meta-user/recipes-bsp/device-tree/files`.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p21_img2.png>){width=92%}

    Device tree explanation (Translator's note: the line numbers refer to the [listing shown below](#p23); the
    system-user.dtsi supplied on the cloud drive contains extra comment lines, so its numbering is shifted from line 47
    on):

    a.  Lines 7-15: use one LED as the Linux system heartbeat LED.

    b.  Lines 17-24: use and configure spi-gpio. Because the Zynq MIO are 0-77, EMIO 0 corresponds to MIO78.

    c.  Lines 26-160: device configuration information for the AD9523-1 as a spidev.

    d.  Line 42: the input clock is 50MHz.

    e.  Line 43: PLL1 works in bypass mode and is not enabled.

    f.  Line 44: the 50MHz input clock is an active single-ended clock.

    g.  Line 48: input clock divider R2=1.

    h.  Lines 49-50: VCO divider M1=5, VCO divider M2=4 (can only be 3, 4 or 5).

    i.  Lines 51-52: the VCO range is 2.925-3.1GHz and N2 is 30, so VCO=50MHz×2×30=3GHz, a=N%4=2, b=N/4=7.

    **Note:**

    **Modify only the commented-out channels. Do not modify the channels the carrier board is using, otherwise some
    functions may stop working.**

    **Frequencies that can be configured on the reserved channels:**

    **Channels 4-9: integer divisions (1 to 1024) of 1G, 750M or 600M (M1 or M2);\
    other channels: integer divisions (1 to 1024) of 600M (M1).**

    []{#p22}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p22_img1.jpg>){width=100%}

    []{#p23}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p23_img1.png>){width=78%}

    []{#p24}

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p24_img1.png>){width=78%}

    []{#p25}

    Example: suppose PLL_129_CLK1, channel 4, needs to output a 125MHz clock. In the device tree you can see:

    a.  Line 87: channel 4.

    b.  Line 89: selects the M2 output (delete it for the M1 output). M1 is 600MHz, which cannot be divided by an integer
        to give 125MHz, whereas M2 is 3GHz/4=750MHz, which can.

    c.  Line 90: names the channel. The name is shown under the iio device in the Linux system, which makes it easier to
        understand.

    d.  Lines 91-93: refer to the figure below.

        Driver mode: 2; 0010 corresponds to LVDS (3.5mA). Do not use LVDS (7mA) lightly.

        Phase synchronization: 1; phase synchronization is not involved, so there is no requirement.

        Channel divider: 6; 750MHz/6=125MHz.

        ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p25_img1.png>){width=82%}

8.  Configure the root file system:

    ```bash
    petalinux-config -c rootfs
    ```

    Enter Image Features and select **auto-login** for automatic login on the serial port, then save and exit.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p25_img2.png>){width=92%}

9.  []{#p26}Build the PetaLinux project:

    ```bash
    petalinux-build
    ```

10. Package the BOOT.bin file (sic: the last option is printed as `–force` in the original; the screenshot shows the
    correct `--force`):

    ```bash
    petalinux-package --boot --u-boot --fpga --fsbl --force
    ```

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p26_img1.png>){width=92%}

11. Copy the three generated files BOOT.bin, boot.scr and image.ub to an SD card formatted as FAT32, then eject the
    SD card.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p26_img2.png>){width=92%}

[]{#p27}

# Chapter 4. Running the Linux System {#ch4}

1.  Insert the SD card, set the DIP switch to 0101 for SD card boot (the ON side is 0), connect the serial port, short
    J7 with the jumper, and press the power switch.

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p27_img1.jpg>){width=62%}

2.  Save the configuration.

    View the boot log entries that contain AD9523:

    ```bash
    dmesg |grep ad9523
    ```

    Enter the iio directory (iio:device0 is the System Monitor):

    ```bash
    cd /sys/bus/iio/devices/iio\:device1/
    ```

    View the device status. The PLL2 and VCXO clocks are both locked (1 means present or locked, 0 means lost or
    unlocked):

    ```bash
    grep "" pll* vcxo*
    ```

    Save the configuration to the EEPROM:

    ```bash
    echo 1 >store_eeprom
    ```

    ![](<RK-XCZU15EG Development Board PLL Configuration.assets/p27_img2.png>){width=92%}

3.  The configuration is now complete. After the J7 jumper is removed, the clock configuration is loaded automatically
    from the EEPROM at power-on.
