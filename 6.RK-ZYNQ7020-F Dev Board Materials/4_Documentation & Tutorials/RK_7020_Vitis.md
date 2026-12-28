---
title: "RK-ZYNQ7020-F Vitis Development Tutorial"
lang: en
---

```{=typst}
#set figure(numbering: none)
#show raw.where(block: true): it => {
  if it.text.replace("\t", "    ").split("\n").any(l => l.len() >= 79) {
    set text(size: 7.4pt)
    it
  } else { it }
}
```

[]{#p1}

*(Page 1 of the original is the cover page: "RK-ZYNQ7020-F Vitis Development Tutorial". The title is used as the document title above.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date | Description |
|:--|:--|:--|
| V0.1 | 2024.11.30 | Initial release |
| V0.2 | 2026.05.17 | Corrected the description of the custom IP bit width in Chapter 8. |

[]{#p3}
[]{#p4}
[]{#p5}
[]{#p6}
[]{#p7}
[]{#p8}

*(Pages 3–8 of the original hold the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

[]{#p9}

# Chapter 1. Introduction to Vitis {#ch1}

The Vitis software platform is Xilinx's new development software. It is built on a stack-based architecture and plugs seamlessly into standard open-source development systems and build environments. Most importantly, Vitis includes a rich set of standard libraries, so that software developers can automatically adapt and use the Xilinx hardware architecture from their software or algorithm code without in-depth hardware expertise. This chapter mainly introduces what Vitis is, what an embedded system is, the advantages of developing with Vitis, and the Vitis development flow.

## 1.1 What Is Vitis {#ch1-s1}

The predecessor of the Vitis unified software platform is the Xilinx SDK. Starting with Vivado 2019.2, the Xilinx SDK development environment has been integrated into the full-featured, all-in-one Vitis. Apart from small differences in how it is launched, in the software interface and in usage, the Vitis development platform is operated almost exactly like the SDK development platform. With Vitis, embedded systems built around an embedded processor can be developed in C, C++ or Python, and embedded software and accelerated applications can be developed on Xilinx heterogeneous platforms (including FPGAs, SoCs and Versal ACAPs). It provides a unified programming model for accelerating edge, cloud and hybrid computing applications. Vitis can use integration with high-level frameworks to develop in C, C++ or Python through acceleration libraries, or use RTL-based accelerators and low-level runtime APIs for finer-grained control of the implementation. Vitis is an application IDE (integrated development environment) that enables true homogeneous and heterogeneous multiprocessor design, debugging and performance analysis.

The Vitis unified software platform is a new tool that combines all aspects of Xilinx software development in one unified environment. The Vitis software platform supports the Vitis embedded software development flow, for users of the Xilinx Software Development Kit (SDK) who want to move to the next generation of technology, and it also supports the Vitis application acceleration development flow, for software developers who want to use the latest software acceleration features of Xilinx FPGAs.

## 1.2 What Is an Embedded System {#ch1-s2}

Vitis is used for embedded systems built around an embedded processor, so here is a short introduction to what an embedded system is. An embedded system is a computing system optimised for a specific function, performing a single function or only a few functions. Embedded systems form part of larger devices, where they control specific functions within those machines. The predefined functionality of an embedded system is the exact opposite of a GPP (General Purpose Processor). A GPP usually means a personal computer (PC) system, which can handle many different types of work.

A GPP is not designed to perform any particular task. A desktop computer, for example, can be used for a large number of tasks, including document creation and editing, home entertainment, image and video editing, or as an Internet terminal. An embedded system is application-specific, so it can be finely optimised to obtain the characteristics required by its application. These characteristics can be very high performance within a certain range, or low power consumption. A GPP might be able to perform the functions of an embedded system, but it cannot reach the same system performance or the same power requirements. The general programmability of a GPP also brings a cost problem, because a GPP is usually much more expensive than the processors used in embedded systems.

Embedded systems are deployed in a large number of devices across a wide range of fields. Some of the main fields in which embedded systems are used are listed below.

[]{#p10}

![Figure 1-1 Application areas of embedded systems](<RK_7020_Vitis.assets/p10_img1.png>){#fig-1-1 width=76%}

In general, the architecture of an embedded system follows the description in the figure below.

![Figure 1-2 General embedded system architecture](<RK_7020_Vitis.assets/p10_img2.png>){#fig-1-2 width=79%}

Each component in the figure above is defined as follows:

-   Processor: this is the "brain" of the system. It is programmed to execute the specific application of the embedded system.

-   Memory controller: the memory controller manages the reading and writing of data in the main memory of the embedded system. The memory controller sits in a soft core on the chip and implements the interface between the system memory and all other parts.

-   Peripherals: these are the components around the central processing unit. Peripherals can be implemented as separate integrated circuit chips, can be included on the chip together with the processor, or can sit in a region of programmable logic such as an FPGA.

-   System bus: in an embedded system with several buses, the system bus connects the processor, the memory controller and the other high-speed devices. It is therefore the bus with the highest bandwidth in the system.

-   Peripheral bus: the second bus creates two separate parts of the system. It allows two arbiters to control and manage the communication across the two buses, so that devices on the peripheral bus can still communicate with each other even while a high-priority processor-memory session is in progress on the system bus.

## 1.3 Advantages of Developing with Vitis {#ch1-s3}

The systems required in the various fields of real life are very large and complete. They usually contain a main controller, memory, digital signal processing modules and various interface-protocol modules for communicating with the outside world. In FPGA-based system development, implementing such complex systems in a pure hardware description language (Verilog/VHDL) is an enormous amount of work, so systems with more complex functions can be developed by building an embedded system instead. To make embedded system development easier, Xilinx released the Vitis unified software platform.

The Vitis unified software platform lets users automatically adapt and use the Xilinx hardware architecture from their software or algorithm code without in-depth hardware expertise. In addition, the Vitis platform does not restrict users to a proprietary development environment: it can plug into common software development tools and makes use of a rich set of optimised open-source libraries, so that developers can concentrate on algorithm development. Vitis is independent of the Vivado Design Suite, which continues to support users who want to program with hardware code. However, Vitis can also raise developer productivity by packaging hardware modules as software-callable functions.

## 1.4 Vitis Development Flow {#ch1-s4}

Embedded design development with Vitis consists of two parts: hardware design and software design. Hardware design uses the Vivado suite to develop the peripheral logic, which is no different from traditional FPGA development; the advantage of ZYNQ is the combination of FPGA and ARM, which exchange data over the AXI bus inside the same chip. Software design uses the Vitis unified software platform provided by Xilinx.

In Vivado, the embedded processing system is built in a Block Design, and an XSA (Xilinx Shell Archive) file containing the hardware information is then generated. The XSA file is used to build the hardware platform in the Vitis software, where the software is designed and debugged. The figure below shows the embedded system development flow of the Vitis unified platform:

[]{#p11}

![Figure 1-3 Embedded system development flow chart](<RK_7020_Vitis.assets/p11_img1.png>){#fig-1-3 width=92%}

As shown in the figure above, the Vitis development flow can be roughly divided into 6 steps. Steps 1 to 4 are the hardware design part, carried out in the Vivado software; this part of the development is exactly the same as the FPGA development flow. Step 5 is the software design part, carried out in the Vitis software; step 6 is functional verification. More complex programs also involve debugging, which is likewise done in Vitis. The details of each step are described in the example chapters that follow.

[]{#p12}

# Chapter 2. Hands-on with ARM: Bare-Metal "Hello World" Output {#ch2}

The earlier FPGA experiments were all done on the PL side, and as you could see, they were no different from the ordinary FPGA development flow. The main advantage of ZYNQ is the sensible combination of FPGA and ARM, which places higher demands on developers. From this chapter on, we start bare-metal development on the ARM, i.e. what we call the PS. In this chapter we use a simple serial-port print to get a first feel for Vivado, Vitis and the features of the PS side.

The earlier experiments were all things an FPGA engineer should do. From this chapter on there is a division of labour: from this chapter on we start bare-metal development on the ARM. The FPGA engineer is responsible for building the Vivado project and providing the hardware to the software developers, and the software developers can then develop applications on that basis. A good division of labour also helps the project move forward. If a software developer wants to do everything alone, it may take a lot of time and effort to learn FPGA knowledge, and switching from a software mindset to a hardware mindset is a rather painful process; if it is purely for learning and there is time, that is another matter. Letting specialists do what they are specialised in is a good choice.

"Hello World!" is the simplest and also the most classic introductory experiment in every programming language. Printing "Hello World" over the serial port is therefore the opening experiment of the ZYNQ embedded system, and also the starting point for stepping into the PS part of ZYNQ. Through this experiment you will learn the development flow of a ZYNQ embedded system and become familiar with building a ZYNQ embedded minimal system.

## 2.1 Introduction to the ZYNQ System {#ch2-s1}

In the Vitis introduction in Chapter 1 we already had a brief look at the development flow of a ZYNQ embedded system. Next, let us look at what a ZYNQ embedded minimal system is. The concept of the ZYNQ embedded minimal system covers the following two aspects:

-   It is the minimum condition for the system to work properly;

-   It is the basis on which other systems are built.

ZYNQ is a system built around an ARM processor, so the minimal system must contain the "ARM Cortex-A9" functional unit. The system needs memory to run, and an external DDR3 chip is generally used, so the DDR3 controller in the PS is needed. Finally, this experiment prints the "Hello Word" (sic: "Hello World") string over the serial port, so the system must contain a UART controller, brought out to a port through MIO. The ZYNQ embedded minimal system of this experiment is therefore as shown in the figure below:

![Figure 2-1 ZYNQ embedded minimal system](<RK_7020_Vitis.assets/p12_img1.png>){#fig-2-1 width=55%}

[]{#p13}

As shown in the figure above, the ARM Cortex-A9 as the core, DDR3 as memory, plus the UART serial port used to transfer information, make up the ZYNQ embedded minimal system. As you can see, this minimal system contains only the PS part of ZYNQ. Below, following the ZYNQ embedded system development flow, we build the minimal system shown in the figure above step by step.

This tutorial mainly covers bare-metal development on the ARM side; there is not much development on the FPGA side, which mainly builds the hardware framework. If the PS and PL sides interact, the PL side can first be simulated, and the data exchange is done only after the PL side is confirmed to be correct; finally the bit file is generated. The FPGA-side file structure is therefore not much different from the one in the FPGA tutorial; it mainly adds a TCL file with which the configured minimal system can be imported quickly. The ARM side mainly contains the Source files, the Bin files and the batch file that flashes the QSPI automatically. The PS-side file structure is therefore as shown in the figure below:

![Figure 2-2 PS-side file structure](<RK_7020_Vitis.assets/p13_img1.png>){#fig-2-2 width=92%}

## 2.2 Creating the Vivado Project {#ch2-s2}

1.  Open Vivado. In the Vivado window, click "Create Project" in the "Quick Start" pane. Then, in the New Vivado Project wizard that pops up, click "Next", as shown in the figure below:

    ![Figure 2-3 Click Create Project](<RK_7020_Vitis.assets/p13_img2.png>){#fig-2-3 width=92%}

    []{#p14}

    ![Figure 2-4 New project wizard](<RK_7020_Vitis.assets/p14_img1.png>){#fig-2-4 width=91%}

2.  The project naming page opens. Set the project name to "Hello\_World"; any path can be used as the project location. Note: **the project name and path may only consist of English letters, digits and underscores, and must not contain Chinese characters, spaces or special characters!**

    ![Figure 2-5 Setting the project information](<RK_7020_Vitis.assets/p14_img2.png>){#fig-2-5 width=92%}

3.  Next, select "RTL Project". This experiment does not need source or constraint files to be added, so tick "Do not specify sources at this time". With this option ticked, the later steps for adding source and constraint files are skipped; click "Next" to go straight to the part selection page.

    []{#p15}

    ![Figure 2-6 Selecting the project type](<RK_7020_Vitis.assets/p15_img1.png>){#fig-2-6 width=92%}

4.  On the part selection page, the selected part is "XC7Z020CLG484-2".

    ![Figure 2-7 Selecting the FPGA part](<RK_7020_Vitis.assets/p15_img2.png>){#fig-2-7 width=92%}

    There are two ways to select the part: by Parts or by Boards. Here the part is selected under Parts. In the Family field select "Zynq-7000", in the Speed field select "-2", and note that "clg484" must be selected in the Package field. In the part list below, select "xc7z020clg484-2", as shown in [Figure 2-7](#fig-2-7). After selecting it, click "Next".

5.  The project summary page. This is the last step of project creation and shows the project summary. On this page, check the project name, the selected part and the other settings made earlier. If a project setting is wrong, use the Back button to return to the previous steps and set it again. When everything is correct, click "Finish" to complete the project creation.

    []{#p16}

    ![Figure 2-8 Project summary page](<RK_7020_Vitis.assets/p16_img1.png>){#fig-2-8 width=92%}

6.  After the project has been created, the Vivado window looks as shown in the figure below:

    ![Figure 2-9 Vivado window after the project has been created](<RK_7020_Vitis.assets/p16_img2.png>){#fig-2-9 width=92%}

7.  The Vivado Design Suite provides a graphical design tool, the IP Integrator, in which all kinds of functional modules (IP) can be inserted very easily. It supports intelligent automatic connection of key IP interfaces, one-click IP subsystem generation, real-time DRC and other features, so complex systems can be assembled quickly and the design flow is accelerated.

    []{#p17}

    ![Figure 2-10 Create Block Design](<RK_7020_Vitis.assets/p17_img1.png>){#fig-2-10 width=88%}

    Here is a short explanation of the three options in the dialog above; Xilinx's original description can also be viewed by clicking the question-mark button at the bottom left of the dialog.

    Design name: specifies the name of the block design to be created.

    Directory: specifies where the created block design files are stored. This can be inside the local project path or a location outside the current project; by default it is generally the local project path.

    Specify source set: adds the new block design to the design sources set, the default simulation sources set or a new simulation sources set. In general, Xilinx recommends creating the block design in the design sources set.

8.  After clicking the "OK" button, the Vivado window looks as shown in the figure below. Note the Diagram window on the right: the whole design will be done graphically in this window.

    ![Figure 2-11 Block Design window](<RK_7020_Vitis.assets/p17_img2.png>){#fig-2-11 width=92%}

    Clicking the plus sign "+" indicated by the arrow in the figure above opens the IP catalog (IP Catalog). It can also be opened with the shortcut Ctrl + I, or by right-clicking an empty spot in the Diagram workspace and selecting "ADD IP".

9.  After the IP catalog opens, type "zynq" in the search field, find and double-click "ZYNQ7 Processing System" to add the ZYNQ7 processing system IP to the design.

    ![Figure 2-12 Adding the ZYNQ7 Processing System IP](<RK_7020_Vitis.assets/p17_img3.png>){#fig-2-12 width=49%}

10. []{#p18}After it has been added, the ZYNQ7 Processing System block appears in the Diagram, as shown in the figure below:

    ![Figure 2-13 ZYNQ7 Processing System IP](<RK_7020_Vitis.assets/p18_img1.png>){#fig-2-13 width=92%}

11. Double-click the added ZYNQ7 Processing System block to open the configuration window of the ZYNQ7 processing system. The left side of the window is the page navigation pane and the right side is the configuration pane, as shown in the figure below:

    ![Figure 2-14 ZYNQ7 processing system configuration window](<RK_7020_Vitis.assets/p18_img2.png>){#fig-2-14 width=92%}

    The Zynq Block Design page shows the various configurable blocks of the Zynq processing system (PS). The grey parts are fixed and the green parts are configurable; configure them according to the actual needs of the project. You can click the configurable blocks (highlighted in green) directly to open the corresponding configuration page, or use the page navigation pane on the left to configure the system.

    The PS-PL Configuration page configures the PS-PL interfaces, including the AXI, HP and ACP bus interfaces. The Peripheral IO Pins page selects the corresponding MIO/EMIO pins for the different I/O peripherals.

    The MIO Configuration page configures the MIO/EMIO pins of the different I/O peripherals in detail, for example the I/O standard.

    The Clock Configuration page configures the PS input clock, the peripheral clocks, and the DDR and CPU clocks.

    []{#p19}

    The DDR Configuration page sets the configuration of the DDR controller. The SMC Timing Calculation page performs the SMC timing calculation. The Interrupts page configures the PS-PL interrupt ports.

### 2.2.1 Configuring the PS Peripherals {#ch2-s2-1}

1.  Take configuring a PS UART peripheral as an example. Before configuring it, the PS bank voltages must be set correctly. The hardware schematic is shown in the figure below:

    ![Figure 2-15 PS bank voltages](<RK_7020_Vitis.assets/p19_img1.png>){#fig-2-15 width=45%}

    The schematic shows that the voltage of Bank 500 is 3.3 V and the voltage of Bank 501 is 1.8 V. Click the Peripheral I/O Pins page and change the voltages of Bank 500 and Bank 501, as shown in the figure below:

    ![Figure 2-16 Changing the PS bank voltages](<RK_7020_Vitis.assets/p19_img2.png>){#fig-2-16 width=92%}

2.  Clicking the Peripheral I/O Pins page opens the I/O pin configuration screen shown in the figure above. The PS connects to external devices mainly through the multiplexed inputs/outputs (Multiplexed Input/Output, MIO). The 54 MIO pins of the PS can be used to connect different peripheral interfaces. For example, MIO10 and MIO11 shown in [Figure 2-17](#fig-2-17) can be configured as the pins of UART 0, or as the pins of I2C0 or CAN0. The configuration finally selected must match the schematic of the development board.

    []{#p20}

    ![Figure 2-17 Configuring the UART of the ZYNQ7 Processing System](<RK_7020_Vitis.assets/p20_img1.png>){#fig-2-17 width=92%}

    [Figure 2-18](#fig-2-18) is part of the development board schematic. It shows that MIO10 and MIO11 of BANK 500 are used as the pins for UART serial communication and are finally connected to the FT2232 USB-to-serial chip.

    ![Figure 2-18 Schematic of the UART part of the PS on the development board](<RK_7020_Vitis.assets/p20_img2.png>){#fig-2-18 width=92%}

    Therefore, to implement serial communication, MIO10 and MIO11 must be configured in the PS as the interface pins of the UART0 module. In [Figure 2-17](#fig-2-17), click UART0 under MIO10 and MIO11; the box turns green, and then these two MIOs also turn green. This indicates that MIO10 and MIO11 have been configured as UART interface pins, connected to the serial port circuit UART0 in the PS.

3.  Click the MIO Configuration page on the left and expand I/O Peripherals \> UART0 on the right to see more detailed pin configuration information. MIO11 serves as the RX pin and MIO10 as the TX pin, as shown in the figure below:

    []{#p21}

    ![Figure 2-19 Detailed pin configuration of UART0](<RK_7020_Vitis.assets/p21_img1.png>){#fig-2-19 width=92%}

4.  After the download, the code has to be programmed into the SD card or into the Flash, so the SD controller peripheral and the Flash peripheral must be enabled. The schematic of the SD card peripheral circuit is shown in the figure below:

    ![Figure 2-20 Schematic of the SD controller part of the PS on the development board](<RK_7020_Vitis.assets/p21_img2.png>){#fig-2-20 width=64%}

    The figure above shows that the SD controller peripheral is on pins MIO 40–45, with an additional control signal on MIO9. Configure SD0 as shown below.

    ![Figure 2-21 SD0 pin configuration](<RK_7020_Vitis.assets/p21_img3.png>){#fig-2-21 width=92%}

5.  Similarly, the Flash schematic is shown in the figure below:

    []{#p22}

    ![Figure 2-22 Schematic of the Flash controller part of the PS on the development board](<RK_7020_Vitis.assets/p22_img1.png>){#fig-2-22 width=68%}

    The figure above shows that the Flash controller peripheral is on pins MIO 0–5. The ZYNQ configuration is as shown in the figure below:

    ![Figure 2-23 Detailed pin configuration of the Flash peripheral](<RK_7020_Vitis.assets/p22_img2.png>){#fig-2-23 width=92%}

6.  Click the PS-PL Configuration page on the left; the baud rate of the UART0 serial port can be set here. Under the General directory, the default baud rate of UART0 is 115200. Other baud rates can be selected from the drop-down list; normally keep the default setting.

    ![Figure 2-24 Selecting the baud rate of UART0](<RK_7020_Vitis.assets/p22_img3.png>){#fig-2-24 width=92%}

7.  Configure the DDR3 controller of the PS. The program runs in DDR3, so DDR3 must be configured. The part number and data width configured here are shown in the figure below: the part is "MT41J256M16 RE-125" and the width is 32 bits. Be sure to confirm this, otherwise the program cannot run or cannot be downloaded to DDR3.

    ![Figure 2-25 Configuring the DDR3 controller of the PS](<RK_7020_Vitis.assets/p22_img4.png>){#fig-2-25 width=92%}

8.  Configure the PS clocks. Click the Clock Configuration page on the left; this page mainly configures the clock frequencies in the ZYNQ PS. For example, the input clock defaults to 33.33333 MHz, which matches the frequency of the PS input crystal on the development board. The CPU clock, the DDR clock and the clocks of the other peripherals can be left at their default settings. To set a different clock frequency, enter the desired frequency in the Requested Frequency column; just make sure that it stays within the frequency range given in the Range column. The configured tab is shown in the figure below:

    []{#p23}

    ![Figure 2-26 Configuring the PS clocks](<RK_7020_Vitis.assets/p23_img1.png>){#fig-2-26 width=92%}

    In the upper right corner of the figure above there is a CPU Clock Ratio. This ratio is the relationship between several clocks in the CPU clock domain; keep the default here. A detailed description of the clock subsystem of Zynq devices is beyond the scope of this tutorial; interested readers can refer to Section\ 25 of the official document "UG585-Zynq-7000 SoC Technical Reference Manual.pdf".

9.  Because this experiment builds the embedded minimal system of the ZYNQ, only the PS of the ZYNQ is used. Disable the unused PS–PL interfaces. First clear `FCLK_CLK0` as shown below.

    ![Figure 2-27 Unchecking FCLK\_CLK0](<RK_7020_Vitis.assets/p23_img2.png>){#fig-2-27 width=92%}

10. Click the PS-PL Configuration page on the left, then on the right expand Enable Clock Resets under General and uncheck FCLK\_RESET0\_N in it. Also, since there is no interaction with the PL, the AXI GP interface can be unchecked, as shown in the figure below.

    ![Figure 2-28 Unchecking FCLK\_RESET0\_N and M AXI GP0 interface](<RK_7020_Vitis.assets/p23_img3.png>){#fig-2-28 width=90%}

11. The configuration of the ZYNQ7 Processing System is complete. Click "OK". Back in the Vivado window, the Diagram shows that the ZYNQ7 Processing System IP block has changed, as shown in the figure below. Compared with [Figure 2-13](#fig-2-13), the ZYNQ7 PS block has four fewer interfaces, precisely because the interface signals related to the PL were removed while configuring the ZYNQ7 PS.

    []{#p24}

    ![Figure 2-29 ZYNQ system configuration complete](<RK_7020_Vitis.assets/p24_img1.png>){#fig-2-29 width=92%}

12. Click "Run Block Automation" at the position indicated by the arrow in the figure above; the dialog box shown in the figure below pops up:

    ![Figure 2-30 Completing the configuration of the ZYNQ7 Processing System IP core](<RK_7020_Vitis.assets/p24_img2.png>){#fig-2-30 width=92%}

    In this dialog you can choose to connect the interfaces of the IP blocks automatically, including exporting external ports, and it can even add the IP needed to interconnect the blocks automatically. There is only one IP block in this design: on the left, make sure processing\_system7\_0 is checked, then click "OK".

    []{#p25}

    ![Figure 2-31 The ZYNQ7 Processing System after configuration](<RK_7020_Vitis.assets/p25_img1.png>){#fig-2-31 width=92%}

    The ZYNQ7 PS block now brings out two groups of external interfaces, DDR and FIXED\_IO; these interfaces will be assigned to specific pins of the ZYNQ device. You can also click the plus sign "+" at the interfaces of the ZYNQ7 PS block to expand these two groups and see which signals they contain.

13. This experiment does not need any other IP, so press Ctrl+S directly to save the current design. Next, click the button indicated by the arrow in the figure below, or click Validate Design in the menu that opens when you right-click in the Block Design window, to validate whether the current design and connections of the block design contain errors. When validation finishes, a dialog box reports that there are no errors or critical warnings; click "OK". If validation reports errors or warnings, check your design again.

    ![Figure 2-32 Validating the design](<RK_7020_Vitis.assets/p25_img2.png>){#fig-2-32 width=88%}

### 2.2.2 Saving and Reusing the ZYNQ Peripheral Configuration {#ch2-s2-2}

Configuring the ZYNQ peripherals, clocks and DDR every time is very tedious and wastes a lot of time. The configured ZYNQ minimal system can therefore be saved, and later new projects can read the finished TCL configuration file directly. The steps for saving are as follows:

1.  After the ZYNQ minimal system has been built in the previous section and the design has been validated without problems, double-click the minimal system to open it and click Presets, as shown in the figure below:

    []{#p26}

    ![Figure 2-33 Opening the minimal system core](<RK_7020_Vitis.assets/p26_img1.png>){#fig-2-33 width=92%}

2.  Click Save Configuration and choose the path where the TCL file of this minimal system is saved.

    ![Figure 2-34 Clicking the save path](<RK_7020_Vitis.assets/p26_img2.png>){#fig-2-34 width=92%}

3.  Enter the configuration name and the save location.

    ![Figure 2-35 Choosing the save name and save path](<RK_7020_Vitis.assets/p26_img3.png>){#fig-2-35 width=92%}

4.  []{#p27}A TCL file has appeared in the PL folder (sic: the screenshot shows the Vivado folder); this is the saved TCL file of the PS UART, shown in the figure below:

    ![Figure 2-36 UART TCL file](<RK_7020_Vitis.assets/p27_img1.png>){#fig-2-36 width=92%}

5.  To reuse it later, just create a new BD file and add the ZYNQ IP core, then double-click to open the ZYNQ IP core, click "Presets" in the upper left corner, then click Apply Configuration and select the saved TCL file; the ZYNQ peripherals are configured quickly. The procedure is shown in the figure below:

    ![Figure 2-37 Selecting Apply Configuration](<RK_7020_Vitis.assets/p27_img2.png>){#fig-2-37 width=92%}

6.  In the dialog that pops up, select the saved TCL file.

    ![Figure 2-38 Selecting the saved TCL file](<RK_7020_Vitis.assets/p27_img3.png>){#fig-2-38 width=92%}

By loading a TCL file in this way, a project can be set up quickly without the tedious configuration process.

[]{#p28}

### 2.2.3 Generating and Exporting the Hardware XSA File {#ch2-s2-3}

1.  In the Sources window, select sysetm.bd under Design Sources (sic: "sysetm.bd"; the screenshots show the block design as design\_1.bd); this is the Block Design we have just completed. Right-click sysetm.bd and select "Generate Output Products" in the menu that pops up, as shown in the figure below:

    ![Figure 2-39 Selecting Generate Output Products](<RK_7020_Vitis.assets/p28_img1.png>){#fig-2-39 width=69%}

2.  The "Generate Output Products" dialog box pops up. Under Synthesis Options select Out of context per IP, and keep the Run Settings (sic: "Run Setings") at their defaults, as shown in the figure below.

    ![Figure 2-40 Setting the Generate options](<RK_7020_Vitis.assets/p28_img2.png>){#fig-2-40 width=54%}

    []{#p29}

    Vivado synthesizes with Out of context per IP by default; keep the default setting here.

    Run Settings set the number of processor threads used during generation for multi-threaded processing; either keep the default or set it to the maximum number of threads available on your computer's processor. Then click "Generate" to generate the synthesis, implementation and simulation files of the design.

    The "Generate" step generates all the outputs the design needs. For example, the Vivado tool automatically generates the XDC constraints file of the processing system, so there is no need to assign pins manually to the interfaces brought out of the ZYNQ PS (DDR and FIXED\_IO).

    ![Figure 2-41 Generate complete](<RK_7020_Vitis.assets/p29_img1.png>){#fig-2-41 width=78%}

3.  On the "Hierarchy" tab, right-click system.bd again and select "Create HDL Wrapper". This step creates the HDL wrapper file of the Block Design. (Tip: the HDL wrapper is the top-level entity required by the design tools.)

    ![Figure 2-42 Generating the top-level module](<RK_7020_Vitis.assets/p29_img2.png>){#fig-2-42 width=83%}

4.  In the dialog box that pops up, make sure "Let Vivado manage wrapper and auto-update" is selected, then click "OK" to create the HDL wrapper and add it to the top-level design.

    []{#p30}

    ![Figure 2-43 Creating the top-level HDL wrapper](<RK_7020_Vitis.assets/p30_img1.png>){#fig-2-43 width=82%}

5.  After it has been created, the Design Sources structure is as shown in the figure below. system\_wrapper.v (sic: the screenshot shows design\_1\_wrapper.v) is the Verilog file that has been created, and the hierarchy icon (three small blocks) indicated by the arrow marks the current module as the top-level module. This module wraps the design in Verilog HDL; it mainly instantiates the block design. You can also double-click the file to open it and view its contents.

    ![Figure 2-44 Generating the system\_wrapper.v top-level file](<RK_7020_Vitis.assets/p30_img2.png>){#fig-2-44 width=84%}

6.  If the design uses PL resources, pin constraints must be added and the design must be synthesized and implemented, and a bitstream file generated. Since this experiment does not use the PL, no bitstream file needs to be generated; only the hardware needs to be exported.

    []{#p31}

    ![Figure 2-45 Exporting the hardware](<RK_7020_Vitis.assets/p31_img1.png>){#fig-2-45 width=92%}

7.  In the dialog box that pops up, since no PL resources are used, there is no need to check "Include bitstream". Click the "Next" button directly, and then choose the export path of the xsa file.

    ![Figure 2-46 No need to check "Include bitstream"](<RK_7020_Vitis.assets/p31_img2.png>){#fig-2-46 width=92%}

8.  In the screen that pops up, the "XSA file name" field is the file name of the hardware information file to be produced; keep the default here. The path after "Export to" is where the file containing the hardware information is generated; set the hardware export location according to your file structure. You then return to the Export Hardware Platform dialog box; click Finish.

    []{#p32}

    ![Figure 2-47 Choosing the path of the xsa file](<RK_7020_Vitis.assets/p32_img1.png>){#fig-2-47 width=92%}

9.  After the hardware has been exported, select Tools\>Launch Vitis in the menu bar to start the Vitis development environment, as shown in the figure below.

    ![Figure 2-48 Launching the Vitis development environment](<RK_7020_Vitis.assets/p32_img2.png>){#fig-2-48 width=92%}

10. In the dialog box that pops up, we set the workspace path to Project in the newly created PS folder (sic: the screenshot shows the Project folder under Vitis), as shown in the figure below.

    ![Figure 2-49 Setting the Vitis workspace](<RK_7020_Vitis.assets/p32_img3.png>){#fig-2-49 width=92%}

[]{#p33}

This completes the hardware design part of the ZYNQ embedded system. Next, the application has to be developed in the Vitis software, that is, the software design part.

## 2.3 Creating the Vitis Project {#ch2-s3}

After the hardware design is complete, the software development environment (Vitis) has been started, as shown in the figure below:

![Figure 2-50 The Vitis development environment](<RK_7020_Vitis.assets/p33_img1.png>){#fig-2-50 width=92%}

1.  To create a new Vitis application project, either select File \> New \> Application Project in the menu bar, or click "Create Application Project" in the window.

    ![Figure 2-51 Creating a new application project](<RK_7020_Vitis.assets/p33_img2.png>){#fig-2-51 width=77%}

2.  []{#p34}In the screen that pops up, click "Next" directly, open the Create a new platform from hardware (XSA) tab and click "Browse" to add the xsa file, as shown in the figure below:

    ![Figure 2-52 Adding the xsa file](<RK_7020_Vitis.assets/p34_img1.png>){#fig-2-52 width=92%}

3.  In the window that pops up, select the design\_1\_wrapper.xsa file, as shown in the figure below:

    ![Figure 2-53 Selecting the design\_1\_wrapper.xsa file](<RK_7020_Vitis.assets/p34_img2.png>){#fig-2-53 width=92%}

4.  After the xsa file has been added, the page looks as shown in the figure below. This screen has a Generate boot components option; if it is checked, the software automatically generates the fsbl-related files in the hardware platform project. Here we keep it checked (the default) and click "Next".

    ![Figure 2-54 Adding the xsa file](<RK_7020_Vitis.assets/p34_img3.png>){#fig-2-54 width=70%}

5.  In the dialog box that pops up, enter the application project name "Hello\_World"; the system project name "Hello\_World\_system" is then generated automatically. Keep the other options at their defaults and click "Next", as shown in the figure below:

    []{#p35}

    ![Figure 2-55 Configuring the application project](<RK_7020_Vitis.assets/p35_img1.png>){#fig-2-55 width=84%}

6.  In the page that pops up, keep the defaults and click "Next", as shown in the figure below:

    ![Figure 2-56 Keeping the default settings](<RK_7020_Vitis.assets/p35_img2.png>){#fig-2-56 width=87%}

7.  []{#p36}In the project template selection page that pops up, we select the existing Hello World template and click "Finish", as shown in the figure below:

    ![Figure 2-57 Selecting the Hello World template](<RK_7020_Vitis.assets/p36_img1.png>){#fig-2-57 width=80%}

8.  After the projects have been created, the page looks as shown in the figure below. Three projects have been generated: a hardware platform project (the platform project), an application project hello\_world and a system project hello\_world\_system. A system project can be thought of as a container that can hold one or more application projects.

    ![Figure 2-58 Projects created](<RK_7020_Vitis.assets/p36_img2.png>){#fig-2-58 width=79%}

9.  []{#p37}Double-click to open the helloworld.c file in the hello\_world/src project directory; the source code is as follows:

    ```c
    #include <stdio.h>
    #include "platform.h"
    #include "xil_printf.h"

    int main()
    {
        init_platform();

        print("Hello World\n\r");
        print("Successfully ran Hello World application");
        cleanup_platform();
        return 0;
    }
    ```

    As you can see, the main function calls 3 functions: init\_platform(), cleanup\_platform() and print().

    When the mouse pointer rests on a function name, Vitis shows the declaration of that function. To see the definition of a function, hold down the Ctrl key and click the function with the mouse; the editor jumps to the place where it is defined.

    ![Figure 2-59 Definitions of the init\_platform and cleanup\_platform functions](<RK_7020_Vitis.assets/p37_img1.png>){#fig-2-59 width=92%}

    As you can see, the init\_platform function enables the caches and initializes the uart; the cleanup\_platform function disables the caches. In fact, these two functions have no effect in this project, because they are intended for specific platforms such as Microblaze and do nothing on the ZYNQ platform we use. The main function therefore only needs the print statement on line 9; the two functions are kept here for platform generality and portability.

    Also note that the program prints the string "Hello World" with the print() function, not with the C language printf() function. print() is a function defined by Xilinx for printing strings; calling it requires the header file "xil\_printf.h".

10. []{#p38}Select the application project and right-click it; in the menu that pops up, click Build Project to compile the project, as shown in the figure below:

    ![Figure 2-60 Building the project](<RK_7020_Vitis.assets/p38_img1.png>){#fig-2-60 width=78%}

    The build progress can be followed in the Console panel at the bottom of the tool. When the build is complete, "Finished building: Hello\_World.elf.size" is displayed, as shown in the figure below:

    ![Figure 2-61 Building the project](<RK_7020_Vitis.assets/p38_img2.png>){#fig-2-61 width=87%}

This completes the software design part of this experiment.

## 2.4 Debugging the Vitis Project {#ch2-s4}

[Figure 2-62](#fig-2-62) contains the downloader circuit and a USB-to-UART channel, so a single USB to Type-C data cable can be used both to download code and for the PS-side serial-port experiments.

![Figure 2-62 USB-to-UART and JTAG schematic](<RK_7020_Vitis.assets/p38_img3.png>){#fig-2-62 width=92%}

1.  After the build has finished, before powering on, set the boot mode of the development board to JTAG boot by moving the switches to the "ON" position: move the DIP switch in the direction of the arrow shown in the figure below to select JTAG boot:

    []{#p39}

    ![Figure 2-63 Selecting JTAG boot](<RK_7020_Vitis.assets/p39_img1.jpg>){#fig-2-63 width=95%}

2.  Open the serial-port software, select the board’s serial port (COM7 in this example) and set the baud rate to 115200, then click "Start".

    ![Figure 2-64 Opening the serial-port software](<RK_7020_Vitis.assets/p39_img2.png>){#fig-2-64 width=92%}

3.  Get ready to run the program: select "Hello\_World" and right-click it. Many options are shown; this experiment uses "Run as", which runs the program. "Run as" in turn has many options; select the first one, "Launch on Hardware(Single Application Debug)" (sic: the menu item reads "Launch Hardware (Single Application Debug)"), to run the program directly using system debugging.

    []{#p40}

    ![Figure 2-65 System debugging](<RK_7020_Vitis.assets/p40_img1.png>){#fig-2-65 width=92%}

4.  The serial-port software then shows the output "Hello World", as shown in the figure below:

    ![Figure 2-66 Program output](<RK_7020_Vitis.assets/p40_img2.png>){#fig-2-66 width=92%}

5.  The above is the result sent over the serial port by the example that ships with Xilinx. Next we modify the code, for example to send "RK-ZYNQ7020-F" 10 times. The modified program is as follows:

    ```c
    #include <stdio.h>
    #include "platform.h"
    #include "xil_printf.h"

    int main()
    {
        int i = 1;
        init_platform();

        for(i = 1 ; i <= 10 ; i++)
        {
            printf("%d.RK-ZYNQ7020-F\n\r",i);
        }
        print("Successfully ran 10 Times RK-ZYNQ7020-F");
        cleanup_platform();
        return 0;
    }
    ```

6.  []{#p41}After the program has been modified, compiled without errors and downloaded, the output is as follows:

    ![Figure 2-67 Output after modifying the program](<RK_7020_Vitis.assets/p41_img1.png>){#fig-2-67 width=57%}

7.  To make debugging of the system reliable, it is best to right-click and choose "Run As -\> Run Configuration..."

    ![Figure 2-68 Debug configuration](<RK_7020_Vitis.assets/p41_img2.png>){#fig-2-68 width=92%}

8.  Have a look at the configuration in it: Reset entire system is selected by default, which differs from the earlier SDK software. If the system also contains a PL design, "Program FPGA" must be selected as well.

    []{#p42}

    ![Figure 2-69 Debug configuration settings](<RK_7020_Vitis.assets/p42_img1.png>){#fig-2-69 width=92%}

9.  Besides "Run As", you can also use "Debug As", which lets you set breakpoints and run step by step.

    ![Figure 2-70 Single-step Debug](<RK_7020_Vitis.assets/p42_img2.png>){#fig-2-70 width=92%}

10. Enter Debug mode.

    []{#p43}

    ![Figure 2-71 Debugging](<RK_7020_Vitis.assets/p43_img1.png>){#fig-2-71 width=92%}

    As in other C development IDEs, you can run step by step, set breakpoints and so on.

## 2.5 Making the ZYNQ Program Persistent {#ch2-s5}

An ordinary FPGA can generally boot from flash or be loaded passively. ZYNQ booting is controlled by the ARM, including the loading of the FPGA program. ZYNQ booting generally has three stages:

Pre-configuration stage: the pre-loading stage is controlled by the PMU, which executes the code in the PMU ROM to set up the system. The PMU handles all reset and wake-up processes.

Configuration stage: next comes the most important step. After the Boot Rom (part of the CSU ROM code) has copied the FSBL to the OCM, the processor starts executing the FSBL code. The FSBL has the following main functions:

1.  Initialize the PS-side configuration: MIO, PLL, DDR, QSPI, SD, etc.

2.  If there is a PL-side program, load the PL-side bitstream

3.  Copy the user program to DDR and jump to it for execution

Post-configuration stage: after the FSBL starts executing, the CSU ROM code enters the post-configuration stage. It is responsible for responding to system interventions; the CSU provides continuous hardware support for verifying file integrity, loading the PL through PCAP, storing and managing secure keys, decryption, etc.

### 2.5.1 Generating the FSBL {#ch2-s5-1}

The FSBL is a second-stage boot loader. It assigns the MIO, initializes the clocks, PLL and DDR controller, the SD controller and the QSPI controller, finds the Bitstream according to the boot mode and configures the FPGA, then searches for the user program, loads it into DDR and finally hands over execution to the application. For details, see document UG821.

1.  Because the Generate boot components option was selected when the project was created, the Platform already contains the fsbl project and the corresponding elf file has been generated.

    []{#p44}

    ![Figure 2-72 The fsbl files generated automatically by the project](<RK_7020_Vitis.assets/p44_img1.png>){#fig-2-72 width=77%}

2.  Add the debug macro definition FSBL\_DEBUG\_INFO. The FSBL then outputs some status information at boot, which helps debugging, but makes the boot time longer.

    ![Figure 2-73 Adding the fsbl status definition](<RK_7020_Vitis.assets/p44_img2.png>){#fig-2-73 width=92%}

3.  When the modification is done, build the project

    []{#p45}

    ![Figure 2-74 Building the hardware project](<RK_7020_Vitis.assets/p45_img1.png>){#fig-2-74 width=77%}

4.  Right-click the **system project** and select Create Boot Image, as shown in the figure below:

    ![Figure 2-75 Clicking Create Boot Image](<RK_7020_Vitis.assets/p45_img2.png>){#fig-2-75 width=76%}

5.  []{#p46}The window that pops up shows the path of the generated BIF file (the BIF file is the configuration file used to generate the BOOT file) and the path of the generated BOOT.bin file. BOOT.bin is the boot file we need; it can be put on an SD card for SD boot, or written to the QSPI Flash.

    ![Figure 2-76 Generating the BIF file and the Bin file](<RK_7020_Vitis.assets/p46_img1.png>){#fig-2-76 width=92%}

6.  The Boot image partitions list holds the files to be combined. The first file must be the bootloader, i.e. the fsbl.elf file generated above; the second file is the FPGA configuration file (the bitstream), which does not need to be added here because this experiment has no FPGA bitstream; the third is the application program, hello.elf in this experiment (sic: the application built above is Hello\_World.elf). Since there is no bitstream, only the bootloader and the application are added in this experiment. Click Create Image to generate the image.

    ![Figure 2-77 Adding the bootloader and the application](<RK_7020_Vitis.assets/p46_img2.png>){#fig-2-77 width=87%}

7.  BOOT.bin can be found in the output directory

    ![Figure 2-78 Finding the BOOT.bin file](<RK_7020_Vitis.assets/p46_img3.png>){#fig-2-78 width=92%}

[]{#p47}

### 2.5.2 SD Card Boot {#ch2-s5-2}

1.  Format the SD card. It must be formatted as FAT32; it cannot boot with any other format

    ![Figure 2-79 Formatting the SD card](<RK_7020_Vitis.assets/p47_img1.png>){#fig-2-79 width=47%}

2.  Copy the BOOT.bin file to the root directory

    ![Figure 2-80 Putting the Bin file in the root directory](<RK_7020_Vitis.assets/p47_img2.png>){#fig-2-80 width=92%}

3.  Insert the SD card into the SD card slot of the development board and set the board to SD card boot.

    ![Figure 2-81 Inserting the SD card and setting SD card boot](<RK_7020_Vitis.assets/p47_img3.jpg>){#fig-2-81 width=91%}

4.  []{#p48}Open the serial-port software and power on the board; the printed messages appear. The upper box is the FSBL boot information, the lower box is the application program being executed.

    ![Figure 2-82 Running the program from SD card boot](<RK_7020_Vitis.assets/p48_img1.png>){#fig-2-82 width=77%}

### 2.5.3 QSPI Flash Boot {#ch2-s5-3}

Before booting from QSPI Flash, first set the development board to JTAG boot mode, i.e. move all the DIP switches to the 0 side.

1.  In the Vitis menu bar, click "Vitis-\>Program Flash", as shown in the figure below:

    []{#p49}

    ![Figure 2-83 Opening Program Flash](<RK_7020_Vitis.assets/p49_img1.png>){#fig-2-83 width=75%}

2.  If the ProgramFlash Memory screen that pops up reports an error saying that the image file does not exist, click the Search... button next to the Image File field. A select from 'Hello\_World\_system' window (selecting the image file from the system project) pops up, in which the BOOT.BIN file appears automatically; then simply click "OK". The Program Flash Memory screen then looks as shown in the figure below:

    ![Figure 2-84 The Program Flash screen](<RK_7020_Vitis.assets/p49_img2.png>){#fig-2-84 width=92%}

3.  []{#p50}In the figure above, click "Program" to start programming the Flash; this takes some time. When the FLASH programming has finished, the console messages are as shown in the figure below:

    ![Figure 2-85 QSPI Flash download successful](<RK_7020_Vitis.assets/p50_img1.png>){#fig-2-85 width=92%}

4.  Set the development board to Flash boot: move DIP switch 2 to the 1 side and DIP switch 1 to the 0 side, as shown in the figure below:

    ![Figure 2-86 Setting QSPI Flash boot](<RK_7020_Vitis.assets/p50_img2.jpg>){#fig-2-86 width=93%}

5.  Open the serial-port software and power on the board; the printed messages appear. The red frame holds the FSBL boot information, below it is the application program being executed.

    []{#p51}

    ![Figure 2-87 Running the program from QSPI Flash boot](<RK_7020_Vitis.assets/p51_img1.png>){#fig-2-87 width=92%}

### 2.5.4 Fast QSPI Programming with a Batch File {#ch2-s5-4}

1.  Create a text file named program\_qspi.txt, change its extension to bat, and fill in the content shown below. Adjust the tool path `D:\vivado23.1\Vitis\2023.1\bin\program_flash` to match your installation. The `-f` option specifies the image and `-fsbl` selects the first-stage bootloader. The author recommends omitting `-verify` because verification may cause programming to fail.

    []{#p52}

    The printed command repeats `program_flash` in the path. Check the executable location before running it.

    ```text
    call D:\vivado23.1\Vitis\2023.1\bin\program_flash\program_flash -f BOOT.bin ^
        -fsbl fsbl.elf -offset 0 -flash_type qspi-x4-single
    pause
    ```

2.  Put the BOOT.bin, fsbl and bat files to be programmed together in one folder.

    ![Figure 2-88 Placing the Bin and fsbl files in the same folder](<RK_7020_Vitis.assets/p52_img1.png>){#fig-2-88 width=92%}

3.  Connect the JTAG cable and power on, then double-click the bat file to program the flash. Successful programming looks as shown in the figure below:

    ![Figure 2-89 Fast QSPI Flash programming with the batch file](<RK_7020_Vitis.assets/p52_img2.png>){#fig-2-89 width=92%}

4.  Set the development board to Flash boot; the result is the same as in [Figure 2-87](#fig-2-87), as shown in the figure below:

    []{#p53}

    ![Figure 2-90 Application booted from QSPI Flash](<RK_7020_Vitis.assets/p53_img1.png>){#fig-2-90 width=72%}

[]{#p54}

### 2.5.5 FAQ {#ch2-s5-5}

Many people wonder how to make the program persistent if there is only PL logic and no PS program is needed. For an FPGA, making the program persistent is no problem, but for ZYNQ the boot process is the PS bringing up the PL, so the PS must work together with the PL for the program to be made persistent.

So how do we make the PL-side LED design from the earlier chapters persistent?

1.  Add the ZYNQ IP core and configure UART, QSPI and the SD card as at the beginning of this chapter. The simplest method is to add the Verilog source files of the LED experiment to this chapter's project and instantiate them under one TOP file, forming a ZYNQ system. Note that this requires generating the bitstream.

    ![Figure 2-91 PS IP and PL code instantiated in the TOP level](<RK_7020_Vitis.assets/p54_img1.png>){#fig-2-91 width=63%}

2.  After generating the bitstream, export the hardware and select Include bitstream.

    ![Figure 2-92 Exporting with the bitstream included](<RK_7020_Vitis.assets/p54_img2.png>){#fig-2-92 width=92%}

3.  Generating BOOT.BIN still requires an app project: after opening Vitis, select Zynq FSBL among the templates.

    ![Figure 2-93 Selecting Zynq FSBL](<RK_7020_Vitis.assets/p54_img3.png>){#fig-2-93 width=73%}

    []{#p55}

    This template is created only in order to generate BOOT.BIN. By default, right-clicking system and choosing Build Project generates a BOOT.BIN that contains the bitstream.

    ![Figure 2-94 Building the system project files](<RK_7020_Vitis.assets/p55_img1.png>){#fig-2-94 width=54%}

4.  Opening the Create Boot Image window shows that the file order in Boot Image Partitions is fsbl, bitstream, app; take care not to reverse this order. The BOOT.BIN generated in this way can be tested with the boot methods described earlier; you can download Boot.Bin to the Flash for verification.

    ![Figure 2-95 Generating the BOOT.Bin file](<RK_7020_Vitis.assets/p55_img2.png>){#fig-2-95 width=60%}

5.  []{#p56}After the download, switch the development board to Flash boot. You can observe how the board runs with only the PL side made persistent, and you can also watch the serial output status over the serial port, as shown in the figure below:

    ![Figure 2-96 Serial output status](<RK_7020_Vitis.assets/p56_img1.png>){#fig-2-96 width=71%}

### 2.5.6 Usage Tips {#ch2-s5-6}

When you modify source files frequently and compile them, it is best to select the APP project and run Build Project; in this case only the elf file is generated.

![Figure 2-97 Building the APP project](<RK_7020_Vitis.assets/p56_img2.png>){#fig-2-97 width=92%}

If you want to generate the BOOT.BIN file, you can choose to build the **system project**; this generates both the elf file and BOOT.BIN. When I first started using the tool I learned this the hard way: for every build I selected system, so every time I had to wait for BOOT.BIN to be generated, which wasted time. Keep this in mind.

[]{#p57}

![Figure 2-98 Building the system project](<RK_7020_Vitis.assets/p57_img1.png>){#fig-2-98 width=84%}

### 2.5.7 Chapter Summary {#ch2-s5-7}

Starting from the perspectives of both the FPGA engineer and the software engineer, this chapter introduced the classic ZYNQ development flow. The FPGA engineer's main job is to build the hardware platform and provide the hardware description file (XSA) to the software engineer, who develops the application on that basis. This chapter used a simple example to show how the FPGA engineer and the software engineer work together; later chapters will also involve joint debugging between PS and PL, which is more complex and is also the core of ZYNQ development.

The chapter also covered the FSBL, creating the boot file, SD card boot, QSPI download and boot, and downloading BOOT.BIN from Vivado. This chapter had no FPGA configuration file; later applications will show how to add an FPGA configuration file when creating BOOT.BIN.

A journey of a thousand miles begins with a single step. I trust that after this chapter you have a basic grasp of ZYNQ development. Whether a tall building stands firm depends on how solid its foundation is; although this chapter is fairly simple, it still holds many points for you to digest at your own pace. Keep going!!!

[]{#p58}

# Chapter 3. GPIO – Controlling LEDs via MIO {#ch3}

The Zynq processing system (PS) provides standard interfaces for external devices through its USB, UART, I2C and GPIO controllers, among others. A GPIO output can drive a simple device such as an LED or buzzer. A GPIO input can sense a condition such as the state of a pushbutton.

GPIO reaches the PS pins through MIO or the programmable logic (PL) through EMIO. Here we use MIO to drive the PS LEDs.

## 3.1 Introduction to MIO {#ch3-s1}

Like the device itself, the pins fall into PS and PL groups. Multiplexed I/O (MIO) routes PS peripherals to PS pins. Extended multiplexed I/O (EMIO) routes them through the PL to PL pins. Most Zynq-7000 devices have 54 MIO ports. Some, such as the 7Z007S, have 32.

General-purpose I/O (GPIO) is the PS peripheral that reads and controls pin states. In [Figure 3-1](#fig-3-1), banks 0 and 1 connect to MIO and banks 2 and 3 to EMIO. Each bank is 32 bits wide except bank 1. Bank 0 controls MIO 0–31, leaving 22 pins for bank 1, MIO 32–53 (the original repeats 31). Banks 2 and 3 together provide 64 EMIO signals.

![Figure 3-1 Zynq GPIO block diagram](<RK_7020_Vitis.assets/p58_img1.png>){#fig-3-1 width=52%}

MIO provides access to PS peripherals. Although individual pins can be controlled independently, peripherals such as QSPI, USB and Ethernet require specific pin groups. Gray boxes in [Figure 3-2](#fig-3-2) mark options unavailable in the CLG225 package.

[]{#p59}

Ethernet uses MIO 16–27 or 28–39. Within a group each signal has a fixed position. For instance, MIO28 serves as the Ethernet transmit clock. The same group can alternatively carry USB or other peripherals, so allocate the pins carefully. Once you select an MIO function the physical pin is fixed and needs no additional pin constraint.

![Figure 3-2 MIO function map](<RK_7020_Vitis.assets/p59_img1.png>){#fig-3-2 width=92%}

For example, a UART can use MIO8 and MIO9 or MIO10 and MIO11. In the first pair MIO8 transmits and MIO9 receives. How do these pins connect to the PS?

[Figure 3-3](#fig-3-3) shows how most PS peripheral signals can reach PS pins through MIO or PL pins through EMIO. USB is an exception. Most peripherals use the same protocol on either path. Gigabit Ethernet saves pins on MIO with a four-bit RGMII interface transferring at 250 MT/s (125 MHz, double data rate). EMIO uses eight-bit GMII at 125 MT/s. Quad SPI, USB and SMC cannot use the PL EMIO interface.

[]{#p60}

![Figure 3-3 I/O peripheral system](<RK_7020_Vitis.assets/p60_img1.png>){#fig-3-3 width=92%}

Follow the arrow in [Figure 3-3](#fig-3-3). The PS drives GPIO by reading and writing control and status registers over APB. [Figure 3-4](#fig-3-4) shows a single channel.

[]{#p61}

![Figure 3-4 GPIO channel](<RK_7020_Vitis.assets/p61_img1.png>){#fig-3-4 width=92%}

The left column lists the registers. We will cover the upper group when we discuss interrupts. The lower group outlined in red works as follows.

* `DATA_RO` reads the pin level. For an output it normally reflects the driven value. Writes are ignored.
* `DATA` sets all 32 output bits in one write. Reading it returns the last value written through `DATA` or either masked data register, which can differ from the current pin levels.
* `MASK_DATA_LSW` and `MASK_DATA_MSW` update any combination of up to 16 bits in the lower and upper halves of a bank, respectively. All other bits retain their values. Reads return the previously written data.
* `DIRM` selects direction. When `DIRM[x] == 0`, the output driver is disabled and the pin acts as an input.
* `OEN` controls the output driver. When `OEN[x] == 0`, the output is disabled and the pin is in the high-impedance state.

[]{#p62}

To drive a pin, set its direction and enable its output. For details see “General Purpose I/O (gpio)” in Appendix B, “Register Details”, of UG585. In software, use the Xilinx driver functions to access MIO.

MIO operates entirely within the PS. Each GPIO can be programmed independently at run time for input, output or interrupt detection. MIO7 and MIO8 are output-only.

## 3.2 Objective {#ch3-s2}

Use two MIO outputs to flash PS_LED1 and PS_LED2 alternately for ten cycles, then turn both off.

## 3.3 Hardware design {#ch3-s3}

The cathodes of LED3 and LED4 connect through 240 Ω current-limiting resistors to the drains of NMOS transistors. The Zynq I/O pins drive their gates.

![Figure 3-5 GPIO channel and LED drivers](<RK_7020_Vitis.assets/p62_img1.png>){#fig-3-5 width=73%}

A high level turns on the transistor and lights the LED. A low level switches both off. Since PS pins drive both gates directly, add the GPIO controller to the minimal Hello World system and use it to drive the two MIO signals.

[]{#p63}

![Figure 3-6 System block diagram](<RK_7020_Vitis.assets/p63_img1.png>){#fig-3-6 width=92%}

The UART prints diagnostic messages and has no effect on LED control. We will extend Hello World with the LED peripheral.

## 3.4 Creating the Vivado project {#ch3-s4}

Import the Hello World Tcl configuration to recreate the block design quickly.

1.  Create a Vivado project, open the PS IP and select the option to import a Tcl configuration.

    ![Figure 3-7 Selecting a configuration file](<RK_7020_Vitis.assets/p63_img2.png>){#fig-3-7 width=92%}

2.  Select the Hello World Tcl file and click **OK**.

    []{#p64}

    ![Figure 3-8 Importing the Tcl file](<RK_7020_Vitis.assets/p64_img1.png>){#fig-3-8 width=92%}

3.  Check that the enabled PS peripherals match those in Hello World.

    ![Figure 3-9 Hello World peripherals](<RK_7020_Vitis.assets/p64_img2.png>){#fig-3-9 width=92%}

4.  Open **Peripheral I/O Pins** and select **GPIO_MIO**. Pins 1–6 and 9–11 are grayed out because the flash and UART0 interfaces already use them.

    []{#p65}

    ![Figure 3-10 Enabling GPIO](<RK_7020_Vitis.assets/p65_img1.png>){#fig-3-10 width=78%}

5.  No further IP is needed. Press Ctrl+S to save the diagram, then save the Zynq settings as a Tcl file for reuse.

    ![Figure 3-11 Saving the MIO configuration](<RK_7020_Vitis.assets/p65_img2.png>){#fig-3-11 width=92%}

6.  Generate the top-level HDL wrapper as in the previous chapter.

    ![Figure 3-12 Generating the HDL wrapper](<RK_7020_Vitis.assets/p65_img3.png>){#fig-3-12 width=56%}

7.  []{#p66}This design uses only the PS, so export the hardware without generating a bitstream. Designs using PL pins also require pin constraints, synthesis, implementation and bitstream generation.

    ![Figure 3-13 Exporting the XSA file](<RK_7020_Vitis.assets/p66_img1.png>){#fig-3-13 width=92%}

## 3.5 Creating the Vitis project {#ch3-s5}

Follow the Hello World procedure up to template selection.

1.  Select **Empty Application** and click **Finish**. We will create our own source file.

    ![Figure 3-14 Selecting Empty Application](<RK_7020_Vitis.assets/p66_img2.png>){#fig-3-14 width=92%}

2.  Double-click `platform.spr` under the hardware platform. Select **Board_Support_Package** and expand **Drivers** to display the documentation and examples on the right.

    []{#p67}

    ![Figure 3-15 Board support package](<RK_7020_Vitis.assets/p67_img1.png>){#fig-3-15 width=84%}

3.  Locate GPIO. **Documentation Link** opens the peripheral documentation and **Import Examples** lists sample programs.

    ![Figure 3-16 GPIO in the board support package](<RK_7020_Vitis.assets/p67_img2.png>){#fig-3-16 width=92%}

    Click **Import Examples** to see two examples.

    ![Figure 3-17 Importing examples](<RK_7020_Vitis.assets/p67_img3.png>){#fig-3-17 width=90%}

    The interrupt example, `xgpiops_intr_example.c`, uses the XGpioPs driver to detect button events. The polling example, `xgpiops_polled_example.c`, demonstrates the API for reading and writing individual pins.

    []{#p68}

    This experiment needs no interrupts. Select **xgpiops_polled_example** and click **OK**. In Explorer, open `src/xgpiops_polled_example.c` under the new `gpio_mio_bsp_xgpiops_polled_example_1` directory.

    ![Figure 3-18 Opening the polling example](<RK_7020_Vitis.assets/p68_img1.png>){#fig-3-18 width=92%}

4.  The example contains four functions. We only need outputs, so we can skip the GPIO input example. The example targets a specific board and can be adapted with minor changes. Study the driver calls to see how PS code works, then write your own MIO program.

5.  Right-click `GPIO_MIO/src` and select **New → File**.

    ![Figure 3-19 Creating a source file](<RK_7020_Vitis.assets/p68_img2.png>){#fig-3-19 width=92%}

6.  Enter `main.c` in **File name** and click **Finish**.

    []{#p69}

    ![Figure 3-20 File settings](<RK_7020_Vitis.assets/p69_img1.png>){#fig-3-20 width=84%}

7.  The file appears under `GPIO_MIO/src` and opens in the editor. Enter the following code.

    ```c
    #include "xparameters.h" 
    #include "xstatus.h" 
    #include <xil_printf.h> 
    #include "xgpiops.h" 
    #include "sleep.h" 
     
    //define GPIO_DEVICE_ID 
    #define GPIO_DEVICE_ID  XPAR_XGPIOPS_0_DEVICE_ID 
    #define MIO_LED0        7 
    #define MIO_LED1        8
    ```

    []{#p70}

    ```c
    XGpioPs Gpio;   /* The driver instance for GPIO Device. */ 
     
    int main(void) 
    { 
        int Status; 
        int count = 1; 
     
        XGpioPs_Config *ConfigPtr; 
        print("MIO LED Flash Test! \r\n"); 
     
        ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID); 
        Status = XGpioPs_CfgInitialize(&Gpio, ConfigPtr, 
                ConfigPtr->BaseAddr); 
        if (Status != XST_SUCCESS) { 
                return XST_FAILURE; 
            } 
     
        //Set the direction for the pin to be output and 
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED0, 1); 
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED1, 1); 
     
        //Enable the Output enable for the LED Pin. 
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED0, 1); 
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED1, 1); 
     
        while(count < 11) 
        { 
            /* Set the GPIO output to be low. */ 
            XGpioPs_WritePin(&Gpio, MIO_LED0, 0x0); 
            XGpioPs_WritePin(&Gpio, MIO_LED1, 0x1); 
            printf("%d.Successfully ran LED1!\r\n",count); 
            sleep(1); 
     
            XGpioPs_WritePin(&Gpio, MIO_LED0, 0x1); 
            XGpioPs_WritePin(&Gpio, MIO_LED1, 0x0); 
            printf("%d.Successfully ran LED0!\r\n",count); 
     
            sleep(1); 
            printf("Successfully ran %d Times GPIO Test!\r\n",count); 
            sleep(1); 
            count++;
    ```

    []{#p71}

    ```c
    } 
        XGpioPs_WritePin(&Gpio, MIO_LED0, 0x0); 
        XGpioPs_WritePin(&Gpio, MIO_LED1, 0x0); 
        print("Successfully Finished GPIO Test!\r\n"); 
        return XST_SUCCESS; 
    }
    ```

    Line 8 aliases `XPAR_XGPIOPS_0_DEVICE_ID` as `GPIO_DEVICE_ID` so it can be changed in one place. Hold Ctrl and point to the identifier in Vitis. When the pointer becomes a hand, click to open `xparameters.h`, which defines peripheral base addresses, device IDs and interrupts.

    Line 10 sets `MIO_LED0` to 7 because the LED connects to MIO7. Use the MIO number to address a pin. Lines 21–26 retrieve the GPIO configuration, initialize the driver with the base address and check the result.

    The calls to `XGpioPs_SetDirectionPin` (line 30), `XGpioPs_SetOutputEnablePin` (line 34) and `XGpioPs_WritePin` (line 38) set direction, enable output and write a value to a pin, respectively. Ctrl-click each function to inspect its definition.

    In `main`, a counter controls the number of cycles. The program reports each LED state over the serial port. Build the application and download it to the Zynq device.

    ![Figure 3-21 LED status on the serial terminal](<RK_7020_Vitis.assets/p71_img1.png>){#fig-3-21 width=87%}

    The terminal reports ten successful cycles. Both LEDs turn off when the test ends.

## 3.6 Summary {#ch3-s6}

We added a GPIO controller to the minimal Zynq system. The C program configures the PS LED pins as outputs and writes alternating zeros and ones to switch the LEDs on and off.

[]{#p72}

# Chapter 4. GPIO – Controlling LEDs via EMIO {#ch4}

The processing system (PS) communicates with external devices primarily through multiplexed input/output (MIO). Extended MIO (EMIO) uses programmable logic (PL) I/O resources when the PS needs more than 54 pins. EMIO can also connect the PS to IP cores implemented in the PL. In this chapter we use GPIO over EMIO to drive the PL LEDs.

## 4.1 Introduction to EMIO {#ch4-s1}

Zynq GPIO signals are grouped into banks 0 through 3. Banks 0 and 1 route 54 signals through MIO to device pins on the PS side. Banks 2 and 3 route 64 signals through EMIO to the PL.

![Figure 4-1 GPIO block diagram](<RK_7020_Vitis.assets/p72_img1.png>){#fig-4-1 width=74%}

Typically, a PS interface routed through EMIO connects directly to PL pins assigned by I/O constraints. This provides up to 64 additional inputs or 64 outputs with output enables. Alternatively, EMIO can connect to an IP core in the PL. The core then acts as a PS peripheral.

[]{#p73}

![Figure 4-2 Ways to use EMIO](<RK_7020_Vitis.assets/p73_img1.png>){#fig-4-2 width=92%}

## 4.2 Objective {#ch4-s2}

Control two PL LEDs through two EMIO pins and two PS LEDs through MIO. Run a chase sequence across all four LEDs ten times, then turn them off.

## 4.3 Hardware design {#ch4-s3}

As with the PS LEDs, a high level on the Zynq I/O pin turns a PL LED on and a low level turns it off.

## 4.4 Creating the Vivado project {#ch4-s4}

Start from the experiment on controlling LEDs via MIO. Import its Tcl file to recreate the block design quickly.

1.  Create a Vivado project, open the PS IP core and select the option to import a Tcl configuration file.

    []{#p74}

    ![Figure 4-3 Selecting a configuration file](<RK_7020_Vitis.assets/p74_img1.png>){#fig-4-3 width=92%}

2.  Select the Tcl file from the MIO LED experiment and click **OK**.

    ![Figure 4-4 Importing the Tcl file](<RK_7020_Vitis.assets/p74_img2.png>){#fig-4-4 width=92%}

3.  The same PS peripherals as in the MIO LED experiment should now be enabled.

    ![Figure 4-5 Peripheral settings from the MIO LED experiment](<RK_7020_Vitis.assets/p74_img3.png>){#fig-4-5 width=92%}

4.  Select **MIO Configuration** on the left. On the right, expand **GPIO**, enable **EMIO** and set the width to 2. This routes 2 one-bit GPIO signals to PL pins.

    []{#p75}

    ![Figure 4-6 Enabling EMIO GPIO](<RK_7020_Vitis.assets/p75_img1.png>){#fig-4-6 width=87%}

    The **EMIO GPIO (Width)** setting specifies the number of PL I/O ports to expose. For 2 ports, select 2.

5.  After configuration, the ZYNQ7 Processing System block in the Diagram window has a new `GPIO_0` port.

    ![Figure 4-7 GPIO interface routed through EMIO](<RK_7020_Vitis.assets/p75_img2.png>){#fig-4-7 width=92%}

6.  Move the pointer to the port indicated by the arrow. When it changes to a pencil, select the port, right-click and choose **Make External**, or press **Ctrl+T**.

    []{#p76}

    ![Figure 4-8 Make External](<RK_7020_Vitis.assets/p76_img1.png>){#fig-4-8 width=92%}

    The ZYNQ7 Processing System now exposes an interface named `GPIO_0_0`.

    ![Figure 4-9 External GPIO interface](<RK_7020_Vitis.assets/p76_img2.png>){#fig-4-9 width=84%}

    Select the interface and rename it `GPIO_EMIO` in **External Interface Properties** on the left.

    ![Figure 4-10 Renaming the interface](<RK_7020_Vitis.assets/p76_img3.png>){#fig-4-10 width=68%}

7.  No additional IP is required. Press **Ctrl+S** to save the diagram, then save the Zynq configuration as a Tcl file for reuse.

    []{#p77}

    ![Figure 4-11 Saving the configuration as a Tcl file](<RK_7020_Vitis.assets/p77_img1.png>){#fig-4-11 width=92%}

8.  Generate the top-level HDL wrapper as described in the Hello World experiment.

    ![Figure 4-12 Generating the top-level HDL wrapper](<RK_7020_Vitis.assets/p77_img2.png>){#fig-4-12 width=56%}

9.  Assign the PL ports using an XDC file, just as in an FPGA design. The required constraints are shown below.

    ![Figure 4-13 PL LED pin constraints](<RK_7020_Vitis.assets/p77_img3.png>){#fig-4-13 width=92%}

10. Generate the bitstream. When exporting the hardware, select **Include bitstream** and click **Next**.

    []{#p78}

    ![Figure 4-14 Selecting Include bitstream](<RK_7020_Vitis.assets/p78_img1.png>){#fig-4-14 width=92%}

    Whenever the design uses PL pins or implements functional blocks in the PL, generate a bitstream and include it in the hardware export.

11. Export the XSA file as shown below.

    ![Figure 4-15 Exporting the XSA file](<RK_7020_Vitis.assets/p78_img2.png>){#fig-4-15 width=92%}

## 4.5 Creating the Vitis project {#ch4-s5}

Create the platform and project as in the MIO LED experiment.

1.  Right-click `GPIO_EMIO/src` and choose **New → File**.

    []{#p79}

    ![Figure 4-16 Creating a source file](<RK_7020_Vitis.assets/p79_img1.png>){#fig-4-16 width=82%}

2.  Enter `main.c` in **File name** and click **Finish**.

    ![Figure 4-17 Setting the file name](<RK_7020_Vitis.assets/p79_img2.png>){#fig-4-17 width=69%}

3.  []{#p80}The file `main.c` appears under `GPIO_EMIO/src` on the left and opens in the Vitis editor. Enter the following code.

    ```c
    #include "xparameters.h"
    #include "xstatus.h"
    #include <xil_printf.h>
    #include "xgpiops.h"
    #include "sleep.h"

    //define GPIO_DEVICE_ID
    #define GPIO_DEVICE_ID  XPAR_XGPIOPS_0_DEVICE_ID

    #define MIO_LED0       7
    #define MIO_LED1       8
    #define EMIO_LED0      54
    #define EMIO_LED1      55

    #define MIO_BANK       0
    #define EMIO_BANK      2

    XGpioPs Gpio;   /* The driver instance for GPIO Device. */

    int main(void)
    {
        int Status;
        int count = 1;

        XGpioPs_Config *ConfigPtr;
        print("EMIO LED Flash Test! \r\n");

        ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID);
        Status = XGpioPs_CfgInitialize(&Gpio, ConfigPtr,
               ConfigPtr->BaseAddr);
        if (Status != XST_SUCCESS) {
               return XST_FAILURE;
           }

        //Set the direction for the pin to be output and
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED0, 1);
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED1, 1);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_LED0, 1);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_LED1, 1);
    ```

    []{#p81}

    ```c
    //Enable the Output enable for the LED Pin.
    XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED0, 1);
    XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED1, 1);
    XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LED0, 1);
    XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LED1, 1);

    XGpioPs_WritePin(&Gpio, MIO_LED1, 0x0);
    XGpioPs_WritePin(&Gpio, MIO_LED0, 0x0);
    XGpioPs_WritePin(&Gpio, EMIO_LED1, 0x0);
    XGpioPs_WritePin(&Gpio, EMIO_LED0, 0x0);

    while(count < 11)
    {
        int i = 1;
        for(i = 1; i < 5 ;i++)
        {
           switch(i)
           {
               case 1 :
               {
                   XGpioPs_Write(&Gpio, MIO_BANK, 1 << MIO_LED1);
                   sleep(1);
                   XGpioPs_Write(&Gpio, MIO_BANK, 0 << MIO_LED1);
                   printf("%d.Successfully ran MIO_LED1!\r\n",count);
                   break;
               }

               case 2 :
               {
                   XGpioPs_Write(&Gpio, MIO_BANK, 1 << MIO_LED0);
                   sleep(1);
                   XGpioPs_Write(&Gpio, MIO_BANK, 0 << MIO_LED0);
                   printf("%d.Successfully ran MIO_LED2!\r\n",count);
                   break;
               }
               case 3 :
               {
                   XGpioPs_Write(&Gpio, EMIO_BANK, 1 << 0);
                   sleep(1);
                   XGpioPs_Write(&Gpio, EMIO_BANK, 0 << EMIO_LED0);
                   printf("%d.Successfully ran EMIO_LED1!\r\n",count);
    ```

    []{#p82}

    ```c
    break;
                   }
                   case 4:
                   {
                      XGpioPs_Write(&Gpio, EMIO_BANK, 1 << 1);
                      sleep(1);
                      XGpioPs_Write(&Gpio, EMIO_BANK, 0 << EMIO_LED1);
                      printf("%d.Successfully ran EMIO_LED2!\r\n",count);
                      break;
                   }
                   default:
                      {
                          XGpioPs_Write(&Gpio, MIO_BANK, 0x0);
                          XGpioPs_Write(&Gpio, EMIO_BANK, 0x0);
                          break;
                      }
               }
           }

           printf("Successfully ran %d Times GPIO_EMIO Test!\r\n",count);
           sleep(1);
           count++;
        }

        XGpioPs_WritePin(&Gpio, MIO_LED1, 0x0);
        XGpioPs_WritePin(&Gpio, MIO_LED0, 0x0);
        XGpioPs_WritePin(&Gpio, EMIO_LED1, 0x0);
        XGpioPs_WritePin(&Gpio, EMIO_LED0, 0x0);
        print("Successfully Finished EMIO Test!\r\n");

        return XST_SUCCESS;
    }
    ```

    Line 10 defines `MIO_LED0` as 7 because the LED connects to PS pin MIO 7. To drive an MIO pin, use its number in the code.

    Lines 12 and 13 define `EMIO_LED0` and `EMIO_LED1` (the prose repeats `EMIO_LED0`) as 54 and 55. These are the GPIO numbers for PL LEDs 0 and 1. Why does EMIO numbering start at 54?

    As shown in [Figure 4-1](#fig-4-1), banks 2 and 3 provide the EMIO signals. This design uses EMIO 0 and EMIO 1 in bank 2.

    []{#p83}

    Banks 0 and 1 contain 32 and 22 signals, respectively. Numbering starts at zero, so the first pin of bank 2 is GPIO 54.

    Hold **Ctrl** and click `xgpiops.h` at the top of the file. Line 180 of the header gives the maximum of 118 GPIO pins across the four Zynq banks. The comments below list the ranges and confirm that bank 2 starts at 54. Use these numbers to access EMIO pins just as you would MIO pins.

    ![Figure 4-18 GPIO pin numbering](<RK_7020_Vitis.assets/p83_img1.png>){#fig-4-18 width=92%}

    Lines 28–31 look up the GPIO configuration by device ID, initialize the driver using the base address and check the result.

    `XGpioPs_SetDirectionPin` on line 36 selects input or output. `XGpioPs_SetOutputEnablePin` on line 41 enables the output. `XGpioPs_WritePin` on line 47 sets the initial LED state. Use the same Ctrl-click technique to inspect the function definitions.

    In `main`, a `switch` statement generates the chase pattern. The preceding MIO example controlled individual bits. This example writes a pattern to the entire bank containing the selected pin. For EMIO, select bank 2 or 3 as appropriate.

    The application prints the LED states over the serial port as the LEDs flash. Build the application and download it to the Zynq device. The serial output is shown below.

    ![Figure 4-19 LED states on the serial console](<RK_7020_Vitis.assets/p83_img2.png>){#fig-4-19 width=92%}

## 4.6 Summary {#ch4-s6}

This chapter routed signals to the PL LED pins through EMIO and used a C `switch` statement to produce a running-light pattern.

[]{#p84}

# Chapter 5. GPIO – Controlling LEDs with Push Buttons {#ch5}

Chapters 3 and 4 introduced MIO and EMIO outputs for driving LEDs. Here we use MIO and EMIO inputs to control the PS and PL LEDs, respectively.

## 5.1 Objective {#ch5-s1}

The PS and PL sides each have two buttons and two LEDs. Use the PS buttons to control the PS LEDs and the PL buttons to control the PL LEDs.

## 5.2 Hardware design {#ch5-s2}

The LED circuits are the same as in Chapters 3 and 4. The following figure shows the button circuit.

![Figure 5-1 Push-button circuit](<RK_7020_Vitis.assets/p84_img1.png>){#fig-5-1 width=51%}

The FPGA input reads high when the button is released. Pressing the button closes the circuit and pulls the input low. The 4.7 kΩ resistor limits current to protect the circuit. The parallel 100 nF capacitor filters contact bounce when the button is pressed or released.

[]{#p85}

## 5.3 Creating the Vivado project {#ch5-s3}

Start from the experiment on controlling LEDs via EMIO. Import its Tcl file to recreate the block design quickly.

1.  Create a Vivado project, open the PS IP core and select the option to import a Tcl configuration file.

    ![Figure 5-2 Selecting a configuration file](<RK_7020_Vitis.assets/p85_img1.png>){#fig-5-2 width=92%}

2.  Select the Tcl file from the EMIO LED experiment and click **OK**.

    ![Figure 5-3 Importing the Tcl file](<RK_7020_Vitis.assets/p85_img2.png>){#fig-5-3 width=92%}

3.  The same PS peripherals as in the EMIO LED experiment should now be enabled.

    ![Figure 5-4 Peripheral settings from the EMIO LED experiment](<RK_7020_Vitis.assets/p85_img3.png>){#fig-5-4 width=90%}

4.  []{#p86}Select **MIO Configuration** on the left. On the right, expand **GPIO**, enable **EMIO** and set the width to 4. This routes 4 one-bit GPIO signals to PL pins.

    ![Figure 5-5 Enabling EMIO GPIO](<RK_7020_Vitis.assets/p86_img1.png>){#fig-5-5 width=92%}

    The **EMIO GPIO (Width)** setting specifies the number of PL I/O ports to expose. For 4 ports, select 4.

5.  After configuration, the ZYNQ7 Processing System block in the Diagram window has a new `GPIO_0` port.

    ![Figure 5-6 GPIO interface routed through EMIO](<RK_7020_Vitis.assets/p86_img2.png>){#fig-5-6 width=92%}

6.  Move the pointer to the port indicated by the arrow. When it changes to a pencil, select the port, right-click and choose **Make External**, or press **Ctrl+T**.

    []{#p87}

    ![Figure 5-7 Make External](<RK_7020_Vitis.assets/p87_img1.png>){#fig-5-7 width=92%}

    The ZYNQ7 Processing System now exposes an interface named `GPIO_0_0`.

    ![Figure 5-8 External GPIO interface](<RK_7020_Vitis.assets/p87_img2.png>){#fig-5-8 width=84%}

    Select the interface and rename it `GPIO_KEY_LED` in **External Interface Properties** on the left.

    ![Figure 5-9 Renaming the interface](<RK_7020_Vitis.assets/p87_img3.png>){#fig-5-9 width=69%}

7.  No additional IP is required. Press **Ctrl+S** to save the diagram, then save the Zynq configuration as a Tcl file for reuse.

    []{#p88}

    ![Figure 5-10 Saving the configuration as a Tcl file](<RK_7020_Vitis.assets/p88_img1.png>){#fig-5-10 width=92%}

8.  Generate the top-level HDL wrapper as described in the Hello World experiment.

    ![Figure 5-11 Generating the top-level HDL wrapper](<RK_7020_Vitis.assets/p88_img2.png>){#fig-5-11 width=56%}

9.  Assign the PL ports using an XDC file, just as in an FPGA design. The required constraints are shown below.

    ![Figure 5-12 PL button and LED pin constraints](<RK_7020_Vitis.assets/p88_img3.png>){#fig-5-12 width=92%}

10. Generate the bitstream. When exporting the hardware, select **Include bitstream** and click **Next**.

    []{#p89}

    ![Figure 5-13 Selecting Include bitstream](<RK_7020_Vitis.assets/p89_img1.png>){#fig-5-13 width=92%}

    Whenever the design uses PL pins or implements functional blocks in the PL, generate a bitstream and include it in the hardware export.

11. Export the XSA file as shown below.

    ![Figure 5-14 Exporting the XSA file](<RK_7020_Vitis.assets/p89_img2.png>){#fig-5-14 width=92%}

## 5.4 Creating the Vitis project {#ch5-s4}

Create the platform and project as in the EMIO LED experiment.

1.  Right-click `GPIO_EMIO/src` and choose **New → File**. The source gives this path here and uses `KEY_LED/src` in step 3.

    []{#p90}

    ![Figure 5-15 Creating a source file](<RK_7020_Vitis.assets/p90_img1.png>){#fig-5-15 width=89%}

2.  Enter `main.c` in **File name** and click **Finish**.

    ![Figure 5-16 Setting the file name](<RK_7020_Vitis.assets/p90_img2.png>){#fig-5-16 width=85%}

3.  The file `main.c` appears under `KEY_LED/src` on the left and opens in the Vitis editor. Enter the following code.

    ```c
    #include "xparameters.h"
    #include "xstatus.h"
    #include <xil_printf.h>
    #include "xgpiops.h"
    #include "sleep.h"

    //define GPIO_DEVICE_ID
    ```

    []{#p91}

    ```c
    #define GPIO_DEVICE_ID  XPAR_XGPIOPS_0_DEVICE_ID

    #define MIO_LED1       8
    #define MIO_LED2       7
    #define MIO_KEY1       0
    #define MIO_KEY2       12

    #define EMIO_LED1      54
    #define EMIO_LED2      55
    #define EMIO_KEY1      57
    #define EMIO_KEY2      56

    XGpioPs Gpio;   /* The driver instance for GPIO Device. */
    XGpioPs_Config *ConfigPtr;

    int main(void)
    {
        print("GPIO KEY LED Test! \r\n");

        int Status;

        ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID);
        Status = XGpioPs_CfgInitialize(&Gpio,
    ConfigPtr,ConfigPtr->BaseAddr);

        if (Status != XST_SUCCESS)
        {
           return XST_FAILURE;
        }

        //Set the direction for the pin to be output
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED1, 1);
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED2, 1);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_LED1, 1);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_LED2, 1);

        //Enable the Output enable for the LED Pin.
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED1, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED2, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LED1, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LED2, 1);
    ```

    []{#p92}

    ```c
    //Set the direction for the pin to be input
        XGpioPs_SetDirectionPin(&Gpio, MIO_KEY1, 0);
        XGpioPs_SetDirectionPin(&Gpio, MIO_KEY2, 0);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_KEY1, 0);
        XGpioPs_SetDirectionPin(&Gpio, EMIO_KEY2, 0);

        //Enable the Output enable for the KEY Pin.
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED1, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED2, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_KEY1, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_KEY2, 1);

        //set LED initial state
        XGpioPs_WritePin(&Gpio, MIO_LED1, 0x0);
        XGpioPs_WritePin(&Gpio, MIO_LED2, 0x0);
        XGpioPs_WritePin(&Gpio, EMIO_LED1, 0x0);
        XGpioPs_WritePin(&Gpio, EMIO_LED2, 0x0);

        while(1)
        {
           //MIO
           XGpioPs_WritePin(&Gpio, MIO_LED1, ~XGpioPs_ReadPin(&Gpio,
    MIO_KEY1));
           XGpioPs_WritePin(&Gpio, MIO_LED2, ~XGpioPs_ReadPin(&Gpio,
    MIO_KEY2));
           //EMIO
           XGpioPs_WritePin(&Gpio, EMIO_LED1, ~XGpioPs_ReadPin(&Gpio,
    EMIO_KEY1));
           XGpioPs_WritePin(&Gpio, EMIO_LED2, ~XGpioPs_ReadPin(&Gpio,
    EMIO_KEY2));
        }
    }
    ```

    Lines 10–13 specify the MIO pins connected to the PS buttons and LEDs. These assignments appear in the board schematic.

    Lines 15 and 16 assign GPIO 54 and 55 to PL LEDs 1 and 2, respectively. Lines 17 and 18 assign GPIO 57 and 56 to PL buttons 1 and 2, respectively.

    In lines 68–76, a `while` loop repeatedly reads each button, inverts the value and writes it to the corresponding LED.

    []{#p93}

    As the listing shows, EMIO and MIO use the same GPIO operations. Select the appropriate GPIO number.

4.  Build the program and download it to the Zynq device. The serial console displays the following output.

    ![Figure 5-17 Serial output](<RK_7020_Vitis.assets/p93_img1.png>){#fig-5-17 width=92%}

    Initially, all PS and PL LEDs are off. Press any button to turn on the LED above it. Release the button to turn the LED off.

## 5.5 Summary {#ch5-s5}

This experiment routes the PL button inputs `PL_KEY1` and `PL_KEY2` through EMIO to control PL LEDs 1 and 2.

Here the PS buttons control the PS LEDs and the PL buttons control the PL LEDs. Since EMIO and MIO work the same way, could you use the PS buttons to control the PL LEDs, or the PL buttons to control the PS LEDs?

[]{#p94}

# Chapter 6. GPIO: Key Interrupt Experiment {#ch6}

An interrupt is a signal that notifies the processor to handle an unexpected event when that event, meeting given conditions, occurs. Interrupts can be generated by hardware processing units and external devices, and also by the software itself. For hardware, an interrupt signal is an asynchronous signal generated by some processing unit to attract the processor's attention. For software, an interrupt is also an asynchronous event, used to notify the processor that the execution of code needs to change.

This chapter covers the use of interrupt signals of the MIO and EMIO interfaces of the GPIO.

## 6.1 Introduction to Interrupts {#ch6-s1}

When the processor receives an interrupt, it stops the task it is currently doing and jumps to the place where the interrupt needs to be handled. This is the opposite of polling, in which software obtains the state of a device synchronously. With interrupts, the processor does not need to poll the device's I/O ports continuously to see whether something needs handling; the device itself interrupts the processor. Interrupts (mainly hardware interrupts) can be further classified into the following types:

- Maskable interrupts (IRQ): can be switched off by setting a bit mask in the interrupt mask register. The event source that triggers a maskable interrupt is not always important. The programmer has to decide whether the event should make the program jump to the place where it needs to be handled. Devices that use maskable interrupts include timers, comparators and ADCs.

- Non-maskable interrupts (NMI): cannot be switched off by setting a bit mask in the interrupt mask register. These are interrupts that cannot be ignored. NMI events include power-up, an external reset (with a real button) and serious device failures.

- Inter-processor interrupts (IPI): in a multiprocessor system, one processor may need to interrupt the operation of another processor. In this case an IPI is generated, to allow communication or synchronization between the processors.

The PS part of the ZYNQ chip is based on an ARM architecture that uses a dual-core Cortex-A9 processor and the GIC pl390 interrupt controller. The interrupt structure is closely linked to the CPUs and accepts interrupts from the I/O peripherals (IOP) and the programmable logic (PL). The interrupt controller architecture is shown in the figure below:

![Figure 6-1 Interrupt controller architecture](<RK_7020_Vitis.assets/p94_img1.png>){#fig-6-1 width=95%}

[]{#p95}

As the figure shows, the interrupts received by a CPU come from three sources: private peripheral interrupts (PPI), software generated interrupts (SGI) and shared peripheral interrupts (SPI).

Each CPU has a set of private peripheral interrupts, accessed privately through storage registers. The PPIs include the global timer, the private watchdog timer (AWDT), the private timer and FIQ/IRQ from the PL. Software generated interrupts are distributed to one or both CPUs through the SGI distributor. Shared peripheral interrupts are generated by the various I/O and memory controllers in the PS and PL. They are routed to either or both CPUs; SPI interrupts from PS peripherals can also be routed to the PL. Let us look at interrupts further using the system-level interrupt environment in the figure below.

![Figure 6-2 System-level interrupt environment](<RK_7020_Vitis.assets/p95_img1.png>){#fig-6-2 width=92%}

First, the generic interrupt controller. The generic interrupt controller is a central processing hub that enables, disables, masks and prioritizes the interrupt sources sent from the PS and PL to the CPUs. It gathers all interrupt sources before distributing the one with the highest priority to each CPU, and it sends them programmatically to the selected CPU when the CPU interface accepts the next interrupt. In addition, the generic interrupt controller supports the security extensions used to implement a security-aware system. The controller is based on the non-vectored ARM Generic Interrupt Controller Architecture version 1.0 (GIC v1). The GIC registers are accessed through the CPU's private bus, which avoids temporary blocking or bottlenecks in the interconnect and so gives fast read/write responses. The GIC ensures that an interrupt targeted at several CPUs can be taken by only one CPU at a time. Every interrupt source is identified by a unique interrupt ID number and has its own configurable priority and list of target CPUs.

Next we look in turn at software interrupts, CPU private peripheral interrupts and shared peripheral interrupts. Shared interrupts are the most commonly used; once the initialization steps of one kind of interrupt are clear, the other interrupts become easy to understand.

The PS of the ZYNQ integrates a dual-core A9 CPU, so each CPU can generate software interrupts to interrupt itself, the other CPU, or both CPUs at once. The A9 CPU has 16 software interrupts; see [Figure 6-3](#fig-6-3) for details. An SGI is generated by writing the SGI interrupt number and specifying the target CPU (or both CPUs) to the Software Generated Interrupts Register (ICDSGIR). This write is made over the CPU's own dedicated (private) bus. Each CPU has its own set of SGI registers for generating one or more of the 16 software interrupts. An interrupt is cleared by reading the Interrupt Acknowledge Register (ICCIAR) or by writing "1" to the corresponding bit of the Interrupt Clear-Pending Register (ICDICPR).

[]{#p96}

All SGIs are edge-triggered, and their sensitivity type is fixed and cannot be changed. The read-only ICDICFR0 register specifies the sensitivity type of all 16 SGIs.

![Figure 6-3 Software interrupts](<RK_7020_Vitis.assets/p96_img1.png>){#fig-6-3 width=92%}

Each CPU core is also connected to a private group of five peripheral interrupts, shown in [Figure 6-4](#fig-6-4); the sensitivity type of the PPIs is likewise fixed and cannot be changed. Note that the fast interrupt (FIQ) and interrupt (IRQ) signals from the PL are inverted on their way to the PS, before they are sent to the interrupt controller. These signals are therefore active low inside the PL and active high at the PS-PL interface.

![Figure 6-4 Private peripheral interrupts](<RK_7020_Vitis.assets/p96_img2.png>){#fig-6-4 width=92%}

A group of about 60 interrupts from the various modules can be routed to the PL or to one or both of the CPUs; these 60 interrupts are shown in [Figure 6-5](#fig-6-5). The priority of the interrupts targeted at the CPUs and the reception of those interrupts are managed by the interrupt controller. Except for IRQ #61 to #68 and #84 to #91, the sensitivity type of every interrupt is fixed by the request source and cannot be changed. The GIC must be programmed to match this. The Boot ROM does not program these registers. Therefore the Vitis device drivers must program the GIC to match these sensitivity types.

For interrupts of the level-sensitive type, the request source must provide the interrupt handler with a mechanism to clear the interrupt after it has been acknowledged. This requirement applies to any IRQF2P \[n\] (from the PL) with the high-level-sensitive type. For rising-edge-sensitive interrupts, the request source must provide a pulse wide enough for the GIC to capture. This is usually at least 2 CPU\_2x3x cycles. This requirement applies to any IRQF2P \[n\] (from the PL) with the rising-edge sensitivity type.

```{=typst}
#block(breakable: false, width: 100%)[
#set align(center)
```

[]{#p97}

![](<RK_7020_Vitis.assets/p97_img1.png>){width=92%}

![Figure 6-5 Shared peripheral interrupts (SPI) of the PS and PL](<RK_7020_Vitis.assets/p97_img2.png>){#fig-6-5 width=92%}

```{=typst}
]
```

Each interrupt has its own ID number. The ID number is mainly used as the input parameter when the interrupt is initialized, to tell the interrupt system which interrupt is currently being used.

If you are not familiar with how interrupts work, refer to the ZYNQ manual (document number UG585), which describes in detail how each kind of interrupt is used.

[]{#p98}

## 6.2 Experiment Task {#ch6-s2}

The experiment task of this chapter is to use the PS-side user key KEY1 on the development board to switch the PS-side LED1 on the development board on and off through an interrupt.

## 6.3 Hardware Design {#ch6-s3}

The hardware circuit design of the LEDs and keys was introduced in the previous chapters, so it is not repeated in this chapter.

## 6.4 Creating the Vivado Project {#ch6-s4}

The Vivado part of this experiment can be built on the "GPIO: Key-Controlled LED" experiment: by importing the TCL file of the "GPIO: Key-Controlled LED" experiment you can quickly build the BD project. The Vivado part is identical, so it is not described again.

## 6.5 Creating the Vitis Project {#ch6-s5}

Creating the Vitis project is the same as in the "EMIO-controlled LED" experiment; the earlier steps such as creating the platform are not repeated.

1.  Create a new source file. First right-click the KEY\_INTERRUPT\_LED/src directory and select New -\> File, as shown below:

    ![Figure 6-6 Creating a new source file](<RK_7020_Vitis.assets/p98_img1.png>){#fig-6-6 width=92%}

2.  In the add-source-file dialog shown below, enter the file name "main.c" in the File name field, then click the "Finish" button.

    []{#p99}

    ![Figure 6-7 Setting the file information](<RK_7020_Vitis.assets/p99_img1.png>){#fig-6-7 width=83%}

3.  Many people will feel quite lost the first time they meet a new PS-side embedded project. Xilinx is very considerate here and provides corresponding examples so that newcomers to the PS side can get started quickly. For this interrupt experiment, first look at the example provided by Xilinx: open the BSP and select the interrupt example, as shown in [Figure 6-8](#fig-6-8):

    ![Figure 6-8 Opening the examples provided by Xilinx](<RK_7020_Vitis.assets/p99_img2.png>){#fig-6-8 width=92%}

    []{#p100}

    Then select the interrupt example in the pop-up window, as shown in [Figure 6-9](#fig-6-9):

    ![Figure 6-9 Selecting the GPIO interrupt example](<RK_7020_Vitis.assets/p100_img1.png>){#fig-6-9 width=92%}

4.  Wait for Vitis to create the example automatically. Once the example is open, you can take a quick look at how an interrupt is handled. Go straight to the main function: you can see that it first initializes the peripheral, then initializes the interrupt, and then produces output. With the working process of the interrupt basically clear, you can follow this pattern to write your own interrupt handling code.

    ![Figure 6-10 GPIO interrupt handling example](<RK_7020_Vitis.assets/p100_img2.png>){#fig-6-10 width=92%}

5.  Since the experiment task is to control the level of the PS-side LED1 pin by means of an interrupt, we can define our own function that sets up the interrupt system and an interrupt handler. The interrupt-system setup function can associate the interrupt handler, so that when an interrupt is detected the program enters the interrupt handler. The main job of the interrupt-system setup function is to initialize the interrupt controller, set up and enable exception handling, enable interrupts from the interrupt source, set the interrupt trigger type, and associate the interrupt handler.

    []{#p101}

    The interrupt handler can carry out the function we want to implement when an interrupt is detected. Because the code is long, it is not pasted here in full; only the key interrupt function is explained. The code is as follows:

    ```c
    static int SetupInterruptSystem(XScuGic *GicInstancePtr, XGpioPs *Gpio,
                                    u32 Input_Bank_Pin,u16 GpioIntrId)
    {
        int Status;

        XScuGic_Config *IntcConfig; /* Instance of the interrupt controller */

        //1. Initialize the exception handling mechanism
        Xil_ExceptionInit();

        //2. Initialize the interrupt controller
        IntcConfig = XScuGic_LookupConfig(INTC_DEVICE_ID);
        if (NULL == IntcConfig) {
            return XST_FAILURE;
        }

        Status = XScuGic_CfgInitialize(GicInstancePtr, IntcConfig,
                        IntcConfig->CpuBaseAddress);
        if (Status != XST_SUCCESS) {
            return XST_FAILURE;
        }

        //3. Register the exception handling callback function
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                    (Xil_ExceptionHandler)XScuGic_InterruptHandler,
                    GicInstancePtr);
        Xil_ExceptionEnable();

        //4. Enable the GPIO interrupt in the GIC
        XScuGic_Enable(GicInstancePtr,GpioIntrId);
        //4. Register the handler for the corresponding GIC interrupt ID.
        Status = XScuGic_Connect(GicInstancePtr, GpioIntrId,
                    (Xil_ExceptionHandler)IntrHandler,
                    (void *)Gpio);

        if (Status != XST_SUCCESS) {
            return Status;
        }

    ```

    []{#p102}

    ```c
        //5. Set the GPIO interrupt trigger type
        XGpioPs_SetIntrTypePin(Gpio, Input_Bank_Pin, XGPIOPS_IRQ_TYPE_EDGE_FALLING);
        //6. Enable the GPIO interrupt
        XGpioPs_IntrEnablePin(Gpio, Input_Bank_Pin);

        return XST_SUCCESS;
    }
    ```

    This code implements an interrupt-system setup function that is common in PS systems. It initializes the interrupt controller (GIC) and the GPIO interrupt configuration, and so finally achieves triggering and handling an interrupt through a GPIO pin.

    First, Xil\_ExceptionInit is called to initialize the system's exception handling mechanism and prepare the interrupt system for operation. This is the basic step of the exception and interrupt mechanism; it ensures that the system can respond correctly to interrupts/exceptions generated by hardware or software.

    Next, the GIC configuration for the device ID is initialized and the GIC interrupt handler is enabled.

    Then, the GPIO interrupt configuration is set and the exception handler is registered.

    Finally, the interrupt is enabled for the specific GPIO pin; after detection, an interrupt is raised when the condition is met.

    In summary, the interrupt configuration flow is:

    a.  **Initialize the exception handling mechanism:** make sure the system can respond to exceptions/interrupts.

    b.  **Initialize the GIC interrupt controller:** configure the basic functions of the interrupt controller.

    c.  **Register the global interrupt dispatch handler:** allow interrupts to be captured and dispatched to the specific handler functions.

    d.  **Configure the GPIO interrupt in the GIC:** set the interrupt ID and bind it to the specific handler function.

    e.  **Set the GPIO interrupt trigger condition:** specify the trigger type of the GPIO pin (for example, falling edge).

    f.  **Enable the GPIO interrupt:** start listening for interrupts on the specified GPIO pin.

6.  After compiling the program, download the code to the ZYNQ. When the download has finished, each time the key is pressed the LED toggles on and off, and the serial output is as follows:

    ![Figure 6-11 Serial output when the key is pressed](<RK_7020_Vitis.assets/p102_img1.png>){#fig-6-11 width=73%}

## 6.6 Chapter Summary {#ch6-s6}

Compared with the "GPIO: MIO-Controlled LED Experiment", the main difference in this chapter is that the on/off state of the LED is controlled by means of an interrupt. Interrupts are used very often in embedded development; here you should learn how to use interrupts, how to configure the interrupt controller, and how to associate the interrupt handler.

[]{#p103}

# Chapter 7. AXI GPIO Key-Controlled LED Experiment {#ch7}

In the "EMIO key-controlled LED experiment", interaction between the PS side and the PL side was implemented through EMIO, but the main connection between the PS and the PL is a set of AXI interfaces. The AXI interconnect interfaces act as the bridge between the ZYNQ PS and PL, allowing the two to work together and so form a complete, highly integrated system.

In this chapter the AXI GPIO IP core is instantiated on the PL side, and the PS communicates with the AXI GPIO module in the PL through the AXI4-Lite interface.

## 7.1 Introduction to AXI GPIO {#ch7-s1}

The AXI GPIO IP core provides a general-purpose input/output interface for the AXI interface. Unlike the GPIO on the PS side, AXI GPIO is a soft core (Soft IP): no such hardware circuit exists in the ZYNQ chip when it leaves the factory; instead it is a functional module implemented by the user by configuring the logic resources of the PL side. The GPIO on the PS side, by contrast, is a hard core (Hard IP): a functional circuit implemented in the silicon during production.

AXI GPIO can be configured as single-channel or dual-channel, and the width of each channel can be set separately. In addition, by enabling or disabling the tri-state buffers, the ports of AXI GPIO can be configured dynamically as input or output interfaces. The block diagram of its top-level module is shown below:

![Figure 7-1 AXI GPIO block diagram](<RK_7020_Vitis.assets/p103_img1.png>){#fig-7-1 width=92%}

As [Figure 7-1](#fig-7-1) shows, the left side of the module implements a 32-bit AXI4-Lite slave interface, through which the master accesses the registers of each channel inside AXI GPIO. When a signal input on the right-hand interface changes, the module can also generate an interrupt signal (ip2intc\_irpt) to the master. However, the interrupt control function of the module is enabled only if "Enable Interrupt" is selected when the IP core is configured.

[]{#p104}

## 7.2 Experiment Task {#ch7-s2}

Use an AXI GPIO interrupt from the PL pushbutton PL_KEY1 to toggle PS LED1.

## 7.3 Creating the Vivado Project {#ch7-s3}

The earlier chapters describe the LED and button circuits. Connect PL_KEY1 to the AXI GPIO input. Route the PS GPIO output to `PS_LED1` via MIO. The AXI GPIO core uses PL resources. Connect its interrupt output to the generic interrupt controller (GIC) in the PS. The PS exchanges data with the PL through `M_AXI_GP0`.

![Figure 7-2 System block diagram](<RK_7020_Vitis.assets/p104_img1.png>){#fig-7-2 width=92%}

M\_AXI\_GP0 on the PS side acts as the master port and is connected to the AXI GPIO IP core on the PL side over the AXI4-Lite bus. The AXI interconnect IP (AXI Interconnect) is used to connect AXI memory-mapped master devices and slave devices. The generic interrupt controller (GIC) manages the interrupts from the PS or the PL and sends them to the CPU.

1.  First create a Vivado project named "AXI\_GPIO", then create a Block Design (system.bd) and add the ZYNQ7 Processing System module. Next, load the TCL file from Chapter 6 directly to build the project quickly. Pay special attention: the PS-PL interface signals that were removed in the first "Hello World experiment" — after the project has been restored from the TCL file, the interrupt interface signals must be enabled.

    Because this experiment uses an interrupt from the PL side, click the "Interrupts" tab on the left of the ZYNQ7 processing system configuration page to configure interrupts. Then, in the interrupt configuration page on the right, check "Fabric Interrupts" and "IRQ F2P\[15:0\]" under PL-PS Interrupt ports, as shown in the figure below.

    []{#p105}

    ![Figure 7-3 PS interrupt configuration page](<RK_7020_Vitis.assets/p105_img1.png>){#fig-7-3 width=92%}

    Finally click "OK" in the lower right corner; the ZYNQ processing system for this experiment is now configured.

    ![Figure 7-4 ZYNQ7 module interfaces](<RK_7020_Vitis.assets/p105_img2.png>){#fig-7-4 width=64%}

2.  Compared with the previous experiments, Figure 7-4 has some additional interface signals. They are the signals the PS needs to communicate with the PL side over the AXI interface:

    **M\_AXI\_GP0** is a General Purpose AXI interface consisting of a group of signals. The initial letter M means that the PS acts as the master and the peripheral in the PL acts as the slave. M\_AXI\_GP0\_ACLK on the left is the global clock signal of this interface. It is an input signal, and all signals of the M\_AXI\_GP0 interface are sampled on the rising edge of this global clock.

    **FCLK\_CLK0** is a clock signal output by the PS; it serves as the clock source for the peripheral modules in the PL. This clock is generated by the IO PLL in the PS, and its frequency can range from 0.1 to 250 MHz. When the ZYNQ7 PS is configured, this clock defaults to 50 MHz.

    **FCLK\_RESET0\_N** is the global reset signal output from the PS to the PL, active low.

    **IRQ\_F2P\[0:0\]** is the interrupt signal output from the PL to the PS.

    After the settings are complete, save the ZYNQ configuration as a TCL file so that the project can easily be restored next time.

3.  Next, add the PL-side AXI GPIO IP core to the Block Design: right-click a blank area of the Diagram window and select "Add IP". Search for "AXI GPIO" in the IP catalog that pops up, and finally double-click "AXI GPIO" in the search results to add it to the design, as shown below:

    []{#p106}

    ![Figure 7-5 Adding the AXI GPIO IP core](<RK_7020_Vitis.assets/p106_img1.png>){#fig-7-5 width=47%}

4.  After it has been added, the Diagram window looks as shown below. Click the place marked 1 in [Figure 7-6](#fig-7-6), make sure processing\_system7\_0 is checked on the left of the dialog that pops up, and then click "OK". This step brings out the DDR and FIXED\_IO ports of the ZYNQ7 PS module.

    After clicking 2, simply check the box on the left and click OK, and the IP is connected automatically.

    ![Figure 7-6 Adding AXI GPIO](<RK_7020_Vitis.assets/p106_img2.png>){#fig-7-6 width=92%}

5.  When the connection is complete, right-click a blank area of the Diagram window and select "Regenerate Layout" to re-lay out the design. The design after re-layout is shown below:

    ![Figure 7-7 Design after re-layout](<RK_7020_Vitis.assets/p106_img3.png>){#fig-7-7 width=92%}

    []{#p107}

    As the figure above shows, after automatic connection was run the tool added two IP cores automatically: the AXI interconnect (AXI Interconnect) and the processor system reset (Processor System Reseet, sic: Processor System Reset).

    The AXI Interconnect IP core connects one (or more) AXI memory-mapped master devices to one (or more) memory-mapped slave devices. Let us explain the term interconnect here: an interconnect is in fact a switch that manages and directs the communication between the AXI interfaces connected to it. The two groups of signal lines highlighted in orange in [Figure 7-7](#fig-7-7) (sic: the AXI connections are blue there, not orange) show that in this design the AXI interconnect implements a one-to-one connection from the master device (ZYNQ7 PS) to the slave device (AXI GPIO). It can also implement one-to-many, many-to-one and many-to-many AXI interface connections.

    The Processor System Reseet IP core provides the reset signals for the whole processor system. It handles the various reset conditions at its inputs and generates the corresponding reset signals at its outputs. In this experiment, Processor System Reseet receives the asynchronous reset signal FCLK\_RESET0\_N output by the ZYNQ7 PS and generates a reset signal peripheral\_aresetn synchronized to the PL clock source FCLK\_CLK0, which resets the peripheral modules on the PL side, as shown below:

    ![Figure 7-8 Processor System Reset](<RK_7020_Vitis.assets/p107_img1.png>){#fig-7-8 width=82%}

    Finally, let us look at the clock signals in the design, as shown below:

    ![Figure 7-9 Clock signals](<RK_7020_Vitis.assets/p107_img2.png>){#fig-7-9 width=83%}

    As [Figure 7-9](#fig-7-9) shows, the clock interfaces of all peripheral modules on the PL side are connected to the clock signal FCLK\_CLK0 output by the ZYNQ7 PS. Note that this clock is also connected to the M\_AXI\_GP0\_ACLK port on the PS side, as the global clock signal of the AXI GP interface.

6.  You may already have noticed that the interrupt interface IRQ\_F2P of the ZYNQ7 PS module was not connected automatically; we have to connect it by hand. Before that, we first configure the AXI GPIO module we added and enable its interrupt function. Double-click the AXI GPIO IP core to open its configuration page as shown below, and change the two places marked with red boxes. First set the width of the GPIO interface, "GPIO Width", which supports up to 32 bits. Only one button is connected, so set the width to 1. The interrupt function must also be enabled, so check "Enable Interrupt".

    []{#p108}

    ![Figure 7-10 AXI GPIO configuration](<RK_7020_Vitis.assets/p108_img1.png>){#fig-7-10 width=92%}

    We can also specify the GPIO as an input or an output interface by checking "All Inputs" or "All Outputs" in the figure. These two options are unchecked by default, so that the interface can be configured dynamically as input or output in the program. Pay attention to the parameter "Default Tri State Value" indicated by arrow 1 (sic: Figure 7-10 shows no arrow 1): it configures the default input/output mode of the GPIO. When it is 0xFFFFFFFF, all bits of the GPIO default to input mode; when it is 0x00000000, all bits of the GPIO default to output mode.

7.  After the AXI GPIO IP core is configured, click "OK" in the lower right corner. Back in the Diagram view you will find that the AXI GPIO IP core has an additional interrupt interface, "ip2intc\_irpt". Place the mouse pointer on this interface; when it turns into a pencil, hold down the left button and connect it to the interrupt interface "IRQ\_F2P" of the ZYNQ7 PS, as shown below:

    ![Figure 7-11 Connecting the interrupt](<RK_7020_Vitis.assets/p108_img2.png>){#fig-7-11 width=92%}

8.  The Block Design is now complete. Right-click a blank area of the Diagram window and select "Validate Design" to validate the design. When validation finishes, a dialog with the message "Validation Successful" shows that the design has no errors; click "OK" to confirm. Finally press the shortcut "Ctrl + S" to save the design. Then generate a top-level wrapper and assign the pin of the PL-side key, as shown below:

    []{#p109}

    ![Figure 7-12 Assigning the key pin](<RK_7020_Vitis.assets/p109_img1.png>){#fig-7-12 width=92%}

9.  After generating the Bitstream, select File \> Export \> Export hardware in the menu bar to export the hardware. The Vivado part of the design is now complete.

## 7.4 Creating the Vitis Project {#ch7-s4}

Creating the Vitis project is the same as in the "GPIO interrupt-controlled LED" experiment; the earlier steps such as creating the platform are not repeated.

1.  Create a new source file. First right-click the AXI\_GPIO\_LED/src directory and select New -\> File, as shown below:

    ![Figure 7-13 Creating a source file](<RK_7020_Vitis.assets/p109_img2.png>){#fig-7-13 width=76%}

2.  In the “Create New File” dialog shown below, enter `main.c` in the “File name” field and click “Finish”.

    []{#p110}

    ![Figure 7-14 Setting the file details](<RK_7020_Vitis.assets/p110_img1.png>){#fig-7-14 width=58%}

3.  The block diagram for this experiment shows how to structure the program. The PL key connects to the AXI GPIO IP core, and the PS LED connects to GPIO via MIO. The program must therefore initialize both the AXI GPIO core and GPIO. It must also initialize the interrupt controller and register the interrupt handler. Whenever the key changes state, the program toggles the LED.

    The interrupt-system setup function registers and enables exception handling, enables interrupts from the source, configures the interrupt, sets its priority and trigger type, and registers the interrupt handler. The handler performs the desired operation when an interrupt occurs.

    Here is the main part of the interrupt code.

    []{#p111}

    ```c
    int setup_interrupt_system(XScuGic *gic_inst_ptr,
                               XGpio *axi_gpio_inst_ptr,
                               u16 AXI_GpioIntrId)
    {
        // Set up and enable IRQ exception handling.
        Xil_ExceptionInit();
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
            (Xil_ExceptionHandler)XScuGic_InterruptHandler,
            gic_inst_ptr);
        Xil_ExceptionEnable();

        // Set priority to 0xA0 and select active-high level triggering.
        XScuGic_SetPriorityTriggerType(gic_inst_ptr,
                                      AXI_GpioIntrId,
                                      0xA0,
                                      0x01);

        // Register the interrupt handler.
        XScuGic_Connect(gic_inst_ptr,
                        AXI_GpioIntrId,
                        (Xil_ExceptionHandler)intr_handler,
                        (void *)axi_gpio_inst_ptr);

        // Enable interrupts from AXI GPIO.
        XScuGic_Enable(gic_inst_ptr, AXI_GpioIntrId);

        // Configure AXI GPIO channel 1 as an input on the PL side.
        XGpio_SetDataDirection(axi_gpio_inst_ptr,
                               KEY_CHANNEL1,
                               1);

        // Enable channel 1 interrupts.
        XGpio_InterruptEnable(axi_gpio_inst_ptr, KEY_CH1_MASK);
        // Enable AXI GPIO interrupts globally.
        XGpio_InterruptGlobalEnable(axi_gpio_inst_ptr);

        return XST_SUCCESS;
    }
    ```

    First, initialize and configure exception handling on the ARM processor, as shown in lines 89 to 93 of the program. The processor supports seven exceptions, each with its own ID. These are reset, undefined instruction, software interrupt, prefetch abort, data abort, interrupt request (IRQ), and fast interrupt request (FIQ). The ID for an IRQ exception is `XIL_EXCEPTION_ID_INT`. Calling `Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT, (Xil_ExceptionHandler)XScuGic_InterruptHandler, &scugic_inst)` registers a handler for IRQ exceptions and connects the GIC interrupt handler to the ARM processor's hardware interrupt logic.

    Also call `Xil_ExceptionEnable()` to enable IRQ exceptions.

    Each interrupt source has a unique interrupt number (ID). See the header file `xparameters_ps.h` for the values. The PL generates 16 shared peripheral interrupts (SPIs), with IDs 61 to 68 and 84 to 91. Line 14 of the program defines the macro `GPIO_INT_ID` for the AXI GPIO interrupt ID. Its value is 61.

    To configure the GIC, first set the priority and request type for the source identified by the interrupt ID. There are 32 priority levels, from 0 (highest) to `0xF8` (248 decimal, lowest), in steps of 8. The supported values are 0, 8, 16, 32, …, 248 (sic: the list skips 24). Interrupt requests can be active-high level-sensitive or rising-edge-sensitive. Line 96 sets the priority to `0xA0` (160 decimal) and the request type to `0x01` (active-high level-sensitive). When AXI GPIO detects a change in the input signal, it therefore asserts an active-high interrupt request.

    []{#p112}

    Next, associate the interrupt ID with its interrupt service routine. Write the `intr_handler()` routine to respond to and handle AXI GPIO interrupts. Also call `XScuGic_Enable(&scugic_inst, GPIO_INT_ID)` to enable the source corresponding to the interrupt ID.

4.  When the program is ready, press Ctrl+S to save `main.c` and build the project. When the build completes, “Build Finished” appears in the Console, and the generated ELF file appears under “Binaries” in the application project. Finally, download the code to the ZYNQ development board. Each press of the PL key toggles the PS LED and prints a message with an incrementing count over the serial port.

    ![Figure 7-15 Serial output each time the PL key is pressed](<RK_7020_Vitis.assets/p112_img1.png>){#fig-7-15 width=92%}

## 7.5 Chapter Summary {#ch7-s5}

Both this experiment and the MIO button interrupt experiment toggle PS LED1. Here the interrupt comes from the AXI GPIO soft core in the PL. The earlier experiment used the PS GPIO peripheral. When building the hardware platform in Vivado, enable `M_AXI_GP0`, `FCLK_CLK0`, `FCLK_RESET0_N` and `IRQ_F2P[0:0]`.

When editing the AXI GPIO soft IP core, use “Default Tri State Value” to set the direction of each of the 32 data bits on each channel.

A value of 1 sets the corresponding bit as an input, and 0 sets it as an output. To use interrupts, be sure to select “Enable Interrupt”.

[]{#p113}

# Chapter 8. Breathing Light with Custom IP {#ch8}

The Create and Package New IP wizard in Vivado makes it easy to create custom IP cores. You can tailor a system to your needs and reuse the design, which greatly simplifies system design and reduces time to market. This chapter explains how to create a custom IP core.

## 8.1 Introduction {#ch8-s1}

Xilinx supplies a wide range of IP cores for arithmetic (multipliers, floating-point operators, etc.) and signal processing (FFT, DDS, etc.). Using these cores speeds up design work. As systems grow more complex, however, the free Xilinx IP cores may no longer meet your needs. You then have to implement the functions yourself. To reuse these modules or their code later, package them as custom IP cores and add them to the Vivado IP catalog. This simplifies system design and reduces time to market.

The Vivado Create and Package New IP wizard can package the current project, a module in the project, or a specified directory as an IP core. It can also create an IP core with an AXI4 interface for communication between the PS and PL. In this experiment we use the common approach of creating a core with an AXI interface. The PS and PL exchange data using the AXI protocol. AXI is a high-performance on-chip bus with high bandwidth and low latency. Later examples cover the protocol in detail. The figure below shows the system block diagram for this experiment.

![Figure 8-1 System block diagram](<RK_7020_Vitis.assets/p113_img1.png>){#fig-8-1 width=92%}

The UART prints messages. The Breath LED IP block is our custom core. The PS sends configuration data to this LED module over the AXI interface to control the PL LED.

## 8.2 Experiment Task {#ch8-s2}

Create a custom LED IP core and write a PS program that makes LED1 on the PL side gradually brighten and dim to produce a breathing light effect. The PS uses the AXI interface to turn the effect on and off and control its frequency.

[]{#p114}

## 8.3 Creating the Vivado Project {#ch8-s3}

1.  Open Vivado. Under “Tasks”, click “Manage IP” and select “New IP Location...” from the menu.

    ![Figure 8-2 Clicking “Manage IP”](<RK_7020_Vitis.assets/p114_img1.png>){#fig-8-2 width=92%}

2.  Click “Next” and configure the Manage IP settings. Specify the project path in “IP location” and leave the other settings at their defaults. Click “Finish” to create the Manage IP project, as shown in [Figure 8-3](#fig-8-3). The “Part” field specifies the device on the development board. Leave the default for now, as you will specify the part again in a later project.

    ![Figure 8-3 IP settings](<RK_7020_Vitis.assets/p114_img2.png>){#fig-8-3 width=92%}

3.  Once the project is ready, start the Create and Package New IP wizard. From the “Tools” menu, select “Create and Package New IP...” and click “Next” in the wizard, as shown in Figures 8-4 and 8-5.

    ![Figure 8-4 Selecting the Create and Package New IP wizard](<RK_7020_Vitis.assets/p114_img3.png>){#fig-8-4 width=92%}

    []{#p115}

    ![Figure 8-5 IP packaging wizard](<RK_7020_Vitis.assets/p115_img1.png>){#fig-8-5 width=91%}

4.  Choose whether to package existing IP or create an IP core with an AXI4 interface. For this experiment, select “Create a new AXI4 peripheral” (sic: the text reads “Creat anew AXI4 peripheral”) and click “Next”.

    ![Figure 8-6 IP packaging options](<RK_7020_Vitis.assets/p115_img2.png>){#fig-8-6 width=92%}

5.  The next screen sets the IP core's “Name”, “Version”, “Display name”, “Description”, and “IP location”. Since the core produces a breathing light effect on the PL LED, enter `breath_led_ip` in “Name”. The “Display name” changes automatically to `breath_led_ip_v1.0`. Leave the other settings at their defaults and click “Next”.

    []{#p116}

    ![Figure 8-7 IP parameter settings](<RK_7020_Vitis.assets/p116_img1.png>){#fig-8-7 width=92%}

6.  Configure the AXI interface as shown below.

    ![Figure 8-8 AXI interface settings](<RK_7020_Vitis.assets/p116_img2.png>){#fig-8-8 width=92%}

7.  The final screen summarizes the peripheral and lists the next steps. Keep the default selection, “Add IP to the repository”, and click “Finish” to create and package the IP core.

    []{#p117}

    ![Figure 8-9 Summary of IP creation and packaging](<RK_7020_Vitis.assets/p117_img1.png>){#fig-8-9 width=92%}

    In the IP Catalog, look under “User Repository” > “AXI Peripheral” for the newly added core, `breath_led_ip_v1.0`.

    ![Figure 8-10 Newly added IP core](<RK_7020_Vitis.assets/p117_img2.png>){#fig-8-10 width=92%}

8.  Now edit the `breath_led_ip_v1.0` core. Right-click it, select “Edit in IP Packager”, and click “OK” in the dialog that opens, as shown in [Figure 8-11](#fig-8-11).

    ![Figure 8-11 Opening the IP core editor](<RK_7020_Vitis.assets/p117_img3.png>){#fig-8-11 width=92%}

9.  A new project opens as shown below.

    []{#p118}

    ![Figure 8-12 IP core editor](<RK_7020_Vitis.assets/p118_img1.png>){#fig-8-12 width=92%}

10. Double-click `breath_led_ip_v1_0` as shown below.

    ![Figure 8-13 Double-clicking `breath_led_ip_v1_0`](<RK_7020_Vitis.assets/p118_img2.png>){#fig-8-13 width=84%}

11. The `breath_led_ip_v1_0_S0_AXI` module implements register reads and writes using the AXI4 protocol. Only minor changes are needed to control the breathing light effect on the PL LED. Figures 8-14 and 8-15 show portions of the code that writes data to the registers and reads it back.

    ![Figure 8-14 Register write code](<RK_7020_Vitis.assets/p118_img3.png>){#fig-8-14 width=92%}

    []{#p119}

    ![Figure 8-15 Register read code](<RK_7020_Vitis.assets/p119_img1.png>){#fig-8-15 width=92%}

12. We defined four registers in the Create and Package New IP wizard. In the code, `slv_reg0` through `slv_reg3` hold the data at register addresses 0 through 3, respectively. To control the breathing light, instantiate the breathing light module and connect the data at the corresponding register addresses to the module's control ports.

    Now edit the code. Add the following line at line 7.

    ```verilog
    parameter START_FREQ_STEP = 10'd1,
    ```

    Add the following line at line 18.

    ```verilog
    output led,
    ```

    ![Figure 8-16 Editing `breath_led_ip_v1_0_S0_AXI.v` (sic: the module in the screenshot uses `S00_AXI`)](<RK_7020_Vitis.assets/p119_img2.png>){#fig-8-16 width=69%}

13. At line 401, also instantiate the module defined in `breath_led.v` as shown below.

    ![Figure 8-17 Adding the breathing light module instance](<RK_7020_Vitis.assets/p119_img3.png>){#fig-8-17 width=92%}

    []{#p120}

    In the code, `slv_reg0` and `slv_reg1` hold the data at register addresses 0 and 1, respectively. The data at address 0 controls the breathing light enable signal (`sw_ctrl`). The most significant bit at address 1 enables the frequency setting (`set_en`), and the low 10 bits set the frequency step (`set_freq_step`).

14. The project still lacks `breath_led.v`, which implements the breathing light effect. This code is adapted from the breathing light experiment. Add the supplied source file to the project. The resulting project is shown below.

    ![Figure 8-18 Adding the breathing light source file](<RK_7020_Vitis.assets/p120_img1.png>){#fig-8-18 width=84%}

15. To configure IP packaging, switch to the “Package IP” tab. If you accidentally closed it, reopen it by opening `component.xml` under “IP-XACT”.

    ![Figure 8-19 Package IP tab](<RK_7020_Vitis.assets/p120_img2.png>){#fig-8-19 width=92%}

16. Click “File Groups”, then click “Merge changes from File Groups Wizard” (sic: the text reads “GileGroups”).

    []{#p121}

    ![Figure 8-20 File Groups view](<RK_7020_Vitis.assets/p121_img1.png>){#fig-8-20 width=92%}

    You can now see the three project modules under “Verilog Synthesis”.

17. Click “Customization Parameters”, then click “Merge changes from Customization Parameters Wizard”.

    ![Figure 8-21 Customization Parameters view](<RK_7020_Vitis.assets/p121_img2.png>){#fig-8-21 width=92%}

18. Add the parameter shown below.

    ![Figure 8-22 Adding a parameter](<RK_7020_Vitis.assets/p121_img3.png>){#fig-8-22 width=92%}

    Select “Specify Range” to set the parameter range. Set “Type” to “Range of integers”, “Minimum” to 1, “Maximum” to 10, and “Default Value” to 1. Click “OK”.

    []{#p122}

    ![Figure 8-23 Modifying the Verilog parameter](<RK_7020_Vitis.assets/p122_img1.png>){#fig-8-23 width=92%}

19. []{#p123}Click “Customization GUI”. In the “Layout” view, drag the parameters under “Page 0” to change where they appear in the GUI.

    ![Figure 8-24 Dragging a parameter](<RK_7020_Vitis.assets/p123_img1.png>){#fig-8-24 width=92%}

20. Click “Review and Package”, then click “IP has been modified” to update the summary. Finally, click “Re-Package IP”.

    ![Figure 8-25 Review and Package view](<RK_7020_Vitis.assets/p123_img2.png>){#fig-8-25 width=92%}

21. Once the IP core is packaged, Vivado automatically generates `.c` and `.h` files in the core's directory so you can work with the core in Vitis.

    ![Figure 8-26 Files generated by Vivado](<RK_7020_Vitis.assets/p123_img3.png>){#fig-8-26 width=92%}

22. You must modify the statements in the `Makefile` shown above. Otherwise, if you export the hardware file (.xsa) containing this IP to Vitis, building the Vitis project produces the error “fatal error: xparameters.h: No such file or directory”.

    []{#p124}

    Open the original Makefile to see the following contents.

    ```text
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

23. In the Manage IP project window, choose “File” → “Close Project”.

    []{#p125}

    ![Figure 8-27 Closing the project](<RK_7020_Vitis.assets/p125_img1.png>){#fig-8-27 width=68%}

24. Create a Vivado project named `custom_pwm_ip`. We will skip the familiar project creation steps. Before proceeding, add the IP core you customized in steps 1 to 23 to the project's IP repository. Choose “Tools” → “Settings...”.

    ![Figure 8-28 Opening the settings window](<RK_7020_Vitis.assets/p125_img2.png>){#fig-8-28 width=80%}

25. []{#p126}Under “IP”, click “Repository”, then click “+” to add the custom IP core.

    ![Figure 8-29 Adding an IP repository](<RK_7020_Vitis.assets/p126_img1.png>){#fig-8-29 width=92%}

    In the dialog that opens, select `../Custom_ip/ip_repo/breath_led_ip_1.0` and click “Select”. The next dialog lists the IP core that Vivado detected. Click “OK” to add it.

    ![Figure 8-30 Adding the IP core](<RK_7020_Vitis.assets/p126_img2.png>){#fig-8-30 width=92%}

    Finally, click “OK” to finish adding the IP core.

    ![Figure 8-31 IP core added](<RK_7020_Vitis.assets/p126_img3.png>){#fig-8-31 width=92%}

26. []{#p127}Create a block design (BD) and add the ZYNQ IP core. Import the AXI GPIO Tcl file from the previous chapter. The resulting design is shown below.

    ![Figure 8-32 ZYNQ IP core](<RK_7020_Vitis.assets/p127_img1.png>){#fig-8-32 width=79%}

27. To add the BreathLED IP core, click “+” and enter “led” in the search box.

    ![Figure 8-33 Adding the custom IP core](<RK_7020_Vitis.assets/p127_img2.png>){#fig-8-33 width=49%}

    Double-click “breath_led_ip_v1.0” to add it. You can then double-click the LED IP core to set its parameters.

    ![Figure 8-34 Breath LED IP core configuration](<RK_7020_Vitis.assets/p127_img3.png>){#fig-8-34 width=87%}

    []{#p128}

    The figure above shows our custom parameter, “Start Freq Step”, along with four other parameters. Leave them unchanged and click “Cancel”.

28. Click “Run Connection Automation” to connect the blocks automatically. The result is shown below.

    ![Figure 8-35 Adding and connecting the BreathLED IP core](<RK_7020_Vitis.assets/p128_img1.png>){#fig-8-35 width=92%}

    Bring out the LED pin and rename the port `LED`.

29. Finally, assign the LED pin, generate the BIT file and export the design to Vitis.

## 8.4 Creating the Vitis Project {#ch8-s4}

Create the Vitis project as in the previous experiments. We will skip the preliminary steps, such as creating a platform.

1.  Create a source file. Right-click the `custom_pwm_ip/src` directory and choose “New” → “File”.

    ![Figure 8-36 Creating a source file](<RK_7020_Vitis.assets/p128_img2.png>){#fig-8-36 width=92%}

2.  In the dialog shown below, enter `main.c` in the “File name” field and click “Finish”.

    []{#p129}

    ![Figure 8-37 Setting the file details](<RK_7020_Vitis.assets/p129_img1.png>){#fig-8-37 width=83%}

3.  Program design. The PS must make LED1 on the core board produce a breathing light effect. It uses the AXI interface to switch the effect on and off and set the breathing rate. In the custom IP core's `breath_led.v` file, the on/off control signal (`sw_ctrl`), frequency setting enable signal (`set_en`) and frequency step signal (`set_freq_step`) connect to registers `slv_reg0` and `slv_reg1`. Software can therefore control both the on/off state and the breathing rate by writing to these two registers.

    The code follows.

    ```c
    #include "stdio.h"
    #include "xparameters.h"
    #include "xil_printf.h"
    #include "breath_led_ip.h"
    #include "xil_io.h"
    #include "sleep.h"

    #define  LED_IP_BASEADDR   XPAR_BREATH_LED_IP_0_S0_AXI_BASEADDR  // LED IP base address
    #define  LED_IP_REG0       BREATH_LED_IP_S0_AXI_SLV_REG0_OFFSET  // LED register 0
    #define  LED_IP_REG1       BREATH_LED_IP_S0_AXI_SLV_REG1_OFFSET  // LED register 1

    // Main function
    int main()
    {
    ```

    []{#p130}

    ```c
     int freq_flag;      // Frequency flag for alternating the breathing rate
     int led_state;      // LED state

     xil_printf("LED User IP Test!\r\n");
     while(1){
         // Select the breathing rate according to freq_flag.
         if(freq_flag == 0){
             BREATH_LED_IP_mWriteReg(LED_IP_BASEADDR,LED_IP_REG1,0x80000001);
             freq_flag = 1;
         }
         else{
             BREATH_LED_IP_mWriteReg(LED_IP_BASEADDR,LED_IP_REG1,0x80000004);
             freq_flag = 0;
         }
         // Read the current LED state (1 = on, 0 = off).
         led_state = BREATH_LED_IP_mReadReg(LED_IP_BASEADDR,LED_IP_REG0);
         // If the breathing light is off, turn it on.
         if(led_state == 0){
             BREATH_LED_IP_mWriteReg (LED_IP_BASEADDR, LED_IP_REG0, 1);
             xil_printf("Breath LED ON\r\n");
         }
         sleep(8);
         // Read the current LED state (1 = on, 0 = off).
         led_state = BREATH_LED_IP_mReadReg(LED_IP_BASEADDR,LED_IP_REG0);
         // If the breathing light is on, turn it off.
         if(led_state == 1){
             BREATH_LED_IP_mWriteReg (LED_IP_BASEADDR, LED_IP_REG0, 0);
             xil_printf("Breath LED OFF\r\n");
         }
         sleep(1);
     }
    }
    ```

    Lines 8 through 10 define macros for the Breath LED IP base address and the addresses of registers 0 and 1. Hold down Ctrl and left-click any of these parameters to jump to its definition. The system generates the `breath_led_ip.h` file containing the address definitions for registers 0 and 1.

    The `main` function switches the breathing light on and off and changes its breathing rate once every nine seconds (eight seconds on and one second off). The `BREATH_LED_IP_mReadReg()` function reads data from a register address, and `BREATH_LED_IP_mWriteReg()` writes data to a register address. Both functions are also in `breath_led_ip.h`.

    []{#p131}

    When we instantiated `breath_led` in the custom IP core during hardware design, we connected register 0 (`slv_reg0`) to the on/off control signal (`sw_ctrl`). We connected the high bit of register 1 (`slv_reg1[31]`) to the frequency setting enable signal (`set_en`) and the low bits (`slv_reg1[9:0]`) to the frequency step input (`set_freq_step`). The Vitis application can therefore control the breathing light's on/off state and frequency through the addresses of BreathLED IP registers 0 and 1.

    When you export the hardware from Vivado to Vitis, Vitis also imports the library file that Vivado generated automatically when you created the custom IP core.

    ![Figure 8-38 Breath LED IP library functions](<RK_7020_Vitis.assets/p131_img1.png>){#fig-8-38 width=76%}

4.  Finish writing `main.c`, save it and build the project. If the build fails with “fatal error: xparameters.h: No such file or directory”, the problem arose when you created and packaged the custom IP core and added it to the block design without first editing the generated Makefile.

5.  If you skipped the Makefile changes when creating the custom IP in Vivado, follow these steps to resolve the Vitis error.

    Edit the Makefile in the relevant directories of the hardware platform project (`system_wrapper`). If you are unfamiliar with writing Makefiles, the easiest approach is to open the Makefile for any built-in Vitis driver and copy that official Makefile into your own hardware driver directory, as shown below.

    ![Figure 8-39 Copying the official Makefile](<RK_7020_Vitis.assets/p131_img2.png>){#fig-8-39 width=76%}

    Change the Makefile in the following three locations in the hardware project.

    []{#p132}

    ![Figure 8-40 Editing the first Makefile](<RK_7020_Vitis.assets/p132_img1.png>){#fig-8-40 width=78%}

    ![Figure 8-41 Editing the second Makefile](<RK_7020_Vitis.assets/p132_img2.png>){#fig-8-41 width=79%}

    []{#p133}

    ![Figure 8-42 Editing the third Makefile](<RK_7020_Vitis.assets/p133_img1.png>){#fig-8-42 width=77%}

    After making the changes, build the hardware platform and then the Vitis project to resolve the error.

    Once you have edited the **Makefile**, build the hardware platform project first and then the system project. When the build completes, “Build Finished” appears in the “Console”, and the generated ELF file appears in the application project's “Binaries” directory.

    Alternatively, as described in the hardware design section of this chapter, edit the Makefile directly in the custom IP core folder. Update the **breath_led_ip** module in the **vivado** project, rebuild the hardware and export it to the **vitis** folder. In the software project, update and rebuild the **platform**. You can then build the system project without the error.

6.  Download the program to the ZYNQ. One LED on the PL side starts flashing on and off. At the same time, the serial port reports the LED state as shown below.

    ![Figure 8-43 LED state printed over the serial port](<RK_7020_Vitis.assets/p133_img2.png>){#fig-8-43 width=92%}

[]{#p134}

## 8.5 Chapter Summary {#ch8-s5}

AXI is the interface for exchanging data with the PS. Vivado provides a quick way to create IP cores with an AXI interface. You should now be able to create a custom AXI IP core in Vivado and make small changes to implement the functionality you need, such as using the PS to control a breathing light on the PL side.

[]{#p135}

# Chapter 9. UART Serial Port Interrupt Experiment {#ch9}

We often add a UART controller to the PS to print messages and debug code. The PS also frequently communicates with external devices over a serial port. We added a UART controller to the PS in the “Hello World” experiment. This chapter takes a closer look at the UART controller and shows how to use interrupts for communication.

## 9.1 Introduction {#ch9-s1}

### 9.1.1 Overview of the UART Controller {#ch9-s1-1}

A UART controller is a full-duplex asynchronous transmitter and receiver. The ZYNQ contains two UART controllers, UART0 and UART1. Each has a programmable baud rate generator, a 64-byte receive FIFO and a 64-byte transmit FIFO. Each can generate interrupts and supports loopback modes for the RXD and TXD signals. The data word length, stop bits and parity are configurable.

The figure below shows the UART controller in the system.

![Figure 9-1 UART controller system block diagram](<RK_7020_Vitis.assets/p135_img1.png>){#fig-9-1 width=92%}

The reference clock (`UART REF_CLK`) drives the UART controller and the I/O ports. The controller also requires the APB bus clock (`CPU_1x clock`). Both clocks come from the PS clock subsystem. The control and status registers let you configure the UART controller and read its status.

You can connect the UART controller to MIO or map it to EMIO to communicate over a serial port using PL pins. MIO provides only Tx (transmit) and Rx (receive). EMIO also offers optional pins such as CTSN, DSDN and DSRN (sic: Figure 9-1 shows DCDN and DSRN). These pins provide serial flow control for modem communications.

The UART controller has separate receive and transmit paths, each with a 64-byte FIFO. The controller converts data between serial and parallel formats on these paths. Software can process FIFO interrupt flags by polling or by using interrupts. A mode switch also supports several loopback configurations for RXD and TXD. The next figure shows the internal structure of the UART controller.

[]{#p136}

![Figure 9-2 Internal block diagram of the UART controller](<RK_7020_Vitis.assets/p136_img1.png>){#fig-9-2 width=92%}

The UART controller registers connect to the PS AXI interconnect through an APB slave interface. Use these registers to configure the controller and read its status. The baud rate generator supplies the bit clock for the receiver and transmitter. The generic interrupt controller (GIC) services interrupts for serial transmission and reception.

The APB bus interface loads data into TxFIFO memory by writing to the TxFIFO register. As soon as data enters TxFIFO, its empty flag deasserts. It reasserts when the last data item moves from TxFIFO into the transmit shift register. The TFULL flag (full interrupt status) indicates that TxFIFO is full and blocks further writes. Attempting another write causes an overflow, and TxFIFO does not accept the data.

RxFIFO memory receives data from the receive shift register. Its empty flag likewise deasserts when data arrives and stays deasserted until all the data has been read out over the APB bus. The full flag indicates that RxFIFO is full and prevents further writes.

The mode switch in [Figure 9-3](#fig-9-3) controls how RxD and TxD connect. It supports four modes, as shown below.

![Figure 9-3 Mode switch operation](<RK_7020_Vitis.assets/p136_img2.png>){#fig-9-3 width=92%}

Normal Mode provides standard UART operation. In Automatic Echo Mode, RxD connects to TxD. The controller can receive data but cannot transmit its own data. Local Loopback Mode disconnects the external RxD and TxD pins so that software can test the loopback locally. In Remote Loopback Mode, RxD connects directly to TxD and both are disconnected from the controller, so the controller can neither transmit nor receive data.

[]{#p137}

Normal mode is the most common choice in practice.

Now let's see how to program the UART controller. If you only need to print messages over the serial port, call `print()` or `xil_printf()` directly. No serial port configuration is required in your program. For specific functions such as serial receive interrupts, you need to understand how to initialize the UART controller and its interrupts and how to use the common UART API functions.

### 9.1.2 UART Startup Sequence {#ch9-s1-2}

Start the UART in the following order.

1.  Reset the controller during the PS system reset.

2.  Configure the I/O pin signals. Route RxD and TxD through MIO or EMIO. Only EMIO supports serial flow control.

3.  Configure the UART reference clock.

4.  Configure the controller functions (initialize the UART controller).

5.  Configure interrupts to manage RxFIFO and TxFIFO.

6.  Configure serial flow control (optional).

7.  Manage transmit and receive data using polling or interrupts.

### 9.1.3 Configuring Controller Functions {#ch9-s1-3}

Configure the character frame, baud rate, FIFO trigger level and receive timeout mechanism, and enable the controller. After resetting the controller, you must configure all these parameters.

1.  Set the UART frame format, including the number of data bits, stop bits, parity and I/O mode.

2.  Set the baud rate.

3.  Set the RxFIFO trigger level. You can enable or disable this feature.

4.  Enable the UART controller.

5.  Configure the receiver timeout mechanism. You can enable or disable it.

### 9.1.4 Transmitting Data {#ch9-s1-4}

You can manage data flow through TxFIFO and RxFIFO by polling or using interrupts. Each FIFO holds 64 bytes. When the TxFIFO empty flag is asserted, you can write 64 bytes without checking its status again. With the transmitter active, you can actually write more than 64 bytes in succession because the controller is simultaneously shifting data out, serializing it and sending it over TxD.

To transmit data by polling, follow these steps.

1.  Check whether TxFIFO is empty.

2.  Write up to 64 bytes to TxFIFO.

3.  Write more data to TxFIFO. You can wait until TxFIFO is empty and write another 64 bytes by repeating step 2. Alternatively, keep reading the TFUL flag to check whether TxFIFO is full and write one byte at a time as space permits.

To transmit data using interrupts, follow these steps.

1.  Disable the TxFIFO empty interrupt.

2.  []{#p138}Write up to 64 bytes to TxFIFO.

3.  Check whether TxFIFO is full by repeatedly reading the TFUL flag and writing one byte at a time as space permits.

4.  Repeat steps 2 and 3 until TxFIFO is full.

5.  Enable the TxFIFO empty interrupt.

6.  Wait until TxFIFO is empty, then start again at step 1.

### 9.1.5 Receiving Data {#ch9-s1-5}

To receive data by polling, follow these steps.

1.  Wait until the amount of data in RxFIFO reaches the trigger level.

2.  Read data from RxFIFO.

3.  Repeat step 2 until the FIFO is empty.

4.  Reset the receive timeout interrupt if it occurs.

To receive data using interrupts, first enable interrupts.

1.  Wait until the amount of data in RxFIFO reaches the trigger level or a timeout occurs.

2.  Read data from RxFIFO.

3.  Repeat steps 1 and 2 until RxFIFO is empty.

4.  Clear the interrupt flag.

## 9.2 Experiment Task {#ch9-s2}

Use the UART controller to implement interrupt-driven serial data loopback.

## 9.3 Creating the Vivado Project {#ch9-s3}

This experiment requires only one UART for serial communication. DDR3 holds the data and the program being executed. The figure below shows the system.

![Figure 9-4 System block diagram](<RK_7020_Vitis.assets/p138_img1.png>){#fig-9-4 width=61%}

[]{#p139}

The block diagram is the same as in the “Hello World” experiment. Again, we need only a minimal ZYNQ embedded system consisting of the PS alone. Here the UART controller both prints messages and loops serial data back.

The peripheral setup is identical to that in the “Hello World” experiment, so we will skip the details. Follow the steps in that chapter to create a new embedded system, or import the Tcl file from “Hello World” to recreate the project quickly.

1.  To map the UART controller pins to EMIO, change the UART pin assignment to “EMIO” as shown in Figure 9-5. Add the corresponding pin constraints to the Vivado project, generate the bitstream and export the hardware to Vitis.

    ![Figure 9-5 Configuring the UART controller for EMIO](<RK_7020_Vitis.assets/p139_img1.png>){#fig-9-5 width=92%}

    We will run the experiment separately on the PS and PL sides, using the corresponding serial port each time. Since the PL side has no built-in serial port, we will use an external USB-to-serial adapter for that test.

2.  After configuring the UART for EMIO, bring out its pins as shown below.

    ![Figure 9-6 Bringing out the EMIO UART pins on the PL side](<RK_7020_Vitis.assets/p139_img2.png>){#fig-9-6 width=82%}

3.  Press Ctrl + S to save the design. Generate the HDL top level and assign the UART pins on the PL side as shown below.

    ![Figure 9-7 Assigning the EMIO UART pins on the PL side](<RK_7020_Vitis.assets/p139_img3.png>){#fig-9-7 width=92%}

    []{#p140}

    After assigning the pins, be sure to generate the BIT file and select the option to include it when exporting the hardware.

## 9.4 Creating the Vitis Project {#ch9-s4}

Create the Vitis project as in the previous experiments. We will skip the preliminary steps, such as creating a platform.

1.  Create a source file. Right-click the `UART_INTR_LOOPBACK/src` directory and choose “New” → “File”.

    ![Figure 9-8 Creating a source file](<RK_7020_Vitis.assets/p140_img1.png>){#fig-9-8 width=92%}

2.  In the dialog shown below, enter `ps_uart_loopback.c` in the “File name” field and click “Finish”.

    ![Figure 9-9 Setting the file details](<RK_7020_Vitis.assets/p140_img2.png>){#fig-9-9 width=84%}

3.  Vitis has created a directory named `uart_intr_loop`. Open `platform.spr` in the `system_wrapper` directory and locate `ps7_uart_0`. The UART documentation and the option to import examples are shown below.

    []{#p141}

    ![Figure 9-10 The platform.spr file](<RK_7020_Vitis.assets/p141_img1.png>){#fig-9-10 width=92%}

    Click "Import Examples" to open the dialog shown below. It lists five UART examples.

    ![Figure 9-11 Importing examples](<RK_7020_Vitis.assets/p141_img2.png>){#fig-9-11 width=92%}

    You can refer to the official UART examples. The example `xuartps_intr_example` demonstrates UART interrupts.

4.  Program design. The goal of this experiment is to use the UART controller for data loopback. Once the transmitter has sent the data, the receiver must read it. With interrupt-driven reception, each byte sent triggers the UART interrupt handler to read the incoming data. Polling the UART from the CPU to check whether transmission has finished and then notifying the receiver consumes considerable CPU time. For better efficiency, use interrupts to notify the UART receiver. First initialize the UART, then set up UART interrupts. The UART interrupt handler then performs serial loopback.

    The code follows.

    ```c
    include "xparameters.h"        // Device parameters
    #include "xuartps.h"            // PS UART function declarations
    #include "xil_printf.h"         // Includes print()
    #include "xscugic.h"            // Interrupt function declarations
    #include "stdio.h"              // Declaration of printf

    #define UART_DEVICE_ID     XPAR_PS7_UART_0_DEVICE_ID    // UART device ID
    #define INTC_DEVICE_ID     XPAR_SCUGIC_SINGLE_DEVICE_ID // Interrupt ID
    ```

    []{#p142}

    ```c
    #define UART_INT_IRQ_ID    XPAR_XUARTPS_0_INTR          // UART interrupt ID

    XScuGic Intc;              // Interrupt controller driver instance
    XUartPs Uart_Ps;           // UART driver instance

    // UART initialization function
    int uart_init(XUartPs* uart_ps)
    {
        int status;
        XUartPs_Config *uart_cfg;

        uart_cfg = XUartPs_LookupConfig(UART_DEVICE_ID);
        if (NULL == uart_cfg)
           return XST_FAILURE;
        status = XUartPs_CfgInitialize(uart_ps, uart_cfg,
    uart_cfg->BaseAddress);
        if (status != XST_SUCCESS)
           return XST_FAILURE;

        // Run the UART self-test
         status = XUartPs_SelfTest(uart_ps);
        if (status != XST_SUCCESS)
           return XST_FAILURE;

        // Select normal operating mode
        XUartPs_SetOperMode(uart_ps, XUARTPS_OPER_MODE_NORMAL);
        // Set the baud rate to 115200
        XUartPs_SetBaudRate(uart_ps,115200);
        // Set the RxFIFO interrupt threshold
        XUartPs_SetFifoThreshold(uart_ps, 1);

        return XST_SUCCESS;
    }

    // UART interrupt handler
    void uart_intr_handler(void *call_back_ref)
    {
        XUartPs *uart_instance_ptr = (XUartPs *) call_back_ref;
        u32 rec_data = 0 ;
        u32 isr_status ;                           // Interrupt status flags

        // Read the interrupt ID register to identify the interrupt source
    ```

    []{#p143}

    ```c
        isr_status =
    XUartPs_ReadReg(uart_instance_ptr->Config.BaseAddress,XUARTPS_IMR_OFFSE
    T);
        isr_status &=
    XUartPs_ReadReg(uart_instance_ptr->Config.BaseAddress,XUARTPS_ISR_OFFSE
    T);

        // Check whether the RxFIFO interrupt flag is set
        if (isr_status & (u32)XUARTPS_IXR_RXOVR){
            rec_data = XUartPs_RecvByte(XPAR_PS7_UART_0_BASEADDR);
            // Clear the interrupt flag
            XUartPs_WriteReg(uart_instance_ptr->Config.BaseAddress,XUARTPS_I
    SR_OFFSET, XUARTPS_IXR_RXOVR) ;
        }
        XUartPs_SendByte(XPAR_PS7_UART_0_BASEADDR,rec_data);
    }

    // Initialize UART interrupts
    int uart_intr_init(XScuGic *intc, XUartPs *uart_ps)
    {
        int status;
        // Initialize the interrupt controller
        XScuGic_Config *intc_cfg;
        intc_cfg = XScuGic_LookupConfig(INTC_DEVICE_ID);
        if (NULL == intc_cfg)
            return XST_FAILURE;
        status = XScuGic_CfgInitialize(intc,
    intc_cfg,intc_cfg->CpuBaseAddress);
        if (status != XST_SUCCESS)
            return XST_FAILURE;

        // Set up and enable interrupt exception handling
        Xil_ExceptionInit();
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XScuGic_InterruptHandler,
                (void *)intc);
        Xil_ExceptionEnable();

        // Register the interrupt handler
        XScuGic_Connect(intc, UART_INT_IRQ_ID,
                (Xil_ExceptionHandler) uart_intr_handler,(void *) uart_ps);
        // Select the UART interrupt trigger
    ```

    []{#p144}

    ```c
        XUartPs_SetInterruptMask(uart_ps, XUARTPS_IXR_RXOVR);
        // Enable the UART interrupt in the GIC
        XScuGic_Enable(intc, UART_INT_IRQ_ID);
        return XST_SUCCESS;
    }

    // Main function
    int main(void)
    {
       int status;

       status = uart_init(&Uart_Ps);    // Initialize the UART
       if (status == XST_FAILURE) {
           xil_printf("Uart Initial Failed\r\n");
           return XST_FAILURE;
       }

       uart_intr_init(&Intc, &Uart_Ps); // Initialize UART interrupts
       while (1);
       return status;
    }
    ```

    The listing preserves the printed line breaks. When copying the code, join the split identifiers `XUARTPS_IMR_OFFSET` and `XUARTPS_ISR_OFFSET` (the latter occurs twice).

    Lines 11 and 12 declare variables of the two structure types `XScuGic` and `XUartPs`. In Vitis, hold down Ctrl and move the pointer over either type. When the pointer changes to a hand, left-click to jump to the structure definition. `XScuGic` contains parameters and data for the interrupt controller, and `XUartPs` contains parameters and data for the UART.

    In `XScuGic`, the pointer `XScuGic_Config *Config` points to a structure containing the interrupt controller configuration. The `IsReady` field indicates whether the device has been initialized and is ready.

    In `XUartPs`, the structure member `XUartPs_Config Config` holds the configuration of the UART driver instance. The other fields include the input clock frequency (`InputClockHz`), the initialization and readiness flag (`IsReady`), the baud rate (`BaudRate`), the UART interrupt handler (`Handler`), and the argument passed to that handler (`CallBackRef`).

    The `main` function first calls `uart_init` to initialize the UART. The function returns the initialization status. If initialization fails, the program prints an error message and returns. If it succeeds, the program calls `uart_intr_init` to initialize UART interrupts. The main program then stays in an infinite `while` loop.

    Lines 15–40 initialize the UART. On line 28, `XUartPs_SelfTest` uses local loopback mode to verify that the UART can transmit and receive data correctly. The argument `XUARTPS_OPER_MODE_NORMAL` passed to `XUartPs_SetOperMode` selects normal operation. The call to `XUartPs_SetBaudRate` sets the baud rate to 115200. To use a different baud rate, change the argument here. The function `XUartPs_SetFifoThreshold` sets the RxFIFO interrupt threshold, the number of received bytes needed to trigger an interrupt. Here the threshold is 1, so every byte received triggers an interrupt. The threshold must not exceed 63.

    []{#p145}

    Lines 65–94 initialize UART interrupts. The program first initializes the interrupt controller, then sets up and enables interrupt exception handling. Next, it calls `XScuGic_Connect` to register `uart_intr_handler` as the UART interrupt handler.

    The function `XUartPs_SetInterruptMask` selects the UART interrupt trigger. Here the argument `XUARTPS_IXR_RXOVR` triggers an interrupt when the RxFIFO reaches its threshold. Other options include triggering an interrupt when the RxFIFO is full or empty. Finally, `XScuGic_Enable` enables the UART interrupt in the GIC.

    Lines 42–63 contain the UART interrupt handler. Since the RxFIFO threshold is 1, the handler runs whenever a byte arrives. It first reads the interrupt ID register to identify the interrupt source (sic: the code reads the interrupt mask register, `XUARTPS_IMR_OFFSET`), then reads the interrupt status. If the RxFIFO trigger flag is set, the handler reads the received byte with `XUartPs_RecvByte` and clears the corresponding interrupt flag. Finally, it calls `XUartPs_SendByte` to send the received byte back, completing the serial loopback.

5.  After writing and compiling the code, test it on the board. Download the program to the board and enter `RK-ZYNQ7020-F` in the serial terminal on the PC. The terminal shows that the board has returned `RK-ZYNQ7020-F` to the PC.

    ![Figure 9-12 PS UART loopback test results](<RK_7020_Vitis.assets/p145_img1.png>){#fig-9-12 width=92%}

6.  When we created the Vivado project, we also routed a UART to the PL through EMIO. The PL UART works the same way as the PS UART. To keep the two examples separate, create another application project as shown below.

    ![Figure 9-13 Creating an application project](<RK_7020_Vitis.assets/p145_img2.png>){#fig-9-13 width=83%}

    Select the XSA file as you would for any other new project. We omit those steps here.

7.  []{#p146}The new application project for the PL-side EMIO UART is shown below.

    ![Figure 9-14 New application project](<RK_7020_Vitis.assets/p146_img1.png>){#fig-9-14 width=78%}

8.  Create `main.c` for the EMIO UART just as you created `main.c` on the PS side. We omit the repeated steps here. You will need to make a few changes to the code.

    ![Figure 9-15 Creating the `pl_uart_lookback` file (sic: the dialog shows `main.c`)](<RK_7020_Vitis.assets/p146_img2.png>){#fig-9-15 width=84%}

9.  Use the EMIO UART just as you would UART 0 routed through MIO on the PS side. To print messages over UART 1, first select UART 1 in the BSP as shown below.

    []{#p147}

    ![Figure 9-16 Modifying the BSP](<RK_7020_Vitis.assets/p147_img1.png>){#fig-9-16 width=92%}

    ![Figure 9-17 Switching UART transmission and reception to UART 1](<RK_7020_Vitis.assets/p147_img2.png>){#fig-9-17 width=92%}

10. In the code, replace the device ID and interrupt ID for UART 0 with the corresponding IDs for UART 1, as shown below.

    ![Figure 9-18 Changing the UART transmit and receive IDs to the EMIO device ID](<RK_7020_Vitis.assets/p147_img3.png>){#fig-9-18 width=92%}

11. Change the UART base address in the interrupt handler as shown below.

    ![Figure 9-19 Changing the base address for transmission and reception in the interrupt handler](<RK_7020_Vitis.assets/p147_img4.png>){#fig-9-19 width=92%}

12. []{#p148}Compile the program and download it to the ZYNQ device. Wire the hardware as shown below. Connect the serial module's TX pin to the FPGA's RX pin and the module's RX pin to the FPGA's TX pin.

    ![Figure 9-20 Serial port wiring on the PL side](<RK_7020_Vitis.assets/p148_img1.jpg>){#fig-9-20 width=71%}

13. Download the program to the ZYNQ device and disconnect the PS serial port. In the serial terminal, select the UART module's port as shown below.

    ![Figure 9-21 Changing the port in the serial terminal](<RK_7020_Vitis.assets/p148_img2.png>){#fig-9-21 width=92%}

14. Enter “RK-ZYNQ7020-F” in the terminal on the PC. The terminal shows that the EMIO UART echoes “RK-ZYNQ7020-F” back to the PC, as shown below.

    []{#p149}

    ![Figure 9-22 EMIO UART loopback output](<RK_7020_Vitis.assets/p149_img1.png>){#fig-9-22 width=92%}

The PS successfully printed “RK-ZYNQ7020-F” in both MIO and EMIO modes. This confirms that the program downloaded and ran successfully on the development board.

Keep the following points in mind when writing the program.

1.  The program initializes the UART first. Print functions such as `printf()` call the UART API internally. Calling a print function during initialization or initializing the UART while printing can garble the output in the serial terminal. Call `printf()` only after UART initialization is complete.

2.  During on-board debugging, single-stepping or stopping at a breakpoint pauses execution. If you send data from the serial terminal while execution is paused, the program may miss the data or receive corrupted data. The download and verification section of the timer interrupt experiment explains how to use the debugger.

## 9.5 Chapter Summary {#ch9-s5}

This chapter introduced the UART controller and its four operating modes. It also explained how polling and interrupts differ when transmitting and receiving data. Before writing your own software, study the official examples. They provide a useful reference.

[]{#p150}

# Chapter 10. Timer Interrupt Experiment {#ch10}

Timers are an important part of the PS. They run independently of the CPU and can measure elapsed time, set time intervals, generate interrupts and measure the pulse widths of signals on MIO or EMIO pins. This chapter explains how to use timers and timer interrupts.

## 10.1 Introduction {#ch10-s1}

The ZYNQ embedded system provides several types of timers. Each Cortex-A9 processor has its own 32-bit private timer and 32-bit watchdog timer. The two CPUs share a 64-bit global timer. The PS also contains a 24-bit system watchdog timer (SWDT) and two triple timer counters (TTCs). In the event of a catastrophic failure, such as a PLL malfunction in the PS, the system watchdog timer can signal the system to restart the program, helping to keep the system running safely and reliably.

A TTC can measure the pulse widths of signals on MIO or EMIO pins. Each TTC contains three independent counters with the following main functions.

-   Generate fixed time intervals by counting up or down on each counter clock cycle.

-   Generate a PWM square wave with a fixed frequency and duty cycle.

-   Act as a pulse counter to record the widths of external input pulses.

The block diagram below shows the timer system.

![Figure 10-1 Timer system block diagram](<RK_7020_Vitis.assets/p150_img1.png>){#fig-10-1 width=92%}

All the timers in the diagram connect to the interrupt controller, making it easy to use them for a timer interrupt experiment.

The CPU private timer is the most commonly used timer. We will use it for this interrupt experiment.

[]{#p151}

The private timer runs at half the CPU clock frequency. For example, if the ARM processor runs at 666.666 MHz, the private timer runs at 333.333 MHz. The private timer has the following features.

-   A 32-bit counter generates an interrupt when it counts down to zero.

-   An 8-bit prescaler provides finer control over the interrupt period.

-   The timer supports one-shot and auto-reload modes.

-   The initial count determines the timer interval.

## 10.2 Experiment Task {#ch10-s2}

Use private timer interrupts to toggle LED1 on the PS side every 200 ms.

## 10.3 Creating the Vivado Project {#ch10-s3}

This experiment requires two modules, a private timer and an LED. Since GPIO controls the LED, the system block diagram shows GPIO in place of the LED module. We also include an optional UART controller to print status messages.

![Figure 10-2 System block diagram](<RK_7020_Vitis.assets/p151_img1.png>){#fig-10-2 width=90%}

The ARM processor already has a private timer, so there is no need to add another timer to the embedded system. Simply add UART and GPIO to the minimal ZYNQ embedded system.

Restore the Hello World design using the Tcl file from [Section 2.2.2](#ch2-s2-2).

1.  Start with the “HelloWorld” experiment and enable PS GPIO. Configure the I/O as shown below.

    []{#p152}

    ![Figure 10-3 Enabling PS GPIO](<RK_7020_Vitis.assets/p152_img1.png>){#fig-10-3 width=92%}

2.  After you configure UART and GPIO on the PS side, the design should look like the one shown below.

    ![Figure 10-4 Embedded system block diagram in Vivado](<RK_7020_Vitis.assets/p152_img2.png>){#fig-10-4 width=76%}

3.  Press “Ctrl + S” to save the design. Generate the HDL top level and export the XSA file for use on the PS side.

## 10.4 Creating the Vitis Project {#ch10-s4}

Create the Vitis project as in the previous experiments. We will skip the steps already covered, such as creating a platform.

1.  Create a source file. Right-click the `TIMER_INTR_LED/src` directory and select “New” → “File” as shown below.

    []{#p153}

    ![Figure 10-5 Creating a source file](<RK_7020_Vitis.assets/p153_img1.png>){#fig-10-5 width=92%}

2.  In the dialog shown below, enter “main.c” in the “File name” field and click “Finish”.

    ![Figure 10-6 Setting the file information](<RK_7020_Vitis.assets/p153_img2.png>){#fig-10-6 width=83%}

3.  Plan the program. Both GPIO and the timer require initialization before use, so initialize GPIO and the private timer first. To control the LED every 200 ms, enable private timer interrupts and register the interrupt handler. The handler then toggles the LED every 200 ms.

    []{#p154}

    The following listing shows the program.

    ```c
    #include "xparameters.h"  // Device parameters
    #include "xscutimer.h"  // Timer interrupt function declarations
    #include "xscugic.h"  // Interrupt function declarations
    #include "xgpiops.h"  // PS GPIO function declarations
    #include "xil_printf.h"

    #define TIMER_DEVICE_ID     XPAR_XSCUTIMER_0_DEVICE_ID  // Timer ID
    #define INTC_DEVICE_ID      XPAR_SCUGIC_SINGLE_DEVICE_ID  // GIC device ID
    #define TIMER_IRPT_INTR     XPAR_SCUTIMER_INTR  // Timer interrupt ID
    #define GPIO_DEVICE_ID      XPAR_XGPIOPS_0_DEVICE_ID  // PS GPIO device ID
    #define MIO_LED              8  // Source says MIO0, but the macro selects MIO8.

    // Private timer clock = CPU clock / 2 = 333 MHz
    // Toggle every 0.2 s, 0.2*1000_000_000/(1000/333) - 1 = 3F83C3F
    #define TIMER_LOAD_VALUE    0x3F83C3F  // Timer load value

    XScuGic Intc;  // Interrupt controller driver instance
    XScuTimer Timer;  // Timer driver instance
    XGpioPs Gpio;  // GPIO driver instance

    // Initialize the MIO pin
    int mio_init(XGpioPs *mio_ptr)
    {
        int status;

        XGpioPs_Config *mio_cfg_ptr;
        mio_cfg_ptr = XGpioPs_LookupConfig(GPIO_DEVICE_ID);
        if (NULL == mio_cfg_ptr)
            return XST_FAILURE;
        status = XGpioPs_CfgInitialize(mio_ptr, mio_cfg_ptr,
    mio_cfg_ptr->BaseAddr);
        if (status != XST_SUCCESS)
            return XST_FAILURE;

        // Set pin direction (0 for input, 1 for output)
        XGpioPs_SetDirectionPin(&Gpio, MIO_LED, 1);
        // Set pin output enable (0 disables output, 1 enables it)
        XGpioPs_SetOutputEnablePin(&Gpio, MIO_LED, 1);
        return XST_SUCCESS;
    }

    // Initialize the timer
    int timer_init(XScuTimer *timer_ptr)
    {
        int status;
        // Initialize the private timer
        XScuTimer_Config *timer_cfg_ptr;
        timer_cfg_ptr = XScuTimer_LookupConfig(TIMER_DEVICE_ID);
        if (NULL == timer_cfg_ptr)
            return XST_FAILURE;
    ```

    []{#p155}

    ```c
        status = XScuTimer_CfgInitialize(timer_ptr,
    timer_cfg_ptr,timer_cfg_ptr->BaseAddr);
        if (status != XST_SUCCESS)
            return XST_FAILURE;

        XScuTimer_LoadTimer(timer_ptr, TIMER_LOAD_VALUE);  // Load period count
        XScuTimer_EnableAutoReload(timer_ptr);  // Enable auto-reload

        return XST_SUCCESS;
    }

    // Timer interrupt handler
    void timer_intr_handler(void *CallBackRef)
    {
        // Track the LED state to toggle the LED
        static int led_state = 0;
        XScuTimer *timer_ptr = (XScuTimer *) CallBackRef;
        if(led_state == 0)
            led_state = 1;
        else
            led_state = 0;
        // Write 0 or 1 to the specified pin
        XGpioPs_WritePin(&Gpio, MIO_LED,led_state);
        // Clear the timer interrupt flag
        XScuTimer_ClearInterruptStatus(timer_ptr);
    }

    // Initialize the timer interrupt
    void timer_intr_init(XScuGic *intc_ptr,XScuTimer *timer_ptr)
    {
        // Initialize the interrupt controller
        XScuGic_Config *intc_cfg_ptr;
        intc_cfg_ptr = XScuGic_LookupConfig(INTC_DEVICE_ID);
        XScuGic_CfgInitialize(intc_ptr,
    intc_cfg_ptr,intc_cfg_ptr->CpuBaseAddress);
        // Register the IRQ handler and enable exceptions
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XScuGic_InterruptHandler, intc_ptr);
        Xil_ExceptionEnable();

        // Set up the timer interrupt
        XScuGic_Connect(intc_ptr, TIMER_IRPT_INTR,
    ```

    []{#p156}

    ```c
              (Xil_ExceptionHandler)timer_intr_handler, (void *)timer_ptr);

        XScuGic_Enable(intc_ptr, TIMER_IRPT_INTR);  // Enable timer IRQ in GIC
        XScuTimer_EnableInterrupt(timer_ptr);  // Enable the timer interrupt
    }

    // Main function
    int main()
    {
        int status;
        xil_printf("SCU Timer Interrupt Test \r\n");

        mio_init(&Gpio);  // Initialize the MIO pin
        status = timer_init(&Timer);  // Initialize the timer
        if (status != XST_SUCCESS) {
            xil_printf("Timer Initial Failed\r\n");
            return XST_FAILURE;
        }
        timer_intr_init(&Intc,&Timer);  // Initialize the timer interrupt
        XScuTimer_Start(&Timer);  // Start the timer

        while(1);
        return 0;
    }
    ```

    Line 15 defines the timer load value, `TIMER_LOAD_VALUE`. The timer starts at this value and generates an interrupt when the count reaches zero. Change the load value to adjust how long the LED stays on and off. The private timer runs at half the CPU clock frequency, or approximately 333 MHz.

    The `main` function first initializes the MIO pin and the timer. The initialization functions return a status code. If initialization fails, the program prints an error message and returns (sic: `main` checks only the result of `timer_init`). On success, it calls `timer_intr_init` to initialize the timer interrupt and then starts the timer. The main program remains in an infinite `while` loop.

    []{#p157}

    Lines 21–40 initialize the MIO pin. Lines 42–60 initialize the timer. The `XScuTimer_LoadTimer` function sets the load value using the macro `TIMER_LOAD_VALUE` as its argument. The `XScuTimer_EnableAutoReload` function puts the timer in auto-reload mode so that it generates periodic interrupts.

    Lines 78–97 initialize the timer interrupt. The program first initializes the interrupt controller, then sets up and enables interrupt exception handling. It calls `XScuGic_Connect` to register `timer_intr_handler` as the timer interrupt handler. The `XScuGic_Enable` function enables the timer interrupt in the GIC, and `XScuTimer_EnableInterrupt` enables it in the timer itself.

    Lines 83–97 contain the timer interrupt handler (sic: the handler is on lines 62–76). With a timer load value of `0x3F83C3F` (66,599,999 in decimal) and a CPU clock frequency of approximately 333 MHz (sic: 333 MHz is the private timer frequency), the handler runs every 200 ms. The program uses a static variable, `led_state`, to toggle the LED. Each time the handler runs, it toggles `led_state` and writes the new value to the `MIO_LED` pin to turn the LED on or off.

    Finally, the handler calls `XScuTimer_ClearInterruptStatus` to clear the interrupt flag.

4.  Once the code is written, compile the program and download it to the development board. When the download finishes, the serial port outputs "SCU Timer Interrupt Test", as shown in the figure below, and LED1 on the development board starts flashing.

    ![Figure 10-7 Serial port output](<RK_7020_Vitis.assets/p157_img1.png>){#fig-10-7 width=68%}

## 10.5 Online Debugging {#ch10-s5}

1.  Right-click the application project TIME\_INTR\_LED (sic: TIMER\_INTR\_LED in Figure 10-8) and select "Debug As". Three online debugging modes appear, as shown in the figure below. The first one single-steps on the hardware, the second one single-steps on the emulator, and the third one also single-steps on the hardware, but it debugs through GDB rather than with breakpoints. In this experiment we use the first mode.

    []{#p158}

    ![Figure 10-8 Opening the debug view](<RK_7020_Vitis.assets/p158_img1.png>){#fig-10-8 width=86%}

    If the WARNING shown in the figure below appears, just click the "OK" button. If you do not want to see it again, tick "Do not show this warning again".

    ![Figure 10-9 WARNING prompt](<RK_7020_Vitis.assets/p158_img2.png>){#fig-10-9 width=85%}

2.  The debug view shown in the figure below opens; the program starts running from the main function.

    ![Figure 10-10 Debug view at start](<RK_7020_Vitis.assets/p158_img3.jpg>){#fig-10-10 width=92%}

    The position marked 1 is the debugging toolbar; at the position marked 2 you can watch the values of the program's variables; the position marked 3 is the code we are going to debug (sic: in Figure 10-10 the code area is marked 2 and the Variables view 3), and the highlighted code line at the position marked 2 is the code that will be executed next.

3.  Let us look at the debugging toolbar in detail, as shown in the figure below:

    []{#p159}

    ![Figure 10-11 Toolbar](<RK_7020_Vitis.assets/p159_img1.jpg>){#fig-10-11 width=84%}

    The icon marked 1 continues running the program (Resume, shortcut F8);

    The icon marked 2 pauses it (Suspend, clickable only while the program is running); the icon marked 3 resets it (Reset);

    The icon marked 4 executes a single step (Step Into, shortcut F5);

    The icon marked 5 executes a single step over (Step Over, shortcut F6);

    The icon marked 6 runs to the end and returns (Step Return, shortcut F7);

    The debug buttons can also be found under Run in the menu bar, as shown in the figure below:

    ![Figure 10-12 Clicking Run](<RK_7020_Vitis.assets/p159_img2.png>){#fig-10-12 width=81%}

4.  Now start debugging the code. Click the Step Over icon or press the shortcut F6 to execute the code; the result is shown in the figure below:

    []{#p160}

    ![Figure 10-13 Serial port print result](<RK_7020_Vitis.assets/p160_img1.png>){#fig-10-13 width=92%}

5.  The xil\_printf function has now been executed, and the printed result is shown in the serial terminal. Next, click the Step Into icon or press the shortcut F5 to jump into the mio\_init function, as shown in the figure below:

    ![Figure 10-14 Entering the mio\_init function](<RK_7020_Vitis.assets/p160_img2.png>){#fig-10-14 width=92%}

6.  To leave the mio\_init function quickly at this point, just click the Step Return icon or press the shortcut F7; the result of the jump is shown in the figure below:

    ![Figure 10-15 Leaving the mio\_init function](<RK_7020_Vitis.assets/p160_img3.png>){#fig-10-15 width=92%}

7.  The debug view supports breakpoints: double-click the blue area in front of a line number to set a breakpoint, and double-click it again to remove the breakpoint. For example, to set a breakpoint at line 108, double-click the blue area in front of line 108, as shown in the figure below:

    []{#p161}

    ![Figure 10-16 Setting a breakpoint](<RK_7020_Vitis.assets/p161_img1.png>){#fig-10-16 width=92%}

8.  Next, click the Resume icon or press the F8 shortcut key; the program runs to the breakpoint, as shown below:

    ![Figure 10-17 Program executed to the breakpoint](<RK_7020_Vitis.assets/p161_img2.png>){#fig-10-17 width=92%}

9.  Double-click the blue area in front of line 108 again to remove the breakpoint. If you now click the Resume icon again or press F8, the program keeps running, and LED2 on the development board turns on and off every 200 ms. To pause the program, click the Suspend icon.

    To leave the Debug view, click the icon shown in the figure below in the upper-right corner of the window.

    ![Figure 10-18 Leaving the Debug view](<RK_7020_Vitis.assets/p161_img3.png>){#fig-10-18 width=92%}

## 10.6 Chapter Summary {#ch10-s6}

This chapter mainly covered the various timer resources inside the ZYNQ, briefly introduced the role and functions of each timer, and finally used the private timer as an example to toggle the state of the PS-side LED1 on the development board every 200 ms.

After the C code has been written, the program may run into problems at run time and not behave entirely as we expect. In that case, online debugging can be used to locate and solve the problems. Through this chapter's experiment you should master the online debugging method, so that whenever a program needs debugging later, you can use online debugging to track down the problem.

[]{#p162}

# Chapter 11. PS XADC Interface Experiment {#ch11}

The PL side of the ZYNQ embeds a mixed-signal block, the XADC, which is a hard core (Hard IP). The XADC contains two analog-to-digital converters (ADCs), an analog multiplexer, on-chip temperature and on-chip voltage sensors, and more. This block can be used to monitor the chip temperature and supply voltages, and also to measure external analog voltage signals. The XADC provides several interfaces through which external blocks can access it; this chapter uses the PS side to read information such as the chip temperature and voltages.

## 11.1 Introduction {#ch11-s1}

The XADC block of the ZYNQ SoC includes two 12-bit analog-to-digital converters with a conversion rate of up to 1 MSPS (one million samples per second). It has on-chip temperature and voltage sensors that can measure the temperature and supply voltages of the chip while it is operating. Users can set alarm thresholds to detect events such as over-temperature or abnormal supply voltages. In addition, through the analog multiplexer inside the XADC, it supports measuring up to 17 external analog input signals, of unipolar, bipolar and differential signal types.

In 7 series FPGAs, the XADC provides JTAG and DRP (dynamic reconfiguration port) interfaces for accessing its internal status and control registers. In ZYNQ-7000 SoC devices, the XADC adds a PS-XADC interface through which software in the PS controls the XADC block.

The system block diagram of the XADC block is shown below:

![Figure 11-1 XADC block system diagram](<RK_7020_Vitis.assets/p162_img1.png>){#fig-11-1 width=92%}

As can be seen from [Figure 11-1](#fig-11-1), the PL-JTAG interface can be used by the development tool (Vivado) to control the XADC block, including reading the chip temperature information. Software running in the PS can communicate with the XADC in two ways:

1.  Through the PS-XADC interface; in this case the PL does not need to be programmed;

2.  Through the PS-to-PL AXI Master interface (M\_AXI\_GP); in this case the AXI XADC IP core must be instantiated in the PL.

When the PS controls the XADC and the application has high performance requirements, the second method is recommended, because it uses a parallel data path (the DRP interface). The PS-XADC interface, like the PL-JTAG interface, uses a serial data path, which is relatively slow.

[]{#p163}

However, the PS-XADC interface uses no PL resources and does not require the PL to be programmed; the PL part only needs to be powered.

Note that the PL-JTAG interface and the PS-XADC interface cannot be used at the same time, whereas the XADC can arbitrate between the PL-JTAG interface (or the PS-XADC interface) and the DRP interface.

## 11.2 Experiment Task {#ch11-s2}

The task of this chapter's experiment is to read, through the PS-XADC interface, the chip temperature, supply voltages and other information measured by the XADC, and print them over the serial port.

## 11.3 Creating the Vivado Project {#ch11-s3}

From the experiment task we know that the PS side communicates with the XADC block on the PL side through the PS-XADC interface. First, the XADC block samples the temperature and voltages of the chip on the PL side; then the sampled temperature and voltage values are passed up to the processor through the PS-XADC interface on the PS side; finally the temperature and voltage values are printed over the UART. This gives the following system block diagram:

![Figure 11-2 System block diagram](<RK_7020_Vitis.assets/p163_img1.png>){#fig-11-2 width=92%}

As can be seen from the figure above, the CPU reads the temperature and voltage data sampled by the XADC block in the PL directly through the PS-XADC interface on the PS side, and then prints them over the serial port. Note that although resources inside the PL are used, the PL does not need to be configured, because a hard block is used.

This experiment can be done on the minimal system from the "Hello World" experiment; that is, no additional PS-side configuration and no PL-side peripherals are needed, and the ZYNQ peripherals can be configured quickly by importing the TCL file generated in the "Hello World" experiment.

As can also be seen from [Figure 11-3](#fig-11-3), in the ZYNQ PS configuration page the PS-XADC interface in the lower-right corner is grey, which means that it cannot be configured.

[]{#p164}

![Figure 11-3 PS configuration page](<RK_7020_Vitis.assets/p164_img1.png>){#fig-11-3 width=92%}

Once the TCL file has been imported, the Vivado project is essentially configured. No other peripherals need to be configured; simply export the XSA file to Vitis following the usual flow. These steps are the same as before and are not repeated here.

## 11.4 Creating the Vitis Project {#ch11-s4}

In Vitis, create an empty application project named "ps\_xadc", then create a new source file for the application project named "main.c".

Design approach of this program: from the experiment task we know that this experiment uses the XADC block to measure the chip temperature and voltages. First the XADC block must be initialized, and then the library functions provided by Xilinx are called to read the temperature and voltages measured by the XADC block. After the data have been read out, the temperature and voltage values are sampled once per interval; this experiment sets the sampling interval to 5 s, and you can set a reasonable interval according to your own needs. Finally, the sampled temperature and voltage values are printed over the UART.

The code is as follows:

```c
#include "xparameters.h"        //Device parameter information
#include "xadcps.h"             //PS-side XADC function declarations
#include "stdio.h"              //Contains the printf function declaration
#include "xil_printf.h"         //Contains the print function declaration
#include "sleep.h"              //Contains the sleep function declaration

#define XADC_DEVICE_ID   XPAR_XADCPS_0_DEVICE_ID //PS XADC device ID

static  XAdcPs           xadc_inst;              //XADC driver instance

int main(void)
{
    XAdcPs_Config *ConfigPtr;       //XADC configuration pointer
```

[]{#p165}

```c
    u32 temp_rawdata=0;             //Temperature raw data
    u32 vcc_pint_rawdata=0;         //PS core voltage   raw data
    u32 vcc_paux_rawdata;           //PS auxiliary voltage   raw data
    u32 vcc_pddr_rawData;           //PS DDR voltage      raw data
    u32 vcc_int_rawdata;            //PL core voltage   raw data
    u32 vcc_aux_rawdata;            //PL auxiliary voltage   raw data
    u32 vcc_bram_rawData;           //PL BRAM voltage     raw data

    float temp=0;                   //Temperature
    float vcc_pint=0;               //PS core voltage
    float vcc_paux=0;               //PS auxiliary voltage
    float vcc_pddr;                 //PS DDR voltage
    float vcc_int;                  //PL core voltage
    float vcc_aux;                  //PL auxiliary voltage
    float vcc_bram;                 //PL BRAM voltage

    //Initialize the XADC driver
    ConfigPtr = XAdcPs_LookupConfig(XADC_DEVICE_ID);
    XAdcPs_CfgInitialize(&xadc_inst, ConfigPtr, ConfigPtr->BaseAddress);

    //Set the XADC operating mode to "default safe mode"
    XAdcPs_SetSequencerMode(&xadc_inst, XADCPS_SEQ_MODE_SAFE);

    while(1){
      //Get the raw temperature sensor data
      temp_rawdata = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_TEMP);
      //Convert to temperature information
      temp = XAdcPs_RawToTemperature(temp_rawdata);

      //Get the VCCPINT sensor data and convert it to voltage information
      vcc_pint_rawdata = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VCCPINT);
      vcc_pint = XAdcPs_RawToVoltage(vcc_pint_rawdata);

      //Get the VCCPAUX sensor data and convert it to voltage information
      vcc_paux_rawdata = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VCCPAUX);
      vcc_paux = XAdcPs_RawToVoltage(vcc_paux_rawdata);

      //Get the VCCPDRO sensor data and convert it to voltage information
      vcc_pddr_rawData = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VCCPDRO);
```

[]{#p166}

```c
      vcc_pddr = XAdcPs_RawToVoltage(vcc_pddr_rawData);

      //Get the VCCINT sensor data and convert it to voltage information
      vcc_int_rawdata = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VCCINT);
      vcc_int = XAdcPs_RawToVoltage(vcc_int_rawdata);

      //Get the VCCAUX sensor data and convert it to voltage information
      vcc_aux_rawdata = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VCCAUX);
      vcc_aux = XAdcPs_RawToVoltage(vcc_aux_rawdata);

      //Get the VBRAM sensor data and convert it to voltage information
      vcc_bram_rawData = XAdcPs_GetAdcData(&xadc_inst, XADCPS_CH_VBRAM);
      vcc_bram = XAdcPs_RawToVoltage(vcc_bram_rawData);

      //Print the temperature and voltage information
      printf("Raw Temp    %lu, Real Temp    %fC \n", temp_rawdata,     temp);
      printf("Raw VccPInt %lu, Real VccPInt %fV \n", vcc_pint_rawdata, vcc_pint);
      printf("Raw VccPAux %lu, Real VccPAux %fV \n", vcc_paux_rawdata, vcc_paux);
      printf("Raw VccPDDR %lu, Real VccPDDR %fV \n", vcc_pddr_rawData, vcc_pddr);
      printf("Raw VccInt  %lu, Real VccInt  %fV \n", vcc_int_rawdata,  vcc_int);
      printf("Raw VccAux  %lu, Real VccAux  %fV \n", vcc_aux_rawdata,  vcc_aux);
      printf("Raw VccBram %lu, Real VccBram %fV \n\r",vcc_bram_rawData, vcc_bram);

      //Delay 5 s
      sleep(5);
    }

  return 0;
 }
```

In the main function, the XADC driver must first be initialized, as shown in lines 31 to 33 of the program. Then, in line 36 of the program, the XAdcPs\_SetSequencerMode() function is called to set the XADC operating mode to the default mode (safe mode). In this mode the XADC automatically monitors the data of the on-chip temperature and voltage sensors and saves the results in the status registers; the operation of the XADC is then independent of the settings of any other control registers. After the chip has powered up and configuration has completed, the XADC also operates in the default mode.

After the XADC has been configured, a while statement reads the temperature and voltage data sampled by the XADC in a loop.

[]{#p167}

First, the XAdcPs\_GetAdcData(XAdcPs \*InstancePtr, u8 Channel) function gets the raw sensor data sampled by the XADC. The second parameter of this function is the XADC channel number; each channel corresponds to different sensor data, as shown below:

![Figure 11-4 Data of each channel in XADC default mode](<RK_7020_Vitis.assets/p167_img1.png>){#fig-11-4 width=92%}

Next, the XAdcPs\_RawToTemperature( ) and XAdcPs\_RawToVoltage( ) functions convert the raw sensor data read out into temperature and voltage values in degrees Celsius and volts, respectively. At the end of the program we print the converted data, and after a delay of 5 seconds the values are read again.

## 11.5 Download and Verification {#ch11-s5}

After the program has been written and compiled, download it to the development board. When the download has completed, open the serial terminal software on the host PC. The chip temperature, voltages and other information are output once every 5 seconds, as shown below:

![Figure 11-5 Data of each channel in XADC default mode](<RK_7020_Vitis.assets/p167_img2.png>){#fig-11-5 width=92%}

The figure above shows that the serial terminal prints the temperature and voltage information correctly, which means that this experiment has been downloaded and verified successfully on the development board.

[]{#p168}

## 11.6 Chapter Summary {#ch11-s6}

This chapter mainly introduced the XADC block of the ZYNQ SoC. From this chapter we learned how to use the XADC block to measure the chip temperature, voltages and other information, and how to read the measured temperature and core voltage values through the PS-XADC interface.

[]{#p169}

# Chapter 12. QSPI Flash Read/Write Test Experiment {#ch12}

## 12.1 Introduction {#ch12-s1}

The QSPI Flash controller in the ZYNQ can operate in three modes: I/O mode, linear addressing mode, and legacy SPI mode.

In I/O mode, the software implements the communication protocol of the Flash device. The software writes Flash commands and data into the TXD registers of the controller, and then reads the received data out of the RXD register.

Linear addressing mode uses a set of device operations to reduce the overhead of software reading data from the Flash. Linear mode uses hardware to convert commands coming from the AXI interface into Flash instructions. For the user, reading the QSPI Flash in linear mode is as simple as reading a ROM. However, this mode supports only read operations, not write operations.

In legacy mode the QSPI Flash controller behaves like an ordinary SPI controller; this mode is used relatively rarely. The system block diagram of the QSPI Flash controller is shown below:

![Figure 12-1 QSPI system block diagram](<RK_7020_Vitis.assets/p169_img1.png>){#fig-12-1 width=92%}

As can be seen from [Figure 12-1](#fig-12-1), the QSPI Flash controller connects to external Flash devices through the MIO and supports three modes: single slave device mode, dual slave device parallel mode, and dual slave device stacked mode. Single slave device mode means a single external flash, which is accessed over 4-bit I/O (that is, quad, dual or single wire). Dual slave device parallel mode connects the I/Os of each flash separately, extending the bus to 8 bits to access two flashes at the same time, which expands the QSPI Flash capacity. Dual slave device stacked mode uses the chip-select SS signal to select which flash is enabled. The flash interface is still 4 bits wide, that is, only one flash can be operated at a time. Using a dual slave device mode expands the storage capacity of the QSPI Flash.

When a single device is used, the direct memory access address map of the Flash device is FC00\_0000 to FCFF\_FFFF (16 MB). In dual-device mode, the address space can be extended to FC00\_0000 to FDFF\_FFFF (32 MB).

In addition, the figure above shows two types of interfaces on the left side of the controller: the AXI interface and the APB interface. The AXI interface is used for linear addressing mode, and the APB interface for I/O mode.

The block diagram of the QSPI Flash controller is shown in [Figure 12-2](#fig-12-2); it clearly shows the difference between the two modes of the QSPI Flash controller. Because linear addressing mode does not support write operations, this experiment focuses on I/O mode.

[]{#p170}

In I/O mode, the software has to convert commands and data into instructions of the QSPI Flash protocol, and the converted instructions are written into the Tx FIFO. The transmit logic then performs parallel-to-serial conversion of the Tx FIFO contents according to the QSPI interface specification, and finally sends the converted data to the Flash memory through the MIO. While the transmit logic sends out the data in the Tx FIFO, the receive logic samples the transmitted serial data, performs serial-to-parallel conversion and stores the result in the Rx FIFO.

For a read operation, after the read instruction and the read address have been sent, the MIO switches from output mode to input mode under the control of the transmit logic, and the data read from the Flash are stored in the Rx FIFO. Because the Rx FIFO also receives the instructions sent by the software, the raw data in the Rx FIFO must be filtered to obtain the valid data read from the Flash.

![Figure 12-2 QSPI Flash controller functional block diagram](<RK_7020_Vitis.assets/p170_img1.png>){#fig-12-2 width=92%}

## 12.2 Experiment Task {#ch12-s2}

The task of this chapter's experiment is to use the QSPI Flash controller to first write to and then read from the QSPI Flash on the development board. Whether the write and read operations are correct is verified by comparing whether the data read out equal the data written.

## 12.3 Creating the Vivado Project {#ch12-s3}

From the experiment task we know that this experiment performs read and write operations on the QSPI Flash, so a QSPI Flash controller is certainly needed. The results of the QSPI Flash operations are finally printed over the UART. This gives the following system block diagram:

[]{#p171}

![Figure 12-3 System block diagram](<RK_7020_Vitis.assets/p171_img1.png>){#fig-12-3 width=92%}

As can be seen from the figure above, this experiment adds a QSPI Flash controller on top of the "Hello World" experiment. The controller performs the read and write operations on the QSPI Flash, and the result of comparing the read and written data is printed over the serial port.

In the "Hello World" experiment, the QSPI Flash ports were already configured so that the configuration file could boot from the QSPI. This experiment therefore only needs to import the TCL file saved in the "Hello World" experiment to complete the Vivado project configuration, so this chapter does not repeat the configuration of the Vivado project.

After the project has been imported, save it and export the XSA file to the Vitis project.

## 12.4 Creating the Vitis Project {#ch12-s4}

In Vitis, create an empty application project named "qspi\_Flash\_test". Then create a new source file "main.c" for the application project.

Design approach of this program: to read and write the QSPI Flash, the QSPI Flash must first be initialized. After initialization, one page of data (256 bytes) is written at the start read/write position of the QSPI Flash (DATA\_OFFSET); the written data are then read back and stored at an arbitrary address in the QSPI Flash (here we store them at address 0x55000; you can also choose another address). Finally, each byte written is compared with each byte read, and the result of the comparison is printed over the UART.

First of all, when using an unfamiliar peripheral it is best to start from the demo provided by Xilinx: studying the official demo lets you master the use of the peripheral quickly. The C program of this experiment is a modified version of the official example program "xqspips\_Flash\_polled\_example.c", which demonstrates how to read and write the QSPI Flash in polled mode.

[]{#p172}

![Figure 12-4 Importing the official example](<RK_7020_Vitis.assets/p172_img1.png>){#fig-12-4 width=92%}

At the beginning of the program a series of parameters is defined, including the Flash device commands, the offsets of the data fields in the Flash BUFFER, and the number and size of the Flash device PAGEs and SECTORs. These values differ between Flash device models and must be taken from the device datasheet.

```c
#include "xparameters.h"    /* SDK generated parameters */
#include "xqspips.h"        /* QSPI device driver */
#include "xil_printf.h"

#define QSPI_DEVICE_ID      XPAR_XQSPIPS_0_DEVICE_ID

//Commands sent to the Flash device
#define WRITE_STATUS_CMD    0x01
#define WRITE_CMD           0x02
#define READ_CMD            0x03
#define WRITE_DISABLE_CMD   0x04
#define READ_STATUS_CMD     0x05
#define WRITE_ENABLE_CMD    0x06
#define FAST_READ_CMD       0x0B
#define DUAL_READ_CMD       0x3B
#define QUAD_READ_CMD       0x6B
#define BULK_ERASE_CMD      0xC7
#define SEC_ERASE_CMD       0xD8
#define READ_ID             0x9F

//Offsets of the data fields in the Flash BUFFER
#define COMMAND_OFFSET      0 // Flash instruction
```

[]{#p173}

```c
#define ADDRESS_1_OFFSET    1 // MSB byte of address to read or write
#define ADDRESS_2_OFFSET    2 // Middle byte of address to read or write
#define ADDRESS_3_OFFSET    3 // LSB byte of address to read or write
#define DATA_OFFSET         4 // Start of Data for Read/Write
#define DUMMY_OFFSET        4 // Dummy byte offset for reads

#define DUMMY_SIZE          1 // Number of dummy bytes for reads
#define RD_ID_SIZE          4 // Read ID command + 3 bytes ID response
#define BULK_ERASE_SIZE     1 // Bulk Erase command size
#define SEC_ERASE_SIZE      4 // Sector Erase command + Sector address

#define OVERHEAD_SIZE       4 // control information: command and address

#define SECTOR_SIZE         0x10000
#define NUM_SECTORS         0x100
#define NUM_PAGES           0x10000
#define PAGE_SIZE           256
```

Next, lines 50 to 55 of the program declare six functions, which are provided by the example program mentioned above. The last of them, QspiFlashPolledExample(XQspiPs \*QspiInstancePtr, u16 QspiDeviceId), is modified to simplify the read/write test procedure. The other functions, such as erase FlashErase(), write FlashWrite() and read FlashRead(), can be used as library functions.

```c
void FlashErase(XQspiPs *QspiPtr, u32 Address, u32 ByteCount);
void FlashWrite(XQspiPs *QspiPtr, u32 Address, u32 ByteCount, u8 Command);
void FlashRead(XQspiPs *QspiPtr, u32 Address, u32 ByteCount, u8 Command);
int  FlashReadID(void);
void FlashQuadEnable(XQspiPs *QspiPtr);
int  QspiFlashPolledExample(XQspiPs *QspiInstancePtr, u16 QspiDeviceId);
```

The function QspiFlashPolledExample(XQspiPs \*QspiInstancePtr, u16 QspiDeviceId) after modification is shown below:

```c
int QspiFlashPolledExample(XQspiPs *QspiInstancePtr, u16 QspiDeviceId)
{
      //int Status;
    u8 *BufferPtr;
    u8 UniqueValue;
    int Count;
    int Page;
    XQspiPs_Config *QspiConfig;

    //Initialize the QSPI driver
```

[]{#p174}

```c
    QspiConfig = XQspiPs_LookupConfig(QspiDeviceId);
    XQspiPs_CfgInitialize(QspiInstancePtr, QspiConfig, QspiConfig->BaseAddress);
    //Initialize the read/write BUFFERs
    for (UniqueValue = UNIQUE_VALUE, Count = 0; Count < PAGE_SIZE;
         Count++, UniqueValue++) {
        WriteBuffer[DATA_OFFSET + Count] = (u8)(UniqueValue + Test);
    }
    memset(ReadBuffer, 0x00, sizeof(ReadBuffer));

    //Set manual start and manual chip-select mode
    XQspiPs_SetOptions(QspiInstancePtr, XQSPIPS_MANUAL_START_OPTION |
            XQSPIPS_FORCE_SSELECT_OPTION |
            XQSPIPS_HOLD_B_DRIVE_OPTION);
    //Set the QSPI clock divider (prescaler)
    XQspiPs_SetClkPrescaler(QspiInstancePtr, XQSPIPS_CLK_PRESCALE_8);
    //Assert the chip-select signal
    XQspiPs_SetSlaveSelect(QspiInstancePtr);
    //Read the Flash ID
    FlashReadID();
    //Enable Flash Quad mode
    FlashQuadEnable(QspiInstancePtr);
    //Erase the Flash
    FlashErase(QspiInstancePtr, TEST_ADDRESS, MAX_DATA);
    //Write data to the Flash
    for (Page = 0; Page < PAGE_COUNT; Page++) {
       FlashWrite(QspiInstancePtr, (Page * PAGE_SIZE) + TEST_ADDRESS,
              PAGE_SIZE, WRITE_CMD);
    }
    //Read data back from the Flash in QUAD mode
    FlashRead(QspiInstancePtr, TEST_ADDRESS, MAX_DATA, QUAD_READ_CMD);

    //Compare the data written to the Flash with the data read back from it
    BufferPtr = &ReadBuffer[DATA_OFFSET + DUMMY_SIZE];
    for (UniqueValue = UNIQUE_VALUE, Count = 0; Count < MAX_DATA;
         Count++, UniqueValue++) {
        if (BufferPtr[Count] != (u8)(UniqueValue + Test)) {
             return XST_FAILURE;
        }
    }
  return XST_SUCCESS;
}
```

[]{#p175}

The example function shows that the QSPI Flash controller driver is initialized first, and then the read and write BUFFERs are initialized. After initialization the Write Buffer holds the test data to be written to the Flash, while the Read Buffer is cleared to all zeros, ready to receive the data read back from the Flash, which is then compared with the data in the Write Buffer.

Next, the QSPI Flash controller is configured by calling library functions from the xqspips.h header file. It is configured for manual start and manual chip-select mode, and the chip-select signal is asserted. In I/O mode, the QSPI Flash controller has two flow control methods: manual mode and automatic mode. In manual mode, the user controls the start of the data transfer; manual mode is further divided into "manual chip select" and "automatic chip select", which refer to who controls the chip-select signal. With automatic chip select, the amount of data per transfer is limited by the depth of the Tx FIFO, while manual chip select is better suited to bulk data transfers. Asserting the chip-select signal marks the start of a Flash transfer sequence.

Finally, the functions provided by the example program "xqspips\_Flash\_polled\_example.c" are called to perform a series of Flash operations, including reading the Flash ID, enabling Flash Quad mode, erasing the Flash, and so on. The core part is writing test data to a given Flash address with the FlashWrite() function, and then reading the data back from that address with the FlashRead() function into the read BUFFER.

Whether the Flash read/write test succeeded is decided by checking that the data in the write BUFFER and in the read BUFFER are identical.

The rest of the program implements the series of Flash operation functions declared earlier. Since we call them directly as library functions, their code is not listed here. If you are interested, you can study how these functions convert the read/write instructions and data into the command format required by the QSPI Flash. In fact, all of these functions are implemented by calling the library function XQspiPs\_PolledTransfer( ) from the xqspips.h header file.

## 12.5 Download and Verification {#ch12-s5}

After the program has been written and compiled, download it to the development board. When the download is complete, open the serial terminal software on the host PC; the printed messages appear in it, as shown in the figure below:

![Figure 12-5 Serial port output](<RK_7020_Vitis.assets/p175_img1.png>){#fig-12-5 width=92%}

The figure above shows that the serial port prints the read/write result correctly, which means that this experiment has been downloaded and verified successfully on the development board.

[]{#p176}

## 12.6 Chapter Summary {#ch12-s6}

This chapter described the QSPI Flash controller in ZYNQ in detail. Its main point is the workflow of the QSPI Flash controller in I/O mode; finally, the read and write operations on the QSPI Flash deepen the reader's understanding of the QSPI Flash controller.

[]{#p177}

# Chapter 13. Reading and Writing an EEPROM with the I2C Controller {#ch13}

An EEPROM is a non-volatile memory used in computer systems. It is also often used as a data storage device in embedded systems, and it is widely used where small amounts of data must be stored, such as in IoT and wearable devices.

The IOP part of the PS side of ZYNQ series chips contains two I2C controllers (I2C0, I2C1). The controller interface needs only one data line (SDA) and one clock line (SCL).

## 13.1 Introduction {#ch13-s1}

### 13.1.1 The I2C Controller {#ch13-s1-1}

The I2C bus has a wide range of uses, such as register configuration and EEPROM access; more importantly, a very large number of peripherals can be attached to an I2C bus. It saves a lot of IO resources when accessing low-speed devices, and since it is a standard bus interface, it is very convenient to use.

The I2C controller is a controller with an I2C bus interface. It can act as a master or as a slave and supports a maximum rate of 400 Kb/s. The system block diagram of the I2C controller is shown below.

![Figure 13-1 I2C controller system block diagram](<RK_7020_Vitis.assets/p177_img1.png>){#fig-13-1 width=92%}

The figure above shows that the two I2C controllers on the PS side are I2C0 and I2C1, with interrupt request IDs 57 and 80 respectively. The I2C Controllers and the Control Regisers (sic: "Control Registers" in the figure) are connected to the processor through the APB bus, and the I2C controllers are connected to MIO or EMIO pins through the two signal lines SCL and SDA. The control registers configure the operating mode of the I2C controller. In addition, the SCL clock frequency is determined by the APB bus clock (CPU\_1x clock) and by the two clock divisors (divisor\_a and divisor\_b) in the control register (Controller Register).

The peripheral block diagram of the I2C controller is shown in the figure below.

[]{#p178}

![Figure 13-2 I2C controller peripheral block diagram](<RK_7020_Vitis.assets/p178_img1.png>){#fig-13-2 width=92%}

The figure above shows that the processor can initialize and configure the I2C controller, send data and receive data through the APB bus. It obtains the working status of the I2C controller from the value of the read-only Status Register, and it configures the two clock divisors in the control register (Controller Register) to generate the clock enable signal. The I2C controller supports setting the HOLD bit in the Control Register: when a data transfer is complete, the SCL line is then held low to keep the transmitting device from continuing to transmit; this prevents an overflow in the receiving device. The controller supports a timeout (TO) interrupt: at any time, if the SCL line is held low by the master or by the addressed slave for longer than the period specified in the Timeout register, a timeout (TO) interrupt is generated to avoid a stall.

Operating modes of the I2C controller: the I2C controller can operate in master mode, slave monitor mode, slave mode and multi-master mode.

In master mode, the processor can start an I2C transfer only by writing the slave device address to the I2C address register. A data interrupt or a transfer-complete interrupt notifies the processor that received data is available. Software can program the I2C controller for normal (7-bit) addressing mode or extended (10-bit) addressing mode.

Slave monitor mode is active only when the controller is in master mode and the SLVMON bit in the control register is set. In slave monitor mode, the controller keeps trying to start a transfer with a specific slave until that slave responds with an ACK.

In slave mode, only the 7-bit addressing mode is supported.

In I2C multi-master mode, the Zynq-7000 SoC device acts as one master and shares the bus with other masters. In this mode, the I2C clock (I2C\_SCL) is driven by the device that is acting as the master.

In this example, the EEPROM is an IIC slave, so this experiment uses the IIC controller in master mode for the EEPROM read/write test.

### 13.1.2 I2C Controller Start-up Sequence {#ch13-s1-2}

The start-up sequence of the I2C controller is as follows:

1.  Reset the controller;

2.  Configure the IO pin signals. SDA and SCL can be connected to MIO or EMIO;

3.  Configure the clock;

4.  Configure the controller functions (set the I2C transfer parameters through the control register);

5.  []{#p179}Configure the interrupts; the data in the FIFO is handled through interrupts;

6.  Transfer data;

### 13.1.3 Transferring Data {#ch13-s1-3}

Transfers can be done by polling or by interrupts. For a read transfer in master mode, the upper limit of the data count is 255 bytes.

The following examples show the steps for read and write transfers in master mode using interrupts, and the steps in slave monitor mode.

#### Sequence for a read transfer in master mode using interrupts {.unnumbered .unlisted}

1.  Set the transfer direction to read and clear the FIFO.

2.  Clear the interrupts (read the interrupt status register and write the value read back to it).

3.  Configure the Interrupt Enable Register: set the corresponding interrupt flag bits to enable the interrupts Timeout, NACK (not acknowledged), Rx overflow (receive overflow), Arbitration lost, DATA (a data interrupt is generated when the number of transferred data bytes reaches 14) and Completion (transfer complete).

4.  Configure the Transfer Size Register, which sets the number of data bytes of a single read transfer. If a single read transfer is larger than the FIFO depth, set Control\_reg\[HOLD\] to 1.

5.  Configure the slave device address: write the slave device address to the address register.

6.  Wait for the FIFO to receive data.

7.  Detect the completion of the transfer.

#### Sequence for a write transfer in master mode using interrupts {.unnumbered .unlisted}

1.  Set the transfer direction to write and clear the FIFO.

2.  Clear the interrupts (read the interrupt status register and write the value read back to it).

3.  Configure the Interrupt Enable Register: set the corresponding interrupt flag bits to enable the interrupts Timeout, NACK (not acknowledged), Tx overflow (transmit overflow), Arbitration lost, DATA (a data interrupt is generated when the number of transferred data bytes reaches 14) and Completion (transfer complete).

4.  Configure the Transfer Size Register, which sets the number of data bytes of a single write transfer. If a single write transfer is larger than the FIFO depth, set Control\_reg\[HOLD\] to 1.

5.  Calculate the free space in the FIFO.

6.  Fill the FIFO with data.

7.  Configure the slave device address: write the slave device address to the address register.

8.  Wait for the data to be sent.

9.  Detect the completion of the transfer (check whether Interrupt\_status\_reg \[COMP\] is set to 1).

#### Sequence in slave monitor mode {.unnumbered .unlisted}

1.  Select slave monitor mode and clear the FIFO.

2.  Clear the interrupts.

3.  Enable the interrupt (set Interrupt\_en\_reg \[SLV\_RDY\] to 1).

4.  Set the slave monitor delay.

5.  Write the slave address to the address register.

6.  Wait for the slave to respond. (Poll until Interrupt\_status\_reg\[SLV\_RDY\] = 1)

[]{#p180}

## 13.2 Experiment Task {#ch13-s2}

The task of this chapter is to use the I2C controller in master mode, interrupt-driven, to write the data 0~31 to memory addresses 0 to 31 of the on-board EEPROM (AT24C256) on the PL side; after writing, it reads back the data at memory addresses 0~31 and compares the data read with the data written. If they match, the serial port prints a message that the read/write test succeeded.

## 13.3 Hardware Design {#ch13-s3}

Use the PS I2C controller to access the EEPROM on MIO14 and MIO15. Print the results over UART. The schematic shows the connections.

![Figure 13-3 EEPROM hardware connection diagram](<RK_7020_Vitis.assets/p180_img1.png>){#fig-13-3 width=69%}

## 13.4 Creating the Vivado Project {#ch13-s4}

1.  Based on the "Hello World" experiment, import the TCL file of the "Hello World" experiment. Then select "MIO Configuration" in the navigation pane on the left, select "I2C 0" in the "Peripheral" column on the right, select MIO14 and MIO15 in the "IO" column, and finally click "OK" in the bottom right corner.

    ![Figure 13-4 I2C controller configuration page](<RK_7020_Vitis.assets/p180_img2.png>){#fig-13-4 width=86%}

2.  []{#p181}In the Diagram window, select "Run Block Automation", which connects the PS block ports automatically. After the connection the block looks as shown below: one IIC controller port is enabled, as shown in the figure below:

    ![Figure 13-5 ZYNQ7 Processing System block](<RK_7020_Vitis.assets/p181_img1.png>){#fig-13-5 width=73%}

3.  In the Sources window, right-click the Block Design file "system.bd" and run "Generate Output Products" and then "Create HDL Wrapper". Import the generated XSA file into Vitis.

## 13.5 Creating the Vitis Project {#ch13-s5}

1.  In Vitis, create a new empty application project named "IIC\_RW\_EEPROM". Then create a new source file "main.c" for the application project and enter the code of this experiment into the new main.c file.

    ![Figure 13-6 Creating the main.c file](<RK_7020_Vitis.assets/p181_img2.png>){#fig-13-6 width=56%}

2.  The C program of this experiment is a modified version of the official example program "xiicps\_eeprom\_intr\_example.c", which demonstrates how to run a read/write test on an EEPROM in interrupt mode.

    At the beginning of the program a series of parameters is defined, including the ID of the I2C controller, the rate of the SCL clock line, the slave monitor loop counter, the PAGE size of the EEPROM device, the start address of the read/write test, the word address and other information.

    []{#p182}

    ```c
    #define INTC_DEVICE_ID   XPAR_SCUGIC_SINGLE_DEVICE_ID // GIC device ID
    #define I2C0_DEVICE_ID   XPAR_XIICPS_0_DEVICE_ID    //device ID of IIC controller 0
    #define I2C0_INT_ID      XPAR_XIICPS_0_INTR         //interrupt ID of IIC controller 0

    #define IIC_SCLK_RATE       100000                   //IIC clock rate
    #define SLV_MON_LOOP_COUNT 0x0001FFFF                //slave monitor loop counter

    //page size of the on-board eeprom device is 32 bytes
    #define PAGE_SIZE_32    32
    //start word address of the read/write test in the eeprom
    #define EEPROM_START_ADDRESS    0
    ```

3.  Next, four flag signals are declared with the "volatile" keyword. The C language defines the "volatile" keyword as follows: volatile reminds the compiler that the variable declared after it may change at any time, so every time the compiled program needs to store or read this variable, the compiler is told not to optimize the variable and to read the data directly from the variable's memory address, which gives stable access to special addresses. In this example program, the purpose is to change the values of these four flag signals in the interrupt service routine so that other parts of the program can check them.

    ```c
    volatile u8 TransmitComplete;   //flag: transmit complete
    volatile u8 ReceiveComplete;    //flag: receive complete
    volatile u32 TotalErrorCount;   //total error count
    volatile u32 SlaveResponse;     //flag: slave responded
    ```

4.  Next, the program declares eight functions. These functions are provided by the Xilinx example program; the main changes are made to the functions IicPsEepromIntrExample(void) and IicPsFindEeprom(u16 \*Eeprom\_Addr, u32 \*PageSize) to simplify the read/write test, while the other functions, such as EepromWriteData() for writing data and EepromReadData() for reading data, are basically unchanged. Take the code of IicPsEepromIntrExample(void) as an example:

    ```c
    //Write one page of data to the EEPROM, read one page back and verify the data
    int IicPsEepromIntrExample()
    {
        u32 Index;
        int Status;
        AddressType Address = EEPROM_START_ADDRESS;
        int WrBfrOffset;
        //Find the eeprom device
        IicPsFindEeprom(&EepromSlvAddr,&PageSize);

        //Initialize the write buffer and the read buffer
            WriteBuffer[0] = (u8) (Address >> 8);
            WriteBuffer[1] = (u8) (Address);
            WrBfrOffset = 2;
        for (Index = 0; Index < PageSize; Index++) {
            WriteBuffer[WrBfrOffset + Index] = Index;
            ReadBuffer[Index] = 0;
    ```

    []{#p183}

    ```c
        }
        //Write data to the eeprom
        Status = EepromWriteData(&IicInstance, WrBfrOffset + PageSize);
        if (Status != XST_SUCCESS) {
            return XST_FAILURE;
        }
        //Read data from the eeprom
        Status = EepromReadData(&IicInstance, ReadBuffer, PageSize);
        if (Status != XST_SUCCESS) {
            return XST_FAILURE;
        }
        //Check that the data read back matches the data written
        for (Index = 0; Index < PageSize; Index++) {
            if (ReadBuffer[Index] != WriteBuffer[Index + WrBfrOffset]) {
                return XST_FAILURE;
            }
        }
        return XST_SUCCESS;
    }
    ```

5.  The main function of the program is very simple: it calls the modified example function IicPsEepromIntrExample(void) to run the EEPROM read/write test and prints the final test result. The code of this example function is listed below:

    ```c
    //Write one page of data to the EEPROM, read one page back and verify the data
    int IicPsEepromIntrExample()
    {
        u32 Index;
        int Status;
        AddressType Address = EEPROM_START_ADDRESS;
        int WrBfrOffset;
        //Find the eeprom device
        IicPsFindEeprom(&EepromSlvAddr,&PageSize);

        //Initialize the write buffer and the read buffer
            WriteBuffer[0] = (u8) (Address >> 8);
            WriteBuffer[1] = (u8) (Address);
            WrBfrOffset = 2;
        for (Index = 0; Index < PageSize; Index++) {
            WriteBuffer[WrBfrOffset + Index] = Index;
            ReadBuffer[Index] = 0;
        }
        //Write data to the eeprom
        Status = EepromWriteData(&IicInstance, WrBfrOffset + PageSize);
    ```

    []{#p184}

    ```c
        if (Status != XST_SUCCESS) {
            return XST_FAILURE;
        }
        //Read data from the eeprom
        Status = EepromReadData(&IicInstance, ReadBuffer, PageSize);
        if (Status != XST_SUCCESS) {
            return XST_FAILURE;
        }
        //Check that the data read back matches the data written
        for (Index = 0; Index < PageSize; Index++) {
            if (ReadBuffer[Index] != WriteBuffer[Index + WrBfrOffset]) {
                return XST_FAILURE;
            }
        }
        return XST_SUCCESS;
    }
    ```

    The example function first looks for the EEPROM device. The function IicPsFindEeprom uses slave monitor mode to check whether a slave is available on the I2C bus. When the EEPROM is detected on the I2C bus, WriteBuffer and ReadBuffer are initialized. Because the AT24C64 is a device with a two-byte word address and each page holds 32 bytes (sic: the on-board EEPROM is the AT24C256, see section 13.2, and its pages hold 64 bytes; the test writes 32 bytes), the WriteBuffer offset WrBfrOffset is 2 and the page size PageSize is 32. The EEPROM read/write test runs as follows:

    Assign the 32 values 0-31 to WriteBuffer and clear ReadBuffer → write the data in WriteBuffer to the EEPROM → read the data in the EEPROM into ReadBuffer → compare the data in WriteBuffer with the data in ReadBuffer → decide whether the EEPROM read/write test succeeded.

    Listing all the other functions would take up a lot of space, so they are not all listed here; if you are interested, you can study them in the code yourself.

6.  After the code is written and compiled, download the program to the ZYNQ. When the download is complete, the test result is printed over the serial port. It shows that the data the PS side read from word addresses 0-31 of the EEPROM is 0-31, which matches the data written to the EEPROM before. This means that the EEPROM read/write function through the I2C controller in this experiment works. The serial port output is shown in the figure below:

    ![Figure 13-7 Serial port output](<RK_7020_Vitis.assets/p184_img1.png>){#fig-13-7 width=88%}

[]{#p185}

## 13.6 Chapter Summary {#ch13-s6}

This chapter introduced the I2C controller, mainly its system architecture, operating modes, related registers and the official driver library functions.

The system architecture of the controller shows that its working clock comes from the clock subsystem on the PS side, that the processor accesses the controller through the APB bus, and that the controller interface can be routed to external devices through MIO or EMIO.

The controller has the following operating modes: master mode, slave monitor mode, slave mode and multi-master mode, of which master mode is the most commonly used. The operating mode is set through the MS bit and the SLVMON bit in the Control Register.

The example sends and receives data with the controller in master mode using interrupts, so the official functions called to send and receive data are XIicPs\_MasterSend and XIicPs\_MasterRecv respectively. To write to and read from the EEPROM by polling instead, the corresponding official functions are XIicPs\_MasterSendPolled and XIicPs\_MasterRecvPolled.

[]{#p186}

# Chapter 14. SD Card TXT File Read/Write Experiment {#ch14}

An SD memory card is a storage device based on semiconductor flash memory. It is small, transfers data quickly and supports hot plugging, and it is widely used in portable devices such as mobile phones and multimedia players. In this chapter we use the ZYNQ development board to learn how to read and write TXT files on an SD card (here specifically a Micro SD card, i.e. a TF card).

## 14.1 Introduction {#ch14-s1}

The SD card slot on the development board is designed for the small card and accepts a Micro SD card, also called a TF card. Before introducing the TF card, we first introduce the larger memory card, the SD card.

### 14.1.1 SD Card Introduction {#ch14-s1-1}

The full English name of the SD card is Secure Digital Card (in Chinese also called a "secure digital memory card"). It was developed on the basis of the MMC card (MultiMedia Card) and mainly adds two features: higher security and faster read/write speed. SD and MMC cards have the same length and width, 32mm x 24mm; the difference is that an SD card is 2.1mm thick while an MMC card is 1.4mm thick. The SD card is slightly thicker than the MMC card to hold larger-capacity storage cells; the SD card also has more contact pins than the MMC card and an additional write-protect switch on its side. SD cards remain upward compatible with MMC cards, that is, an MMC card can be accessed by newer SD devices (compatibility depends on the application software), but an SD card cannot be accessed by an MMC device. SD and MMC cards can be told apart by the marking on the card: in the figure below, the left card, marked with the "MultiMediaCard" lettering, is an MMC card, and the right card, marked with the "SD" lettering, is an SD card.

```{=typst}
#block(breakable: false, width: 100%)[
#set align(center)
```

![](<RK_7020_Vitis.assets/p186_img2.jpg>){width=22%} ![](<RK_7020_Vitis.assets/p186_img1.jpg>){width=22%}

[Figure 14-1 MMC card appearance (left) and SD card appearance (right)]{#fig-14-1}

```{=typst}
]
```

The SD card in the right-hand picture above is actually an SDHC card. By storage capacity, SD cards fall into 3 classes: SD cards, SDHC cards (Secure Digital High Capacity) and SDXC cards (SD eXtended Capacity). The SD card was developed from the MMC card and uses the FAT12/FAT16 file system; SD cards follow the SD1.0 protocol specification, which limits the maximum capacity of an SD card to 2GB. The SDHC card is a high-capacity SD card using the FAT32 file system; SDHC cards follow the SD2.0 protocol specification, which defines an SDHC capacity range of 2GB to 32GB. The SDXC card is a newer standard: unlike SD and SDHC cards, which use the FAT file system, SDXC cards use the exFAT file system, i.e. the extended FAT file system. SDXC cards follow the SD3.0 protocol specification, which defines an SDXC capacity range of 32GB to 2TB (2048GB); they are generally used in mid-range to high-end DSLR cameras and HD camcorders.

[]{#p187}

SD cards of different protocol specifications indicate their speed classes in different ways. The SD1.0 protocol specification (rarely used now) uses "X" to denote the speed classes; the SD2.0 protocol specification uses Speed Class; the SD3.0 protocol specification uses UHS (Ultra High Speed). The SD2.0 specification divides SD cards by speed class into normal cards (Class2, Class4, Class6) and high-speed cards (Class10); the SD3.0 specification divides them into UHS speed classes 1 and 3. The read/write speeds and applications of the different classes are shown in the figure below.

![Figure 14-2 SD card speed class markings](<RK_7020_Vitis.assets/p187_img1.png>){#fig-14-2 width=92%}

An SD card has 9 pins and can operate in SDIO mode or SPI mode. In SDIO mode, six signal lines are used: CLK, CMD and DAT\[3:0\]; in SPI mode, four signal lines are used: CS (SDIO\_DAT\[3\]), CLK (SDIO\_CLK), MISO (SDIO\_DAT\[0\]) and MOSI (SDIO\_CMD). The SD card interface definition and the function of each pin are shown in the figure below.

![Figure 14-3 SD card interface definition and pin functions](<RK_7020_Vitis.assets/p187_img2.png>){#fig-14-3 width=92%}

Besides standard SD cards, the market also offers the Micro SD card (originally named TF card), an extremely small flash memory card invented by SanDisk and mainly used in mobile phones. Inserted into an adapter, a MicroSD card can be used as an SD card; its operating timing is the same as that of an SD card. The MicroSD card interface definition and the function of each pin are shown in the figure below.

[]{#p188}

![Figure 14-4 MicroSD card interface definition and pin functions](<RK_7020_Vitis.assets/p188_img1.png>){#fig-14-4 width=92%}

In version 2.0 of the standard SD card, the operating clock frequency can reach 50MHz. In SDIO mode, with a 4-bit data width, a transfer rate of 200Mbps (50M x 4bit) can be reached in theory; in SPI mode, with a 1-bit data width, a transfer rate of 50Mbps can be reached in theory. The SD card therefore transfers faster in SDIO mode, but its operating timing is also more complex. It is worth mentioning that ZYNQ integrates two SD card controllers, and the Xilinx Vitis standalone environment already has the FATFS file system ported (called xilffs in the Vitis software). Therefore, after adding the xilffs library in Vitis, the program can operate the SD card using the API functions of FATFS.

### 14.1.2 SD Card Controller (SD/SDIO Controller) {#ch14-s1-2}

The SD card controller in ZYNQ complies with the SD2.0 protocol specification; its interface is compatible with eMMC, MMC3.31, SDIO2.0, SD2.0 and SPI, and it supports SDHC and SDHS devices. The SD card controller supports SDMA (single-operation DMA), ADMA1 (DMA limited to 4K boundaries) and ADMA2 (allows any location and any size in a 32-bit system). The ARM processor accesses the SD card controller via the AHB bus; to raise throughput bandwidth, the SD controller uses a separate double-buffered FIFO for each of its read and write channels. Its internal block diagram is shown in the figure below:

![Figure 14-5 SD card controller internal block diagram](<RK_7020_Vitis.assets/p188_img2.png>){#fig-14-5 width=92%}

The read and write channels of the controller each use an independent double-buffered FIFO, 512 bytes deep, to perform read and write operations. During a write operation, the processor writes data into one FIFO while the data of the other FIFO is written to the SD bus; during a read operation, the data on the SD bus is written into one FIFO while the processor reads the data out of the other FIFO. With this double-buffer mechanism, the SD card controller ensures maximum bandwidth.

[]{#p189}

### 14.1.3 FATFS File System {#ch14-s1-3}

FATFS is a fully open-source, free FAT file system module designed specifically for small embedded systems. It is written entirely in standard C, so it is highly independent of the hardware platform and can easily be ported to all kinds of embedded processors. The Xilinx Vitis standalone environment already has the FATFS file system ported, so after adding the xilffs library in Vitis, the program can operate the SD card using the API functions of FATFS.

The features of FATFS are as follows:

-   Clear structure and a small amount of code; the file system and the low-level IO are kept separate, which makes it especially suitable for beginners;

-   Supports up to 10 logical drives and two levels of folders;

-   Supports the FAT12/FAT16 and FAT32 file systems;

-   Supports long file names.

These features, together with the open-source and free principle, make FATFS very widely used. The layered structure of the FATFS module is shown in the figure below:

![Figure 14-6 FATFS layer structure](<RK_7020_Vitis.assets/p189_img1.jpg>){#fig-14-6 width=84%}

The top layer is the application layer. The user does not need to care about the internal structure of FATFS or the complex FAT protocol; it is enough to call the series of application interface functions that the FATFS module provides to the user, such as f\_open, f\_read, f\_write and f\_close, and reading/writing files is as simple as on a PC.

The middle layer is the FATFS module, which implements the FAT file read/write protocol. The FATFS module is provided as ff.c and ff.h. Unless necessary, users generally do not need to modify them; to use them, simply include the header file.

The bottom-layer interface provided by the FATFS module comprises the storage medium read/write interface (disk I/O) and a real-time clock that supplies the file creation and modification times.

[]{#p190}

For an introduction to the FATFS source code and its API functions, see the website <http://elm-chan.org/fsw/ff/00index_e.html>.

## 14.2 Experiment Task {#ch14-s2}

The experiment task of this chapter is to use the FATFS library built into Xilinx Vitis to read and write a TXT text file on the TF card, and to print the read/write test results through the serial port.

## 14.3 Hardware Design {#ch14-s3}

The development board has one SD card interface, which accepts a Micro SD card (TF card). The schematic is shown in the figure below:

![Figure 14-7 Micro SD card schematic](<RK_7020_Vitis.assets/p190_img1.png>){#fig-14-7 width=92%}

U16 (TXS02612RTWR) in [Figure 14-7](#fig-14-7) is a level-shifter chip that converts between 1.8V and 3.3V levels. The TF card pins are connected to BANK501 of ZYNQ, whose IO voltage is 1.8V, while the IO voltage of the TF card is 3.3V; a level-shifter chip is therefore added here to convert the IO levels. The card-detect signal `SD_CD` connects to PS pin MIO9 in bank 500 at 3.3 V. It indicates whether a TF card is inserted.

As the experiment task shows, this experiment uses the FATFS library built into Xilinx Vitis to read and write the TF (SD) card, and the results of the operations are printed through the serial port. This experiment therefore needs only an SD card controller module and a UART module, and no other resources. When the program was made persistent in the "HelloWorld" experiment, the SD card controller port was already enabled so that the program could be demonstrated booting from the SD card. Therefore, when creating the Vivado project, simply import the TCL file saved in the "HelloWorld" experiment; the steps are not repeated here.

[]{#p191}

## 14.4 Creating the Vitis Project {#ch14-s4}

1.  After the Vitis project has been created, the FATFS library must be added. First open the board support package settings, as shown in the figure below:

    ![Figure 14-8 Opening the board support package settings](<RK_7020_Vitis.assets/p191_img1.png>){#fig-14-8 width=92%}

2.  In the dialog box that opens, configure the board support package. The detailed steps are shown in the figure below:

    ![Figure 14-9 Board support package settings](<RK_7020_Vitis.assets/p191_img2.png>){#fig-14-9 width=92%}

3.  After you click "xilffs", a dialog box opens. Configure it as shown in the figure below;

    []{#p192}

    ![Figure 14-10 Enabling use\_lfn](<RK_7020_Vitis.assets/p192_img1.png>){#fig-14-10 width=92%}

    In the dialog box you can see that the Default of use\_lfn is 0, that is, disabled. use\_lfn sets whether long file names and lower-case letters in file names are enabled. Here, set the Value of use\_lfn to 1 and click the "OK" button to complete the setting.

4.  When the setting is complete, an extra FATFS library folder appears under system\_wrapper → ps7\_cortexa9\_0 → standalone\_ps7\_cortexa9\_0 → bsp → ps7\_cortexa9\_0 → libsrc, as shown in the figure below:

    ![Figure 14-11 xilffs\_v5\_0 library functions](<RK_7020_Vitis.assets/p192_img2.png>){#fig-14-11 width=61%}

5.  Once the FATFS library has been added, operating the TF card becomes much simpler: we only need to call the FATFS library functions in the program.

    []{#p193}

    Next, create a new source file. Right-click the SD\_CARD\_RW/src directory, select New -\> File, enter the file name "main.c" in the dialog box that opens, and then click "Finish".

6.  As the experiment task shows, this experiment reads and writes the SD card. First the file system is initialized, then the SD card is mounted into the file system, then the official Xilinx library functions are called to write and read the SD card, and finally a C library function compares whether the data written to and read from the SD card are identical. The result of the comparison is printed over the UART.

    ```c
    #include "xparameters.h"
    #include "xil_printf.h"
    #include "ff.h"
    #include "xdevcfg.h"

    #define FILE_NAME " RIGUKE.txt"                //define the file name

    char src_str[30] = " RK-ZYNQ7020-F"; //define the text content
    static FATFS fatfs;                         //file system

    //initialize the file system
    int platform_init_fs()
    {
        FRESULT status;
        TCHAR *Path = "0:/";
        BYTE work[FF_MAX_SS];

        //register a work area (mount the partition file system)
        // Call f_mount for each volume before using other file functions.
        status = f_mount(&fatfs, Path, 1);  //mount the SD card
        if (status != FR_OK) {
            xil_printf("Volume is not FAT formated; formating FAT\r\n");
            //format the SD card
            status = f_mkfs(Path, 0, work, sizeof work);
            if (status != FR_OK) {
                xil_printf("Unable to format FATfs\r\n");
                return -1;
            }
            //after formatting, mount the SD card again
            status = f_mount(&fatfs, Path, 1);
            if (status != FR_OK) {
                xil_printf("Unable to mount FATfs\r\n");
                return -1;
            }
        }
    ```

    []{#p194}

    ```c
        return 0;
    }

    //mount the SD (TF) card
    int sd_mount()
    {
        FRESULT status;
        // Mount the SD card. Format it if mounting fails.
        status = platform_init_fs();
        if(status){
            xil_printf("ERROR: f_mount returned %d!\r\n",status);
            return XST_FAILURE;
        }
        return XST_SUCCESS;
    }

    //write data to the SD card
    int sd_write_data(char *file_name,u32 src_addr,u32 byte_len)
    {
        FIL fil;         //file object
        UINT bw;         //number of bytes written, returned by f_write

        //open a file; if it does not exist, create it
        f_open(&fil,file_name,FA_CREATE_ALWAYS | FA_WRITE);
        //move the read/write pointer of the open file object     0: start of file
        f_lseek(&fil, 0);
        //write data to the file
        f_write(&fil,(void*) src_addr,byte_len,&bw);
        //close the file
        f_close(&fil);
        return 0;
    }

    //read data from the SD card
    int sd_read_data(char *file_name,u32 src_addr,u32 byte_len)
    {
        FIL fil;         //file object
        UINT br;         //number of bytes read, returned by f_read

        //open a file read-only
        f_open(&fil,file_name,FA_READ);
        //move the read/write pointer of the open file object     0: start of file
    ```

    []{#p195}

    ```c
        f_lseek(&fil,0);
        //read data from the SD card
        f_read(&fil,(void*)src_addr,byte_len,&br);
        //close the file
        f_close(&fil);
        return 0;
    }

    //main function
    int main()
    {
        int status,len;
        char dest_str[30] = "";

        status = sd_mount();           //mount the SD card
        if(status != XST_SUCCESS){
            xil_printf("Failed to open SD card!\r\n");
            return 0;
        }
        else
            xil_printf("Success to open SD card!\r\n");

        len = strlen(src_str);         //compute the string length
        //write data to the SD card
        sd_write_data(FILE_NAME,(u32)src_str,len);
        //read data from the SD card
        sd_read_data(FILE_NAME,(u32)dest_str,len);

        //compare the written string with the string read back
        if (strcmp(src_str, dest_str) == 0)
            xil_printf("src_str is equal to dest_str,SD card test success!\r\n");
        else
            xil_printf("src_str is not equal to dest_str,SD card test failed!\r\n");
        return 0;
    }
    ```

    The main function writes a TXT text file to the TF card, reads it back and checks whether the data written and the data read are identical. The program first calls the sd\_mount() function to mount the TF card. Then, using the length of the string to be written, it writes the TXT file on the TF card with the sd\_write\_data() function and reads it back with the sd\_read\_data() function, compares the written and read values and prints the result of the comparison, as shown in lines 86 to 113 of the code.

    The sd\_mount() function mounts the TF card and returns the result of the mount. Inside sd\_mount(), the platform\_init\_fs() function is called to mount the TF card; if the mount fails, the TF card is formatted and mounted again.

    []{#p196}

    The TF card must be mounted before any other file system function is used. The sd\_mount() function is in lines 39 to 50 of the code, and the platform\_init\_fs() function in lines 12 to 37. Note that the mount function also checks the hardware: if no TF card is inserted, mounting the SD card fails.

    The sd\_write\_data() function opens a text file on the TF card and writes the character array "RK-ZYNQ7020-F" defined at the beginning of the program. Before writing, the f\_open function opens a file named "RIGUKE.txt"; if it does not exist, the file is created on the TF card. The f\_lseek function then moves the read/write pointer of the open file object; 0 means the start of the file. Next, the f\_write function writes the data to the open file, and after writing, the f\_close function closes the file. This is shown in lines 52 to 67 of the code.

    The sd\_read\_data() function reads the data from the TXT file on the TF card. The read operation is similar to the write operation; the function that reads data is f\_read, as shown in lines 69 to 84 of the code.

7.  Compile the code, insert the SD card into the development board and download the program to the ZYNQ. Open the serial terminal software; after the download is complete, the messages printed over the serial port can be seen, as shown in the figure below:

    ![Figure 14-12 Printed SD card read/write test result](<RK_7020_Vitis.assets/p196_img1.png>){#fig-14-12 width=88%}

    The figure above shows that the characters written and the characters read are identical, which means the TF card read/write test succeeded.

8.  Next, take the TF card out of the slot on the development board and insert it into a USB port of the computer through a card reader. The files on the TF card are now visible, as shown in the figure below:

    ![Figure 14-13 The created TXT file](<RK_7020_Vitis.assets/p196_img2.png>){#fig-14-13 width=92%}

9.  Open the "RIGUKE.txt" file to see its content, as shown in the figure below:

    ![Figure 14-14 Content of the TXT file](<RK_7020_Vitis.assets/p196_img3.png>){#fig-14-14 width=56%}

    []{#p197}

    The content of the TXT file is the string "RK-ZYNQ7020-F", identical to the string printed over the serial port, which shows that this experiment was downloaded and verified successfully on the ZYNQ development board.

## 14.5 Chapter Summary {#ch14-s5}

This chapter introduced SD cards and the FATFS file system. In this chapter we learned how to use the FATFS library built into Xilinx Vitis to write and read a TXT file on a TF card.

[]{#p198}

# Chapter 15. eMMC Read/Write Test Experiment {#ch15}

eMMC is an embedded multimedia storage card. It offers a large capacity, fast transfers and ease of use, and is mainly used in consumer electronics with high storage requirements, such as smartphones, tablets and car navigation systems. In this chapter we use the ZYNQ development board to learn how to read and write the eMMC.

## 15.1 Introduction {#ch15-s1}

eMMC stands for Embedded Multi Media Card (also called an embedded storage card). eMMC is an embedded memory standard defined by the MMC Association, aimed mainly at mobile phones and tablets; it is a non-volatile storage device.

eMMC uses the unified MMC standard interface and packages high-density non-volatile memory and a Flash controller in a single chip, which reduces the space it occupies on the PCB main board. The Flash controller manages the Flash. Compared with connecting NAND Flash directly to the Host side (the ZYNQ development board), eMMC hides the physical characteristics of the non-volatile memory, which reduces the complexity of the Host-side software: the Host can concentrate on the application without any special handling of the non-volatile memory. In addition, by using caches, memory arrays and similar techniques, eMMC also reads and writes much faster than bare non-volatile memory.

Because eMMC uses the unified MMC standard interface, we can operate eMMC in the same way as an SD card. The interfaces and transfer protocols of SD cards and eMMC are similar, except that an SD card is an external card that is easy to insert and remove, whereas eMMC is soldered directly onto the main board, so its connection is more reliable and its read/write speed is higher. eMMC is therefore much like an SD card soldered onto the main board; some users have even removed the eMMC from old mobile phones, wired it into a card-reader slot and used it as a TF card.

The eMMC chip on the ZYNQ core board is a KLM8G1GETF with a capacity of 8 GByte, which can be used to store user data. Its connection to the ZYNQ development board is shown in the figure below:

![Figure 15-1 Connection diagram of the ZYNQ chip and the eMMC](<RK_7020_Vitis.assets/p198_img1.png>){#fig-15-1 width=67%}

CLK: clock signal, used to synchronize commands and data.

CMD: bidirectional signal, used to initialize the device and transfer commands.

DAT0~3: bidirectional data signals.

Note that the KLM8G1GETF chip itself supports a data width of 8 bits, whereas the SDIO controller of the ZYNQ supports a data width of 4 bits, so the upper 4 data bits of the KLM8G1GETF are unused and only the lower 4 bits are connected to the ZYNQ PS pins.

[]{#p199}

As the eMMC protocol has gone through new versions, the eMMC bus has become faster and faster. To stay compatible with older eMMC Devices, all Devices first enter the Backward Compatible Mode after power-up or Reset. After the eMMC Devices have been initialized, the Host can switch a Device into a high-speed mode through a specific procedure. In the Backward Compatible Mode the eMMC clock frequency range is 0~26 MHz; in the high-speed mode the clock frequency can reach 200 MHz.

eMMC is a parallel data interface with half-duplex communication; to raise the transfer rate, the clock and data frequencies have to be raised. Because eMMC is a parallel interface, synchronizing a fast parallel interface becomes a bottleneck, and even when synchronization is solved, crosstalk between the signals cannot be avoided. Scenarios with higher bandwidth therefore generally use UFS (Universal Flash Storage). UFS flash is built on serial data transfer technology: although there are only two data channels between its internal storage units and the controller, its serial transfer makes the actual data rate far higher than that of eMMC flash, which is based on parallel technology. In addition, UFS flash supports full-duplex mode, in which all data channels can read and write at the same time, so its read/write response is also better than that of eMMC flash; its cost, however, is also higher.

## 15.2 Experiment Task {#ch15-s2}

The task of this chapter is to read and write the eMMC with the FATFS library built into Xilinx Vitis and to print the read/write test result over the serial port.

## 15.3 Hardware Design {#ch15-s3}

The ZYNQ development board carries an eMMC (U15). The schematic is shown in the figure below:

![Figure 15-2 eMMC schematic](<RK_7020_Vitis.assets/p199_img1.png>){#fig-15-2 width=100%}

[]{#p200}

[Figure 15-2](#fig-15-2) shows the KLM8G1GETF eMMC chip (U15). The eMMC has many pins, most of them unused (NC). The figure above shows that the eMMC has 8 data IOs in total; only the lower 4 IOs (DAT0~DAT3) are connected to the ZYNQ PS pins and the upper 4 (DAT4~7) are unused. The eMMC IOs use 1.8 V levels.

As the experiment task shows, this experiment reads and writes the eMMC with the FATFS library built into Xilinx Vitis; the DDR3 holds the data and the running program, and the results are printed over the serial port. The experiment therefore needs only an SD controller to drive the eMMC card and a UART module, and no other resources.

Compared with the "SD Card TXT File Read/Write Experiment", this experiment only replaces the TF card with the eMMC. Because the driving timing of the eMMC's MMC interface is very similar to that of an SD card, the eMMC can be driven exactly like an SD card, and the eMMC also supports the FATFS file system. The design above therefore adds an SD controller to the ZYNQ embedded minimum system to drive the eMMC. Note that the eMMC is connected to the MIO ports of the PS, so this experiment uses no PL resources.

When the program was made persistent in the "HelloWorld" experiment, the SD card controller port was already enabled to demonstrate booting from the SD card. So when creating the Vivado project you can simply import the TCL file saved in the "HelloWorld" experiment. However, the SD card controller used by the eMMC is not SD0 but the SD1 controller, so the SD1 controller must be enabled in the Vivado project: after restoring the Vivado project from the TCL file of the "HelloWorld" experiment, make the changes shown in the figure below:

![Figure 15-3 Enabling the eMMC controller](<RK_7020_Vitis.assets/p200_img1.png>){#fig-15-3 width=92%}

After the SD1 controller has been enabled, save the project and export it to Vitis. This step has been done many times already, so it is not repeated here.

## 15.4 Creating the Vitis Project {#ch15-s4}

After the Vitis project has been created, right-click eMMC\_RW/src \> New \> File, enter the file name "main.c" in the dialog box that opens, and then enter the code in the code editor.

The following steps are the same as in the "SD Card TXT File Read/Write Experiment"; even the software code can be copied over directly, and only part of the source code has to be changed. The changes are shown in the figure below:

[]{#p201}

![Figure 15-4 Code changes](<RK_7020_Vitis.assets/p201_img1.png>){#fig-15-4 width=92%}

Because SD 0 and SD 1 are both enabled, a file path must state whether it is on SD 0 or SD 1. The eMMC path is on SD 1, so the SD 0 path in the source code only has to be changed to SD 1.

## 15.5 Download and Verification {#ch15-s5}

Compile the code and download the program to the ZYNQ. The eMMC is on the development board, so nothing else needs to be done. Then open the serial terminal software; after the download is complete, the messages printed over the serial port can be seen, as shown in the figure below:

![Figure 15-5 Printed eMMC read/write test result](<RK_7020_Vitis.assets/p201_img2.png>){#fig-15-5 width=88%}

[]{#p202}

The figure above shows that the characters written and the characters read are identical, which means the eMMC read/write test succeeded.

Because the eMMC is soldered onto the development board, we cannot check on a computer, as with the TF card, whether the "RIGUKE.txt" file was created; only the messages printed over the serial port show that the eMMC read/write test succeeded.

## 15.6 Chapter Summary {#ch15-s6}

This chapter focused on eMMC storage cards. In this chapter we learned how to use the FATFS library built into Xilinx Vitis to write and read a TXT file on the eMMC card.

[]{#p203}

# Chapter 16. Dual-Core AMP Experiment {#ch16}

The examples so far were all single-core CPU experiments; in many applications a single CPU is enough to implement the required function. For complex designs, however, such as multitasking or parallel control, a single CPU will struggle. The ZYNQ 7000 SoC integrates two independent Cortex-A9 processor cores, that is, two CPUs, which handle all kinds of complex designs well. This chapter implements a basic experiment based on dual-core AMP.

## 16.1 Introduction {#ch16-s1}

Depending on whether the cores have the same structure, multi-core processors fall into two basic architectures: homogeneous multi-core and heterogeneous multi-core. In a homogeneous multi-core processor the processors in the system have the same structure; in a heterogeneous one they differ: they can be general-purpose processors or dedicated hard cores for specific applications. Compared with the heterogeneous architecture, the homogeneous architecture is simpler in hardware and software design and more general. In some specific applications, however, for example with the dedicated hardware-acceleration cores of a heterogeneous architecture, the heterogeneous multi-core architecture performs better.

The Xilinx ZYNQ SoC combines both architectures: the ZYNQ SoC chip contains two independent Cortex-A9 processors with the same structure, and it also contains programmable logic (PL), which makes the whole ZYNQ system a heterogeneous multi-core system that is both general and high-performance.

From the software point of view, a multi-core processor can run in three modes: AMP (asymmetric multiprocessing), SMP (symmetric multiprocessing) and BMP (bound multiprocessing).

In AMP mode the cores run different tasks relatively independently; the cores are isolated from each other and can run different operating systems (OS) or bare-metal applications.

In SMP mode several processors run one operating system, which manages all cores equally, as in a PC.

BMP mode is similar to SMP, but the developer can specify that a task runs only on a given core. In general, SMP offers a unified OS platform for higher-level applications: when developers build applications on top of the OS, they do not have to consider resource sharing and inter-process communication between the two cores. On the other hand, SMP has a performance overhead, which can strongly affect applications with strict real-time requirements. The multi-core processor of a PC, for example, usually runs in SMP mode: it implements complex functions but has no strict real-time requirements.

AMP mode has almost no overhead, and when bare-metal applications run there is none at all, which makes it well suited to applications with strict real-time requirements; it does, however, need carefully tailored software to share processor resources and to communicate between the processors. Power control and protection equipment, for example, usually needs complex communication with a human-machine interface together with highly real-time computation, and generally uses AMP mode: one processor runs the Linux operating system and the other runs a bare-metal application, which covers both the complex functions and the real-time behaviour that power system control equipment requires.

The block diagrams of the AMP and SMP modes are shown in [Figure 16-1](#fig-16-1).

[]{#p204}

![Figure 16-1 Block diagrams of the AMP and SMP modes](<RK_7020_Vitis.assets/p204_img1.png>){#fig-16-1 width=92%}

AMP mode gives developers an environment similar to a traditional single-core CPU system, so they can keep using their existing experience and knowledge; it also makes porting programs much easier.

The ZYNQ-7000 SoC provides two Cortex-A9 processors which, under the AMP scheme, can run their own independent operating systems or bare-metal applications. This experiment uses dual-core AMP mode, with the two CPUs running different bare-metal applications.

Each of the two Cortex-A9 processors of the ZYNQ SoC has its own private resources, and there are also some shared resources. The private resources include the L1 instruction cache, the L1 data cache and the private timers. The shared resources include the L2 Cache, the DDR memory, the OCM (On Chip Memory) and other shared peripherals. In AMP mode the two processors are isolated from each other and run separately. When they access shared resources or peripherals, however, simultaneous access must be avoided; otherwise conflicts occur and the programs misbehave at run time.

Much like a mutex, the ZYNQ system can use software generated interrupts (SGI, Software Generated Interrupts) to avoid access conflicts. Each CPU in the ZYNQ system can use an SGI to interrupt itself, the other CPU or both CPUs at once. Writing an interrupt number and the target CPU to the software generated interrupt register (ICDSGIR) generates an SGI. Each CPU has its own set of SGI registers and can generate one or more of the 16 software generated interrupts. Figure 16-2 lists the SGI interrupt IDs, which range from 0 to 15.

![Figure 16-2 Software interrupts](<RK_7020_Vitis.assets/p204_img2.png>){#fig-16-2 width=92%}

An SGI can trigger an interrupt on a CPU, but to pass data, the data exchange must go through shared memory. Shared memory means that CPU0 and CPU1 agree on a memory region with a known address and length; the two CPUs communicate by reading and writing data in this shared memory, and the software interrupts generated by the CPUs prevent simultaneous access to the shared memory.

The OCM in the ZYNQ consists of 256 KB of RAM and 128 KB of ROM (BootRom); the part that both CPUs can modify is the 256 KB of RAM. The OCM is divided into four 64 KB RAM blocks and has little capacity, whereas the external DDR3 memory is generally much larger. When the two CPUs need to exchange large amounts of data, the DDR3 memory can be used as shared memory; when little data is exchanged, either the OCM or the DDR3 memory can be used. It is worth noting that for small amounts of data the OCM has particular advantages as shared memory: compared with DDR memory, the OCM offers very high performance and low-latency access from both processors.

[]{#p205}

Note that both CPUs still run in the DDR3 memory; only the shared memory for communication between the two CPUs is the OCM rather than the DDR3 memory.

It is also worth noting that whether the OCM or the DDR3 memory is the shared memory, the Cache function of that memory region must be disabled before it is accessed. Then a CPU reads changed data at that address immediately, which avoids coherency problems when the two CPUs access the shared memory. The Cache attribute is disabled with the function Xil\_SetTlbAttributes(INTPTR Addr, u32 attrib): the first parameter is the base address of the shared memory, the second sets the memory attributes, including whether the Cache is disabled.

Xilinx provides two application notes on dual-core AMP: "XAPP1078" covers one core running the Linux operating system and the other running a bare-metal program, and "XAPP1079" covers both cores running bare-metal applications in their own independent environments. The experiment in this chapter has both cores run independent bare-metal applications, so the XAPP1079 document is well worth reading: it describes in detail the boot order and method of the two CPUs in the ZYNQ chip, the configuration in the bare-metal Vitis environment, and so on.

## 16.2 Experiment Task {#ch16-s2}

The task of this chapter is to run a bare-metal dual-core AMP experiment on the ZYNQ development board. CPU0 receives data from the serial port, writes it into the OCM and then triggers CPU1 with a software generated interrupt; after receiving the interrupt, CPU1 controls the frequency of the breathing light according to the data read from the OCM and, when done, triggers an interrupt on CPU0. This implements communication between the two CPU cores.

## 16.3 Creating the Vivado Project {#ch16-s3}

As the experiment task shows, this experiment uses software generated interrupts to control how the two CPUs access the shared memory. First a processor has to write a value into the shared memory; in this experiment we let CPU 0 write to the shared memory (you could also let CPU 1 do it). When CPU 0 has written the value, it sends a software interrupt that triggers CPU 1 to read the data in the shared memory. After CPU 1 has read the data, it sends it over the AXI4-Lite bus of the M\_AXI\_GP0 interface to the breathing light IP core in the PL, which configures the breathing frequency according to the data from the PS. CPU 1 then sends a software interrupt that triggers CPU 0 to continue writing data to the shared memory. This implements data exchange between the two CPUs through shared memory. To make the data flow easy to follow, we print some messages over the UART. This gives the following system block diagram:

![Figure 16-3 System block diagram](<RK_7020_Vitis.assets/p205_img1.png>){#fig-16-3 width=92%}

In this experiment both CPUs use the serial port, CPU0 writes to the OCM and CPU1 reads from the OCM, so the shared peripheral and memory must not be accessed simultaneously, to avoid conflicts.

[]{#p206}

We can use software generated interrupts (SGI) to avoid the conflicts. In the initial state CPU0 uses the serial port first; after receiving user data, it writes the data into the OCM and generates an interrupt that triggers an interrupt on CPU1, after which CPU0 no longer accesses the serial port and the OCM. When CPU1 is interrupted, it starts accessing the serial port and the OCM: it first reads the data from the OCM, outputs messages over the serial port, generates an interrupt that triggers an interrupt on CPU0 and then no longer accesses the serial port and the OCM. When CPU0 receives the interrupt from CPU1, it can again receive user input over the serial port. This avoids simultaneous access to the shared peripheral and memory.

First create a Vivado project named "DUAL\_CORE\_AWP". The hardware setup of this experiment is basically the same as in the "Breathing Light with Custom IP" experiment; here the SD card controller and the Quad SPI Flash controller are added to the ZYNQ processing system so that the program can boot from SD or Quad SPI flash. Set the bank 1 I/O standard to LVCMOS 1.8 V. The block diagram of the final ZYNQ system hardware is shown in the figure below:

![Figure 16-4 ZYNQ system hardware block diagram](<RK_7020_Vitis.assets/p206_img1.png>){#fig-16-4 width=92%}

The hardware setup of the dual-core AMP experiment is the same as for a single-core CPU; only the software design differs.

## 16.4 Creating the Vitis Project {#ch16-s4}

1.  First create the application project of CPU 0: in the menu bar select File-\>New-\>Application Project, set the application project name to cpu0\_uart and the system project name to dual\_core\_amp\_system, and select ps7\_cortexa9\_0 as the processor, as shown in the figure below:

    []{#p207}

    ![Figure 16-5 Creating the CPU0 application project](<RK_7020_Vitis.assets/p207_img1.png>){#fig-16-5 width=92%}

    Click "Next", then select "Empty Application" and click the "Finish" button to finish creating the Vitis application project. Because CPU0 and CPU1 share the DDR3 memory space, DDR3 memory must be allocated to CPU 0 and CPU 1 separately. There are no special requirements for the allocation; simply give one part to CPU 0 and the rest to CPU 1, for example the first half of the memory to CPU 0 and the second half to CPU 1, or the first 1/4 to CPU 0 and the remaining 3/4 to CPU 1. In this experiment CPU0 gets 255 MByte and the remaining memory goes to CPU 1.

2.  Double-click lscript.ld (under cpu0\_uart→src) to set the memory space of CPU0, as shown in the figure below:

    ![Figure 16-6 Setting the DDR3 memory space of CPU 0](<RK_7020_Vitis.assets/p207_img2.png>){#fig-16-6 width=92%}

    In the red boxes in the figure above, the left value is the base address and the right value the size of the memory space in bytes. The size is set to 0x0FF00000 (decimal 267386880), that is, 255 MByte (267386880/1024/1024). When the change is done, press "Ctrl"+"S" to save. ps7\_ram\_0 and ps\_ram\_1 (sic: Figure 16-6 shows ps7\_ram\_1) in the figure above are the base addresses and sizes of the OCM shared memory.

3.  Before the CPU 1 application project is created, a new board support package (BSP) for CPU 1 is needed. Double-click platform.spr to open the system\_wrapper settings page, as shown in the figure below:

    []{#p208}

    ![Figure 16-7 Adding the CPU1 board support package](<RK_7020_Vitis.assets/p208_img1.png>){#fig-16-7 width=92%}

    On the page that opens, enter the name of the new CPU1 board support package, "standalone\_ps7\_cortexa9\_1", in the Name field, select psu\_cortexa9\_1 (sic: the dialog in Figure 16-8 shows ps7\_cortexa9\_1) as the processor (Processor), keep the other options at their defaults and click "OK", as shown in the figure below:

    ![Figure 16-8 Setting the CPU 1 board support package](<RK_7020_Vitis.assets/p208_img2.png>){#fig-16-8 width=92%}

    Then right-click the hardware platform project (system\_wrapper) and select Clean Project and then Build Project.

4.  Next create the CPU1 application project: right-click the system project dual\_core\_amp\_system and select "Add Application Project…" to add a new application project under the system project. Name it cpu1\_led and select ps7\_cortexa9\_1 as the processor, as shown in the figure below:

    ![Figure 16-9 Creating a new application project](<RK_7020_Vitis.assets/p208_img3.png>){#fig-16-9 width=85%}

    []{#p209}

    ![Figure 16-10 Selecting the processor of the new application project and changing the application name](<RK_7020_Vitis.assets/p209_img1.png>){#fig-16-10 width=92%}

5.  Click "Next", then select "Empty Application" and click the "Finish" button to finish creating the Vitis application project. Next, double-click lscript.ld (under cpu1\_led → src) to set the memory space of CPU1: set the base address to 0x10000000 and the size to 0x30000000 (0x10000000-0x40000000, that is, the DDR size minus the base address set), as shown in the figure below:

    ![Figure 16-11 Setting the DDR 3 memory space of CPU 1](<RK_7020_Vitis.assets/p209_img2.png>){#fig-16-11 width=92%}

    When the change is done, press "Ctrl"+"S" to save. Note that the DDR3 address ranges set for the two CPUs must not overlap; otherwise the programs will misbehave at run time.

6.  Next, write the user code of CPU 0. Right-click the cpu0\_uart/src directory, select New-\>File, enter the file name "cpu0\_uart.c" in the Filename field of the dialog box that opens, and then click "Finish".

    **Program design:** As the experiment task shows, this experiment uses software interrupts to control how the two CPUs in the ZYNQ chip exchange data through shared memory. Before data is exchanged through the shared memory, the cache function of that memory region has to be disabled, so that a CPU reads changed data at that address immediately, which avoids coherency problems when the two CPUs access the shared memory. Next, so that the program can be made persistent in external memory, cpu0 also needs code that starts cpu1. Then, after cpu1 has read the data in the shared memory, it triggers an interrupt on cpu0 through XScuGic\_SoftwareIntr, so the interrupt of cpu0 must be initialized.

    []{#p210}

    This completes the preparation of the program. In the while loop we only need to check the breathing light frequency flag rec\_freq\_flag (initial value 0) to run the corresponding code. When rec\_freq\_flag is 0, cpu0 has not yet received breathing light frequency level data, so the scanf function reads a breathing light frequency level, and the library function Xil\_Out8 then writes this frequency level data into the shared memory. Finally the XScuGic\_SoftwareIntr function triggers an interrupt on cpu1, so that cpu1 reads the data written to the shared memory and sets the breathing light frequency accordingly; rec\_freq\_flag is set to 1, and cpu0 waits for the trigger from cpu1. When cpu1 triggers the interrupt of cpu0, the interrupt handler of cpu0 sets rec\_freq\_flag to 0, and a new breathing light frequency level is read. This gives the following code:

    ```c
    #include "xparameters.h"
    #include "xscugic.h"
    #include "xil_printf.h"
    #include "xil_exception.h"
    #include "xil_mmu.h"
    #include "stdio.h"

    //macro definitions
    #define INTC_DEVICE_ID       XPAR_SCUGIC_SINGLE_DEVICE_ID //interrupt ID
    #define SHARE_BASE           0xffff0000                   //shared OCM base address
    #define CPU1_COPY_ADDR       0xfffffff0   // Location storing the CPU1 entry address
    #define CPU1_START_ADDR      0x10000000   //CPU1 application start address

    #define CPU1_ID              XSCUGIC_SPI_CPU1_MASK        //CPU1 ID
    #define SOFT_INTR_ID_TO_CPU0 0   //software interrupt number 0, range: 0~15
    #define SOFT_INTR_ID_TO_CPU1 1   //software interrupt number 1, range: 0~15

    //the "SEV" instruction wakes CPU1 and jumps to its program
    #define sev()                __asm__("sev")   // Send event via inline assembly

    //function declarations
    void start_cpu1();
    void cpu0_intr_init(XScuGic *intc_ptr);
    void soft_intr_handler(void *CallbackRef);

    //global variables
    XScuGic Intc;                    //interrupt controller driver instance
    int rec_freq_flag = 0;           //flag: breathing light frequency setting received
    ```

    []{#p211}

    ```c
    int freq_gear;                   //frequency level

    //CPU0 main function
    int main()
    {
        //S=b1 TEX=b100 AP=b11, Domain=b1111, C=b0, B=b0
        Xil_SetTlbAttributes(SHARE_BASE,0x14de2);    // Disable OCM caching

        //S=b1 TEX=b100 AP=b11, Domain=b1111, C=b0, B=b0
        Xil_SetTlbAttributes(CPU1_COPY_ADDR,0x14de2);// Disable caching at 0xfffffff0

        //start CPU1
        start_cpu1();
        //CPU0 interrupt initialization
        cpu0_intr_init(&Intc);
        while(1){
            if(rec_freq_flag == 0){
                xil_printf("This is CPU0,Please input the numbers 1~5 to change "
                        "breath led frequency\r\n");
                scanf("%d",&freq_gear);
                if(freq_gear >= 1 && freq_gear <=5){
                    xil_printf("You input number is %d\r\n",freq_gear);
                    //write the input data to the shared address
                    Xil_Out8(SHARE_BASE,freq_gear);
                    //trigger an interrupt to CPU1
                    XScuGic_SoftwareIntr(&Intc,SOFT_INTR_ID_TO_CPU1,CPU1_ID);
                    rec_freq_flag = 1;
                }
                else{
                    xil_printf("Error,The number range is 1~5\r\n");
                    xil_printf("\r\n");
                }
            }
        }
        return 0 ;
    }
    ```

    Line 10 of the program defines the parameter SHARE\_BASE, the start address (base address) of the OCM shared memory. This base address can be found in lscript.ld: it is the base address of ps7\_ram0 or of ps\_ram\_1 (sic: the linker script in Figure 16-6 lists ps7\_ram\_0 and ps7\_ram\_1); this experiment uses ps7\_ram\_1 as the shared memory for communication between the two CPUs. Line 11 defines the parameter CPU1\_COPY\_ADDR, the address that holds the start address of the CPU1 application; this address is fixed at 0xfffffff0 and is explained in detail later, where CPU0 starting CPU1 is described.

    Line 12 defines the parameter CPU1\_START\_ADDR, the start address of the CPU1 application.

    []{#p212}

    In the main function, the Xil\_SetTlbAttributes() function first disables the Cache for SHARE\_BASE and CPU1\_COPY\_ADDR, to keep the OCM accesses of the two CPUs coherent.

    Then the start\_cpu1() function starts CPU1. Note that if the program is only downloaded in JTAG mode, this start function can be omitted; it only matters when the program is made persistent.

    Next, the cpu0\_intr\_init() function initializes the interrupt of CPU0 so that it responds to interrupts from CPU1.

    Finally there is an infinite while(1) loop. It first checks whether rec\_freq\_flag (the flag for a received breathing light frequency setting) is 0. If it is, a message is printed that prompts the user to enter a value in the range 1~5; the larger the value, the faster the breathing light breathes. When the user has entered a valid value, the value is printed and written into the OCM memory with the Xil\_Out8() function. Then the XScuGic\_SoftwareIntr() function triggers an interrupt on CPU1. Its second parameter is the software interrupt number, and the third is the ID of the CPU1 to be interrupted. XSCUGIC\_SPI\_CPU0\_MASK is the interrupt ID of CPU0 and XSCUGIC\_SPI\_CPU1\_MASK that of CPU1; these parameters are defined in xscugic\_hw.h.

    After the interrupt on CPU1 has been triggered, rec\_freq\_flag (the flag for a received breathing light frequency setting) is set to 1, and the while loop stops accepting user input.

    If the value entered by the user is not a number from 1 to 5, an error is returned and the user enters a number again.

7.  Besides the main() function, the program contains three more functions: start\_cpu1(), cpu0\_intr\_init() and soft\_intr\_handler(). The code is as follows:

    ```c
    //start CPU1 (needed when the program is flashed)
    void start_cpu1()
    {
        //write the CPU1 memory base address to the CPU1_COPY_ADDR (0Xffffffff0) address
        Xil_Out32(CPU1_COPY_ADDR, CPU1_START_ADDR);
        dmb();  //wait until the memory write completes (sync)
        sev();  //wake CPU1 with the "SEV" instruction and jump to its program
    }
    ```

8.  Next, the program calls the start\_cpu1() function to start CPU1; the function that starts CPU1 is in lines 66 to 73 of the code. Note that if the program is only downloaded in JTAG mode, this start function can be omitted; it only matters when the program is made persistent. The method of starting CPU1 is described in detail in both the UG585 document and the XAPP1079 application note: CPU0 uses the Xil\_Out32() function to write the start address of the CPU1 application to 0Xffffffff0 (sic: CPU1\_COPY\_ADDR is 0xfffffff0 in the code), waits until the memory write has completed, and then uses the "SEV" instruction to wake CPU1, which jumps to its program. The UG585 document describes this in the Boot and Configuration chapter (section Starting Code on CPU 1) as shown in the figure below:

    []{#p213}

    ![Figure 16-12 How CPU0 starts CPU1](<RK_7020_Vitis.assets/p213_img1.png>){#fig-16-12 width=92%}

9.  The code of the CPU0 interrupt initialization and interrupt handler is as follows:

    ```c
    //CPU0 interrupt initialization
    void cpu0_intr_init(XScuGic *intc_ptr)
    {
        //initialize the interrupt controller
        XScuGic_Config *intc_cfg_ptr;
        intc_cfg_ptr = XScuGic_LookupConfig(INTC_DEVICE_ID);
        XScuGic_CfgInitialize(intc_ptr, intc_cfg_ptr,
                intc_cfg_ptr->CpuBaseAddress);
        //set up and enable interrupt exception handling
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XScuGic_InterruptHandler, intc_ptr);
        Xil_ExceptionEnable();

        XScuGic_Connect(intc_ptr, SOFT_INTR_ID_TO_CPU0,
              (Xil_ExceptionHandler)soft_intr_handler, (void *)intc_ptr);

        XScuGic_Enable(intc_ptr, SOFT_INTR_ID_TO_CPU0); //CPU0 software interrupt
    }

    //software interrupt function
    void soft_intr_handler(void *CallbackRef)
    {
        xil_printf("This is CPU0,Soft Interrupt from CPU1\r\n");
        xil_printf("\r\n");
        rec_freq_flag = 0;
    }
    ```

    []{#p214}

    The cpu0\_intr\_init() function initializes the interrupt of CPU0. The program sets the interrupt function to soft\_intr\_handler(); the software interrupt number ranges from 0 to 15 and is set to 0 here.

    The soft\_intr\_handler() function is the software interrupt function through which CPU1 interrupts CPU0. When CPU0 enters the interrupt, it prints a message and sets rec\_freq\_flag to 0 so that a new breathing light frequency can be entered by the user. This completes the CPU0 application.

    If the Makefile in the IP files of the breathing light IP added to the Block Design of the Vivado hardware setup has not been modified, compiling the program now reports the error "fatal error: xparameters.h: No such file or directory". This is a software bug. Refer to the solution given for the self-built PWM IP core; it is not repeated here.

10. Next, write the user code of cpu1. Right-click the cpu1\_led/src directory, select New-\> File, enter the file name "cpu1\_led.c" in the Filename field of the dialog box that opens, and then click "Finish".

    **Program design:** After cpu0 triggers the interrupt of cpu1 with the XScuGic\_SoftwareIntr function, cpu1 first responds to the interrupt triggered by cpu0: its interrupt handler sets the software interrupt flag to 1. Once the software interrupt flag is 1, cpu1 reads the data in the shared memory with the Xil\_In8 function; this is the breathing light frequency level that cpu0 wrote into the shared memory. The breathing light frequency is then set according to this frequency level: here we call the BREATH\_LED\_IP\_mWriteReg function to set the breathing light to the frequency that corresponds to the received level. Finally the XScuGic\_SoftwareIntr function triggers an interrupt on cpu0 so that cpu0 continues writing data to the shared memory, and the software interrupt flag of cpu1 is set to 0 to wait for the next interrupt. This gives the following code:

    ```c
    #include "xparameters.h"
    #include "xscugic.h"
    #include "xil_printf.h"
    #include "xil_exception.h"
    #include "xil_mmu.h"
    #include "stdio.h"
    #include "breath_led_ip.h"

    //macro definitions
    #define INTC_DEVICE_ID       XPAR_SCUGIC_SINGLE_DEVICE_ID //interrupt ID
    #define SHARE_BASE           0xffff0000                   //shared OCM base address

    #define CPU0_ID              XSCUGIC_SPI_CPU0_MASK        //CPU0 ID
    #define SOFT_INTR_ID_TO_CPU0 0   //software interrupt number 0, range: 0~15
    #define SOFT_INTR_ID_TO_CPU1 1   //software interrupt number 1, range: 0~15

    #define  LED_IP_BASEADDR     XPAR_BREATH_LED_IP_0_S0_AXI_BASEADDR //LED IP base address
    #define  LED_IP_REG0         BREATH_LED_IP_S0_AXI_SLV_REG0_OFFSET // LED register 0
    #define  LED_IP_REG1         BREATH_LED_IP_S0_AXI_SLV_REG1_OFFSET // LED register 1
    ```

    []{#p215}

    ```c
    //function declarations
    void cpu1_intr_init(XScuGic *intc_ptr);
    void soft_intr_handler(void *CallbackRef);

    //global variables
    XScuGic Intc;               //interrupt controller driver instance
    int soft_intr_flag = 0;     //software interrupt flag
    int freq_gear;              //frequency level

    //CPU1 main function
    int main()
    {
        int freq_step = 0;
        //S=b1 TEX=b100 AP=b11, Domain=b1111, C=b0, B=b0
        Xil_SetTlbAttributes(SHARE_BASE,0x14de2);    // Disable OCM caching

        //CPU1 interrupt initialization
        cpu1_intr_init(&Intc);
        //turn on the breathing light
        BREATH_LED_IP_mWriteReg(LED_IP_BASEADDR, LED_IP_REG0, 1);//1
        while(1){
            if(soft_intr_flag){
                freq_gear = Xil_In8(SHARE_BASE);     //read data from the shared OCM
                xil_printf("CUP1 Received data is %d\r\n",freq_gear) ;
                switch(freq_gear){
                    case 1 : freq_step = 1;break;
                    case 2 : freq_step = 3;break;
                    case 3 : freq_step = 5;break;
                    case 4 : freq_step = 7;break;
                    case 5 : freq_step = 9;break;
                    default : freq_step = 1;break;
                }
                //set the breathing light frequency; MSB = 1 makes the setting valid
                BREATH_LED_IP_mWriteReg(LED_IP_BASEADDR,LED_IP_REG1,(0x80000000|freq_step));
                //trigger an interrupt to CPU0
                XScuGic_SoftwareIntr(&Intc,SOFT_INTR_ID_TO_CPU0,CPU0_ID);
                soft_intr_flag = 0;
            }
        }
        return 0 ;
    }
    ```

    []{#p216}

    In the main function, the Xil\_SetTlbAttributes() function again first disables the Cache, to keep the OCM accesses of the two CPUs coherent. Then the cpu1\_intr\_init() function initializes the interrupt of CPU1. After the interrupt initialization, the LED\_IP\_mWriteReg() function (sic: the code calls BREATH\_LED\_IP\_mWriteReg()) turns on the breathing light; at this point the breathing light fades at its default frequency.

    Then, again, an infinite while(1) loop controls the breathing light frequency according to the value read from the OCM. When the software interrupt from CPU0 has been received (soft\_intr\_flag is 1), the data is read from the OCM with the Xil\_In8() function, and according to the value read, the LED\_IP\_mWriteReg() function sets the output frequency of the breathing light. The breathing light frequency has 5 levels in total: the larger the value entered by the user, the larger the frequency step of the breathing light and the higher its breathing frequency.

    Finally the XScuGic\_SoftwareIntr() function triggers an interrupt on CPU0, and soft\_intr\_flag (the software interrupt flag) is set to 0.

11. Besides the main() function, the program contains two more functions: cpu1\_intr\_init() and soft\_intr\_handler(). The code is as follows:

    ```c
    //CPU1 interrupt initialization
    void cpu1_intr_init(XScuGic *intc_ptr)
    {
        //initialize the interrupt controller
        XScuGic_Config *intc_cfg_ptr;
        intc_cfg_ptr = XScuGic_LookupConfig(INTC_DEVICE_ID);
        XScuGic_CfgInitialize(intc_ptr, intc_cfg_ptr,
                intc_cfg_ptr->CpuBaseAddress);
        //set up and enable interrupt exception handling
        Xil_ExceptionRegisterHandler(XIL_EXCEPTION_ID_INT,
                (Xil_ExceptionHandler)XScuGic_InterruptHandler, intc_ptr);
        Xil_ExceptionEnable();

        XScuGic_Connect(intc_ptr, SOFT_INTR_ID_TO_CPU1,
              (Xil_ExceptionHandler)soft_intr_handler, (void *)intc_ptr);

        XScuGic_Enable(intc_ptr, SOFT_INTR_ID_TO_CPU1); //CPU1 software interrupt
    }

    //software interrupt function
    void soft_intr_handler(void *CallbackRef)
    {
        xil_printf("This is CUP1,Soft Interrupt from CPU0\r\n") ;
        soft_intr_flag = 1;
    }
    ```

    The cpu1\_intr\_init() function initializes the interrupt of CPU1. The program sets the interrupt function to soft\_intr\_handler(); the software interrupt number ranges from 0 to 15 and is set to 1 here.

    The soft\_intr\_handler() function is the software interrupt function through which CPU0 interrupts CPU1. When CPU1 enters the interrupt, it prints a message and sets soft\_intr\_flag to 1, so that the breathing light frequency is set in the main() function.

This completes the application. Right-click the application project and select "Build Project" to compile it.

[]{#p217}

## 16.5 Download and Verification {#ch16-s5}

1.  In the Vitis menu bar click Window \> Show View\> Terminal, click "Terminal" and then click the "Open" button to open the serial port and configure its parameters.

    Right-click the application cpu0\_uart (or cpu1\_led), select Run As→Run Configurations, and in the window that opens double-click Single Application Debug to configure the download options.

    On the Target Setup tab select "Reset entire system"; "Program FPGA" is then selected automatically as well, as shown in the figure below:

    ![Figure 16-13 "Target Setup" settings](<RK_7020_Vitis.assets/p217_img1.png>){#fig-16-13 width=92%}

2.  Switch to the "Application" tab and also select "ps\_cortexa9\_1" (sic: the selected row in Figure 16-14 is ps7\_cortexa9\_1), as shown in the figure below:

    ![Figure 16-14 "Application" settings](<RK_7020_Vitis.assets/p217_img2.png>){#fig-16-14 width=92%}

3.  Once you have configured the settings, click "Debug" to run the application. LED 1 on the PL side of the development board gradually brightens and dims in a repeating cycle. At the same time, the Vitis Terminal window displays the characters that CPU1 prints. Enter "5" in the Vitis Terminal window to change the rate of this breathing effect, as shown below.

    []{#p218}

    ![Figure 16-15 Experiment results in the Vitis Terminal window](<RK_7020_Vitis.assets/p218_img1.png>){#fig-16-15 width=92%}

    Watch the LED on the ZYNQ development board as you enter the value. The LED should pulse faster, confirming that the dual-core AMP experiment works on the ZYNQ FPGA development board.

## 16.6 Chapter Summary {#ch16-s6}

This chapter explored dual-core AMP in detail and showed how to run different applications on CPU 0 and CPU 1 of the ZYNQ device. In this example, both CPUs run bare-metal applications. You can also run an application under an operating system on one CPU and a bare-metal application on the other. In either case, the two CPUs exchange data through shared memory in the same way.

[]{#p219}

# Chapter 17. FreeRTOS Hello World Experiment {#ch17}

All the previous experiments used bare-metal applications. In this chapter, you will learn the basics of developing applications for a real-time operating system by running a simple "Hello World" example.

## 17.1 Introduction {#ch17-s1}

### 17.1.1 What Is FreeRTOS? {#ch17-s1-1}

In FreeRTOS, "Free" means free of charge and RTOS stands for Real-Time Operating System. The term RTOS refers to a whole class of operating systems, including μC/OS, FreeRTOS, RTX and RT-Thread.

An operating system can make several tasks appear to run simultaneously. This is called multitasking. In practice, each processor core can execute only one task at a time. The operating system's task scheduler decides which task to run at any given moment. It switches between tasks so quickly that they appear to run at the same time.

Some operating systems, such as Unix, can give each task an equal share of CPU time. When one task's time slice ends, the next task takes its turn. In FreeRTOS, you assign a priority to each task. The scheduler uses these priorities to decide which task to run next.

FreeRTOS is small enough to run on microcontrollers with limited resources and can also run on other types of processors. In terms of file count alone, FreeRTOS is much smaller than μC/OS-II or μC/OS-III.

Real-time operating systems are increasingly common in embedded applications. An embedded RTOS helps developers use CPU resources more efficiently, simplify application design, shorten development time and meet system timing and reliability requirements.

FreeRTOS is a lightweight real-time operating system kernel. It provides task management, time management, semaphores, message queues, memory management, logging, software timers and co-routines. These features meet most of the needs of small systems.

An RTOS consumes system resources, especially RAM. Only a few real-time operating systems, including μC/OS-II, embOS, Salvo and FreeRTOS, can run on microcontrollers with very little RAM. Compared with commercial operating systems such as μC/OS-II and embOS, FreeRTOS is completely free of charge. Its source code is open, its features are configurable and its scheduling policies are flexible. You can easily port it to a wide range of microcontrollers.

### 17.1.2 Features of FreeRTOS {#ch17-s1-2}

FreeRTOS is a small, configurable RTOS with the following features.

-   The FreeRTOS kernel supports preemptive scheduling, cooperative scheduling and time slicing.

-   Tickless mode reduces power consumption.

-   When creating system components such as tasks, message queues, semaphores and software timers, you can allocate RAM either statically or dynamically.

-   []{#p220}FreeRTOS has been ported to chips based on more than 30 processor architectures.

-   FreeRTOS is simple, compact and easy to use. The kernel typically occupies 4–9 KB.

-   Most of the code is written in C, making FreeRTOS highly portable.

-   FreeRTOS supports real-time tasks and co-routines (also called cooperative routines).

-   For communication and synchronization between tasks or between tasks and interrupt handlers, FreeRTOS provides task notifications, message queues, binary and counting semaphores, recursive mutexes and standard mutexes.

-   Innovative event groups (or event flags).

-   Mutexes with priority inheritance.

-   Efficient software timers.

-   Powerful execution tracing tools.

-   Stack overflow detection.

-   An unlimited number of tasks.

-   An unlimited number of task priorities.

### 17.1.3 What Are Single-Task and Multitasking Systems? {#ch17-s1-3}

#### Single-task systems {.unnumbered .unlisted}

A single-task system typically uses a bare-metal program with a single main loop in main(). Each time through the loop, the program calls a series of functions in sequence to perform the required operations. The main loop forms the background of the application, while the interrupt service routines form the foreground. This is why a single-task system is also called a foreground/background system. The diagram below shows how it works.

![Figure 17-1 Operation of a foreground/background system](<RK_7020_Vitis.assets/p220_img1.png>){#fig-17-1 width=82%}

[]{#p221}

As [Figure 17-1](#fig-17-1) shows, a foreground/background system responds poorly to time-critical events. All operations in the main loop have equal priority and run in a fixed sequence. Even the most urgent operation must wait its turn. Interrupt handlers can take care of some urgent operations, but this single-task design may fall short in large embedded applications.

#### Multitasking systems {.unnumbered .unlisted}

A multitasking system can respond to time-critical events much faster than a single-task system. Several tasks appear to run simultaneously, so the CPU can handle urgent work before it finishes other operations.

Keep in mind that tasks appear to run simultaneously only when you observe the system over a period of time. A single-core CPU can execute just one task at any given instant. The scheduler uses a scheduling algorithm to select a task and give it control of the CPU. After a very short interval, the scheduler can switch the CPU to another task. As the cycle repeats, several tasks appear to run at once.

The following diagram illustrates how a multitasking system works.

![Figure 17-2 Operation of a multitasking system](<RK_7020_Vitis.assets/p221_img1.png>){#fig-17-2 width=92%}

As [Figure 17-2](#fig-17-2) shows, tasks in a multitasking system have priorities. A higher-priority task can preempt a lower-priority task and take control of the CPU, much as an interrupt does. Tasks of equal priority take turns running for very short intervals, giving the impression that they run simultaneously. These are the basic principles of preemptive scheduling and time slicing.

By assigning urgent work to high-priority tasks, you can greatly improve the real-time response of the entire system.

#### FreeRTOS task states {.unnumbered .unlisted}

At any given moment, each FreeRTOS task is in one of four states. The following sections describe the Running, Ready, Blocked and Suspended states.

##### Running state {.unnumbered .unlisted}

A task is in the Running state while the CPU executes it. If the RTOS runs on a single processor core, only one task can be in the Running state at any given time.

[]{#p222}

##### Ready state {.unnumbered .unlisted}

A task is in the Ready state if it can run (it is neither Blocked nor Suspended) but another task of equal or higher priority is currently using the CPU.

##### Blocked state {.unnumbered .unlisted}

A task enters the Blocked state while it waits for a delay to expire or for an external event to occur. For example, when a task calls vTaskDelay(), it remains Blocked until the specified delay expires. A task can also block while waiting for an event involving a queue, semaphore, event group or task notification. A blocked task usually has a timeout. Once that interval elapses, the task leaves the Blocked state even if the event it was waiting for has yet to occur.

A task cannot run while it is Blocked.

##### Suspended state {.unnumbered .unlisted}

The vTaskSuspend() and vTaskResume() functions normally put a task into the Suspended state and bring it out of that state, respectively. Like a blocked task, a suspended task cannot run.

The following diagram shows how tasks move between the four states.

![Figure 17-3 Task state transition diagram](<RK_7020_Vitis.assets/p222_img1.png>){#fig-17-3 width=92%}

#### FreeRTOS task scheduling methods {.unnumbered .unlisted}

FreeRTOS supports three scheduling methods. These are preemptive scheduling, time slicing and co-routine scheduling. The FreeRTOS team has discontinued development of co-routine scheduling, so the author recommends avoiding it in new projects. Co-routine scheduling was designed specifically for devices with extremely limited resources and imposes many restrictions.

##### Preemptive scheduling {.unnumbered .unlisted}

[]{#p223}

Preemptive scheduling primarily concerns tasks with different priorities. Each task has a priority, and a higher-priority task can preempt a lower-priority task. The lower-priority task can run only when the higher-priority task is blocked or suspended.

##### Time-slice scheduling {.unnumbered .unlisted}

Time slicing primarily concerns tasks of equal priority. When several such tasks are ready to run, the scheduler switches tasks at each system tick. The tasks take turns using the CPU, each running for one tick.

## 17.2 Experiment Task {#ch17-s2}

In this experiment, you will set up a real-time operating system on the development board to print "HelloWorld" messages over the serial port while blinking LED0 on the PS side.

## 17.3 Creating the Vivado Project {#ch17-s3}

The system needs a UART to print messages over the serial port and a GPIO controller to blink LED0 on the PS side. The application uses external DDR3 memory for storage and execution, so the system also needs the DDR3 controller on the PS side. FreeRTOS runs on a single processor core in this experiment, so you only need to add one ARM Cortex-A9 processor to the system.

![Figure 17-4 System block diagram](<RK_7020_Vitis.assets/p223_img1.png>){#fig-17-4 width=90%}

To create the Vivado project, simply import the Tcl file from the MIO experiment. The steps are the same as before and are omitted here.

## 17.4 Creating the Vitis Project {#ch17-s4}

In Vitis, create a FreeRTOS application project named "FreeRTOS". Follow the same steps as for the earlier bare-metal projects. Only the settings on the Domain and Templates pages differ.

[]{#p224}

1.  On the Domain page, select freertos10\_xilinx in the Operating System field, as shown below.

    ![Figure 17-5 Domain page settings](<RK_7020_Vitis.assets/p224_img1.png>){#fig-17-5 width=92%}

2.  On the Templates page, select the FreeRTOS Hello World project template, as shown below.

    ![Figure 17-6 Templates page settings](<RK_7020_Vitis.assets/p224_img2.png>){#fig-17-6 width=92%}

3.  Once Vitis creates the software project, the Application Project Settings page appears as shown below. The OS field displays freertos10\_xilinx.

    []{#p225}

    ![Figure 17-7 Application project settings page](<RK_7020_Vitis.assets/p225_img1.png>){#fig-17-7 width=92%}

4.  In the FreeRtos\_hello\_world/src project directory, double-click freertos\_hello\_world.c to open the source file supplied by the vendor. This example extends the original code by adding a task that blinks the LED on the PS side.

    The program first creates three tasks. The transmit task (Tx) has priority 0, the receive task (Rx) has priority 1 and the LED blink task (Ps\_Led) has priority 1. The program then creates a queue that holds a single 15-character item and a one-shot software timer with a period of 10 seconds.

    The Rx task reads an item from the queue, removing it in the process. The Tx task writes data to the queue. The Ps\_Led task blinks the LED. Both Tx and Ps\_Led call vTaskDelay(). Each task enters the Blocked state when it calls this function and returns to the Ready state only when its delay expires. Rx enters the Blocked state when the queue is empty and returns to the Ready state only when Tx writes data to the queue.

    When all three tasks are Ready, the scheduler selects a task with the highest priority and switches it to the Running state. The three tasks cycle through the Blocked, Ready and Running states until the one-shot software timer expires. The timer callback then deletes Tx and Rx.

    The following listing shows the code.

    ```c
    #include "FreeRTOS.h"
    #include "task.h"
    #include "queue.h"
    #include "timers.h"
    // Xilinx includes
    #include "xil_printf.h"
    #include "xparameters.h"
    #include "xgpiops.h"

    #define TIMER_ID    1
    #define DELAY_1_SECOND      1000UL  // 1 second in milliseconds
    #define DELAY_10_SECONDS    10000UL // 10 seconds in milliseconds
    #define TIMER_CHECK_THRESHOLD   9   // timer check threshold

    #define GPIO_DEVICE_ID XPAR_XGPIOPS_0_DEVICE_ID
    #define MIOLED0 8                  // connected to PS_LED0
    XGpioPs Gpio;                        // GPIO device driver instance
    unsigned int PsLedVal = 0 ;         // ps_led display state  0: off   1: on

    ```

    []{#p226}

    ```c
    // Function prototypes
    static void prvTxTask( void *pvParameters );
    static void prvRxTask( void *pvParameters );
    static void vTimerCallback( TimerHandle_t pxTimer );
    static void prvPsLedTask( void *pvParameters );

    // Handles for the transmit task, receive task, queue and timer
    static TaskHandle_t xTxTask;
    static TaskHandle_t xRxTask;
    static QueueHandle_t xQueue = NULL;
    static TimerHandle_t xTimer = NULL;

    char HWstring[15] = "RK-ZYNQ7020-F";
    long RxtaskCntr = 0;
    ```

    The program begins by including the FreeRTOS headers for tasks, queues and timers. These headers declare the functions that main() uses to create the tasks, queue and timer.

    Lines 11 to 14 define macros for the software timer ID (TIMER\_ID), the 1-second and 10-second delays in milliseconds (DELAY\_1\_SECOND and DELAY\_10\_SECONDS) and the timer check threshold (TIMER\_CHECK\_THRESHOLD). This experiment uses just one software timer, so its ID is set to 1.

    The pdMS\_TO\_TICKS macro converts the 1-second and 10-second intervals from milliseconds to system ticks. The program passes the resulting tick counts to the delay function vTaskDelay and the timer creation function xTimerCreate, respectively. The timer check threshold is used to check how many times the receive task has run.

    Lines 16 to 19 define the GPIO device ID and driver instance that the LED blink task prvPsLedTask uses, the MIO pin number for PS\_LED0 and the global variable that turns PS\_LED0 on and off.

    Lines 22 to 25 declare the function prototypes for the transmit task, receive task, timer callback and LED blink task. Lines 28 to 31 declare handles for the transmit task, receive task, queue and timer. The character array HWstring on line 33 holds the data to send to the queue. The global variable RxtaskCntr on line 34 counts how many times the receive task has run.

5.  Lines 36 to 89 define main(). First, main() uses pdMS\_TO\_TICKS to convert the 10-second delay from milliseconds to system ticks. It stores the result in the local variable x10seconds. On line 73, it passes x10seconds to xTimerCreate to set the software timer period.

    ```c
    int main( void )
    {
        const TickType_t x10seconds = pdMS_TO_TICKS( DELAY_10_SECONDS );

        xil_printf( "Hello from Freertos example main\r\n" );

    ```

    []{#p227}

    ```c
        // Create three tasks. Rx and Ps_Led use priority 1. Tx has lower priority.
        // As soon as Tx queues an item, Rx unblocks and preempts Tx.
        xTaskCreate(    prvTxTask,                 // task function
                        ( const char * ) "Tx",     // Task name for debugging only
                        configMINIMAL_STACK_SIZE,  // stack size of the task
                        NULL,                      // No task parameter
                        tskIDLE_PRIORITY,          // the task runs at the idle priority
                        &xTxTask );                // Returned task handle (TCB)

        xTaskCreate( prvRxTask,                    // task function
                     ( const char * ) "Rx",        // task name
                     configMINIMAL_STACK_SIZE,     // task stack size
                     NULL,                         // parameter passed to the task function
                     tskIDLE_PRIORITY + 1,         // task priority
                     &xRxTask );                   // task handle

        xTaskCreate( prvPsLedTask,
                    ( const char * ) "Ps_Led",
                    configMINIMAL_STACK_SIZE,
                    NULL,
                    tskIDLE_PRIORITY + 1,
                    NULL);

        // Create the queue
        xQueue = xQueueCreate(  1,                   // Queue capacity in items
                                sizeof( HWstring ) );// Size of each data item in the queue
        // Check that queue creation succeeded
        configASSERT( xQueue );

        // Create the software timer
        xTimer = xTimerCreate( (const char *) "Timer",// Timer name for debugging
                                x10seconds,           // Timer period is 10 seconds
                                pdFALSE,              // Create a one-shot timer
                                (void *) TIMER_ID,    // Timer identifier
                                vTimerCallback);      // Timer callback function
        // Check that timer creation succeeded
        configASSERT( xTimer );

        // Start the timer
        xTimerStart( xTimer, 0 );

    ```

    []{#p228}

    ```c
        // Start running the tasks and the timer
        vTaskStartScheduler();

        /* If the scheduler starts, main() never reaches the next line.
           Otherwise, the FreeRTOS heap was probably too small to create the idle task. */
        for( ;; );
    }
    ```

6.  Next, define the transmit task function (prvTxTask). It first uses the pdMS\_TO\_TICKS macro to convert the one-second delay, specified in milliseconds, to a number of system ticks. On each pass through an infinite loop, the task passes this tick count to vTaskDelay. Calling vTaskDelay puts the transmit task in the Blocked state. The task moves to the Ready state only when the delay expires. It then enters the Running state if no higher-priority task preempts it.

    ```c
    // Transmit task function
    static void prvTxTask( void *pvParameters )
    {
    const TickType_t x1second = pdMS_TO_TICKS( DELAY_1_SECOND );

        for( ;; )
        {
            // Delay 1 s
            vTaskDelay( x1second );

            // The queue should be empty at the next send, so the block time is 0.
            xQueueSend( xQueue,     // Queue to write to
                        HWstring,   // Address of the data to send
                        0UL );      // Block (wait) time
        }
    }
    ```

7.  Finally, define the receive task function (prvRxTask). The function first declares a character array to hold the data it reads from the queue. It then calls xQueueReceive in an infinite loop. Each successful call copies one item into the array and removes that item from the queue.

    ```c
    static void prvRxTask( void *pvParameters )
    {
    char Recdstring[15] = "";

        for( ;; )
        {
            // The receive task blocks, waiting for data to arrive in the queue
            xQueueReceive(  xQueue,         // Queue to read from
                            Recdstring,     // Destination buffer
                            portMAX_DELAY );// Wait for data with no timeout
    ```

    []{#p229}

    ```c
            // Print the received data
            xil_printf( "Rx task received string from Tx task: %s\r\n", Recdstring );
            xil_printf( "The number of Rx task executions is %d\r\n", RxtaskCntr );
            RxtaskCntr++;
        }
    }
    ```

8.  Define the LED blink task. After configuring the GPIO and the LED pin, the task turns the LED on and off in an infinite loop. Each call to vTaskDelay puts the task in the Blocked state for part of the loop iteration, allowing the scheduler to switch between the LED blink, transmit and receive tasks.

    ```c
    static void prvPsLedTask( void *pvParameters )
    {
        const TickType_t x1second = pdMS_TO_TICKS(DELAY_1_SECOND);
        XGpioPs_Config *ConfigPtr;

        ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID) ;
        XGpioPs_CfgInitialize(&Gpio, ConfigPtr, ConfigPtr->BaseAddr) ;

        // Configure MIO_8 as an output
        XGpioPs_SetDirectionPin(&Gpio, MIOLED0, 1) ;
        // Enable the MIO8 output
        XGpioPs_SetOutputEnablePin(&Gpio, MIOLED0, 1) ;

        for( ;; )
        {
            XGpioPs_WritePin(&Gpio, MIOLED0, PsLedVal) ;
            PsLedVal = ~PsLedVal ;
            // Delay for one second
            vTaskDelay( x1second );
        }
    }
    ```

The tasks run in the following sequence.

1.  Initially, the queue is empty, so the Rx task is in the Blocked state. Both the Tx and Ps\_Led tasks are in the Ready state. Of these two tasks, Ps\_Led runs first.

2.  In its infinite loop, the Ps\_Led task changes the state of LED0 and then calls vTaskDelay( x1second ), which puts it in the Blocked state. The Rx task is still blocked, so the scheduler runs the Tx task, which has the lowest priority.

3.  When the Tx task reaches vTaskDelay( x1second ) in its infinite loop, it enters the Blocked state. Once the delay for the Ps\_Led task expires, Ps\_Led enters the Ready state and resumes execution.

4.  On the next pass through its loop, the Ps\_Led task changes the state of LED0 again and enters the Blocked state when it calls vTaskDelay( x1second ). The Rx task is still blocked, so the lowest-priority task, Tx, runs again.

5.  The Tx task calls xQueueSend in its loop. Data is now available in the queue, so the Rx task moves from the Blocked state to the Ready state. After sending the data, the Tx task calls vTaskDelay( x1second ) and enters the Blocked state. The Ps\_Led task remains blocked because its delay has yet to expire. The Rx task now enters the Running state.

6.  []{#p230}The Rx task calls xQueueReceive to read the data from the queue. The queue is empty again, so the Rx task returns to the Blocked state. When the delay for the Ps\_Led task expires, it moves from the Blocked state to the Ready state, and the scheduler selects it to run.

7.  Steps 1 through 6 above repeat until the 10-second period of the one-shot software timer expires. The timer callback then runs and deletes the Tx and Rx tasks. From that point on, only the Ps\_Led task remains, cycling through the Blocked, Ready and Running states.

## 17.5 Download and Verification {#ch17-s5}

Connect one end of the programming cable to the JTAG connector on the development board and the other end to the computer. Compile the program, connect the board to its power supply and turn it on. Open a serial terminal, then download the program to the ZYNQ device. Once the download is complete, the serial terminal displays the messages shown in the following figure.

![Figure 17-8 Serial terminal output](<RK_7020_Vitis.assets/p230_img1.png>){#fig-17-8 width=70%}

As [Figure 17-8](#fig-17-8) shows, the program prints "RK-ZYNQ7020-F" nine times during the 10-second timer period. The program then prints "Successfully ran FreeRTOS Hello World Example". The PS LED continues to blink throughout the test. The source calls it LED1 here and LED0 in the objective. The listing selects MIO8 through `MIOLED0`. These results confirm that the example runs successfully on the development board.

## 17.6 Chapter Summary {#ch17-s6}

This chapter introduced FreeRTOS and its main features, explained how single-task and multitasking systems differ, and described the four FreeRTOS task states (Running, Ready, Blocked and Suspended). It also explained how FreeRTOS assigns task priorities (a higher numeric value indicates a higher priority) and covered the two main scheduling methods, preemptive scheduling and time slicing.

[]{#p231}

The example application calls xTaskCreate to create the three tasks, xQueueCreate to create a queue for storing data and xTimerCreate to create a one-shot software timer. Once the timer and task scheduler start, the scheduler switches among the three tasks according to their priorities. The example illustrates how preemption, time slicing and calls to delay functions that put tasks in the Blocked state affect task switching.

[]{#p232}

# Chapter 18. BRAM-Based Data Exchange Between PS and PL {#ch18}

In ZYNQ SoC designs, the programmable logic (PL) and the processing system (PS) often need to exchange data. AXI DMA is well suited to high-speed transfers of large amounts of data at contiguous addresses. It is less suitable for small transfers of varying lengths at noncontiguous addresses. In these cases, the PS and PL can exchange data through block RAM (BRAM). This chapter explains how to implement this type of data exchange.

## 18.1 Introduction {#ch18-s1}

Block RAM (BRAM) is a memory array in the PL. The PS and PL exchange data by reading from and writing to this shared memory. To access BRAM, the PL drives the clock, address and read/write control signals, among others. For BRAM timing, see the RAM IP core experiment in the FPGA tutorial. The processor in the PS accesses BRAM through the AXI BRAM Controller, so it has no need to drive the BRAM ports directly. The AXI BRAM Controller is a soft IP core included in Vivado. You can configure it to use either an AXI4-Lite interface or an AXI4 interface. The following block diagrams show the two configurations.

![Figure 18-1 Block diagram of the AXI4-Lite BRAM controller](<RK_7020_Vitis.assets/p232_img1.png>){#fig-18-1 width=92%}

[]{#p233}

![Figure 18-2 Block diagram of the AXI4 BRAM controller](<RK_7020_Vitis.assets/p233_img1.png>){#fig-18-2 width=92%}

In AXI4 mode, the BRAM controller supports data widths of 32, 64, 128, 512 and 1024 bits. The AXI4-Lite interface supports only a 32-bit data width. As the two block diagrams show, the PS accesses BRAM through the AXI4 interface. With error correction code (ECC) enabled, the AXI master interface can use ECC to detect and correct single-bit and double-bit errors in the BRAM block. The AXI BRAM Controller acts as a slave on the AXI bus. It connects to the AXI master interface to provide read and write access to BRAM.

The AXI4-Lite interface is suitable for low-throughput memory-mapped communication and supports only single transfers. The AXI4 interface is designed for high-performance memory-mapped communication and supports burst transfers. In this experiment, we only need to transfer a string through the BRAM controller, so either interface mode meets our requirements.

## 18.2 Experiment Task {#ch18-s2}

In this experiment, the PS writes the data it receives over the serial port to BRAM, reads it back and prints it over the serial port. At the same time, the PL reads the same data from BRAM. Use the Integrated Logic Analyzer (ILA) to check that the data read by the PL matches the serial output.

## 18.3 Creating the Vivado Project {#ch18-s3}

The design requires the PS to write incoming serial data to BRAM in the PL. The PL then reads back the data written by the PS so that we can inspect it with the ILA.

[]{#p234}

We can therefore start with the minimal embedded system and add the necessary modules to the PL. The PL needs three IP cores. A BRAM core stores the data, an AXI BRAM Controller writes the data to BRAM, and a custom IP core reads the stored data. The following block diagram shows the complete system for this experiment.

![Figure 18-3 System block diagram](<RK_7020_Vitis.assets/p234_img1.png>){#fig-18-3 width=92%}

In [Figure 18-3](#fig-18-3), M\_AXI\_GP0 is the master port on the PS. The AXI4 bus connects this port to two IP cores in the PL, the AXI BRAM Controller and the PL BRAM read core (pl\_bram\_rd). The AXI Interconnect IP core connects the AXI memory-mapped master and slave devices. The PS uses the AXI BRAM Controller to read from and write to BRAM. Our custom PL BRAM read core lets the PL read data from BRAM. The PS also uses the AXI bus to configure this core, specifying the starting address and the number of items to read from BRAM, among other parameters.

As the block diagram shows, the BRAM in this design is a dual-port RAM. One port connects to the AXI BRAM Controller and the other to the PL BRAM read core.

1.  Create a Vivado project named "PS\_PL\_BRAM". Create a block design (system.bd) and add the ZYNQ7 Processing System module. Import the Tcl file from the AXI GPIO push-button interrupt experiment. The file already configures the PS–PL interface. Disable the interrupt port as shown below.

    ![Figure 18-4 System block diagram](<RK_7020_Vitis.assets/p234_img2.png>){#fig-18-4 width=70%}

2.  Next, add the AXI BRAM Controller IP core to the block design. Right-click a blank area in the Diagram window and select "Add IP". In the IP catalog that opens, search for "AXI BRAM". Double-click "AXI BRAM Controller" in the search results to add it to the design, as shown below.

    []{#p235}

    ![Figure 18-5 Adding the AXI BRAM Controller IP core](<RK_7020_Vitis.assets/p235_img1.png>){#fig-18-5 width=49%}

    Double-click the AXI BRAM Controller IP core to open its configuration window. Set "AXI Protocol" to "AXI4LITE". This experiment only requires us to send a string, so the AXI4-Lite interface provides sufficient throughput for this memory-mapped transfer.

    Set "Data Width" to 32 bits. The AXI4 bus uses byte addresses, so the addresses of successive 32-bit words in the BRAM address map are four bytes apart. In this experiment, the BRAM controller needs to read from and write to only one BRAM port. Set "Number of BRAM interfaces" to 1. The ECC option enables error detection and correction. Leave it disabled for this experiment.

    You cannot change "Memory Depth" in this window. Use the Address Editor to set the addressable depth of the BRAM. Click "OK" to apply the settings.

    ![Figure 18-6 BRAM controller configuration window](<RK_7020_Vitis.assets/p235_img2.png>){#fig-18-6 width=92%}

3.  Add the BRAM IP core, called Block Memory Generator, to the block design. Right-click a blank area in the Diagram window and select "Add IP". In the IP catalog that opens, search for "Block Memory". Double-click "Block Memory Generator" in the search results to add it to the design, as shown below.

    ![Figure 18-7 Adding the Block Memory Generator IP core](<RK_7020_Vitis.assets/p235_img3.png>){#fig-18-7 width=49%}

    Double-click the newly added Block Memory Generator IP core to open the configuration window shown below.

    []{#p236}

    ![Figure 18-8 Block Memory Generator IP core configuration window](<RK_7020_Vitis.assets/p236_img1.png>){#fig-18-8 width=92%}

    The BRAM IP core supports two operating modes. In "Stand Alone" mode, you can freely configure the depth and data width of the RAM. In "BRAM Controller" mode, both the address width and the data width default to 32 bits. Since this design includes a BRAM controller IP core, set "Mode" to "BRAM Controller".

    Set "Memory Type" to "True Dual Port RAM" to configure the memory as true dual-port RAM. One port connects to the PL BRAM read core and the other to the BRAM controller.

4.  Open the "Other Options" tab, as shown below.

    ![Figure 18-9 "Other Options" tab for the Block Memory Generator IP core](<RK_7020_Vitis.assets/p236_img2.png>){#fig-18-9 width=92%}

    []{#p237}

    The BRAM IP core includes a safety circuit that reduces the risk of data corruption in BRAM. Enabling this circuit adds two ports, rsta\_busy and rstb\_busy, that indicate when BRAM is available for access. For this experiment, clear the "Enable Safety Circuit" check box and click "OK" to apply the settings.

5.  Click "Run Block Automation", indicated by arrow 1 in the figure below. In the dialog box that opens, make sure the check box next to processing\_system7\_0 on the left is selected, then click "OK". This step makes the DDR and FIXED\_IO ports of the ZYNQ7 PS module external to the block design.

    ![Figure 18-10 Diagram window](<RK_7020_Vitis.assets/p237_img1.png>){#fig-18-10 width=92%}

6.  Click "Run Connection Automation", indicated by arrow 2 in [Figure 18-10](#fig-18-10). The following dialog box opens.

    ![Figure 18-11 Automatic connection](<RK_7020_Vitis.assets/p237_img2.png>){#fig-18-11 width=92%}

    Select "All Automation" on the left. The list below it shows the modules and interfaces that Vivado will connect automatically. Click "OK" to let Vivado connect the BRAM\_PORTA and S\_AXI interfaces of the AXI BRAM Controller IP core.

    Once Vivado has made the connections, right-click a blank area in the Diagram window and select "Regenerate Layout" to rearrange the blocks. The following figure shows the resulting layout.

    ![Figure 18-12 Design after regenerating the layout](<RK_7020_Vitis.assets/p237_img3.png>){#fig-18-12 width=92%}

7.  The steps above allow the PS to write data to BRAM. We still need to add the IP core that lets the PL read from BRAM. To create this custom IP core, open the "Tools" menu and select "Create and Package New IP…", as shown below.

    []{#p238}

    ![Figure 18-13 Creating a new custom IP core](<RK_7020_Vitis.assets/p238_img1.png>){#fig-18-13 width=92%}

8.  In the Create and Package New IP wizard, click "NEXT", select "Create a new AXI4 Peripheral", and click "NEXT" again to open the page shown below.

    ![Figure 18-14 Custom IP core settings page](<RK_7020_Vitis.assets/p238_img2.png>){#fig-18-14 width=77%}

    Leave the remaining settings at their defaults and click "NEXT" until you reach the last page. Select "Edit IP" as shown below, then click "Finish" to create the custom IP core.

    ![Figure 18-15 Selecting "Edit IP"](<RK_7020_Vitis.assets/p238_img3.png>){#fig-18-15 width=77%}

9.  Create a module named "PL\_WR\_BRAM" in the project. When the read start signal (start\_rd) goes high, the module reads data from RAM starting at the address specified by start\_addr. The rd\_len input specifies the number of bytes to read. The following code defines PL\_WR\_BRAM.

    ```verilog
    module PL_WR_BRAM(
    ```

    []{#p239}

    ```verilog
        input                clk        , //clock signal
        input                rst_n      , //reset signal
        input                start_rd   , //read start signal
        input        [31:0]  start_addr , //read start address
        input        [31:0]  rd_len     , //read length in bytes
        //RAM ports
        output               ram_clk    , //RAM clock
        input        [31:0]  ram_rd_data, //data read from the RAM
        output  reg          ram_en     , //RAM enable signal
        output  reg  [31:0]  ram_addr   , //RAM address
        output  reg  [3:0]   ram_we     , //RAM read/write control signal
        output  reg  [31:0]  ram_wr_data, //RAM write data
        output               ram_rst      //RAM reset signal, active high
    );

    //Register declarations
    reg  [1:0]   flow_cnt;
    reg          start_rd_d0;
    reg          start_rd_d1;

    //Wire declarations
    wire         pos_start_rd;

    //*****************************************************
    //**                  main code
    //*****************************************************

    assign  ram_rst = 1'b0;
    assign  ram_clk = clk ;
    assign pos_start_rd = ~start_rd_d1 & start_rd_d0;

    //use two registers to detect the rising edge of start_rd
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n) begin
            start_rd_d0 <= 1'b0;
            start_rd_d1 <= 1'b0;
        end
        else begin
            start_rd_d0 <= start_rd;
            start_rd_d1 <= start_rd_d0;
        end
    end
    ```

    []{#p240}

    ```verilog

    //start reading RAM on the rising edge of start_rd
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n) begin
            flow_cnt <= 2'd0;
            ram_en <= 1'b0;
            ram_addr <= 32'd0;
            ram_we <= 4'd0;
        end
        else begin
            case(flow_cnt)
                2'd0 : begin
                    if(pos_start_rd) begin
                        ram_en <= 1'b1;
                        ram_addr <= start_addr;
                        flow_cnt <= flow_cnt + 2'd1;
                    end
                end
                2'd1 : begin
                    if(ram_addr - start_addr == rd_len - 4) begin  //all data read
                        ram_en <= 1'b0;
                        flow_cnt <= flow_cnt + 2'd1;
                    end
                    else
                        ram_addr <= ram_addr + 32'd4;              // Add 4 to the address
                end
                2'd2 : begin
                    ram_addr <= 32'd0;
                    flow_cnt <= 2'd0;
                end
            endcase
        end
    end

    endmodule
    ```

10. Open pl\_bram\_rd\_v1\_0.v and insert the following code between "Users to add ports here" and "Userport ends". These ports connect to the BRAM\_PORTB interface of the BRAM.

    ```verilog
    output               ram_clk    , //RAM clock
    input        [31:0]  ram_rd_data, //data read from the RAM
    output  reg          ram_en     , //RAM enable signal
    output  reg  [31:0]  ram_addr   , //RAM address
    output  reg  [3:0]   ram_we     , //RAM read/write control signal
    ```

    []{#p241}

    ```verilog
    output  reg  [31:0]  ram_wr_data, //RAM write data
    output               ram_rst      //RAM reset signal, active high
    ```

11. Add the following connections to the pl\_ram\_rd\_v1\_0\_S00\_AXI module instance (called pl\_bram\_rd\_v1\_0\_S00\_AXI in the next step).

    ```verilog
    .ram_clk      (ram_clk    ),
    .ram_rd_data  (ram_rd_data),
    .ram_en       (ram_en     ),
    .ram_addr     (ram_addr   ),
    .ram_we       (ram_we     ),
    .ram_wr_data  (ram_wr_data),
    .ram_rst      (ram_rst    )
    ```

12. Open pl\_bram\_rd\_v1\_0\_S00\_AXI.v and insert the following code between "Users to add ports here" and "Userport ends".

    ```verilog
    output               ram_clk    , //RAM clock
    input        [31:0]  ram_rd_data, //data read from the RAM
    output  reg          ram_en     , //RAM enable signal
    output  reg  [31:0]  ram_addr   , //RAM address
    output  reg  [3:0]   ram_we     , //RAM read/write control signal
    output  reg  [31:0]  ram_wr_data, //RAM write data
    output               ram_rst      //RAM reset signal, active high
    ```

13. Near the end of the file, insert the following code between "Add user logic here" and "User logic ends".

    ```verilog
    PL_WR_BRAM PL_WR_BRAM_u0
        (
        .clk            (S_AXI_ACLK     ), //clock signal
        .rst_n          (S_AXI_ARESETN  ), //reset signal
        .start_rd       (slv_reg0[0]    ), //read start signal
        .start_addr     (slv_reg1       ), //read start address
        .rd_len         (slv_reg2       ), //read length in bytes
        //RAM ports
        .ram_clk        (ram_clk        ), //RAM clock
        .ram_rd_data    (ram_rd_data    ), //data read from the RAM
        .ram_en         (ram_en         ), //RAM enable signal
        .ram_addr       (ram_addr       ), //RAM address
        .ram_we         (ram_we         ), //RAM read/write control signal
        .ram_wr_data    (ram_wr_data    ), //RAM write data
        .ram_rst        (ram_rst        )  //RAM reset signal, active high
    );
    ```

    This code instantiates the BRAM read module (called bram\_rd in the text and PL\_WR\_BRAM in the code). The start\_rd signal starts a BRAM read, start\_addr specifies the starting address, and rd\_len specifies the number of bytes to read. These inputs connect to bit 0 of AXI4-Lite register 0, register 1, and register 2, respectively.

14. Save all the files. In the IP-XACT view, double-click component.xml to open the Packaging Steps page. Select "File Groups" and click "Merge changes from File Groups Wizard". Then select "Customization Parameters" and click "Merge changes from Customization Parameters Wizard".

    []{#p242}

    ![Figure 18-16 Clicking "Merge changes from File Groups Wizard"](<RK_7020_Vitis.assets/p242_img1.png>){#fig-18-16 width=92%}

    ![Figure 18-17 Clicking "Merge changes from Customization Parameters Wizard"](<RK_7020_Vitis.assets/p242_img2.png>){#fig-18-17 width=92%}

15. Click "Ports and Interfaces" to view the top-level ports of the IP core. To simplify wiring in the Diagram view, group the BRAM ports of the custom IP core into a bus interface as shown below.

    ![Figure 18-18 Adding a bus interface](<RK_7020_Vitis.assets/p242_img3.png>){#fig-18-18 width=92%}

    In the dialog box, enter BRAM\_PORT in the Name field and click the "…" icon to the right of Interface Definition, as shown below.

    []{#p243}

    ![Figure 18-19 Selecting a bus interface](<RK_7020_Vitis.assets/p243_img1.png>){#fig-18-19 width=92%}

    Enter "BRAM" in the search box. Under Advanced, select "bram\_rtl", the BRAM bus interface, and click "OK" as shown below.

    ![Figure 18-20 Selecting "bram\_ctrl"](<RK_7020_Vitis.assets/p243_img2.png>){#fig-18-20 width=92%}

    Open the "Port Mapping" tab. The left pane lists the logical ports of the bus, and the right pane lists the physical ports defined by the IP core. The bottom pane summarizes the port mappings, as shown below.

    []{#p244}

    ![Figure 18-21 Port mapping page](<RK_7020_Vitis.assets/p244_img1.png>){#fig-18-21 width=92%}

    Select "EN" on the left and "ram\_en" on the right. The "Map Ports" button becomes available. Click it and verify that the two ports appear together in the mapping summary, as shown below.

    []{#p245}

    ![Figure 18-22 Mapping the "EN" port to the "ram\_en" port](<RK_7020_Vitis.assets/p245_img1.png>){#fig-18-22 width=92%}

    Next, map the remaining ports one to one, as shown below:

    ![Figure 18-23 Summary of port mappings](<RK_7020_Vitis.assets/p245_img2.png>){#fig-18-23 width=92%}

16. Open the "Parameters" tab, expand Auto-calculated, select "MASTER\_TYPE", and click the single right arrow, as shown below.

    []{#p246}

    ![Figure 18-24 Adding the "MASTER\_TPYE" parameter](<RK_7020_Vitis.assets/p246_img1.png>){#fig-18-24 width=92%}

    The "MASTER\_TYPE" parameter now appears under Overridden on the right. Click "OK" to finish packaging the BRAM interface, as shown below.

    ![Figure 18-25 Packaged BRAM interface](<RK_7020_Vitis.assets/p246_img2.png>){#fig-18-25 width=92%}

    The "FREQ\_HZ" parameter now appears under User Set on the right. Click "OK" to finish editing the S00\_AXI\_CLK interface.

17. Open the "Review and Package" page. Click "IP has been modified" at the top to update the IP, then click "Re-Package IP" to finish packaging the IP core. The IP packaging window closes automatically.

18. Return to the block design (BD) project to add the newly packaged IP core. Right-click a blank area in the Diagram window and choose "Add IP". In the IP catalog, search for "pl\_rd\_bram". Double-click "pl\_rd\_bram\_v10" (shown as "pl\_rd\_bram\_v1.0" below) to add it to the design.

    ![Figure 18-26 Adding the "pl\_rd\_bram" IP core](<RK_7020_Vitis.assets/p246_img3.png>){#fig-18-26 width=50%}

19. Click "Run Connection Automation" at the top of the window. In the dialog box, select "All Automation" on the left. The modules and interfaces that Vivado will connect automatically appear below this option.

    Click "OK". Vivado automatically connects the BRAM\_PORT interface of the IP core that reads BRAM from the PL to the BRAM\_PORTB interface of the BRAM IP core.

    []{#p247}

    Once Vivado has made the connection, right-click a blank area in the Diagram window and choose "Regenerate Layout" to rearrange the design. The resulting layout is shown below.

    ![Figure 18-27 Adding the "pl\_rd\_bram" IP core](<RK_7020_Vitis.assets/p247_img1.png>){#fig-18-27 width=92%}

20. Open the "Address Editor" tab, expand "Data" under "processing\_system7\_0", and set the address range to "4K", as shown below. With a data width of 32 bits, the BRAM holds 1,024 words. The Master Base Address and Master High Address columns show the lower and upper limits of the system address range.

    ![Figure 18-28 Assigning the memory space](<RK_7020_Vitis.assets/p247_img2.png>){#fig-18-28 width=92%}

    The block design is now complete. Right-click a blank area in the Diagram window and choose "Validate Design". The message "Validation Successful" indicates that Vivado found no errors. Click "OK" to close the dialog box, then press Ctrl+S to save the design.

21. In the Flow Navigator on the left, click "Run Synthesis" under SYNTHESIS. Once Vivado has generated the synthesis files, click "Set Up Debug" to add signals to the ILA. See the following figure.

    ![Figure 18-29 Adding the signals to be observed](<RK_7020_Vitis.assets/p247_img3.png>){#fig-18-29 width=92%}

22. Click "Next" and set the sample depth. A greater sample depth allows the ILA to capture more data.

    []{#p248}

    ![Figure 18-30 ILA settings](<RK_7020_Vitis.assets/p248_img1.png>){#fig-18-30 width=92%}

    Click "Next", then "Finish" to complete the signal setup. Press Ctrl+S to save the synthesized design.

    In the Flow Navigator on the left, click "Generate Bitstream" under PROGRAM AND DEBUG to run synthesis and implementation and generate the bitstream file.

## 18.4 Creating the Vitis Project {#ch18-s4}

In Vitis, create an empty application project named "PS\_PL\_BRAM". Add a source file named "main.c" to the project and enter the code for this experiment.

The hardware design includes an AXI BRAM controller and a custom IP core. The PS uses API functions to access both IP cores, so the program needs the headers "xbram.h" and "pl\_rd\_bram.h".

```c
#include "xil_printf.h"
#include "stdio.h"

#include "pl_rd_bram.h"
#include "xbram.h"

#define PL_BRAM_BASE      XPAR_PL_RD_BRAM_0_S00_AXI_BASEADDR   //PL_RD_BRAM base address
#define PL_BRAM_START       PL_RD_BRAM_S00_AXI_SLV_REG0_OFFSET   // Start register
#define PL_BRAM_START_ADDR  PL_RD_BRAM_S00_AXI_SLV_REG1_OFFSET   // RAM base register
#define PL_BRAM_LEN         PL_RD_BRAM_S00_AXI_SLV_REG2_OFFSET   // PL read depth
```

The serial port can supply the data to write to BRAM. Since the BRAM holds 1,024 words and each word stores one character in this example, the serial port can receive up to 1,024 characters at a time. Locate the register write function for the AXI BRAM controller in xbram.h. The PS uses this function to write the characters received over the serial port to BRAM.

[]{#p249}

```c
void str_wr_bram()
{
    int i=0,wr_cnt = 0;
    //write 1 character into the BRAM per loop iteration
    for(i = BRAM_DATA_BYTE*START_ADDR ; i < BRAM_DATA_BYTE*(START_ADDR + ch_data_len) ;
            i += BRAM_DATA_BYTE){
        XBram_WriteReg(XPAR_BRAM_0_BASEADDR,i,ch_data[wr_cnt]) ;
        wr_cnt++;
    }
    //set the length of the string written into the BRAM
    PL_RD_BRAM_mWriteReg(PL_BRAM_BASE, PL_BRAM_LEN , BRAM_DATA_BYTE*ch_data_len) ;
    //set the start address of the BRAM
    PL_RD_BRAM_mWriteReg(PL_BRAM_BASE, PL_BRAM_START_ADDR, BRAM_DATA_BYTE*START_ADDR) ;
    //pull the BRAM start signal high
    PL_RD_BRAM_mWriteReg(PL_BRAM_BASE, PL_BRAM_START , 1) ;
    //pull the BRAM start signal low
    PL_RD_BRAM_mWriteReg(PL_BRAM_BASE, PL_BRAM_START , 0) ;
}
```

After writing the data to BRAM, the PS uses the register write function in pl\_bram\_rd.h to configure the custom IP core in the PL. The PS sends the number of data items to read, the starting address, and the read start signal to the IP core over the AXI bus. The IP core then starts reading the specified region of BRAM.

```c
void str_rd_bram()
{
    int read_data=0,i=0;
    //read the data out of the BRAM in a loop
    for(i = BRAM_DATA_BYTE*START_ADDR ; i < BRAM_DATA_BYTE*(START_ADDR + ch_data_len) ;
            i += BRAM_DATA_BYTE){
        read_data = XBram_ReadReg(XPAR_BRAM_0_BASEADDR,i) ;
        printf("BRAM address is %d\t,Read data is %c\n",i/BRAM_DATA_BYTE ,read_data) ;
    }
}
```

The main function receives user input over the serial port, writes it to BRAM, and reads it back. It runs in an infinite while loop. At the start of each iteration, the program displays a prompt asking the user to enter data. It then calls scanf to read the input from the serial port into the character array ch\_data. The format specifier "%1024s" limits each read to 1,024 characters. This limit matches the depth of the BRAM and prevents the program from writing more characters than the BRAM can hold.

The program counts the characters received and calls the custom function str\_wr\_bram() to write them to BRAM. Once the write is complete, it calls the custom function str\_rd\_bram() to read them back.

[]{#p250}

## 18.5 Download and Verification {#ch18-s5}

1.  Connect the programming cable to the JTAG port on the development board and the other end to the computer. Compile the program, connect the board's power supply, and power on the board. Open the serial terminal and download the program to the ZYNQ device. When the download finishes, the serial terminal displays the following output.

    ![Figure 18-31 Download and verification](<RK_7020_Vitis.assets/p250_img1.png>){#fig-18-31 width=92%}

2.  Return to Vivado. In the Flow Navigator on the left, locate PROGRAM AND DEBUG. Expand "Open Hardware Manager", click "Open Target", and select "Auto Connect" as shown below.

    ![Figure 18-32 Setting up Auto Connect](<RK_7020_Vitis.assets/p250_img2.png>){#fig-18-32 width=53%}

3.  The ILA waveform window opens. To set the trigger condition, click the "+" icon in the "Trigger Setup" pane, select the enb signal, and set "Value" to "R" as shown below.

    ![Figure 18-33 Adding the trigger condition](<RK_7020_Vitis.assets/p250_img3.png>){#fig-18-33 width=92%}

4.  []{#p251}On the toolbar, click "Run Trigger for this ILA core". The status now indicates that the ILA is waiting for a trigger.

    ![Figure 18-34 Waiting for the trigger](<RK_7020_Vitis.assets/p251_img1.png>){#fig-18-34 width=92%}

5.  Open the serial terminal on the host computer. In the Vitis window, enter "RK-ZYNQ7020-F" and click "Send". The serial output appears as shown in [Figure 18-35](#fig-18-35).

    ![Figure 18-35 Serial terminal output](<RK_7020_Vitis.assets/p251_img2.png>){#fig-18-35 width=56%}

6.  The output shows that the PS reads back exactly what it wrote to BRAM. Next, use the ILA to check whether the PL also reads the correct data from BRAM.

    Return to Vivado. The ILA window now displays the signal waveforms captured at the trigger. Zoom in and set the display radix for doutb to ASCII, as shown in Figures 18-36 and 18-37.

    ![Figure 18-36 Changing the display radix](<RK_7020_Vitis.assets/p251_img3.png>){#fig-18-36 width=50%}

    []{#p252}

    ![Figure 18-37 ILA waveform window](<RK_7020_Vitis.assets/p252_img1.png>){#fig-18-37 width=92%}

    While enb is high, doutb outputs the characters "RK-ZYNQ7020-F". This sequence matches both the string sent from the serial terminal and the string printed there, confirming that the test passed.

## 18.6 Chapter Summary {#ch18-s6}

In bare-metal embedded applications on a ZYNQ SoC, the PS and PL sometimes need to exchange data. A BRAM IP core provides a convenient way to share data between them. The PS cannot access BRAM in the PL directly. It needs a BRAM controller with an AXI interface. The AXI BRAM Controller lets the PS read and write data at different BRAM addresses.

The address range assigned to axi\_bram\_controller in the Address Editor determines the addressable depth of the BRAM. In this example, the range is 4K. Since the system uses byte addressing, this range covers 4 KB of storage. Each BRAM word is 32 bits wide, so the BRAM is 1K words deep.

[]{#p253}

# Chapter 19. Reading and Writing PS DDR Memory from the PL {#ch19}

Xilinx began using the AXI protocol to connect IP cores in the Spartan-6 and Virtex-6 families and continued to use it in IP cores for 7 series and ZYNQ-7000 SoC devices. In this chapter, we briefly introduce AXI and use Vivado to implement an IP core with an AXI4 interface. The PL uses this core to test read and write access to DDR3 memory on the PS side of the ZYNQ device.

## 19.1 Introduction {#ch19-s1}

ZYNQ tightly integrates a high-performance ARM Cortex-A series processor and a high-performance FPGA on a single chip. This integration reduces size, power consumption, and design risk while giving designers greater flexibility. The processor and FPGA have different fabrication requirements. Integrating them on the same chip makes the design of the on-chip interconnect critical. If communication between the Cortex-A9 and the FPGA becomes a bottleneck, the system loses the performance benefits of combining the processor and FPGA.

Earlier experiments introduced several interfaces for communication between the ZYNQ PS and PL. We used EMIO in the "EMIO Key-Controlled LED Experiment" and AXI4-Lite in the "AXI GPIO Key-Controlled LED Experiment". The AXI4-Lite interface is part of the AXI4 bus protocol, which we will now examine in more detail.

AXI stands for Advanced eXtensible Interface. It is part of the Advanced Microcontroller Bus Architecture (AMBA) specification developed by ARM. To understand AXI, we first need to understand what a communication protocol does.

In a digital circuit, a master and a slave must follow an agreed set of rules when sending and receiving data. The AXI protocol defines these rules for data transfers between a master and a slave. The two devices use handshake signals to establish communication.

AXI defines a high-performance, high-bandwidth, low-latency on-chip bus with the following features.

-   Separate channels for address and control information and for data

-   Support for unaligned data transfers

-   Burst transfers that require only a starting address

-   Separate read and write data channels

-   Support for multiple outstanding transactions and out-of-order completion

-   Easier timing closure

Digital circuits transmit information as binary digits (0 and 1). Efficient communication may require a group of signals, which together form an interface. The AXI4 protocol defines three types of interfaces.

-   AXI4 is a high-performance memory-mapped interface.

-   AXI4-Lite is a simplified version of AXI4 for memory-mapped transfers of small amounts of data.

-   AXI4-Stream is a non-memory-mapped interface for high-speed data streaming.

What does memory mapping mean? In a memory-mapped protocol, every read or write transaction issued by the master specifies an address. This address identifies the location in the system's memory space that the master wants to read from or write to.

AXI4 supports burst transfers and is primarily used for high-speed transfers that require an address, such as processor accesses to memory. AXI4-Lite supports single transfers to and from peripherals, typically for accessing registers in low-speed devices. AXI4-Stream works like a FIFO. The master and slave transfer a continuous stream of data directly, without specifying an address. Typical high-speed applications include video, high-speed ADC, PCIe, and DMA interfaces.

This chapter focuses on the AXI4 interface, which consists of five independent channels.

[]{#p254}

-   Read address

-   Read data

-   Write address

-   Write data

-   Write response

Each channel carries information in one direction. The address channels also carry control information describing the attributes of the transfer. For a write, the master sends data to the slave, and the slave completes the transaction by responding on the write response channel. For a read, data flows from the slave to the master. The following figure illustrates a read transaction using the read address and read data channels.

![Figure 19-1 Read transfer](<RK_7020_Vitis.assets/p254_img1.png>){#fig-19-1 width=92%}

The master first supplies the read address and control signals on the read address channel. The slave then returns the requested data on the read data channel. This example shows a four-beat read burst. The master supplies a single starting address, and the slave returns four consecutive data beats.

The write transaction shown below uses three channels. The master supplies the write address and control signals on the write address channel, then sends a burst of four data beats on the write data channel. After receiving the data, the slave returns a response on the write response channel.

![Figure 19-2 Write transfer](<RK_7020_Vitis.assets/p254_img2.png>){#fig-19-2 width=92%}

[]{#p255}

AXI signals fall into six groups. One group contains the global signals, and each of the five channels has its own signal group for write addresses, write data, write responses, read addresses, or read data. All tables in this chapter assume a 32-bit data bus, a 4-bit write strobe, and a 4-bit ID field.

### Global signals {.unnumbered .unlisted}

[Table 19-1 Global signals]{#tbl-19-1}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [ACLK], [Clock source], [Global clock signal],
  [ARESETn], [Reset source], [Global reset signal, active low],
)
```

### Write address channel signals {.unnumbered .unlisted}

[Table 19-2 Write address channel signals]{#tbl-19-2}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [AWID\[3:0\]], [Master], [Write address ID. This ID determines the ordering of certain transactions. It is usually set to 0.],
  [AWADDR\[31:0\]], [Master], [Write address of the first transfer in the burst],
  [AWLEN\[3:0\]], [Master], [Write burst length. This field determines the number of data beats in the burst.],
  [AWSIZE\[2:0\]], [Master], [Write transfer size. A value of $N$ specifies $2^N$ bytes per beat.],
  [AWBURST\[1:0\]], [Master], [Write burst type \ 00 = FIXED (fixed address) \ 01 = INCR (incrementing address) \ 10 = WRAP (wrapping address) \ INCR is the usual setting.],
  [AWLOCK\[1:0\]], [Master], [Lock type \ 0 = normal access (usual setting) \ 1 = exclusive access],
  [AWCACHE\[3:0\]], [Master], [Memory type. This field specifies the bufferable, cacheable, write-through, write-back, and allocation attributes of the transaction.],
  [AWPROT\[2:0\]], [Master], [Protection type],
  [AWVALID], [Master], [Write address valid. The master holds this signal high until AWREADY is high. \ 1 = address and control information valid \ 0 = address and control information invalid],
  [AWREADY], [Slave], [Write address ready. Indicates whether the slave can accept the address and control information. \ 1 = slave ready \ 0 = slave not ready],
)
```

### Write data channel signals {.unnumbered .unlisted}

[Table 19-3 Write data channel signals]{#tbl-19-3}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [WID\[3:0\]], [Master], [Write data ID. WID must match AWID.],
  [WDATA\[31:0\]], [Master], [Write data],
  [WSTRB\[3:0\]], [Master], [Write strobes. WSTRB\[n\] indicates whether the byte in WDATA\[(8\*n)+7:(8\*n)\] is valid.],
  [WLAST], [Master], [Marks the last data beat of the write burst],
  [WVALID], [Master], [Write data valid \ 1 = write data and strobes valid \ 0 = write data and strobes invalid],
  [WREADY], [Slave], [Write data ready. Indicates whether the slave can accept write data. \ 1 = slave ready \ 0 = slave not ready],
)
```

[]{#p256}

### Write response channel signals {.unnumbered .unlisted}

[Table 19-4 Write response channel signals]{#tbl-19-4}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [BID\[3:0\]], [Slave], [Write response ID. BID must match AWID.],
  [BRESP\[1:0\]], [Slave], [Write transaction status (OKAY, EXOKAY, SLVERR, or DECERR)],
  [BVALID], [Slave], [Write response valid. \ 1 = write response valid \ 0 = write response invalid],
  [BREADY], [Master], [Write response ready. Indicates whether the master can accept the response. \ 1 = master ready \ 0 = master not ready],
)
```

### Read address channel signals {.unnumbered .unlisted}

[Table 19-5 Read address channel signals]{#tbl-19-5}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [ARID\[3:0\]], [Master], [Read address ID],
  [ARADDR\[31:0\]], [Master], [Read address],
  [ARLEN\[3:0\]], [Master], [Read burst length],
  [ARSIZE\[2:0\]], [Master], [Read transfer size],
  [ARBURST\[1:0\]], [Master], [Read burst type],
  [ARLOCK\[1:0\]], [Master], [Lock type],
  [ARCACHE\[3:0\]], [Master], [Memory type],
  [ARPROT\[2:0\]], [Master], [Protection type],
  [ARVALID], [Master], [Read address valid. The master holds this signal high until ARREADY is high. \ 1 = address and control information valid \ 0 = address and control information invalid],
  [ARREADY], [Slave], [Read address ready. Indicates whether the slave can accept the read address and control information. \ 1 = slave ready \ 0 = slave not ready],
)
```

### Read data channel signals {.unnumbered .unlisted}

[Table 19-6 Read data channel signals]{#tbl-19-6}

```{=typst}
#table(columns: (1.2fr, 0.8fr, 3fr), align: center + horizon,
  table.header([*Signal*], [*Source*], [*Description*]),
  [RID\[3:0\]], [Slave], [Read ID],
  [RDATA\[31:0\]], [Slave], [Read data],
  [RRESP\[1:0\]], [Slave], [Read transfer status (OKAY, EXOKAY, SLVERR, or DECERR)],
  [RLAST], [Slave], [Marks the last data beat of the read burst],
  [RVALID], [Slave], [Read data valid \ 1 = read data and response valid \ 0 = read data and response invalid],
  [RREADY], [Master], [Read data ready. Indicates whether the master can accept read data. \ 1 = master ready \ 0 = master not ready],
)
```

[]{#p257}

To understand AXI bus timing, we begin with the timing diagram for a read transaction.

![Figure 19-3 AXI bus read timing](<RK_7020_Vitis.assets/p257_img1.png>){#fig-19-3 width=92%}

The master sends the read address (ARADDR) to the slave on the read address channel. The slave accepts the address when ARVALID and ARREADY are both high at a rising clock edge. The slave then returns data (RDATA) on the read data channel. The master accepts a data beat at each rising clock edge when RVALID and RREADY are both high. An asserted RLAST signal identifies the current RDATA value as the last beat of the burst.

The following diagram shows the timing of a write transaction.

![Figure 19-4 AXI bus write timing](<RK_7020_Vitis.assets/p257_img2.png>){#fig-19-4 width=92%}

The master sends the write address (AWADDR) to the slave on the write address channel. The slave accepts the address when AWVALID and AWREADY are both high at a rising clock edge. In this example, the master then sends write data (WDATA) on the write data channel. The slave accepts a data beat at each rising clock edge when WVALID and WREADY are both high. The master asserts WLAST to identify the current WDATA value as the last beat of the burst. Once the slave has received all the data, it returns a response such as OKAY on the BRESP signal of the write response channel to indicate that the write is complete.

Each AXI channel has a set of signals that carry information, plus one VALID signal and one READY signal. All five channels use the same VALID/READY handshake to transfer data and control information. The source asserts VALID to indicate that the data or control information is valid. The destination asserts READY to indicate that it can accept the information. A transfer occurs on a rising clock edge when both VALID and READY are high. The following diagrams illustrate the three possible timing relationships between VALID and READY.

[]{#p258}

![Figure 19-5 VALID goes high before READY](<RK_7020_Vitis.assets/p258_img1.png>){#fig-19-5 width=81%}

In this example, the transfer occurs at T3.

![Figure 19-6 READY goes high before VALID](<RK_7020_Vitis.assets/p258_img2.png>){#fig-19-6 width=92%}

In this example, the transfer occurs at T3.

![Figure 19-7 READY and VALID go high at the same time](<RK_7020_Vitis.assets/p258_img3.png>){#fig-19-7 width=92%}

In this example, the transfer occurs at T2.

In all three diagrams, ACLK is the clock signal. AXI requires all inputs to be sampled on the rising edge of ACLK. Outputs may change only after a rising edge of ACLK.

Once the source asserts VALID, it must keep VALID high until the handshake completes. This happens when both VALID and READY are high at a rising clock edge.

Each of the five AXI channels has its own VALID/READY handshake pair. The following figure shows the signal names for each pair.

[]{#p259}

![Figure 19-8 Handshake signal names of each channel](<RK_7020_Vitis.assets/p259_img1.png>){#fig-19-8 width=92%}

In the AXI protocol, the relationship between the address, read, write and write response channels is flexible. For example, write data can appear on the interface before the write address it is associated with. It is also possible for the write data and the write address to appear in the same cycle, but two relationships must be maintained:

1.  Read data must always follow the address that the data is associated with.

2.  A write response must always follow the last write transfer of the write transaction it is associated with.

In the AXI protocol there are dependencies between the channel handshake signals. The read transaction handshake dependencies are shown in the figure below (for a single arrow, the signal pointed to and the signal at the start of the arrow have no required order; for a double arrow, the signal pointed to must be asserted only after the signal at the start of the double arrow has been asserted):

![Figure 19-9 Read transaction handshake dependencies](<RK_7020_Vitis.assets/p259_img2.png>){#fig-19-9 width=92%}

The read transaction handshake dependencies follow these 2 points:

1.  The slave can give the ARREADY signal when ARVALID appears, or it can give the ARREADY signal first and then wait for the ARVALID signal.

2.  However, the slave must wait until both ARVALID and ARREADY are valid before it gives the RVALID signal and starts the data transfer.

[]{#p260}

The write transaction handshake dependencies are shown in the figure below (for a single arrow, the signal pointed to and the signal at the start of the arrow have no required order, and for a double arrow, the signal pointed to must be asserted only after the signal at the start of the double arrow has been asserted):

![Figure 19-10 Write transaction handshake dependencies](<RK_7020_Vitis.assets/p260_img1.png>){#fig-19-10 width=92%}

The write transaction handshake dependencies follow these 6 points:

1.  The master does not have to wait for the slave to give AWREADY or WREADY first before it gives the signal AWVALID or WVLAID (sic: WVALID).

2.  The slave can wait until AWVALID is valid, or WVALID is valid, or both are valid, before it gives the AWREADY signal.

3.  The slave can give the AWREADY signal before AWVALID is valid, or WVALID is valid, or both are valid.

4.  The slave can wait until AWVALID or WVALID is valid, or both signals are valid, before it gives the WREADY signal.

5.  The slave can give the WREADY signal before AWVALID or WVALID is valid, or both signals are valid

6.  The slave must give the BVALID signal only after WVALID and WREADY are valid

That is all for the AXI4 protocol. As for AXI\_LITE, its timing is similar to that of AXI4, except that only one data item is transferred each time; the timing of AXI4-Stream is also similar to AXI4, except that AXI4-Stream is oriented to data-stream transfers, so what it omits is the AXI4 address channel.

## 19.2 Experiment Task {#ch19-s2}

The experiment task of this chapter is to create a custom IP core with an AXI4 interface on the PL side and to perform a read/write test on the PS-side DDR3 through the AXI\_HP interface; the size of the memory read and written is 4K bytes.

## 19.3 Creating the Vivado Project {#ch19-s3}

From the experiment task we know that in this experiment a custom IP core with an AXI4 interface is created on the PL side to give the PL read/write access to the PS-side DDR, so an IP core with an AXI4 interface has to be created with the Vivado software. This IP implements a simple read/write test over the AXI4 interface and brings out ports for three signals, which serve as the read start signal, the read/write done signal and the read/write error flag. The read/write start signal can be connected to the key KEY of the development board as the start signal for reading and writing, and the read/write done and read/write error flags are connected to two LEDs to indicate the read/write status. Note that because a key bounces when it is pressed, this experiment also needs to debounce the key.

For the custom AXI4-interface IP core to communicate with the PS-side HP interface, it first has to be connected through an AXI interconnect IP. In addition, this experiment prints related information over the USB UART, so a UART peripheral has to be added on the PS side. From this, the system block diagram of this experiment is drawn as shown in the figure below.

[]{#p261}

![Figure 19-11 System block diagram](<RK_7020_Vitis.assets/p261_img1.png>){#fig-19-11 width=92%}

In the figure above, DDR3 Test is the custom IP core. Because the HP interface is a slave interface as far as the PS is concerned, the AXI4-interface IP core we create uses a Master port; this port goes through the AXI Smart connect module and is finally connected to the S\_AXI\_HP0 port on the PS side. The input key controls the DDR3 Test module to perform a read/write test on the PS DDR3, and after the read/write test ends, two PL LEDs indicate read/write done and read/write error respectively. Note that the DDR3 Test module uses the rising edge of its input signal as the trigger for the DDR3 read/write test, so the input key signal has to be debounced; otherwise read/write errors may result.

1.  First create a Vivado project named "PS\_PL\_BRAM", then create a Block Design (system.bd) and add the ZYNQ7 Processing System module. Next import the TCL file saved in the "PS and PL data exchange experiment based on BRAM"; after the project has been restored, remove the GP Master AXI Interface.

    Because this experiment uses the HP interface of the PS, click the "PS-PL Configuration" tab on the left of the ZYNQ7 processing system configuration window, and then in the right-hand pane tick "S AXI HP0 interface" under "HP Slave AXI Interface", as shown in the figure below:

    ![Figure 19-12 PS–PL configuration for the HP0 interface](<RK_7020_Vitis.assets/p261_img2.png>){#fig-19-12 width=92%}

    Finally click "OK" in the lower right corner, and the ZYNQ processing system for this experiment is configured. After the ZYNQ7 PS has been configured, its interfaces are as shown in the figure below:

    []{#p262}

    ![Figure 19-13 ZYNQ 7 module](<RK_7020_Vitis.assets/p262_img1.png>){#fig-19-13 width=80%}

    In the figure above, S\_AXI\_HP0 is the AXI high-performance interface of the PS side. It is a slave interface connected to the memory interconnect inside the PS and is used by the PL to access the storage devices inside the PS, including the OCM and the DDR.

2.  Before this IP is added, a custom IP core with an AXI4 Master port has to be defined first and added to the IP library of the project. "Custom IP Core - Breathing LED Experiment" described how to define an IP core with an AXI4-Lite Slave interface; in this experiment the IP is defined in the same way, except that this time the AXI4 Master interface has to be selected.

    Next set the name of the IP core to "axi4\_rw\_test", change the IP location to the "ip\_repo" folder under the current project path, and finally click "Next", as shown in the figure below:

    ![Figure 19-14 Setting the IP name and location](<RK_7020_Vitis.assets/p262_img2.png>){#fig-19-14 width=92%}

3.  In the "Add Interfaces" page, change the interface name to "M\_AXI" (sic: Figure 19-15 shows M00\_AXI), select the interface type "Full", the interface mode "Master" and the data width "32", as shown in the figure below:

    ![Figure 19-15 Custom IP core interface configuration](<RK_7020_Vitis.assets/p262_img3.png>){#fig-19-15 width=92%}

    []{#p263}

    The interface configuration of the IP core in the figure above differs from "Custom IP Core - Breathing LED Experiment": here the newly created IP core acts as the master (Master), and in addition the interface type used has become AXI4-Full instead of AXI4-Lite.

4.  Next, in the figure below select "Edit IP" and finally click "Finish", as shown in the figure below:

    ![Figure 19-16 Creating the peripheral](<RK_7020_Vitis.assets/p263_img1.png>){#fig-19-16 width=92%}

5.  After you click "Finish" in the figure above, a new Vivado project named "edit\_axi4\_rw\_test\_v1\_0" opens automatically, as shown in the figure below. In this project the created IP core, axi4\_rw\_test, can be edited.

    ![Figure 19-17 Edit IP project](<RK_7020_Vitis.assets/p263_img2.png>){#fig-19-17 width=92%}

    The AXI4 interface has five independent channels in all, and each channel has from a few to more than a dozen signals, so implementing such an interface yourself is fairly complex. But don't worry: when we created the IP with the AXI4 interface in [Figure 19-15](#fig-19-15), the IP packaging tool provided by Vivado already implemented such an interface automatically and provided an example program.

    In [Figure 19-17](#fig-19-17), the file in the red box implements the read/write test module under the AXI4 protocol; without any modification to the code at all, it provides the read/write test function for the DDR. Although the code of this module looks long (more than 900 lines), most of it is comments, which are very detailed. By reading the code and the comments you can learn how an AXI4 protocol master is implemented.

6.  After looking at the IP core source code indicated by the red box in Figure 19-17, no further changes to the IP are needed; simply close the project named edit\_axi4\_rw\_tes\_v1\_0 (sic: edit\_axi4\_rw\_test\_v1\_0). In the end, the IP core we created writes 1024 data items in succession through the AXI4 Master port into the 4K storage space specified on the Slave side; the values written count up from 1 to 1024, and each data item takes 32 bits.

    After the IP core has been created, the IP-related files can be found in the ip\_repo folder under the project directory, as shown in the figure below:

    []{#p264}

    ![Figure 19-18 Files related to the IP core](<RK_7020_Vitis.assets/p264_img1.png>){#fig-19-18 width=92%}

7.  Return to the pl\_rw\_ddr project window and click "IP Catalog" in the "Flow Navigator" column on the left; then in the IP catalog on the right you can see the IP core we created earlier, axi4\_rw\_test. This IP has already been added automatically to the IP library of the current project.

    ![Figure 19-19 IP catalog](<RK_7020_Vitis.assets/p264_img2.png>){#fig-19-19 width=92%}

8.  Next, in the BD design window add the custom IP core axi4\_rw\_test to the design. After it has been added, it looks as shown in the figure below:

    ![Figure 19-20 Adding the axi4\_rw\_test IP core](<RK_7020_Vitis.assets/p264_img3.png>){#fig-19-20 width=56%}

    In [Figure 19-20](#fig-19-20), M00\_AXI is a master interface of the AXI-Full type, and through this interface we will read and write the PS-side DDR3. After detecting a rising edge on the m00\_axi\_init\_axi\_txn port, the axi4\_rw\_test IP core starts the read/write process and compares the data read out with the data written; after the comparison has finished, m00\_axi\_txn\_done outputs a high level. In addition, after the comparison has finished, the m00\_axi\_error signal indicates whether an error occurred in the whole process. If an error occurs during reading or writing, or the comparison finds that the data read out does not match the data written, m00\_axi\_error goes high.

9.  After the custom IP core has been added, double-click the IP core to configure it and change the value of the variable C M AXI TARGET SLAVE BASE ADDR (sic: C M00 AXI TARGET SLAVE BASE ADDR in Figure 19-21) to 0x1000\_0000. This address lies in the address space of the DDR3 memory and is the start address of the read and write operations of the axi4\_rw\_test IP core. The storage space below this address is reserved for running the software program on the PS.

    []{#p265}

    ![Figure 19-21 Configuring the axi4\_rw\_test IP core](<RK_7020_Vitis.assets/p265_img1.png>){#fig-19-21 width=92%}

10. Next, a Utility Vector Logic IP core also has to be added. Configure it as a NOT gate with a width of 1, to be used as an inverter, as shown in the figure below:

    ![Figure 19-22 Utility Vector Logic IP core settings](<RK_7020_Vitis.assets/p265_img2.png>){#fig-19-22 width=92%}

    This is because a key on the PL side is used as the start signal of the axi4\_rw\_test IP core, and the keys on the development board are low when pressed, so an inverter has to be added to change this into a high output when the key is pressed.

11. Next, add a key debounce module to eliminate key bounce. To do this, add the key debounce module (key\_debounce.v) to the project and then add it to the block design.

    To add the key\_debounce.v module to the project, right-click system (system.bd) under Design Sources and select "Add Sources...", as shown in the figure below.

    []{#p266}

    ![Figure 19-23 Adding a source file](<RK_7020_Vitis.assets/p266_img1.png>){#fig-19-23 width=69%}

    The file just added can now be seen under Design Sources, as shown in the figure below.

    []{#p267}

    ![Figure 19-24 Window after the file has been added](<RK_7020_Vitis.assets/p267_img1.png>){#fig-19-24 width=62%}

12. Next, right-click an empty area of the BD window and select "Add Module...", as shown in the figure below.

    ![Figure 19-25 Clicking "Add Module"](<RK_7020_Vitis.assets/p267_img2.png>){#fig-19-25 width=77%}

    The .v files added to the project are then listed; add key\_debounce.v, as shown in the figure below.

    ![Figure 19-26 Adding "key\_debounce.v" to the BD](<RK_7020_Vitis.assets/p267_img3.png>){#fig-19-26 width=51%}

    []{#p268}

    After it has been added, it looks as shown in the figure below.

    ![Figure 19-27 Debounce module successfully added to the BD window](<RK_7020_Vitis.assets/p268_img1.png>){#fig-19-27 width=44%}

13. After the IP cores have been added, use the automatic connection function of the tool to wire up the design, as shown in the figure below.

    ![Figure 19-28 Automatic connection](<RK_7020_Vitis.assets/p268_img2.png>){#fig-19-28 width=92%}

    In the figure above, the M\_AXI (sic: M00\_AXI in Figure 19-28) of the axi4\_rw\_test IP core is the master interface and S\_AXI\_HP0 of the ZYNQ PS is the slave interface, with the AXI Interconnect IP in between. It connects the AXI memory-mapped master device to the memory-mapped slave device.

14. The above is the automatic wiring of the Vivado software; next the connections between the key, the debounce module, the inverter and the axi4\_rw\_test IP core still have to be made by hand. After the connections are complete, right-click an empty area of the Diagram window and select "Regenerate Layout" to re-lay out the design. The window after the re-layout is shown in the figure below:

    ![Figure 19-29 Design window after the re-layout](<RK_7020_Vitis.assets/p268_img3.png>){#fig-19-29 width=92%}

15. Next, in the Source window right-click the Block Design file "system.bd" and run "Generate Output Products" and "Create HDL Wrapper" in turn. Then, in the I/O Ports window, assign pins to key\_init and the other ports, as shown in the figure below:

    ![Figure 19-30 Pin assignment](<RK_7020_Vitis.assets/p268_img4.png>){#fig-19-30 width=92%}

    []{#p269}

    In [Figure 19-30](#fig-19-30), `key_init` is assigned to W18, which connects to PL_KEY1. Connect `error_flag` to PL_LED1 and `compare_done` to PL_LED2. Press Ctrl+S to save the pin constraints.

    Finally, in the Flow Navigator on the left, find PROGRAM AND DEBUG and click "Generate Bitstream" under it to synthesize and implement the design and generate the Bitstream file.

## 19.4 Creating the Vitis Project {#ch19-s4}

In Vitis, create an empty application project named "pl\_rw\_ddr". Then create a source file "main.c" for the application project, and enter the code of this experiment into the new main.c file.

From the experiment task we know that in this experiment the read and write operations on the DDR3 are initiated by the PL side and do not need the PS processor. The PS side is only responsible for reading the data out of the DDR3 to verify whether the data written by the PL side is correct. Therefore, when the PS side reads the DDR data, the read address it sets is the same as the address written by the PL side, i.e. C MAXI TARGET SLAVE BASE ADDR (sic: C M00 AXI TARGET SLAVE BASE ADDR in Figure 19-21) defined by the axi4\_rw\_test IP core parameter, equal to 0x1000\_0000. The range of addresses read is likewise the same as the range of addresses written by the PL side; it is determined by the parameter C\_MASTER\_LENGTH in the code of the axi4\_rw\_test\_v1\_0\_M\_AXI module inside the custom IP core. The value of this parameter is 12, and 2^12 corresponds to 4K. (The corresponding DDR storage space accessed is 4KB; DDR memory addresses are in units of bytes.)

```c
#include "stdio.h"
#include "xil_cache.h"
#include "xil_printf.h"
#include "xil_io.h"

int main()
{
    int i;
    char c;

    Xil_DCacheDisable();
    printf("AXI4 PL DDR TEST!\n\r");
    while(1)
    {
        scanf("%c",&c);
        if(c == 'c'){
            printf("start\r\n");
            for(i=0;i<4096;i=i+4)
            {
                printf("%d is %d\n",i,(int)(Xil_In32(0x10000000+i)));
            }
        }
    }
    return 0;
}
```

[]{#p270}

As you can see, our software program is very simple. In lines 14 to 22 of the code, a while(1) infinite loop continuously checks the character entered by the user. When the character "c" is entered, the program uses a for loop to start reading the data in the DDR3 memory from address 0x1000\_0000; the size of the storage space read is 4KB. Note that the variable i is incremented by 4 each time. This is because we call the function Xil\_In32( ) to read the memory data, reading 32 bits each time, while memory addresses are in units of bytes (1 byte == 8 bit), so after each operation the address has to be incremented by 4.

As you can see, the memory address read in the software is the same as the address written by the axi4\_rw\_test IP core in the hardware design. We print the data read by the software over the serial port and compare it with the data written by the axi4\_rw\_test IP core; this verifies whether our read and write operations on the DDR through the AXI4 interface were successful.

In addition, in line 11 of the code, the function Xil\_DCacheDisable() is called to disable the data cache (Data Cache) so that data is not read from the cache. This is because when the same address is read, what is read out may be data cached in the Data Cache rather than the real data in the DDR.

After the program has been written, press the shortcut Ctrl + S to save the main.c file, and the tool compiles it automatically. After compilation, the message "Build Finished" appears in the console (Console), and the generated elf file can be seen in the Binaries directory of the application project.

## 19.5 Download and Verification {#ch19-s5}

1.  First connect the downloader to the JTAG interface on the development board and connect the other end of the downloader to the computer. After the program has been compiled, connect the power supply of the development board to power it, open the serial terminal software, and then download the program into the ZYNQ. After the download is complete, the information printed in the serial terminal software is as shown in the figure below:

    ![Figure 19-31 Program running after power-on](<RK_7020_Vitis.assets/p270_img1.png>){#fig-19-31 width=92%}

2.  Then enter the character "c" in the terminal and click "Send" to send it. The program prints the data read out of the DDR3, as shown in the figure below:

    ```{=typst}
    #block(breakable: false, width: 100%)[
    #set align(center)
    ```

    []{#p271}

    ![](<RK_7020_Vitis.assets/p271_img1.png>){width=92%}

    ![Figure 19-32 Data read from the DDR3 the first time](<RK_7020_Vitis.assets/p271_img2.png>){#fig-19-32 width=79%}

    ```{=typst}
    ]
    ```

    As shown in the figure above, the serial port prints 1024 data items of the DDR3 storage space starting from address 0x1000\_0000, each data item taking 4 bytes. The figure shows that after the development board is powered on, and before any write operation has been performed on this address space, the data in the DDR3 is random.

3.  Press key PL\_KEY 1 on the carrier board of the development board and then release it; this starts the read and write operations of the axi4\_rw\_test IP core on the DDR3. PL\_LED 2 on the carrier board then lights up, indicating that the read and write operations are complete, as shown in the figure below:

    []{#p272}

    ![Figure 19-33 Photo of the development board](<RK_7020_Vitis.assets/p272_img1.jpg>){#fig-19-33 width=88%}

    In the figure above, if PL\_LED 1 on the left also lights up, an error occurred during the read and write operations on the DDR3. However, there is more than one reason why this error indicator may light up: analysis of the source code of the axi4\_rw\_test IP core shows that a write response error, a read response error, or a mismatch between the data read out and the data written during the AXI4 communication all cause the error indicator to light up.

4.  Enter the character "c" again in the terminal window and send it; the program again prints the data read out of the DDR3, as shown in the figure below:

    ```{=typst}
    #block(breakable: false, width: 100%)[
    #set align(center)
    ```

    []{#p273}

    ![](<RK_7020_Vitis.assets/p273_img1.png>){width=92%}

    ![Figure 19-34 Data read from the DDR3 the second time](<RK_7020_Vitis.assets/p273_img2.png>){#fig-19-34 width=90%}

    ```{=typst}
    ]
    ```

    The figure above shows that the data read by the PS-side software from the specified 4KB storage space in the DDR3 are 1 to 1024 in sequence, the same as the data written by the axi4\_rw\_test IP core, which shows that the download verification of this experiment on the development board was successful.

[]{#p274}

## 19.6 Chapter Summary {#ch19-s6}

In most ZYNQ use cases the PL side needs to store large amounts of data, and at such times the data can only be stored in DDR3. In most ZYNQ-series designs the DDR3 sits on the PS side and cannot be accessed directly by the PL, so a custom IP core with an AXI4 interface can be created on the PL side and the DDR accessed through the HP interface of the PS.

For use cases in which the PL side accesses the PS DDR, besides a custom IP core with an AXI4 interface, the Vivado software also provides a rich set of other IP cores for us to use, such as AXI DMA and AXI VDMA. It is worth noting that accessing the DDR by creating a custom IP core with an AXI4 interface, as in this chapter, requires an understanding of the AXI4 interface and protocol, and then modifying the code to suit different use cases, which is more cumbersome to use; the advantages of this approach, however, are greater flexibility and lower resource usage. When you complete projects on your own later on, you need to choose a suitable design scheme according to the actual requirements.

[]{#p275}

# Chapter 20. Packaging an IP Core and Defining an Interface {#ch20}

In previous experiments, we built block designs quickly by combining IP cores. Vivado lets us package our own modules as well as use cores from the IP catalog. In this experiment we will package a module written in HDL as an IP core and define a new interface type.

## 20.1 Introduction {#ch20-s1}

The Vivado IP Catalog includes many cores from Xilinx and third-party vendors, as shown in [Figure 20-1](#fig-20-1). These cores implement a wide range of functions and can speed up development considerably. You can also create or package your own IP cores and add them to the catalog for reuse across designs or for sharing with your team.

![Figure 20-1 Vivado IP Catalog](<RK_7020_Vitis.assets/p275_img1.jpg>){#fig-20-1 width=58%}

In a block design, connect interfaces of the same type on different IP cores. Each core exchanges signals with other modules through these interfaces. Vivado provides a library of interface definitions, as shown in [Figure 20-2](#fig-20-2).

[]{#p276}

![Figure 20-2 Vivado interface catalog](<RK_7020_Vitis.assets/p276_img1.png>){#fig-20-2 width=92%}

An IP interface consists of one or more ports. Different signals require different types of interface. A clock, for instance, travels over a single signal line, so its interface has just one port. A video signal requires separate connections for pixel data, horizontal synchronization, vertical synchronization and other signals. Its interface therefore has multiple ports, each with its own connection.

The AXI GPIO core in [Figure 20-3](#fig-20-3) has four interfaces. The red arrows point to plus signs that identify the two multiport interfaces. Each of the other two interfaces has a single port.

![Figure 20-3 AXI GPIO IP core](<RK_7020_Vitis.assets/p276_img2.png>){#fig-20-3 width=54%}

When creating custom IP, you can group related ports into a single interface to simplify connections between cores. If the required interface type is missing from the Vivado catalog, you can define it yourself.

[]{#p277}

## 20.2 Objective {#ch20-s2}

Package the RGB2DVI module from the HDMI color bar display experiment as an IP core.

## 20.3 Creating the Vivado Project {#ch20-s3}

### 20.3.1 Preparing the IP Directory {#ch20-s3-1}

1.  Create a folder named `DVI_TX` under your Vivado projects directory to hold the IP. You may also choose a different location. Use only English letters, digits and underscores in directory names. Avoid Chinese characters, spaces and special characters.

    Create two subfolders inside `DVI_TX`. Use `ip` for the packaged IP and `interface` for the interface definition.

    ![Figure 20-4 Directories for the IP core and interface definition](<RK_7020_Vitis.assets/p277_img1.png>){#fig-20-4 width=92%}

2.  Create a folder named `src` under `ip`. Copy the four RGB2DVI source files from the HDMI color bar display experiment into `src`.

    ![Figure 20-5 Module source files for IP packaging](<RK_7020_Vitis.assets/p277_img2.png>){#fig-20-5 width=92%}

    For convenience, the source files are also provided in the `Source` folder under `PL`.

    ![Figure 20-6 Source files from the HDMI color bar display experiment](<RK_7020_Vitis.assets/p277_img3.png>){#fig-20-6 width=92%}

[]{#p278}

### 20.3.2 Creating the Vivado Project {#ch20-s3-2}

With the directories and source files in place, create a Vivado project to manage the IP.

1.  Start Vivado. Under Tasks, select “Manage IP” and click “New IP Location”.

    ![Figure 20-7 Creating an IP location](<RK_7020_Vitis.assets/p278_img1.png>){#fig-20-7 width=92%}

2.  Click “Next”. Leave “Part” at its default value. You will specify the device again in the project that uses the IP. Set “IP location” to the project directory and click “Finish”.

    ![Figure 20-8 Specifying the IP management project directory](<RK_7020_Vitis.assets/p278_img2.png>){#fig-20-8 width=92%}

    “IP location” here specifies where Vivado will store its project. The IP source directory `DVI_TX` created earlier is independent of this setting.

3.  When you click “Finish”, Vivado creates a project named “Manage IP”.

    ![Figure 20-9 Manage IP project](<RK_7020_Vitis.assets/p278_img3.png>){#fig-20-9 width=92%}

4.  Open the Tools menu and select “Create and Package New IP”.

    ![Figure 20-10 Creating and packaging IP](<RK_7020_Vitis.assets/p278_img4.png>){#fig-20-10 width=92%}

5.  Click “Next” to advance to the packaging options.

    []{#p279}

    Select “Package a specified directory” and click “Next”.

    ![Figure 20-11 Selecting the option to package a directory](<RK_7020_Vitis.assets/p279_img1.png>){#fig-20-11 width=92%}

6.  Select the `ip` directory under `DVI_TX`. It contains the `src` subdirectory with the source files for the core. Click “Next”.

    ![Figure 20-12 Selecting the directory containing the source files](<RK_7020_Vitis.assets/p279_img2.png>){#fig-20-12 width=92%}

7.  Vivado indicates that it will open a new project for editing the IP. Accept the automatically generated project name and path and click “Next”.

    []{#p280}

    ![Figure 20-13 Packaging project name](<RK_7020_Vitis.assets/p280_img1.png>){#fig-20-13 width=92%}

8.  Click “Finish”.

    ![Figure 20-14 Creating the new IP](<RK_7020_Vitis.assets/p280_img2.png>){#fig-20-14 width=92%}

9.  Vivado opens the new project for editing the IP.

    []{#p281}

    ![Figure 20-15 IP editing project](<RK_7020_Vitis.assets/p281_img1.png>){#fig-20-15 width=92%}

    The Sources pane lists the files to package. The hierarchy icon next to `serializer_10_to_1` indicates that Vivado has identified it as the top-level module. The actual top-level module is `dvi_transmitter_top`. Right-click it and select “Set as Top”.

    ![Figure 20-16 Setting the top-level module](<RK_7020_Vitis.assets/p281_img2.png>){#fig-20-16 width=78%}

10. After setting the top-level module, configure the IP on the Package IP tab. If the tab is hidden, click “Edit Packaged IP” in the Flow Navigator.

    []{#p282}

    Under Packaging Steps on the left, click “Identification”. Edit the fields indicated by the arrows on the right, including Vendor, Name, Display name and Description. The figure below shows the updated information.

    ![Figure 20-17 IP identification](<RK_7020_Vitis.assets/p282_img1.png>){#fig-20-17 width=92%}

    The red box at the bottom shows the IP root directory, `DVI_TX/ip`.

11. Under Packaging Steps, click “Compatibility”. Configure device support in the pane on the right.

    ![Figure 20-18 IP compatibility](<RK_7020_Vitis.assets/p282_img2.png>){#fig-20-18 width=92%}

    Compatibility determines which devices can use the packaged core. RGB2DVI uses device primitives that depend on the underlying hardware architecture, limiting the range of supported Xilinx devices. The PL in the ZYNQ-7020 uses the Artix-7 architecture. Keep only the `artix7` and `zynq` families. Select all other families and click the minus sign indicated in [Figure 20-18](#fig-20-18). The resulting settings are shown below.

    []{#p283}

    ![Figure 20-19 Device families supported by the IP](<RK_7020_Vitis.assets/p283_img1.png>){#fig-20-19 width=92%}

12. Under Packaging Steps, click “File Groups”.

    ![Figure 20-20 IP file groups](<RK_7020_Vitis.assets/p283_img2.png>){#fig-20-20 width=92%}

    File Groups lists the IP source files. Since we changed the top-level module, click the control indicated by the arrow to merge the change into the file groups.

13. To configure parameters, click “Customization Parameters” under Packaging Steps.

    ![Figure 20-21 IP customization parameters](<RK_7020_Vitis.assets/p283_img3.png>){#fig-20-21 width=92%}

14. To configure the ports and interfaces, click “Ports and Interfaces” under Packaging Steps.

    []{#p284}

    ![Figure 20-22 IP ports and interfaces](<RK_7020_Vitis.assets/p284_img1.png>){#fig-20-22 width=92%}

    This view lists all input and output ports of the top-level module. Vivado has inferred several interfaces, including `reset_n`. Check the inferred interfaces against the port definitions and correct any errors.

    Vivado has incorrectly identified `tmds_clk_n` and `tmds_clk_p` as two separate clock interfaces. Remove both interfaces as shown below.

    ![Figure 20-23 Removing incorrectly inferred interfaces](<RK_7020_Vitis.assets/p284_img2.png>){#fig-20-23 width=92%}

15. The figure below shows Ports and Interfaces after removing the two clock interfaces.

    []{#p285}

    ![Figure 20-24 Remaining ports and interfaces](<RK_7020_Vitis.assets/p285_img1.png>){#fig-20-24 width=92%}

    The red boxes group the ports by interface type. The four types are reset, clock, video and TMDS. Vivado created the reset interface when it detected `reset_n`. Add the other three types manually. The TMDS connection carries only three data channels and one clock channel, so leave `tmds_oen` as a separate port on the core.

16. Add the clock interfaces first. Each carries one clock signal, so create separate interfaces for `pclk` and `pclk_x5`.

    Right-click `pclk` and select “Add Bus Interface”.

    ![Figure 20-25 Adding a bus interface](<RK_7020_Vitis.assets/p285_img2.png>){#fig-20-25 width=92%}

    In the dialog box, open the General tab to specify the interface type. The default is `aximm_rtl`.

    []{#p286}

    ![Figure 20-26 Adding an interface](<RK_7020_Vitis.assets/p286_img1.png>){#fig-20-26 width=92%}

17. Click the button indicated by the arrow above. In the interface selection dialog, click the magnifying glass to search.

    ![Figure 20-27 Selecting the interface type](<RK_7020_Vitis.assets/p286_img2.png>){#fig-20-27 width=92%}

    Enter `clock` in the search field. Select `clock_rtl` from the results. The description on the right identifies it as the Xilinx clock signal interface. Click “OK”.

18. Back on the General tab, name the clock interface `pclk` and set the mode to “Slave”.

    []{#p287}

    ![Figure 20-28 Naming the clock interface](<RK_7020_Vitis.assets/p287_img1.png>){#fig-20-28 width=92%}

    In Slave mode the clock is an input. In Master mode it is an output. Both clocks on the RGB2DVI module are inputs, so use Slave mode for both.

19. Open Port Mapping to map the logical ports of the interface to the physical ports of the core.

    ![Figure 20-29 IP port mapping](<RK_7020_Vitis.assets/p287_img2.png>){#fig-20-29 width=92%}

    “Interface’s Logical Ports” on the left lists the ports defined by the interface. A clock interface has only one logical port, `CLK`.

    []{#p288}

    “IP’s Physical Ports” on the right lists all inputs and outputs of the top-level module. Mapping each physical port to a logical port specifies the type of signal it carries.

    Select `CLK` on the left and `pclk` on the right, as indicated by the circles above. Click “Map Ports” where the arrow points. The resulting mapping appears under Mapped Ports Summary.

    Click “OK” in the lower right to finish adding the clock interface.

    ![Figure 20-30 Adding the `pclk` clock interface](<RK_7020_Vitis.assets/p288_img1.png>){#fig-20-30 width=92%}

    The arrow points to the new interface named `pclk`. Its only port is the top-level input `pclk`.

    Repeat the same steps for the second input clock. Name its interface `pclk_x5` and map it to the corresponding port.

    ![Figure 20-31 Adding the `pclk_x5` clock interface](<RK_7020_Vitis.assets/p288_img2.png>){#fig-20-31 width=92%}

20. Now group the four ports marked with red arrows above into a video interface. Right-click any of them and select “Add Bus Interface”.

    On the General tab, click the button to the right of “Interface Definition” to choose the interface type.

    Search for `video` and select `vid_io_rtl`.

    []{#p289}

    ![Figure 20-32 Selecting the video interface](<RK_7020_Vitis.assets/p289_img1.png>){#fig-20-32 width=92%}

21. Click “OK” in the lower right of [Figure 20-32](#fig-20-32) to return to the General tab. Name the interface `Video_In` and set the mode to “Slave” for video input.

    ![Figure 20-33 Configuring the video interface](<RK_7020_Vitis.assets/p289_img2.png>){#fig-20-33 width=92%}

22. []{#p290}On the Port Mapping tab, map the ports as shown below.

    ![Figure 20-34 Video port mapping](<RK_7020_Vitis.assets/p290_img1.png>){#fig-20-34 width=92%}

    The video interface defines seven ports. We use four of them. `DATA` carries pixel data, `ACTIVE_VIDEO` indicates valid video, and `HSYNC` and `VSYNC` carry the horizontal and vertical synchronization signals, respectively.

    Click “OK” in the lower right to finish adding the video interface. The IP interface list now looks as follows.

    ![Figure 20-35 Adding the `Video_In` interface](<RK_7020_Vitis.assets/p290_img2.png>){#fig-20-35 width=92%}

    With the clock and video interfaces in place, group the four ports indicated above into a TMDS interface.

    The Vivado catalog lacks a TMDS interface definition, so first create one.

23. In the current project, open the Tools menu and select “Create Interface Definition”.

    []{#p291}

    ![Figure 20-36 Creating an interface definition](<RK_7020_Vitis.assets/p291_img1.png>){#fig-20-36 width=92%}

    Select “Create new interface definition” and fill in the Vendor, Name and Location fields as shown below.

    ![Figure 20-37 Interface definition settings](<RK_7020_Vitis.assets/p291_img2.png>){#fig-20-37 width=81%}

    Set Name to `TMDS` and Location to the `interface` folder created for the IP. Click “OK”.

24. Vivado automatically opens the TMDS interface editor with the information you entered.

    ![Figure 20-38 Adding ports to the TMDS interface](<RK_7020_Vitis.assets/p291_img3.png>){#fig-20-38 width=92%}

25. []{#p292}Under Ports, click the plus sign indicated by the arrow above to open the following dialog.

    ![Figure 20-39 Port settings](<RK_7020_Vitis.assets/p292_img1.png>){#fig-20-39 width=80%}

    Name the first port `tmds_clk_p` and set Default Value to 0. Configure its properties for both Master and Slave modes. Set Width to 1 bit in both modes. Set the direction to `out` in Master mode and `in` in Slave mode.

    Under Type, select “Clock” to indicate that this port carries a clock signal. Click “OK” in the lower right.

    The TMDS interface editor now shows the new port.

    ![Figure 20-40 Adding the `tmds_clk_p` port](<RK_7020_Vitis.assets/p292_img2.png>){#fig-20-40 width=92%}

    Add `tmds_clk_n` in the same way.

26. Next, add `tmds_data_p` using the settings shown below.

    []{#p293}

    ![Figure 20-41 Configuring the `tmds_data_p` port](<RK_7020_Vitis.assets/p293_img1.png>){#fig-20-41 width=82%}

27. Once you have added all the ports, the TMDS interface definition should look as follows.

    ![Figure 20-42 TMDS interface definition](<RK_7020_Vitis.assets/p293_img2.png>){#fig-20-42 width=92%}

    This completes the TMDS interface. Click “Save” in the lower right.

28. Check the generated interface definition files in the interface directory you created earlier (referred to as `DVI/Interface` in the original).

    []{#p294}

    ![Figure 20-43 TMDS interface definition files](<RK_7020_Vitis.assets/p294_img1.png>){#fig-20-43 width=92%}

29. To add the TMDS interface to the core, right-click one of the ports indicated in [Figure 20-24](#fig-20-24), select “Add Bus Interface” and search for `TMDS` in the interface selection dialog.

    ![Figure 20-44 Adding the TMDS interface](<RK_7020_Vitis.assets/p294_img2.png>){#fig-20-44 width=92%}

    The `TMDS_rtl` interface belongs to the User library, which holds custom interfaces. It appears in the search results only after you create its definition. Select it and click “OK” in the lower right.

30. On the General tab, configure the TMDS interface as shown below.

    ![Figure 20-45 Configuring the TMDS interface](<RK_7020_Vitis.assets/p294_img3.png>){#fig-20-45 width=92%}

31. Open Port Mapping and map the interface ports as shown below.

    []{#p295}

    ![Figure 20-46 TMDS port mapping](<RK_7020_Vitis.assets/p295_img1.png>){#fig-20-46 width=92%}

    The core now has all five interfaces, as shown below. These are `Video_In`, `TMDS`, `reset_n`, `pclk` and `pclk_x5`. Vivado created `reset_n` automatically when it detected the reset port. We defined `TMDS` ourselves.

    The arrow marks `tmds_oen`, which remains a standalone port without a separate interface definition. Ports can stand alone whenever appropriate. Grouping related ports into interfaces simply makes it easier to wire cores together.

    []{#p296}

    ![Figure 20-47 Interfaces on the IP core](<RK_7020_Vitis.assets/p296_img1.png>){#fig-20-47 width=92%}

32. You can edit existing interfaces as well as add or remove them. Right-click the `reset_n` reset interface and select “Edit Interface”.

    ![Figure 20-48 Editing an interface](<RK_7020_Vitis.assets/p296_img2.png>){#fig-20-48 width=92%}

33. Open the Parameters tab to add interface parameters.

    ![Figure 20-49 Adding a parameter](<RK_7020_Vitis.assets/p296_img3.png>){#fig-20-49 width=92%}

34. Select `POLARITY` on the left and click the circled arrow to add it to the IP parameter list on the right.

    []{#p297}

    ![Figure 20-50 Setting the parameter value](<RK_7020_Vitis.assets/p297_img1.png>){#fig-20-50 width=92%}

    Set Value for `POLARITY` to `ACTIVE_LOW`. This indicates that the reset input is asserted when low. The setting must match the reset polarity in the HDL implementation. Click “OK” in the lower right to finish editing the reset interface.

35. This completes the port and interface configuration. Vivado groups the clocks and reset under “Clock and Reset Signals”.

    ![Figure 20-51 Completed port and interface configuration](<RK_7020_Vitis.assets/p297_img2.png>){#fig-20-51 width=92%}

36. This core has no memory maps or address spaces. Skip Addressing and Memory and go directly to Customization GUI.

    ![Figure 20-52 IP customization GUI](<RK_7020_Vitis.assets/p297_img3.png>){#fig-20-52 width=92%}

37. Finally, click “Review and Package” under Packaging Steps on the left.

    []{#p298}

    ![Figure 20-53 Packaging the IP](<RK_7020_Vitis.assets/p298_img1.png>){#fig-20-53 width=92%}

38. When packaging is complete, a dialog confirms that Vivado has successfully packaged the `DVI_Transmitter` core.

    ![Figure 20-54 Closing the IP editing project](<RK_7020_Vitis.assets/p298_img2.png>){#fig-20-54 width=89%}

39. The dialog shows the path to the packaged IP and asks whether to close the current project. Click “Yes”. Open the indicated directory to inspect the packaged files.

    ![Figure 20-55 Packaged IP files](<RK_7020_Vitis.assets/p298_img3.png>){#fig-20-55 width=92%}

    Double-click the `xgui` folder shown above.

    ![Figure 20-56 Contents of the `xgui` folder](<RK_7020_Vitis.assets/p298_img4.png>){#fig-20-56 width=92%}

40. []{#p299}The `xgui` folder contains two files. Keep `DVI_Transmitter_v1_0.tcl`, whose name matches the packaged core. Delete `serializer_10_to_1_v1_0.tcl`. Vivado generated this file when it initially identified `serializer_10_to_1` as the top-level module. IP packaging and interface definition are now complete.

    ![Figure 20-57 Directories for the packaged IP and interface definition](<RK_7020_Vitis.assets/p299_img1.png>){#fig-20-57 width=92%}

## 20.4 Download and Verification {#ch20-s4}

To verify the packaged IP, copy the `DVI_TX` folder to the project directory for [displaying a BMP image from an SD card over HDMI](#p300). Open that project and replace the `DVI_Transmitter` module in the block design with the packaged IP. Rebuild the design and follow the download and verification instructions in that experiment. If the HDMI monitor displays the image correctly, you have successfully packaged the `DVI_Transmitter` IP and defined its TMDS interface.

## 20.5 Summary {#ch20-s5}

In this chapter we packaged an HDL module as an IP core and defined a new interface type. An IP interface can contain one or more ports. Grouping related ports or ports that carry signals from the same group into one interface simplifies connections between custom cores.

[]{#p300}

# Chapter 21. Reading BMP Images from an SD Card and Displaying Them over HDMI {#ch21}

In the SD card text file experiment, we used FatFs to create, write and read TXT files on an SD card. In this experiment, we will read BMP images from an SD card and display them on a monitor via HDMI.

## 21.1 Introduction {#ch21-s1}

Four common image formats are JPEG (or JPG), BMP, PNG and GIF. JPEG, BMP and PNG typically store still images, while GIF also supports animation. BMP stands for bitmap. An uncompressed bitmap takes up more disk space than an image in one of the other three formats, which use compression to save space. For this experiment, we chose uncompressed BMP files because they are easy to parse and require no complex decompression code.

BMP is a widely used standard image format in Windows. Its file extension is `.bmp`. The uncompressed bitmap format described here stores the image without distortion at the cost of large file sizes. Available color depths include 1, 4, 8, 16, 24 and 32 bits per pixel. The BMP files used here store pixels from left to right and rows from bottom to top.

A typical BMP file has four parts.

1.  The BMP file header specifies the file type, size and other file properties.

2.  The BMP information header specifies the width, height, compression method and color information.

3.  The optional palette maps index values to colors for indexed images.

4.  The bitmap data contains the pixels. A 24-bit image stores the RGB components directly. Indexed images with a lower color depth store indices into the palette.

The following figure shows the size of each part.

![Figure 21-1 Parts of a BMP file and their sizes](<RK_7020_Vitis.assets/p300_img1.png>){#fig-21-1 width=88%}

A common format uses 24 bits per pixel, with 8 bits each for red, green and blue. This is called true color. No palette is needed, so the bitmap data follows the information header immediately. In this layout, the pixel data starts 54 bytes from the beginning of the file. We will examine the structure of the 24-bit BMP file shown in [Figure 21-2](#fig-21-2).

[]{#p301}

![Figure 21-2 Sample 24-bit BMP image](<RK_7020_Vitis.assets/p301_img1.jpg>){#fig-21-2 width=92%}

First, examine the image properties in Windows.

![Figure 21-3 Properties of the sample image](<RK_7020_Vitis.assets/p301_img2.png>){#fig-21-3 width=68%}

[]{#p302}

[Figure 21-3](#fig-21-3) shows both the file and image properties. The file size is 1.09 MB, the resolution is 800 × 480 and each pixel uses 24 bits to represent its color.

Next, open the BMP file in hexadecimal view in Notepad++.

![Figure 21-4 Hexadecimal dump of the sample image](<RK_7020_Vitis.assets/p302_img1.png>){#fig-21-4 width=92%}

The red rectangle in [Figure 21-4](#fig-21-4) marks the 14-byte BMP file header. The next 40 bytes make up the BMP information header. The remaining bytes contain the image data. Excluding the 54 bytes occupied by the two headers leaves 1,152,000 bytes of pixel data. We can verify this from the image dimensions and the three bytes used to represent each pixel, since 800 × 480 × 3 = 1,152,000 bytes.

First, examine the structure of the BMP file header.

![Figure 21-5 Structure of the BMP file header](<RK_7020_Vitis.assets/p302_img2.png>){#fig-21-5 width=92%}

If there is no palette, the bitmap data follows the information header immediately. The amount of pixel data depends on the image resolution and color depth. Note that BMP stores the color components in BGR order. In a 24-bit true-color pixel, blue occupies the lowest address, green the next address and red the highest address.

## 21.2 Experiment Objective {#ch21-s2}

Use the development board to read a 1920 × 1080 BMP image from an SD card and display it on an HDMI monitor.

## 21.3 Creating the Vivado Project {#ch21-s3}

1.  Create a Vivado project named `SD_BMP_HDMI`. Create a block design (`system.bd`) and add the ZYNQ7 Processing System IP. Import the Tcl file saved in the experiment on exchanging data between the PS and PL using BRAM. After restoring the design, enable `S_AXI_HP0_Interface` under PS-PL Configuration as shown in [Figure 21-6](#fig-21-6).

    []{#p303}

    ![Figure 21-6 Enabling the M AXI GP0 and S AXI HP0 interfaces](<RK_7020_Vitis.assets/p303_img1.png>){#fig-21-6 width=92%}

2.  Set `FCLK_CLK0` to 100 MHz. Each bus on the VDMA has its own clock input. The buses can operate asynchronously, so you can drive them with a common clock or use separate clocks. We use a single 100 MHz clock to keep the design simple. Applications with special timing requirements can use different clocks. [Figure 21-7](#fig-21-7) shows the clock settings for a 1080p monitor.

    ![Figure 21-7 Clock settings](<RK_7020_Vitis.assets/p303_img2.png>){#fig-21-7 width=92%}

3.  [Figure 21-8](#fig-21-8) shows the configured ZYNQ Processing System IP.

    ![Figure 21-8 ZYNQ-7000 processing system block](<RK_7020_Vitis.assets/p303_img3.png>){#fig-21-8 width=92%}

4.  []{#p304}Click the “+” icon, type “vdma” in the search box and add the AXI VDMA IP. Configure it as shown in [Figure 21-9](#fig-21-9).

    ![Figure 21-9 AXI VDMA configuration](<RK_7020_Vitis.assets/p304_img1.png>){#fig-21-9 width=92%}

    Double-click the VDMA block to open its configuration window. On the Basic tab, leave Address Width at the default of 32 bits. Frame Buffers specifies the number of frame storage locations that AXI VDMA manages. Address spaces wider than 32 bits support up to eight frame buffers. The color bar example described here writes the data only once, so set Frame Buffers to 1. Since the VDMA only reads data from DDR3 for output to the LCD, select Enable Read Channel and leave Enable Write Channel unchecked.

    Memory Map Data Width sets the AXI4 data width for the memory-to-stream (MM2S) channel. Valid widths are 32, 64, 128, 256, 512 and 1024 bits. Leave this at the default of 64 bits.

    Set Read Burst Size to 64. The source gives the read burst range as 2 to 256 bytes. Stream Data Width specifies the AXI4-Stream data width of the MM2S channel. Valid widths are multiples of 8 from 8 through 1024 bits. This value must not exceed Memory Map Data Width. Set it to 24 for RGB888 output.

    Line Buffer Depth sets the depth of the MM2S line buffer. The buffer width equals the stream data width. Set the depth to 2048.

    The Advanced tab controls the genlock mode for the read and write channels. With a single frame buffer and only the read channel enabled, leave the genlock settings at their defaults.

    The figure below shows the AXI VDMA block after configuration.

    ![Figure 21-10 AXI VDMA block](<RK_7020_Vitis.assets/p304_img2.png>){#fig-21-10 width=65%}

5.  Add a Video Timing Controller. In the configuration window, select Include AXI4-Lite Interface. This interface lets software access and change the controller parameters at run time.

    []{#p305}

    Select Enable Generation to generate and output video timing signals. The PS configures the timing dynamically in this experiment, so leave Enable Detection unchecked. Keep the remaining defaults as shown below.

    ![Figure 21-11 Video Timing Controller configuration](<RK_7020_Vitis.assets/p305_img1.png>){#fig-21-11 width=92%}

6.  Add and configure the Video Out controller. Clock Mode determines whether the AXI4-Stream input and the video output share a clock or use independent clocks. Select Independent and clear Common. Leave the other settings at their defaults.

    ![Figure 21-12 Video Out controller configuration](<RK_7020_Vitis.assets/p305_img2.png>){#fig-21-12 width=92%}

7.  Copy the custom DVI driver IP packaged in the previous chapter to the current project directory.

    []{#p306}

    To add the IP to the project, open Settings as shown below.

    ![Figure 21-13 Adding the IP repository](<RK_7020_Vitis.assets/p306_img1.png>){#fig-21-13 width=92%}

8.  Select the directory containing the custom IP. Click OK in the Add Repository dialog.

    ![Figure 21-14 Confirming the new repository](<RK_7020_Vitis.assets/p306_img2.png>){#fig-21-14 width=80%}

9.  Add the DVI IP as shown below.

    ![Figure 21-15 DVI output IP](<RK_7020_Vitis.assets/p306_img3.png>){#fig-21-15 width=40%}

10. Add the clock controller and configure the clock IP as shown below.

    []{#p307}

    ![Figure 21-16 Clearing the Dynamic Reconfig option](<RK_7020_Vitis.assets/p307_img1.png>){#fig-21-16 width=92%}

    ![Figure 21-17 Output clock settings](<RK_7020_Vitis.assets/p307_img2.png>){#fig-21-17 width=92%}

    The `DVI_Transmitter` module requires clocks of 148.5 MHz and 742.5 MHz for 1080p output. The maximum buffered output frequency of this clock IP is 628.141 MHz. To obtain 742.5 MHz on `clk_out2`, change Drives for that output from “BUFG” to “No buffer”.

    ![Figure 21-18 Complete block design and connections](<RK_7020_Vitis.assets/p307_img3.png>){#fig-21-18 width=92%}

11. Finally, add the HDMI pin constraints shown below.

    []{#p308}

    ![Figure 21-19 HDMI pin constraints](<RK_7020_Vitis.assets/p308_img1.png>){#fig-21-19 width=72%}

    After applying the constraints, build the PL design to generate the bitstream and export the XSA file.

## 21.4 Creating the Vitis Project {#ch21-s4}

1.  Create a Vitis project to read images from an SD card and display them over HDMI. The microSD (TF) card uses FAT32, so the application needs FatFs to mount the file system. Xilinx already supplies this library. Open the board support package (BSP) settings and enable FatFs as shown below.

    ![Figure 21-20 Editing the BSP settings](<RK_7020_Vitis.assets/p308_img2.png>){#fig-21-20 width=92%}

    ![Figure 21-21 Selecting the FatFs library](<RK_7020_Vitis.assets/p308_img3.png>){#fig-21-21 width=92%}

2.  Enable long file name support in FatFs. This feature is disabled by default.

    []{#p309}

    ![Figure 21-22 Enabling long file names in FatFs](<RK_7020_Vitis.assets/p309_img1.png>){#fig-21-22 width=92%}

3.  Create a new `main.c` file and copy the contents of `main.c` from the supplied `Source` directory into it. The figure below shows the key statements.

    ![Figure 21-23 Initializing the VDMA](<RK_7020_Vitis.assets/p309_img2.png>){#fig-21-23 width=92%}

    The initialization example assumes that the VDMA in the Vivado block design has three frame buffers and therefore sets three DDR start addresses. ([Figure 21-9](#fig-21-9) shows a single frame buffer.) Multiple buffers help prevent screen tearing, but the VDMA cycles through them in turn. If the three buffers occupy different addresses and the program updates only one of them, the other two still contain the original image. The rapid alternation between the updated frame and the two old frames causes visible flicker. To simplify this demonstration, the code maps all three buffers to the same address, effectively using a single frame.

## 21.5 Download and Verification {#ch21-s5}

1.  Insert a FAT32-formatted microSD card into the computer and copy the files shown below to the card. Make sure the card uses FAT32.

    ![Figure 21-24 Test image files](<RK_7020_Vitis.assets/p309_img3.png>){#fig-21-24 width=92%}

2.  Insert the card into the development board. Build the application as usual and download it to the ZYNQ device. The display cycles between two 720p images as shown below. (Section 21.2 specifies 1920 × 1080.)

    []{#p310}

    ![Figure 21-25 First test image on the monitor](<RK_7020_Vitis.assets/p310_img1.jpg>){#fig-21-25 width=92%}

    ![Figure 21-26 Second test image on the monitor](<RK_7020_Vitis.assets/p310_img2.jpg>){#fig-21-26 width=92%}

## 21.6 Chapter Summary {#ch21-s6}

AXI DMA and AXI VDMA are widely used Xilinx IP cores for moving large amounts of data between the PL and PS. AXI VDMA specializes in streaming image data and consumes more resources than AXI DMA.

AXI VDMA supports multiple frame buffers and four genlock modes, namely genlock master, genlock slave, dynamic genlock master and dynamic genlock slave.

To support a range of RGB LCD panels, the PS can use the AXI interface to reconfigure the clock IP dynamically and generate different output frequencies. The original summary states that dynamic reconfiguration was enabled in this experiment, although [Figure 21-16](#fig-21-16) shows it disabled.

[]{#p311}

# Chapter 22. LWIP-Based Echo Server Experiment {#ch22}

With the rise of the Internet of Things, connecting everything requires a powerful yet flexible protocol system, and the TCP/IP protocol is uniquely suited to it. In embedded network devices, however, hardware resources are limited, so a special implementation is needed. LWIP, a lightweight implementation of the TCP/IP protocol, meets this requirement. In this chapter we use the lwIP Echo Server example template that comes with the Vitis software to get a first look at how lwip is used.

## 22.1 Introduction {#ch22-s1}

### 22.1.1 Introduction to the TCP/IP Protocol {#ch22-s1-1}

TCP/IP stands for Transmission Control Protocol/Internet Protocol, also known as the network communication protocol. It is the most basic protocol of the Internet and the foundation of the international Internet, and it consists of the IP protocol of the network layer and the TCP protocol of the transport layer. TCP/IP defines the standard for how electronic devices connect to the Internet and how data is transferred between them. The protocol uses a 4-layer hierarchy, in which each layer calls on the protocols provided by the layer below it to fulfil its own needs. Put simply: TCP is responsible for detecting transmission problems; as soon as it detects a problem it sends a signal requesting retransmission, until all data has arrived safely and correctly at its destination. IP, in turn, assigns an address to every networked device on the Internet.

The TCP/IP protocol is not the combined name of the two protocols TCP and IP, but refers to the entire TCP/IP protocol suite of the Internet. In terms of the protocol layering model, TCP/IP consists of four layers: the network interface layer, the network layer, the transport layer and the application layer. OSI (Open System Interconnection) is the Open Systems Interconnection reference model; this model divides TCP/IP into seven layers: the physical layer, data link layer, network layer, transport layer, session layer, presentation layer and application layer. The TCP/IP model is compared with the OSI model in the table below:

[Table 22-1 OSI model and TCP/IP model]{#tbl-22-1}

```{=typst}
#table(columns: (1fr, 2fr, 2fr), align: center + horizon,
  table.header([No.], [OSI model], [TCP/IP model]),
  [1], [Application layer], table.cell(rowspan: 3)[Application layer],
  [2], [Presentation layer],
  [3], [Session layer],
  [4], [Transport layer], [Transport layer],
  [5], [Network layer], [Network layer],
  [6], [Data link layer], table.cell(rowspan: 2)[Network interface layer],
  [7], [Physical layer],
)
```

### 22.1.2 Introduction to LWIP {#ch22-s1-2}

LWIP is a small open-source TCP/IP protocol stack developed by Adam Dunkels and others at the Swedish Institute of Computer Science (SICS); it is one implementation of TCP/IP. LWIP is a lightweight IP protocol that can run with or without the support of an operating system. The focus of the LWIP implementation is to reduce RAM usage while keeping the main functions of the TCP protocol: it needs only a dozen or so KB of RAM and about 40K of ROM to run, which makes the LWIP protocol stack suitable for use in low-end embedded systems.

The main features of LWIP are as follows:

-   IGMP protocol, used for network group management; enables reception of multicast data

-   []{#p312}Internet Protocol (IP), including IPv4 and IPv6, with support for IP fragmentation and reassembly, including packet forwarding over multiple network interfaces

-   Internet Control Message Protocol (ICMP), for network maintenance and debugging

-   User Datagram Protocol (UDP)

-   Transmission Control Protocol (TCP) with congestion control, round-trip time (RTT) estimation, fast recovery and retransmission

-   DNS, domain name resolution

-   SNMP, Simple Network Management Protocol

-   Dynamic Host Configuration Protocol (DHCP)

-   Ethernet Address Resolution Protocol (ARP)

-   AUTOIP, automatic IP address configuration

-   PPP, Point-to-Point Protocol, with PPPoE support

### 22.1.3 The Gigabit Ethernet Controller of the PS {#ch22-s1-3}

Before introducing the gigabit Ethernet controller of the PS, let us first look at the MAC and PHY chips and at the GMII and RGMII interfaces.

An Ethernet network card works in the last two layers of the OSI model, the physical layer and the data link layer. The physical layer defines the electrical and optical signals, line states, clock reference, data encoding, circuitry and so on needed to send and receive data, and provides a standard interface to the data link layer devices. The chip of the physical layer is called the PHY. In addition, the PHY provides the important function of connecting to the device at the other end, and shows the current link state and operating state through LEDs. When we plug a network cable into the network card, the pulse signals continuously sent by the PHY detect that there is a device at the other end; the two communicate in a standard language, negotiating with each other and determining the link speed, operating mode, whether flow control is used, and so on. Normally, the result of the negotiation is the highest speed and the best duplex mode that both devices support. This technique is called auto-negotiation.

The data link layer provides functions such as the addressing mechanism, building data frames, data error checking, transmission control, and a standard data interface to the network layer. In an Ethernet network card, the chip of the data link layer is called the MAC controller.

The MAC controller and the PHY are connected through an MII (Medium Independent Interface). There are many types of MII interface; gigabit Ethernet mostly uses a GMII (Gigabit Medium Independent Interface) or an RGMII (Reduced Gigabit Media Independent Interface) for the connection.

![Figure 22-1 GMII interface](<RK_7020_Vitis.assets/p312_img1.png>){#fig-22-1 width=92%}

[]{#p313}

The GMII interface provides an 8-bit data path at a clock rate of 125 MHz, giving a data rate of 1000 Mbps. Apart from MDC and MDIO, it has 24 interface signal lines, as shown in the figure above.

The GMII interface consists of four main parts: first, the transmit data interface from the MAC layer to the physical layer (PHY); second, the receive data interface from the physical layer to the MAC layer; third, the status indication signals from the physical layer to the MAC layer; and fourth, the MDIO interface that carries control and status information between the MAC layer and the physical layer.

The RGMII interface, i.e. Reduced GMII, is a simplified version of the GMII interface. RGMII uses a 4-bit data interface with a 125 MHz operating clock and transfers data on both the rising and the falling edge, so the data rate can reach 1000 Mbps. The purpose of RGMII is to reduce circuit cost: the pin count of devices implementing this interface drops from 24 to 14 (not counting MDC and MDIO). The interface signals are shown in the figure below:

![Figure 22-2 RGMII interface](<RK_7020_Vitis.assets/p313_img1.png>){#fig-22-2 width=85%}

It can be seen that, compared with the GMII interface, the RGMII interface has 8 fewer data lines in total on TXD and RXD. The TX\_CTL signal line carries two pieces of information, TX\_EN and TX\_ER: TX\_EN is sent on the rising edge of TX\_CLK and TX\_ER on the falling edge. Likewise, the RX\_CTL signal line carries the two pieces of information RX\_DV and RX\_ER: RX\_DV is sent on the rising edge of RX\_CLK and RX\_ER on the falling edge. This removes another 2 data lines. The other signals are the same as in the GMII interface.

Now let us look at the gigabit Ethernet controller (GEM) of the PS. The gigabit Ethernet controller of the PS implements a 10/100/1000 Mb/s Ethernet MAC compatible with the IEEE 802.3-2008 standard, and can operate in half-duplex or full-duplex mode at any of these three speeds. The PS has two gigabit Ethernet controllers. Each controller can be configured independently; its internal block diagram is shown below:

![Figure 22-3 Ethernet controller](<RK_7020_Vitis.assets/p313_img2.png>){#fig-22-3 width=92%}

[]{#p314}

The DMA controller is connected to memory through the AHB bus interface. The connection of the MAC controller to the FIFO interface provides scatter-gather type functionality for packet data storage. In addition, [Figure 22-3](#fig-22-3) shows that if a controller is connected through MIO to an Ethernet PHY chip on the PS side, it uses the RGMII interface to save pins. If it is connected through EMIO to an Ethernet PHY chip on the PL side, it uses the GMII interface.

The registers of the gigabit Ethernet controller can be accessed through the APB bus. The registers are used to configure the MAC functions, select the different operating modes, and enable and monitor the network management statistics. The controller provides an MDIO interface for managing the PHY chip; the PHY chip can be controlled through the MDIO interface.

## 22.2 Experiment Task {#ch22-s2}

The experiment task of this chapter is to build the Ethernet hardware environment of the PS and use the lwIP Echo Server template that comes with the Vitis software to learn how LWIP is used.

## 22.3 Hardware Design {#ch22-s3}

The PS side of the development board has one RJ45 Ethernet port for connecting an Ethernet cable; its schematic is shown in the figure below:

![Figure 22-4 RJ45 port schematic](<RK_7020_Vitis.assets/p314_img1.png>){#fig-22-4 width=81%}

Ethernet data transfer depends on the support of a PHY (physical layer) chip. The PHY chip used on the development board is the Realtek RTL8211F; its schematic is shown in the figure below:

[]{#p315}

![Figure 22-5 Schematic of the RTL8211F](<RK_7020_Vitis.assets/p315_img1.png>){#fig-22-5 width=92%}

The RTL8211F is a highly integrated physical layer chip (Ethernet transceiver) that complies with the 10Base-T, 100Base-TX and 1000Base-T IEEE 802.3 standards and provides all necessary physical layer functions. The RTL8211F uses state-of-the-art DSP technology and an analog front end (AFE) to implement crossover detection and auto-correction, polarity correction, adaptive equalization, crosstalk cancellation, echo cancellation, timing recovery and error correction, providing robust transmit and receive capability at 10 Mbps, 100 Mbps or 1000 Mbps.

In the figure above, the pins in the upper half of the RTL8211F chip connect to the RJ45 port of the carrier board, and the pins in the lower half connect to the PS side through the RGMII interface. The MDC/MDIO interface is used to configure the RTL8211F. Its reset signal is connected to PS\_POR\_B of the PS, so the RTL8211F is reset together with the power-on reset of the PS and does not need to be controlled through MIO. The connection between the RTL8211F and the MIO pins of the PS is shown in Figure 22-6. Figure 22-6 shows that the RGMII interface of the YT8521S (sic: RTL8211F) connects to the PS through pins MIO16-27, and MDC/MDIO connect to pins MIO52-53 of the PS.

![Figure 22-6 Interface between the RTL8211 and the PS side](<RK_7020_Vitis.assets/p315_img2.png>){#fig-22-6 width=78%}

## 22.4 Creating the Vivado Project {#ch22-s4}

1.  First create a Vivado project named "LWIP\_ECHO\_SERVER", then create a Block Design (system.bd) and add the ZYNQ7 Processing System block. Next, import the TCL file saved in the "HELLO WORLD" experiment, as shown in [Figure 22-7](#fig-22-7):

    []{#p316}

    ![Figure 22-7 Restoring the ZYNQ configuration from the HELLO WORD (sic: HELLO WORLD) experiment](<RK_7020_Vitis.assets/p316_img1.png>){#fig-22-7 width=80%}

2.  Double-click the IP core in Figure 22-7, click "MIO Configuration" on the left, and in the pane on the right expand "I/O Peripherals". Tick "ENET 0" and the "MDIO" below it, select MIO16…27 as the IO of ENET 0 and MIO52…53 as the IO of MDIO. Because Bank 1 of the MIO, i.e. BANK501 in the schematic, is 1.8V, select LVCOMS 1.8V (sic: LVCMOS 1.8V) for Bank 1 I/O Voltage. Also set the speed in the Speed column to "fast". The configuration is shown in the figure below; when the configuration is done, click the "OK" button in the bottom right corner.

    ![Figure 22-8 MIO Configuration page](<RK_7020_Vitis.assets/p316_img2.png>){#fig-22-8 width=92%}

    Finally, press the shortcut "Ctrl + S" to save the design. Then generate a top-level wrapper, and finally export the XSA file to the PS side.

## 22.5 Creating and Modifying the Vitis Project {#ch22-s5}

### 22.5.1 Modifying the lwIP Library {#ch22-s5-1}

1.  The on-board Ethernet PHY chip of the development board is the RTL8211F, which the default driver does not support, so the library files have to be modified by hand. A modified library is already provided (in the project files); extract it into the corresponding directory under the Vitis installation path of Vivado. The path is: `<your Vivado installation path>\Vitis\2023.1\data\embeddedsw\ThirdParty\sw_services`

    []{#p317}

    ![Figure 22-9 Copying and extracting the provided LWIP library](<RK_7020_Vitis.assets/p317_img1.png>){#fig-22-9 width=86%}

2.  Create a new Vitis project; the procedure is the same as for the new projects in the previous chapters and is not repeated here. To create an lwIP project, first enable lwIP library support in the board support package (BSP for short) of the new project, as shown in the figure below:

    ![Figure 22-10 Configuring LWIP library support](<RK_7020_Vitis.assets/p317_img2.png>){#fig-22-10 width=84%}

3.  Tick the updated lwip library; its version is our customised version 2.0.

    ![Figure 22-11 Ticking the library](<RK_7020_Vitis.assets/p317_img3.png>){#fig-22-11 width=74%}

4.  []{#p318}Right-click the platform project and build it again. You must rebuild the platform before you can create a project that uses lwIP.

    ![Figure 22-12 Building the hardware platform](<RK_7020_Vitis.assets/p318_img1.png>){#fig-22-12 width=92%}

### 22.5.2 Creating the Vitis Application {#ch22-s5-2}

1.  Create an empty application project in the Vitis software and name it "LWIP\_ECHO\_SERVER".

    ![Figure 22-13 Creating the project](<RK_7020_Vitis.assets/p318_img2.png>){#fig-22-13 width=92%}

2.  Select the "lwIP Echo Server" project template and click the "Finish" button, as shown in Figure 22-14.

    []{#p319}

    ![Figure 22-14 Selecting lwIP Echo Server](<RK_7020_Vitis.assets/p319_img1.png>){#fig-22-14 width=92%}

    The lwIP Echo Server application provides a simple demonstration of how to use the light-weight IP stack (lwIP). This application sets the MAC address of the development board to 00:0a:35:00:01:02 and by default uses DHCP to obtain a dynamic IP address; if DHCP fails, it uses the default static IPv4 address 192.168.1.10 or the IPv6 address FE80:0:0:0:20A:35FF:FE00:102. The server listens for input on port 7 and simply echoes back any data sent to that port.

    Here is a brief introduction to DHCP. DHCP (Dynamic Host Configuration Protocol) is usually used in large local area network environments. Its main purpose is to manage and assign IP addresses centrally, so that hosts in the network obtain their IP address, gateway address, DNS server address and other information dynamically; it also improves address utilization.

3.  Expand the src directory under the lwip\_echo\_server application project directory. You can see many source files, as shown in Figure 22-16, most of which are platform-related files (files whose names start with platform). Open the file "platform\_config.h"; its content is as follows:

    ![Figure 22-15 Content of the platform\_config.h file](<RK_7020_Vitis.assets/p319_img2.png>){#fig-22-15 width=92%}

    It can be seen that the macro PLATFORM\_ZYNQ is defined, which means this experiment is specific to the ZYNQ platform. So this experiment needs the platform\_zynq.c file, while the following files related to other platforms, platform\_mb.c, platform\_ppc.c, platform\_zynqmp.c and platform.c, are not needed.

    platform\_config.h is generated from the hardware design. sfp.c and si5324.c are for the sfpPHY and si5324 chips respectively; they are for specific official boards and are not related to the development board we use.

    []{#p320}

    ![Figure 22-16 The src directory](<RK_7020_Vitis.assets/p320_img1.png>){#fig-22-16 width=80%}

4.  To make analysis easier, we delete the platform files in the src folder that are not related to this experiment. The files to delete are shown in the figure below:

    ![Figure 22-17 Files to be deleted](<RK_7020_Vitis.assets/p320_img2.png>){#fig-22-17 width=75%}

    After the deletion, the content of the src folder is as shown in the figure below:

    []{#p321}

    ![Figure 22-18 Content of the src folder after deleting the unrelated files](<RK_7020_Vitis.assets/p321_img1.png>){#fig-22-18 width=75%}

5.  Now open the main.c file. To make the source code easier to analyse, delete the code enclosed by the red box in the figure below from main.c.

    ![Figure 22-19 Deleting unneeded code](<RK_7020_Vitis.assets/p321_img2.png>){#fig-22-19 width=92%}

6.  The example runs on this development board. Delete the code specific to other Xilinx boards, outlined in red below.

    ![Figure 22-20 Deleting the code related to specific boards](<RK_7020_Vitis.assets/p321_img3.png>){#fig-22-20 width=92%}

The main function can be regarded as a standard function for using lwip; other application functions can be implemented without modifying the main function. The main function mainly performs the following:

On line 81 of the code, it sets the MAC address of the development board to 00:0a:35:00:01:02.

By calling the init\_platform function, it configures the timer and sets up the interrupts to initialize the platform; the timer generates a periodic interrupt with a period of 250ms.

After initializing lwIP, it uses the xemac\_add function to add the Ethernet MAC to the protocol stack.

It uses the platform\_enable\_interrupts function to enable the interrupts and start the timer.

In lines 135~149 of the code, it starts the DHCP service to obtain a dynamic IP address; if no dynamic IP address is obtained before the timeout, the default static IP settings are used:

IP Address: 192.168.1.10

[]{#p322}

Netmask  : 255.255.255.0

Gateway  : 192.168.1.1

The start\_application function is the user application function. When we use lwip to implement different application functions, we only need to modify the implementation of the start\_application function while keeping the main function unchanged. In this experiment the start\_application function is defined in the echo.c file; it creates a TCP service and sets the callback function for that service. When a TCP connection request is accepted, the callback function sends the data received from the client back unchanged, thereby implementing the function of an echo server. Since the purpose of this experiment is a first look at using lwip, the use of the TCP protocol involved will be explained in the next chapter and is not covered further here.

The program enters the while(1) loop to perform packet reception, as well as any other application-specific operations it needs to perform. TcpFastTmrFlag and TcpSlowTmrFlag are required for TCP TX processing; the timer interrupt changes these two flags with periods of 250ms and 500ms respectively. The packet receive function xemacif\_input processes the packets received by the interrupt handler and passes them to lwIP, which then calls the appropriate callback handler for each received packet. The transfer\_data function serves no real purpose and can be deleted.

## 22.6 Download and Verification {#ch22-s6}

After connecting the development board and the JTAG interface, build the program, download it to the ZYNQ and open the serial terminal software. Once the program has been downloaded, auto-negotiation takes place.

1.  The output of the serial terminal software is shown in the figure below:

    ![Figure 22-21 Printed output](<RK_7020_Vitis.assets/p322_img1.png>){#fig-22-21 width=92%}

    After "link speed for phy address 1: 1000" has been printed, it takes a while for the DHCP service. Because the PS-side Ethernet interface of the development board is connected to the PC, a DHCP Timeout occurs, and the board's IP address is the default static IP address 192.168.1.10. If the board is connected to a router, its IP is the dynamic IP obtained via DHCP. The port number of the TCP echo service is 7. Note also that the serial printout "TCP packets sent to port 6001 will be echoed back" probably remains because the first version of this template used port 6001; later updates switched to port 7, but this statement was neither changed nor removed, so it is meaningless. You can find the print\_app\_header function and delete the statement there.

2.  On the PC, open the Network Debug Assistant, set the protocol type to TCP Client, the remote host address to 192.168.1.10 and the remote host port to 7, then click Connect to connect to the board's TCP server, as shown in the figure below:

    []{#p323}

    ![Figure 22-22 TCP Client test window of the Network Debug Assistant on the PC](<RK_7020_Vitis.assets/p323_img1.png>){#fig-22-22 width=82%}

3.  Enter "RK-ZYNQ7020-F" in the "Send data" field and click "Send". The server returns the same string, as shown below.

    ![Figure 22-23 TCP loopback test result](<RK_7020_Vitis.assets/p323_img2.png>){#fig-22-23 width=79%}

[]{#p324}

## 22.7 Chapter Summary {#ch22-s7}

This chapter used the lwIP Echo Server template that comes with Vitis to show how LWIP is used. From the introduction we learned that LWIP is a lightweight TCP/IP protocol stack, and this template uses the LWIP TCP/IP stack to implement TCP communication between the PC and the board.

Compared with serial communication, Ethernet communication has many advantages, such as a longer transmission distance and a higher communication speed; however, it also uses more pins and is more complex to operate.

[]{#p325}

# Chapter 23. lwIP-Based TCP Server Performance Test {#ch23}

The lwIP Echo Server experiment in the previous chapter gave us a basic understanding of lwIP, and the Echo Server is based on the TCP protocol. TCP is a transport protocol designed specifically to provide a reliable end-to-end byte stream over an unreliable internetwork. In this chapter we look at how to use the lwIP TCP protocol and test the performance of the lwIP TCP service.

## 23.1 Introduction {#ch23-s1}

### 23.1.1 Introduction to the TCP Protocol {#ch23-s1-1}

TCP (Transmission Control Protocol) is a connection-oriented, reliable, byte-stream-based transport-layer communication protocol. In the OSI (Open Systems Interconnection) reference model it performs the functions specified for layer 4, the transport layer; UDP (User Datagram Protocol) is another important transport protocol in the same layer. In the Internet protocol suite, the TCP layer is an intermediate layer above the IP layer and below the application layer. Application layers on different hosts often need reliable, pipe-like connections between them, but the IP layer does not provide such a stream mechanism; it provides unreliable packet switching instead.

The application layer sends the TCP layer a data stream of 8-bit bytes for transmission across the network, and TCP then partitions the stream into segments of suitable length (usually limited by the maximum transmission unit (MTU) of the data link layer of the network the computer is attached to). TCP then passes the segments to the IP layer, which carries them across the network to the TCP layer at the receiving end. To guarantee reliable delivery, TCP gives every packet a sequence number; the sequence numbers also ensure that the packets delivered to the receiving end are received in order. The receiving end then sends back a corresponding acknowledgement (ACK) for the bytes it has received successfully; if the sending end does not receive the acknowledgement within a reasonable round-trip time (RTT), the corresponding data (assumed lost) is retransmitted.

For data correctness and validity, TCP uses a checksum function to check the data for errors; the checksum is computed both when sending and when receiving. For reliability, it uses timeout retransmission and piggybacked acknowledgement. For flow control, it uses a sliding-window protocol, which specifies that unacknowledged packets within the window must be retransmitted. For congestion control, it uses the TCP congestion control algorithms.

A brief comparison of TCP with UDP, the protocol in the same layer:

-   TCP is connection-oriented and is a stream transport protocol that sends data over a connection, whereas UDP needs no connection for transmission and is a datagram protocol;

-   TCP is a reliable transport protocol, whereas UDP is an unreliable one. That is, TCP can guarantee the integrity and order of the data, whereas UDP cannot;

-   Because UDP needs no connection, it transmits faster than TCP and uses fewer resources than TCP;

-   Applications: TCP is commonly used where high data-file integrity is required, such as file transfer. UDP is commonly used where communication speed matters or little data is transferred, for example live video streaming, which demands high speed, and QQ, which transfers little data.

### 23.1.2 The TCP Header {#ch23-s1-2}

[]{#p326}

The figure below shows the idea behind the layered design of the Ethernet protocol stack. At the sending end, the application layer passes the data to be transmitted to the transport layer, which processes and encapsulates the application-layer data: if TCP is used, the processed data is encapsulated with a TCP header; if UDP is used, a UDP header is added. The encapsulated data is passed to the network layer. The network layer processes the data handed down by the transport layer, adds an IP header and passes it on to the data link layer. The data link layer packs the data handed down by the network layer into an Ethernet packet and hands it to the physical layer for transmission. After receiving the Ethernet packet, the receiving end performs the reverse operations and so obtains the data sent by the application layer of the sending end.

![Figure 23-1 Ethernet packet format](<RK_7020_Vitis.assets/p326_img1.png>){#fig-23-1 width=92%}

The figure below shows the TCP segment header; without options it is normally 20 bytes long.

![Figure 23-2 TCP segment header](<RK_7020_Vitis.assets/p326_img2.png>){#fig-23-2 width=92%}

The source port number and destination port number identify the application processes at the sending and receiving ends, as in a UDP packet. These two values, together with the source IP address and destination IP address in the IP header, uniquely identify a TCP connection.

The sequence number field identifies the byte stream sent from the TCP sender to the TCP receiver; it gives the first data byte in this segment. When a new connection is set up, the SYN flag of the handshake segment is set to 1, and the sequence number field of this handshake segment holds a randomly chosen initial sequence number ISN (Initial Sequence Number); once the connection is established, the first byte the sender sends has the sequence number ISN+1.

The acknowledgement number field is valid only when ACK is 1. It contains the next sequence number that the acknowledging side expects to receive, i.e. the sequence number of the last successfully received data byte plus one. For example, if the sequence number of the data last received successfully from the other side is X, the acknowledgement number returned should be X+1.

[]{#p327}

The data offset occupies 4 bits and is mainly used to work out the header length of the TCP segment. Because the TCP header contains an options field of variable length, the data offset field is needed. The data offset is counted in words (1 word = 4 bytes), so its maximum value is 2^4^-1 = 15 words = 60 bytes; that is, the TCP header is at most 60 bytes, which in turn means the options are at most 40 bytes long. Without any options, the normal header length is 20 bytes.

The TCP header also contains 6 flag bits; they are described in the table below.

Table: **Table 23-1 TCP header flag bits** {#tbl-23-1}

|Flag|Description|
|:---|:------------------|
|URG|When set to 1, the urgent pointer is valid|
|ACK|When set to 1, the acknowledgement number field is valid|
|PSH|When set to 1, the receiver should pass this segment to the application layer as soon as possible|
|RST|When set to 1, the connection is reset|
|SYN|Used to initiate a connection|
|FIN|The sender has finished sending; terminates the connection|

The window size field is filled with a value that tells the other side how many bytes this side is prepared to receive. The window size field is the key field for TCP flow control; it is a 16-bit field, so the window size is at most 65535 bytes.

The 16-bit checksum covers the whole TCP segment (TCP header and TCP data). The checksum is first computed by the data sender with a specific algorithm and is computed again after the segment reaches the receiver. If a datagram is tampered with by a third party in transit or damaged by causes such as line noise, the checksums computed by the sender and the receiver will not match.

The urgent pointer is valid only when URG is set to 1. It is a positive offset which, added to the value in the sequence number field, gives the sequence number of the last byte of the urgent data.

## 23.2 Creating the Vitis Project {#ch23-s2}

The Vivado design of this chapter is the same as that of the previous chapter, "lwIP-Based Echo Server Experiment", and is not repeated here. Only the Vitis project needs to be created.

1.  In Vitis, create a new empty application project named "LWIP\_TCP\_SERVER\_PERF".

    []{#p328}

    ![Figure 23-3 Creating the project](<RK_7020_Vitis.assets/p328_img1.png>){#fig-23-3 width=92%}

2.  Select the project template "lwIP TCP Perf Server" and click the "Finish" button, as shown in [Figure 23-4](#fig-23-4).

    ![Figure 23-4 Selecting the "lwIP TCP Perf Server" template](<RK_7020_Vitis.assets/p328_img2.png>){#fig-23-4 width=92%}

    The lwIP TCP Perf Server application creates a TCP server and tests downlink performance using the lightweight IP stack (lwIP). The application sets the MAC address of the ZYNQ development board to 00:0a:35:00:01:02 and by default obtains a dynamic IP address via DHCP; if DHCP fails, it uses the default static IPv4 address 192.168.1.10. The application creates a TCP server on the development board and listens for connections from TCP clients; once a remote client connects to this server, the TCP server starts receiving data from the client.

[]{#p329}

The main.c file of this experiment is basically the same as the main.c of the "lwip echo server" experiment, with no substantive changes; since the content of main.c was already explained in the "lwip echo server" experiment, it is not repeated here. This chapter focuses on using TCP through the lwIP raw interface; creating the TCP server and testing the performance are mainly implemented in the file tcp\_perf\_server.c. Before going through tcp\_perf\_server.c, let us first look at how a session is established when lwIP is used as a TCP server.

Since the program provided by Xilinx is used directly, pasting the code would take up a great deal of space in the document, so the code is not reproduced here; if you are interested, you can open it and look through it yourself.

Remember: as in the "lwip echo server" experiment, the LWIP library in the BSP must be modified, otherwise the LWIP program cannot be used.

## 23.3 Download and Verification {#ch23-s3}

After connecting the development board and the JTAG interface, build the program, download it to the ZYNQ and open the serial terminal software; once the program has been downloaded, it performs auto-negotiation.

1.  The serial terminal output is shown in the figure below:

    ![Figure 23-5 Printed output](<RK_7020_Vitis.assets/p329_img1.png>){#fig-23-5 width=92%}

    The second-to-last line of the serial output shows that the TCP server listens on port 5001. The last line is the key command of this experiment, used to test the TCP link performance. For this we need a test tool, iperf. iperf is a tool for actively measuring the maximum achievable bandwidth on IP networks. It supports tuning various parameters related to timing, protocols and buffers. For each test it reports the measured throughput/bit rate, loss and other parameters. This feature of iperf can be used to test the performance of network devices such as routers, firewalls and switches.

    Since iperf is a third-party tool, it has to be installed manually. It can be found in the example programs of this chapter as iperf.exe; simply copy iperf.exe into an installation directory on your own computer, as shown in the figure below:

    ![Figure 23-6 Installing the iperf tool](<RK_7020_Vitis.assets/p329_img2.png>){#fig-23-6 width=92%}

2.  Right-click the address bar of the installation folder and type CMD to open a CMD window directly, as shown in the figure below:

    []{#p330}

    ![Figure 23-7 Opening CMD](<RK_7020_Vitis.assets/p330_img1.png>){#fig-23-7 width=92%}

3.  In the CMD window that appears, enter "iperf -c 192.168.1.10 -i 5-t 30 -w 2M" (sic: a space is missing before "-t"; the command in Figure 23-8 reads "-i 5 -t 30"), as shown in the figure below:

    ![Figure 23-8 Running the iperf test](<RK_7020_Vitis.assets/p330_img2.png>){#fig-23-8 width=92%}

    This command starts iperf in client mode, connects to the server 192.168.1.10, sets the TCP window size to 2 Mbyte (parameter -w 2M) and tests for 30 seconds (-t 30) (300 seconds is too long to capture conveniently in a screenshot, so it was changed to 30 seconds), printing output every 5 seconds (-i 5).

4.  After pressing Enter, the connection information is printed and the test starts, as shown in the figure below:

    ![Figure 23-9 iperf test results](<RK_7020_Vitis.assets/p330_img3.png>){#fig-23-9 width=92%}

## 23.4 Chapter Summary {#ch23-s4}

Although this chapter uses the lwIP TCP Perf Server template that comes with Vitis to test the TCP server performance of lwIP, its focus is not on testing server performance with the iperf tool; the main purpose of the performance test is to show the performance of a server built on a lightweight protocol stack such as LWIP. The most important thing in this chapter is to master the TCP-related functions of the RAW API programming interface of LWIP. These functions are the key to establishing a connection between a client and the LWIP server; only after the client and the server have successfully established a connection can TCP communication be used.

The general procedure for establishing a TCP connection with the RAW API functions is: first create a TCP PCB with the tcp\_new\_ip\_type function, then bind the board's IP address and port number with the tcp\_bind function; after a successful bind, use the tcp\_listen\_with\_backlog function to listen for clients connecting to the board; when a client connects to the board, accept the client connection with the tcp\_accept(lpcb,tcp\_server\_accept) function; finally, the data sent by the client to the server is handled by the callback function tcp\_server\_accept.

[]{#p331}

# Chapter 24. lwIP-Based TFTP Server Experiment {#ch24}

File transfer is a basic application in a network environment: it moves a file from one electronic device to another that may be far away. TFTP is a protocol of the TCP/IP suite for transferring files between a client and a server. It is often used by diskless workstations, routers and remote measurement and control devices to fetch boot and configuration files from a host, enabling remote upgrades. Because TFTP is simple and easy to implement, in this experiment we use the lwIP protocol stack to implement a TFTP server.

## 24.1 Introduction {#ch24-s1}

### 24.1.1 Introduction to TFTP (based on RFC 1350) {#ch24-s1-1}

TFTP (Trivial File Transfer Protocol) is a protocol of the TCP/IP suite for simple file transfer between a client and a server. It is an application-layer protocol built on UDP that provides an uncomplicated, low-overhead file transfer service; its port number is 69. To ensure reliable file transfer, TFTP has its own error-correction measures. TFTP supports only file transfer: it does not support interaction, has no large command set, has no directory listing function and cannot authenticate users.

By comparison, the commonly used FTP (File Transfer Protocol) is based on TCP and provides interactive access: it lets the client specify the file type and format, allows access to directories and files, can perform certain types of directory operations, and requires authentication.

In short, FTP is a complete, session-oriented, general-purpose file transfer protocol, whereas TFTP is a simplified FTP for special purposes.

TFTP has two main advantages.

First, TFTP can be used in a UDP environment. For example, TFTP is often needed when a program or file has to be downloaded to many machines at the same time.

Second, TFTP code takes up little memory. This matters for small computers and for some special-purpose devices (such as diskless workstations). These devices need no hard disk, only a small read-only memory with TFTP, UDP and IP burned into it. At power-up the device executes the code in the read-only memory and broadcasts a TFTP request on the network. A TFTP server on the network sends the response, which contains the executable binary program. The device places the received file in memory and then starts running the program. This approach adds flexibility and also reduces overhead.

The main features of TFTP are as follows:

-   Each data packet carries 512 bytes of data, except the last one, which may carry fewer than 512 bytes.

-   Data packets are numbered in sequence, starting from 1.

-   ASCII or binary transfer is supported.

-   Files can be read or written.

-   A very simple header is used.

-   Simple implementation and relatively low system throughput

[]{#p332}

### 24.1.2 The Five TFTP Packet Types {#ch24-s1-2}

The TFTP packet formats are shown in [Figure 24-1](#fig-24-1). TFTP has five packet types, each with a different opcode: RRQ, WRQ, DATA, ACK and ERROR packets. These five packet types are briefly introduced below.

#### RRQ/WRQ packets {.unnumbered .unlisted}

The mode field contains one of two strings: "netascii" means an ASCII file, "octet" a binary file. For an RRQ, after the client sends a read request to the TFTP server, the server returns a DATA packet with block number 1. For a WRQ, after the client sends a write request to the TFTP server, the server returns an ACK packet with block number 1 (sic: block number 0, as stated under ACK packets and in the transfer process below). In short, whether RRQ or WRQ, the side that receives DATA sends the ACK acknowledgements, and the side that sends DATA only sends data.

![Figure 24-1 TFTP packet formats](<RK_7020_Vitis.assets/p332_img1.png>){#fig-24-1 width=92%}

[]{#p333}

#### DATA packets {.unnumbered .unlisted}

Used by the sender to transfer data blocks. All blocks are numbered sequentially, starting from 1. In every DATA packet the block must be exactly 512 bytes, except the last block, which may be less than or equal to 512 bytes. When the data part of a DATA packet sent is shorter than 512 bytes, sending of DATA packets is complete, so a DATA packet whose data part is shorter than 512 bytes can serve as the end-of-file marker. As a special case, when the file data is an exact multiple of 512 bytes, the sender must send one additional DATA packet with a zero-byte data part to indicate the end of the transfer. Data can be transferred as ASCII or binary.

#### ACK packets {.unnumbered .unlisted}

The block number gives the number of the block it has received (not the next expected block number; this differs from the ACK number in TCP). As a special case, after the client sends a WRQ request to the server, the server returns to the client an ACK packet with block number 0, indicating that the server is ready to receive data packets from the client.

#### ERROR packets (error packets) (sic: the original reads "EEROR") {.unnumbered .unlisted}

An ERROR packet can be sent by either the client or the server; it is used when a connection (such as a read or write connection) cannot be set up or a problem occurs during data transfer. The error code defines the type of error, and the error message is a variable-length field containing the error data from the original message.

The packet formats above show that a TFTP packet has no checksum field, so the only way for the receiving end to check the data for errors is the checksum field in the UDP header of the TFTP datagram.

### 24.1.3 The TFTP Transfer Process {#ch24-s1-3}

The whole process is illustrated using the example of a TFTP client sending a write request to a TFTP server.

1.  The server passively opens a connection on the default port number 69;

2.  The client actively opens a connection and sends a WRQ packet to the server process; the packet contains the name of the file to be written;

3.  The TFTP server process selects a new port to communicate with the TFTP client process and sends the TFTP client process an ACK packet with block number 0;

4.  After receiving the server's ACK packet, the client sends DATA packets with a 512-byte data part (fewer than 512 bytes marks the last data of the file), the block number increasing each time;

5.  The TFTP server checks the block number of the received DATA packet; if it is correct, it writes the data to the file and sends an ACK packet to indicate that the data has been received; the block number of the ACK packet is the block number of the DATA packet just received. It also checks whether the data part is shorter than 512 bytes: if it is, the file transfer is complete and the connection is closed; if it equals 512 bytes, steps 4-5 are repeated until all the requested data has been sent.

The transfer process above shows that TFTP is similar to a stop-and-wait protocol (but not a true one: in a stop-and-wait protocol the ack sent by the receiver indicates the next packet it expects, whereas in a TFTP ACK packet the block number indicates the data block just received successfully, not the next expected data block). The TFTP client sends new data to the server only after it has received the server's acknowledgement packet ACK.

Note also that in TFTP, connections for reading files and connections for writing files are set up differently. To set up a read connection, the client first sends an RRQ read packet to the server; on receiving it, the server sends a DATA packet straight back to the client, containing the first data block (block number 1). To set up a write connection, the client first sends a WRQ write packet to the server; on receiving it, the server sends back an ACK packet to the client with block number 0. In both cases, if the request packet is faulty, the server responds with an ERROR packet.

## 24.2 Creating the Vivado Project {#ch24-s2}

As the experiment task shows, this experiment mainly performs read and write operations on a TFTP server built with the LWIP protocol stack. Because files written to the TFTP server have to be stored on the SD card, the system needs not only the Ethernet module but also an SD controller, which stores on the SD card the files created by the server and the files sent to the server by the client. To make the code easier to follow, a UART is added here to print status messages. This gives the following system block diagram:

[]{#p334}

![Figure 24-2 System block diagram](<RK_7020_Vitis.assets/p334_img1.png>){#fig-24-2 width=92%}

The Vivado design of this chapter is the same as that of the "lwIP-Based Echo Server Experiment" chapter and is not repeated here. Only the Vitis project needs to be created.

## 24.3 Creating the Vitis Project {#ch24-s3}

1.  In Vitis, select an "Empty Application" and click "Finish", as shown in the figure below:

    ![Figure 24-3 Creating a new "Empty Application"](<RK_7020_Vitis.assets/p334_img2.png>){#fig-24-3 width=92%}

2.  Open the "Board Support Package Settings" option; the steps are shown in the figure below:

    ![Figure 24-4 Steps to open the "Board Support Package Settings"](<RK_7020_Vitis.assets/p334_img3.png>){#fig-24-4 width=92%}

3.  Next, in the "Board Support Package Settings" window, tick "lwip211" and "xilffs" to enable lwIP and the file system, as shown in the figure below:

    []{#p335}

    ![Figure 24-5 Selecting the "lwip211" and "xilffs" options](<RK_7020_Vitis.assets/p335_img1.png>){#fig-24-5 width=92%}

    If the DHCP service is not enabled, you can enable it: click lwip211 under standalone, find "dhcp\_options" in the right-hand pane, and set the "Value" of both options under it to "true", as shown in the figure below.

    ![Figure 24-6 Enabling DHCP](<RK_7020_Vitis.assets/p335_img2.png>){#fig-24-6 width=92%}

4.  Because the lwIP examples provided by Xilinx include the source code of a TFTP server, there is no need to write it by hand; it can simply be added. Follow the steps shown in the figure below to add it:

    ![Figure 24-7 Import lwip Example](<RK_7020_Vitis.assets/p335_img3.png>){#fig-24-7 width=92%}

5.  In the window that pops up, shown in the figure below, click "Examples Directory" at the bottom.

    []{#p336}

    ![Figure 24-8 Contents of the platform\_config.h file (sic: the figure shows the "Examples for lwip211" import dialog)](<RK_7020_Vitis.assets/p336_img1.png>){#fig-24-8 width=73%}

6.  This opens the folder that holds the examples; it contains all of Xilinx's lwIP example source files. Select the source files needed for this experiment, as shown in the figure below, then right-click and choose Copy. After copying, click "Cancel" in the window opened above to exit.

    ![Figure 24-9 Folder holding the examples](<RK_7020_Vitis.assets/p336_img2.png>){#fig-24-9 width=80%}

7.  Click the LWIP\_TFTP\_SERVER/src folder in Vitis and press the paste shortcut "Ctrl-v" to paste the copied files into this src folder, as shown in the figure below:

    []{#p337}

    ![Figure 24-10 The src folder](<RK_7020_Vitis.assets/p337_img1.png>){#fig-24-10 width=75%}

Since the program provided by Xilinx is used as is, pasting the code here would take up a great deal of space in this document, so it is not reproduced. If you are interested, you can open the files and study them yourself.

## 24.4 Download and Verification {#ch24-s4}

After connecting the development board and the JTAG interface, build the program, download it to the ZYNQ and open the serial terminal software. Once the program has been downloaded, auto-negotiation takes place.

1.  The serial terminal software output is shown in the figure below:

    ![Figure 24-11 Printed output](<RK_7020_Vitis.assets/p337_img2.png>){#fig-24-11 width=92%}

    Here "File system initialization successful" shows that the SD card works properly. The last line printed explains how to use this experiment. Since this is a TFTP server experiment, a TFTP client is needed; you can download one from the Internet or use the CMD command-line interface of Windows. How to enable transfers from CMD is described at the end of this chapter.

2.  First create a file to transfer to the TFTP server. The file can be stored anywhere and can have any content. In the project folder, create a new folder named "test" and in it a new file named testfile.txt with the content "This is just a test file.", as shown in the figure below:

    []{#p338}

    ![Figure 24-12 Creating a new file named test\_file.txt (sic: the file is named testfile.txt, as in the text and the screenshot)](<RK_7020_Vitis.assets/p338_img1.png>){#fig-24-12 width=92%}

3.  Next, in the folder where the TXT file is saved, click the address bar and type CMD to open a command prompt, as shown in the figure below:

    ![Figure 24-13 Opening CMD in the current folder](<RK_7020_Vitis.assets/p338_img2.png>){#fig-24-13 width=92%}

4.  Then enter the command "tftp -i 192.168.1.10 PUTtestfile.txt" (sic: a space is missing after "PUT"; the command in Figure 24-14 reads "PUT testfile.txt") and press Enter; a message reporting a successful transfer is displayed, as shown in the figure below:

    ![Figure 24-14 Making the TFTP connection](<RK_7020_Vitis.assets/p338_img3.png>){#fig-24-14 width=92%}

5.  At this point the serial terminal software on the host PC also prints the corresponding information, as shown in the figure below:

    ![Figure 24-15 Serial port prints the write-complete message](<RK_7020_Vitis.assets/p338_img4.png>){#fig-24-15 width=92%}

6.  The test of writing a file to the server is now complete; next we test reading a file from the server. You can read the file that was just written, or the test file created by the server program. Below, we take reading the test file created by the server program as the example for the file-read test.

    In CMD, enter the command "tftp -i 192.168.1.10 GET sample1.txt" and press Enter; a transfer-successful message is displayed, as shown in the figure below:

    []{#p339}

    ![Figure 24-16 Entering the file-read command](<RK_7020_Vitis.assets/p339_img1.png>){#fig-24-16 width=92%}

    At this point the serial terminal software on the host PC also prints the corresponding information, as shown in the figure below:

    ![Figure 24-17 Serial port prints the read-complete message](<RK_7020_Vitis.assets/p339_img2.png>){#fig-24-17 width=92%}

7.  Now open the test folder: sample1.txt has been added to it. Double-click to open it; its content is as follows:

    ![Figure 24-18 The sample1.txt file that was read](<RK_7020_Vitis.assets/p339_img3.png>){#fig-24-18 width=84%}

8.  The file-read test succeeded. Now insert the SD card into the computer and view its contents, as follows:

    ![Figure 24-19 Files on the SD card](<RK_7020_Vitis.assets/p339_img4.png>){#fig-24-19 width=92%}

    []{#p340}

    The file uploaded by the client to the TFTP server has indeed been written to the SD card.

## 24.5 Enabling the TFTP Client on Windows {#ch24-s5}

1.  Client feature. On Windows 10 or Windows 7, press the "Win+R" shortcut, then enter "control" in the dialog shown below.

    ![Figure 24-20 Opening the Control Panel](<RK_7020_Vitis.assets/p340_img1.png>){#fig-24-20 width=64%}

2.  In the Control Panel window shown below, set "View by" to "Category" and click "Uninstall a program" under "Programs", as shown below:

    ![Figure 24-21 Opening the "Programs and Features" window](<RK_7020_Vitis.assets/p340_img2.png>){#fig-24-21 width=92%}

3.  In the window that opens, click "Turn Windows features on or off", as shown below:

    ![Figure 24-22 Clicking "Turn Windows features on or off"](<RK_7020_Vitis.assets/p340_img3.png>){#fig-24-22 width=92%}

4.  In the "Windows Features" window that opens, find "TFTP Client" and tick it, as shown below:

    []{#p341}

    ![Figure 24-23 Ticking TFTP Client](<RK_7020_Vitis.assets/p341_img1.png>){#fig-24-23 width=67%}

    After you click OK, if the message "Windows needs to restart your PC to finish installing the requested changes" appears, simply restart the computer. The Windows TFTP client is now enabled.

## 24.6 Chapter Summary {#ch24-s6}

This chapter mainly explained how to write data to a TFTP server built on the LWIP protocol stack, and how to download data from the TFTP (sic: "FTTP" in the original) server to the local PC. The key points of this chapter are how to download files from the TFTP server and how to upload local files to the TFTP server. Both uploading and downloading are handled by API functions; readers should master the use of these APIs and understand every step a file goes through during upload and download.

[]{#p342}

# Chapter 25. Updating the QSPI Flash over TCP {#ch25}

In the "Program Persistence Experiment" we saw how to write the BOOT.bin file into the QSPI Flash with the Vitis software. Writing the image on site with Vitis is very common, and rewriting it is just as easy. In real applications, however, writing or rewriting the QSPI Flash with Vitis is not always possible. For example, once a product has been released in volume and is in the maintenance and upgrade phase, the BOOT.bin file in the QSPI Flash may need to be modified or updated while the product is installed in a hazardous environment or built into large machinery, or the product was manufactured without a JTAG port and the program was written into the QSPI Flash in advance. In such cases rewriting it on site with Vitis is not feasible, and updating the QSPI Flash remotely over the network becomes extremely important and convenient. This chapter shows how to update the QSPI Flash remotely using the TCP protocol.

## 25.1 Introduction {#ch25-s1}

As the "Program Persistence Experiment" shows, writing the generated BOOT.bin file into the QSPI Flash completes the program persistence; in essence, the data of the BOOT.bin file is written into the QSPI Flash. There are several ways to write data into the QSPI Flash. Writing it through the JTAG interface with the Vitis tools is a common one. Another common way is the one used in the "QSPI Read/Write Experiment": writing data into the QSPI Flash by calling the relevant functions that operate the QSPI. Clearly, a remote QSPI update uses the latter way.

A remote QSPI update transfers the BOOT.bin file over a network protocol, such as the common TCP or UDP protocols, to a networked file receiver at the remote end, i.e. the ZYNQ development board. The receiver keeps the file temporarily in DDR3. After the file transfer is complete and the receiver has received the update command, it calls the relevant functions to write the file data into the QSPI Flash. After writing, to guard against write errors, the data written into the QSPI Flash must be read back and verified. Once the verification succeeds, the board can be restarted in QSPI boot mode, which completes the remote update.

As the above shows, a client/server model fits well here: the receiving development board acts as the server, and the sending side acts as the client that uploads the BOOT.bin file data to the server. One point needs special attention: after the client has uploaded the file, how does the development board acting as the server know that the file transfer is complete and start the update?

There are two ways to solve this. One is for the client to close the connection when the transfer is complete; when the server sees that the client has closed the connection, it knows the file transfer is complete and updates the QSPI Flash. This approach has many drawbacks: for example, the client cannot learn how the update proceeds afterwards, an error while writing into the QSPI Flash cannot be corrected in time, and an accidental network disconnection caused by environmental problems cannot be ruled out. The other way is for the client, after finishing the file transfer, to send an update command to the server; the server starts the update when it receives the update command. To guard against accidents such as sending the wrong file, a clean command can also be added that invalidates the data sent before.

Because the TCP protocol is stable and reliable, this chapter uses TCP as the network transport protocol. The development board starts a TCP service with the lwip protocol stack and acts as the server; on the PC side you can write a TCP client host program, or use a network debug assistant as a TCP client, to send the BOOT.bin file.

## 25.2 Creating the Vivado Project {#ch25-s2}

From the experiment task we know that this experiment sends the BOOT.bin file to the remote QSPI Flash over TCP with the LWIP protocol stack, so we certainly need an Ethernet module and a QSPI module. To make the code easier for readers to follow, a UART is also added to print status messages. This gives the following system block diagram:

[]{#p343}

![Figure 25-1 System block diagram](<RK_7020_Vitis.assets/p343_img1.png>){#fig-25-1 width=92%}

The Vivado design of this chapter is the same as in the "lwIP-based Echo Server Experiment" and is not repeated here. Only the Vitis project needs to be created.

## 25.3 Creating the Vitis Project {#ch25-s3}

1.  In Vitis, select an "Empty Application" and click "Finish", as shown below:

    ![Figure 25-2 Creating an "Empty Application"](<RK_7020_Vitis.assets/p343_img2.png>){#fig-25-2 width=92%}

2.  Open the "Board Support Package Settings" option; the steps are shown below:

    ![Figure 25-3 Steps to open "Board Support Package Settings"](<RK_7020_Vitis.assets/p343_img3.jpg>){#fig-25-3 width=92%}

3.  Next, in the "Board Support Package Settings" window, tick "lwip211" and "xilffs" to enable lwip and the file system, as shown below:

    []{#p344}

    ![Figure 25-4 Ticking the "lwip211" and "xilffs" options](<RK_7020_Vitis.assets/p344_img1.png>){#fig-25-4 width=92%}

4.  Finally, copy the Vitis source files from the supplied example project. The files to copy are as follows:

    ![Figure 25-5 Source files](<RK_7020_Vitis.assets/p344_img2.png>){#fig-25-5 width=92%}

    Copy the above code, then select QSPI\_UPDATA\_TCP/src and press "Ctrl+V".

    The main.c file and the platform files platform.h, platform\_config.h and platform\_zynq.c are the same as in the "LWIP echo server" experiment; they are the generic source files for using lwip. The remaining three source files are the main functional files of this experiment. Of these, qspips.c is the QSPI driver file, which mainly contains the QSPI initialization and the QSPI update functions; qspi\_remote\_update.c is the core file of the program, which implements the TCP server, receives the file sent by the client and responds to the client's commands; and qspi\_remote\_update.h is the header file that links qspi\_remote\_update.c with qspips.c. If you are interested in the code, you can study it on your own.

## 25.4 Download and Verification {#ch25-s4}

After connecting the development board and the JTAG interface, build the program, download it into the ZYNQ and open the serial terminal software. Once the program has been downloaded, it performs auto-negotiation.

1.  The serial terminal output is shown below:

    []{#p345}

    ![Figure 25-6 Printed output](<RK_7020_Vitis.assets/p345_img1.png>){#fig-25-6 width=92%}

    If the development board is connected to a router with a network cable, the DHCP server can assign an IP address to the board automatically; otherwise the default IP address 192.168.1.10 is used, with the configured port number 6789. The part in the red frame in the figure above shows that the QSPI was initialized successfully.

2.  Open the board network upgrade software supplied in the project directory. Its location is shown below:

    ![Figure 25-7 Location of the board network upgrade software](<RK_7020_Vitis.assets/p345_img2.png>){#fig-25-7 width=92%}

3.  Open the board update utility. Enter the IP address and port reported by the board, select TCP and choose the BIN file from the MIO experiment (Chapter 3). Click **Send**.

    []{#p346}

    ![Figure 25-8 Selecting the BIN file for the update](<RK_7020_Vitis.assets/p346_img1.png>){#fig-25-8 width=76%}

4.  After you click **Send**, wait for the transfer. The serial terminal may briefly display garbled characters. These do not affect the update. Once verification completes, the image is written to QSPI flash.

    ![Figure 25-9 Serial output during the upgrade](<RK_7020_Vitis.assets/p346_img2.png>){#fig-25-9 width=76%}

5.  After successful verification, set the board to boot from QSPI flash. The LEDs blink and the host terminal displays the messages shown below.

    []{#p347}

    ![Figure 25-10 Serial output after booting from the QSPI Flash](<RK_7020_Vitis.assets/p347_img1.png>){#fig-25-10 width=76%}

## 25.5 Chapter Summary {#ch25-s5}

In real applications, when the program cannot be written on site with the Vitis software, it can instead be made persistent by updating the QSPI Flash remotely over the network. This approach has many advantages, such as fast programming, support for remote updates and no need to plug and unplug a JTAG cable; its drawback is that it requires a network and network-related hardware.

The protocol for the remote network update can be TCP or UDP. Because TCP is more stable and reliable, we usually choose TCP to update the Flash remotely.

The client (PC side) sends the BOOT.bin file over TCP to the server side (the development board), which stores the BOOT.bin in the board's DDR. When the client has finished transferring the BOOT.bin file, it must send the update command (update) to the server side to move the BOOT.bin file from DDR into the Flash. Once the data has been moved into the Flash completely, we need to compare the size of the BOOT.bin file sent by the client with the size of the BOOT.bin received by the server side. If they differ, the client sends the clean command (clean) to invalidate the data transferred before, and then sends the BOOT.bin to the server side again.

[]{#p348}

# Chapter 26. Driving the LCD with the PS Hardware SPI Controller {#ch26}

## 26.1 Introduction {#ch26-s1}

An LCD is useful for displaying status information in an embedded system. The board includes a 1.47-inch color LCD with a resolution of 320 × 172 pixels. In this experiment we will use the PS to initialize the display and show color bars.

## 26.2 Hardware {#ch26-s2}

An N-channel MOSFET controls the backlight. It turns on by default at power-up. The `LCD_LED` signal can turn it off. The remaining LCD control signals connect to PL bank 33.

![Figure 26-1 Connections for the 1.47-inch LCD](<RK_7020_Vitis.assets/p348_img1.png>){#fig-26-1 width=92%}

Since the display connects to the PL, we could implement an SPI controller entirely in FPGA logic. For this demonstration we will route the PS hardware SPI controller through EMIO to the PL pins.

## 26.3 Creating the Vivado project {#ch26-s3}

Import the Tcl file from Hello World to recreate its block design.

1.  In the Zynq processing system, open **MIO Configuration**, enable **SPI 0** and select **EMIO**. This maps the PS SPI signals to PL pins.

    []{#p349}

    ![Figure 26-2 Routing SPI 0 through EMIO](<RK_7020_Vitis.assets/p349_img1.png>){#fig-26-2 width=92%}

2.  Besides the SPI bus, the LCD needs GPIO signals for reset (RES) and data/command selection (D/C). Enable **EMIO GPIO** and set **Width** to **2**.

    ![Figure 26-3 Configuring GPIO through EMIO](<RK_7020_Vitis.assets/p349_img2.png>){#fig-26-3 width=92%}

3.  Click **Run Block Automation**. Accept the defaults and click **OK** to finish configuring the ZYNQ7 Processing System.

    []{#p350}

    ![Figure 26-4 Running block automation](<RK_7020_Vitis.assets/p350_img1.png>){#fig-26-4 width=92%}

4.  Right-click `GPIO_0` and select **Make External**. Repeat for `SPI_0`.

    ![Figure 26-5 Exposing the interfaces](<RK_7020_Vitis.assets/p350_img2.png>){#fig-26-5 width=92%}

5.  Select **Create HDL Wrapper** for the block design to generate the Verilog file. Open the top-level module and examine the port declarations.

    ![Figure 26-6 Interface declarations](<RK_7020_Vitis.assets/p350_img3.png>){#fig-26-6 width=52%}

    The SPI signals are `spi_0_io0` (MOSI), `spi_0_io1_io` (MISO), SCK (clock) and SS, SS1 and SS2 (three chip selects). The original description lists backlight, reset and D/C for `GPIO_0_0`. The two-bit configuration above controls only reset and D/C.

6.  The LCD uses just one chip select. It needs MOSI (SDA), SCK (SCL) and SS (CS). Remove the unused ports outlined below.

    []{#p351}

    ![Figure 26-7 Removing the ports outlined in red](<RK_7020_Vitis.assets/p351_img1.png>){#fig-26-7 width=41%}

    Remove the associated internal buffers too. Leaving them connected to missing external ports causes errors.

    ![Figure 26-8 Removing the highlighted IOBUF instances](<RK_7020_Vitis.assets/p351_img2.png>){#fig-26-8 width=43%}

7.  Under RTL, open **Schematic** and use **I/O Ports** on the right to assign the SPI pins as shown. Alternatively, specify them in the constraints file.

    ![Figure 26-9 LCD pin constraints](<RK_7020_Vitis.assets/p351_img3.png>){#fig-26-9 width=92%}

8.  Click **Generate Bitstream** to synthesize the design and generate the bitstream.

[]{#p352}

## 26.4 Creating the Vitis project {#ch26-s4}

1.  Export an XSA file including the bitstream from Vivado. Create an **Empty Application** in Vitis.

    ![Figure 26-10 Creating an Empty Application](<RK_7020_Vitis.assets/p352_img1.png>){#fig-26-10 width=92%}

2.  Right-click the project's `src` directory and select **New → Source File**.

    ![Figure 26-11 Creating main.c](<RK_7020_Vitis.assets/p352_img2.png>){#fig-26-11 width=60%}

3.  Define the LCD control pins. PS GPIO numbering for EMIO starts at 54, so GPIO indices 0, 1 and 2 correspond to pins 54, 55 and 56. This design omits the PL backlight control pin, leaving the following two definitions.

    []{#p353}

    ```c
    #define EMIO_LCD_CD     54
    #define EMIO_LCD_RES    55
    ```

4.  Declare a pointer to the GPIO configuration structure. The device ID and base address come from the generated hardware parameters. Pass the ID to `XGpioPs_LookupConfig` and store the returned pointer in `ConfigPtr`. Use the configuration and base address to initialize the driver with `XGpioPs_CfgInitialize`.

    ```c
    void Lcd_Gpio_Init(void){
        XGpioPs_Config *ConfigPtr;

        ConfigPtr = XGpioPs_LookupConfig(GPIO_DEVICE_ID);
        XGpioPs_CfgInitialize(&Gpio, ConfigPtr,ConfigPtr->BaseAddr);

        XGpioPs_SetDirectionPin(&Gpio, EMIO_LCD_CD, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LCD_CD, 1);

        XGpioPs_SetDirectionPin(&Gpio, EMIO_LCD_RES, 1);
        XGpioPs_SetOutputEnablePin(&Gpio, EMIO_LCD_RES, 1);

        XGpioPs_WritePin(&Gpio, EMIO_LCD_CD, 0);
        XGpioPs_WritePin(&Gpio, EMIO_LCD_RES, 0);
    }
    ```

5.  Initialize SPI in the same way. Look up the hardware configuration and call `XSpiPs_CfgInitialize`. The clock divider passed to `XSpiPs_SetClkPrescaler` sets the SPI rate. Choose a divisor appropriate for your application.

    ```c
    void Lcd_Spi_Init(){
        XSpiPs_Config *SpiConfig;

        SpiConfig = XSpiPs_LookupConfig(SPI_DEVICE_ID);
        XSpiPs_CfgInitialize(&SpiInstance, SpiConfig,
                SpiConfig->BaseAddress);

        XSpiPs_SetOptions(&SpiInstance, XSPIPS_MASTER_OPTION |
                       XSPIPS_FORCE_SSELECT_OPTION);
        XSpiPs_SetClkPrescaler(&SpiInstance, XSPIPS_CLK_PRESCALE_64);
    }
    ```

6.  Copy the supplied `main.c` into `src`, build the program and download it to the Zynq device.

[]{#p354}

## 26.5 Download and verification {#ch26-s5}

Connect the board to JTAG, build the application and download it. The SPI LCD should show the following pattern.

![Figure 26-12 Color bars on the SPI LCD](<RK_7020_Vitis.assets/p354_img1.jpg>){#fig-26-12 width=90%}

## 26.6 Summary {#ch26-s6}

This example displays a simple color-bar pattern. As a further exercise, adapt the program to display images.

[]{#p355}

# Chapter 27. Testing USB Device Mode on the PS {#ch27}

## 27.1 Introduction {#ch27-s1}

Zynq supports both USB host and USB device (slave) operation. The board provides separate connectors for these roles. Most USB applications run under Linux, and relatively few examples cover bare-metal ARM operation. This chapter uses the USB device demo supplied with Vitis to walk through a complete test.

## 27.2 Hardware {#ch27-s2}

![Figure 27-1 USB connections on the development board](<RK_7020_Vitis.assets/p355_img1.png>){#fig-27-1 width=92%}

The USB circuitry connects directly to the PS. The wiring is fixed, so the hardware needs little configuration.

## 27.3 Creating the Vivado project {#ch27-s3}

Import the Tcl file from Hello World to recreate its block design.

1.  Enable USB0. The USB PHY reset signal connects to MIO13, so also enable **USB RST** on MIO. The tools select I2C reset by default as well. You can disable it.

    []{#p356}

    ![Figure 27-2 Configuring the Zynq USB peripheral](<RK_7020_Vitis.assets/p356_img1.png>){#fig-27-2 width=92%}

2.  Click **Run Block Automation**, keep the defaults and click **OK** to finish configuring the ZYNQ7 Processing System.

    ![Figure 27-3 Bringing out the Zynq peripheral connections](<RK_7020_Vitis.assets/p356_img2.png>){#fig-27-3 width=85%}

Select **Create HDL Wrapper** for the block design to generate the Verilog wrapper file. Continue with the Vitis project.

## 27.4 Creating the Vitis project {#ch27-s4}

1.  Export an XSA file that includes the bitstream from Vivado. In Vitis, create an **Empty Application**.

    []{#p357}

    ![Figure 27-4 Creating an Empty Application](<RK_7020_Vitis.assets/p357_img1.png>){#fig-27-4 width=92%}

2.  We only need the board support package from the empty project. Expand the BSP and locate the `usbps` driver on the right.

    ![Figure 27-5 Importing the USB0 example](<RK_7020_Vitis.assets/p357_img2.png>){#fig-27-5 width=92%}

    Click **Import Examples** and select the example shown below.

    ![Figure 27-6 Selecting the USB example](<RK_7020_Vitis.assets/p357_img3.png>){#fig-27-6 width=92%}

    Vitis imports the demo automatically.

    []{#p358}

    ![Figure 27-7 Imported demo](<RK_7020_Vitis.assets/p358_img1.png>){#fig-27-7 width=57%}

Build the program, then test it on the board.

## 27.5 Download and verification {#ch27-s5}

Connect the PC to the board's JTAG port with a USB cable and download the program to the Zynq. Once the download finishes, connect a second cable to the board's USB Slave port. This is the white cable in the photo.

![Figure 27-8 Connecting the USB Slave port](<RK_7020_Vitis.assets/p358_img2.jpg>){#fig-27-8 width=64%}

The PC detects a 1 MB USB drive and asks whether to format it. Check that the selected drive is the new 1 MB device, then format it.

[]{#p359}

![Figure 27-9 Detecting the USB device](<RK_7020_Vitis.assets/p359_img1.png>){#fig-27-9 width=92%}

The PC now shows a 1 MB virtual USB drive backed by DDR RAM. You can copy and paste files as on a conventional USB drive. **The drive loses all data when power is removed. Keep important files elsewhere.**

![Figure 27-10 The formatted 1 MB virtual drive](<RK_7020_Vitis.assets/p359_img2.png>){#fig-27-10 width=92%}

To change the capacity, edit `storage.h`. Keep the size well below the board's total DDR capacity. For example, setting the value to `0xFF0000` gives a virtual drive of approximately 16 MB.

![Figure 27-11 Changing the virtual drive capacity](<RK_7020_Vitis.assets/p359_img3.png>){#fig-27-11 width=92%}

## 27.6 Summary {#ch27-s6}

Many USB devices require drivers, so Linux is a common environment for USB applications. This bare-metal example introduces USB device operation. Further experiments under Linux can explore driver support in more detail.

[]{#p360}

# Chapter 28. MIPI Capture and Display Based on the AN5641 {#ch28}

## 28.1 Introduction {#ch28-s1}

The MIPI Alliance (Mobile Industry Processor Interface Alliance) has developed a set of interface standards for mobile devices, including CSI for camera capture and DSI for displays. This experiment uses a camera, so we focus on CSI. The CSI implementation used here consists of a physical layer (D-PHY) and a protocol layer (CSI-2).

### 28.1.1 MIPI Physical Layer (D-PHY) {#ch28-s1-1}

The figure below shows the physical layer. Dp/Dn form a differential pair. The interface supports two modes. Low-power (LP) mode uses a voltage swing of 1.2 V and allows the interface to enter the Sleep state or switch between states. High-speed (HS) mode uses a voltage swing of 200 mV and primarily carries image data. The D-PHY switches between these modes and converts serial data to parallel data.

![Figure 28-1 MIPI physical layer structure](<RK_7020_Vitis.assets/p360_img1.jpg>){#fig-28-1 width=59%}

### 28.1.2 MIPI Protocol Layer (CSI-2) {#ch28-s1-2}

The figure below shows the protocol layer. CSI-2 processes the parallel data from the D-PHY by reordering the bits and parsing long and short packets to extract the image data.

[]{#p361}

![Figure 28-2 MIPI protocol layer structure](<RK_7020_Vitis.assets/p361_img1.png>){#fig-28-2 width=91%}

The CSI-2 protocol layer uses two main packet types. Short packets provide synchronization information, such as the start of a frame and line numbers. The figure below shows the short packet format.

![Figure 28-3 MIPI short packet transfer](<RK_7020_Vitis.assets/p361_img2.jpg>){#fig-28-3 width=58%}

Long packets primarily carry image data. The Data ID field specifies the image format, such as RGB888, RGB565, or RAW10. The figure below shows the long packet format.

[]{#p362}

![Figure 28-4 MIPI long packet data transfer](<RK_7020_Vitis.assets/p362_img1.png>){#fig-28-4 width=92%}

## 28.2 Creating the Vivado Project {#ch28-s2}

To create the Vivado block design (BD) for this experiment quickly, import the Tcl file saved in the “Hello World” experiment. Then add the IP cores for MIPI capture and display to this base design.

The OV5640 camera supplies RAW10 data over a two-lane MIPI interface. The MIPI CSI-2 module decodes the protocol and outputs an AXI4-Stream (AXIS) data stream. The Bayer-to-RGB module converts the raw data to RGB. The data then passes through gamma correction and other processing modules before reaching the VDMA, which transfers it to the HP port.

1.  To add the example IP files to Vivado, open the Tools menu and select Settings as shown below.

    []{#p363}

    ![Figure 28-5 Clicking Settings](<RK_7020_Vitis.assets/p363_img1.png>){#fig-28-5 width=72%}

2.  Add the supplied IP files to Vivado as shown below.

    ![Figure 28-6 Adding the IP to Vivado](<RK_7020_Vitis.assets/p363_img2.png>){#fig-28-6 width=92%}

3.  Add the MIPI CSI-2 Rx Subsystem IP core as shown below.

    ![Figure 28-7 Adding the MIPI CSI-2 Rx Subsystem IP](<RK_7020_Vitis.assets/p363_img3.png>){#fig-28-7 width=49%}

    Configure the MIPI CSI-2 Rx Subsystem IP core as shown below.

    []{#p364}

    ![Figure 28-8 Configuring the MIPI CSI-2 Rx Subsystem IP core](<RK_7020_Vitis.assets/p364_img1.png>){#fig-28-8 width=92%}

4.  Add the Sensor Demosaic and Gamma correction modules. Set the display resolution in both modules as shown below.

    ![Figure 28-9 Configuring the Sensor Demosaic IP core parameters](<RK_7020_Vitis.assets/p364_img2.png>){#fig-28-9 width=92%}

    []{#p365}

    ![Figure 28-10 Configuring the Gamma IP core parameters](<RK_7020_Vitis.assets/p365_img1.png>){#fig-28-10 width=92%}

5.  Add the AXI4-Stream Subset Converter IP core. Testing showed that the red and blue components of the RGB image data must be swapped. Configure the converter to reorder the data as shown below.

    ![Figure 28-11 Configuring the Subset Converter IP core parameters](<RK_7020_Vitis.assets/p365_img2.png>){#fig-28-11 width=92%}

6.  Add two VDMA IP cores. VDMA 0 stores the incoming MIPI camera data, and the other VDMA supplies the HDMI display. Configure both cores as shown below.

    ```{=typst}
    #block(breakable: false, width: 100%)[
    #set align(center)
    ```

    []{#p366}

    ![](<RK_7020_Vitis.assets/p366_img1.png>){width=92%}

    ![Figure 28-12 Configuring the transmit VDMA IP core](<RK_7020_Vitis.assets/p366_img2.png>){#fig-28-12 width=92%}

    ```{=typst}
    ]
    ```

    ```{=typst}
    #block(breakable: false, width: 100%)[
    #set align(center)
    ```

    ![](<RK_7020_Vitis.assets/p366_img3.png>){width=81%}

    ![Figure 28-13 Configuring the receive VDMA IP core](<RK_7020_Vitis.assets/p366_img4.png>){#fig-28-13 width=82%}

    ```{=typst}
    ]
    ```

7.  Connect the key signals of the MIPI IP core’s output data stream as indicated by the green lines below.

    []{#p367}

    ![Figure 28-14 Connecting the key signals](<RK_7020_Vitis.assets/p367_img1.png>){#fig-28-14 width=92%}

8.  In the ZYNQ core settings, route I2C0 and I2C1 through EMIO as shown below. These interfaces configure the MIPI camera and HDMI output.

    ![Figure 28-15 Routing I2C0 and I2C1 through EMIO](<RK_7020_Vitis.assets/p367_img2.png>){#fig-28-15 width=92%}

9.  Add one EMIO GPIO to enable the camera as shown below.

    ![Figure 28-16 Enabling one EMIO GPIO](<RK_7020_Vitis.assets/p367_img3.png>){#fig-28-16 width=92%}

10. Enable two HP ports as shown below, one to receive camera data and the other to transmit it.

    []{#p368}

    ![Figure 28-17 Enabling two HP interfaces](<RK_7020_Vitis.assets/p368_img1.png>){#fig-28-17 width=92%}

11. Configure the PS to supply three clocks to the PL at 100 MHz, 150 MHz, and 200 MHz. The MIPI IP core uses the 200 MHz clock as its reference. The figure below shows the clock settings in the ZYNQ IP core.

    ![Figure 28-18 Configuring the clocks supplied by the PS to the PL](<RK_7020_Vitis.assets/p368_img2.png>){#fig-28-18 width=92%}

12. Add a 2-bit AXI GPIO to indicate the current status of the MIPI camera as shown below.

    ![Figure 28-19 Adding the 2-bit AXI GPIO](<RK_7020_Vitis.assets/p368_img3.png>){#fig-28-19 width=92%}

13. Add the AXI DynClk and rgb2dvi modules. You imported the custom IP into Vivado at the start of the experiment. Use a 100 MHz reference clock for the clock synchronization module. Connect it as shown below.

    []{#p369}

    ![Figure 28-20 Adding the clock generator and HDMI output IP](<RK_7020_Vitis.assets/p369_img1.png>){#fig-28-20 width=60%}

14. Connect the MIPI CSI-2 refclk input to the 200 MHz clock output of the ZYNQ device as shown below.

    ![Figure 28-21 Connecting the ZYNQ clock output to the MIPI reference clock input](<RK_7020_Vitis.assets/p369_img2.png>){#fig-28-21 width=60%}

15. Enable IRQ\_F2P to receive interrupts from the PL.

    ![Figure 28-22 Configuring the interrupt output from the PL](<RK_7020_Vitis.assets/p369_img3.png>){#fig-28-22 width=92%}

16. Add the Video Timing Controller (VTC) to generate video timing signals. In the VTC settings, select Enable Generation to generate output timing signals and expose the vtiming\_out bus. Selecting Enable Detection enables input timing detection and exposes the vtiming\_in bus. Leave this option disabled as shown below because the VTC is used for video output.

    []{#p370}

    ![Figure 28-23 Setting up the timing controller](<RK_7020_Vitis.assets/p370_img1.png>){#fig-28-23 width=92%}

17. Configure the AXI4-Stream to Video Out controller as shown below. Set Clock Mode to Independent because the AXI4-Stream and video clocks in this experiment are asynchronous. The Common setting is for synchronous clocks. The Timing Mode setting determines how the VTC operates. In Slave mode, the VTC acts as the timing slave, and the Video Out module controls its timing output via the clock enable signal. In Master mode, the VTC acts as the timing master and operates independently of Video Out.

    ![Figure 28-24 Selecting the timing controller](<RK_7020_Vitis.assets/p370_img2.png>){#fig-28-24 width=49%}

    []{#p371}

    ![Figure 28-25 Configuring the timing controller](<RK_7020_Vitis.assets/p371_img1.png>){#fig-28-25 width=92%}

18. Connect the clock signals shown below. Vivado may be unable to connect them automatically.

    ![Figure 28-26 Connecting clock signals that may require manual wiring](<RK_7020_Vitis.assets/p371_img2.png>){#fig-28-26 width=92%}

19. Add a Concat IP core and use it to combine the interrupt signals as shown below.

    ![Figure 28-27 Setting up the Concat IP](<RK_7020_Vitis.assets/p371_img3.png>){#fig-28-27 width=92%}

20. To display status information while the MIPI interface is active, configure a GP Master interface in the ZYNQ IP core. Enable one GP interface and one reset signal as shown below.

    []{#p372}

    ![Figure 28-28 Enabling the GP interface](<RK_7020_Vitis.assets/p372_img1.png>){#fig-28-28 width=92%}

    ![Figure 28-29 Enabling RST for CLK 0](<RK_7020_Vitis.assets/p372_img2.png>){#fig-28-29 width=92%}

21. Connect the interrupt signals as shown below.

    ![Figure 28-30 Connecting the ZYNQ interrupt](<RK_7020_Vitis.assets/p372_img3.png>){#fig-28-30 width=92%}

22. Connect the clock synchronization module as shown below.

    []{#p373}

    ![Figure 28-31 Connecting the output clock of the clock synchronization module](<RK_7020_Vitis.assets/p373_img1.png>){#fig-28-31 width=92%}

23. Use Vivado’s connection automation to connect the remaining modules. Check the completed design for errors. Once it passes validation, assign the hardware pin constraints. Pay particular attention to the special constraints shown below.

    ![Figure 28-32 Enabling pull-ups on the MIPI camera’s I2C lines and setting the LVDS reference voltage for Bank 13](<RK_7020_Vitis.assets/p373_img2.png>){#fig-28-32 width=76%}

    See the example project for the MIPI pin constraints.

## 28.3 Creating the Vitis Project {#ch28-s3}

1.  In Vivado, export an XSA file that includes the bitstream (BIT file). In Vitis, create an Empty Application as shown below.

    ![Figure 28-33 Creating the Empty Application](<RK_7020_Vitis.assets/p373_img3.png>){#fig-28-33 width=92%}

2.  Copy the files from the example project’s Source folder to the application’s src folder.

    []{#p374}

    ![Figure 28-34 Adding the example code](<RK_7020_Vitis.assets/p374_img1.png>){#fig-28-34 width=79%}

    Extend the VDMA example to initialize the camera and configure VDMA. First reset the camera and initialize the I2C interface as shown below.

    ![Figure 28-35 Initializing the OV5640](<RK_7020_Vitis.assets/p374_img2.png>){#fig-28-35 width=77%}

3.  Finally, configure the MIPI camera and start the camera’s VDMA transfer using the C code below.

    []{#p375}

    ![Figure 28-36 Configuring the OV5640 camera and starting the transfer](<RK_7020_Vitis.assets/p375_img1.png>){#fig-28-36 width=92%}

4.  The program supports 720p at 60 fps and 1080p at 30 fps. To switch to 1080p, set the P1080 macro to 1 in config.h as shown below.

    ![Figure 28-37 Configuring the display resolution](<RK_7020_Vitis.assets/p375_img2.png>){#fig-28-37 width=59%}

## 28.4 Download and Verification {#ch28-s4}

**Warning! Check the orientation of the ribbon cable before connecting it. Do not insert it backwards!**

[]{#p376}

![Figure 28-38 Camera ribbon cable connection](<RK_7020_Vitis.assets/p376_img1.jpg>){#fig-28-38 width=92%}

![Figure 28-39 Ribbon cable fully seated in the camera connector](<RK_7020_Vitis.assets/p376_img2.jpg>){#fig-28-39 width=92%}

[]{#p377}

![Figure 28-40 Connecting the ribbon cable to the board](<RK_7020_Vitis.assets/p377_img1.jpg>){#fig-28-40 width=58%}

![Figure 28-41 Ribbon cable connected to the board](<RK_7020_Vitis.assets/p377_img2.jpg>){#fig-28-41 width=52%}

Connect the PC to the development board’s JTAG interface via USB and download the program to the ZYNQ device. After a short delay, the serial terminal displays the current status as shown below.

![Figure 28-42 Serial port output](<RK_7020_Vitis.assets/p377_img3.png>){#fig-28-42 width=92%}

At the same time, LED2 on the PL side of the board starts blinking, and the monitor displays the video shown below.

[]{#p378}

![Figure 28-43 Video stream output on the monitor](<RK_7020_Vitis.assets/p378_img1.jpg>){#fig-28-43 width=71%}

## 28.5 Chapter Summary {#ch28-s5}

MIPI is a complex protocol. This chapter covered the basic steps for operating a MIPI camera. A deeper understanding of MIPI is essential for further work in imaging.

[]{#p379}

# Chapter 29. Testing the CAN Ports on the PL Side {#ch29}

## 29.1 Introduction {#ch29-s1}

Controller Area Network (CAN) is an ISO-standardized serial communication protocol. Automotive manufacturers developed electronic control systems to improve safety, comfort and convenience while reducing emissions and cost. The systems exchanged different kinds of data and had different reliability requirements. Using several buses increased the amount of wiring. Designers needed to reduce the wiring harness and exchange large volumes of data quickly across local networks.

Bosch in Germany introduced CAN to the automotive industry in the late 1980s. As electronic features proliferated, communication among controllers became more complex and required more signal wires. The designers addressed both problems with a shared bus to which all the devices could connect. In 1993, CAN became an international standard under ISO 11898 for high-speed applications and ISO 11519 for low-speed applications.

CAN is a multi-master serial bus designed for high bit rates, resistance to electromagnetic interference and error detection. The original manual quotes up to 50 kbit/s over 10 km. Its real-time performance and reliability have led to widespread use in industrial automation, ships, medical devices and industrial equipment.

## 29.2 Hardware {#ch29-s2}

Two SN65HVD230DR transceivers convert the Zynq signals to the differential signals required by CAN. The transceivers connect to PL pins, so the PS controllers must use EMIO.

![Figure 29-1 CAN schematic](<RK_7020_Vitis.assets/p379_img1.png>){#fig-29-1 width=92%}

[]{#p380}

## 29.3 Creating the Vivado project {#ch29-s3}

Import the Tcl file saved in the Hello World experiment to restore the basic block design. Enable the CAN interfaces through EMIO as shown below.

![Figure 29-2 Enabling the Zynq CAN interfaces](<RK_7020_Vitis.assets/p380_img1.png>){#fig-29-2 width=92%}

Assign the physical pins, generate the bitstream and export the hardware to Vitis.

## 29.4 Creating the Vitis project {#ch29-s4}

1.  Export an XSA file that includes the bitstream from Vivado. Select **Empty Application** in Vitis.

    ![Figure 29-3 Creating an Empty Application](<RK_7020_Vitis.assets/p380_img2.png>){#fig-29-3 width=92%}

2.  Create the `CAN_TEST` project and import `xcanps_polled_example`. The original example tests internal loopback on a single CAN interface.

    []{#p381}

    We will modify it to put both interfaces in **Normal Mode** and connect them externally for the loopback test. Import the example as shown below.

    ![Figure 29-4 Importing a CAN example](<RK_7020_Vitis.assets/p381_img1.png>){#fig-29-4 width=92%}

    ![Figure 29-5 Selecting the CAN loopback example](<RK_7020_Vitis.assets/p381_img2.png>){#fig-29-5 width=92%}

3.  Extend the initialization code to configure both CAN controllers and set each to normal mode before running the loopback test.

    ![Figure 29-6 Initializing the CAN devices](<RK_7020_Vitis.assets/p381_img3.png>){#fig-29-6 width=62%}

4.  []{#p382}Add the CAN driver calls to `main`.

    ![Figure 29-7 Adding the loopback test](<RK_7020_Vitis.assets/p382_img1.png>){#fig-29-7 width=92%}

5.  In `CanLoopback`, CAN0 sends a frame. CAN1 receives it and compares the data with the transmitted data. Clear `RxBuffer` and reverse the direction. CAN1 now sends a frame and CAN0 receives and checks it. This completes the test.

    []{#p383}

    ![Figure 29-8 The CanLoopback function](<RK_7020_Vitis.assets/p383_img1.png>){#fig-29-8 width=92%}

## 29.5 Download and verification {#ch29-s5}

1.  Use jumper wires to connect CAN0 H to CAN1 H and CAN0 L to CAN1 L.

    []{#p384}

    ![Figure 29-9 Connecting the H and L terminals of the two ports](<RK_7020_Vitis.assets/p384_img1.jpg>){#fig-29-9 width=55%}

2.  Connect the PC to the board's JTAG interface over USB and download the application to the Zynq. Wait for the serial terminal to display the results.

    ![Figure 29-10 CAN port test results in the serial terminal](<RK_7020_Vitis.assets/p384_img2.png>){#fig-29-10 width=92%}

    The terminal gives a basic test result. For a detailed check, use the Vitis debugger to inspect registers and buffers.

3.  Select **Debug As** to enter debug mode.

    []{#p385}

    ![Figure 29-11 Entering debug mode](<RK_7020_Vitis.assets/p385_img1.png>){#fig-29-11 width=92%}

4.  Add the transmit and receive buffers to the **Memory** view.

    ![Figure 29-12 Adding the transmit buffer](<RK_7020_Vitis.assets/p385_img2.png>){#fig-29-12 width=92%}

    ![Figure 29-13 Adding the receive buffer](<RK_7020_Vitis.assets/p385_img3.png>){#fig-29-13 width=92%}

5.  In `CanLoopback`, set a breakpoint at `SendFrame`.

    []{#p386}

    ![Figure 29-14 Setting the transmit breakpoint](<RK_7020_Vitis.assets/p386_img1.png>){#fig-29-14 width=92%}

6.  Click **Run**.

    ![Figure 29-15 Running the program](<RK_7020_Vitis.assets/p386_img2.png>){#fig-29-15 width=92%}

7.  When execution reaches the breakpoint, set another breakpoint at `RecvFrame`.

    ![Figure 29-16 Setting the receive breakpoint](<RK_7020_Vitis.assets/p386_img3.png>){#fig-29-16 width=92%}

8.  Click **Run** again to inspect the data in `TxFrame`.

    ![Figure 29-17 Transmitted data](<RK_7020_Vitis.assets/p386_img4.png>){#fig-29-17 width=84%}

9.  Press F6 to step through the code and inspect the received data in `RxFrame`. This completes the transfer from CAN0 to CAN1.

    []{#p387}

    ![Figure 29-18 Received data](<RK_7020_Vitis.assets/p387_img1.png>){#fig-29-18 width=82%}
