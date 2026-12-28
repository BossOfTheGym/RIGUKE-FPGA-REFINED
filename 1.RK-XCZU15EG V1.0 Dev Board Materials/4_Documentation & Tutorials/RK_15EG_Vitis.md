---
title: "RK-XCZU15EG Vitis Development Tutorial"
lang: en
---

```{=typst}
#set figure(numbering: none, gap: 0.6em)
#show figure: set block(above: 1.1em, below: 1.2em)
#show figure.caption: set text(size: 9.5pt)
// a command option ("-flash_type") is never split after its hyphen
#show regex("\\B-[A-Za-z]\\w*"): box
// code: shrink only listings with long lines, keep short ones in one piece
#show raw.where(block: true): it => {
  let n = calc.max(..it.text.replace("\t", "    ").split("\n").map(l => l.clusters().len()).map(n => if n > 103 { 80 } else { n }))   // longer ones wrap anyway
  set text(size: calc.max(6.4pt, calc.min(8.4pt, 399pt / (calc.max(n, 1) * 0.6021))))
  set block(breakable: it.lines.len() > 14)
  set par(leading: 0.54em)
  // a long listing starts only where at least 7 lines fit under its lead-in
  if it.lines.len() > 14 { block(height: 2.6cm, width: 100%, above: 1em, below: 0pt, breakable: false); v(-2.6cm); block(above: 0pt, breakable: true, it) } else { it }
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
// page anchor on its own line; text that announces the picture below: both stay with what follows
#let anchor(c) = { let t = plain(c); t != none and t.trim() == "\u{200b}" }
#let shows(c) = { let t = plain(c); t != none and t.match(regex("\\b(below|following (figure|window|dialog)|In the Trigger Setup window)\\b")) != none }
// pandoc wraps every "(n)" step in a plain block: that block must be sticky, not only the list inside it
#let steps(c) = if type(c) != content { 0 } else if c.func() == enum.item { 1 } else if c.has("child") { steps(c.child) } else if c.func() != enum and c.has("children") { c.children.map(steps).sum(default: 0) } else { 0 }
#show block.where(sticky: false): it => { let n = steps(it.body); if n == 1 or n == 2 { block(sticky: true, it) } else { it } }
// numbered steps stay with the picture or command that follows them
#let pic(p) = p.body.func() == box and p.body.body.func() == image
#show enum: it => {
  show par: p => if pic(p) { p } else { block(sticky: true, p) }
  if it.children.len() <= 2 and not repr(it.children.last().body).contains("image(") { block(sticky: true, it) } else { it }
}
#show par: it => {
  if it.body.func() == box and it.body.body.func() == image { align(center, it.body.body) }
  else if tail(it.body).trim().ends-with(":") or label-like(it.body) or anchor(it.body) or shows(it.body) { block(sticky: true, it) } else { it }
}
```

[]{#p1}



[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date | Description |
|--------------|-------------------|---------------------------------------------|
| V0.1 | 2024.07.18 | Initial release |
| V0.2 | 2025.05.24 | Modified the CAN1 pin configuration; corrected the description of the PCIe reset pin and of the DDR configuration |

[]{#p3}

*Original pages 3–6 contained the table of contents. It is replaced by the generated Contents at the start of this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

[]{#p6}

[]{#p7}

# Preparation and Precautions {#ch-0 .unnumbered}

## Software Environment {#s-0-1 .unnumbered}

The software development environment is based on Vivado 2020.2.

![](<RK_15EG_Vitis.assets/p7_img1.png>){width=15%}

## Hardware Environment {#s-0-2 .unnumbered}

The hardware platform is mainly the RK-XCZU15EG development board.

## Downloading to QSPI Flash with a Batch File {#s-0-3 .unnumbered}

Every project directory contains a promgram\_qspi folder (sic: this is how the folder is actually named), which holds the corresponding BOOT.bin file. You can put BOOT.bin on an SD card and boot from it to verify the function.

![](<RK_15EG_Vitis.assets/p7_img2.png>){width=92%}

Every project also contains a vitis\_src folder, which holds the source files of the corresponding Vitis program.

![](<RK_15EG_Vitis.assets/p7_img3.png>){width=92%}

Change the program\_flash path to your own software installation path, then save and close the file.

![](<RK_15EG_Vitis.assets/p7_img4.png>){width=92%}

[]{#p8}

Double-click program\_qspi.bat (sic: the file is named promgram\_qspi.bat) to download BOOT.BIN to the QSPI FLASH. Downloading in JTAG mode is recommended.

![](<RK_15EG_Vitis.assets/p8_img1.png>){width=94%}

You can also use the SD card boot method: copy the BOOT.bin file to an SD card and boot from it.

[]{#p9}

# Chapter 1. Hands-on with ARM: Bare-Metal "Hello World" Output {#ch1}

**The basic part mainly introduces the configuration of the ZYNQ core and the PS-side applications, i.e. basic experiments on the use of MIO, Ethernet, RTC and so on.**

**From this chapter on, the work is done jointly by the FPGA engineer and the software development engineer.**

**This lays the foundation for the later applications.**

The earlier experiments were all done on the PL side, and as you could see, they were no different from the ordinary FPGA development flow. The main advantage of ZYNQ is the sensible combination of FPGA and ARM, which places higher demands on developers. From this chapter on, we start to use the ARM, i.e. what we call the PS. In this chapter we use a simple serial-port print to get a first feel for Vivado, Vitis and the features of the PS side.

The earlier experiments were all things an FPGA engineer should do. From this chapter on there is a division of labour: the FPGA engineer is responsible for building the Vivado project and providing the hardware to the software developers, and the software developers can then develop applications on that basis. A good division of labour also helps the project move forward. If a software developer wants to do everything alone, it may take a lot of time and effort to learn FPGA knowledge, and switching from a software mindset to a hardware mindset is a rather painful process; if it is purely for learning and there is time, that is another matter. Letting specialists do what they specialize in is a good choice.

## 1.1 Creating the Vivado Project {#ch1-s1}

1.  Create a project named "ps\_hello". The creation procedure is not repeated here; refer to "The PL 'Hello World' LED Experiment" in the FPGA tutorial.

2.  Click "Create Block Design" to create a block design, i.e. a graphical design.

    ![](<RK_15EG_Vitis.assets/p9_img1.png>){width=27%}

3.  Leave "Design name" unchanged here and keep the default "design\_1". You can change it as needed, but the name should be as short as possible, otherwise compilation under Windows will have problems.

    []{#p10}

    ![](<RK_15EG_Vitis.assets/p10_img1.png>){width=45%}

4.  Click either of the two red boxes in the figure below to "Add IP".

    ![](<RK_15EG_Vitis.assets/p10_img2.png>){width=72%}

5.  Search for "zynq" and double-click "Zynq UltraScale+ MPSoC" in the list of search results.

    ![](<RK_15EG_Vitis.assets/p10_img3.png>){width=25%}

6.  Double-click the ZYNQ core in the block diagram to configure its parameters.

    ![](<RK_15EG_Vitis.assets/p10_img4.png>){width=72%}


7.  []{#p11}The first screen that appears is the architecture diagram of the ZYNQ hard core, which shows its structure very clearly. You can refer to document ug1085, which describes ZYNQ in detail. The green parts of the diagram are configurable modules; click one to enter the corresponding editing screen. You can of course also enter the editing screens from the pane on the left. The functions of the individual windows are introduced one by one below.

    ![](<RK_15EG_Vitis.assets/p11_img1.png>){width=81%}

### 1.1.1 Low Speed Configuration {#ch1-s1-1}

1.  In the I/O Configuration window, set the voltage of BANK0~BANK2 to LVCMOS18 and that of BANK3 to LVCMOS33. First configure the Low Speed pins: check QSPI, set it to "Dual Parallel" mode with Data Mode "x4", and check Feedback Clk.

    ![](<RK_15EG_Vitis.assets/p11_img2.png>){width=92%}


2.  []{#p12}Check SD 0 to configure the eMMC. Select MIO13..22, select eMMC as Slot Type, set Data Transfer Mode to 8Bit, check Reset and select MIO23.

    ![](<RK_15EG_Vitis.assets/p12_img1.png>){width=92%}

3.  Check SD 1 to configure the SD card. Select MIO 46..51, select SD 2.0 as Slot Type, set Data Transfer Mode to 4Bit, check CD, which is used to detect SD card insertion, and select MIO45.

    ![](<RK_15EG_Vitis.assets/p12_img2.png>){width=59%}

4.  Check CAN 0 and select MIO38..39; check CAN 1 and select MIO32..33.

    ![](<RK_15EG_Vitis.assets/p12_img3.png>){width=59%}

5.  Check I2C 1, which is used for the EEPROM, and select MIO24..25.

    ![](<RK_15EG_Vitis.assets/p12_img4.png>){width=59%}

6.  Check the serial port UART 0 and select MIO 42..43; check GPIO1 MIO.

    ![](<RK_15EG_Vitis.assets/p12_img5.png>){width=72%}


7.  []{#p13}Check TTC 0~TTC 3.

    ![](<RK_15EG_Vitis.assets/p13_img1.png>){width=33%}

### 1.1.2 High Speed Configuration {#ch1-s1-2}

1.  In the High Speed part, first configure the PS-side Ethernet: check GEM 3 and select MIO 64..75; check MDIO 3 and select MIO 76..77.

    ![](<RK_15EG_Vitis.assets/p13_img2.png>){width=92%}

2.  Check USB 0 and select MIO 52..63; check USB 3.0 and select GT Lane 1.

    ![](<RK_15EG_Vitis.assets/p13_img3.png>){width=92%}

    []{#p14}

    Select MIO 44 for the USB reset.

    ![](<RK_15EG_Vitis.assets/p14_img1.png>){width=47%}

3.  Check PCIe and select MIO 37 for the PCIe reset.

    ![](<RK_15EG_Vitis.assets/p14_img2.png>){width=92%}

4.  Check Switch To Advanced Mode, select PCIe Configuration and modify the following parameters to configure ROOT mode.

    ![](<RK_15EG_Vitis.assets/p14_img3.png>){width=89%}

5.  Check Display Port, select MIO 27..30, and set Lane Selection to Dual Higher.

    []{#p15}

    ![](<RK_15EG_Vitis.assets/p15_img1.png>){width=59%}

This completes the I/O configuration.

### 1.1.3 Clock Configuration {#ch1-s1-3}

1.  On the Clock Configuration screen, configure the reference clocks in the Input Clocks window. PSS\_REF\_CLOCK is the reference clock of the ARM, 33.333MHz by default; for PCIe select Ref Clk0, 100MHz; for Display Port select Ref Clk2, 27MHz; for USB0 select Ref Clk1, 100MHz.

    ![](<RK_15EG_Vitis.assets/p15_img2.png>){width=92%}


2.  []{#p16}In the Output Clocks window, change every source that is not IOPLL to IOPLL, so that they are consistent and use the same PLL.

    ![](<RK_15EG_Vitis.assets/p16_img1.png>){width=92%}

3.  Keep the PL clock at its default; this is the clock supplied to the PL-side logic.

    ![](<RK_15EG_Vitis.assets/p16_img2.png>){width=61%}

4.  In the Full Power part, change DP\_VIDEO to VPLL, and DP\_AUDIO and DP\_STC to RPLL; keep everything else at the defaults.

    ![](<RK_15EG_Vitis.assets/p16_img3.png>){width=92%}

    Modify the Interconnect section at the very bottom as follows:

    []{#p17}

    ![](<RK_15EG_Vitis.assets/p17_img1.png>){width=92%}

Keep the other parts at their defaults. This completes the clock configuration.

### 1.1.4 DDR Configuration {#ch1-s1-4}

In the DDR Configuration window, select "DDR4\_MICRON\_MT40A256M16GE\_083E" under Load DDR Presets.

![](<RK_15EG_Vitis.assets/p17_img2.png>){width=92%}

Modify some of the parameters as follows:

![](<RK_15EG_Vitis.assets/p17_img3.png>){width=62%}

[]{#p18}

Note: after the DDR Preset has been selected and the DDR capacity and bit width have been modified, the DDR Preset automatically changes to Custom; this is normal. The modified DDR configuration is shown in the figure below:

![](<RK_15EG_Vitis.assets/p18_img1.png>){width=92%}

Keep everything else at the defaults and click OK. The configuration is complete; connect the clock as follows:

![](<RK_15EG_Vitis.assets/p18_img2.png>){width=67%}

### 1.1.5 Saving and Applying the ZYNQ Peripheral Configuration {#ch1-s1-5}

Configuring the ZYNQ peripherals, clocks and DDR every time is very tedious and wastes a lot of time. The ZYNQ minimal-system core configured above can therefore be saved, and later new projects can read the configured core directly. The steps for saving are as follows:

1.  After the ZYNQ core has been configured, double-click the minimal system to open it and click Presets.

    []{#p19}

    ![](<RK_15EG_Vitis.assets/p19_img1.png>){width=83%}


2.  []{#p20}Click Save Configuration and save the system file to the path of your choice.

    ![](<RK_15EG_Vitis.assets/p20_img1.png>){width=85%}

3.  Enter the save location and the name.

    ![](<RK_15EG_Vitis.assets/p20_img2.png>){width=53%}

4.  To reuse it later, just create a new BD file and add the ZYNQ IP core, double-click to open it, click "Presets" in the upper left corner, then click Apply Configuration and select the saved TCL file; the ZYNQ peripherals are configured quickly. The procedure is shown in the figures below.

    ![](<RK_15EG_Vitis.assets/p20_img3.png>){width=92%}

    []{#p21}

    ![](<RK_15EG_Vitis.assets/p21_img1.png>){width=92%}

    Wait for the ZYNQ configuration to load. In this way the ZYNQ peripherals can be configured quickly, without the tedious peripheral configuration.

### 1.1.6 Generating the XSA File {#ch1-s1-6}

1.  Select the ZYNQ block design, right-click and choose "Create HDL Wrapper..." to create a Verilog or VHDL file, i.e. to generate the top-level HDL file for the block design. Keep the defaults in the dialog that pops up and simply click OK.

    ![](<RK_15EG_Vitis.assets/p21_img2.png>){width=50%}

2.  Expand the design and you can see that the PS is used like an ordinary IP.

    ![](<RK_15EG_Vitis.assets/p21_img3.png>){width=69%}

3.  Select the block design, right-click and choose "Generate Output Products". This step generates the output files of the block design, including the IP, instantiation templates, RTL source files, XDC constraints, third-party synthesis source files and so on, for use in the later steps. When the dialog pops up, click "Generate".

    []{#p22}

    ![](<RK_15EG_Vitis.assets/p22_img1.png>){width=60%}

4.  In the menu bar, use "File → Export → Export Hardware..." to export the hardware information, which includes the PS-side configuration information.

    ![](<RK_15EG_Vitis.assets/p22_img2.png>){width=40%}

5.  In the window that pops up, select Fixed (sic: the screenshot shows the Output page with "Pre-synthesis" and "Include bitstream") and click Next.

    ![](<RK_15EG_Vitis.assets/p22_img3.png>){width=66%}


6.  []{#p23}In the dialog box that pops up, click "OK" (sic: the button is Next). Because this experiment only uses the PS serial port and does not involve the PL, "Include bitstream" is not selected here. Click Next.

    ![](<RK_15EG_Vitis.assets/p23_img1.png>){width=67%}

7.  You can modify the export name and the export path. By default the file goes to the Vivado project directory. You can put this file wherever suits your needs; it does not have to be in the Vivado project, since Vivado and Vitis are independent programs. Here we keep the defaults. Click Next, then click Finish.

    ![](<RK_15EG_Vitis.assets/p23_img2.png>){width=60%}

    When the process has finished, the xsa file can be seen in the project directory. This file contains the information of the Vivado hardware design and can be handed over to the software developers.

    []{#p24}

    ![](<RK_15EG_Vitis.assets/p24_img1.png>){width=58%}

At this point the FPGA engineer's work comes to a pause.

## 1.2 Debugging in Vitis {#ch1-s2}

### 1.2.1 Creating the Application Project {#ch1-s2-1}

1.  Create a new folder and copy the xx.xsa file exported from Vivado into it.

2.  Vitis is an independent program. You can open it by double-clicking the Vitis icon, or from Vivado by choosing Tools → Launch Vitis.

    ![](<RK_15EG_Vitis.assets/p24_img2.png>){width=31%}

3.  Select the folder created above and click "Launch".

    ![](<RK_15EG_Vitis.assets/p24_img3.png>){width=57%}

4.  After Vitis has started, the screen looks as follows. Click "Create Application Project". This option generates the APP project and the Platform project. The Platform project is similar to the hardware platform of earlier versions and contains the files for hardware support and the BSP.

    []{#p25}

    ![](<RK_15EG_Vitis.assets/p25_img1.png>){width=66%}

5.  The first page is an introduction; skip it by clicking Next. Select "Create a new platform from hardware (XSA)" and click "Browse".

    ![](<RK_15EG_Vitis.assets/p25_img2.png>){width=92%}

    Select the xsa generated earlier and click Open.

    ![](<RK_15EG_Vitis.assets/p25_img3.jpg>){width=92%}


6.  []{#p26}If the Generate boot components option at the very bottom is checked, the software automatically generates the fsbl project. Normally keep it checked, which is the default.

    ![](<RK_15EG_Vitis.assets/p26_img1.png>){width=67%}

7.  Fill in the name of the APP project. The corresponding processor can be selected by clicking in the box; keep the default here.

    ![](<RK_15EG_Vitis.assets/p26_img2.png>){width=68%}


8.  []{#p27}On this screen you can change the Domain name and select the operating system, the ARM architecture and so on. Keep the defaults here; the operating system is standalone, i.e. bare metal.

    ![](<RK_15EG_Vitis.assets/p27_img1.png>){width=77%}

9.  Select the "Hello World" template and click "Finish".

    ![](<RK_15EG_Vitis.assets/p27_img2.png>){width=76%}


10. []{#p28}When this is done, you can see that two projects have been generated: the hardware platform project, i.e. the Platform project mentioned above, and the APP project.

    ![](<RK_15EG_Vitis.assets/p28_img1.png>){width=54%}

11. Expand the Platform project and you can see that it contains the BSP project and the zynq\_fsbl project (sic: zynqmp\_fsbl in the screenshot), which is the result of selecting Generate boot components. Double-click platform.spr to see the BSP projects generated for the Platform; the BSP can be configured here. As software developers know well, BSP stands for Board Support Package; it contains the driver files needed for development and is used for developing applications. You can see that there are several BSPs under the Platform, which differs from the earlier SDK software: zynqmp\_fsbl is the BSP of the fsbl, and domain\_psu\_cortexa53\_0 (sic: standalone\_psu\_cortexa53\_0 in the screenshots) is the BSP of the APP project. You can also add a BSP in the Platform; this is covered in later examples.

    ![](<RK_15EG_Vitis.assets/p28_img2.png>){width=71%}


12. []{#p29}Open the BSP to see the peripheral drivers that come with the project. Documentation is the driver documentation provided by Xilinx, and Import Examples gives the example projects provided by Xilinx, which speed up learning.

    ![](<RK_15EG_Vitis.assets/p29_img1.png>){width=92%}

13. Select the APP project, right-click and choose Build Project, or click the "hammer" button in the toolbar, to compile the project.

    ![](<RK_15EG_Vitis.assets/p29_img2.jpg>){width=60%}


14. []{#p30}The compilation process can be seen in the Console.

    ![](<RK_15EG_Vitis.assets/p30_img1.png>){width=92%}

    When compilation has finished, the elf file is generated.

    ![](<RK_15EG_Vitis.assets/p30_img2.png>){width=92%}

15. Before powering on, it is best to set the boot mode of the development board to JTAG mode by moving the DIP switches to the "ON" position, as shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p30_img3.jpg>){width=65%}

16. Connect the JTAG cable to the development board and the UART USB cable to the PC, and open the serial-port software. Select COM7 as the serial port (choose the port shown on your own computer) and 115200 as the baud rate, then click "Start".

    ![](<RK_15EG_Vitis.assets/p30_img4.png>){width=92%}


17. []{#p31}Get ready to run the program: select "hello" and right-click; many options appear. This experiment uses "Run As", which runs the program. "Run As" again offers many options; select the first one, "Launch on Hardware (Single Application Debug)", to use system debugging and run the program directly.

    ![](<RK_15EG_Vitis.assets/p31_img1.jpg>){width=92%}

18. Then open the serial-port software and configure the baud rate and the other communication parameters; you can see the output "Hello World".

    ![](<RK_15EG_Vitis.assets/p31_img2.png>){width=76%}


19. []{#p32}To make debugging reliable, it is best to right-click and choose "Run As → Run Configurations...".

    ![](<RK_15EG_Vitis.assets/p32_img1.jpg>){width=92%}

20. Let us look at the configuration inside. Reset entire system is selected by default, which differs from the earlier SDK software. If the system also contains a PL design, "Program FPGA" must be selected as well.

    ![](<RK_15EG_Vitis.assets/p32_img2.png>){width=88%}


21. []{#p33}Besides "Run As" there is also "Debug As", which lets you set breakpoints and run step by step.

    ![](<RK_15EG_Vitis.assets/p33_img1.jpg>){width=92%}

22. Enter Debug mode.

    ![](<RK_15EG_Vitis.assets/p33_img2.jpg>){width=92%}


23. []{#p34}As in other C development IDEs, you can step through the program, set breakpoints and so on.

    ![](<RK_15EG_Vitis.assets/p34_img1.jpg>){width=92%}

### 1.2.2 Making the Program Persistent {#ch1-s2-2}

An ordinary FPGA can generally boot from flash or be loaded passively. ZYNQ booting is controlled by the ARM, including the loading of the FPGA program. ZYNQ MPSoC booting generally has three steps, which are also described in UG1085:

Pre-configuration stage: the pre-loading stage is controlled by the PMU, which executes the code in the PMU ROM to set up the system. The PMU handles all reset and wake-up processes.

Configuration stage: next comes the most important step. After the BootRom (part of the CSU ROM code) has copied the FSBL to the OCM, the processor starts executing the FSBL code. The FSBL has the following main functions:

1.  Initialize the PS-side configuration: MIO, PLL, DDR, QSPI, SD, etc.

2.  If there is a PL-side program, load the PL-side bitstream

3.  Copy the user program to DDR and jump to it for execution

Post-configuration stage: after the FSBL starts executing, the CSU ROM code enters the post-configuration stage. It is responsible for responding to system interventions; the CSU provides continuous hardware support for verifying file integrity, loading the PL through PCAP, storing and managing secure keys, decryption, etc.

#### 1.2.2.1 Generating the FSBL {#ch1-s2-2-1}

The FSBL is a second-stage boot loader. It assigns the MIO, initializes the clocks, PLL and DDR controller, the SD controller and the QSPI controller, finds the bitstream according to the boot mode and configures the FPGA, then searches for the user program, loads it into DDR and finally hands over execution to the application.

[]{#p35}

1.  Because the Generate boot components option was selected when the project was created, the Platform already contains the fsbl project and the corresponding elf file has been generated.

    ![](<RK_15EG_Vitis.assets/p35_img1.png>){width=75%}

2.  Modify the debug macro definition FSBL\_DEBUG\_INFO\_VAL so that the FSBL outputs some status information at boot. This helps debugging, but makes the boot time longer. Save the file. You can see that the fsbl contains files for many peripherals, including psu\_init.c, qspi, sd and so on; it is worth reading the code carefully. This fsbl template can of course also be modified; how to modify it depends on your own needs.

    ![](<RK_15EG_Vitis.assets/p35_img2.png>){width=92%}


3.  []{#p36}Run Build Project again.

    ![](<RK_15EG_Vitis.assets/p36_img1.jpg>){width=58%}

4.  Next, click the system of the APP project, right-click and choose Build Project.

    ![](<RK_15EG_Vitis.assets/p36_img2.jpg>){width=58%}

5.  An additional Debug folder now appears, and the corresponding BOOT.BIN has been generated.

    ![](<RK_15EG_Vitis.assets/p36_img3.png>){width=57%}


6.  []{#p37}There is another method: right-click the system of the APP project and choose Create Boot Image. The window that pops up shows the path of the generated BIF file (the BIF file is the configuration file used to generate the BOOT file) and the path of the generated BOOT.bin file. BOOT.bin is the boot file we need; it can be put on an SD card for booting, or programmed into the QSPI Flash.

    ![](<RK_15EG_Vitis.assets/p37_img1.jpg>){width=71%}

    ![](<RK_15EG_Vitis.assets/p37_img2.png>){width=77%}


7.  []{#p38}The Boot image partitions list holds the files to be combined. The first file must be the bootloader, i.e. the fsbl.elf file generated above. The second file is the FPGA configuration file, the bitstream; because this experiment has no FPGA bitstream, it does not need to be added. The third is the application program, hello.elf in this experiment. Since there is no bitstream, only the bootloader and the application are added in this experiment. Click Create Image to generate the image.

    ![](<RK_15EG_Vitis.assets/p38_img1.png>){width=65%}

8.  The BOOT.bin file can be found in the output directory.

    ![](<RK_15EG_Vitis.assets/p38_img2.png>){width=86%}

#### 1.2.2.2 SD Card Boot Test {#ch1-s2-2-2}

1.  Format the SD card. It must be formatted as FAT32; it cannot boot with any other format.

    ![](<RK_15EG_Vitis.assets/p38_img3.png>){width=45%}


2.  []{#p39}Copy the BOOT.bin file to the root directory.

    ![](<RK_15EG_Vitis.assets/p39_img1.png>){width=82%}

3.  Insert the SD card into the SD card slot of the development board.

4.  Set the boot mode to SD card boot.

5.  Open the serial-port software and power on the board; the printed messages appear. The red box holds the FSBL boot information, and the part at the yellow arrow (sic: the screenshot marks it with label 2) is the hello world application being executed.

    ![](<RK_15EG_Vitis.assets/p39_img2.png>){width=59%}

[]{#p40}

#### 1.2.2.3 QSPI Boot Test {#ch1-s2-2-3}

1.  In the Vitis menu, choose Xilinx → Program Flash.

    ![](<RK_15EG_Vitis.assets/p40_img1.jpg>){width=40%}

2.  Select the latest Hardware Platform; as Image File, select the BOOT.bin to be programmed; as FSBL file, select fsbl.elf. Do not check Verify after flash: with verification, programming may fail.

    ![](<RK_15EG_Vitis.assets/p40_img2.png>){width=92%}


3.  []{#p41}Click Program and wait until programming has finished.

    ![](<RK_15EG_Vitis.assets/p41_img1.png>){width=56%}

    ![](<RK_15EG_Vitis.assets/p41_img2.png>){width=58%}

4.  Set the boot mode to QSPI and boot again. The serial-port software shows the same boot result as with the SD card.

    ![](<RK_15EG_Vitis.assets/p41_img3.png>){width=60%}

[]{#p42}

#### 1.2.2.4 Programming the QSPI from Vivado {#ch1-s2-2-4}

1.  Select the device in the HARDWARE MANAGER, right-click and choose Add Configuration Memory Device.

    ![](<RK_15EG_Vitis.assets/p42_img1.png>){width=50%}

2.  The flash used on the board is the MX25U51245GZ4I00 flash chip from MXIC. For programming in Vivado, select Micron as the manufacturer, qspi as the type, x8-dual\_parallel as the width and 256 as the Density; mt25qu256 then appears. Select the part number in the red box. This Micron flash chip is fully compatible with the chip soldered on the board. Note that you should not verify when downloading, otherwise the download is likely to fail.

    ![](<RK_15EG_Vitis.assets/p42_img2.png>){width=92%}


3.  []{#p43}Right-click to select the programming file.

    ![](<RK_15EG_Vitis.assets/p43_img1.png>){width=86%}

4.  Select the file to be programmed and the fsbl file, and programming can start. If the board is not in JTAG boot mode during programming, the software gives a warning, so it is recommended to set JTAG boot mode when programming the QSPI.

    ![](<RK_15EG_Vitis.assets/p43_img2.png>){width=92%}

5.  Wait until programming has finished and change the boot mode to QSPI mode. The result is the same as the QSPI boot in [the previous section](#ch1-s2-2-3).

[]{#p44}

#### 1.2.2.5 Fast QSPI Programming with a Batch File {#ch1-s2-2-5}

1.  Create a text file named program\_qspi.txt, change its extension to bat, and fill in the content shown below. E:\\XilinxVitis\\Vitis\\2020.1\\bin\\program\_flash (sic: the listing uses a different path) is our tool path; adjust it to your installation path. -f is the file to be programmed, -fsbl is the fsbl file to be used for programming, and -verify is the verification option (it is recommended to leave it out; with verification, programming often fails).

    ```text
    call D:\vivado20.2\Vitis\2020.2\bin\program_flash -f BOOT.bin -offset 0 -flash_type qspi-x8-dual_parallel -fsbl fsbl.elf
    pause
    ```

2.  Put the BOOT.bin, fsbl and bat files to be programmed together in one folder.

    ![](<RK_15EG_Vitis.assets/p44_img1.png>){width=92%}

3.  Connect the JTAG cable and power on, then double-click the bat file to program the flash.

    ![](<RK_15EG_Vitis.assets/p44_img2.png>){width=92%}

### 1.2.3 FAQ {#ch1-s2-3}

Many people ask how to make the program persistent if there is only PL-side logic and the PS side is not needed. For an FPGA without an ARM this is no problem, but for ZYNQ the program can only be made persistent with the cooperation of the PS side. So how do we make the program of the earlier "PL 'Hello World' LED Experiment" persistent?

1.  Add the ZYNQ core and configure it as described for the PS side in this chapter. The simplest method is to add the Verilog source files of the LED experiment to this chapter's project and instantiate them, forming one system. The bitstream needs to be generated.

    []{#p45}

    ![](<RK_15EG_Vitis.assets/p45_img1.jpg>){width=55%}

2.  After generating the bitstream, export the hardware and select Include bitstream.

    ![](<RK_15EG_Vitis.assets/p45_img2.jpg>){width=77%}

3.  Generating BOOT.BIN still requires an app project, hello, which serves only to generate BOOT.BIN. By default, right-clicking system and choosing Build Project generates a BOOT.BIN that contains the bitstream.

    ![](<RK_15EG_Vitis.assets/p45_img3.jpg>){width=48%}


4.  []{#p46}Opening the Create Boot Image screen shows that the file order in Boot Image Partitions is fsbl, bitstream, app; take care not to reverse this order. The BOOT.BIN generated in this way can be boot-tested with the boot methods described earlier.

    ![](<RK_15EG_Vitis.assets/p46_img1.jpg>){width=68%}

### 1.2.4 Usage Tips {#ch1-s2-4}

When you modify source files frequently and compile them, it is best to select the APP project and run Build Project; in this case only the elf file is generated.

![](<RK_15EG_Vitis.assets/p46_img2.jpg>){width=57%}

If you want to generate the BOOT.BIN file, you can select system and build it; this generates both the elf and BOOT.BIN. The author learned this the hard way at first: system was selected for every build, so every time there was a wait for BOOT.BIN to be generated, which wasted time. Keep this in mind.

[]{#p47}

![](<RK_15EG_Vitis.assets/p47_img1.jpg>){width=67%}

### 1.2.5 Chapter Summary {#ch1-s2-5}

Starting from the perspectives of both the FPGA engineer and the software engineer, this chapter introduced the classic ZYNQ development flow. The FPGA engineer's main job is to build the hardware platform and provide the hardware description file hdf (sic: xsa in Vitis) to the software engineer, who develops the application on that basis. This chapter used a simple example to show how the FPGA engineer and the software engineer work together; later chapters will also involve joint debugging between PS and PL, which is more complex and is also the core of ZYNQ development.

The chapter also covered the FSBL, creating the boot file, SD card boot, QSPI download and boot, and downloading BOOT.BIN from Vivado. This chapter had no FPGA configuration file; later applications will show how to add an FPGA configuration file when creating BOOT.BIN.

All later projects are based on the configuration in this chapter, and the basic ZYNQ configuration will not be introduced again.

A journey of a thousand miles begins with a single step. After this chapter you should have a basic grasp of ZYNQ development. Whether a tall building stands firm depends on how solid its foundation is; although this chapter is fairly simple, it still holds many points for you to digest at your own pace. Keep going!!!

[]{#p48}

# Chapter 2. PS-Side RTC Interrupt Experiment {#ch2}

## 2.1 Introduction to the RTC {#ch2-s1}

The real-time clock (RTC) unit provides a precise time base for the system and the application software. To meet the need for high accuracy, the RTC also includes a calibration circuit that compensates for temperature and voltage fluctuations. The RTC is powered by the VCC-PSAUX or the VCC-PSBATT supply. When the auxiliary supply is available, the RTC uses it to keep the counters active. When the auxiliary supply is not available, the RTC automatically switches to the VCC PSBATT supply. The RTC has the following features:

1.  When the system loses power, the unit automatically switches to battery supply, so that the clock runs without interruption

2.  Supports alarm setting and periodic interrupt setting

3.  Calibration circuit to ensure accurate time

4.  Three counters:

    - A seconds counter, 32 bits, which can count about 136 years
    - A 32 KHz reference clock counter, used for the count that represents 1 second
    - A 4-bit fraction counter used for calibration

![RTC controller structure diagram](<RK_15EG_Vitis.assets/p48_img1.png>){width=72%}

[]{#p49}

![RTC functional diagram](<RK_15EG_Vitis.assets/p49_img1.png>){width=92%}

## 2.2 Introduction to Interrupts {#ch2-s2}

The ARM Cortex-A series processors provide 4 pins to the SoC for passing on external interrupts: nIRQ, nFIQ, nVIRQ and nVFIQ. An ARM system has many peripherals, each of which may generate an interrupt and send it to a core. An interrupt controller is therefore needed as a bridge in between: it collects all the interrupt signals of the SoC, arbitrates to select the appropriate (high-priority) interrupt, sends it to the CPU and waits for the CPU to handle it.

The bridge in between is the well-known GIC (general interrupt controller) from ARM. The GIC is actually an architecture, whose versions have gone through GICv1, GICv2, GICv3 and GICv4.

The UltraScale+ interrupt block diagram is as follows:

![](<RK_15EG_Vitis.assets/p49_img2.png>){width=68%}

[]{#p50}

The figure contains two GICs:

RPU GIC: PL390 (the GICv1 IP designed by ARM)

APU GIC: GIC-400 (the GICv2 IP designed by ARM)

RPU GIC; its system functional block diagram is as follows:

![](<RK_15EG_Vitis.assets/p50_img1.jpg>){width=76%}

As the figure shows, there are three main kinds of interrupt source:

PPI: private peripheral interrupt. This interrupt comes from a peripheral and is valid only for a fixed core.

SPI: shared peripheral interrupt. This interrupt comes from a peripheral and can be valid for all cores.

SGI: software-generated interrupt. It is generated by software and is used to send an interrupt signal to a specified core.

The functional block diagram of the controller is as follows:

![](<RK_15EG_Vitis.assets/p50_img2.jpg>){width=78%}

[]{#p51}

The main control registers of the ICD in the figure above are as follows:

![](<RK_15EG_Vitis.assets/p51_img1.jpg>){width=85%}

APU GIC; its functional block diagram is as follows:

![](<RK_15EG_Vitis.assets/p51_img2.jpg>){width=77%}

[]{#p52}

GICv2 divides interrupts into group0 and group1. The register GICD\_IGROUPRn sets the group of each interrupt. group0 holds secure interrupts, driven by nFIQ; group1 holds non-secure interrupts, driven by nIRQ. At most 1020 interrupts are supported. The interrupt IDs are allocated as follows:

![](<RK_15EG_Vitis.assets/p52_img1.png>){width=92%}

GICv2 mainly consists of two parts: the distributor and the CPU interface. The distributor collects all the interrupt sources and sets the interrupt priority, the interrupt group and the target core for each source. When interrupts occur, it sends the current highest-priority interrupt to the corresponding CPU interface. Its functions are:

Global interrupt enable; enabling each interrupt; interrupt priority; interrupt grouping; target core of an interrupt; interrupt trigger mode; for SGI interrupts, transferring the interrupt to the specified core; state management of each interrupt; and allowing software to modify the pending state of an interrupt.

The CPU interface sends the interrupt information coming from the GICD to the core connected to it, through the IRQ and FIQ pins. Its functions are: sending interrupt requests to the CPU; acknowledging an interrupt; indicating completion of an interrupt; setting the interrupt priority mask; defining the interrupt preemption policy; and determining the highest-priority interrupt currently in the pending state.

GICv2 defines a number of its own registers, all of which are accessed in a memory-mapped manner; that is, the SoC reserves an address space for the GIC, and the CPU operates the GIC by accessing this space. The main registers are as follows:

![](<RK_15EG_Vitis.assets/p52_img2.png>){width=92%}

Interrupts are only introduced briefly here. For a detailed understanding, refer to the document provided by Xilinx: ug1085-zynq-ultrascale-trm.pdf.

[]{#p53}

## 2.3 Vitis Program Development {#ch2-s3}

1.  Create a new Vivado project, apply the ZYNQ minimal system configured at the beginning in the bd, export the XSA file and save it in the Vitis folder.

2.  Click Tools → Launch Vitis.

    ![](<RK_15EG_Vitis.assets/p53_img1.png>){width=33%}

3.  Unlike in the previous Hello World experiment, we create only a Platform project.

    ![](<RK_15EG_Vitis.assets/p53_img2.png>){width=86%}


4.  []{#p54}Fill in the project name, which must be the same as the name of the XSA file, and click Next.

    ![](<RK_15EG_Vitis.assets/p54_img1.png>){width=70%}

5.  Click Next, then click Finish.

    ![](<RK_15EG_Vitis.assets/p54_img2.png>){width=83%}


6.  []{#p55}Open platform.spr and then open the BSP.

    ![](<RK_15EG_Vitis.assets/p55_img1.png>){width=85%}

7.  Find the RTC driver and click Import Examples.

    ![](<RK_15EG_Vitis.assets/p55_img2.png>){width=86%}

8.  Luckily, there is an interrupt example. How do we know that this is an interrupt example? We guess it from "intr". Basic skills are therefore very important; without them you cannot even find an example.

    ![](<RK_15EG_Vitis.assets/p55_img3.png>){width=92%}


9.  []{#p56}The example project has now been imported.

    ![](<RK_15EG_Vitis.assets/p56_img1.png>){width=78%}

    The next step is to read the code and then modify it. You may of course not understand this code completely right away; that takes repeated practice in later applications.

10. The function XRtcPsu\_GetCurrentTime gets the value of the system seconds counter, and the function XRtcPsu\_SecToDateTime converts the count value into year, month, day, hour, minute and second, which we can read.

    ![](<RK_15EG_Vitis.assets/p56_img2.png>){width=92%}

11. The interrupt time is set in the main function. The macro PERIODIC\_ALARM\_PERIOD for the interrupt time is defined as 2, i.e. one interrupt every 2 seconds.

    ![](<RK_15EG_Vitis.assets/p56_img3.jpg>){width=92%}


12. []{#p57}Compile with Build Project.

    ![](<RK_15EG_Vitis.assets/p57_img1.jpg>){width=53%}

13. Let us look at how the interrupt controller is used. It mainly takes these steps: initialize the interrupt controller GIC ![](<RK_15EG_Vitis.assets/p57_img2.png>){width=1%}→ initialize the interrupt exception ![](<RK_15EG_Vitis.assets/p57_img3.png>){width=1%}→ register the interrupt service function ![](<RK_15EG_Vitis.assets/p57_img4.png>){width=1%}→ enable the interrupt in the interrupt controller ![](<RK_15EG_Vitis.assets/p57_img5.png>){width=1%}→ enable the interrupt exception. Two steps need attention. Enabling the interrupt in the interrupt controller means enabling the corresponding interrupt according to its interrupt ID; for the RTC introduced in this chapter, for example, this is the enable inside the interrupt controller GIC. Enabling the peripheral interrupt later means turning on the interrupt inside the peripheral itself. It is normally off; once it is turned on, interrupts can be generated and passed to the interrupt controller GIC. You can borrow this way of writing the code in later experiments.

    ![](<RK_15EG_Vitis.assets/p57_img6.jpg>){width=55%}

[]{#p58}

## 2.4 Download Test {#ch2-s4}

1.  Open the serial-port assistant.

2.  The method of downloading and debugging the program was explained in the previous tutorial and is not repeated here.

3.  As expected, the serial port shows an interrupt every two seconds. The example provided by Xilinx has a few small bugs, however: sometimes two messages are printed at once. The experiment result is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p58_img1.png>){width=92%}

## 2.5 Experiment Summary {#ch2-s5}

In this experiment, a simple modification of a Vitis example was enough to complete an application of the RTC and interrupts. The operation looks simple but contains a wealth of knowledge. We need to understand the principles of the RTC and of interrupts very well; this basic knowledge is a prerequisite for learning ZYNQ well.

[]{#p59}

# Chapter 3. Using the PS-Side MIO {#ch3}

This chapter introduces the operation of the PS-side MIO. The MIO is the basic peripheral IO and can connect SPI, I2C, UART, GPIO and so on. Through settings in VIVADO, signals can be brought out through the MIO, and they can likewise be connected to PL-side pins through the EMIO.

![](<RK_15EG_Vitis.assets/p59_img1.jpg>){width=92%}

This experiment demonstrates the operation of the MIO by making a PS-side LED blink.

## 3.1 Principle {#ch3-s1}

First, let us look at how the GPIO BANKs are distributed. The GPIO chapter of UG1085 shows that the GPIO has 6 BANKs.

BANK0 has 26 signals and controls MIO\[0:25\]; BANK1 has 26 signals and controls MIO\[26:51\]; BANK2 has 26 signals and controls MIO\[52:77\]. The MIO has 78 pins in total, i.e. the interfaces of PS-side peripherals such as SPI, I2C, USB and SD.

BANK3~BANK5 can control 96 PL-side pins in total. Note that each group has three signals: input EMIOGPIOI, output EMIOGPIOO and output enable EMIOGPIOTN, similar to a tri-state gate, 288 signals in all. They can be connected to PL-side pins and controlled from the PS side.

This chapter mainly covers the control of the MIO.

[]{#p60}

![](<RK_15EG_Vitis.assets/p60_img1.png>){width=56%}

## 3.2 Vivado Project {#ch3-s2}

This experiment is again based on the "ps\_hello" project. The schematic shows that the PS-side LEDs and keys are on GPIO1, i.e. MIO BANK1, so GPIO1 MIO must be enabled; this has already been configured in the "ps\_hello" project.

![](<RK_15EG_Vitis.assets/p60_img2.jpg>){width=62%}

[]{#p61}

## 3.3 Vitis Program Development {#ch3-s3}

### 3.3.1 Lighting a PS-Side LED through the MIO {#ch3-s3-1}

According to the schematic, the LEDs are connected to MIO26, MIO31, MIO35 and MIO41 on the PS side. The LEDs can be controlled according to the MIO positions of the development board in question. In the Vitis example, PS\_MIO26 can be used for the experiment to test the LED.

![](<RK_15EG_Vitis.assets/p61_img1.png>){width=92%}

![](<RK_15EG_Vitis.assets/p61_img2.png>){width=91%}

1.  The procedure for creating the platform project is not repeated; refer to the chapter "[PS-Side RTC Interrupt Experiment](#ch2)". The finished project is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p61_img3.jpg>){width=83%}

2.  The figure below is the control block diagram of the GPIO. The experiment uses the registers of the output part: the data register DATA, the data mask registers MASK\_DATA\_LSW and MASK\_DATA\_MSW, the direction control register DIRM and the output enable controller OEN.

    []{#p62}

    ![](<RK_15EG_Vitis.assets/p62_img1.png>){width=56%}

3.  When you first write code you may not know where to start. We can import an example project provided by Xilinx: find psu\_gpio\_0 in the BSP and click Import Examples.

    ![](<RK_15EG_Vitis.assets/p62_img2.png>){width=64%}

    In the window that pops up, select "xgpiops\_polled\_example" and click OK.

    ![](<RK_15EG_Vitis.assets/p62_img3.png>){width=64%}

4.  A new APP project appears, as shown in the figure below:

    []{#p63}

    ![](<RK_15EG_Vitis.assets/p63_img1.png>){width=47%}

5.  This example project tests the input and output of the PS-side MIO. The PS-side LEDs of the development board are on MIO26, MIO31, MIO35 and MIO41, and only MIO26 needs to be tested for the LED blinking function, so change Output\_pin in the file to 26 to test the LED on MIO26 (sic: the screenshot changes it to 35, which is also an LED pin). Open the example as follows:

    ![](<RK_15EG_Vitis.assets/p63_img2.png>){width=56%}

    Modify the program as follows:

    ![](<RK_15EG_Vitis.assets/p63_img3.png>){width=51%}


6.  []{#p64}Because only the LED, i.e. the output, is tested, we comment out the input function. Save the file.

    ![](<RK_15EG_Vitis.assets/p64_img1.png>){width=76%}

7.  Compile the project.

    ![](<RK_15EG_Vitis.assets/p64_img2.jpg>){width=60%}

8.  Choose Run As → Launch on Hardware (Single Application Debug). After the download has finished, you can see PS\_LED blink quickly 16 times.

    ![](<RK_15EG_Vitis.assets/p64_img3.jpg>){width=92%}

9.  Although the official example is convenient to use, its code looks rather bloated. We can learn from its method and write a simplified version ourselves. We create a new APP project: right-click in the blank area and choose New ![](<RK_15EG_Vitis.assets/p64_img4.png>){width=1%}→ Application Project. Make the modifications in helloworld.c of ps\_led\_test. The program steps are actually very simple: initialize the GPIO ![](<RK_15EG_Vitis.assets/p64_img5.png>){width=1%}→ set the direction ![](<RK_15EG_Vitis.assets/p64_img6.png>){width=1%}→ enable the output ![](<RK_15EG_Vitis.assets/p64_img7.png>){width=1%}→ control the GPIO output value.

    []{#p65}

    ![](<RK_15EG_Vitis.assets/p65_img1.jpg>){width=72%}

10. On the page that pops up, click Next directly, then click the XSA file; when it has been selected, click Next.

    ![](<RK_15EG_Vitis.assets/p65_img2.png>){width=91%}


11. []{#p66}Fill in the project name and select the corresponding CPU, then click Next.

    ![](<RK_15EG_Vitis.assets/p66_img1.png>){width=91%}

12. On the screen that pops up, click Next directly; on the next page select the "Hello World" template, then click Finish.

    ![](<RK_15EG_Vitis.assets/p66_img2.png>){width=89%}


13. []{#p67}You can see that there is one more APP project. It is still based on the BSP named standalone on psu\_cortexa53\_0, i.e. one Domain, and shares this BSP with the previous example project.

    ![](<RK_15EG_Vitis.assets/p67_img1.png>){width=92%}

14. You can copy the code of the example into helloworld.c and modify the program so that 2 LEDs blink. Save and run Build Project.

    ![](<RK_15EG_Vitis.assets/p67_img2.png>){width=63%}

    []{#p68}

    ![](<RK_15EG_Vitis.assets/p68_img1.png>){width=66%}

15. The download method is the same as before. You can then see the 2 PS-side LEDs start to blink.

[]{#p69}

### 3.3.2 MIO Key Interrupt {#ch3-s3-2}

We have seen how the MIO is used as an output to control the LEDs. Here we show how to use the MIO as a key input to turn an LED on and off.

1.  Look at the GPIO structure diagram in document ug1085. The interrupt registers are:

    INT\_MASK: interrupt mask

    INT\_DIS: interrupt disable

    INT\_EN: interrupt enable

    INT\_TYPE: interrupt type; sets level-sensitive or edge-sensitive

    INT\_POLARITY: interrupt polarity; sets low level or falling edge, or high level or rising edge

    INT\_ANY: any-edge trigger mode; INT\_TYPE must be set to edge-sensitive for it to be used

    To set how interrupts are generated, INT\_TYPE, INT\_POLARITY and INT\_ANY must be used together. For the exact meaning of the registers, refer to the corresponding part of ug1085.

    ![](<RK_15EG_Vitis.assets/p69_img1.png>){width=63%}

2.  The schematic shows that the PS-side keys are connected to MIO40 and MIO34. The level is low when a key is pressed and high when it is not pressed.

    []{#p70}

    ![](<RK_15EG_Vitis.assets/p70_img1.png>){width=70%}

3.  This experiment is designed so that pressing PS\_MIO40 turns on the PS\_MIO35 LED, and pressing the key again turns PS\_MIO35 off.

    The design flow of the main program is as follows:

    a. Initialize the GPIO
    b. Set the directions of the key and the LED
    c. Set how the interrupt is generated
    d. Set up the interrupt
    e. Turn on the interrupt controller
    f. Turn on the interrupt exception
    g. Turn on the GPIO interrupt
    h. Check the value of KEY\_FLAG; if it is 1, write the LED ![](<RK_15EG_Vitis.assets/p70_img2.png>){width=1%}![](<RK_15EG_Vitis.assets/p70_img3.png>){width=1%}

    Interrupt handling flow:

    a. Read the interrupt status register
    b. Check the status
    c. Clear the interrupt
    d. Set the value of KEY\_FLAG

4.  Create a new Vitis project; you can follow the same order as for the LED project.

    ![](<RK_15EG_Vitis.assets/p70_img4.png>){width=80%}

5.  First import the interrupt example; it lets you study the interrupt flow, as shown in the figure below:

    []{#p71}

    ![](<RK_15EG_Vitis.assets/p71_img1.png>){width=78%}

6.  The main program is as follows:

    ```c
    #include "xparameters.h"
    #include "xscugic.h"
    #include "xgpiops.h"
    #include "xil_printf.h"
    #include "xil_exception.h"

    #define MIO_ID           XPAR_XGPIOPS_0_DEVICE_ID
    #define INTC_DEVICE_ID   XPAR_SCUGIC_SINGLE_DEVICE_ID
    #define KEY_INTR_ID      XPAR_XGPIOPS_0_INTR
    #define PS_KEY_MIO       33
    #define PS_LED_MIO       44
    #define GPIO_INPUT       0
    #define GPIO_OUTPUT      1

    int key_flag;

    XGpioPs GPIO_PTR ;

    XScuGic INTCInst;


    int IntrInitFuntion(XScuGic *InstancePtr, u16 DeviceId, XGpioPs *GpioInstancePtr);
    void GpioHandler(void *CallbackRef);

    int main()
    {
        XGpioPs_Config *GpioConfig ;
        int Status ;
        int key_val = 0 ;

        key_flag = 0 ;

        GpioConfig = XGpioPs_LookupConfig(MIO_ID) ;
        Status = XGpioPs_CfgInitialize(&GPIO_PTR, GpioConfig, GpioConfig->BaseAddr) ;
        if (Status != XST_SUCCESS)
        {
            return XST_FAILURE ;
        }
    *
    XGpioPs_SetDirectionPin(&GPIO_PTR,PS_LED_MIO, GPIO_OUTPUT) ;
    XGpioPs_SetOutputEnablePin(&GPIO_PTR,PS_LED_MIO,GPIO_OUTPUT);
    XGpioPs_SetDirectionPin(&GPIO_PTR,PS_KEY_MIO, GPIO_INPUT) ;
    XGpioPs_SetIntrTypePin(&GPIO_PTR,PS_KEY_MIO,XGPIOPS_IRQ_TYPE_EDGE_RISING);
    XGpioPs_IntrEnablePin(&GPIO_PTR, PS_KEY_MIO);
    Status=IntrInitFuntion(&INTCInst, MIO_ID, &GPIO_PTR) ;
    if(Status != XST_SUCCESS)
    return XST_FAILURE ;
    while(1)
    {
    if (key_flag)
       {
            XGpioPs_WritePin(&GPIO_PTR, PS_LED_MIO, key_val) ;
            key_val = ~key_val ;
            key_flag = 0 ;
          }
    }
    return 0 ;
    }
    Int IntrInitFuntion(XScuGic *InstancePtr, u16 DeviceId, XGpioPs *GpioInstancePtr)
    {
        XScuGic_Config *IntcConfig;
        int Status ;
        IntcConfig = XScuGic_LookupConfig(INTC_DEVICE_ID);
        Status = XScuGic_CfgInitialize(InstancePtr, IntcConfig, IntcConfig->CpuBaseAddress) ;
        if (Status != XST_SUCCESS)
            return XST_FAILURE ;
        XScuGic_SetPriorityTriggerType(InstancePtr, KEY_INTR_ID,
                0xA0, 0x3);
        Status = XScuGic_Connect(InstancePtr, KEY_INTR_ID,
                (Xil_ExceptionHandler)GpioHandler,
                (void *)GpioInstancePtr) ;
        if (Status != XST_SUCCESS)
            return XST_FAILURE ;
        XScuGic_Enable(InstancePtr, KEY_INTR_ID) ;
        Xil_ExceptionInit();
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XScuGic_InterruptHandler,
                InstancePtr);
        Xil_ExceptionEnable();
        return XST_SUCCESS ;
    }
    void GpioHandler(void *CallbackRef)
    {
        XGpioPs *GpioInstancePtr = (XGpioPs *)CallbackRef ;
        int Int_val ;

        Int_val = XGpioPs_IntrGetStatusPin(GpioInstancePtr, PS_KEY_MIO) ;
        XGpioPs_IntrClearPin(GpioInstancePtr, PS_KEY_MIO) ;
        if (Int_val)
            key_flag = 1 ;
    }
    ```

    []{#p72}

    []{#p73}

    *Translator's note: the listing is reproduced as printed. The pin numbers 33 and 44 in it do not match this board: according to the schematic above, the keys are on MIO40 and MIO34 and the LED is on MIO35 (MIO33 belongs to CAN 1 and MIO44 is the USB reset). Use PS\_KEY\_MIO 40 and PS\_LED\_MIO 35. The lone `*` line and the capital letter in `Int IntrInitFuntion` are misprints that prevent compilation.*

7.  Compile the project and download the program.

8.  Observe the result: pressing the key PS\_KEY turns PS\_LED on and off.

[]{#p74}

## 3.4 Useful Tips {#ch3-s4}

1.  The include folder of the bsp in the platform contains Xilinx's various header files. The GPIO used in this chapter, for example, uses xgpiops.h. In this file you can see various macro definitions, which can be used when calling the GPIO functions to improve readability.

    ![](<RK_15EG_Vitis.assets/p74_img1.jpg>){width=56%}

2.  The end of the .h file contains the declarations of the various peripheral functions.

    ![](<RK_15EG_Vitis.assets/p74_img2.png>){width=78%}


3.  []{#p75}The header file xparameters.h defines the base addresses, device IDs, interrupts and so on of the individual peripherals.

    ![](<RK_15EG_Vitis.assets/p75_img1.jpg>){width=81%}

    The DEVICE\_ID macro definition in the program, for example, is found in this file.

    ![](<RK_15EG_Vitis.assets/p75_img2.jpg>){width=88%}

4.  The libsrc folder contains the definitions of the peripheral functions and their usage notes.

    ![](<RK_15EG_Vitis.assets/p75_img3.jpg>){width=92%}

5.  lscript.ld in the src folder defines the available memory space, the sizes of the stack and heap, and so on. It can be modified as needed.

    []{#p76}

    ![](<RK_15EG_Vitis.assets/p76_img1.jpg>){width=92%}

6.  Put the mouse cursor on a macro definition or a function and press F3 to see where it is defined; you can also enter it with Ctrl + left mouse button. The DEVICE\_ID below, for example, takes you to xparameters.h.

    ![](<RK_15EG_Vitis.assets/p76_img2.jpg>){width=92%}

    ![](<RK_15EG_Vitis.assets/p76_img3.jpg>){width=92%}

## 3.5 Chapter Summary {#ch3-s5}

This chapter introduced MIO input and output control and the use of the GPIO; you should now have a certain understanding of them. While learning, be sure to read plenty of documentation and deepen your understanding by combining the module structure with the meaning of the registers. Reference document: ug1085.

[]{#p77}

# Chapter 4. PS-Side UART Read/Write Control {#ch4}

In the previous experiments you will have noticed that information is printed, mainly by calling "xil\_printf" or "printf". But what is the information printed through? We remember that a serial port was set up before printing. Yes, it is indeed the serial port, but how do these functions call it? We can see this in the definition of the "xil\_printf" function: note that the outbyte function is what calls the UART to print.

![](<RK_15EG_Vitis.assets/p77_img1.jpg>){width=36%}

Going further into the outbyte function, you can see that it calls a PS-side UART function, which is how the output appears on the serial port.

![](<RK_15EG_Vitis.assets/p77_img2.png>){width=51%}

Besides printing information, what if we want to use the UART for data transfer? This chapter introduces read/write control of the PS-side UART. In the experiment, a string of characters is sent every 1 s; if data is received, an interrupt is generated and the received data is sent back out.

## 4.1 Vivado Project {#ch4-s1}

This experiment is again based on the "ps\_hello" project. The schematic shows that the PS-side UART is on MIO43 and MIO44 (sic: MIO42 and MIO43, as in the schematic below and in the configuration of the "ps\_hello" project). This has already been configured in the "ps\_hello" project, so it is not described further here.

![](<RK_15EG_Vitis.assets/p77_img3.png>){width=92%}

## 4.2 Introduction to the UART Module {#ch4-s2}

Below is the structure diagram of the UART module. TxFIFO and RxFIFO are both 64 bytes.

[]{#p78}

![](<RK_15EG_Vitis.assets/p78_img1.png>){width=92%}

The figure below shows the four modes of the UART:

![](<RK_15EG_Vitis.assets/p78_img2.png>){width=92%}

The remote loopback mode can be used to test whether the physical circuit is working; use the API function XUartPs\_SetOperMode for this test.

![](<RK_15EG_Vitis.assets/p78_img3.jpg>){width=92%}

## 4.3 Vitis Program Development {#ch4-s3}

1.  The flow of this experiment is as follows:

    Main program flow:

    a. Initialize the UART
    b. Set the UART mode
    c. Set the data format
    d. Set up the interrupt
    e. Send UART data
    f. Check whether data has been received
    g. If data has been received, send the received data; if not, wait 1 second and continue sending data

    []{#p79}

    Interrupt program flow:

    a. Initialize the interrupt
    b. Set the receive FIFO trigger interrupt register to 1, i.e. an interrupt occurs as soon as one byte is received
    c. Turn on the receive trigger interrupt REMPTY and the receive FIFO empty interrupt RTRIG (sic: the names are swapped; RTRIG is the trigger interrupt and REMPTY the empty interrupt)

    Interrupt service routine:

    a. Check whether the status register indicates trigger or empty
    b. Clear the corresponding interrupt
    c. In the trigger state, read the RxFIFO data; in the empty state, set the receive flag ReceivedFlag to 1

2.  The mode is set in the main function; the functions can be called directly. Normal mode is set, and the data format is set to a baud rate of 115200, 8 data bits, no parity and 1 stop bit. UartFormat is defined in uart\_parameter.h. The code is as follows:

    ```c
    XUartPsFormat UartFormat =
    {
            115200,
            XUARTPS_FORMAT_8_BITS,
            XUARTPS_FORMAT_NO_PARITY,
            XUARTPS_FORMAT_1_STOP_BIT
    };
    ```

3.  For the initialization of the interrupt controller, refer to the key interrupt; the usage is similar.

4.  In the main function, set the trigger level to 1 and turn on the trigger and empty interrupts. The code is as follows:

    ```c
    XUartPs_SetFifoThreshold(&Uart_PS,1);
    XUartPs_SetInterruptMask(&Uart_PS,XUARTPS_IXR_RXOVR|XUARTPS_IXR_RXEMPTY);
    ```

5.  The data send and receive functions are based on the UARTPS functions XUartPs\_Send and XUartPs\_Rev (sic: XUartPs\_Recv). Those, however, turn on certain interrupts, which is not what we want, so they have been modified. The functions are declared at the beginning of the main file. The code is as follows:

    ```c
    int UartPsSend(XUartPs *InstancePtr, u8 *BufferPtr, u32 NumBytes) ;
    int UartPsRev (XUartPs *InstancePtr, u8 *BufferPtr, u32 NumBytes) ;
    ```

    The receive buffer is set to a maximum of 2000 bytes; you can modify this as needed. The code is as follows:

    ```c
    #define MAX_LEN  2000
    u8 ReceivedBuffer[MAX_LEN];
    ```

6.  In the interrupt service routine, the number of received bytes is added to the pointer address ReceivedBufferPtr and to ReceivedByteNum. If the FIFO is empty, ReceivedFlag is set to 1. Data is also written to the interrupt status register to clear the interrupt. The interrupt code is as follows:

    []{#p80}

    ```c
    void Handler(void *CallBackRef)
    {
        XUartPs *UartInstancePtr = (XUartPs *) CallBackRef ;
        u32 ReceivedCount = 0 ;
        u32 UartSrValue ;

        UartSrValue = XUartPs_ReadReg(UartInstancePtr->Config.BaseAddress,
                XUARTPS_SR_OFFSET) & (XUARTPS_IXR_RXOVR|XUARTPS_IXR_RXEMPTY);
        ReceivedFlag = 0 ;

        if (UartSrValue & XUARTPS_IXR_RXOVR)
        {
            ReceivedCount = UartPsRev(&Uart_PS, ReceivedBufferPtr, MAX_LEN) ;
            ReceivedByteNum += ReceivedCount ;
            ReceivedBufferPtr += ReceivedCount ;
            XUartPs_WriteReg(UartInstancePtr->Config.BaseAddress,
                    XUARTPS_ISR_OFFSET, XUARTPS_IXR_RXOVR) ;
        }
        else if (UartSrValue & XUARTPS_IXR_RXEMPTY)
        {
            XUartPs_WriteReg(UartInstancePtr->Config.BaseAddress,
                    XUARTPS_ISR_OFFSET, XUARTPS_IXR_RXEMPTY) ;
            ReceivedFlag = 1 ;
        }
    }
    ```

7.  In the main function, ReceivedFlag and ReceivedByteNum are cleared and the pointer ReceivedBufferPtr is reset. The clearing code is as follows:

    ```c
    case UART_RXCHECK :
    {
        if (ReceivedFlag)
        {
            ReceivedBufferPtr = ReceivedBuffer ;
            SendBufferPtr = ReceivedBuffer ;
            SendByteNum = ReceivedByteNum ;
            ReceivedFlag = 0 ;
            ReceivedByteNum = 0 ;
            UartPsSend(&Uart_PS, SendBufferPtr, SendByteNum);
        }
    }
    ```


8.  []{#p81}The UART send function checks whether the TxFIFO is full; if it is not, it continues sending until the count reaches NumBytes. The send function is as follows:

    ![](<RK_15EG_Vitis.assets/p81_img1.png>){width=62%}

9.  The UART receive function checks whether the RxFIFO is empty; if it is not, it continues reading data. NumBytes is the number of bytes to be read, but if the receive FIFO is empty, the function also ends even though the count has not reached this value.

    ![](<RK_15EG_Vitis.assets/p81_img2.png>){width=63%}


10. []{#p82}Besides writing the program yourself, you can also import the examples of the module from system.mss and refer to the programs provided by Xilinx, which makes learning easier.

    ![](<RK_15EG_Vitis.assets/p82_img1.png>){width=92%}

## 4.4 Verification on the Board {#ch4-s4}

1.  Compile the project and download it to the board, then open the serial-port program. You can see that the PS-side serial port outputs "Hello RIGUKE!" at intervals of one second. The output is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p82_img2.png>){width=92%}


2.  []{#p83}Enter data in the send area and click Send; the data then appears in the receive area. The experiment result is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p83_img1.png>){width=92%}

## 4.5 Summary {#ch4-s5}

This chapter covered UART transmission and reception and the use of interrupts. We hope you will develop the good habit of reading plenty of documentation and understanding the principles, which will greatly improve your understanding of the system.

[]{#p84}

# Chapter 5. Using the PS-Side CAN {#ch5}

This chapter describes a loopback test using the two CAN interfaces on the board.

## 5.1 Vivado Project {#ch5-s1}

This experiment is again based on the "ps\_hello" project. The schematic shows that the two PS-side CAN channels are on MIO32, MIO33 and on MIO38, MIO39. This has already been configured in the "ps\_hello" project, so it is not described further here.

![](<RK_15EG_Vitis.assets/p84_img1.png>){width=57%}

## 5.2 Vitis Program Development {#ch5-s2}

Create the project can\_test in VITIS. This experiment is a modification of the example shown here: both CAN interfaces are set to Normal Mode and connected externally for a loopback test. How to open an example after starting Vitis was described in the earlier chapters; just import the example as shown in the figure below.

![](<RK_15EG_Vitis.assets/p84_img2.png>){width=83%}

[]{#p85}

The function is actually quite simple: it mainly initializes the two CAN channels, sets them to Normal Mode and then performs the loopback.

![](<RK_15EG_Vitis.assets/p85_img1.png>){width=73%}

The CanLoopback function is also quite simple. First CAN0 sends data, and CAN1 receives the data and compares it; then the data in RxBuffer is cleared; then CAN1 sends data, and CAN0 receives the data and compares it. The test is then finished.

![](<RK_15EG_Vitis.assets/p85_img2.png>){width=54%}

[]{#p86}

## 5.3 Verification on the Board {#ch5-s3}

1.  Use Dupont wires to connect H and L of CAN0 to H and L of CAN1 respectively. The connection is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p86_img1.jpg>){width=59%}

2.  Compile and download the program, then open the serial-port assistant; the printed messages appear on the serial port.

    ![](<RK_15EG_Vitis.assets/p86_img2.png>){width=70%}


3.  []{#p87}We can also use Debug to see how the program runs. Choose Debug As to enter Debug mode.

    ![](<RK_15EG_Vitis.assets/p87_img1.jpg>){width=85%}

4.  Add the transmit buffer in Memory.

    ![](<RK_15EG_Vitis.assets/p87_img2.png>){width=92%}

    Add RxFrame in the same way and observe the data in the two buffers.

    ![](<RK_15EG_Vitis.assets/p87_img3.png>){width=92%}


5.  []{#p88}In the CanLoopback function, add a breakpoint at SendFrame.

    ![](<RK_15EG_Vitis.assets/p88_img1.png>){width=92%}

6.  Click Run.

    ![](<RK_15EG_Vitis.assets/p88_img2.png>){width=92%}

7.  The program runs to this point; then set another breakpoint at RecvFrame.

    ![](<RK_15EG_Vitis.assets/p88_img3.png>){width=92%}

8.  Click Run again; the data generated in TxFrame can be seen.

    ![](<RK_15EG_Vitis.assets/p88_img4.png>){width=92%}


9.  []{#p89}Press F6 to run step by step, and you can see the data received in RxFrame. This completes the transmission and reception of data from CAN0 to CAN1.

    ![](<RK_15EG_Vitis.assets/p89_img1.png>){width=92%}

10. In the same way, you can try sending data from CAN1 to CAN0.

    ![](<RK_15EG_Vitis.assets/p89_img2.jpg>){width=56%}

[]{#p90}

# Chapter 6. Using the PS-Side I2C {#ch6}

The schematic shows that an EEPROM is connected to the PS-side I2C1. This chapter describes how to read and write a peripheral over I2C.

![](<RK_15EG_Vitis.assets/p90_img1.png>){width=92%}

## 6.1 Vivado Project {#ch6-s1}

This experiment is again based on the "ps\_hello" project. The schematic shows that SCL of the PS-side IIC is pin MIO24 and SDA is pin MIO25. This has already been configured in the "ps\_hello" project, so it is not described further here.

![](<RK_15EG_Vitis.assets/p90_img2.png>){width=73%}

## 6.2 VITIS Program Development {#ch6-s2}

1.  Create the project iic\_test in VITIS. This experiment is a modification of an example; after creating the project, just import the example as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p90_img3.png>){width=92%}


2.  []{#p91}Import the xiicps\_eeprom\_polled\_example project.

    ![](<RK_15EG_Vitis.assets/p91_img1.png>){width=79%}

    The EEPROM program is fairly simple. You can read the code yourself; it is not discussed in detail here. Only the function of the program and some key points are introduced below.

3.  The device address of the EEPROM is defined at the beginning of the program. This is the device address with which the system accesses the external IIC peripheral. The EEPROM address given in the example is 0x54.

    ![](<RK_15EG_Vitis.assets/p91_img2.png>){width=92%}

    The device address of the EEPROM can be found in the datasheet of the AT24C256C: the upper 4 bits are A and the next 3 bits are the Block address. The address pins of the AT24C256C are connected to GND in hardware, so the address is 0X50.

    ![](<RK_15EG_Vitis.assets/p91_img3.png>){width=92%}

    Change the device address for the AT24C256C in the array to 0x50. The result of the modification is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p91_img4.png>){width=92%}


4.  []{#p92}Because the page size of the EEPROM is 64, the program must be modified as follows; then save and compile.

    ![](<RK_15EG_Vitis.assets/p92_img1.png>){width=84%}

5.  The read/write program of the IIC device is as follows:

    a. Clear ReadBuffer to 0, fill WriteBuffer with FF
    b. Write 16 bytes to the EEPROM
    c. Read 16 bytes of the EEPROM into ReadBuffer
    d. Check whether they are correct
    e. Clear Readbuffer to 0, fill WriteBuffer with 10~25
    f. Write 16 bytes to the EEPROM
    g. Read 16 bytes into ReadBuffer
    h. Check whether they are correct
    i. Return

## 6.3 Verification on the Board {#ch6-s3}

1.  After compiling, download the program, then open the serial-port assistant.

2.  The serial-port output is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p92_img2.png>){width=85%}

3.  You can also debug the program with the Debug method of the chapter "[Using the PS-Side CAN](#ch5)".

[]{#p93}

# Chapter 7. Using the PS-Side DisplayPort {#ch7}

## 7.1 Introduction to the Interface {#ch7-s1}

The DisplayPort v1.2 protocol supports 4 lanes of 5.4G, but this controller supports only two lanes. The maximum supported resolution is 4096\*2160\@30.

The data interfaces of the controller are shown in the figure below:

![](<RK_15EG_Vitis.assets/p93_img1.jpg>){width=92%}

In the figure, AXI-M is used to read video and audio data from memory; this is called non-live audio/video here. The DPDMA has six channels, 3 of them for video, 1 for graphics and 2 for audio.

## 7.2 Vitis Program Development {#ch7-s2}

1.  Create the platform. The procedure is not described again; it was introduced in "[PS-Side RTC Interrupt Experiment](#ch2)".

2.  Configure the BSP.

    ![](<RK_15EG_Vitis.assets/p93_img2.jpg>){width=73%}

    Change the psu\_dp driver to dppsu, then click OK.

    []{#p94}

    ![](<RK_15EG_Vitis.assets/p94_img1.jpg>){width=92%}

3.  Import the example project.

    ![](<RK_15EG_Vitis.assets/p94_img2.jpg>){width=92%}

    ![](<RK_15EG_Vitis.assets/p94_img3.png>){width=92%}


4.  []{#p95}The example displays 1080P, RGBA by default. The Alpha values of the RGBA can all be changed to FF for a better display effect. Save and compile the project.

    ![](<RK_15EG_Vitis.assets/p95_img1.png>){width=79%}

## 7.3 Verification on the Board {#ch7-s3}

1.  Connect the DP interface on the board and switch on the power.

    ![](<RK_15EG_Vitis.assets/p95_img2.jpg>){width=66%}


2.  []{#p96}Compile and download the program, connect the DP display to the FPGA board, then open the serial-port assistant. The serial-port tool shows that the DP port has performed link training and is running successfully.

    ![](<RK_15EG_Vitis.assets/p96_img1.png>){width=68%}

3.  The display effect is as follows:

    ![](<RK_15EG_Vitis.assets/p96_img2.jpg>){width=67%}

[]{#p97}

# Chapter 8. Reading and Writing an SD Card on the PS Side {#ch8}

This chapter describes how to use the FatFs file system module to read a BMP picture from an SD card and display it through the DP.

## 8.1 Introduction to FatFs {#ch8-s1}

FatFs is a generic file system module for implementing the FAT file system in small embedded systems. FatFs is written in compliance with ANSI C, so it does not depend on the hardware platform. It can be embedded in inexpensive microcontrollers such as 8051, PIC, AVR, SH, Z80, H8 and ARM without any modification.

The application calls the FatFs system module through API functions to control storage devices such as SD cards.

![](<RK_15EG_Vitis.assets/p97_img1.jpg>){width=48%}

The FatFs system provides many API functions. The ones used in our example are listed below.

- f\_mount - registers/unregisters a work area (Work Area)
- f\_open - opens/creates a file
- f\_close - closes a file
- f\_read - reads a file
- f\_write - writes a file

For an introduction to and description of the API functions, you can refer to the following website, which gives usage notes and examples for each API function.

<http://elm-chan.org/fsw/ff/00index_e.html>

## 8.2 Vitis Program Development {#ch8-s2}

**Note: because the DP display is used, the DP driver must be configured; refer to the earlier chapter "[Using the PS-Side DisplayPort](#ch7)".**

1.  Open the Vitis software. We have already generated an sd\_bmp project for you. The properties of the BSP support package need to be configured here: select the xilffs item in Board Support Package Settings to enable support for the xilffs file system in the project.

    []{#p98}

    ![](<RK_15EG_Vitis.assets/p98_img1.png>){width=77%}

    The xilffs library is a FAT file system support package provided by Xilinx. Users can call the API functions in the library to operate devices such as SD/eMMC. The xilffs library mainly contains the FAT file system files (File System Files) and the driver-layer files (Glue Layer Files).

2.  For the introduction and application of the xilffs library, you can refer to the following Xilinx link: <http://www.wiki.xilinx.com/xilffs>

3.  Next, let us look at the code of the sd\_bmp project. In it we need to read the bmp-format image data stored on the SD card, remove the image header and put the data into the DP display buffer, so that the image is shown on the DP monitor.

4.  In the file bmp.c we added a function bmp\_read. This function first opens a bmp picture file on the SD card with the f\_open function. It then reads the first 54 bytes of the file, because the first 54 bytes of a BMP image file are the image header, which contains the pixel dimensions of the image. Then the image data is read line by line and stored in the DP frame display buffer.

    Because a BMP is stored upside down, the order is adjusted in the bmp\_read function when the data is stored in the frame buffer.

    ![](<RK_15EG_Vitis.assets/p98_img2.png>){width=44%}


5.  []{#p99}We have also prepared the BMP file header structure and the image header settings for some common resolutions; they are in the file bmp.h.

    ![](<RK_15EG_Vitis.assets/p99_img1.png>){width=57%}

6.  The kitten picture is saved in bmp format to the SD card: the bmp\_write function combines the bmp header and the bmp data and saves them to the SD card.

    ![](<RK_15EG_Vitis.assets/p99_img2.png>){width=64%}


7.  []{#p100}In the main function, bmp\_read is called to read an image from the SD card into the DP display buffer. The BMP file name here, 1.bmp, must be the same as the name of the file stored on the SD card. bmp\_write writes the kitten picture to the SD card.

    ![](<RK_15EG_Vitis.assets/p100_img1.png>){width=88%}

## 8.3 Verification on the Board {#ch8-s3}

1.  First, a 24-bit BMP file of 1920\*1080 pixels must be stored on the SD card under the file name 1.bmp (the file is in the project directory). With the development board powered off, insert the SD card into the card slot.

    ![](<RK_15EG_Vitis.assets/p100_img2.png>){width=92%}

2.  Connect the development board to a DP monitor, then power on, open the serial-port assistant and download the program. After it runs, the image of the file 1.bmp stored on the SD card is shown on the DP monitor.

    The information shown in the serial-port assistant is as follows:

    ![](<RK_15EG_Vitis.assets/p100_img3.png>){width=69%}

    The image shown on the DP monitor is as follows:

    []{#p101}

    ![](<RK_15EG_Vitis.assets/p101_img1.jpg>){width=92%}

3.  You can then power off the development board and insert the SD card into the computer; you can see one more file: CAT.BMP

    ![](<RK_15EG_Vitis.assets/p101_img2.png>){width=92%}

[]{#p102}

# Chapter 9. PS-Side Ethernet with lwIP {#ch9}

The development board has two Gigabit Ethernet channels connected through RGMII interfaces. This experiment demonstrates how to use the LWIP template that comes with Vitis for Gigabit Ethernet TCP communication on the PS side. Although LWIP is a lightweight protocol stack, it is somewhat difficult to use if you have never used it before; it is advisable to become familiar with LWIP first.

## 9.1 Vivado Project {#ch9-s1}

This experiment is again based on the "ps\_hello" project. The PS-side Ethernet has already been configured in the "ps\_hello" project, so it is not described further here.

## 9.2 Vitis Program Development {#ch9-s2}

### 9.2.1 Modifying the LWIP Library {#ch9-s2-1}

1.  The network chip on the development board is the RTL8211F. The default driver does not support it, so the library files must be modified manually. We provide the modified library (in the project folder). Unzip it into the corresponding path under the vitis installation path in vivado: `<your own vivado installation path>\Vitis\2020.2\data\embeddedsw\ThirdParty\sw_services`

    ![](<RK_15EG_Vitis.assets/p102_img1.png>){width=92%}

2.  Create a new vitis project. The procedure is the same as in the previous chapters and is not described further. To create an lwip project, support for the lwip library must first be set in the board support package (bsp) of the new project, as shown in the figure below:

    []{#p103}

    ![](<RK_15EG_Vitis.assets/p103_img1.png>){width=92%}

3.  Check the updated lwip library; its version is 2.0, which we defined ourselves.

    ![](<RK_15EG_Vitis.assets/p103_img2.png>){width=92%}

4.  After the library has been modified, the platform project must be recompiled: right-click and build it. Otherwise no project based on the lwip library can be created.

    ![](<RK_15EG_Vitis.assets/p103_img3.png>){width=93%}

### 9.2.2 Creating the APP Project {#ch9-s2-2}

1.  Create the lwip\_echo\_server APP project.

    []{#p104}

    ![](<RK_15EG_Vitis.assets/p104_img1.png>){width=92%}

2.  Compile the template project.

    ![](<RK_15EG_Vitis.assets/p104_img2.png>){width=76%}

## 9.3 Verification on the Board {#ch9-s3}

After the hardware has been connected, change the IP of your computer as shown in the figure below:

![](<RK_15EG_Vitis.assets/p104_img3.jpg>){width=92%}

[]{#p105}

1.  When the IP of the computer has been set, power on the development board, open the serial-port assistant and download the program. The output can be seen in the serial-port assistant: the IP address of the FPGA board is 192.168.1.10 and the port number is 7. The output is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p105_img1.png>){width=59%}

2.  Open the network debugging assistant (NetAssist) and set the remote port to 7. The settings are as follows:

    ![](<RK_15EG_Vitis.assets/p105_img2.png>){width=48%}

3.  When characters are entered, the development board returns the same characters. The result is as follows:

    ![](<RK_15EG_Vitis.assets/p105_img3.png>){width=63%}

[]{#p106}

## 9.4 Experiment Summary {#ch9-s4}

This experiment has given us a deeper understanding of Vitis program development. It only explains briefly how to create an LWIP application. LWIP can implement UDP, TCP and other protocols; in later tutorials we will provide specific applications based on Ethernet.

[]{#p107}

# Chapter 10. Remote QSPI Update over the Network on the PS Side {#ch10}

In practice, products need to be upgraded. If this is done by programming the device directly, the product housing may have to be opened, which is certainly very troublesome. This chapter describes a method of updating the FLASH program remotely over the network, with two variants: UDP and TCP.

Because lwip is used, the lwip library must be modified before doing this experiment; refer to the chapter "[PS-Side Ethernet with lwIP](#ch9)". This experiment is again based on the "ps\_hello" project. The PS-side Ethernet has already been configured in the "ps\_hello" project, so it is not described further here.

Because there is a lot of code, a corresponding example is provided for this chapter. The development process is introduced below.

## 10.1 Vitis Program Development {#ch10-s1}

### 10.1.1 UDP Transfer {#ch10-s1-1}

1.  The LWIP part mainly handles the reception of the BIN file; the program is lwip\_app.c.

    ![](<RK_15EG_Vitis.assets/p107_img1.png>){width=78%}


2.  []{#p108}After creating the project, the lwip library must be enabled and configured: enable the DHCP function and set the pbuf space as large as possible, which increases the buffer space and improves efficiency. Make the settings as shown in the figures below. When the modification is done, the project must be recompiled.

    ![](<RK_15EG_Vitis.assets/p108_img1.png>){width=79%}

    ![](<RK_15EG_Vitis.assets/p108_img2.png>){width=73%}


3.  []{#p109}The udp\_receive function is the configured receive callback function. Its main function is to receive data and buffer it in the FlashRxBuffer space for the later Flash update. After the data has been sent, the "update" command is sent to start updating the flash; this command is detected in the function.

4.  In the while loop, the value of the variable StartUpdate is checked and the Flash is updated.

    ![](<RK_15EG_Vitis.assets/p109_img1.png>){width=86%}

### 10.1.2 TCP Transfer {#ch10-s1-2}

The LWIP part for TCP is likewise the file lwip\_app.c. The control part is based on the lwip echo server example and sets up a TCP Server.

![](<RK_15EG_Vitis.assets/p109_img2.png>){width=69%}

As with UDP, the receive callback function recv\_callback buffers the received BIN file. The command that starts the update is likewise update, and the other parts are also similar to UDP.

### 10.1.3 QSPI Flash Read/Write Control {#ch10-s1-3}

The UDP and TCP variants use the same QSPI read/write files, qspi.c and qspi.h.

[]{#p110}

![](<RK_15EG_Vitis.assets/p110_img1.png>){width=69%}

The file qspi.c is a modification of xqspipsu\_generic\_flash\_polled\_example.

![](<RK_15EG_Vitis.assets/p110_img2.png>){width=64%}

The main functions are: write enable and disable, flash erase, flash write, flash read, read Flash ID and so on.

![](<RK_15EG_Vitis.assets/p110_img3.png>){width=92%}

The main function is update\_qspi, where TotalLen (sic: TotoalLen in the code) is the total number of bytes to be updated and FlashDataToSend is the buffer area that holds the update data. The flow is also fairly simple. First comes the erase: the whole Flash is not erased; instead, Sectors are erased according to the size of TotalLen, so the erased space is slightly larger than TotalLen. Then the Flash is written with the FlashWrite function. Finally comes the verification: the data is read out of the Flash and compared with the data written.

![](<RK_15EG_Vitis.assets/p110_img4.png>){width=92%}

## 10.2 Verification on the Board {#ch10-s2}

We can choose the BOOT.bin file of another example. Our experiment assumes an ideal network environment. While doing this experiment, do not open any other host software that transfers over Ethernet, because the port number is the same and a conflict may occur.

1.  First connect the development board and plug the network cable into the network port.


2.  []{#p111}If there is a DHCP server, an IP is automatically assigned to the development board. If there is no DHCP server, the default IP address of the development board is 192.168.1.10, and the IP address of the PC must be set to the same network segment, as shown in the figure below. Also make sure that the IP address 192.168.1.10 does not exist in the network, otherwise an IP conflict occurs and nothing can be displayed. Before the board is powered on, you can enter ping 192.168.1.10 in CMD to check whether the ping succeeds. If it does, this IP address exists in the network and the verification cannot be done. If there is no problem, open the serial-port software.

    ![](<RK_15EG_Vitis.assets/p111_img1.jpg>){width=92%}

    ![](<RK_15EG_Vitis.assets/p111_img2.png>){width=85%}

### 10.2.1 UDP Transfer {#ch10-s2-1}

1.  Download the program; the information output on the serial port can be seen.

    ![](<RK_15EG_Vitis.assets/p111_img3.png>){width=52%}


2.  []{#p112}Open Board Network Upgrade Software.exe in the project directory.

    *Translator's note: the interface of this program is actually in Chinese. Its labels are translated in the screenshots below for reference.*

    ![](<RK_15EG_Vitis.assets/p112_img1.png>){width=92%}

3.  Fill in the IP address and port number of the board, select UDP as the send mode, select the BOOT.bin file and click Send.

    ![](<RK_15EG_Vitis.assets/p112_img2.png>){width=92%}

4.  When sending has finished, the number of bytes sent is displayed.

    ![](<RK_15EG_Vitis.assets/p112_img3.png>){width=92%}

5.  The serial-port window shows the number of bytes received by the board and the erase, program and verify process.

    []{#p113}

    ![](<RK_15EG_Vitis.assets/p113_img1.png>){width=71%}

6.  Power off, select QSPI boot mode with the DIP switch, and switch the power on to boot; you can see the program running. The program written to the Flash is the "Hello World" BIN file from [Chapter 1](#ch1). The test result is as follows:

    ![](<RK_15EG_Vitis.assets/p113_img2.png>){width=60%}

[]{#p114}

### 10.2.2 TCP Transfer {#ch10-s2-2}

1.  Download the program; the information output on the serial port can be seen.

    ![](<RK_15EG_Vitis.assets/p114_img1.png>){width=87%}

2.  Open Board Network Upgrade Software.exe in the project directory.

    ![](<RK_15EG_Vitis.assets/p114_img2.png>){width=92%}

3.  Fill in the IP address and port number, select TCP as the send mode, select the BOOT.bin file and click Send.

    ![](<RK_15EG_Vitis.assets/p114_img3.png>){width=92%}


4.  []{#p115}As with UDP, the number of bytes sent can be seen.

    ![](<RK_15EG_Vitis.assets/p115_img1.png>){width=92%}

5.  The serial-port window shows the number of bytes received by the board and the erase, program and verify process.

    ![](<RK_15EG_Vitis.assets/p115_img2.png>){width=92%}


6.  []{#p116}Power off, select QSPI boot mode with the DIP switch, and switch the power on to boot; you can see the program running. The program written to the Flash is the "Hello World" BIN file from [Chapter 1](#ch1). The test result is as follows:

    ![](<RK_15EG_Vitis.assets/p116_img1.png>){width=60%}

[]{#p117}

# Chapter 11. Using the System Monitor {#ch11}

This chapter describes the use of the system monitors, which monitor the voltages, temperature and so on of the chip. External signals can also be acquired through the PL-side ADC pins. The PL side can acquire 17 ADC channels, but nothing is connected to these pins on the development board, so this is not covered in this chapter. As shown in the figure, the voltage sensors can monitor VCCINT, VCCAUX, VCCBRAM and so on of the chip. VP\_0 and VN\_0 of PL\_SYSMON are a pair of dedicated ADC analog inputs. VAUXP\[\*\] and VAUXN\[\*\] are also ADC inputs, but when not used as ADC inputs they can be used as ordinary IO. This experiment mainly measures the temperature and the voltages.

![](<RK_15EG_Vitis.assets/p117_img1.jpg>){width=92%}

The Vivado project is likewise based on the "ps\_hello" project.

## 11.1 Reading the System Monitor with Hardware Manager {#ch11-s1}

1.  Open the project, connect the power supply of the development board and the JTAG downloader, and set the development board to **JTAG mode**. Power on the board, click Open Hardware Manager, then click Auto Connect; the hardware is detected.

    ![](<RK_15EG_Vitis.assets/p117_img2.jpg>){width=78%}


2.  []{#p118}Right-click SysMon and create a new Dashboard.

    ![](<RK_15EG_Vitis.assets/p118_img1.jpg>){width=92%}

3.  Select both the PS side and the PL side and click OK.

    ![](<RK_15EG_Vitis.assets/p118_img2.jpg>){width=65%}

4.  The temperature information is shown by default.

    ![](<RK_15EG_Vitis.assets/p118_img3.png>){width=92%}


5.  []{#p119}Click + to add voltage values to the window.

    ![](<RK_15EG_Vitis.assets/p119_img1.jpg>){width=56%}

6.  The voltages are displayed as follows:

    ![](<RK_15EG_Vitis.assets/p119_img2.png>){width=92%}

The advantage of this method is the graphical display, which is quite intuitive; the disadvantage is that the data values cannot be obtained. Reading the XADC information from the PS is described below.

[]{#p120}

## 11.2 Reading the System Monitor from the PS {#ch11-s2}

1.  Open the Vitis software and create a new Vitis project.

    ![](<RK_15EG_Vitis.assets/p120_img1.png>){width=68%}

2.  The system monitor can be seen in the BSP; you can import the Example to learn from it.

    ![](<RK_15EG_Vitis.assets/p120_img2.png>){width=75%}

    ![](<RK_15EG_Vitis.assets/p120_img3.png>){width=73%}

3.  This experiment reads the temperature and voltage data and prints it over the serial port every 1 s. The function XSysMonPsu\_GetAdcData reads the raw value, the macro XSysMonPsu\_RawToTemperature\_OnChip converts the ADC value to a temperature, and XSysMonPsu\_RawToVoltage converts it to a voltage.

    []{#p121}

    ![](<RK_15EG_Vitis.assets/p121_img1.png>){width=74%}

4.  After the download, the following printed messages can be seen in the serial-port tool, with the VCCINT, VCCAUX and other values that were read. The result is as follows:

    ![](<RK_15EG_Vitis.assets/p121_img2.png>){width=82%}

[]{#p122}

# PS and PL Interconnection {#ch-ps-pl .unnumbered}

The part on PS-side peripherals introduced the use of the PS-side peripherals. On this basis we now study the interconnection between the PS and the PL, which is also the focus of ZYNQ applications, and introduce applications such as image display, camera image acquisition, ADC data acquisition and display, and data acquisition with Ethernet transfer.

[]{#p123}

# Chapter 12. Using the PS-Side EMIO {#ch12}

We have already seen the experiment of lighting an LED on the PS side. But what if we want to use the PS to light an LED of the PL? One way is to control the PL-side LED through the EMIO; another is to control it with the AXI GPIO IP. This chapter describes how to use the EMIO to turn a PL-side LED on and off. It also describes how to connect a PL-side key through the EMIO to control the PL-side LED.

## 12.1 Principle {#ch12-s1}

The structure of the PS-side MIO introduced earlier is as follows. The figure shows that BANK0~BANK2 have 78 MIO, and BANK3~BANK5 have 96 EMIO. This chapter uses the EMIO to control a PL-side LED.

![](<RK_15EG_Vitis.assets/p123_img1.png>){width=60%}

## 12.2 Vivado Project {#ch12-s2}

1.  Create a new vivado project, load the configuration tcl file saved in Chapter 1 in the bd to configure the ZYNQ minimal system quickly, open the ZYNQ configuration and check GPIO EMIO. Because the PL side uses 1 LED and 1 key, select an EMIO width of 2 bits in the MIO configuration. When the configuration is finished, click OK. (The project folder contains the IP core configuration; refer to [section 1.1.5 of the bare-metal ARM chapter](#ch1-s1-5) to build the project quickly.)

    []{#p124}

    ![](<RK_15EG_Vitis.assets/p124_img1.png>){width=80%}

2.  Right-click the GPIO\_0 port that has appeared and select Make External to bring out the port signals.

    ![](<RK_15EG_Vitis.assets/p124_img2.jpg>){width=84%}

3.  Click the pin and change its name to EMIO; you can also choose a name to suit your needs. Save the design.

    ![](<RK_15EG_Vitis.assets/p124_img3.png>){width=92%}


4.  []{#p125}Right-click xx.bd and select Generate Output Products to generate the output files.

    ![](<RK_15EG_Vitis.assets/p125_img1.png>){width=60%}

5.  When this has finished, the top-level file is updated with the new pins, which must now be assigned.

    ![](<RK_15EG_Vitis.assets/p125_img2.jpg>){width=92%}

6.  Constrain the PL pins as shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p125_img3.png>){width=70%}


7.  []{#p126}Assign the pins as shown in the figure below and save, then generate the bit file.

    ![](<RK_15EG_Vitis.assets/p126_img1.png>){width=92%}

8.  Although no PL-side logic is used, PL-side pins are used, so "Include bitstream" must be selected when exporting the hardware.

    ![](<RK_15EG_Vitis.assets/p126_img2.png>){width=92%}

## 12.3 Vitis Program Development {#ch12-s3}

### 12.3.1 Lighting a PL-Side LED through the EMIO {#ch12-s3-1}

1.  Open the Vitis software and create a project named emio\_led.

    ![](<RK_15EG_Vitis.assets/p126_img3.png>){width=50%}

2.  The code is similar to lighting an LED through the PS-side MIO. Because the MIO are numbered 0~77, the EMIO numbers start from 78. Only the following modification is needed:

    []{#p127}

    ![](<RK_15EG_Vitis.assets/p127_img1.png>){width=62%}

3.  Compile and download.

    ![](<RK_15EG_Vitis.assets/p127_img2.jpg>){width=71%}

    You can then see the PL-side LED blink.

### 12.3.2 PL-Side Key Interrupt through the EMIO {#ch12-s3-2}

1.  Create a project named emio\_key with the hello world template, copy in the program of the example, save and compile.

    ![](<RK_15EG_Vitis.assets/p127_img3.png>){width=55%}


2.  []{#p128}Port the MIO key interrupt program from the chapter "[Using the PS-Side MIO](#ch3)", and change the key number to 79 and the LED number to 78.

    ![](<RK_15EG_Vitis.assets/p128_img1.png>){width=81%}

3.  Compile and download the program.

    ![](<RK_15EG_Vitis.assets/p128_img2.jpg>){width=92%}

    Observe the result: pressing the PL-side key PL\_KEY turns the PL-side LED PL\_LED on and off.

## 12.4 Making the Program Persistent {#ch12-s4}

We have already described how to generate a persistent program when there is no FPGA configuration file (for details refer to the chapter "[Hands-on with ARM: Bare-Metal 'Hello World' Output](#ch1)"). In this chapter an FPGA configuration file is generated, so here we demonstrate how to generate the persistent program in this case. As before, just right-click system and choose Build Project.

![](<RK_15EG_Vitis.assets/p128_img3.png>){width=58%}

The software automatically adds three files: the first is the boot program fsbl.elf, the second is the FPGA bitstream, and the third is the application program xx.elf. The download method is the same as the one described in Chapter 1 and is not repeated here.

[]{#p129}

## 12.5 Using the UART through the EMIO {#ch12-s5}

Besides the GPIO, many other PS-side interfaces on MIO can be connected to the PL side through the EMIO. The development board, for example, has a UART connected on the PL side, which can be connected in this way. In the configuration, set UART1 to EMIO.

![](<RK_15EG_Vitis.assets/p129_img1.png>){width=90%}

Bring out the pins.

![](<RK_15EG_Vitis.assets/p129_img2.jpg>){width=69%}

![](<RK_15EG_Vitis.assets/p129_img3.png>){width=64%}

[]{#p130}

Assign the pins according to the schematic and recompile.

![](<RK_15EG_Vitis.assets/p130_img1.png>){width=92%}

The usage is the same as for uart 0, except that if you want to print information through uart 1, uart 1 must be set in the BSP.

![](<RK_15EG_Vitis.assets/p130_img2.jpg>){width=92%}

The base address of UART 0 in the code must then be changed to the base address of UART 1. The modified part is shown in the figure below:

![](<RK_15EG_Vitis.assets/p130_img3.png>){width=92%}

The experiment result is as follows:

![](<RK_15EG_Vitis.assets/p130_img4.png>){width=92%}

## 12.6 Common Pin Assignment Errors {#ch12-s6}

1.  In the block design shown below, for example, the pins of the GPIO modules are named leds and keys. Many people take it for granted that the pins are assigned under these names in the XDC.

    []{#p131}

    ![](<RK_15EG_Vitis.assets/p131_img1.jpg>){width=78%}

    If you open the top-level file, you will find that the pin names are different. Be sure to check carefully; the pin names in the top-level file are the ones that count.

    ![](<RK_15EG_Vitis.assets/p131_img2.jpg>){width=73%}

    Otherwise the following unassigned-pin errors occur.

    ![](<RK_15EG_Vitis.assets/p131_img3.jpg>){width=92%}


2.  []{#p132}If you write the XDC file by hand, be sure to pay attention to the spaces; this is also a very common error.

    ![](<RK_15EG_Vitis.assets/p132_img1.jpg>){width=92%}

## 12.7 Chapter Summary {#ch12-s7}

This chapter went further into the use of the PS-side EMIO. Although the EMIO is connected to PL-side pins, its usage in Vitis is the same. This example also shows that as soon as the PL side is involved, a bitstream must be generated, even though almost no logic is created.

[]{#p133}

# Chapter 13. Using the PL-Side AXI GPIO {#ch13}

Some people may ask why we are talking about GPIO and LEDs yet again and find it too tedious. But GPIO is a basic operation of ZYNQ, and this tutorial tries to share all the methods with you: the PS-side MIO and EMIO, the PL-side axi gpio, both input and output, and the basic operation of PS and PL together. We therefore hope that you will study it patiently.

We have already used the PS-side EMIO to light a PL-side LED, but without any interaction with the PL side. This chapter introduces another control method: in ZYNQ, the AXI GPIO can be used to control the PL-side LED over the AXI bus. The use of the PL-side key is also introduced.

The biggest question when using zynq is how to use the PS and the PL together. Other SOC chips generally have GPIO. This experiment uses an AXI GPIO IP core to let the PS side control the PL-side LED over the AXI bus. The experiment is simple, but it shows us how the PL and the PS are combined.

## 13.1 Principle {#ch13-s1}

An AXI GPIO module has two GPIOs, GPIO and GPIO2, i.e. channel1 and channel2, which are bidirectional IO. The structure of the AXI GPIO is shown in the figure below.

![](<RK_15EG_Vitis.assets/p133_img1.jpg>){width=85%}

## 13.2 Vivado Project {#ch13-s2}

1.  Create a new vivado project and load the configuration tcl file saved in Chapter 1 in the bd to configure the ZYNQ minimal system quickly; this method was [described in Chapter 1](#ch1-s1-5).

2.  Add the AXI GPIO IP core.

    []{#p134}

    ![](<RK_15EG_Vitis.assets/p134_img1.png>){width=58%}

3.  Double-click the "axi\_gpio\_0" just added to configure its parameters.

    ![](<RK_15EG_Vitis.assets/p134_img2.png>){width=92%}

4.  Select "All Outputs", because an LED is controlled here and only an output is needed. Enter 1 for "GPIO Width" to control 1 LED, and click OK. If you want to use channel 2, turn on "Enable Dual Channel", which enables GPIO2.

    ![](<RK_15EG_Vitis.assets/p134_img3.png>){width=92%}


5.  []{#p135}Click "Run Connection Automation" to make part of the connections automatically.

    ![](<RK_15EG_Vitis.assets/p135_img1.png>){width=92%}

6.  Select the ports to be connected automatically; select all of them here and click OK.

    ![](<RK_15EG_Vitis.assets/p135_img2.png>){width=82%}

7.  Click "Optimize Routing" to optimize the layout. You can also see that two modules have been added. One is the Processor System Reset module, a synchronous reset module that provides the reset signals within one clock domain. The AXI Interconnect module is the AXI bus interconnect module, used for the cross-connection of AXI modules.

    ![](<RK_15EG_Vitis.assets/p135_img3.png>){width=92%}

    []{#p136}

    In this application we can see that the HPM0\_LPD port of ZYNQ is used. This interface is used to access PL-side data; in most applications it serves to configure the registers of PL-side modules. The optimized layout is shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p136_img1.png>){width=92%}

    The reset signal is provided by the reset output of ZYNQ. It is best to add one reset module for each clock domain; you can search for it by the name shown below the module and add it.

8.  Change the name of the GPIO port to leds.

    ![](<RK_15EG_Vitis.assets/p136_img2.png>){width=45%}

9.  Add another AXI GPIO to connect the PL-side key. Configure the GPIO parameters: all inputs, width 1, interrupt enabled, as shown in the figure below. When the configuration is finished, select automatic connection and change the name to keys. The procedure is the same as for the AXI GPIO output.

    []{#p137}

    ![](<RK_15EG_Vitis.assets/p137_img1.png>){width=92%}

10. Because the interrupt comes from the PL side, the interrupts of the ZYNQ processor must be configured here: set IRQ0\[0-7\] to 1, as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p137_img2.png>){width=62%}


11. []{#p138}Then connect ip2intc\_irpt to pl\_ps\_irq. The connection diagram in the BD is as follows:

    ![](<RK_15EG_Vitis.assets/p138_img1.png>){width=92%}

12. Save the design, right-click xx.bd and choose Generate Output Products.

13. In the generated Verilog file you can see the ports "leds\_tri\_o" and "keys\_tri\_i", to which pins must be assigned. When assigning pins, the pin names in this file are the ones that count.

    ![](<RK_15EG_Vitis.assets/p138_img2.png>){width=48%}

14. Constrain the PL pins as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p138_img3.png>){width=92%}


15. []{#p139}After generating the bit file, select "Include bitstream" when exporting the hardware.

    ![](<RK_15EG_Vitis.assets/p139_img1.png>){width=86%}

This completes the FPGA project.

## 13.3 Vitis Program Development {#ch13-s3}

### 13.3.1 Lighting a PL-Side LED with the AXI GPIO {#ch13-s3-1}

1.  Create a platform; for the procedure refer to the chapter "[PS-Side RTC Interrupt Experiment](#ch2)".

    ![](<RK_15EG_Vitis.assets/p139_img2.png>){width=79%}


2.  []{#p140}If you are not familiar with the AXI GPIO, you can try the examples that come with Vitis. Double-click "system.mss" and find "axi\_gpio\_0". You can click "Documentation" here to view the related documents, which is not demonstrated here. Click "Import Examples".

    ![](<RK_15EG_Vitis.assets/p140_img1.png>){width=80%}

3.  The dialog box that pops up contains several examples, and their names give a rough idea of what they do. Select the first one here, "xgpio\_example".

    ![](<RK_15EG_Vitis.assets/p140_img2.png>){width=71%}


4.  []{#p141}You can see that the example is quite simple: just a few lines of code complete the operation of the AXI GPIO.

    ![](<RK_15EG_Vitis.assets/p141_img1.png>){width=86%}

    It uses many GPIO-related API functions. You can learn the details from the documentation, or select a function and press "F3" to see its definition. If you still cannot understand how to use the AXI GPIO with this information, you need to brush up on the basics of C.

    These functions are in fact all operating the GPIO registers. The AXI GPIO does not have many registers: mainly the data registers GPIO\_DATA and GPIO2\_DATA of the two channels, the direction control registers GPIO\_TRI and GPIO2\_TRI of the two channels, the global interrupt enable register GIER, the IP interrupt enable register IP IER and the interrupt status register ISR. For their exact functions see pg144, the AXI GPIO document.

    ![](<RK_15EG_Vitis.assets/p141_img2.jpg>){width=74%}

    If you go into the function that sets the GPIO direction, for example, you can see that it writes data to the GPIO\_TRI register of the GPIO and thereby controls the direction. You can study the other functions in the same way.

    ![](<RK_15EG_Vitis.assets/p141_img3.png>){width=85%}


5.  []{#p142}After compiling the example, download the program; you can then see the LED on the development board blink.

### 13.3.2 Lighting a PL-Side LED with Library Functions {#ch13-s3-2}

If you find the API functions provided by Xilinx tedious and inefficient, you can also control the LED by operating the registers directly (sic: despite the heading, this section does not use library functions).

Below, for example, a project named axi\_gpio\_led has been created with the hello world template.

![](<RK_15EG_Vitis.assets/p142_img1.png>){width=73%}

The key code is as follows:

![](<RK_15EG_Vitis.assets/p142_img2.png>){width=60%}

The base address GPIO\_BASEADDR defined in it can be found in xx.xsa, at the path shown in the figure below:

[]{#p143}

![](<RK_15EG_Vitis.assets/p143_img1.png>){width=92%}

Because we enabled only channel 1, the following register addresses are defined:

![](<RK_15EG_Vitis.assets/p143_img2.jpg>){width=92%}

Operating the registers directly in this way is more efficient than calling the Xilinx API functions and also more intuitive, which helps greatly in understanding how the program runs. For large projects, however, this method is more complicated to use. Choose mainly according to your own needs.

When the code is written, compile and download the program; you can see the LED on the development board blink.

[]{#p144}

### 13.3.3 PL-Side Key Interrupt with the AXI GPIO {#ch13-s3-3}

The interrupt in the earlier timer interrupt experiment was an interrupt inside the PS. In this experiment the interrupt comes from the PL. The PS can receive up to 16 interrupt signals from the PL, all triggered by a rising edge or a high level.

1.  As in the previous tutorials, as long as we are not familiar with writing Vitis programs, we try to modify the examples that come with Vitis. Because we created the AXI GPIO IP core for the key in Vivado, we can select the example of AXI GPIO 1, as shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p144_img1.png>){width=83%}

    Then select "xgpio\_intr\_tapp\_example".

    ![](<RK_15EG_Vitis.assets/p144_img2.png>){width=76%}


2.  []{#p145}The macro definitions of the GPIO and of the interrupt ID can then be modified as follows:

    ![](<RK_15EG_Vitis.assets/p145_img1.jpg>){width=92%}

3.  Modify the test delay time so that there is enough time to press the key.

    ![](<RK_15EG_Vitis.assets/p145_img2.jpg>){width=72%}

4.  Compile the project, open the serial-port software and download the program. If the key is not pressed, the serial port displays "No button pressed."; if the "PL\_KEY" key is pressed, it displays "Successfully ran Gpio Interrupt Tapp Example". The serial-port display is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p145_img3.png>){width=92%}

## 13.4 Experiment Summary {#ch13-s4}

This experiment showed that the PS can control the PL over the AXI bus, but it hardly shows the advantage of ZYNQ, because an LED can be controlled easily by either an ARM or an FPGA. But what if the LED is replaced by serial ports? For applications such as controlling 100 channels of serial communication or 8 channels of Ethernet, no other SOC can do the job; only ZYNQ can. This is where ZYNQ differs from an ordinary SOC.

[]{#p146}

The PL side can send interrupt signals to the PS, which improves the efficiency of data exchange between the PL and the PS. Interrupt handling is needed in applications with large amounts of data and low latency.

With this chapter we have finished explaining how to use the PS-side MIO and EMIO and the PL-side GPIO of ZYNQ, including input, output and interrupt handling. These are the most basic operations; you should still think them over carefully and understand them clearly.

## 13.5 Useful Tips {#ch13-s5}

1.  When the design is finished, you can see in the Address Editor that address space has been assigned to the AXI peripherals. The offset address and the size of the space can be modified.

    ![](<RK_15EG_Vitis.assets/p146_img1.jpg>){width=92%}

2.  There are restrictions on modifying the offset address, however. For details refer to the System Addresses chapter of UG585 (sic: for this device, UG1085). The AXI peripheral is connected to the M\_AXI\_GP0 port (sic: M\_AXI\_HPM0\_LPD, see the table below), and the address can be modified within the address space 8000\_0000 to 9FFF\_FFFF.

    ![](<RK_15EG_Vitis.assets/p146_img2.jpg>){width=87%}

3.  When you use a module, you need its documentation to help with development. How do you find these documents? For a XILINX IP, for example, open the configuration of the module, click Documentation in the upper left corner, then click Product Guide. If DocNav was installed together with Vivado, it opens and shows the document.

    []{#p147}

    ![](<RK_15EG_Vitis.assets/p147_img1.png>){width=80%}

    ![](<RK_15EG_Vitis.assets/p147_img2.jpg>){width=92%}

    This function requires the computer to be connected to the Internet; DocNav loads the document from the website. You can click the download button to download it locally. Another method is to search the Xilinx website by the name of the module and download the documentation (the page may change).

    []{#p148}

    ![](<RK_15EG_Vitis.assets/p148_img1.png>){width=92%}

[]{#p149}

# Chapter 14. PL-Side RS485 Test {#ch14}

This chapter describes a read/write loopback test of the two PL-side RS485 interfaces.

## 14.1 Vivado Project {#ch14-s1}

1.  Create a new vivado project and load the configuration tcl file saved in Chapter 1 in the bd to configure the ZYNQ minimal system quickly; this method was [described in Chapter 1](#ch1-s1-5). Then turn on the ZYNQ interrupt.

    ![](<RK_15EG_Vitis.assets/p149_img1.png>){width=71%}

2.  Add an AXI GPIO module and configure it as an output with a width of 1, for DE control of the first RS485 channel.

    ![](<RK_15EG_Vitis.assets/p149_img2.png>){width=80%}


3.  []{#p150}Add a UART16550 module, used as the data port of the second RS485 channel (sic: presumably the first channel; the second one is configured in step 11).

    ![](<RK_15EG_Vitis.assets/p150_img1.png>){width=92%}

4.  Run the automatic connection.

    ![](<RK_15EG_Vitis.assets/p150_img2.png>){width=92%}

    ![](<RK_15EG_Vitis.assets/p150_img3.png>){width=92%}

5.  Delete the UART pin and expand the UART interface.

    []{#p151}

    ![](<RK_15EG_Vitis.assets/p151_img1.jpg>){width=77%}

6.  Add a constant module and set its width to 1 and its value to 1, i.e. a constant.

    ![](<RK_15EG_Vitis.assets/p151_img2.png>){width=68%}

7.  Connect the ctsn and rin signals.

    ![](<RK_15EG_Vitis.assets/p151_img3.png>){width=51%}


8.  []{#p152}Add another constant module and set its value to 0.

    ![](<RK_15EG_Vitis.assets/p152_img1.png>){width=92%}

9.  Connect the freeze, dcdn and dsrn signals.

    ![](<RK_15EG_Vitis.assets/p152_img2.png>){width=85%}

10. Bring out sin and sout as pins.

    []{#p153}

    ![](<RK_15EG_Vitis.assets/p153_img1.jpg>){width=79%}

11. Configure the second 485 interface in the same way.

12. Add a concat module and connect the two interrupts to pl\_ps\_irq0.

    ![](<RK_15EG_Vitis.assets/p153_img2.jpg>){width=92%}

13. Run the automatic connection and modify the pin names.

    []{#p154}

    ![](<RK_15EG_Vitis.assets/p154_img1.png>){width=92%}

14. Assign the pins and generate the bitstream, then export the hardware platform information.

## 14.2 Vitis Program Development {#ch14-s2}

1.  Create the Vitis project rs485. This experiment is modified from the example projects of the UART and UART16550 modules. The program flow is: initialize the RS485 DE and the UART → set RS485 0 to transmit and RS485 1 to receive, send 16 bytes of data and compare the data after reception ![](<RK_15EG_Vitis.assets/p154_img2.png>){width=1%}→ reverse: set RS485 1 to transmit and RS485 0 to receive, send 16 bytes of data and compare the data after reception ![](<RK_15EG_Vitis.assets/p154_img3.png>){width=1%}→ end of program.

    ![](<RK_15EG_Vitis.assets/p154_img4.png>){width=78%}

2.  PL-side GPIO settings.

    []{#p155}

    ![](<RK_15EG_Vitis.assets/p155_img1.png>){width=52%}

3.  The UART initialization sets a baud rate of 115200, 8 bits, no parity bit and 1 stop bit.

    ![](<RK_15EG_Vitis.assets/p155_img2.png>){width=52%}

4.  The loopback function first sets RS485\_0 as output and RS485\_1 as input. After that, it waits 1 ms before sending data, because there is a switching delay.

    ![](<RK_15EG_Vitis.assets/p155_img3.png>){width=65%}


5.  []{#p156}After the test, the direction is switched: RS485\_0 is set as input and RS485\_1 as output, and data is sent again.

    ![](<RK_15EG_Vitis.assets/p156_img1.png>){width=87%}

## 14.3 Test on the Board {#ch14-s3}

1.  Use Dupont wires to connect A1 to A2 and B1 to B2 as follows:

    ![](<RK_15EG_Vitis.assets/p156_img2.jpg>){width=85%}

2.  Compile and download the program, and open the serial-port assistant. The result is as follows:

    []{#p157}

    ![](<RK_15EG_Vitis.assets/p157_img1.png>){width=92%}

## 14.4 Chapter Summary {#ch14-s4}

This chapter introduced a loopback test using the two RS485 channels on the board. You can extend the functions on this basis and carry out further tests.

[]{#p158}

# Chapter 15. Custom IP Experiment {#ch15}

Xilinx officially provides many IP cores, which can be viewed in the IP Catalog of Vivado. When building their own systems, users cannot rely only on the free official Xilinx IP cores; very often they need to create their own user IP cores. Creating your own IP core has many advantages: customization of the system design; design reuse, where a license can be added to the IP core so that it can be offered to others for a fee; and simplified system design with shorter design time. The most common way of designing an IP core for a ZYNQ system is to connect the PS and the IP core in the PL part over the AXI bus. This experiment shows how to build an AXI-bus IP core in Vivado. The IP core generates a PWM signal, which is used to control an LED on the development board to produce a breathing-light effect.

## 15.1 Introduction to PWM {#ch15-s1}

We often use PWM to control LEDs, buzzers and so on; the brightness of an LED is adjusted by adjusting the duty cycle of the pulses. A PWM module was used in the FPGA tutorial. It needs 2 parameters, "period" and "duty", to control the frequency and the duty cycle. "period" is the step value, i.e. the value added to the counter in each cycle. Duty is the value of the duty cycle. We need to design some registers to control these parameters. The AXI bus is used for this: the PS reads and writes the registers over the AXI bus.

![](<RK_15EG_Vitis.assets/p158_img1.png>){width=92%}

## 15.2 Vivado Project {#ch15-s2}

Save the "ps\_hello" project as a project named "custom\_pwm\_ip".

### 15.2.1 Creating the Custom IP {#ch15-s2-1}

1.  Click the menu "Tools → Create and Package New IP...".

    ![](<RK_15EG_Vitis.assets/p158_img2.png>){width=92%}


2.  []{#p159}Click "Next".

    ![](<RK_15EG_Vitis.assets/p159_img1.png>){width=92%}

3.  Select the creation of a new AXI4 peripheral, then click "Next".

    ![](<RK_15EG_Vitis.assets/p159_img2.png>){width=92%}

4.  Enter "ax\_pwm" as the name and "rk\_pwm\_modle" as the description, then choose a suitable location for the IP.

    []{#p160}

    ![](<RK_15EG_Vitis.assets/p160_img1.png>){width=92%}

5.  The parameters below specify the interface type, the number of registers and so on. No modification is needed here: use an AXI Lite Slave interface with 4 registers.

    ![](<RK_15EG_Vitis.assets/p160_img2.png>){width=92%}

6.  Click "Finish" to complete the creation of the IP.

    []{#p161}

    ![](<RK_15EG_Vitis.assets/p161_img1.png>){width=92%}

7.  The IP just created can be seen in the "IP Catalog".

    ![](<RK_15EG_Vitis.assets/p161_img2.png>){width=92%}

8.  At this point the IP has only simple register read/write functions, and we need to modify it. Select the IP, right-click and choose "Edit in IP Packager".

    ![](<RK_15EG_Vitis.assets/p161_img3.jpg>){width=46%}


9.  []{#p162}A dialog box pops up in which the project name and path can be entered. Keep the defaults here and click "OK".

    ![](<RK_15EG_Vitis.assets/p162_img1.png>){width=53%}

10. Vivado opens a new project.

    ![](<RK_15EG_Vitis.assets/p162_img2.png>){width=72%}

11. Add the core code of the PWM function. When adding the code, select the option to copy the code into the IP directory.

    ![](<RK_15EG_Vitis.assets/p162_img3.png>){width=75%}


12. []{#p163}Modify "ax\_pwm\_v1\_0.v" and add a pwm output port.

    ![](<RK_15EG_Vitis.assets/p163_img1.jpg>){width=92%}

13. Modify "ax\_pwm\_v1\_0.v": in the instantiation of "ax\_pwm\_V1\_0\_S00\_AXI", add the connection of the pwm port.

    ![](<RK_15EG_Vitis.assets/p163_img2.jpg>){width=92%}

14. Modify the file "ax\_pwm\_v1\_0\_s00\_AXI.v" and add the pwm port. This file is the core code that implements the AXI4 Lite Slave.

    ![](<RK_15EG_Vitis.assets/p163_img3.jpg>){width=92%}

15. Modify the file "ax\_pwm\_v1\_0\_s00\_AXI.v": instantiate the pwm core function code and use the registers slv\_reg0 and slv\_reg1 to control the parameters of the pwm module.

    []{#p164}

    ![](<RK_15EG_Vitis.assets/p164_img1.png>){width=92%}

16. Double-click the file "component.xml".

    ![](<RK_15EG_Vitis.assets/p164_img2.jpg>){width=92%}

17. In "File Groups", click "Merge changes from File Groups Wizard".

    ![](<RK_15EG_Vitis.assets/p164_img3.jpg>){width=92%}

18. In "Customization Parameters", click "Merge changes from Customization Parameters Wizard".

    []{#p165}

    ![](<RK_15EG_Vitis.assets/p165_img1.jpg>){width=92%}

19. Click "Re-Package IP" to complete the modification of the IP.

    ![](<RK_15EG_Vitis.assets/p165_img2.png>){width=79%}

20. After the IP has been packaged, the Make File generated with the IP must be modified. Open the drivers folder under the path where the IP is saved, open the folder inside it and then the src folder; the Make File is there.

    ![](<RK_15EG_Vitis.assets/p165_img3.png>){width=84%}

    []{#p166}

    ![](<RK_15EG_Vitis.assets/p166_img1.png>){width=92%}

21. The unmodified file is shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p166_img2.png>){width=92%}

    Copy the following content and use it to replace the Make File:

    ```makefile
    DRIVER_LIB_VERSION = 1.0
    COMPILER=
    ARCHIVER=
    CP=cp
    COMPILER_FLAGS=
    EXTRA_COMPILER_FLAGS=
    LIB=libxil.a

    CC_FLAGS = $(COMPILER_FLAGS)
    ECC_FLAGS = $(EXTRA_COMPILER_FLAGS)

    RELEASEDIR=../../../lib/
    INCLUDEDIR=../../../include/
    INCLUDES=-I./. -I$(INCLUDEDIR)

    SRCFILES:=$(wildcard *.c)

    OBJECTS = $(addprefix $(RELEASEDIR), $(addsuffix .o, $(basename $(wildcard *.c))))

    libs: $(OBJECTS)

    DEPFILES := $(SRCFILES:%.c=$(RELEASEDIR)%.d)

    include $(wildcard $(DEPFILES))

    include $(wildcard ../../../../dep.mk)

    $(RELEASEDIR)%.o: %.c
    	${COMPILER} $(CC_FLAGS) $(ECC_FLAGS) $(INCLUDES) $(DEPENDENCY_FLAGS) $< -o $@

    .PHONY: include
    include: $(addprefix $(INCLUDEDIR),$(wildcard *.h))

    $(INCLUDEDIR)%.h: %.h
    	$(CP) $< $@

    clean:
    	rm -rf ${OBJECTS}
    	rm -rf $(DEPFILES)
    ```

    []{#p167}

    *Translator's note: the indented command lines of a makefile must begin with a tab character, not with spaces. Check this after copying the text.*

    After this modification the project can be compiled normally in Vitis and the program can be downloaded.

[]{#p168}

### 15.2.2 Adding the Custom IP to the Project {#ch15-s2-2}

1.  Search for "pwm" and add "ax\_pwm\_v1.0".

    ![](<RK_15EG_Vitis.assets/p168_img1.png>){width=72%}

2.  Click "Run Connection Automation".

    ![](<RK_15EG_Vitis.assets/p168_img2.jpg>){width=69%}

3.  Bring out the pwm port.

    ![](<RK_15EG_Vitis.assets/p168_img3.jpg>){width=55%}

    []{#p169}

    ![](<RK_15EG_Vitis.assets/p169_img1.png>){width=92%}

4.  Save the design and run Generate Output Products.

    ![](<RK_15EG_Vitis.assets/p169_img2.jpg>){width=92%}

5.  Add constraints that assign the output port pwm\_0 to the PL LED to make a breathing light. Compile to generate the bit file and export the hardware.

[]{#p170}

## 15.3 Vitis Program Development {#ch15-s3}

1.  Start Vitis, create a new APP and select the "Hello World" template.

    ![](<RK_15EG_Vitis.assets/p170_img1.png>){width=49%}

2.  Find the file "xparameters.h" in the bsp. This is a very important file: the register base address of the custom IP can be found in it.

    ![](<RK_15EG_Vitis.assets/p170_img2.png>){width=66%}

3.  With the register read/write macros and the base address of the custom IP, we can start writing code to test the custom IP. First we write the register AX\_PWM\_S00\_AXI\_SLV\_REG0\_OFFSET to control the PWM output frequency; then we write the register AX\_PWM\_S00\_AXI\_SLV\_REG1\_OFFSET to control the duty cycle of the PWM output.

    ![](<RK_15EG_Vitis.assets/p170_img3.png>){width=82%}


4.  []{#p171}When the code runs, we can see the breathing-light effect on the PL LED.

5.  Let us look at the registers through debug.

    ![](<RK_15EG_Vitis.assets/p171_img1.jpg>){width=66%}

6.  In the debug state, press "F6" to run step by step.

    ![](<RK_15EG_Vitis.assets/p171_img2.png>){width=85%}

7.  The "Memory" window can be opened through the menu.

    ![](<RK_15EG_Vitis.assets/p171_img3.jpg>){width=88%}


8.  []{#p172}Add a monitored address, "0x80000000".

    ![](<RK_15EG_Vitis.assets/p172_img1.jpg>){width=60%}

9.  Run step by step and observe the changes.

    ![](<RK_15EG_Vitis.assets/p172_img2.png>){width=83%}

[]{#p173}

## 15.4 Experiment Summary {#ch15-s4}

In this experiment we learned more Vitis debugging techniques and mastered the core of ARM + FPGA development: the data exchange between the ARM and the FPGA.

[]{#p174}

# Chapter 16. Using Dual-Core AMP {#ch16}

The previous examples all used a single CPU core. In some cases, such as multitasking or parallel processing, two CPU cores are needed. This chapter briefly introduces how to use two cores and implements the following functions:

1. CPU 0 implements the PS-side key interrupt, turns the PS-side LED on and off, and sends a software interrupt to CPU 1 so that CPU 1 prints a string located in the memory space of CPU 0
2. CPU 1 implements the PL-side key interrupt, turns the PL-side LED on and off, and sends a software interrupt to CPU 0 so that CPU 0 prints a string located in the memory space of CPU 1
3. Division of the memory space and use of the shared memory space
4. Booting from Flash with the FSBL

For the Vivado project, refer to the chapter "[Using the PL-Side AXI GPIO](#ch13)".

## 16.1 Vitis Program Development {#ch16-s1}

### 16.1.1 Creating the CPU 0 Vitis Project {#ch16-s1-1}

1.  Create a new project. Make sure to select ps7\_cortexa53\_0 (sic: psu\_cortexa53\_0 in the screenshot) as the CPU, i.e. CPU0.

    ![](<RK_15EG_Vitis.assets/p174_img1.jpg>){width=74%}

2.  The code has been prepared for you: cpu0\_app.c and share.h. share.h contains the shared memory structure, which is described later.

    ![](<RK_15EG_Vitis.assets/p174_img2.png>){width=60%}


3.  []{#p175}Set the access space of CPU0 in lscript.ld. psu\_ddr\_0\_MEM\_0, for example, is 2GByte, and the space of CPU0 is set to one half of it. You can of course also modify this as needed.

    ![](<RK_15EG_Vitis.assets/p175_img1.png>){width=79%}

    ![](<RK_15EG_Vitis.assets/p175_img2.png>){width=92%}

### 16.1.2 Creating the CPU 1 Vitis Project {#ch16-s1-2}

1.  Before creating the APP project of CPU1, we can first create a Domain based on CPU1, i.e. what is called a BSP. Click "+" in platform.spr.

    ![](<RK_15EG_Vitis.assets/p175_img3.png>){width=92%}

2.  Fill in the name and select ps7\_cortexa9\_1 (sic: psu\_cortexa53\_1 in the screenshot) as the Processor, i.e. CPU1, then click OK.

    []{#p176}

    ![](<RK_15EG_Vitis.assets/p176_img1.png>){width=92%}

3.  When creating the CPU1 project, select CPU1.

    ![](<RK_15EG_Vitis.assets/p176_img2.jpg>){width=92%}

4.  The code has been prepared here as well: cpu1\_app.c and share.h.

    ![](<RK_15EG_Vitis.assets/p176_img3.png>){width=64%}


5.  []{#p177}Set the memory space of CPU1. Take care that it does not overlap with CPU0. The space 0x3FF00000~0x3FFFFFFF in between is reserved for the shared memory.

    ![](<RK_15EG_Vitis.assets/p177_img1.png>){width=92%}

Compile the APP projects of CPU 0 and CPU 1.

### 16.1.3 Introduction to the CPU 0 Program {#ch16-s1-3}

The software interrupts use IDs 1 and 2.

![](<RK_15EG_Vitis.assets/p177_img2.png>){width=41%}

Interrupt ID 1 is connected to the software interrupt service function.

![](<RK_15EG_Vitis.assets/p177_img3.png>){width=92%}

In the while loop, the address and length of the character array are assigned to the shared structure. A word about the shared memory structure: share.h defines the structure ShareMem, which is used to pass information in the shared memory.

![](<RK_15EG_Vitis.assets/p177_img4.png>){width=92%}

The two cores also agree on a shared address, so that parameters can be passed.

![](<RK_15EG_Vitis.assets/p177_img5.png>){width=45%}

The while loop checks for the software interrupt from CPU1 and prints the string located in the memory space of CPU1.

[]{#p178}

![](<RK_15EG_Vitis.assets/p178_img1.png>){width=84%}

### 16.1.4 Introduction to the CPU 1 Program {#ch16-s1-4}

The CPU1 program likewise has a character array; Cpu0Data points to the address of the string in the memory space of CPU0.

![](<RK_15EG_Vitis.assets/p178_img2.png>){width=67%}

In the PLGpioSetup function, the key interrupt ID must be bound to CPU1. The other parts are similar to CPU0 and are not described again.

![](<RK_15EG_Vitis.assets/p178_img3.png>){width=92%}

## 16.2 Test on the Board {#ch16-s2}

1.  For the download, make sure to enter Run Configurations.

    ![](<RK_15EG_Vitis.assets/p178_img4.jpg>){width=87%}


2.  []{#p179}Double-click Single Application Debug.

    ![](<RK_15EG_Vitis.assets/p179_img1.png>){width=92%}

3.  Check CPU1, keep the other defaults and click Run.

    ![](<RK_15EG_Vitis.assets/p179_img2.png>){width=92%}

4.  Open the serial-port software and test CPU0: press the PS-side key to turn on the PS-side LED. This shows that CPU0 is running; at the same time CPU1 receives the software interrupt set by CPU0 and prints the information.

    ![](<RK_15EG_Vitis.assets/p179_img3.png>){width=70%}

5.  Test CPU1: press the PL-side key to turn on the PL-side LED. This shows that CPU1 is running; at the same time CPU0 receives the software interrupt set by CPU1 and prints the information.

    []{#p180}

    ![](<RK_15EG_Vitis.assets/p180_img1.png>){width=92%}

## 16.3 Booting from QSPI Flash {#ch16-s3}

BOOT.BIN is not generated with Build Project as before; we need to configure it. Right-click the system of CPU0 and select Create Boot Image.

![](<RK_15EG_Vitis.assets/p180_img2.jpg>){width=83%}

Click Add to add the elf file of CPU 1.

[]{#p181}

![](<RK_15EG_Vitis.assets/p181_img1.png>){width=63%}

Select the corresponding elf of CPU 1 and select A53 1 as the destination CPU.

![](<RK_15EG_Vitis.assets/p181_img2.png>){width=92%}

The result after adding is as follows. Click Create Image.

[]{#p182}

![](<RK_15EG_Vitis.assets/p182_img1.png>){width=60%}

## 16.4 Chapter Summary {#ch16-s4}

This chapter gave a fairly simple introduction to using two cores on bare metal, the use of interrupts, and the communication between the two cores. The length member of the shared memory structure is not used in this experiment; you can try copying the data of the two cores according to the length and the address.

[]{#p183}

# Chapter 17. Using FreeRTOS on ZYNQ {#ch17}

A large share of those learning ZYNQ are FPGA developers, who are not very good at using Linux. We therefore recommend starting with a real-time operating system or bare metal, which also gives greater flexibility. This chapter explains how to set up a runtime environment for the FreeRTOS real-time operating system; the detailed use of FreeRTOS is not discussed in depth here. The experiment uses FreeRTOS Hello World as the example and makes two LEDs blink continuously at different intervals.

This experiment is based on the project of the chapter "[Using the PL-Side AXI GPIO](#ch13)"; the hardware environment does not need to be modified.

## 17.1 Vitis Program Development {#ch17-s1}

1.  Create a new project as described in the [Hello World chapter](#ch1) and select freertos10\_xilinx as the OS.

    ![](<RK_15EG_Vitis.assets/p183_img1.png>){width=92%}

2.  This experiment uses FreeRTOS Hello World as the example.

    ![](<RK_15EG_Vitis.assets/p183_img2.png>){width=74%}

    The Hello World example creates two tasks, a transmit task and a receive task. The receive task has a higher priority than the transmit task. It also creates a queue: the transmit task sends data to the queue, and the receive task reads the data from the queue and prints it. The example sets up a timer, but the timer has been removed in this experiment so that the transmit and receive tasks keep working all the time.

    ![](<RK_15EG_Vitis.assets/p183_img3.png>){width=92%}


3.  []{#p184}On this basis, tasks that blink the PS-side and PL-side LEDs are added. The PS side blinks at an interval of 100 ms, the PL side at an interval of 1 s.

    ![](<RK_15EG_Vitis.assets/p184_img1.png>){width=62%}

## 17.2 Test on the Board {#ch17-s2}

1.  Make the download settings and download the program.

    ![](<RK_15EG_Vitis.assets/p184_img2.jpg>){width=78%}

2.  Open the serial port; data is being printed continuously.

    []{#p185}

    ![](<RK_15EG_Vitis.assets/p185_img1.png>){width=75%}

3.  At the same time you can see the PS-side and PL-side LEDs on the development board blink, which shows the parallel processing of multiple tasks directly.

## 17.3 Chapter Summary {#ch17-s3}

Compared with the complex Linux, real-time operating systems such as FreeRTOS make development more flexible and more convenient and allow more direct interaction with the underlying FPGA. FreeRTOS itself, however, is also not without difficulty; to use it skilfully you still need plenty of practice on concrete projects.

[]{#p186}

# Chapter 18. Reading and Writing PS-Side DDR Data from the PL {#ch18}

Efficient interaction between the PL and the PS is the top priority in zynq soc development. We often need to send large amounts of data from the PL side to the PS side for processing in real time, or send the processing results of the PS side to the PL side in real time. Normally we would think of using DMA for this, but the various protocols are very troublesome and the flexibility is rather poor. This lesson explains how to read and write the data in the PS-side ddr directly over the AXI bus. It involves the AXI4 protocol, FPGA debugging in vivado and so on.

## 18.1 Vivado Project {#ch18-s1}

The HP ports of the zynq SOC are the High-Performance Ports. As shown in the figure below, there are 4 HP ports in total. The HP ports are AXI Slave devices, and through these 4 HP interfaces we can implement high-bandwidth data exchange.

![](<RK_15EG_Vitis.assets/p186_img1.png>){width=92%}

1.  Based on the "ps\_hello" project, the HP configuration in the vivado interface is shown in the figure below (HP0~HP3). It contains the enable control and the data width selection; widths of 32bit, 64bit or 128bit can be selected. Our experiment enables HP0 configured with a width of 64bit and uses a 150Mhz clock, so the bandwidth of the HP is 150Mhz \* 64bit, which is sufficient for applications such as video processing and ADC data acquisition. AXI HPM0 LPD is not needed; deselect it.

    []{#p187}

    ![](<RK_15EG_Vitis.assets/p187_img1.png>){width=70%}

    Modify the PL-side clock configuration as shown in the figure below:

    ![](<RK_15EG_Vitis.assets/p187_img2.png>){width=92%}

2.  Add a reset module for the reset.

    []{#p188}

    ![](<RK_15EG_Vitis.assets/p188_img1.png>){width=48%}

3.  Right-click in an empty area and select "Create Port".

    ![](<RK_15EG_Vitis.assets/p188_img2.jpg>){width=61%}

    Configure it as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p188_img3.jpg>){width=72%}


4.  []{#p189}Connect the clock and the reset.

    ![](<RK_15EG_Vitis.assets/p189_img1.png>){width=92%}

5.  Select the pins, click Make External to bring out the signals, and modify the pin names.

    ![](<RK_15EG_Vitis.assets/p189_img2.png>){width=92%}

    Then select axi\_hp\_clk as the synchronous clock of the bus.

    ![](<RK_15EG_Vitis.assets/p189_img3.png>){width=69%}

6.  Open the Address Editor. If you find that the addresses have not been assigned, click the button for automatic address assignment.

    ![](<RK_15EG_Vitis.assets/p189_img4.png>){width=92%}

    In the result after the assignment, you can see the address spaces for accessing DDR, QSPI, OCM, PCIE and other peripherals.

    []{#p190}

    ![](<RK_15EG_Vitis.assets/p190_img1.png>){width=92%}

    Save the design and run Generate Output Products again.

7.  Add the hdl files.

    ![](<RK_15EG_Vitis.assets/p190_img2.jpg>){width=92%}

8.  The updated HDL hierarchy:

    ![](<RK_15EG_Vitis.assets/p190_img3.png>){width=68%}

[]{#p191}

## 18.2 PL-Side AXI Master {#ch18-s2}

AXI4 is relatively complex, but SOC developers must master it. For zynq developers, the author recommends being able to make modifications on the basis of existing template code. For the details of the AXI protocol refer to Xilinx UG761 AXI Reference Guide. Here we only take a brief look at it.

AXI4 uses a READY, VALID handshake communication mechanism: before the master and slave modules exchange data, they first perform a handshake on the data and address channels used, according to the operation. The main operation is that the transmitter A waits for the READY signal of the receiver B and then sends the data together with the VALID signal to B. This is a typical handshake mechanism.

![](<RK_15EG_Vitis.assets/p191_img1.png>){width=80%}

The AXI bus is divided into five channels (sic: the list also contains the system signals as a sixth item):

- Read address channel, containing the ARVALID, ARADDR and ARREADY signals;
- Write address channel, containing the AWVALID, AWADDR and AWREADY signals;
- Read data channel, containing the RVALID, RDATA, RREADY and RRESP signals;
- Write data channel, containing the WVALID, WDATA, WSTRB and WREADY signals;
- Write response channel, containing the BVALID, BRESP and BREADY signals;
- System channel, containing the ACLK and ARESETN signals.

ACLK is the axi bus clock and ARESETN is the axi bus reset signal, active low. The read/write data and read/write address signals are all 32bit wide. READY and VALID are the handshake signals of the corresponding channels. The bits of WSTRB that are 1 indicate the valid data bytes of WDATA; the width of WSTRB is 32bit/8=4bit. BRESP and RRESP are the write response signal and the read response signal respectively; both are 2bit wide, 'h0 means success and other values are errors.

The sequence of a read operation is: the master and slave perform the handshake on the read address channel and transfer the address, then perform the handshake on the read data channel and transfer the data read and the response of the read operation. The rising edge of the clock is active. As shown in the figure:

[]{#p192}

![](<RK_15EG_Vitis.assets/p192_img1.jpg>){width=58%}

The sequence of a write operation is: the master and slave perform the handshake on the write address channel and transfer the address, then perform the handshake on the write data channel and transfer the data read (sic: the data to be written), and finally perform the handshake on the write response channel and transfer the write response data. The rising edge of the clock is active. As shown in the figure:

![](<RK_15EG_Vitis.assets/p192_img2.jpg>){width=47%}

When we are not good at writing certain FPGA code, we often have to borrow other people's code or use an IP core. Here the author found the code of an AXI master on github at <https://github.com/aquaxis/IPCORE/tree/master/aq_axi_vdma>. This project is a self-written VDMA and contains a large amount of code that can serve as reference. The author mainly uses the code aq\_axi\_master.v here for AXI master read and write operations. Borrowing other people's code sometimes saves a lot of time, but if you borrow it without understanding it, problems are hard to solve when they occur. For details refer to the code aq\_axi\_master.v, which has been partly modified.

## 18.3 Verifying the DDR Read and Write Data {#ch18-s3}

With the AXI Master read/write interface available, a simple verification module was written. It is used to verify the ddr ip by writing data and then reading it out and comparing it. Pay attention here to the start address and size of the PS-side DDR, and also to whether the unit of the address is byte or word. The address unit of the AXI bus is the byte; the address unit of the test module is the word (a word here is not necessarily 4byte). The file name is mem\_test.v.

[]{#p193}

## 18.4 Debugging Techniques in the vivado Software {#ch18-s4}

The AXI read/write verification module has only one error signal to indicate errors. If there is a data error, we would like more precise information. The quartus II software of altera has the signal tap tool, and the ISE of xilinx has the chipscope tool. These are all embedded logic analyzers and help us a great deal with debugging; debugging in the vivado software is even more convenient. When debug signals are inserted, some information may be optimized away, or signals become hard to recognize because their names have changed. In this case we can add an attribute such as `(*mark_debug="true"*)` in the program code, as for the signals in the figure below:

![](<RK_15EG_Vitis.assets/p193_img1.png>){width=75%}

The exact method of adding them has already been described in the "PL 'Hello World' LED Experiment", which you can refer to. *Translator's note: that experiment is not part of this tutorial.* Also bind the error signal to the PL-side LED in the XDC file.

## 18.5 Vitis Program Development {#ch18-s5}

Create a new vitis project with the hello world template as follows:

![](<RK_15EG_Vitis.assets/p193_img2.png>){width=79%}

After the program is downloaded through vitis, the system is reset and the bit file of the FPGA is downloaded. Then return to the vivado interface and click Program and Debug to connect to the target automatically, as shown in the figure below:

[]{#p194}

![](<RK_15EG_Vitis.assets/p194_img1.jpg>){width=59%}

After the hardware has been connected automatically, you can see the devices connected through JTAG. One of them is hw\_ila\_1, which is our debug device. After selecting it, you can click the yellow triangle button at the top to capture the waveform. If some signals are not displayed, click the "+" button beside the waveform to add them.

![](<RK_15EG_Vitis.assets/p194_img2.jpg>){width=92%}

After clicking to capture the waveform, the result is as shown in the figure below. If error stays low and the read/write states change, reading and writing the DDR data works normally. You can look at the other signals here to observe the data written to the DDR and the data read from the DDR.

![](<RK_15EG_Vitis.assets/p194_img3.png>){width=92%}

[]{#p195}

## 18.6 Chapter Summary {#ch18-s6}

A zynq system is much more complex than a single FPGA or a single ARM and places high demands on the basic knowledge of the developer. This chapter involved the AXI protocol, the interconnect resources of zynq, and the debugging techniques of vivado and Vitis. All of this is only basic knowledge, and the author merely offers a starting point here. You still need to practise a lot and master the techniques through constant practice.

[]{#p196}

# Chapter 19. PS and PL Data Exchange through BRAM {#ch19}

Sometimes the CPU needs to exchange small batches of data with the PL. This can be done through a BRAM module, i.e. Block RAM. In this chapter the PL-side BRAM is read and written through the GP Master interface of Zynq to exchange data with the PL. A custom FPGA program is added in this experiment; it is configured over the AXI4 bus, which tells it when to read and write the BRAM.

The following is the block diagram of this experiment. The CPU reads the BRAM data through the AXI BRAM Controller; the CPU only configures the registers of the custom PL BRAM Controller and does not read or write data through it.

![](<RK_15EG_Vitis.assets/p196_img1.jpg>){width=48%}

## 19.1 Vivado Project {#ch19-s1}

Based on "ps\_hello", save a copy of the project and turn on the ZYNQ interrupt in the configuration.

1.  First add the AXI BRAM Controller module, which the PS side uses to control the BRAM. Double-click it to open the configuration. It is connected to the AXI bus and can be used to read and write the BRAM module. Set the AXI mode to AXI4 and the data width to 32 bits. The memory depth is not set here; it must be set in the Address Editor. Set the number of BRAM ports to 1, for connection to PORTA of the dual-port RAM. Do not enable the ECC function.

    ![](<RK_15EG_Vitis.assets/p196_img2.png>){width=94%}

    The AXI4 bus is byte-addressed, and the BRAM data width is also set to 32 bits. Because both have a data width of 32 bits, 4-byte addressing must be used when mapping to the BRAM address, i.e. the last two bits are removed. The figure below shows the mapping between the BRAM controller and the BRAM.

    []{#p197}

    ![](<RK_15EG_Vitis.assets/p197_img1.png>){width=92%}

2.  Add the BRAM module with the BRAM settings below. Two modes can be selected. In standalone mode, the data width and depth of the RAM can be configured freely. In BRAM Controller mode, the address lines and data ports are 32 bits by default. Because this experiment uses the BRAM controller, select BRAM Controller mode. Select dual-port RAM as the Memory type: one port is connected to the BRAM controller, the other to the PL RAM controller.

    ![](<RK_15EG_Vitis.assets/p197_img2.png>){width=88%}

3.  Add the custom PL RAM controller pl\_ram\_ctrl (sic: pl\_bram\_ctrl below). Its function is very simple: when the start signal is active, it starts reading the data of the BRAM; the data read can be observed with the ILA logic analyzer. When the PL RAM controller has finished reading the BRAM, it starts writing data to the BRAM. When the data has been written, it enables the intr signal, i.e. the interrupt signal, and the CPU can then read the data of the BRAM. Connect the PL controller signals to PORTB of the BRAM. The custom IP is in the ip\_repo folder.

    ![](<RK_15EG_Vitis.assets/p197_img3.png>){width=92%}

    To add a custom IP to the IP library, click IP Catalog, right-click Vivado Repository and click Add Repository.

    []{#p198}

    ![](<RK_15EG_Vitis.assets/p198_img1.jpg>){width=92%}

    Find the folder containing the custom IP and click Select. The Make File in the custom IP must be modified before the IP can be used. The modification method has already been described in the chapter "[Custom IP Experiment](#ch15)"; modify it accordingly.

    ![](<RK_15EG_Vitis.assets/p198_img2.jpg>){width=92%}

    In the window that pops up, select the IP and click OK.

    []{#p199}

    ![](<RK_15EG_Vitis.assets/p199_img1.jpg>){width=62%}

    You can now see the IP just added.

    ![](<RK_15EG_Vitis.assets/p199_img2.png>){width=79%}

4.  Connect BRAM\_PORTA of the AXI BRAM Controller to PORTA of the BRAM, and BRAM\_PORT of pl\_bram\_ctrl to PORTB of the BRAM. Connect the interrupt signal intr of the pl\_bram\_ctrl module to the interrupt port of ZYNQ. Then click automatic connection.

    ![](<RK_15EG_Vitis.assets/p199_img3.jpg>){width=92%}

5.  Select the BRAM address range in the Address Editor. If a 4K space is set, for example, a BRAM space with a depth of 1K can be addressed.

    ![](<RK_15EG_Vitis.assets/p199_img4.png>){width=92%}

6.  Here is another way of adding a logic analyzer: select the BRAM\_PORT bus and the intr interrupt, right-click and select Debug.

    []{#p200}

    ![](<RK_15EG_Vitis.assets/p200_img1.jpg>){width=85%}

7.  You can see that a small bug icon has appeared on the bus. Click Run Connection Automation to connect automatically.

    ![](<RK_15EG_Vitis.assets/p200_img2.png>){width=92%}

    An ILA module is added automatically, with one bus interface and one signal interface.

    []{#p201}

    ![](<RK_15EG_Vitis.assets/p201_img1.png>){width=92%}

Save the design, then click Generate Bitstream to generate the bit file, and export the Hardware information.

## 19.2 Vitis Program Development {#ch19-s2}

The program flow is: enter the start address and length ![](<RK_15EG_Vitis.assets/p201_img2.png>){width=1%}→ the CPU writes the BRAM data through the BRAM controller and notifies the PL controller to read the BRAM data ![](<RK_15EG_Vitis.assets/p201_img3.png>){width=1%}→ after reading, the PL writes data to the same locations, with the initial data given by the CPU → after writing, the write\_end signal is enabled and triggers the GPIO interrupt ![](<RK_15EG_Vitis.assets/p201_img4.png>){width=1%}→ the BRAM data is read in the interrupt and printed.

1.  After entering Vitis, create a new project in Vitis; the program has been prepared. The program is fairly simple. First comes the interrupt setup.

    ![](<RK_15EG_Vitis.assets/p201_img5.png>){width=56%}

2.  In the While statement, the start address and the length must be entered, and then the bram\_write function (sic: bram\_read\_write) is called.

    ![](<RK_15EG_Vitis.assets/p201_img6.png>){width=67%}

3.  The function bram\_read\_write(); first writes data through the BRAM controller, with TEST\_START\_VAL as the initial data value. It then configures the parameters of the PL RAM controller: the length, the start address, the initial data and the start signal. The function also checks whether the test length exceeds the address range of the BRAM controller. If it does, an error is reported and the address and length must be entered again.

    []{#p202}

    ![](<RK_15EG_Vitis.assets/p202_img1.png>){width=81%}

4.  In the interrupt service routine, the data of the BRAM is read through the BRAM controller and printed.

    ![](<RK_15EG_Vitis.assets/p202_img2.png>){width=92%}

## 19.3 Test on the Board {#ch19-s3}

1.  Compile, download to the development board and open the serial-port software.

    []{#p203}

    ![](<RK_15EG_Vitis.assets/p203_img1.png>){width=90%}

2.  Download the program through Run Configurations.

    ![](<RK_15EG_Vitis.assets/p203_img2.jpg>){width=92%}

3.  Open the Hardware Manager of Vivado (joint debugging with the PL side). Set the intr interrupt signal as the trigger signal, select rising-edge triggering and click the start button. You can see that hw\_ila\_1 changes to the Waiting for trigger state.

    []{#p204}

    ![](<RK_15EG_Vitis.assets/p204_img1.png>){width=92%}

4.  Enter the start address in the serial-port software. Because the BRAM address range is 1K, it can be set to 0~1023, and the length can be set to 1~1024. Note that the start address + length must not exceed 1024, because that would be beyond the address space.

    ![](<RK_15EG_Vitis.assets/p204_img2.png>){width=71%}

5.  Open the ILA logic analyzer; you can see that it has been triggered. First the PL controller reads data from the BRAM, then it writes data. Position 1 shows the BRAM data read by the PL, which is exactly the data written by the CPU: 10 values starting from 12. The data written by the PL starts from position 2 in the figure below (the yellow part): 10 values, which agree exactly with the BRAM data read by the CPU in the figure above.

    ![](<RK_15EG_Vitis.assets/p204_img3.png>){width=92%}

6.  The state of the interrupt signal can be seen as well.

    ![](<RK_15EG_Vitis.assets/p204_img4.png>){width=92%}

7.  If the range is exceeded, an error message is printed and valid information must be entered again.

    []{#p205}

    ![](<RK_15EG_Vitis.assets/p205_img1.png>){width=72%}

## 19.4 Chapter Summary {#ch19-s4}

This was the experiment of low-bandwidth data exchange between the PS and the PL through BRAM. The two are interconnected through the GP port and can exchange small batches of data.

The knowledge points are the use of the logic analyzer, the use of interrupts, custom IP and so on.

[]{#p206}

# Chapter 20. MIPI Camera Acquisition and Display {#ch20}

## 20.1 Principle {#ch20-s1}

The MIPI Alliance, i.e. the Mobile Industry Processor Interface alliance, has defined a complete set of interface standards that standardize the interfaces of mobile devices, such as camera and display interfaces. The interface used for camera acquisition is called CSI, and the one used for display is called DSI. Because we are dealing with a camera, we need to study the CSI interface. The CSI interface is in turn divided into the physical layer (D-PHY) and the protocol layer (CSI-2).

### 20.1.1 MIPI Physical Layer (D-PHY) {#ch20-s1-1}

The following is the structure diagram of the physical layer. Dp/Dn is a differential interface. The interface part is divided into LP (low power), which, as the name implies, is the low-power mode, can put the interface into the sleep state or switch states, and has a voltage swing of 1.2V; and HS (high speed), the high-speed interface, which is mainly used for image transfer and has a voltage swing of 200mV. The main role of the D-PHY is to switch between the modes and to convert the data from serial to parallel. For details refer to mipi\_D-PHY\_specification\_v01-00-00.pdf in the project directory.

![](<RK_15EG_Vitis.assets/p206_img1.jpg>){width=59%}

### 20.1.2 MIPI Protocol Layer (CSI-2) {#ch20-s1-2}

The following is the structure diagram of the protocol layer. CSI-2 has to parse the protocol of the parallel data coming from the D-PHY, including adjusting the bit order and parsing the long-packet and short-packet data, in order to extract the image data.

[]{#p207}

![](<RK_15EG_Vitis.assets/p207_img1.png>){width=69%}

Short packets and long packets are very important in the CSI-2 protocol layer. Short packets can be used to indicate the frame start position, line number and so on of the image and serve to synchronize the image. The format is as follows:

![](<RK_15EG_Vitis.assets/p207_img2.jpg>){width=58%}

Long packets are mainly used to transfer the image data and to specify the image format, such as RGB888/RGB565/RAW10, which can be specified through the Data ID. The format is as follows:

[]{#p208}

![](<RK_15EG_Vitis.assets/p208_img1.png>){width=90%}

For the details of MIPI CSI-2, refer to \_MIPI Alliance Specification for Camera Serial Interface 2 (CSI-2).pdf in the project directory.

## 20.2 Vivado Project {#ch20-s2}

The project uses a two-lane MIPI input, and the MIPI camera is configured for RAW10 output. The mipi\_csi2\_rx\_subsystem module parses the protocol and converts the data to an AXIS stream; the bayertoRGB module converts RAW to RGB data. After modules such as Gamma correction, the data enters the VDMA and then the HP port.

![](<RK_15EG_Vitis.assets/p208_img2.png>){width=92%}

1.  First configure the ZYNQ core. The PS generates 100MHz for data transfer.

    []{#p209}

    ![](<RK_15EG_Vitis.assets/p209_img1.png>){width=92%}

    Because a 200M clock generated by the PS is not accurate, the on-board crystal oscillator can be used to generate the reference clock of the MIPI IP module. Add a clock module in the BD by searching for clock, and configure the clock input part as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p209_img2.png>){width=92%}

    Configure the output clock as shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p209_img3.png>){width=92%}

    Scroll down in the clock output page to find the reset pin and the clock lock pin.

    ![](<RK_15EG_Vitis.assets/p209_img4.png>){width=53%}

    []{#p210}

    Configure i2c as EMIO for configuring the camera registers, and set GPIO EMIO to 1 for configuring the camera enable.

    ![](<RK_15EG_Vitis.assets/p210_img1.png>){width=92%}

    Configure the ZYNQ interrupt and the HP port.

    ![](<RK_15EG_Vitis.assets/p210_img2.png>){width=92%}

2.  Add the mipi\_csi2\_rx\_subsystem module, which receives and parses the MIPI data and converts it to an axi-stream interface. The configuration is as follows: select RAW10 as the data format and 2 lanes. Line Rate is configured as 1000Mbps, which is the maximum supported rate; you can also enter a value according to your own needs, in the range 80-2500. Pixels Per Clock is 1 by default, meaning 1 pixel per cycle.

    []{#p211}

    ![](<RK_15EG_Vitis.assets/p211_img1.png>){width=92%}

    For Shared Logic, select "Include Shared Logic in core".

    ![](<RK_15EG_Vitis.assets/p211_img2.png>){width=92%}

    Configure Pin Assignment according to the schematic as follows.

    ![](<RK_15EG_Vitis.assets/p211_img3.png>){width=92%}

3.  Add the Sensor Demosaic module, which converts RAW10 to RGB. The configuration is as follows: the data width is set to 10 and the maximum resolution is 1920\*1080.

    []{#p212}

    ![](<RK_15EG_Vitis.assets/p212_img1.png>){width=92%}

4.  Add the Gamma LUT module for Gamma correction.

    ![](<RK_15EG_Vitis.assets/p212_img2.png>){width=74%}

5.  Add the subset module to adjust the order of the image data, because practice has shown that the order of the RGB data of the image needs adjusting. The content to enter is: `8'b11111111,tdata[19:12],tdata[9:2],tdata[29:22]`.

    []{#p213}

    ![](<RK_15EG_Vitis.assets/p213_img1.png>){width=92%}

6.  Add the VDMA with the following configuration.

    ![](<RK_15EG_Vitis.assets/p213_img2.png>){width=92%}

    ![](<RK_15EG_Vitis.assets/p213_img3.png>){width=92%}

7.  Add an AXI Interconnect module and configure it with 1 master and 1 slave.

    []{#p214}

    ![](<RK_15EG_Vitis.assets/p214_img1.png>){width=92%}

8.  Connect the key signals.

    ![](<RK_15EG_Vitis.assets/p214_img2.png>){width=92%}

9.  Run the automatic connection; the connections are shown in the figure below.

    ![](<RK_15EG_Vitis.assets/p214_img3.png>){width=92%}

10. Add a concat module to connect the interrupts.

    ![](<RK_15EG_Vitis.assets/p214_img4.png>){width=65%}

    ![](<RK_15EG_Vitis.assets/p214_img5.png>){width=92%}


11. []{#p215}Bring out the pins and modify their names.

    ![](<RK_15EG_Vitis.assets/p215_img1.png>){width=59%}

    ![](<RK_15EG_Vitis.assets/p215_img2.png>){width=92%}

12. The hardware is now complete. After assigning the addresses, generate the bitstream and export the hardware information.

    ![](<RK_15EG_Vitis.assets/p215_img3.png>){width=92%}

## 20.3 Vitis Program Development {#ch20-s3}

Note: because the DP display is used, the DP driver must be configured; refer to the earlier chapter "[Using the PS-Side DisplayPort](#ch7)".

The Vitis program is also fairly simple. On the basis of the VDMA, the initialization of the camera and the configuration of the VDMA are added. Before that, the camera must be reset and the I2C initialized.

![](<RK_15EG_Vitis.assets/p215_img4.png>){width=57%}

At the end, the MIPI camera is configured and the VDMA of the camera is started.

[]{#p216}

![](<RK_15EG_Vitis.assets/p216_img1.png>){width=92%}

The program currently supports the configuration of two resolutions, 720p\@60fps and 1080p\@30fps. To change to 1080p, modify the macro definition in config.h and change the value of P1080 to 1.

![](<RK_15EG_Vitis.assets/p216_img2.png>){width=45%}

[]{#p217}

## 20.4 Test on the Board {#ch20-s4}

Pay attention to the direction of the ribbon cable: never connect it the wrong way round!!

![Connecting the camera ribbon cable](<RK_15EG_Vitis.assets/p217_img1.jpg>){width=92%}

![The camera after connection](<RK_15EG_Vitis.assets/p217_img2.jpg>){width=92%}

[]{#p218}

![Connecting the ribbon cable to the board](<RK_15EG_Vitis.assets/p218_img1.jpg>){width=59%}

![The board after connection](<RK_15EG_Vitis.assets/p218_img2.jpg>){width=79%}

After the program is downloaded, the monitor displays the image. The image is as follows:

[]{#p219}

![](<RK_15EG_Vitis.assets/p219_img1.jpg>){width=92%}
