---
title: "RK-ZYNQ7020-F FPGA Development Tutorial"
lang: en
---

```{=typst}
#set figure(numbering: none)
#show raw.where(block: true): it => {
  if it.text.replace("\t", "    ").split("\n").any(l => l.len() >= 79) {
    set text(size: 7.1pt)
    it
  } else { it }
}
```

[]{#p1}

*(Page 1 of the original is the cover page: "RK-XC7Z020 FPGA Development Tutorial". This document uses the full board name in its title.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date | Description |
|:--------|:-----|:------------|
| V0.1 | 2024.10.22 | Initial release |

[]{#p3}

[]{#p4}

[]{#p5}

[]{#p6}

*(Pages 3–6 of the original hold the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

[]{#p7}

# Chapter 1. Getting to Know Zynq {#ch1}

This chapter introduces the development board hardware, its functions and features. Please read the precautions carefully to avoid damaging the board through improper use.

## 1.1 Introduction to Zynq {#ch1-s1}

By the early 2000s, FPGA development had reached a bottleneck. Simply increasing capacity could no longer meet the needs of a growing range of applications. Customers wanted better performance for the price, and programmable gate arrays gradually evolved into programmable systems on a chip with complex functions.

In April 2010, Xilinx introduced the Zynq-7000 family of programmable systems on a chip as the industry's first extensible processing platform. It was designed to deliver the computing power required by high-end embedded applications such as video surveillance, automotive driver assistance and factory automation. This ARM-based SoC combines high performance, low power consumption and multicore processing for complex embedded systems.

The full name is Zynq-7000 All Programmable SoC. It combines a dual-core ARM Cortex-A9 processor with conventional field-programmable gate array (FPGA) logic. The programmable logic is based on the Xilinx 28 nm 7 series FPGA architecture. The number 7000 reflects this connection and leaves room to name future devices in the family.

What is a system on a chip (SoC)? An electronic system typically consists of several functional blocks such as a processor, interfaces, memory and analog-to-digital converters. Each block can be implemented as a separate device and mounted on a printed circuit board (PCB) to form a system on a board.

![Figure 1-1 System on a board](<RK_7020_FPGA.assets/p7_img1.png>){#fig-1-1 width=62%}

[]{#p8}

The green rectangle in Figure 1-1 represents the PCB. The smaller colored rectangles represent functional blocks such as memory. Each block occupies a separate silicon chip. Metal traces on the PCB connect these chips to form a complete system. In an SoC, a single silicon chip implements the entire system.

![Figure 1-2 System on a chip](<RK_7020_FPGA.assets/p8_img1.jpg>){#fig-1-2 width=55%}

Figure 1-2 shows the memory, processing, logic and interface blocks on one chip. Integrating these blocks reduces cost and allows faster, more secure data transfer between units. Other benefits include higher overall speed, lower power consumption, smaller size and improved reliability.

Originally, the term SoC referred specifically to application-specific integrated circuits (ASICs). Processors for PCs, tablets and smartphones are familiar examples. ASIC-based SoCs have two main drawbacks. Development takes a long time and costs a great deal, and the finished design offers little flexibility. The high nonrecurring engineering costs make this approach practical mainly for high-volume products with limited lifetimes. ASICs are a poor fit for low- and medium-volume products and for markets where flexibility and easy upgrades are critical to a quick launch.

A system on a programmable chip (SOPC) offers a more flexible solution. Here, an FPGA serves as a reconfigurable platform for the SoC. You can reconfigure it to implement different system functions, including embedded processors. This flexibility makes system upgrades easier than with an ASIC.

[]{#p9}

Xilinx took the SOPC concept further with Zynq, which it calls an All Programmable SoC (APSoC). Zynq combines the software programmability of a processor with the hardware programmability of an FPGA for high performance, flexibility and scalability.

Zynq consists of a processing system (PS) built around a dual-core ARM Cortex-A9 and programmable logic (PL) equivalent to an FPGA.

![Figure 1-3 Simplified Zynq architecture](<RK_7020_FPGA.assets/p9_img1.png>){#fig-1-3 width=64%}

In Figure 1-3, the PL is the FPGA portion and the PS is the ARM-based SoC portion. The ARM Cortex-A9 is an application processor capable of running an operating system such as Linux. The PL uses the Xilinx 7 series FPGA architecture. The industry-standard AXI interface provides a high-bandwidth, low-latency connection between the two. Each can perform the tasks it handles best without the interface overhead of two separate devices. Integration also reduces physical size and overall cost.

## 1.2 Zynq Device Names {#ch1-s2}

The development board uses the XC7Z020-CLG484-2. Understanding the Xilinx part number will help you select devices for future designs.

The following illustration from the Xilinx documentation uses a Zynq-7000 device as an example. Artix-7, Kintex-7 and Virtex-7 follow similar naming conventions.

[]{#p10}

![Figure 1-4 Zynq-7000 device naming convention](<RK_7020_FPGA.assets/p10_img1.png>){#fig-1-4 width=90%}

Consider the board's Zynq-7020, designated XC7Z020-CLG484-2. XC identifies Xilinx, 7 denotes the 7 series and Z identifies Zynq. The value index, 020, indicates the relative resources available on the device. Higher values generally indicate more resources. CLG484 identifies the package, with CLG specifying the package technology and 484 the package pin count. The speed grade is −2.

A suffix such as I specifies the temperature grade. The tutorial lists three grades.

- C (commercial) — 0 °C to +85 °C

- E (extended) — 0 °C to +100 °C

- I (industrial) — −40 °C to +125 °C

Thus the board has a Xilinx Zynq-7000 family device, model 7020, with a 484-pin CLG package and speed grade −2.

## 1.3 Zynq Overview {#ch1-s3}

### 1.3.1 Programmable Logic {#ch1-s3-1}

The PL corresponds to a Xilinx 7 series FPGA. In the XC7Z020 on this board, it is equivalent to an Artix-7 FPGA.

An FPGA typically has six basic elements — programmable I/O cells, programmable logic cells, low-level embedded function blocks, routing resources, block RAM and dedicated hard IP cores.

[]{#p11}

![Figure 1-5 Basic internal structure of an FPGA](<RK_7020_FPGA.assets/p11_img1.png>){#fig-1-5 width=70%}

Block RAM architecture varies by vendor and device family. Zynq-7000 block RAM (BRAM) is equivalent to that of Xilinx 7 series FPGAs. It can implement RAM, ROM and first-in, first-out (FIFO) buffers. Each block stores up to 36 Kb and can operate as one 36 Kb RAM or two independent 18 Kb RAMs. At the default word width of 18 bits, a full block holds 2,048 words. You can reshape it into more, narrower words (4,096 × 9 or 8,192 × 4 bits) or fewer, wider words (1,024 × 36 or 512 × 72 bits). Combining multiple blocks increases capacity.

![Figure 1-6 Block RAM architecture in an FPGA](<RK_7020_FPGA.assets/p11_img2.png>){#fig-1-6 width=65%}

You can also configure lookup tables (LUTs) as RAM, ROM or FIFO storage. This technique is known as distributed RAM. Consider the number and configurations of block RAMs when selecting a device for your design.

Dedicated hard cores differ from the low-level embedded function blocks discussed above. They serve more specialized purposes and are available only in certain devices. One example in the Zynq PL is a mixed-signal block called the XADC.

[]{#p12}

The XADC hard core contains two analog-to-digital converters (ADCs), an analog multiplexer and on-chip temperature and voltage sensors. It can monitor die temperature and supply voltages and measure external analog voltages.

The PL in any Zynq device can operate as a standalone FPGA. The development flow is the same as for a conventional FPGA.

### 1.3.2 Processing System {#ch1-s3-2}

Zynq is a processor-centric system. You can treat the PL as a peripheral and access IP cores through AXI (Advanced eXtensible Interface). AXI connects IP cores to the processor, linking the PL and PS. A key feature of the Zynq-7000 family is its complete ARM processing system with an integrated memory controller and numerous peripherals. The Cortex-A9 can operate independently of the PL. Separate supply circuits allow independent power management of the PS and PL.

The hard processor in Zynq is a dedicated, optimized circuit on the silicon die, enabling high performance. It can also work alongside a soft processor implemented in PL logic.

The ARM processors and associated processing resources form the application processing unit (APU). The PS also includes peripheral interfaces, cache memory, memory interfaces, interconnects and clock generation circuitry. The diagram highlights the APU in red.

![Figure 1-7 Processing system](<RK_7020_FPGA.assets/p12_img1.png>){#fig-1-7 width=84%}

[]{#p13}

#### APU {.unnumbered .unlisted}

![Figure 1-8 Simplified APU block diagram](<RK_7020_FPGA.assets/p13_img1.png>){#fig-1-8 width=65%}

The APU contains two ARM processor cores. Each has a NEON™ media processing engine (MPE), a floating-point unit (FPU), a memory management unit (MMU) and a level 1 cache split into instruction and data caches. The cores share the level 2 cache and, further downstream, on-chip memory (OCM). The snoop control unit (SCU) bridges the ARM cores to the level 2 cache and OCM. It also handles part of the interface to the PL, omitted from the figure.

#### External interfaces {.unnumbered .unlisted}

As Figure 1-7 shows, the PS provides interfaces to both the PL and external devices. Most external connections use multiplexed input/output (MIO). Its 54 configurable pins let you assign peripheral functions as needed. For additional connections, extended MIO (EMIO) routes signals through the PL I/O resources instead of directly from the PS to external pins.

| I/O interface | Description |
|:---|:---|
| SPI (×2) | Serial Peripheral Interface, a widely used four-pin serial interface supporting master and slave operation. |
| I²C (×2) | Compatible with revision 2 of the I²C bus specification. Supports master and slave modes. |
| CAN (×2) | Controller Area Network controllers compatible with ISO 11898-1, CAN 2.0A and CAN 2.0B. |
| UART (×2) | Universal asynchronous receiver/transmitter for low-speed serial modem connections. Often used to connect to a terminal on a host PC. |
| GPIO | General-purpose input/output arranged in four 32-bit banks. |
| SD (×2) | Interfaces to SD memory cards. |
| USB (×2) | USB 2.0 host, device or On-The-Go (OTG) operation. OTG allows switching between host and device modes. |
| Ethernet (×2) | Ethernet MAC peripherals supporting 10 Mbps, 100 Mbps and 1 Gbps. |

[]{#p14}

#### Memory interfaces {.unnumbered .unlisted}

The Zynq-7000 SoC memory interface unit contains a dynamic memory controller and several static memory interface modules. The dynamic controller supports DDR3, DDR3L, DDR2 and LPDDR2. Static memory interfaces support NAND flash, Quad SPI flash, a parallel data bus and parallel NOR flash.

#### On-chip memory {.unnumbered .unlisted}

The device contains 256 KB of RAM (OCM) and 128 KB of boot ROM. OCM has two 64-bit AXI slave ports. One is dedicated to CPU and ACP access through the APU's SCU. All other bus masters in the PS and PL share the second port. The nonvolatile boot ROM contains drivers for the configuration devices supported by Zynq. It is reserved for booting and is inaccessible to users.

#### AXI interfaces {.unnumbered .unlisted}

Integrating a high-performance ARM Cortex-A series processor and FPGA on one die reduces size, power consumption and design risk while increasing design flexibility. The interconnect between these two technologies is critical. A bottleneck between the Cortex-A9 and the FPGA would negate much of the performance gain. Understanding AXI is therefore essential to working with Zynq.

AXI is a high-performance, high-bandwidth, low-latency on-chip bus protocol in ARM's Advanced Microcontroller Bus Architecture (AMBA). AXI4 defines three interface types.

- **AXI4** is a high-performance memory-mapped interface.

- **AXI4-Lite** simplifies AXI4 for small memory-mapped transfers.

- **AXI4-Stream** transfers high-speed data streams without memory mapping.

In a memory-mapped protocol, each read or write transaction issued by a master specifies an address in the system address space. The address identifies the target of the operation.

AXI4 supports burst transfers for high-speed addressed operations such as processor access to memory. Nine AXI interfaces, each with several channels, form the principal links between the PS and PL. The diagram shows the internal PS interconnect and its connections to the PL.

![Figure 1-9 AXI interconnect between PS and PL](<RK_7020_FPGA.assets/p14_img1.png>){#fig-1-9 width=80%}

[]{#p15}

The following figure summarizes the interfaces in Figure 1-9.

![Figure 1-10 AXI interfaces between PS and PL](<RK_7020_FPGA.assets/p15_img1.png>){#fig-1-10 width=90%}

Figure 1-10 describes each interface and identifies its master and slave. The master controls the bus and initiates transactions. The slave responds. The first letter of an interface name indicates the role of the PS. M means the PS is the master and S means it is the slave.

The nine interfaces fall into three groups.

- **General-purpose AXI (GP).** Four unbuffered 32-bit interfaces provide direct paths for low- to medium-speed communication. The PS is master on two and the PL on the other two.

- **Accelerator coherency port (ACP).** A single asynchronous 64-bit link connects the PL to the SCU in the APU. It maintains coherency between the APU caches and PL components. The PL is the master.

- **High-performance ports (HP).** Four FIFO-buffered interfaces support bulk reads and writes for high-speed communication between the PL and memory in the PS. Each is 32 or 64 bits wide. The PL is master on all four.

Each bus comprises a group of signals used for AXI transactions. Later chapters cover the AXI4 protocol in detail.

[]{#p16}

# Chapter 2. Zynq Development Board Precautions {#ch2}

This chapter introduces the hardware resources on the board and explains the precautions to take before starting the exercises.

## 2.1 Zynq I/O Assignments {#ch2-s1}

The main device is an XC7Z020CLG484-2. The XC7Z020 provides six user banks (one more than the XC7Z010) and up to 253 user I/Os. Understanding how pins are grouped helps you plan assignments and avoid hardware errors. We will examine PL and PS I/O separately.

### 2.1.1 PL I/O Assignments {#ch2-s1-1}

As on a conventional FPGA, you can assign PL signals to a variety of pins. The XC7Z020 groups PL I/Os into banks 13, 33, 34 and 35. All pins in a bank share a supply voltage, but banks can use different voltages. On this board banks 13 and 33 use 3.3 V, while banks 34 and 35 use 2.5 V. In the supply circuit below, ADJ1 is 2.5 V and ADJ2 is 3.3 V.

![Figure 2-1 Supply voltages for user banks](<RK_7020_FPGA.assets/p16_img1.png>){#fig-2-1 width=78%}

Consider bank 33 as an example. The following schematic shows connections to several peripherals, including Ethernet, HDMI and pushbuttons.

[]{#p17}

![Figure 2-2 Peripherals on bank 33](<RK_7020_FPGA.assets/p17_img1.png>){#fig-2-2 width=92%}

Looking up each peripheral pin in Figure 2-2 is tedious and prone to errors. To assign PL pins quickly, open the pin definitions file in the Hardware Materials folder of the board documentation. It lists the pin assignments for the actual board. The next screenshot shows its location.

[]{#p18}

![Figure 2-3 Hardware pin definitions](<RK_7020_FPGA.assets/p18_img1.png>){#fig-2-3 width=92%}

### 2.1.2 PS I/O Assignments {#ch2-s1-2}

The PS has three I/O banks, 500, 501 and 502. The schematic shows the peripherals connected to banks 500 and 501.

![Figure 2-4 Peripherals on banks 500 and 501](<RK_7020_FPGA.assets/p18_img2.png>){#fig-2-4 width=58%}

[]{#p19}

The supply voltage depends on the peripherals connected to each PS bank. Banks 500, 501 and 502 use 3.3 V, 1.8 V and 1.5 V respectively.

PS pin assignments are more restricted than PL assignments. Each PS peripheral signal has a predefined set of possible MIO (multiplexed I/O) pins. A signal may map to several pins, and a pin may support several peripheral functions. Check the schematic or the pin definitions in Figure 2-3 for the actual connections.

## 2.2 Precautions When Using the Board {#ch2-s2}

Observe these precautions to avoid common problems.

1. The Zynq device draws considerable current. Use the supplied power adapter.

2. Before repurposing an I/O pin, check the board schematic for connections to onboard peripherals. Use the pin only after confirming that the connected peripheral will not interfere with the signal.

3. Pay particular attention to the power and ground pins on the 40-pin expansion header. Check daughterboard or module connections against the schematic to prevent circuit damage from incorrect wiring.

[]{#p20}

# Chapter 3. Hello World in the PL — Lighting an LED {#ch3}

Knowing the basics of Zynq and Verilog is only the first step. In this chapter we will walk through the entire FPGA development flow by driving the LEDs connected to the PL.

FPGA development produces many different files. Organize them by function so that you can find them easily. Later exercises use the same directory structure.

![Figure 3-1 Project folders](<RK_7020_FPGA.assets/p20_img1.png>){#fig-3-1 width=71%}

`Bit` holds generated bitstreams. `Constraint` holds pin, timing and debug constraints. `Project` contains the project files, `Source` the design sources and `Simulation` the simulation files.

## 3.1 Lighting the LEDs {#ch3-s1}

### 3.1.1 Objective {#ch3-s1-1}

Make the two onboard LEDs, `PL_LED1` and `PL_LED2`, light alternately. Start with the first LED on and the second off, then reverse both states every 0.5 s.

### 3.1.2 LED Hardware {#ch3-s1-2}

Figure 3-2 shows the circuits for `PL_LED1` and `PL_LED2` on the carrier board.

![Figure 3-2 PL LED circuits](<RK_7020_FPGA.assets/p20_img2.png>){#fig-3-2 width=58%}

[]{#p21}

Each LED cathode connects to the drain of an N-channel MOSFET through a 240 Ω resistor. The resistor limits current to protect the LED when the MOSFET conducts. The anodes connect to the 3.3 V supply and the PL pins drive the gates. When the gate voltage rises sufficiently above the source voltage, the MOSFET turns on. A logic 1 from the PL lights the LED and a logic 0 turns it off.

### 3.1.3 Creating a Project {#ch3-s1-3}

This board uses Vivado 2023.1. Follow these steps to create a project.

1.  Double-click the Vivado desktop icon. Select **Create Project** on the startup screen.

    ![Figure 3-3 Vivado startup screen](<RK_7020_FPGA.assets/p21_img1.png>){#fig-3-3 width=92%}

2.  Click **Next** in the wizard.

    ![Figure 3-4 New Project wizard](<RK_7020_FPGA.assets/p21_img2.png>){#fig-3-4 width=92%}

3.  Enter a project name and location. Choose a name that describes the function, in this case `led`.

    []{#p22}

    Set the location to the `01_LED/Project` folder described earlier. Clear **Create project subdirectory**. Chinese characters, spaces and special characters in the path can prevent project creation. Use English letters, digits and underscores.

    ![Figure 3-5 Project name and location](<RK_7020_FPGA.assets/p22_img1.png>){#fig-3-5 width=92%}

4.  Click **Next** and select **RTL Project**.

    ![Figure 3-6 Project type](<RK_7020_FPGA.assets/p22_img2.png>){#fig-3-6 width=92%}

    RTL Project is the usual choice for the standard design flow. This tutorial does not cover the other project types. Leave both options under RTL Project unchecked.

    - **Do not specify sources at this time** skips source creation and selection in the wizard. We will use the source selection steps.

    - **Project is an extensible Vitis platform** creates a platform for Vitis development. The LED exercise does not require one.

5.  Click **Next** to open Add Sources. This page appears only if you left the first option unchecked in Figure 3-6. Click **Next** without creating a file yet.

    []{#p23}

    ![Figure 3-7 Adding sources](<RK_7020_FPGA.assets/p23_img1.png>){#fig-3-7 width=85%}

6.  The Add Constraints page appears. We have yet to write the design, so click **Next** again.

    ![Figure 3-8 Adding constraint files](<RK_7020_FPGA.assets/p23_img2.png>){#fig-3-8 width=89%}

7.  Select the device installed on your Zynq module. Enter the complete part number, `xc7z020clg484-2`, in the search box.

    []{#p24}

    ![Figure 3-9 Selecting the Zynq device](<RK_7020_FPGA.assets/p24_img1.png>){#fig-3-9 width=92%}

    The complete part number gives a single match. Click the entry in the **Part** column. You can also filter by family, package, speed grade and industrial or commercial temperature grade.

8.  Click **Next** to review the settings.

    ![Figure 3-10 Project summary](<RK_7020_FPGA.assets/p24_img2.png>){#fig-3-10 width=92%}

    Check the settings, particularly the selected device. Click **Finish** to create the project and open the main Vivado window.

    []{#p25}

    ![Figure 3-11 Main Vivado project window](<RK_7020_FPGA.assets/p25_img1.jpg>){#fig-3-11 width=93%}

9.  Click either highlighted control to add a source file.

    ![Figure 3-12 Adding a source](<RK_7020_FPGA.assets/p25_img2.png>){#fig-3-12 width=92%}

10. Select option 2 in Figure 3-13 for a Verilog design file. For a simulation source, select option 3 instead. Click **Next**.

    ![Figure 3-13 Selecting the source type](<RK_7020_FPGA.assets/p25_img3.png>){#fig-3-13 width=92%}

11. Click the control marked 1 to create a Verilog file.

    []{#p26}

    ![Figure 3-14 Creating a Verilog file](<RK_7020_FPGA.assets/p26_img1.png>){#fig-3-14 width=92%}

12. Enter the Verilog filename, select a location and click **OK**.

    ![Figure 3-15 Verilog filename and location](<RK_7020_FPGA.assets/p26_img2.png>){#fig-3-15 width=65%}

13. Click **OK** in the following dialog to finish creating the file.

    ![Figure 3-16 Completing project setup](<RK_7020_FPGA.assets/p26_img3.png>){#fig-3-16 width=77%}

    The Sources pane should now look as follows.

    []{#p27}

    ![Figure 3-17 Sources pane after file creation](<RK_7020_FPGA.assets/p27_img1.png>){#fig-3-17 width=83%}

The new Vivado project now contains a Verilog source named `LED`.

### 3.1.4 Designing the LED Driver {#ch3-s1-4}

Use the objective and drive polarity from Sections 3.1.1 and 3.1.2 to write the Verilog design.

1.  Generate a 0.5 s interval. With a 50 MHz PL clock, the counter must run from 0 to 24,999,999.

    ```verilog
    always @(posedge i_clk or negedge i_rst) begin
        if (~i_rst)begin
            r_cnt <= 'd0;
        end else if (r_cnt == P_CNT) begin
            r_cnt <= 'd0;
        end else begin
            r_cnt <= r_cnt + 'd1;
        end
    end
    ```

    Parameterizing the terminal count lets us shorten the simulation. The hardware value is 24,999,999. The text calls this parameter `P_LEN`, while the code uses `P_CNT`.

2.  Invert both LED bits every 0.5 s. A high output lights the LED, so initialize the pair to `10` on reset and complement the bits when the counter reaches its limit.

    []{#p28}

    ```verilog
    /* Toggle the LEDs every 500 ms. */
    always @(posedge i_clk or negedge i_rst) begin
        if (~i_rst)begin
            ro_led <= 2'b10;
        end else if (r_cnt == P_CNT) begin
            ro_led <= ~ro_led;   // Invert both LED bits
        end else begin
            ro_led <= ro_led;
        end
    end
    ```

These two blocks implement the LED blinking sequence.

### 3.1.5 Simulating the LED Driver {#ch3-s1-5}

After writing a Verilog driver, simulate it to check that it meets the design requirements. We will verify the blinking sequence.

1.  Follow the procedure in Section 3.1.3, selecting a simulation source.

    ![Figure 3-18 Creating a simulation file](<RK_7020_FPGA.assets/p28_img1.png>){#fig-3-18 width=92%}

    Enter the filename and select the destination folder.

    ![Figure 3-19 Simulation filename and location](<RK_7020_FPGA.assets/p28_img2.png>){#fig-3-19 width=92%}

2.  Write the testbench stimulus. Reduce the count parameter to 9 so that you can quickly see the LED outputs change.

    []{#p29}

    ```verilog
    module SIM_TB_LED();
    reg     clk,rst;    // Clock and reset

    // Initialize the clock and reset
    initial begin
        clk <= 'd0;
        rst <= 'd0;
        #100
        rst <= 'd1;
    end

    // Generate the test clock
    always begin
        clk <= 'd0;
        #10;
        clk <= 'd1;
        #10;
    end

    // Instantiate the LED driver
    LED
    #(
        .P_CNT      (9)  // Shorten the interval for simulation
    )LED_U0
    (
        .i_clk      (clk),
        .i_rst      (rst),
        .o_led      ()
    );
    endmodule
    ```

3.  Start the built-in Vivado simulator.

    ![Figure 3-20 Starting simulation](<RK_7020_FPGA.assets/p29_img1.png>){#fig-3-20 width=90%}

4.  []{#p30}The simulation window opens.

    ![Figure 3-21 Simulation window](<RK_7020_FPGA.assets/p30_img1.png>){#fig-3-21 width=92%}

5.  Set the run time to 1 µs and run the simulation. Examine the signals in the waveform pane.

    ![Figure 3-22 Simulation results](<RK_7020_FPGA.assets/p30_img2.png>){#fig-3-22 width=92%}

    While reset is low, the counter stays at 0 and the LED output is decimal 2 (binary `10`). The upper LED bit is on and the lower bit is off. When the counter reaches 9, the output changes to decimal 1 (binary `01`), reversing the LED states. The cycle repeats as intended.

This completes the basic design and simulation flow. We can now synthesize the project and apply constraints.

### 3.1.6 Synthesis and Pin Constraints {#ch3-s1-6}

1.  Synthesis checks the design for errors such as syntax errors. Larger designs generally take longer. Click the button shown below to run synthesis.

    ![Figure 3-23 Running synthesis](<RK_7020_FPGA.assets/p30_img3.png>){#fig-3-23 width=67%}

2.  []{#p31}When synthesis succeeds, click **Cancel** in the dialog.

    ![Figure 3-24 Synthesis complete](<RK_7020_FPGA.assets/p31_img1.png>){#fig-3-24 width=48%}

3.  After synthesis, assign physical pins by clicking the highlighted button.

    ![Figure 3-25 Pin assignment control](<RK_7020_FPGA.assets/p31_img2.png>){#fig-3-25 width=92%}

4.  Assign the CLK, RST and LED signals. Enter package pin locations in area 1 and select the I/O standard in area 2. Use W17 for the clock, V15 and V13 for the LEDs and W18 for the reset button. Select LVCMOS33 for all four pins.

    ![Figure 3-26 FPGA pin constraints](<RK_7020_FPGA.assets/p31_img3.png>){#fig-3-26 width=92%}

    Save the constraints file.

### 3.1.7 Using the Integrated Logic Analyzer {#ch3-s1-7}

Even when simulation confirms the design, unexpected behavior can occur on the board.

[]{#p32}

To investigate, capture and analyze internal FPGA signals. Traditional board debugging routes internal signals to I/O pins for an external logic analyzer. Such instruments are expensive, and connecting dozens of signals is cumbersome. An integrated logic analyzer (ILA) implements most of the same functions within the design using FPGA resources.

![Figure 3-27 How an integrated logic analyzer works](<RK_7020_FPGA.assets/p32_img1.png>){#fig-3-27 width=66%}

The design under test (DUT) is the user logic. Both the DUT and the ILA reside in the FPGA. The ILA samples selected signals through one or more probes. The on-chip JTAG hard core sends the captured data to the programming cable and on to Vivado for display. Vivado sends control information back along the same path.

You can add an ILA in Vivado without routing signals to I/O pins or adding board traces, test points or an external analyzer. The ILA does consume FPGA resources, including block RAM, LUTs and flip-flops.

We will try two ways of using an ILA on the Xilinx platform.

#### 3.1.7.1 Instantiating Debug Probes in HDL {#ch3-s1-7-1}

1.  This flow requires an instance of the ILA IP core in the HDL source. In **Flow Navigator**, click **IP Catalog**.

    ![Figure 3-28 IP Catalog button](<RK_7020_FPGA.assets/p32_img2.png>){#fig-3-28 width=40%}

2.  []{#p33}Type `ILA` in the IP Catalog search box.

    ![Figure 3-29 Searching for the ILA IP](<RK_7020_FPGA.assets/p33_img1.png>){#fig-3-29 width=92%}

3.  Double-click **ILA (Integrated Logic Analyzer)** to open the configuration page.

    ![Figure 3-30 Default ILA settings](<RK_7020_FPGA.assets/p33_img2.png>){#fig-3-30 width=92%}

4.  To capture the counter and LED output signals, configure two probes with widths of 31 bits and 2 bits respectively.

    ![Figure 3-31 Probe count and capture depth](<RK_7020_FPGA.assets/p33_img3.png>){#fig-3-31 width=92%}

    []{#p34}

    ![Figure 3-32 Probe widths](<RK_7020_FPGA.assets/p34_img1.png>){#fig-3-32 width=92%}

    Leave the other settings at their defaults and generate the IP.

    ![Figure 3-33 IP generation complete](<RK_7020_FPGA.assets/p34_img2.png>){#fig-3-33 width=85%}

5.  Instantiate the generated IP in the project using the template provided by Xilinx. First locate the IP core.

    ![Figure 3-34 Locating the IP core](<RK_7020_FPGA.assets/p34_img3.png>){#fig-3-34 width=86%}

    Open the ILA instantiation template as shown below.

    []{#p35}

    ![Figure 3-35 Opening the instantiation template](<RK_7020_FPGA.assets/p35_img1.png>){#fig-3-35 width=85%}

    Double-click the template in Figure 3-35 to view its contents.

    ![Figure 3-36 Instantiation template](<RK_7020_FPGA.assets/p35_img2.png>){#fig-3-36 width=76%}

6.  Copy the template into the design file. Connect the signals to the ILA probes and use the 50 MHz system clock as the ILA clock.

    ![Figure 3-37 Instantiating the ILA](<RK_7020_FPGA.assets/p35_img3.png>){#fig-3-37 width=90%}

This completes the HDL instantiation flow. You can now constrain the clock.

#### 3.1.7.2 Setting Up the ILA with Debug Attributes {#ch3-s1-7-2}

Explicit instantiation makes the signal connections easy to see but offers limited flexibility.

[]{#p36}

For larger FPGA designs, marking signals for debug is often more convenient.

1.  Before synthesis, add the **Mark Debug** synthesis attribute to each `reg` or `wire` you want to observe in the HDL.

    ![Figure 3-38 Marking signals for ILA debugging](<RK_7020_FPGA.assets/p36_img1.png>){#fig-3-38 width=79%}

2.  Save the modified code. Select **Flow Navigator → SYNTHESIS → Run Synthesis**, then set up debugging as shown.

    ![Figure 3-39 Set Up Debug button](<RK_7020_FPGA.assets/p36_img2.png>){#fig-3-39 width=38%}

3.  Click **Set Up Debug** to open the wizard that maps debug signals to probes. Click **Next**.

    []{#p37}

    ![Figure 3-40 Probe assignment wizard](<RK_7020_FPGA.assets/p37_img1.png>){#fig-3-40 width=92%}

4.  On the next page, Vivado normally connects marked signals automatically. For selective connections, consult a detailed ILA debugging guide.

    ![Figure 3-41 Adding debug signals](<RK_7020_FPGA.assets/p37_img2.png>){#fig-3-41 width=92%}

5.  Click **Next** to set the ILA capture depth.

    []{#p38}

    ![Figure 3-42 ILA capture depth](<RK_7020_FPGA.assets/p38_img1.png>){#fig-3-42 width=88%}

6.  Click **Finish**, save the file and wait for Vivado to complete synthesis. Then apply timing constraints.

### 3.1.8 Timing Constraints {#ch3-s1-8}

Timing constraints describe requirements such as clock frequency and input and output delays so the tools can meet the design's timing targets.

An unconstrained design can malfunction intermittently. One build may work perfectly and the next may fail. In this LED example, we will constrain the 50 MHz primary clock to specify its frequency and phase.

1.  Synthesize the complete project first. When synthesis finishes, click the highlighted control.

    ![Figure 3-43 Opening the timing constraint editor](<RK_7020_FPGA.assets/p38_img2.png>){#fig-3-43 width=34%}

2.  Click **Edit Timing Constraints** to open the **Timing Constraints** window.

    []{#p39}

    Click **+** to add a clock constraint.

    ![Figure 3-44 Clicking the plus button](<RK_7020_FPGA.assets/p39_img1.png>){#fig-3-44 width=92%}

3.  Enter the clock details in the **Create Clock** dialog as shown.

    ![Figure 3-45 Constraining the primary clock](<RK_7020_FPGA.assets/p39_img2.png>){#fig-3-45 width=92%}

4.  Click **OK** and save. Check the constraints file for the primary clock constraint.

    ![Figure 3-46 Primary clock constraint in the constraints file](<RK_7020_FPGA.assets/p39_img3.png>){#fig-3-46 width=92%}

### 3.1.9 Testing on the Board {#ch3-s1-9}

#### 3.1.9.1 Testing with an HDL-Instantiated ILA {#ch3-s1-9-1}

1.  Click **Generate Bitstream**. This may take a while.

    ![Figure 3-47 Generate Bitstream button](<RK_7020_FPGA.assets/p39_img4.png>){#fig-3-47 width=37%}

2.  Once the bitstream is ready, check the timing report. This design has no timing violations.

    []{#p40}

    ![Figure 3-48 Timing report](<RK_7020_FPGA.assets/p40_img1.png>){#fig-3-48 width=92%}

3.  To load the bitstream into the FPGA, open **Hardware Manager** and choose **Auto Connect** for JTAG.

    ![Figure 3-49 Opening Hardware Manager](<RK_7020_FPGA.assets/p40_img2.png>){#fig-3-49 width=54%}

    The following screen indicates a successful connection.

    ![Figure 3-50 JTAG connected](<RK_7020_FPGA.assets/p40_img3.jpg>){#fig-3-50 width=92%}

4.  Right-click the FPGA and choose **Program Device**. Vivado automatically locates the bitstream.

    ![Figure 3-51 Selecting the bitstream for programming](<RK_7020_FPGA.assets/p40_img4.png>){#fig-3-51 width=51%}

    []{#p41}

    ![Figure 3-52 Automatically detected bitstream and debug file paths](<RK_7020_FPGA.assets/p41_img1.png>){#fig-3-52 width=92%}

5.  Click **Program**.

    ![Figure 3-53 Programming complete](<RK_7020_FPGA.assets/p41_img2.png>){#fig-3-53 width=73%}

    The LEDs should now blink.

6.  You can see the LEDs blinking, but the ILA from Section 3.1.7 also lets you compare the captured signals with the simulation. Set the trigger condition to LED output equal to 2 and arm the trigger.

    ![Figure 3-54 Successful trigger](<RK_7020_FPGA.assets/p41_img3.png>){#fig-3-54 width=87%}

    []{#p42}

    Figure 3-54 shows that the LEDs change state when the counter reaches 24,999,999. The blink interval meets the design requirement.

#### 3.1.9.2 Testing with Signals Marked for Debug {#ch3-s1-9-2}

Generate the bitstream and program the FPGA as in Section 3.1.9.1. Use the same trigger condition.

![Figure 3-55 Successful trigger](<RK_7020_FPGA.assets/p42_img1.png>){#fig-3-55 width=92%}

The test procedure and results match those in Section 3.1.9.1.

## 3.2 LED Exercise Summary {#ch3-s2}

This simple LED project took us through the entire FPGA development flow. Practice writing code, verifying it in simulation, setting timing constraints and using the ILA until you are familiar with each step. This exercise used only the basic features. Later exercises will cover them in more detail.

[]{#p43}

# Chapter 4. Controlling LEDs with Pushbuttons {#ch4}

Simple, inexpensive pushbuttons are common in household appliances, digital products and toys. In this chapter we will use them to select an LED blinking pattern.

## 4.1 Objective {#ch4-s1}

Control the carrier board LEDs `PL_LED1` and `PL_LED2` with `PL_KEY1` and `PL_KEY2`. Both LEDs should stay off when neither button is pressed. Pressing `PL_KEY2` should make the LEDs alternate. Pressing `PL_KEY1` should make them blink together.

## 4.2 Pushbutton Circuit {#ch4-s2}

Figure 4-1 shows the circuits for `PL_KEY1` and `PL_KEY2`.

![Figure 4-1 PL pushbutton circuits](<RK_7020_FPGA.assets/p43_img1.png>){#fig-4-1 width=77%}

The FPGA input reads high when the button is released. Pressing the button closes the circuit and pulls the input low. The 4.7 kΩ resistor limits current to protect the circuit. The parallel 100 nF capacitor filters contact bounce when the button is pressed or released.

See Chapter 3 for the LED circuit analysis.

## 4.3 Designing the Pushbutton Driver {#ch4-s3}

The two buttons select different blinking patterns. A counter controls the blink interval, so we need a system clock. A system reset restores the default state if the logic behaves unexpectedly.

[]{#p44}

The module has three input ports (system clock, system reset and a two-bit button input) and one two-bit LED output port.

![Figure 4-2 Block diagram of pushbutton-controlled LEDs](<RK_7020_FPGA.assets/p44_img1.png>){#fig-4-2 width=44%}

The following diagram illustrates the resulting patterns.

![Figure 4-3 LED patterns](<RK_7020_FPGA.assets/p44_img2.png>){#fig-4-3 width=82%}

The LED drive principle is the same as in Chapter 3. A counter toggles a state bit every 0.5 s. The logic combines this bit with the button inputs to drive the LEDs. Create the Vivado project as in Chapter 3, then write the code.

1.  For a 0.5 s interval at the 50 MHz PL clock frequency, count from 0 to 24,999,999. Parameter `P_LEN` allows a shorter simulation.

    ```verilog
    // Half-second counter
    always @(posedge i_clk or negedge i_rst_n) begin
        if(~i_rst_n)
            r_cnt <= 'd0;
        else if (r_cnt == P_LEN) 
            r_cnt <= 'd0;
        else
            r_cnt <= r_cnt + 'd1;
    end
    ```

2.  Toggle a flag at the end of each 0.5 s interval. The output logic will evaluate this flag together with the button inputs.

    []{#p45}

    ```verilog
    // Toggle the flag every 0.5 s
    always @(posedge i_clk or negedge i_rst_n) begin
        if(~i_rst_n)
            r_flag <= 'd0;
        else if (r_cnt == P_LEN) 
            r_flag <= ~r_flag;
        else
            r_flag <= r_flag;
    end
    ```

3.  Use a `case` statement to select the LED pattern from the button inputs, with the flag determining the current phase.

    ```verilog
    // Drive LEDs according to the buttons
    always @(posedge i_clk or negedge i_rst_n) begin
        if(~i_rst_n)
            ro_led <= 'd0;
        else 
            case (i_key)
                2'b01: // Key 1 pressed, Key 2 released: alternate
                    begin
                        if(r_flag == 0)
                            ro_led <= 2'b10;
                        else
                            ro_led <= 2'b01;
                    end
                2'b10: // Key 1 released, Key 2 pressed: blink together
                    begin
                        if(r_flag == 0)
                            ro_led <= 2'b00;
                        else
                            ro_led <= 2'b11;
                    end
                2'b11: // Neither pressed: both off
                    begin
                       ro_led <= 2'b00;
                    end 
                default: ro_led <= 'd0; 
            endcase
    end
    ```

    *Source note.* The listing comments reverse the button numbers relative to the objective. The logic selects alternating LEDs for `01` and simultaneous blinking for `10`. The final case label is printed as `2’b11` without a colon in the original. It is typeset here as `2'b11:`.

[]{#p46}

## 4.4 Simulating the Pushbutton Driver {#ch4-s4}

Create the simulation file as described in Chapter 3. Verify the driver against the design requirements.

1.  Generate a test clock and reset in the testbench. Change the KEY input periodically to exercise different combinations. Set `P_LEN` to 9 for quicker observation.

    []{#p47}

    ```verilog
    module SIM_TB_KEY_LED();
    reg clk,rst_n;  // Clock and reset
    reg [1:0] key;  // Button inputs
    // Initialize clock and reset
    initial begin
        clk   <= 'd0;
        rst_n <= 'd0;
        #100
        rst_n <= 'd1;    
    end
    // Generate the test clock
    always begin
        clk <= 'd0;
        #10;
        clk <= 'd1;
        #10;
    end
    // Drive button combinations
    initial begin
        key   <= 2'b00;
        #200
        key   <= 2'b10;
        #200
        key   <= 2'b01;
        #200
        key   <= 2'b11;
    end
    KEY_LED
    #(
        .P_LEN   ('d9)
    )KEY_LED_U0
    (
        .i_clk   ( clk      ),
        .i_rst_n ( rst_n    ),
        .i_key   (  key     ),
        .o_led   ()
    );
    endmodule
    ```

2.  Examine the waveform.

    ![Figure 4-4 Simulation results](<RK_7020_FPGA.assets/p47_img1.png>){#fig-4-4 width=92%}

    At 200 ns the button value changes to 2. The flag is 0 and the LED output is 0. At 290 ns the button value is still 2. The flag rises and both LEDs light on the next cycle. At 400 ns the input changes to 1. With the flag high, output 1 lights the lower LED. At 510 ns the flag is low and output 2 lights the upper LED. At 610 ns the input is 3 and the flag is low. Both LEDs are off. At 690 ns the input remains 3 and both LEDs stay off even with the flag high.

    *Source note.* The original describes the flag and output near 290 ns as 2 and 13. The one-bit flag and two-bit output in the listing correspond to 1 and 3 when both LEDs light.

The simulation illustrates the patterns specified in Section 4.1.

## 4.5 Adding an Integrated Logic Analyzer {#ch4-s5}

1.  For greater flexibility, the remaining exercises use debug attributes in place of explicit IP instantiation. Mark the flag, button inputs and LED outputs for capture.

    ![Figure 4-5 Marking debug signals](<RK_7020_FPGA.assets/p47_img2.png>){#fig-4-5 width=40%}

2.  []{#p48}Synthesize the project and select the signals to capture.

    ![Figure 4-6 Configuring debug signals](<RK_7020_FPGA.assets/p48_img1.png>){#fig-4-6 width=92%}

    Set the ILA capture depth to 1,024 samples.

    ![Figure 4-7 Setting capture depth](<RK_7020_FPGA.assets/p48_img2.png>){#fig-4-7 width=92%}

3.  Check the constraints file for the debug settings.

    []{#p49}

    ![Figure 4-8 Debug settings in the constraints file](<RK_7020_FPGA.assets/p49_img1.png>){#fig-4-8 width=92%}

The debug setup is complete. Next, apply timing constraints.

## 4.6 Adding Timing Constraints {#ch4-s6}

This simple design needs only a primary clock constraint. Although Vivado can derive clock constraints during bitstream generation, we will specify the clock explicitly to practice the complete flow.

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 4-9 Adding a timing constraint](<RK_7020_FPGA.assets/p49_img2.png>){#fig-4-9 width=92%}

2.  Enter the clock information in the **Create Clock** dialog.

    []{#p50}

    ![Figure 4-10 Constraining the primary clock](<RK_7020_FPGA.assets/p50_img1.png>){#fig-4-10 width=77%}

3.  Save and check that the constraints file contains the clock constraint.

    ![Figure 4-11 Primary clock constraint](<RK_7020_FPGA.assets/p50_img2.png>){#fig-4-11 width=92%}

The clock constraint is now in place. Next, assign physical pins.

## 4.7 Adding Pin Constraints {#ch4-s7}

We have set up the ILA and timing constraints, but the design still needs pin assignments.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 4-12 Opening the pin assignment view](<RK_7020_FPGA.assets/p50_img3.png>){#fig-4-12 width=34%}

2.  Both onboard PL buttons are already in use, so this example assigns system reset to a pin on the 40-pin expansion header.

    ![Figure 4-13 Assigning pins](<RK_7020_FPGA.assets/p50_img4.png>){#fig-4-13 width=92%}

3.  []{#p51}Save the assignments and verify that they appear in the constraints file.

    ![Figure 4-14 Pin assignments in the constraints file](<RK_7020_FPGA.assets/p51_img1.png>){#fig-4-14 width=68%}

## 4.8 Testing on the Board {#ch4-s8}

With all constraints in place, generate the bitstream and check the timing report. There are no timing violations in this design.

![Figure 4-15 Timing results](<RK_7020_FPGA.assets/p51_img2.png>){#fig-4-15 width=92%}

1.  Program the FPGA, open the ILA and trigger on the rising edge of the flag with neither button pressed.

    []{#p52}

    ![Figure 4-16 Capture with neither button pressed](<RK_7020_FPGA.assets/p52_img1.png>){#fig-4-16 width=92%}

    At the rising edge, the button input is 3 and the LED output is 0. As explained in Chapter 3, low outputs leave both LEDs off, as expected.

2.  Trigger on a rising edge of the flag with the button input at `2'b01`.

    ![Figure 4-17 Rising-edge trigger with button input 01](<RK_7020_FPGA.assets/p52_img2.png>){#fig-4-17 width=92%}

    The LED output becomes `2'b01`. Hold the button down to see the LEDs alternate.

3.  Trigger on a rising edge of the flag with the button input at `2'b10`, as shown in Figure 4-18.

    []{#p53}

    ![Figure 4-18 Rising-edge trigger with button input 10](<RK_7020_FPGA.assets/p53_img1.png>){#fig-4-18 width=92%}

    The LED output becomes `2'b11`. While you hold the button down, both LEDs blink together. The board test demonstrates the intended behavior.

## 4.9 Exercise Summary {#ch4-s9}

The pushbuttons are active low. A released button reads 1 and a pressed button reads 0. Practice driving different button combinations in a simulation file to reproduce the possible inputs.

This chapter also introduced the `case` statement. Its general form is

```verilog
case (control_expression)
    expression_1: statement_1;
    expression_2: statement_2;
    ...
    default: statement_default;
endcase
```

The comparisons proceed from top to bottom. When a branch expression matches the control expression, its statement executes and the case statement ends. If no branch matches, the default statement executes.

[]{#p54}

# Chapter 5. Breathing LED {#ch5}

Apple used a slowly pulsing indicator to show when a notebook was asleep. Other manufacturers adopted the effect for many electronic products, particularly smartphones. A controller gradually brightens and dims an LED to mimic the rhythm of breathing.

## 5.1 Operating Principle {#ch5-s1}

To create a repeating fade, drive the LED with pulse-width modulation (PWM). Keep the frequency fixed and vary the duty cycle to adjust brightness.

PWM is an effective way to control analog circuits with a digital signal from a processor. It is widely used in measurement, communications and power control.

A counter generates the fixed-period waveform. At 0% duty cycle the LED is off. At 100% it is at full brightness. Repeatedly sweep the duty cycle from 0% to 100% and back to create the breathing effect.

![Figure 5-1 Varying the PWM duty cycle](<RK_7020_FPGA.assets/p54_img1.png>){#fig-5-1 width=92%}

The high pulses gradually lengthen and then shorten. An active-high LED grows brighter and then dimmer.

## 5.2 Hardware Design {#ch5-s2}

This exercise uses the onboard LED. Refer to the hardware section of Chapter 3 for the driver circuit.

## 5.3 Objective {#ch5-s3}

Make the PL LED gradually brighten and then dim in a repeating cycle.

## 5.4 Designing the PWM Driver {#ch5-s4}

To dim the LED, decrease the fraction of each period for which the output is high (Figure 5-2).

[]{#p55}

To brighten it, increase that fraction (Figure 5-3). Define a direction signal, `inc_dec_flag`, to select increasing or decreasing duty cycle.

![Figure 5-2 Fading from bright to dim](<RK_7020_FPGA.assets/p55_img1.png>){#fig-5-2 width=92%}

![Figure 5-3 Fading from dim to bright](<RK_7020_FPGA.assets/p55_img2.png>){#fig-5-3 width=92%}

Consider the two halves of the cycle separately. The fade from dim to bright takes 2 s. The reverse fade works in the opposite direction.

Divide the 2 s interval into 1,000 brightness steps of 2 ms each. Subdivide each 2 ms period into 1,000 intervals of 2 µs. This gives a 2 µs resolution for changing the high time. During dimming, each reduction in high time reduces brightness. Toggle the direction flag every 2 s.

Create a project as in Chapter 3. Refer back to that chapter for the file creation steps.

1.  Generate a 2 µs time base to adjust the high pulse width.

    []{#p56}

    ```verilog
    always @(posedge i_clk or negedge i_rst_n) begin
        if (~i_rst_n)
            r_cnt_2us <= 'd0;
        else if (r_cnt_2us == CNT_2us)
            r_cnt_2us <= 'd0;
        else
            r_cnt_2us <= r_cnt_2us;
    end
    ```

    *Source note.* The final branch in the printed listing holds `r_cnt_2us` at its current value. It would have to increment to generate the time base described above.

2.  The 2 ms counter sets the period of the PWM waveform.

    ```verilog
    // 2 ms counter for the PWM period
    always @(posedge i_clk or negedge i_rst_n) begin
        if (~i_rst_n)
            r_cnt_2ms <= 'd0;
        else if (r_cnt_2us == CNT_2us && r_cnt_2ms == CNT_2ms)
            r_cnt_2ms <= 'd0;
        else if (r_cnt_2us == CNT_2us)
            r_cnt_2ms <= r_cnt_2ms + 'd1;
        else
            r_cnt_2ms <= r_cnt_2ms;
    end
    ```

3.  The 2 s counter times a complete fade in one direction.

    ```verilog
    // 2 s counter for one fade
    always @(posedge i_clk or negedge i_rst_n) begin
        if (~i_rst_n)
            r_cnt_2s <= 'd0;
        else if (r_cnt_2us == CNT_2us && r_cnt_2ms == CNT_2ms 
                 && r_cnt_2s == CNT_2s)
            r_cnt_2s <= 'd0;
        else if (r_cnt_2us == CNT_2us && r_cnt_2ms == CNT_2ms)
            r_cnt_2s <= r_cnt_2s + 'd1;
        else
            r_cnt_2s <= r_cnt_2s;
    end
    ```

4.  Toggle the flag every 2 s.

    ```verilog
    // Toggle the flag every two seconds
    always @(posedge i_clk or negedge i_rst_n) begin
        if (~i_rst_n)
            r_flag <= 'd0;
        else if (r_cnt_2us == CNT_2us && r_cnt_2ms == CNT_2ms 
                && r_cnt_2s == CNT_2s)
            r_flag <= ~r_flag;
        else
            r_flag <= r_flag;
    end
    ```

5.  []{#p57}Combine the counters and flag to drive the LED.

    ```verilog
    // Drive the LED
    always @(posedge i_clk or negedge i_rst_n) begin
        if (~i_rst_n)
            ro_led <= 'd0;
        else if ((r_flag && r_cnt_2ms >= r_cnt_2s) 
                || (r_flag == 'd0 && r_cnt_2ms <= r_cnt_2s))
            ro_led <= 'd1;
        else
            ro_led <= 'd0;
    end
    ```

## 5.5 Simulating the PWM Driver {#ch5-s5}

Create the simulation file as described in Chapter 3. Use the testbench to check the driver against the design requirements.

1.  Generate a test clock and reset. Reduce all three counter limits to speed up simulation.

    []{#p58}

    ```verilog
    module SIM_TB_Breath_LED();
    reg clk,rst_n;  // Clock and reset
    // Initialize clock and reset
    initial begin
        clk   <= 'd0;
        rst_n <= 'd0;
        #100
        rst_n <= 'd1;    
    end
    // Generate the test clock
    always begin
        clk <= 'd0;
        #10;
        clk <= 'd1;
        #10;
    end
    Breath_LED
    #(
        .CNT_2us      ('d9 )   ,
        .CNT_2ms      ('d19)   ,
        .CNT_2s       ('d29)   
    )Breath_LED_U0
    (
        .i_clk      (clk    ),
        .i_rst_n    (rst_n  ),
        .o_led      ()
    );
    ```

    The testbench produces a 50 MHz system clock and simulates a pushbutton reset. The counter limits of 9, 19 and 29 are arbitrary values chosen to make the LED behavior easy to observe.

2.  Examine the waveform as the LED brightens.

    ![Figure 5-4 LED brightening](<RK_7020_FPGA.assets/p58_img1.png>){#fig-5-4 width=92%}

    All three counters advance and the LED output stays high for progressively longer intervals, as expected.

    Next, examine the waveform as the LED dims.

    ![Figure 5-5 LED dimming](<RK_7020_FPGA.assets/p58_img2.png>){#fig-5-5 width=92%}

    The counters continue to advance and the high pulses become shorter. The two waveforms show the intended changes in brightness.

## 5.6 Adding an Integrated Logic Analyzer {#ch5-s6}

1.  Mark the three counters, the direction flag and the LED output for capture.

    []{#p59}

    ![Figure 5-6 Marking debug signals](<RK_7020_FPGA.assets/p59_img1.png>){#fig-5-6 width=92%}

2.  Synthesize the project and set the capture depth.

    ![Figure 5-7 Configuring capture depth](<RK_7020_FPGA.assets/p59_img2.png>){#fig-5-7 width=92%}

3.  Check that Vivado saved the debug settings in the constraints file.

    []{#p60}

    ![Figure 5-8 Debug settings in the constraints file](<RK_7020_FPGA.assets/p60_img1.png>){#fig-5-8 width=85%}

The debug setup is complete. Next, apply timing constraints.

## 5.7 Adding Timing Constraints {#ch5-s7}

This simple design needs only a primary clock constraint. Although Vivado can derive clock constraints during bitstream generation, we will add the constraint explicitly for completeness.

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 5-9 Adding a timing constraint](<RK_7020_FPGA.assets/p60_img2.png>){#fig-5-9 width=92%}

2.  Enter the clock information in the **Create Clock** dialog.

    ![Figure 5-10 Constraining the primary clock](<RK_7020_FPGA.assets/p60_img3.png>){#fig-5-10 width=70%}

3.  []{#p61}Save and check the clock constraint in the constraints file.

    ![Figure 5-11 Primary clock constraint](<RK_7020_FPGA.assets/p61_img1.png>){#fig-5-11 width=92%}

Once you have confirmed the clock constraint, assign the pins.

## 5.8 Adding Pin Constraints {#ch5-s8}

The ILA and timing constraints are in place. The physical pins still need assignments.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 5-12 Opening the pin assignment view](<RK_7020_FPGA.assets/p61_img2.png>){#fig-5-12 width=34%}

2.  Assign the pins as shown.

    ![Figure 5-13 Pin assignments](<RK_7020_FPGA.assets/p61_img3.png>){#fig-5-13 width=92%}

3.  Save and verify the pin assignments in the constraints file.

    ![Figure 5-14 Pin constraints in the constraints file](<RK_7020_FPGA.assets/p61_img4.png>){#fig-5-14 width=81%}

## 5.9 Testing on the Board {#ch5-s9}

With all project constraints in place, generate the bitstream for the board test.

[]{#p62}

Check the timing report. This design has no timing violations.

![Figure 5-15 Timing results](<RK_7020_FPGA.assets/p62_img1.png>){#fig-5-15 width=92%}

1.  Program the FPGA, open the ILA and trigger when `cnt_2s` equals 0.

    ![Figure 5-16 Captured waveform](<RK_7020_FPGA.assets/p62_img2.png>){#fig-5-16 width=92%}

    Zoom in to read the counter. When the counter completes a 2 s interval, the LED changes its fade direction, just as the code specifies.

2.  Open the ILA **Settings** pane.

    ![Figure 5-17 ILA settings](<RK_7020_FPGA.assets/p62_img3.png>){#fig-5-17 width=92%}

    Under **Capture Mode Settings**, review the following fields.

    - **Capture Mode** remains at the default standard capture mode and cannot be changed here.

    - **Number of windows** divides the captured waveform into equal windows. The usual default is one window, as in Figure 5-16.

    - **Window data depth** sets the samples per window. The default capture depth here is 4,096 samples. With a single window, you can select a depth from 1 to 4,096.

    []{#p63}

    - **Trigger position in window** defaults to halfway through the capture. In one full-depth window, the valid range is 0 to 4,095.

3.  Change the number of windows to four.

    ![Figure 5-18 Four capture windows](<RK_7020_FPGA.assets/p63_img1.png>){#fig-5-18 width=92%}

    At a total depth of 4,096 samples, each of the four windows can hold 4,096 / 4 = 1,024 samples. The window depth range is now 1 to 1,024 and the trigger position range is 0 to 1,023 at full window depth.

## 5.10 Exercise Summary {#ch5-s10}

A breathing LED is simple once you understand PWM, but designing the effect from scratch can be difficult for a beginner. Break a complex task into simpler functions and identify the principle behind each one. PWM is useful both for breathing LEDs and for servo control.

You can time longer intervals by using an existing counter's terminal count as the enable for another counter. This reduces the register width required for the longer interval. Always define when each counter starts, advances and clears.

[]{#p64}

# Chapter 6. IP Core Exercise — PLL {#ch6}

A phase-locked loop (PLL) is a clock feedback circuit that supports frequency multiplication and division, phase shifting, programmable duty cycle and jitter reduction. This chapter introduces the Xilinx PLL IP core through a simple example.

## 6.1 Introduction to the PLL IP Core {#ch6-s1}

A PLL uses an external reference signal to control the frequency and phase of an internal oscillator. The output frequency tracks the input automatically, making PLLs useful in closed-loop tracking circuits. When the input and output frequencies are equal and the phase difference remains constant, the signals are phase-locked.

A PLL can adjust an FPGA input clock's frequency, phase and duty cycle to generate a desired output. Even when the clock parameters stay the same, complex designs often use a PLL to reduce jitter and improve stability. These dedicated hardware functions are difficult to reproduce with logic alone, making the PLL a widely used IP core. Xilinx uses an analog PLL with high output stability, short lock time and continuously adjustable phase. Extreme temperatures or strong magnetic fields can cause loss of lock.

Xilinx 7 series devices contain clock management tiles (CMTs). Each tile has a mixed-mode clock manager (MMCM) and a PLL. The XC7Z020 has four CMTs.

1. The PLL uses oscillator feedback to coordinate clocks for high-frequency operations such as memory accesses.

2. The MMCM builds on the PLL to provide low jitter and jitter filtering for high-performance FPGA designs.

3. The MMCM adds some digital clock manager (DCM) functionality for fine phase shifts. Its combination of analog PLL circuitry and digital dynamic phase adjustment gives it the name mixed-mode. The MMCM supports dynamic phase adjustment, while the PLL occupies less area. Either can handle frequency multiplication, division and phase shifting in most designs.

You can use a PLL without knowing every detail of its internal operation. Other FPGA vendors provide similar clock generation blocks under different names. This exercise introduces both the PLL and the general Vivado IP core workflow. For more information see the Xilinx *7 Series FPGAs Clocking Resources User Guide*.

We can verify the design using internal registers without routing the generated clocks to external pins. No onboard peripheral is required.

[]{#p65}

## 6.2 Objective {#ch6-s2}

Generate four clocks from the board clock. Double the frequency to 100 MHz, generate a second 100 MHz clock shifted by 180°, reproduce the 50 MHz system clock and generate a lower-frequency 20 MHz clock. Verify the outputs in Vivado simulation, generate a bitstream and program the board for frequency measurement with the ILA.

## 6.3 Design {#ch6-s3}

1.  Create an empty project named `PLL`. Click **IP Catalog** in **Flow Navigator** on the left of Vivado.

    ![Figure 6-1 Opening IP Catalog](<RK_7020_FPGA.assets/p65_img1.png>){#fig-6-1 width=40%}

2.  Enter `clock` in the search box. Vivado lists matching cores automatically.

    ![Figure 6-2 Searching by keyword](<RK_7020_FPGA.assets/p65_img2.png>){#fig-6-2 width=92%}

3.  Under **FPGA Features and Design → Clocking**, double-click **Clocking Wizard** to open **Customize IP**.

    []{#p66}

    ![Figure 6-3 Customize IP window](<RK_7020_FPGA.assets/p66_img1.png>){#fig-6-3 width=92%}

    The **Component Name** field at the top sets the IP instance's component name. Keep the default here, or choose a name that indicates its purpose.

    When using an unfamiliar core, open **Documentation → Product Guide** for instructions and parameter definitions. This chapter covers PLL operation and only briefly mentions settings that stay at their defaults. See the product guide for full details.

4.  Configure the **Clocking Options** tab as shown.

    ![Figure 6-4 Clocking Options settings](<RK_7020_FPGA.assets/p66_img2.png>){#fig-6-4 width=92%}

    Match the input frequency and type to the board oscillator. For a differential oscillator, select a differential input at position 3. This board has a single-ended 50 MHz oscillator, so use Figure 6-4. See the Xilinx manual for other PLL features.

5.  Switch to **Output Clocks**.

    []{#p67}

    ![Figure 6-5 Output Clocks settings](<RK_7020_FPGA.assets/p67_img1.png>){#fig-6-5 width=92%}

    The output table calculates phase relative to the active input clock. One PLL core can generate up to six clocks at different frequencies. Configure the columns as follows.

    a.  **Output Clock** enables individual outputs. Select the first four.

    b.  **Port Name** sets each clock port name. Keep the defaults.

    c.  **Output Freq (MHz)** sets the target frequency. Enter 100, 100, 50 and 20 under **Requested**. The resulting frequencies appear under **Actual**. The overall PLL output range is 6.25 to 800 MHz. The selected buffer can impose a lower maximum.

    d.  **Phase (degrees)** sets the requested phase shift. Enter 180 for the second 100 MHz clock and leave the other three at zero.

    e.  **Duty Cycle** normally stays at the default 50% unless the design requires otherwise.

    f.  **Drives** selects one of the five options described below.

    g.  **Max Freq of buffer** shows the maximum supported buffer frequency. Here the BUFG limit is 628.141 MHz.

    The driver choices are as follows.

    - **BUFG** drives the global clock network and can reach all CLBs, RAMs and IOBs. Keep this default for the exercise.

    - **BUFH** is a horizontal regional buffer that drives CLBs, RAMs and IOBs in its region.

    - **BUFGCE** is a global buffer with input I, enable CE and output O. It passes the clock only when CE is high.

    - **BUFHCE** provides similar clock enable control for a horizontal region.

    - **No buffer** can be used when the clock need not drive the global network.

6.  Leave the remaining settings unchanged. Review the configuration on the final **Summary** tab.

    []{#p68}

    ![Figure 6-6 Summary tab](<RK_7020_FPGA.assets/p68_img1.png>){#fig-6-6 width=92%}

7.  If the settings are correct, click **OK**, then **Generate**.

    ![Figure 6-7 Generating the IP](<RK_7020_FPGA.assets/p68_img2.png>){#fig-6-7 width=56%}

Wait for generation to finish. We can now instantiate the IP. To generate four clocks with different frequencies or phases, supply the system clock as the reference.

The 50 MHz board clock has a period of 20 ns.

[]{#p69}

A 100 MHz clock has a 10 ns period. Shifting that clock by 180° inverts its levels at 50% duty cycle. The 50 MHz output matches the system clock. A 25 MHz clock would have a 40 ns period. The fourth output configured in this exercise is 20 MHz, with a 50 ns period.

Use the PLL's `locked` output to determine when the clocks are stable. Before it goes high, an output may stay high, stay low or oscillate irregularly, as you could observe on an oscilloscope or spectrum analyzer.

For project and file creation, see Chapter 3.

1.  Instantiate the generated IP in the top-level file.

    ```verilog
    module PLL
    (
        input       wire        i_clk   ,
        input       wire        i_rst_n   
    );
    clk_wiz_0 clk_wiz_0_U0
    (
      // Clock out ports
      .clk_out1     (),     // output clk_out1
      .clk_out2     (),     // output clk_out2
      .clk_out3     (),     // output clk_out3
      .clk_out4     (),     // output clk_out4
      .locked       (),       // output locked
      .reset        (),
      .clk_in1      ()      // input clk_in1
    );
    ```

2.  Connect the clock signals to the instance.

    []{#p70}

    ```verilog
    wire    w_locked  ; // PLL lock indicator
    wire    w_clk_100M        ;
    wire    w_clk_100M_180edge;
    wire    w_clk_50M         ;
    wire    w_clk_20M         ;
    clk_wiz_0 clk_wiz_0_U0
    (
      .clk_out1     (w_clk_100M         ),// output clk_out1
      .clk_out2     (w_clk_100M_180edge ),// output clk_out2
      .clk_out3     (w_clk_50M          ),// output clk_out3
      .clk_out4     (w_clk_20M          ),// output clk_out4
      .locked       (w_locked           ),   // output locked
      .reset        ( i_rst_n           ),
      .clk_in1      ( i_clk             )   // input clk_in1
    );
    ```

Supply the 50 MHz system clock and wait for reset to end and the PLL to lock.

## 6.4 PLL Simulation and Results {#ch6-s4}

1.  The testbench only needs to generate a 50 MHz clock and a reset signal.

    ```verilog
    module SIM_TB_PLL();
    reg         clk,rst;
    // Initialize clock and reset
    initial begin
        clk <= 'd0;
        rst <= 'd0;
        #100
        rst <= 'd1;   
    end
    // Generate a 50 MHz clock
    always begin
        clk <= 'd0;
        #10;
        clk <= 'd1;
        #10;
    end
    // Instantiate the PLL module
    PLL PLL_U0
    (
        .i_clk   (clk),
        .i_rst_n (rst)
    );
    ```

2.  Start simulation and examine the output waveforms.

    []{#p71}

    ![Figure 6-8 Simulation results](<RK_7020_FPGA.assets/p71_img1.png>){#fig-6-8 width=92%}

    The PLL locks at 1,610 ns. The outputs are stable from that point onward. The first 100 MHz clock has rising edges at 1,610 ns and 1,620 ns. The difference is 10 ns, whose reciprocal is 100 MHz. The other clocks measure 100 MHz, 50 MHz and 20 MHz using the same method.

## 6.5 Adding an Integrated Logic Analyzer {#ch6-s5}

For this measurement, the sampling frequency must exceed twice the signal frequency. The ILA runs on the 100 MHz PLL output, so only the 20 MHz clock qualifies. Mark it for debug as shown.

![Figure 6-9 Debug settings](<RK_7020_FPGA.assets/p71_img2.png>){#fig-6-9 width=46%}

Synthesize the design and set the ILA capture depth as in Chapters 4 and 5. Select the sampling clock as shown below.

![Figure 6-10 Using PLL OUT1 as the sampling clock](<RK_7020_FPGA.assets/p71_img3.png>){#fig-6-10 width=92%}

[]{#p72}

## 6.6 Adding Timing Constraints {#ch6-s6}

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 6-11 Adding a timing constraint](<RK_7020_FPGA.assets/p72_img1.png>){#fig-6-11 width=92%}

2.  Enter the clock information in the **Create Clock** dialog.

    ![Figure 6-12 Constraining the primary clock](<RK_7020_FPGA.assets/p72_img2.png>){#fig-6-12 width=64%}

3.  Save and check the clock constraint in the constraints file.

    ![Figure 6-13 Primary clock constraint](<RK_7020_FPGA.assets/p72_img3.png>){#fig-6-13 width=92%}

After confirming the clock constraint, proceed to pin assignments.

## 6.7 Adding Pin Constraints {#ch6-s7}

The ILA and timing constraints are now in place. Assign the physical pins next.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 6-14 Opening the pin assignment view](<RK_7020_FPGA.assets/p72_img4.png>){#fig-6-14 width=34%}

2.  []{#p73}Assign the pins as shown.

    ![Figure 6-15 Pin assignments](<RK_7020_FPGA.assets/p73_img1.png>){#fig-6-15 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    ![Figure 6-16 Pin constraints in the constraints file](<RK_7020_FPGA.assets/p73_img2.png>){#fig-6-16 width=92%}

## 6.8 Testing on the Board {#ch6-s8}

Generate the bitstream and check the timing report. There are no timing violations.

![Figure 6-17 Timing results](<RK_7020_FPGA.assets/p73_img3.png>){#fig-6-17 width=92%}

Program the FPGA, open the ILA and trigger a capture immediately.

![Figure 6-18 Captured waveform](<RK_7020_FPGA.assets/p73_img4.png>){#fig-6-18 width=92%}

Consecutive pulses are five samples apart. A 100 MHz sampling clock has a 10 ns period, so the measured period is 5 × 10 ns = 50 ns. This corresponds to the expected 20 MHz.

The author used the ILA because no oscilloscope was available. For an oscilloscope measurement, route the signal to an available I/O pin on the 40-pin expansion header and measure its frequency there.

[]{#p74}

## 6.9 Exercise Summary {#ch6-s9}

Practice selecting, configuring and instantiating the PLL IP core in Vivado. You will need these skills frequently in later chapters and future projects. Try enabling options left unchecked in this exercise and compare the resulting outputs.

[]{#p75}

# Chapter 7. IP Core Exercise — Single-Port RAM {#ch7}

## 7.1 Introduction to RAM {#ch7-s1}

Memory falls into two broad categories, random-access memory (RAM) and read-only memory (ROM). Static RAM retains data while powered. Dynamic RAM also requires periodic refresh. FPGA RAM is static. Common configurations include single-port (SP), simple dual-port (SDP, also called pseudo-dual-port) and true dual-port (TDP) RAM.

Static RAM offers limited capacity but very fast reads and writes. Along with LUTs, registers and combinational logic, it is a fundamental building block in FPGA and ASIC designs. This exercise uses static RAM.

Table: Table 7-1 Static RAM configurations {#tbl-7-1}

| Type | Characteristics | Read/write ports | Address ports |
|:---|:---|:---:|:---:|
| Single-port | One shared port with one set of data, address, clock and enable signals. | 1 | 1 |
| Simple dual-port | A writes and B reads. Two sets of data, address, clock and enable signals. | 1 | 2 |
| True dual-port | A and B can both read and write. Two sets of data, address, clock and enable signals. | 2 | 2 |

Single-port RAM shares one port between operations. Simple dual-port RAM dedicates one port to each operation. True dual-port RAM allows either operation on either port.

FPGA designs store programs and data in RAM, often using it as temporary storage for critical data. Vivado's Block Memory Generator (BMG) IP can generate RAM or ROM. RAM allows both reading and modification. ROM must be preloaded and permits only reads during operation. Both use dedicated FPGA block RAM (BRAM) resources separate from general logic. A ROM configuration uses only the BRAM read port.

[]{#p76}

We will configure the BMG as RAM.

## 7.2 Hardware Design {#ch7-s2}

The logic uses internal FPGA resources. Only the clock and pushbutton reset are needed. No new peripheral circuit is required.

## 7.3 Objective {#ch7-s3}

Configure the Xilinx BMG as single-port RAM, perform reads and writes, check the simulated waveforms and verify the programmed board using the integrated debugger.

## 7.4 Design {#ch7-s4}

### 7.4.1 Creating a Single-Port RAM Core {#ch7-s4-1}

1.  Create an empty project named `Single_Port_RAM`. Click **IP Catalog** in Vivado's **Flow Navigator**.

    ![Figure 7-1 Opening IP Catalog](<RK_7020_FPGA.assets/p76_img1.png>){#fig-7-1 width=39%}

2.  Search for `Block Memory`. Both entries in the screenshot refer to the same **Block Memory Generator** core.

    ![Figure 7-2 Searching for Block Memory](<RK_7020_FPGA.assets/p76_img2.png>){#fig-7-2 width=92%}

3.  []{#p77}Double-click **Block Memory Generator** to open the configuration dialog.

    ![Figure 7-3 Basic tab](<RK_7020_FPGA.assets/p77_img1.png>){#fig-7-3 width=87%}

    Keep the default **Component Name** or choose a descriptive name. The two most common settings on the **Basic** tab are marked 2 and 3.

    - **Interface Type** offers Native and AXI4. AXI4 is typically used when a processor exchanges data with BRAM, as between the Zynq PS and PL. For PL-only access select **Native**.

    - **Memory Type** offers Single Port RAM, Simple Dual Port RAM, True Dual Port RAM, Single Port ROM and Dual Port ROM. Select **Single Port RAM**.

    See the Xilinx IP guide for other options.

4.  Configure **Port A Options**.

    []{#p78}

    ![Figure 7-4 Port A Options tab](<RK_7020_FPGA.assets/p78_img1.png>){#fig-7-4 width=79%}

    Area 1 sets width and depth. Set the write width to 16 bits within the supported range of 1 to 4,608 bits. The wizard shows the allowed ratios between read and write widths. This exercise uses the same clock frequency and a 16-bit read width.

    Set write depth to 2,048 for addresses 0 through 2,047. The product of depth and width must fit in the device RAM or Vivado reports an error. Equal widths give equal depths of 2,048.

    **Operating Mode** determines how DOUT behaves during writes.

    - **Write First** presents the newly written data.

    - **Read First** presents the previous contents of the addressed word.

    - **No Change** holds the output unchanged. Select this mode.

    **Enable Port Type** offers **Use ENA pin** for an explicit enable or **Always Enabled** to omit the enable pin and keep port A active. Choose **Always Enabled**.

5.  Leave **Other Options** unchanged. It includes memory initialization settings.

    ![Figure 7-5 Other Options tab](<RK_7020_FPGA.assets/p78_img2.png>){#fig-7-5 width=90%}

    []{#p79}

    **Memory Initialization** supports loading a local `.coe` file generated by MATLAB or another host program. This lets you read preloaded values immediately. The ROM exercise covers this in detail.

6.  Click **OK**, then **Generate**.

### 7.4.2 RAM Controller Design {#ch7-s4-2}

Reads and writes share a bus, so use a counter to switch between them. The RAM data stays internal and needs no external output port.

1.  Create a top-level module containing the BMG and the read/write controller. Count transfers and clear the counter after traversing the entire RAM.

    ```verilog
    // The RAM enable is always high
    // Fill the entire RAM before reading
    always @(posedge i_clk or posedge i_rst_n) begin
        if (~i_rst_n)
            r_wr_en_cnt <= 'd0;
        else if (r_wr_en_cnt == 'd2047)
            r_wr_en_cnt <= 'd0;
        else
            r_wr_en_cnt <= r_wr_en_cnt + 'd1;
    end
    ```

2.  Switch modes after every 2,048 transfers.

    ```verilog
    // High for 2048 write cycles, then low for 2048 read cycles
    always @(posedge i_clk or posedge i_rst_n) begin
        if (~i_rst_n)
            r_we <= 'd0;
        else if (r_wr_en_cnt == 'd2047)
            r_we <= ~r_we;
        else
            r_we <= r_we;
    end
    ```

3.  Restart the shared address sequence when the counter reaches its limit and the mode changes.

    []{#p80}

    ```verilog
    // Read/write address
    always @(posedge i_clk or posedge i_rst_n) begin
        if (~i_rst_n)
            r_addr <= 'd0;
        else if (r_wr_en_cnt == 'd2047)
            r_addr <= 'd0;
        else
            r_addr <= r_addr + 'd1;
    end
    ```

4.  Increment write data only when writing. Use steps of two to distinguish data from the address counter.

    ```verilog
    // Write data
    always @(posedge i_clk or posedge i_rst_n) begin
        if (~i_rst_n)
            r_data_i <= 'd0;
        else if (r_wr_en_cnt == 'd2047)
            r_data_i <= 'd0;
        else if (r_we == 'd1)
            r_data_i <= r_data_i + 'd2;
        else
            r_data_i <= r_data_i;
    end
    ```

5.  Instantiate the IP.

    ```verilog
    blk_mem_gen_0 blk_mem_gen_0_u0
    (
      .clka     (i_clk      ),    // input wire clka
      .wea      (r_we       ),    // input wire [0 : 0] wea
      .addra    (r_addr     ),    // input wire [10 : 0] addra
      .dina     (r_data_i   ),    // input wire [15 : 0] dina
      .douta    (w_data_o   )     // output wire [15 : 0] douta
    );
    ```

## 7.5 RAM Simulation and Results {#ch7-s5}

1.  Generate a 50 MHz clock and reset in the testbench.

    []{#p81}

    ```verilog
    module TB_SIM_RAM();
    reg clk,rst_n;
    initial begin
        clk     <= 'd0;
        rst_n   <= 'd0;
        #100;
        rst_n   <= 'd1;
    end
    always begin
        clk <= 'd0;
        #10;
        clk <= 'd1;
        #10;
    end
    RAM_RW_TOP RAM_RW_TOP_U0
    (
        .i_clk      (clk),
        .i_rst_n    (rst_n)
    );
    endmodule
    ```

2.  Run the simulation and inspect the outputs.

    ![Figure 7-6 RAM writes](<RK_7020_FPGA.assets/p81_img1.png>){#fig-7-6 width=92%}

    With WE high, addresses advance by one and write data increases by two.

    ![Figure 7-7 RAM reads](<RK_7020_FPGA.assets/p81_img2.png>){#fig-7-7 width=92%}

    With WE low, addresses advance by one and read data increases by two.

    ![Figure 7-8 Complete RAM read/write sequence](<RK_7020_FPGA.assets/p81_img3.png>){#fig-7-8 width=92%}

    The waveform confirms that reads and writes alternate repeatedly as intended.

[]{#p82}

## 7.6 Adding an Integrated Logic Analyzer {#ch7-s6}

1.  Mark the read/write counter, RAM control signals and data signals for capture.

    ![Figure 7-9 Marking debug signals](<RK_7020_FPGA.assets/p82_img1.png>){#fig-7-9 width=79%}

2.  Synthesize the project and set the capture depth.

    ![Figure 7-10 Setting capture depth](<RK_7020_FPGA.assets/p82_img2.png>){#fig-7-10 width=92%}

3.  Verify the debug settings in the constraints file.

    []{#p83}

    ![Figure 7-11 Debug constraints](<RK_7020_FPGA.assets/p83_img1.png>){#fig-7-11 width=88%}

## 7.7 Adding Timing Constraints {#ch7-s7}

1.  After synthesis, click **Edit Timing Constraints**, then **+** in the Timing Constraints window.

    ![Figure 7-12 Adding timing constraints](<RK_7020_FPGA.assets/p83_img2.png>){#fig-7-12 width=92%}

2.  Enter the clock information in **Create Clock**.

    ![Figure 7-13 Constraining the primary clock](<RK_7020_FPGA.assets/p83_img3.png>){#fig-7-13 width=64%}

3.  Save and check the clock constraint in the constraints file.

    ![Figure 7-14 Primary clock constraint](<RK_7020_FPGA.assets/p83_img4.png>){#fig-7-14 width=92%}

[]{#p84}

After verifying the clock constraint, assign the physical pins.

## 7.8 Adding Pin Constraints {#ch7-s8}

The ILA and timing constraints are complete. Pin assignments remain.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 7-15 Opening the pin assignment view](<RK_7020_FPGA.assets/p84_img1.png>){#fig-7-15 width=34%}

2.  Assign the pins as shown.

    ![Figure 7-16 Pin assignments](<RK_7020_FPGA.assets/p84_img2.png>){#fig-7-16 width=92%}

3.  Save and verify the pin assignments in the constraints file.

    ![Figure 7-17 Pin constraints](<RK_7020_FPGA.assets/p84_img3.png>){#fig-7-17 width=80%}

## 7.9 Testing on the Board {#ch7-s9}

Generate the bitstream and inspect the timing report. There are no timing violations.

![Figure 7-18 Timing results](<RK_7020_FPGA.assets/p84_img4.png>){#fig-7-18 width=92%}

Program the FPGA and open the ILA. Trigger on the rising edge of `r_we` to observe writes.

[]{#p85}

![Figure 7-19 Rising-edge trigger on write enable](<RK_7020_FPGA.assets/p85_img1.png>){#fig-7-19 width=92%}

With `r_we` high, the address increments while RAM accepts writes. No reads occur.

Trigger on the falling edge of `r_we` to observe reads.

![Figure 7-20 Falling-edge trigger on write enable](<RK_7020_FPGA.assets/p85_img2.png>){#fig-7-20 width=92%}

With `r_we` low, the address increments while data is read from RAM. No writes occur.

## 7.10 Exercise Summary {#ch7-s10}

Practice configuring the Vivado BMG core as single-port RAM and controlling reads and writes. These skills will speed development in later chapters and help you become familiar with the Vivado workflow.

[]{#p86}

# Chapter 8. IP Core Exercise — Dual-Port RAM {#ch8}

Chapter 7 introduced the RAM IP in detail. Dual-port RAM simplifies FPGA development by separating reads from writes. Here we will create the IP and write the logic that controls it.

## 8.1 Objective {#ch8-s1}

Configure the Xilinx Block Memory Generator (BMG) as simple dual-port RAM. Port A writes 2,048 words of 16 bits each at 50 MHz. Port B reads the same memory as 4,096 bytes at 75 MHz. Because the two clocks differ, we will use a state machine to coordinate access. After a brief introduction to state machines, we will check the simulated waveforms, download the design to the FPGA board and verify the results with the on-chip debugging tools.

## 8.2 Introduction to State Machines {#ch8-s2}

A CPU executes instructions sequentially, whereas synchronous logic in an FPGA can operate in parallel. How can we make events occur in a particular order? A finite state machine (FSM) provides a way to sequence them.

In a synchronous FSM, the clock governs every state transition. The term *finite* means that the machine has a limited number of states.

Each state represents an operation. The machine performs the current operation and moves to the next state when the appropriate condition is met. These transitions control the sequence of operations and help make even complex control logic easy to follow.

There are three common ways to describe an FSM in Verilog.

* **One block.** A single `always` block handles transitions, inputs and outputs.
* **Two blocks.** Define separate current-state and next-state variables. A clocked `always` block updates the current state. A combinational block evaluates the transition conditions and computes both the next state and the outputs.
* **Three blocks.** Keep the clocked state register and combinational next-state logic in separate blocks, then use a third `always` block to describe the outputs.

The following design shows how to use an FSM to control the two RAM ports with independent read and write clocks.

[]{#p87}

## 8.3 Design {#ch8-s3}

### 8.3.1 Creating the dual-port RAM IP {#ch8-s3-1}

1.  Create an empty project named `Single_Port_RAM` (the name used in the original). Select **IP Catalog** in Vivado's **Flow Navigator** on the left.

    ![Figure 8-1 Opening IP Catalog](<RK_7020_FPGA.assets/p87_img1.png>){#fig-8-1 width=39%}

2.  Type `Block Memory` in the search box. The only matching core is **Block Memory Generator**. Both entries in the screenshot refer to the same BMG IP.

    ![Figure 8-2 Searching for Block Memory](<RK_7020_FPGA.assets/p87_img2.png>){#fig-8-2 width=92%}

3.  Double-click **Block Memory Generator** to open the configuration dialog. Start with the **Basic** tab shown below.

    []{#p88}

    ![Figure 8-3 Settings on the Basic tab](<RK_7020_FPGA.assets/p88_img1.png>){#fig-8-3 width=92%}

    The configuration in Figure 8-3 uses simple dual-port RAM. Leaving **Common Clock** unchecked allows the read and write ports to use different clocks. This lets us use the PLL from Chapter 6 with the RAM.

4.  Configure **Port A Options** as shown below.

    ![Figure 8-4 Settings on the Port A Options tab](<RK_7020_FPGA.assets/p88_img2.png>){#fig-8-4 width=92%}

    Item 1 on this tab sets the port width and depth. The width is specified in bits and can range from 1 to 4608. Set it to 16 for this experiment.

5.  Configure **Port B Options** as follows.

    []{#p89}

    ![Figure 8-5 Settings on the Port B Options tab](<RK_7020_FPGA.assets/p89_img1.png>){#fig-8-5 width=92%}

    One port width must be a multiple of the other. The **Port B Options** tab shows this relationship. In this experiment we use separate read and write clocks and set the read width to 8 bits. Port A has a write depth of 2048 words. Vivado automatically adjusts the depth of Port B to match its width. At 8 bits per word, the depth is 4096 words.

    In simple dual-port RAM, Port A writes and Port B reads. This is why the operating mode is fixed in Figure 8-5.

6.  The **Other Options** tab includes settings for the initial contents of RAM. Leave the defaults in place for this experiment.

    ![Figure 8-6 Settings on the Other Options tab](<RK_7020_FPGA.assets/p89_img2.png>){#fig-8-6 width=90%}

    Under **Memory Initialization**, you can specify a local initialization file (`.coe`). Use MATLAB or another host utility to generate the file. Once the IP core has been initialized from this file, you can read the stored data directly. The ROM IP discussion covers this option in more detail.

7.  Click **OK**, then **Generate** in the dialog to generate the IP core.

### 8.3.2 Dual-port RAM read and write timing {#ch8-s3-2}

Section 8.2 defined a state machine. We will now use a timing diagram to work through the design of one.

Begin with the overall sequence of operations. The starting state is `IDLE`. In this experiment, the system enters `IDLE` after power-up and reset.

[]{#p90}

On Port A, the system goes directly from `IDLE` to the RAM write state. Once RAM is full and the read module issues a read signal, the system switches to reading.

When the read operation empties RAM, the system returns to `IDLE`. The timing diagram shows the complete sequence.

![Figure 8-7 State machine timing for reads and writes](<RK_7020_FPGA.assets/p90_img1.png>){#fig-8-7 width=92%}

Figure 8-7 shows the basic state transitions. Because reads and writes use different clocks, pay particular attention to how the full and empty flags cross clock domains. We will now implement this logic.

### 8.3.3 Dual-port RAM read and write modules {#ch8-s3-3}

The two ports use asynchronous clocks, so we need separate read and write state machines. We divide the design into clock, write and read modules. The excerpts below focus on the key logic.

1.  The write state machine needs just two states, the initial `IDLE` state and the RAM write state.

    ```verilog
    // Three-process FSM: register the next state.
    always @(posedge i_clk_50m or posedge i_50m_rst) begin
          if (i_50m_rst)
             r_st_current <= P_ST_IDLE;
          else
             r_st_current <= r_st_next;
    end
    // Determine the next state from the current state.
    always @(*) begin
          case (r_st_current)
             P_ST_IDLE:
                 begin
                       if(w_empty_pos) // Start writing on the rising edge of empty.
                           r_st_next <= P_ST_WR_RAM;
                       else
                           r_st_next <= P_ST_IDLE;
                 end
    ```

    []{#p91}

    ```verilog
             P_ST_WR_RAM: // Return to IDLE when RAM fills up.
                    begin
                          if(r_ram_full)
                             r_st_next <= P_ST_IDLE;
                          else
                             r_st_next <= P_ST_WR_RAM;
                    end
             default: r_st_next <= P_ST_IDLE;
          endcase
    end
    ```

    The writer waits in `IDLE` until the reader signals that RAM is empty. It then starts writing again, repeating the cycle.

2.  In the write state, assert `we` and drive the write address and data.

    ```verilog
    // RAM write address
    always@(posedge i_clk_50m or posedge i_50m_rst) begin
          if (i_50m_rst)
             r_ram_addr <= 'd0;
          else if (r_ram_full)
             r_ram_addr <= 'd0;
          else if (r_st_current == P_ST_WR_RAM && r_ram_we)
             r_ram_addr <= r_ram_addr + 'd1;
          else
             r_ram_addr <= r_ram_addr;
    end
    // RAM write data
    always@(posedge i_clk_50m or posedge i_50m_rst) begin
          if (i_50m_rst)
             r_ram_data <= 'd0;
          else if (r_ram_full)
             r_ram_data <= 'd0;
          else if (r_st_current == P_ST_WR_RAM && r_ram_we)
             r_ram_data <= r_ram_data + 'd2;
          else
             r_ram_data <= r_ram_data;
    end
    // Count the words written.
    always@(posedge i_clk_50m or posedge i_50m_rst) begin
          if (i_50m_rst)
             r_ram_wr_cnt <= 'd0;
          else if (r_ram_full)
    ```

    []{#p92}

    ```verilog
              r_ram_wr_cnt <= 'd0;
          else if (r_st_current == P_ST_WR_RAM && r_ram_we)
              r_ram_wr_cnt <= r_ram_wr_cnt + 'd1;
          else
              r_ram_wr_cnt <= r_ram_wr_cnt;
    end
    ```

    This logic drives the data and address during writes. The address resets to zero when RAM fills up. The data value increments on each enabled write clock edge.

3.  When RAM is full, assert the full flag to notify the reader. This flag originates in the 50 MHz domain, while the reader operates at 75 MHz. To synchronize this single bit from the slower domain to the faster one, pass it through two flip-flops clocked by the faster clock.

    ```verilog
    // Pulse full for one cycle after writing 2048 words.
    always@(posedge i_clk_50m or posedge i_50m_rst) begin
          if (i_50m_rst)
              r_ram_full <= 'd0;
          else if (r_st_current == P_ST_WR_RAM && r_ram_we && r_ram_wr_cnt ==
    'd2046)
              r_ram_full <= 'd1;
          else
              r_ram_full <= 'd0;
    end
    ```

4.  This completes the write logic. The reader follows the same pattern, with an initial state and a RAM read state. The full flag triggers the transition to the read state, so synchronize it first.

    ```verilog
    // Synchronize full to the faster clock in two stages.
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
          if (i_75m_rst)
              r_ram_full <= 'd0;
          else
              r_ram_full <= {r_ram_full[1:0],i_ram_full};
    end
    // Three-process FSM: register the next state.
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
          if (i_75m_rst)
              r_st_current <= P_ST_IDLE;
          else
              r_st_current <= r_st_next;
    end
    ```

    []{#p93}

    ```verilog
    // Determine the next state from the current state.
    always @(*) begin
       case (r_st_current)
           P_ST_IDLE:
                 begin
                       if(w_ram_full_pos) // Start reading on the rising edge of full.
                          r_st_next <= P_ST_RD_RAM;
                       else
                          r_st_next <= P_ST_IDLE;
                 end
           P_ST_RD_RAM: // Return to IDLE on the rising edge of empty.
                 begin
                       if(w_ram_empty_pos)
                          r_st_next <= P_ST_IDLE;
                       else
                          r_st_next <= P_ST_RD_RAM;
                 end
           default: r_st_next <= P_ST_IDLE;
       endcase
    end
    ```

5.  Generate the read address in the RAM read state.

    ```verilog
    // RAM read address
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
       if (i_75m_rst)
           r_ram_addr <= 'd0;
       else if (r_ram_addr == 'd4094)
           r_ram_addr <= 'd0;
       else if (r_st_current == P_ST_RD_RAM)
           r_ram_addr <= r_ram_addr + 'd1;
       else
           r_ram_addr <= r_ram_addr;
    end
    ```

6.  Signal that RAM is empty once all data has been read. Since the flag is registered, set it one cycle early so that it coincides with the last read address. Stretch the pulse so that the slower clock domain can sample it reliably.

    ```verilog
    // Generate the empty flag.
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
       if (i_75m_rst)
           r_ram_empty <= 'd1;
       else if (r_st_current == P_ST_RD_RAM && r_ram_rd_cnt == 'd4093)
           r_ram_empty <= 'd1;
    ```

    []{#p94}

    ```verilog
          else if (r_st_current == P_ST_RD_RAM)
                r_ram_empty <= 'd0;
          else
                r_ram_empty <= r_ram_empty;
    end
    // Stretch empty for 20 cycles for sampling by the slower clock.
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
          if (i_75m_rst)
                r_ram_empty_cnt <= 'd0;
          else if (r_ram_empty_cnt == 'd19)
                r_ram_empty_cnt <= 'd0;
          else if (w_ram_empty_pos || r_ram_empty_cnt)
                r_ram_empty_cnt <= r_ram_empty_cnt + 'd1;
          else
                r_ram_empty_cnt <= r_ram_empty_cnt;
    end
    // Stretched empty flag
    always @(posedge i_clk_75m or posedge i_75m_rst) begin
          if (i_75m_rst)
                r_ram_empty_slow <= 'd1;
          else if (r_st_current == P_ST_RD_RAM && r_st_cnt == 'd0)
                r_ram_empty_slow <= 'd0;
          else if (r_st_current == P_ST_RD_RAM && w_ram_empty_pos)
                r_ram_empty_slow <= 'd1;
          else
                r_ram_empty_slow <= r_ram_empty_slow;
    end
    ```

7.  This completes the main RAM control logic. Each clock domain also needs its own reset signal. The following code controls reset release after the PLL locks.

    ```verilog
    always@(posedge w_clk_50m) begin
          if (~w_pll_lock) begin
                r_50M_rst_cnt <= 'd0;
                r_rst_50m <=     'd1;
          end else if (r_50M_rst_cnt[9] == 1'b1) begin
                r_50M_rst_cnt <= r_50M_rst_cnt;
                r_rst_50m      <= 'd0;
          end else begin
                r_50M_rst_cnt <= r_50M_rst_cnt + 'd1;
                r_rst_50m      <= r_rst_50m;
          end
    ```

    []{#p95}

    ```verilog
    end
    always@(posedge w_clk_75m) begin
          if (~w_pll_lock) begin
                r_75M_rst_cnt <= 'd0;
                r_rst_75m     <= 'd1;
          end else if (r_75M_rst_cnt[9] == 1'b1) begin
                r_75M_rst_cnt <= r_75M_rst_cnt;
                r_rst_75m     <= 'd0;
          end else begin
                r_75M_rst_cnt <= r_75M_rst_cnt + 'd1;
                r_rst_75m     <= r_rst_50m;
          end
    end
    ```

## 8.4 RAM Simulation and Results {#ch8-s4}

1.  To simulate the RAM design, supply a 50 MHz clock and a reset signal. The design generates the output clocks.

    ```verilog
    module TB_SIM_RAM();
    reg clk,rst_n;
    initial begin
          clk      <= 'd0;
          rst_n     <= 'd0;
          #100;
          rst_n     <= 'd1;
    end
    always begin
          clk <= 'd0;
          #10;
          clk <= 'd1;
          #10;
    end
    RAM_RW_TOP RAM_RW_TOP_U0
    (
          .i_clk        (clk),
          .i_rst_n      (rst_n)
    ```

    []{#p96}

    ```verilog
    );
    endmodule
    ```

2.  Check each of the three modules in simulation. Start with the clocks and resets.

    ![Figure 8-8 Clocks and resets](<RK_7020_FPGA.assets/p96_img1.png>){#fig-8-8 width=92%}

    The PLL generates 50 MHz and 75 MHz clocks. Each clock has its own reset. Figure 8-8 shows that both clocks and resets work as expected.

3.  Inspect the RAM write module.

    ![Figure 8-9 RAM write control](<RK_7020_FPGA.assets/p96_img2.png>){#fig-8-9 width=92%}

    The state machine changes states as expected. The write enable, write address, write data and full flag are all present. Zoom in to distinguish the individual values.

    ![Figure 8-10 RAM write waveforms in detail](<RK_7020_FPGA.assets/p96_img3.png>){#fig-8-10 width=92%}

4.  Finally, inspect the read logic.

    ![Figure 8-11 RAM read control](<RK_7020_FPGA.assets/p96_img4.png>){#fig-8-11 width=92%}

    The state transitions look correct, and the read address and empty flag are present. Zoom in to inspect the individual values.

    ![Figure 8-12 RAM read control in detail](<RK_7020_FPGA.assets/p96_img5.png>){#fig-8-12 width=92%}

    []{#p97}

    Figure 8-12 shows the read address incrementing and the expected data appearing at the output.

## 8.5 Adding an Integrated Logic Analyzer {#ch8-s5}

1.  For this simple dual-port RAM experiment, capture the read and write counters, RAM control signals and data signals. Mark the signals as shown below.

    ![Figure 8-13 Marking signals for debug](<RK_7020_FPGA.assets/p97_img1.png>){#fig-8-13 width=92%}

2.  Synthesize the project after marking the signals and set the capture depth.

    []{#p98}

    ![Figure 8-14 Setting the capture depth](<RK_7020_FPGA.assets/p98_img1.png>){#fig-8-14 width=92%}

3.  Check that Vivado has written the debug settings to the constraints file.

    ![Figure 8-15 Debug settings in the constraints file](<RK_7020_FPGA.assets/p98_img2.png>){#fig-8-15 width=92%}

With the debug signals in place, add timing constraints.

## 8.6 Adding Timing Constraints {#ch8-s6}

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 8-16 Adding timing constraints](<RK_7020_FPGA.assets/p98_img3.png>){#fig-8-16 width=92%}

2.  In the **Create Clock** dialog, enter the clock parameters as shown below.

    []{#p99}

    ![Figure 8-17 Constraining the primary clock](<RK_7020_FPGA.assets/p99_img1.png>){#fig-8-17 width=59%}

3.  Save the changes and check the clock constraint in the constraints file.

    ![Figure 8-18 Primary clock constraint in the file](<RK_7020_FPGA.assets/p99_img2.png>){#fig-8-18 width=92%}

Once you have confirmed the clock constraint, proceed to the pin assignments.

## 8.7 Adding Pin Constraints {#ch8-s7}

The design now includes the logic analyzer and timing constraints. The pins still need to be assigned.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 8-19 Opening the design for pin assignment](<RK_7020_FPGA.assets/p99_img3.png>){#fig-8-19 width=34%}

2.  Assign the pins as shown below.

    ![Figure 8-20 Pin assignments](<RK_7020_FPGA.assets/p99_img4.png>){#fig-8-20 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    ![Figure 8-21 Pin constraints in the file](<RK_7020_FPGA.assets/p99_img5.png>){#fig-8-21 width=70%}

[]{#p100}

## 8.8 Testing on the Board {#ch8-s8}

Once all constraints are in place, generate the bitstream for hardware testing. This project crosses clock domains, so check the timing results after generating the bitstream. There are no timing violations in this design.

![Figure 8-22 Timing results](<RK_7020_FPGA.assets/p100_img1.png>){#fig-8-22 width=92%}

Program the FPGA with the bitstream and open the ILA. Trigger on the rising edge of `r_ram_we` to observe the data written to RAM.

![Figure 8-23 Waveforms triggered by the rising edge of write enable](<RK_7020_FPGA.assets/p100_img2.png>){#fig-8-23 width=92%}

While `r_ram_we` is high, the address increments and data is written to RAM. No data is read during this interval.

Next, trigger on the rising edge of `empty` to inspect the read data.

[]{#p101}

![Figure 8-24 Waveforms triggered by the rising edge of empty](<RK_7020_FPGA.assets/p101_img1.png>){#fig-8-24 width=92%}

Look immediately before `empty` goes high to see the last values read from RAM. These match the final values in simulation. Repeat the capture to inspect additional reads.

[]{#p102}

# Chapter 9. IP Core Exercise — FIFO {#ch9}

A first-in, first-out (FIFO) buffer returns data in the order in which it was written. FPGAs and ASICs often use FIFOs to transfer multibit data between clock domains or accommodate differences in read and write bandwidth.

## 9.1 Introduction to FIFO IP {#ch9-s1}

A FIFO combines RAM with read and write control logic. It has no external address lines, which makes the interface simple. Reads and writes are sequential. The internal pointers automatically increment by one after each operation. You cannot select an arbitrary address as you can with RAM. This also avoids the address conflicts that can occur with ordinary RAM.

There are two types of FIFO, distinguished by their clocks.

- A synchronous FIFO uses the same clock for reads and writes. Both operations can occur on the same edge. It can temporarily buffer data between devices with different processing rates.
- An asynchronous FIFO uses independent read and write clocks and commonly transfers data between clock domains.

The following parameters and signals are common to FIFO IP cores.

1.  **Width** is the number of bits N transferred in one operation.

2.  **Depth** is the number of N-bit words the FIFO can hold.

3.  `almost_empty` warns that the FIFO is nearly empty.

4.  `empty` indicates that the FIFO is empty. The status logic asserts it to prevent invalid reads.

5.  `almost_full` warns that the FIFO is nearly full.

6.  `full` indicates that the FIFO is full. The status logic asserts it to prevent overflow on further writes.

7.  The **write clock** triggers writes on its rising edge.

8.  The **read clock** triggers reads on its rising edge.

9.  The **programmable full threshold** normally ranges from 3 to the write depth minus 3.

10. `prog_full` asserts when occupancy reaches the programmed full threshold.

11. The **programmable empty threshold** normally ranges from 2 to the read depth minus 3.

12. `prog_empty` asserts when occupancy falls to the programmed empty threshold.

Pay special attention to two details.

1. With continuous reads or writes, `almost_empty` and `almost_full` provide one clock cycle of warning before `empty` and `full`, respectively.
2. The earliest data occupies the most significant bits and comes out first. This matters when port widths differ. For example, with an 8-bit write port and a 2-bit read port, writing `11000111` produces four successive reads of `11`, `00`, `01` and `11`.

[]{#p103}

![Figure 9-1 Data order when the write port is wider](<RK_7020_FPGA.assets/p103_img1.png>){#fig-9-1 width=92%}

The same principle applies when the read port is wider.

![Figure 9-2 Data order when the read port is wider](<RK_7020_FPGA.assets/p103_img2.png>){#fig-9-2 width=92%}

There are three common ways to implement a FIFO in an FPGA.

1.  Write your own control logic if the FIFO has special requirements.

2.  Integrate a third-party open-source IP core. These cores generally come with source code, so you can integrate them quickly and modify them as needed.

3.  Use the free FIFO IP supplied with the vendor's development tools. The graphical interface lets you configure the parameters and structure. The generator can optimize the implementation for the target device family. This approach covers most design requirements and is recommended for practical projects.

The next figure shows the signals of the Vivado FIFO Generator IP core.

[]{#p104}

![Figure 9-3 FIFO signals with the native interface](<RK_7020_FPGA.assets/p104_img1.png>){#fig-9-3 width=87%}

Black arrows denote required signals, blue arrows optional signals and gray arrows optional sideband signals.

A synchronous FIFO uses only `wr_clk`. All inputs and outputs are synchronous to it. An asynchronous FIFO has independent port clocks. Write signals are synchronous to `wr_clk` and read signals to `rd_clk`.

In an asynchronous FIFO, the full and empty flags belong to different clock domains. Keep the two domains separate wherever possible. Avoid using a write-domain signal directly to control reads or a read-domain signal directly to control writes.

## 9.2 Objective {#ch9-s2}

Generate an asynchronous FIFO in Vivado. When the FIFO is empty, write data at 100 MHz until it fills. Stop writing and read at 75 MHz until the FIFO is empty, then stop reading.

The basic procedure is the same for a synchronous FIFO. This experiment uses an asynchronous FIFO because it also requires us to handle the full and empty flags across clock domains.

[]{#p105}

## 9.3 Design {#ch9-s3}

### 9.3.1 Creating an asynchronous FIFO IP core {#ch9-s3-1}

1.  Create an empty project. In the **Flow Navigator** on the left, click **IP Catalog**. Enter `fifo` in the search box and locate **FIFO Generator**.

    ![Figure 9-4 Searching for fifo](<RK_7020_FPGA.assets/p105_img1.png>){#fig-9-4 width=92%}

2.  Double-click **FIFO Generator** to open the configuration dialog. Start with the **Basic** tab.

    ![Figure 9-5 Settings on the Basic tab](<RK_7020_FPGA.assets/p105_img2.png>){#fig-9-5 width=92%}

    Use **Component Name** at the top to name the IP. Keep the default here, or choose a name that describes its function.

    Review the following settings on the **Basic** tab, particularly items b and c.

    []{#p106}

    a.  **Interface Type** offers **Native**, **AXI Memory Mapped** and **AXI Stream**. AXI Memory Mapped is often used to exchange data with the processing system (PS). AXI Stream suits high-speed processing, such as optical communications. Select **Native**, the usual choice for this type of design.

    b.  **FIFO Implementation** selects the storage resource and clock arrangement. The resources are Block RAM, Distributed RAM, Shift Register and Builtin FIFO. Common Clocks give a synchronous FIFO and Independent Clocks an asynchronous FIFO. Shift registers support only synchronous operation, leaving seven combinations. Block RAM (BRAM) and distributed RAM are the most common choices. Consider BRAM for capacities above 1024 bytes and distributed RAM for smaller buffers. If BRAM is plentiful, you can use it for all FIFOs. The other two resources are rarely needed here. Select **Independent Clocks Block RAM** for an asynchronous FIFO in BRAM.

    c.  **Synchronization Stages** sets the number of synchronizer stages in the clock domain crossing logic, which affects the latency of the read and write status outputs. Keep the default of 2.

    d.  **FIFO Implementation Options** compares the seven implementations. Consult this table in Vivado when choosing a configuration.

3.  Configure the **Native Ports** tab.

    ![Figure 9-6 Native port settings](<RK_7020_FPGA.assets/p106_img1.png>){#fig-9-6 width=92%}

    Pay particular attention to **Read Mode** (1) and **Initialization** (3).

    []{#p107}

    **Read Mode** offers **Standard FIFO** and **First Word Fall Through** (FWFT, or prefetch mode). In standard mode, data appears one cycle after read enable. In FWFT mode, the first word is already available when read enable is asserted. Keep the default standard mode.

    Under **Initialization**, **Full Flags Reset Value** sets the reset levels of `full`, `almost_full` and `prog_full`. At the default value of 1, logic that starts reading when `full` is high could start prematurely during reset. Set the value to 0.

4.  Configure the **Status Flags** tab.

    ![Figure 9-7 Status flag settings](<RK_7020_FPGA.assets/p107_img1.png>){#fig-9-7 width=89%}

    Select **Valid Flag** to indicate valid output data and **Write Acknowledge** to indicate an accepted write. Both signals are active high.

5.  Leave the remaining tabs unchanged. The asynchronous FIFO counts on **Data Counts** may lag the actual occupancy, so this design does not use them. Open **Summary**.

    ![Figure 9-8 Summary tab](<RK_7020_FPGA.assets/p107_img2.png>){#fig-9-8 width=89%}

    []{#p108}

    The **Summary** tab shows a write depth of 1023, a read depth of 2046 and a read latency of one clock cycle.

### 9.3.2 Asynchronous FIFO timing {#ch9-s3-2}

Synchronous and asynchronous FIFOs have very similar read and write timing.

![Figure 9-9 FIFO write timing](<RK_7020_FPGA.assets/p108_img1.png>){#fig-9-9 width=92%}

With `wr_en` high, the FIFO accepts data on the active clock edge. On the following cycle, `wr_ack` goes high to acknowledge the write. If `full` is already high, the FIFO rejects the write even with `wr_en` high and asserts `overflow`.

![Figure 9-10 Standard FIFO read timing](<RK_7020_FPGA.assets/p108_img2.png>){#fig-9-10 width=92%}

With `rd_en` high, the FIFO reads data on the next rising edge of `rd_clk`. The `valid` signal indicates valid data in the following cycle. If `empty` is already high, the FIFO rejects the read and asserts `underflow`.

Now compare the timing in FWFT mode.

[]{#p109}

![Figure 9-11 FIFO read timing in FWFT mode](<RK_7020_FPGA.assets/p109_img1.png>){#fig-9-11 width=92%}

The signals have the same meanings as in standard mode. In FWFT mode, the data is already available when `rd_en` goes high, with no additional read latency.

Pay particular attention to reset timing.

![Figure 9-12 Asynchronous FIFO reset timing with the safety circuit enabled](<RK_7020_FPGA.assets/p109_img2.png>){#fig-9-12 width=88%}

The reset diagram highlights the following points.

1.  With the safety circuit enabled, Xilinx recommends holding `RST` active for at least eight cycles of the slower clock.

2.  Seven `WR_CLK` cycles after the rising edge of `RST`, `WR_RST_BUSY` and `FULL` go high. Keep `WR_EN` low.

3.  Seven `RD_CLK` cycles after the rising edge of `RST`, `RD_RST_BUSY` and `EMPTY` go high. Keep `RD_EN` low.

    []{#p110}

    All data outputs are invalid during this interval.

4.  The diagram recommends waiting at least 60 cycles of the slower clock after releasing reset before writing. In practice, you can also check the read and write reset busy signals to determine when writes can begin.

Avoid writing immediately after releasing reset. The FIFO is still completing its internal reset.

### 9.3.3 FIFO read and write modules {#ch9-s3-3}

The asynchronous FIFO needs separate state machines for reads and writes. The design consists of a clock module, a writer and a reader. The following excerpts show the key logic.

1.  The write state machine has two states, the initial `IDLE` state and the FIFO write state.

    ```verilog
    // Three-process FSM: state register
    always @(posedge i_clk_100m or posedge i_rst_100m) begin
          if (i_rst_100m)
             r_st_current <= P_ST_ILDE;
          else
             r_st_current <= r_st_next;
    end
    // Next-state logic
    always @(*) begin
          case (r_st_current)
           P_ST_ILDE:
                 begin
                       if (r_empty_2d[2] == 'd1)
                          if (r_rst_cnt == 'd800)
                              r_st_next <= P_ST_WR_FIFO;
                          else
                              r_st_next <= P_ST_ILDE;
                       else
                          r_st_next <= P_ST_ILDE;
                 end
           P_ST_WR_FIFO :
                 begin
                       if (w_fifo_full_pos)
                          r_st_next <= P_ST_ILDE;
                       else
                          r_st_next <= P_ST_WR_FIFO;
                 end
           default: r_st_next <= P_ST_ILDE;
          endcase
    end
    ```

    []{#p111}

    After FIFO reset, the state machine waits 800 cycles in `IDLE` to meet the Xilinx asynchronous FIFO reset requirements. It then writes until the FIFO is full and returns to `IDLE`. When the empty flag asserts, the next write sequence begins.

2.  In the write state, generate write enable and an incrementing test pattern.

    ```verilog
    // Generate write enable in the write state.
    always @(posedge i_clk_100m or posedge i_rst_100m) begin
          if (i_rst_100m)
             r_fifo_wr_en <= 'd0;
          else if (w_fifo_full_pos)
             r_fifo_wr_en <= 'd0;
          else if (r_st_current == P_ST_WR_FIFO && r_empty_2d[2])
             r_fifo_wr_en <= 'd1;
          else
             r_fifo_wr_en <= r_fifo_wr_en;
    end
    // Generate the data to write.
    always @(posedge i_clk_100m or posedge i_rst_100m) begin
          if (i_rst_100m)
             r_fifo_data <= 'd0;
          else if (w_fifo_full_pos)
             r_fifo_data <= 'd0;
          else if (r_st_current == P_ST_WR_FIFO && r_fifo_wr_en)
             r_fifo_data <= r_fifo_data + 'd1;
          else
             r_fifo_data <= r_fifo_data;
    end
    ```

    The writer drives data and write enable for one additional cycle when `full` asserts. The FIFO rejects this extra word because it is already full. You can observe this in simulation.

3.  This completes the writer. The reader also has two states, an initial state and a FIFO read state. The full flag determines when reading starts. The writer already synchronizes this flag from the faster write clock to the slower read clock, so the reader can use it directly.

    ```verilog
    // Three-process FSM: state register
    always @(posedge i_clk_75m or posedge i_rst_75m) begin
          if (i_rst_75m)
             r_st_current <= P_ST_ILDE;
          else
    ```

    []{#p112}

    ```verilog
             r_st_current <= r_st_next;
    end
    // Next-state logic
    always @(*) begin
          case (r_st_current)
           P_ST_ILDE          :
                 begin
                       if (r_rd_cnt == 'd99)
                              r_st_next <= P_ST_RD_FIFO;
                       else
                          r_st_next <= P_ST_ILDE;
                 end
           P_ST_RD_FIFO :
                 begin
                       if (w_fifo_empty_pos)
                          r_st_next <= P_ST_ILDE;
                       else
                          r_st_next <= P_ST_RD_FIFO;
                 end
           default: r_st_next <= P_ST_ILDE;
          endcase
    end
    ```

    When the state machine detects the full flag in `IDLE`, it waits 100 cycles to allow for the write-to-read delay described in the Xilinx manual. It then reads until the FIFO is empty and returns to `IDLE` to wait for the next full indication.

4.  Generate read enable in the read state.

    ```verilog
    // Generate FIFO read enable.
    always @(posedge i_clk_75m or posedge i_rst_75m) begin
          if (i_rst_75m)
             r_fifo_rd_en <= 'd0;
          else if (w_fifo_empty_pos)
             r_fifo_rd_en <= 'd0;
          else if (r_st_current == P_ST_RD_FIFO && r_st_cnt == 'd0)
             r_fifo_rd_en <= 'd1;
          else
             r_fifo_rd_en <= r_fifo_rd_en;
    end
    ```

    Assert read enable on entering the read state. When the FIFO reports empty, return to `IDLE` and wait for it to fill again. Using the rising edge of `empty` to stop reading causes one extra read request.

    []{#p113}

    The FIFO is already empty, so this request does not return spurious data as a valid word. Check this behavior in simulation.

## 9.4 FIFO Simulation and Results {#ch9-s4}

1.  Supply a 50 MHz clock and reset in the testbench. The design generates the output clocks.

    ```verilog
    module TB_SIM_FIFO();
    reg clk,rst_n;
    initial begin
          clk      <= 'd0;
          rst_n    <= 'd0;
          #100;
          rst_n    <= 'd1;
    end
    always begin
          clk <= 'd0;
          #10;
          clk <= 'd1;
          #10;
    end
    TOP_FIFO_WR_RD TOP_FIFO_WR_RD_u0
    (
          .i_clk        (clk),
          .i_rst_n      (rst_n)
    );
    endmodule
    ```

2.  Check each of the three modules. Begin with the clocks and reset signals.

    ![Figure 9-13 Clocks and resets](<RK_7020_FPGA.assets/p113_img1.png>){#fig-9-13 width=92%}

    []{#p114}

    The PLL generates 100 MHz and 75 MHz clocks. Figure 9-13 shows that both clocks and their corresponding reset signals behave as expected.

3.  Inspect the FIFO write module.

    ![Figure 9-14 FIFO write control](<RK_7020_FPGA.assets/p114_img1.png>){#fig-9-14 width=92%}

    During FIFO reset in the 75 MHz domain, write enable stays low and no writes occur. After reset, the writer waits 800 cycles of the 100 MHz clock to meet the Xilinx reset requirements. It then enters the write state, asserts write enable and generates test data. As soon as `FULL` asserts, the state machine returns to `IDLE`.

    As discussed earlier, write enable and data remain active for an extra cycle when `FULL` asserts. The acknowledge output enabled in the IP configuration identifies accepted writes. Zoom in on Figure 9-14 to see the final transfer.

    ![Figure 9-15 Final FIFO write](<RK_7020_FPGA.assets/p114_img2.png>){#fig-9-15 width=92%}

    Since `ACK` follows `WR_EN` by one cycle, Figure 9-15 shows that the FIFO accepted 1022 and rejected 1023.

4.  Finally, inspect the read logic.

    ![Figure 9-16 FIFO read control](<RK_7020_FPGA.assets/p114_img3.png>){#fig-9-16 width=92%}

    After detecting `FULL`, the controller waits 100 cycles, enters the read state and asserts the FIFO read enable. Data appears one cycle later. When the FIFO empties, the controller returns to `IDLE` and waits for the FIFO to fill again.

    The extra read request when `empty` asserts illustrates why we enabled the `valid` output. It identifies which output data to use. Zoom in on Figure 9-16.

    []{#p115}

    ![Figure 9-17 Final FIFO read](<RK_7020_FPGA.assets/p115_img1.png>){#fig-9-17 width=92%}

    In standard mode, data follows `RD_EN` by one cycle and `valid` aligns with the data. The last valid byte is `8'hfe`. This FIFO splits each 16-bit input word into two 8-bit outputs. Concatenating the preceding byte `8'h03` and the last byte `8'hfe` gives `16'd1022`. This matches the last accepted write and confirms that the FIFO outputs the high byte first.

## 9.5 Adding an Integrated Logic Analyzer {#ch9-s5}

1.  Mark the FIFO control signals and read data for capture as shown below.

    ![Figure 9-18 Marking signals for debug](<RK_7020_FPGA.assets/p115_img2.png>){#fig-9-18 width=60%}

2.  Synthesize the project and set the capture depth.

    []{#p116}

    ![Figure 9-19 Setting the capture depth](<RK_7020_FPGA.assets/p116_img1.png>){#fig-9-19 width=92%}

3.  Check that Vivado has written the debug settings to the constraints file.

    ![Figure 9-20 Debug settings in the constraints file](<RK_7020_FPGA.assets/p116_img2.png>){#fig-9-20 width=92%}

With the debug signals in place, add timing constraints.

## 9.6 Adding Timing Constraints {#ch9-s6}

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 9-21 Adding timing constraints](<RK_7020_FPGA.assets/p116_img3.png>){#fig-9-21 width=92%}

2.  In the **Create Clock** dialog, enter the clock parameters as shown below.

    []{#p117}

    ![Figure 9-22 Constraining the primary clock](<RK_7020_FPGA.assets/p117_img1.png>){#fig-9-22 width=59%}

3.  Save the changes and check the clock constraint in the constraints file.

    ![Figure 9-23 Primary clock constraint in the file](<RK_7020_FPGA.assets/p117_img2.png>){#fig-9-23 width=92%}

Once you have confirmed the clock constraint, proceed to the pin assignments.

## 9.7 Adding Pin Constraints {#ch9-s7}

The design now includes the logic analyzer and timing constraints. The pins still need to be assigned.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 9-24 Opening the design for pin assignment](<RK_7020_FPGA.assets/p117_img3.png>){#fig-9-24 width=34%}

2.  Assign the pins as shown below.

    ![Figure 9-25 Pin assignments](<RK_7020_FPGA.assets/p117_img4.png>){#fig-9-25 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    ![Figure 9-26 Pin constraints in the file](<RK_7020_FPGA.assets/p117_img5.png>){#fig-9-26 width=70%}

[]{#p118}

## 9.8 Testing on the Board {#ch9-s8}

Generate the bitstream after applying all constraints. Since the design crosses clock domains, check the timing results. This design has no timing violations.

![Figure 9-27 Timing results](<RK_7020_FPGA.assets/p118_img1.png>){#fig-9-27 width=92%}

Program the FPGA and open the ILA. Trigger on the rising edge of `r_fifo_wr_en` to inspect writes.

![Figure 9-28 Triggering on the rising edge of write enable](<RK_7020_FPGA.assets/p118_img2.png>){#fig-9-28 width=92%}

![Figure 9-29 Final write](<RK_7020_FPGA.assets/p118_img3.png>){#fig-9-29 width=92%}

The data increments while `r_fifo_wr_en` is high. The writer generates an extra word when `FULL` asserts. As in simulation, `ACK` shows that the FIFO did not accept 1023.

Next, trigger on the rising edge of `w_fifo_data_valid` to inspect reads.

![Figure 9-30 Rising edge of w_fifo_data_valid](<RK_7020_FPGA.assets/p118_img4.png>){#fig-9-30 width=92%}

[]{#p119}

![Figure 9-31 Falling edge of w_fifo_data_valid](<RK_7020_FPGA.assets/p119_img1.png>){#fig-9-31 width=92%}

Read data is valid while `w_fifo_data_valid` is high. When the FIFO empties, the last valid byte is `8'hfe`, as in simulation. The experiment demonstrates successful asynchronous transfer.

**Note:** The original text gives 1023 for the reconstructed final word. The bytes `03` and `FE` form `0x03FE` (1022), consistent with the final acknowledged write.

## 9.9 Summary {#ch9-s9}

This chapter covered FIFO applications and the configuration and instantiation of FIFO Generator in Vivado. We used an asynchronous FIFO in standard mode to convert between port widths. Try FWFT mode and compare the resulting data.

[]{#p120}

# Chapter 10. UART Serial Communication {#ch10}

UART stands for Universal Asynchronous Receiver/Transmitter. Serial interfaces such as RS-232, RS-499, RS-423, RS-422 and RS-485 are common in embedded systems and industrial control. The programmable logic (PL) on this board has no dedicated onboard UART interface. For this experiment, connect an external USB-to-serial adapter to the 40-pin expansion header.

## 10.1 Introduction to UART {#ch10-s1}

Parallel communication sends several bits simultaneously on separate lines, usually as bytes or words. It requires more wires, and at higher speeds the bits may arrive at different times. Conventional parallel links therefore suit short distances, typically under 30 m, and relatively low speeds.

Serial communication sends one bit at a time over a single data line. If each transfer takes time T, eight parallel lines carry one byte in T, while a serial line needs 8T for the same eight bits. Serial transmission saves wiring and cost, though at equal signaling rates it takes longer to transfer wide words. This makes simple serial links useful over longer distances at low speeds.

Synchronous serial protocols such as I²C and SPI coordinate transfers with a common clock. The sender and receiver establish timing before exchanging a continuous bit stream. Asynchronous protocols such as UART allow the sender to start a character at any time, so each character needs start and stop bits.

A UART converts parallel data to serial form for transmission and converts incoming serial data back to parallel form.

Use two signal lines, one for each direction. Connect the PC's TX to the FPGA's RX and the PC's RX to the FPGA's TX. Connecting two transmitters or two receivers together will prevent communication. On the external USB-to-serial adapter, double-check that TX goes to FPGA RX and RX goes to FPGA TX.

[]{#p121}

![Figure 10-1 Connecting the serial interface to a PC](<RK_7020_FPGA.assets/p121_img1.png>){#fig-10-1 width=92%}

A UART frame consists of a start bit, data bits, an optional parity bit and one or more stop bits.

![Figure 10-2 Asynchronous serial frame format](<RK_7020_FPGA.assets/p121_img2.png>){#fig-10-2 width=92%}

**Start bit.** The line idles high. To start a frame, the transmitter pulls it low for one bit period. The receiver detects the falling edge and samples the frame at the configured baud rate.

**Data.** The payload typically contains five to eight bits with parity. Some UARTs support nine bits without parity. The least significant bit usually goes first.

**Parity.** Noise, mismatched baud rates or long cables can cause transmission errors. The receiver checks the number of ones in the data and parity bit together. With even parity, the total must be even. With odd parity, it must be odd. A mismatch indicates a transmission error.

**Stop bit.** The transmitter holds the line high for one to two bit periods to mark the end of the frame.

Both ends must use the same frame format and rate. Common choices are 5, 6, 7 or 8 data bits (usually 8), odd, even or no parity, and 1 (default), 1.5 or 2 stop bits. Typical rates include 9600, 19200, 38400, 57600 and 115200 baud.

Baud rate measures symbols per second. With binary signaling, each symbol represents one bit.

[]{#p122}

Common UART rates include 4800, 9600 and 115200 baud. This experiment uses 115200 baud.

The bit rate in bits per second (bps) equals the symbol rate times the number of bits per symbol. At 115200 baud with one bit per symbol, the bit rate is 115200 bps and each bit lasts 1/115200 s.

Once configured for the required frame format and rate, the UART performs serial/parallel conversion. External drivers handle electrical signaling. RS-232 uses single-ended inputs and outputs, while RS-422 and RS-485 use differential signaling. Consult the corresponding interface standards for details.

## 10.2 Objective {#ch10-s2}

Use a serial terminal on the PC to send data to the board. The PL receives it through the USB-to-UART adapter and echoes it back to the PC, completing the loopback test.

## 10.3 Design {#ch10-s3}

The FPGA receiver `uart_rx` converts serial data on `uart_rxd` into parallel output `uart_rx_data`. This output is only valid at certain times. The receiver asserts `uart_rx_done` to indicate that a complete word is ready for downstream logic.

The transmitter `uart_tx` converts the parallel word back to a serial stream and sends it to the PC on `uart_txd`. Connect `uart_rx_data` to the input `uart_tx_data` of the same width. Use `uart_rx_done` to drive `uart_tx_en` so that transmission starts as soon as the receiver finishes decoding the word.

In a larger design, other modules may supply transmit data. The busy flag `uart_tx_busy` tells those modules to keep the data stable during transmission to avoid corruption or loss.

The following block diagram shows the complete system.

[]{#p123}

![Figure 10-3 Top-level system block diagram](<RK_7020_FPGA.assets/p123_img1.png>){#fig-10-3 width=92%}

### 10.3.1 UART_RX module {#ch10-s3-1}

The receiver takes the system clock, system reset and serial input. It outputs the received word and a valid flag to tell the next module when a complete frame has arrived.

![Figure 10-4 UART receiver interface](<RK_7020_FPGA.assets/p123_img2.png>){#fig-10-4 width=92%}

Before coding, choose the frame format and baud rate. We use 8 data bits, 1 stop bit, no parity and 115200 bps.

![Figure 10-5 Serial frame timing](<RK_7020_FPGA.assets/p123_img3.png>){#fig-10-5 width=92%}

At 115200 baud, one bit takes 1/115200 s. The board oscillator runs at 50 MHz, with a period of 20 ns. Thus `cnt = (10^9 / 115200) / 20 ≈ 434` system clock cycles per bit. A divider can derive the UART timing from the 50 MHz clock.

Synchronize the serial input through two flip-flops to reduce the risk of metastability propagating. A flip-flop needs its input to remain stable during its setup and hold intervals. An asynchronous input cannot guarantee these conditions. In the following example, register B samples data from another clock domain.

[]{#p124}

![Figure 10-6 Register sampling across clock domains](<RK_7020_FPGA.assets/p124_img1.png>){#fig-10-6 width=64%}

If the input D violates the setup time Tsu or hold time Th, the output Q may enter an indeterminate state called metastability.

![Figure 10-7 Metastability timing](<RK_7020_FPGA.assets/p124_img2.png>){#fig-10-7 width=57%}

Sampling a signal during a transition can produce an unpredictable output. The time it takes to settle to 0 or 1 is the resolution time. An unsettled output can propagate through subsequent flip-flops.

- **Single-bit signals.** Use two or three cascaded registers as a synchronizer. ASIC libraries often provide dedicated synchronizer cells. Placing the stages close together gives the first stage more time to settle before the next stage samples it. In an FPGA, use a two- or three-stage register chain.
- **Multibit signals.** Use an asynchronous FIFO or a handshake protocol. The asynchronous request and acknowledge signals still need single-bit synchronization. Asynchronous FIFOs also use synchronizers internally.

The serial input is one bit wide, so a register chain is appropriate.

1.  Synchronize the input through two stages.

    ```verilog
    // Synchronize the asynchronous input.
    always @(posedge clk or negedge rst_n) begin
       if(!rst_n) begin
             uart_rxd_d0 <= 1'b0;
             uart_rxd_d1 <= 1'b0;
             uart_rxd_d2 <= 1'b0;
       end
       else begin
             uart_rxd_d0 <= uart_rxd;
             uart_rxd_d1 <= uart_rxd_d0;
    ```

    []{#p125}

    ```verilog
                uart_rxd_d2 <= uart_rxd_d1;
          end
    end
    ```

2.  Detect the falling edge of `uart_rxd` to capture the start bit. Generate a one-cycle `start_en` pulse and assert `rx_flag` while reception is in progress. Start the system clock counter and the receive bit counter `rx_cnt`.

    ```verilog
    // Detect the start bit and generate a one-cycle pulse.
    assign start_en = uart_rxd_d2 & (~uart_rxd_d1) & (~rx_flag);
    // Receive flag
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n)
                rx_flag <= 1'b0;
          else if(start_en)        // Start bit detected
                rx_flag <= 1'b1; // Reception in progress
          // Clear the flag halfway through the stop bit.
          else if((rx_cnt == 4'd9) && (baud_cnt == BAUD_CNT_MAX/2 - 1'b1))
                rx_flag <= 1'b0;
          else
                rx_flag <= rx_flag;
    end
    // Baud counter
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n)
                baud_cnt <= 16'd0;
          else if(rx_flag) begin      // Count cyclically during reception.

                if(baud_cnt < BAUD_CNT_MAX - 1'b1)
                   baud_cnt <= baud_cnt + 16'b1;
                else
                   baud_cnt <= 16'd0; // Wrap after one bit period.
          end
          else
                baud_cnt <= 16'd0;    // Clear when reception ends.
    end
    // Receive bit counter
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n)
                rx_cnt <= 4'd0;
    ```

    []{#p126}

    ```verilog
          else if(rx_flag) begin                  // Count only while receiving.

                if(baud_cnt == BAUD_CNT_MAX - 1'b1) // One bit period elapsed

                      rx_cnt <= rx_cnt + 1'b1;      // Advance to the next bit.
                else
                      rx_cnt <= rx_cnt;
          end
          else
                rx_cnt <= 4'd0;                     // Clear after reception.
    end
    ```

    `BAUD_CNT_MAX = CLK_FREQ / UART_BPS` gives the number of system clock cycles per bit. Counting from zero through `BAUD_CNT_MAX - 1` spans one bit period. At each terminal count, `rx_cnt` advances to identify the current bit.

3.  Use the bit counter to convert incoming serial data to a parallel word. Start with the least significant bit and assemble the complete byte over eight bit periods.

    ```verilog
    // Store the input bit selected by rx_cnt.
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n)
                rx_data_t <= 8'b0;
          else if(rx_flag) begin                              // Receiving
                if(baud_cnt == BAUD_CNT_MAX/2 - 1'b1) begin // Sample at mid-bit.

                  case(rx_cnt)
                        4'd1 : rx_data_t[0] <= uart_rxd_d2; // Least significant bit
                        4'd2 : rx_data_t[1] <= uart_rxd_d2;
                        4'd3 : rx_data_t[2] <= uart_rxd_d2;
                        4'd4 : rx_data_t[3] <= uart_rxd_d2;
                        4'd5 : rx_data_t[4] <= uart_rxd_d2;
                        4'd6 : rx_data_t[5] <= uart_rxd_d2;
                        4'd7 : rx_data_t[6] <= uart_rxd_d2;
                        4'd8 : rx_data_t[7] <= uart_rxd_d2; // Most significant bit
                        default : ;
                      endcase
                end
                else
                      rx_data_t <= rx_data_t;
          end
          else
    ```

    []{#p127}

    ```verilog
                rx_data_t <= 8'b0;
    end
    ```

4.  Assert the completion flag and present the received data.

    ```verilog
    // Register the completion flag and received word.
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n) begin
                uart_rx_done <= 1'b0;
                uart_rx_data <= 8'b0;
          end
          // Midpoint of the stop bit
          else if(rx_cnt == 4'd9 && baud_cnt == BAUD_CNT_MAX/2 - 1'b1) begin
                uart_rx_done <= 1'b1    ;    // Assert done.
                uart_rx_data <= rx_data_t;   // Output the received byte.
          end
          else begin
                uart_rx_done <= 1'b0;
                uart_rx_data <= uart_rx_data;
          end
    end
    ```

### 10.3.2 UART_TX module {#ch10-s3-2}

The transmitter converts parallel words to serial data, reversing the receiver's operation.

![Figure 10-8 UART transmitter interface](<RK_7020_FPGA.assets/p127_img1.png>){#fig-10-8 width=72%}

The transmitter uses a 16-bit clock counter `baud_cnt` and a 4-bit bit counter `tx_cnt`. When the receiver asserts `uart_tx_en`, the transmitter latches the data in `tx_data_t` and asserts `uart_tx_busy`. The busy flag stays high while `tx_cnt` selects successive bits for `uart_txd`. Count 9 starts the stop bit. After one stop-bit period the transmitter clears the busy flag and returns to idle.

1.  When the receiver asserts enable, assert busy to indicate transmission.

    []{#p128}

    ```verilog
    // Latch the parallel input and assert busy on enable.
    always @(posedge clk or negedge rst_n) begin
         if(!rst_n) begin
               tx_data_t <= 8'b0;
               uart_tx_busy <= 1'b0;
         end
         // Start transmission.
         else if(uart_tx_en) begin
               tx_data_t <= uart_tx_data;
               uart_tx_busy <= 1'b1;
         end
         // Finish at the end of the stop bit.
         else if(tx_cnt == 4'd9 && baud_cnt == BAUD_CNT_MAX - 1) begin
               tx_data_t <= 8'b0;      // Clear the data register.
               uart_tx_busy <= 1'b0;   // Clear busy.
         end
         else begin
               tx_data_t <= tx_data_t;
               uart_tx_busy <= uart_tx_busy;
         end
    end
    ```

2.  Advance the transmit bit counter while sending.

    ```verilog
    // Transmit bit counter
    always @(posedge clk or negedge rst_n) begin
         if(!rst_n)
               tx_cnt <= 4'd0;
         else if(uart_tx_en)
               tx_cnt <= 16'd0;
         else if(uart_tx_busy) begin          // Count only during transmission.

               if(baud_cnt == BAUD_CNT_MAX - 1'b1) // One bit period elapsed

                  tx_cnt <= tx_cnt + 1'b1;       // Advance to the next bit.
               else
                  tx_cnt <= tx_cnt;
         end
         else
               tx_cnt <= 4'd0;              // Clear at the end of transmission.
    end
    ```

3.  Use the counter to select the serial output bit.

    []{#p129}

    ```verilog
    always @(posedge clk or negedge rst_n) begin
          if(!rst_n)
                uart_txd <= 1'b1;
          else if(uart_tx_busy) begin
                case(tx_cnt)
                   4'd0 : uart_txd <= 1'b0         ; // Start bit
                   4'd1 : uart_txd <= tx_data_t[0]; // Least significant bit
                   4'd2 : uart_txd <= tx_data_t[1];
                   4'd3 : uart_txd <= tx_data_t[2];
                   4'd4 : uart_txd <= tx_data_t[3];
                   4'd5 : uart_txd <= tx_data_t[4];
                   4'd6 : uart_txd <= tx_data_t[5];
                   4'd7 : uart_txd <= tx_data_t[6];
                   4'd8 : uart_txd <= tx_data_t[7]; // Most significant bit
                   4'd9 : uart_txd <= 1'b1         ; // Stop bit
                   default : uart_txd <= 1'b1;
                endcase
          end
          else
                uart_txd <= 1'b1;                     // Idle high
    end
    ```

## 10.4 UART Driver Simulation and Results {#ch10-s4}

1.  Generate a clock, reset and test data for the UART driver.

    ```verilog
    //parameter define
    parameter      CLK_PERIOD = 20;// 20 ns clock period
    //reg define
    reg                sys_clk   ;   // Clock
    reg                sys_rst_n;    // Reset
    reg                uart_rxd ;    // UART receive input
    //wire define
    wire               uart_txd ;    // UART transmit output
    //*****************************************************
    //**                         main code
    //*****************************************************
    // Send 8'h55 (8'b0101_0101).
    ```

    []{#p130}

    ```verilog
    initial begin
          sys_clk <= 1'b0;
          sys_rst_n <= 1'b0;
          uart_rxd <= 1'b1;
          #200
          sys_rst_n <= 1'b1;
          #1000
          uart_rxd <= 1'b0;      // Start bit
          #8680
          uart_rxd <= 1'b1;      //D0
          #8680
          uart_rxd <= 1'b0;      //D1
          #8680
          uart_rxd <= 1'b1;      //D2
          #8680
          uart_rxd <= 1'b0;      //D3
          #8680
          uart_rxd <= 1'b1;      //D4
          #8680
          uart_rxd <= 1'b0;      //D5
          #8680
          uart_rxd <= 1'b1;      //D6
          #8680
          uart_rxd <= 1'b0;      //D7
          #8680
          uart_rxd <= 1'b1;      // Stop bit
          #8680
          uart_rxd <= 1'b1;      // Idle
    end
    // Toggle every 10 ns for a 50 MHz clock.
    always #(CLK_PERIOD/2) sys_clk = ~sys_clk;
    // Instantiate the top-level module.
    uart_top      uart_top_u0(
          .sys_clk       (sys_clk   ),
          .sys_rst_n     (sys_rst_n),
          .uart_rxd      (uart_rxd ),
          .uart_txd      (uart_txd )
        );
    ```

    Wait 1000 ns after releasing reset, then pull `uart_rxd` low for the start bit. After 8680 ns (434 × 20 ns, one bit period at 115200 baud), send bit 0.

    []{#p131}

    Repeat for all eight data bits and then send the stop bit.

2.  Inspect the `uart_rx` simulation.

    ![Figure 10-9 UART receiver](<RK_7020_FPGA.assets/p131_img1.png>){#fig-10-9 width=92%}

    When `uart_rxd` goes low, `start_en` goes high to start reception. The bit counter shows that the receiver asserts done after receiving eight bits.

    ![Figure 10-10 Complete receive sequence](<RK_7020_FPGA.assets/p131_img2.png>){#fig-10-10 width=92%}

    When `uart_rx_done` asserts, the decoded byte is `0x55`, matching the stimulus.

3.  The `uart_tx` module starts transmitting when `uart_rx_done` goes high.

    ![Figure 10-11 Transmitting the received data](<RK_7020_FPGA.assets/p131_img3.png>){#fig-10-11 width=92%}

    When `uart_tx_en` asserts, TX goes low to start the frame. The transmitter asserts `uart_tx_busy` while sending the eight data bits, then drives `uart_txd` high to end the frame.

The source also gives an odd-parity example for `8'd1`. Bit 0 is 1 and the remaining bits are 0. Since the word already has an odd number of ones, the parity bit is 0, followed by a high stop bit. This example differs from the no-parity configuration used here.

## 10.5 Adding an Integrated Logic Analyzer {#ch10-s5}

1.  Mark the two UART serial lines and the parallel data after conversion for capture.

    []{#p132}

    ![Figure 10-12 Marking signals for debug](<RK_7020_FPGA.assets/p132_img1.png>){#fig-10-12 width=83%}

2.  Synthesize the project and set the capture depth.

    ![Figure 10-13 Setting the capture depth](<RK_7020_FPGA.assets/p132_img2.png>){#fig-10-13 width=92%}

3.  Check that Vivado wrote the debug settings to the constraints file.

    []{#p133}

    ![Figure 10-14 Debug settings in the constraints file](<RK_7020_FPGA.assets/p133_img1.png>){#fig-10-14 width=92%}

With the debug signals in place, add timing constraints.

## 10.6 Adding Timing Constraints {#ch10-s6}

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 10-15 Adding timing constraints](<RK_7020_FPGA.assets/p133_img2.png>){#fig-10-15 width=92%}

2.  In the **Create Clock** dialog, enter the clock parameters as shown below.

    ![Figure 10-16 Constraining the primary clock](<RK_7020_FPGA.assets/p133_img3.png>){#fig-10-16 width=59%}

3.  Save the changes and check the clock constraint in the constraints file.

    ![Figure 10-17 Primary clock constraint in the file](<RK_7020_FPGA.assets/p133_img4.png>){#fig-10-17 width=92%}

Once you have confirmed the clock constraint, proceed to the pin assignments.

[]{#p134}

## 10.7 Adding Pin Constraints {#ch10-s7}

The design now includes the logic analyzer and timing constraints. The pins still need to be assigned.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 10-18 Opening the design for pin assignment](<RK_7020_FPGA.assets/p134_img1.png>){#fig-10-18 width=34%}

2.  Assign the pins as shown below.

    ![Figure 10-19 Pin assignments](<RK_7020_FPGA.assets/p134_img2.png>){#fig-10-19 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    ![Figure 10-20 Pin constraints in the file](<RK_7020_FPGA.assets/p134_img3.png>){#fig-10-20 width=92%}

## 10.8 Testing on the Board {#ch10-s8}

Generate the bitstream after applying the constraints and check the timing results. There are no violations in this design.

[]{#p135}

![Figure 10-21 Timing results](<RK_7020_FPGA.assets/p135_img1.png>){#fig-10-21 width=92%}

The PL has no dedicated onboard serial interface, so use an external USB-to-serial adapter.

![Figure 10-22 Adapter connections](<RK_7020_FPGA.assets/p135_img2.jpg>){#fig-10-22 width=82%}

The blue jumper connects adapter RX to FPGA TX. The magenta jumper connects adapter TX to FPGA RX.

Open a serial terminal on the adapter's port. Select 8 data bits, 1 stop bit, no parity and 115200 baud. Send `RK-ZYNQ7020-F` and check the echoed text.

[]{#p136}

![Figure 10-23 UART loopback test](<RK_7020_FPGA.assets/p136_img1.png>){#fig-10-23 width=92%}

## 10.9 Summary {#ch10-s9}

This experiment illustrated the fundamentals of serial communication. You should now understand what causes metastability and how to reduce its effects. You should also be able to implement serial-to-parallel and parallel-to-serial conversion, two common interface operations.

[]{#p137}

# Chapter 11. RS-485 Serial Communication {#ch11}

RS-485 defines electrical characteristics for transmitters and receivers in serial systems using a UART. Its noise immunity, long reach and ability to connect several transceivers on one network make it popular in industrial control and similar applications.

## 11.1 Introduction to RS-485 {#ch11-s1}

The UART chapter introduced serial communication. RS-232, RS-422 and RS-485 specify different electrical interfaces. RS-232 uses single-ended signaling, while RS-422 and RS-485 use differential signaling.

In single-ended transmission, the voltage between a signal line and ground represents logic 0 or 1. Differential transmission uses two lines carrying signals of equal amplitude and opposite polarity. The voltage difference represents the logic level.

![Figure 11-1 Differential transmission](<RK_7020_FPGA.assets/p137_img1.png>){#fig-11-1 width=92%}

Common-mode noise has the same frequency, amplitude and phase on both lines. In a single-ended circuit with ground at 0 V, interference on the signal line appears in the received voltage. In a differential circuit, subtracting the two line voltages cancels common-mode interference. The extra signal wire improves noise immunity.

![Figure 11-2 Common-mode noise rejection](<RK_7020_FPGA.assets/p137_img2.png>){#fig-11-2 width=92%}

RS-232 is an early interface standard that uses inverted logic and single-ended signaling. One transmit line, one receive line and a ground connection support full-duplex communication. Limited noise immunity restricts the data rate and practical range, typically to less than 15 m.

[]{#p138}

RS-232 only supports point-to-point links.

RS-422 introduced balanced differential signaling to address these limitations. It supports up to 10 Mbps over 40 ft (about 12.2 m) and distances up to 4000 ft (about 1219 m) at rates below 100 kbps. Full-duplex operation requires four signal wires, one transmit pair and one receive pair. One transmitter can drive up to ten receivers on a bus.

RS-485 extends RS-422 with bidirectional multipoint operation. The two-wire configuration used here shares lines A and B between transmission and reception, so it operates in half-duplex mode. Each device uses enable signals to control its direction. With suitable transceiver loading, the bus can accommodate up to 128 transceivers in the example described here.

## 11.2 RS-485 Hardware {#ch11-s2}

The onboard RS-485 transceiver connects directly to the PL pins.

![Figure 11-3 RS-485 interface circuit](<RK_7020_FPGA.assets/p138_img1.png>){#fig-11-3 width=88%}

The Zynq PL uses single-ended logic levels, with 3.3 V for logic 1 and 0 V for logic 0. The RS-485 bus represents bits by the voltage difference between two lines. The SP3485 transceiver converts between these levels.

Table: Table 11-1 SP3485 pin functions {#tbl-11-1}

|Pin|Name|Function|
|---|---|---|
|1|RO|Receiver output to the PL|
|2|RE|Receiver enable, active low|
|3|DE|Driver enable, active high|
|4|DI|Driver input from the PL|
|5|GND|Ground|
|6|A|Noninverting differential line (+)|
|7|B|Inverting differential line (−)|

[]{#p139}

The SP3485 interprets A − B above +0.2 V as logic 1 and below −0.2 V as logic 0. The following diagram simplifies the network formed by R1, R3 and R4.

![Figure 11-4 Circuit at pins A and B](<RK_7020_FPGA.assets/p139_img1.png>){#fig-11-4 width=92%}

Choose equal values for R1 and R3. The voltage across R4 must exceed 0.2 V to maintain the required difference between A and B. The 3:1:3 resistor ratio divides the 3.3 V supply into seven equal parts. The voltage at A is 3.3 × 4/7 ≈ 1.88 V, the drop across R4 is 3.3/7 ≈ 0.47 V and the voltage at B is 3.3 × 3/7 ≈ 1.41 V.

Half-duplex operation requires direction control. In Figure 11-3, pin 2 of the SP3485 enables the receiver when low and pin 3 enables the driver when high. Tie these pins together and drive them with `RS485_DE`. High selects transmit and low selects receive.

## 11.3 Objective {#ch11-s3}

Repeat the UART loopback experiment over RS-485. Send data from a PC terminal through an RS-485 adapter to the board. The PL echoes the received data to the PC through the onboard transceiver.

## 11.4 Design {#ch11-s4}

Half-duplex communication requires a protocol to coordinate bus access. Each frame starts with `8'h55`, followed by the payload length and then the payload. With a 256-entry FIFO, this design accepts lengths of 1 to 255 bytes.

1.  The RS-485 receiver uses the UART receive format described earlier. This version implements the receive logic as a state machine.

    ```verilog
    always@(*)
    begin
       case(state)
            S_IDLE:
                 if(rx_negedge)
                      next_state <= S_START;
                 else
                      next_state <= S_IDLE;
    ```

    []{#p140}

    ```verilog
            S_START:
                 if(cycle_cnt == CYCLE - 1)//one data cycle
                      next_state <= S_REC_BYTE;
                 else
                      next_state <= S_START;
            S_REC_BYTE:
                 if(cycle_cnt == CYCLE - 1     && bit_cnt == 3'd7)   //receive
    8bit data
                      next_state <= S_STOP;
                 else
                      next_state <= S_REC_BYTE;
            S_STOP:
                 if(cycle_cnt == CYCLE/2 - 1)//half bit cycle,to avoid
    missing the next byte receiver
                      next_state <= S_DATA;
                 else
                      next_state <= S_STOP;
            S_DATA:
                 if(rx_data_ready)    //data receive complete
                      next_state <= S_IDLE;
                 else
                      next_state <= S_DATA;
            default:
                 next_state <= S_IDLE;
       endcase
    end
    ```

2.  The transmitter also follows the UART format. Its state machine controls the following sequence.

    ```verilog
    always@(*)
    begin
       case(state)
            S_IDLE:
                 if(tx_data_valid == 1'b1)
                      next_state <= S_START;
                 else
                      next_state <= S_IDLE;
            S_START:
                 if(cycle_cnt == CYCLE - 1)
                      next_state <= S_SEND_BYTE;
                 else
                      next_state <= S_START;
    ```

    []{#p141}

    ```verilog
           S_SEND_BYTE:
                 if(cycle_cnt == CYCLE - 1     && bit_cnt == 3'd7)
                       next_state <= S_STOP;
                 else
                       next_state <= S_SEND_BYTE;
           S_STOP:
                 if(cycle_cnt == CYCLE - 1)
                       next_state <= S_IDLE;
                 else
                       next_state <= S_STOP;
           default:
                 next_state <= S_IDLE;
       endcase
    end
    ```

3.  Set DE to 0 initially to receive data from the PC. Store the payload in a 256-entry FIFO, excluding the `8'h55` marker and length byte. Then set DE to 1, read the FIFO and transmit the payload.

    Advance the state machine if the first byte is `8'h55`.

    ```verilog
    RCV_HEAD:
           begin
                 if (rx_data_valid == 1'b1 && rx_data == 8'h55)      //when
    received data is valid and data is 8'h55,it means the start of data
                       state <= RCV_COUNT ;
         end
    ```

4.  In `RCV_COUNT`, enter the receive state for a positive length. Return to `IDLE` for zero.

    ```verilog
    RCV_COUNT:
            begin
                 if (rx_data_valid == 1'b1)       //record data counter
                 begin
                        if (rx_data > 0)
                           state <= RCV_DATA ;
                        else
                           state <= IDLE ;
                        data_count <= rx_data ;
                 end
         end
    ```

5.  In `RCV_DATA`, write the data to the FIFO and check the length. Switch the bus to transmit and advance to the next state.

    ```verilog
    RCV_DATA:
           begin
    ```

    []{#p142}

    ```verilog
           fifo_wren      <= rx_data_valid ;
           fifo_wdata <= rx_data ;
           if (rx_data_valid == 1'b1)
           begin
                 if (rx_cnt == data_count - 1)
                 begin
                       rx_cnt     <= 8'd0 ;
                       rs485_de   <= 1'b1 ;
                       state      <= WAIT ;
                 end
                 else
                       rx_cnt <= rx_cnt + 1'b1 ;
           end
    end
    ```

6.  Allow 1 ms in `WAIT` for reliable bus turnaround.

    ```verilog
    WAIT:
      begin
            fifo_wren   <= 1'b0 ;
            if (wait_cnt >= CLK_FRE * 1000)
              begin
               wait_cnt <= 32'd0 ;
               state <= SEND_WAIT;
              end else begin
               wait_cnt <= wait_cnt + 32'd1;
              end
      end
    ```

7.  Transmit the FIFO contents. The `SEND_WAIT` state controls read enable `fifo_rden` and checks for completion. Return to `IDLE` once all bytes have been sent.

    ```verilog
    SEND_WAIT:
            begin
                if (tx_data_ready == 1'b1)
                begin
                    if (tx_cnt == data_count)
                    begin
                        tx_cnt         <= 8'd0 ;
                        fifo_rden      <= 1'b0 ;
                        state          <= IDLE ;
                    end
                    else
                    begin
                        fifo_rden      <= 1'b1 ;
    ```

    []{#p143}

    ```verilog
                              state          <= SEND ;
                        end
                     end
                     tx_data_valid    <= 1'b0 ;
                 end
                 SEND:
                 begin
                     fifo_rden        <= 1'b0 ;
                     tx_data_valid    <= 1'b1 ;
                if(tx_data_valid == 1'b1 && tx_data_ready == 1'b1
    && tx_cnt < data_count)
                begin
                    tx_cnt <= tx_cnt + 8'd1; //Send data counter
                    state <= SEND_WAIT ;
                end
            end
    ```

## 11.5 RS-485 Driver Simulation and Results {#ch11-s5}

1.  Follow the UART simulation procedure. Check each module separately, starting with the transmitter. Then connect its output to the receiver and check loopback operation.

    ```verilog
    module SIM_TB_RS485();
    reg clk , rst ;
    // Define the 8-bit transmit data.
    reg      [7:0]                                i_user_tx_data ;
    reg                                           i_user_tx_valid;
    wire                                          o_user_tx_ready;
    wire                                          w_user_tx_rst   ;
    wire                                          w_user_tx_clk   ;
    wire                                          uart_data       ;
    // Clock
    initial begin
          clk <= 'd0;
          rst <= 'd0;
          #105
    ```

    []{#p144}

    ```verilog
          @(posedge clk)rst <= 'd1;
    end
    always begin
          clk <= 0;
          #10;
          clk <= 1;
          #10;
    end
    uart_tx#
    (
          .CLK_FRE         (50),
          .BAUD_RATE       (115200)
    ) uart_tx_inst
    (
          .clk                         (clk               ),
          .rst_n                       (rst               ),
          .tx_data                     (i_user_tx_data    ),
          .tx_data_valid               (i_user_tx_valid       ),
          .tx_data_ready               (o_user_tx_ready       ),
          .tx_pin                      (                  )
    );
    // Generate test data.
    always @(posedge clk or negedge rst) begin
          if (~rst)
             i_user_tx_data <= 'd0;
          else if (i_user_tx_valid && o_user_tx_ready)
             i_user_tx_data <= i_user_tx_data + 'd1;
          else
             i_user_tx_data <= i_user_tx_data;
    end
    always @(posedge clk or negedge rst) begin
          if (~rst)
             i_user_tx_valid <= 'd0;
          else if (i_user_tx_valid && o_user_tx_ready)
             i_user_tx_valid <= 'd0;
          else if (o_user_tx_ready)
             i_user_tx_valid <= 'd1;
          else
    ```

    []{#p145}

    ```verilog
          i_user_tx_valid <= i_user_tx_valid;
    end
    endmodule
    ```

    This test focuses on the transmitter. Incrementing the test data on each clock makes it easy to check the sequence.

2.  Inspect the transmitter simulation.

    ![Figure 11-5 Transmitter simulation](<RK_7020_FPGA.assets/p145_img1.png>){#fig-11-5 width=88%}

    The data increments over time. TX sends each value in the UART frame format to RX, where the receiver decodes the data. The receive logic follows the UART example, so the receiver simulation is left as an exercise.

## 11.6 Adding Timing Constraints {#ch11-s6}

The long interval between receiving and sending may exceed a single ILA capture window. We omit the ILA in this experiment.

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 11-6 Adding the primary clock constraint](<RK_7020_FPGA.assets/p145_img2.png>){#fig-11-6 width=92%}

2.  Enter the clock parameters in **Create Clock**.

    ![Figure 11-7 Constraining the primary clock](<RK_7020_FPGA.assets/p145_img3.png>){#fig-11-7 width=59%}

3.  []{#p146}Save the changes and check the constraints file.

    ![Figure 11-8 Primary clock constraint in the file](<RK_7020_FPGA.assets/p146_img1.png>){#fig-11-8 width=92%}

After confirming the clock constraint, proceed to pin assignment.

## 11.7 Adding Pin Constraints {#ch11-s7}

The design still needs physical pin assignments.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 11-9 Opening the design for pin assignment](<RK_7020_FPGA.assets/p146_img2.png>){#fig-11-9 width=34%}

2.  Assign the pins as shown below.

    ![Figure 11-10 Pin assignments](<RK_7020_FPGA.assets/p146_img3.png>){#fig-11-10 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    []{#p147}

    ![Figure 11-11 Pin constraints in the file](<RK_7020_FPGA.assets/p147_img1.png>){#fig-11-11 width=91%}

## 11.8 Testing on the Board {#ch11-s8}

Generate the bitstream once all constraints are in place and check for timing violations. This design meets timing.

![Figure 11-12 Timing results](<RK_7020_FPGA.assets/p147_img2.png>){#fig-11-12 width=92%}

The example uses a UGREEN USB-to-RS-485 adapter. Connect A on the adapter to A on the board and B to B.

[]{#p148}

![Figure 11-13 Adapter connections](<RK_7020_FPGA.assets/p148_img1.jpg>){#fig-11-13 width=81%}

Open the serial terminal, select the port and baud rate, and enable hexadecimal transmission. Send a frame beginning with `8'h55` and `8'h08` followed by eight payload bytes. Check the receive window for the echoed data.

![Figure 11-14 RS-485 loopback test](<RK_7020_FPGA.assets/p148_img2.png>){#fig-11-14 width=81%}

## 11.9 Summary {#ch11-s9}

This experiment extends the UART example in two ways.

1.  Electrical interfaces such as RS-232, RS-422 and RS-485 are distinct from framing protocols such as UART. A serial link commonly combines the two.

2.  This design implements a simple frame encoder and decoder. It checks the incoming bytes before sending the payload back.

[]{#p149}

# Chapter 12. Displaying Color Bars over HDMI {#ch12}

Computers, LCD TVs, projectors and professional equipment such as cameras and video switchers commonly use HDMI. This chapter explains how to drive the HDMI connector on the Zynq board.

## 12.1 Introduction to HDMI {#ch12-s1}

HDMI stands for High-Definition Multimedia Interface. It simplifies cabling by carrying audio and video together and provides enough bandwidth for uncompressed digital audio and high-resolution video. HDMI 1.0, released in 2002, offered about 5 Gbps. HDMI 2.0 (2013) increased the raw rate to 18 Gbps, with 14.4 Gbps of payload. HDMI 2.1 (2017) increased these rates to 48 Gbps and about 42.6 Gbps respectively.

An earlier popular interface was VGA (Video Graphics Array), an analog standard. Its 15-pin connector carries analog color components and synchronization signals. Many older graphics cards, laptops and projectors use it. Interference can blur text at high resolutions, and long cables can cause ghosting.

![Figure 12-1 VGA connector](<RK_7020_FPGA.assets/p149_img1.jpg>){#fig-12-1 width=38%}

The VGA connector is also bulky. Many displays now omit it in favor of digital interfaces such as HDMI and DisplayPort (DP).

HDMI supports DVI (Digital Visual Interface) video. Standard DVI carries video only, while HDMI also supports audio. The DVI connector is considerably larger.

![Figure 12-2 DVI (left) and HDMI (right) connectors](<RK_7020_FPGA.assets/p149_img2.jpg>){#fig-12-2 width=49%}

[]{#p150}

The connector on the right is the common Type A HDMI connector.

![Figure 12-3 HDMI connector pinout](<RK_7020_FPGA.assets/p150_img1.png>){#fig-12-3 width=70%}

DVI and HDMI use Transition Minimized Differential Signaling (TMDS) at the physical layer. Silicon Image developed this technology to transmit high-speed serial data over differential pairs. Each channel uses two pins, such as Data 2+ and Data 2−. The polarity and magnitude of their voltage difference determine the bit value.

Xilinx devices in the generations following Spartan-3A support TMDS for FPGA implementations of DVI and HDMI. This experiment displays video without audio, so DVI logic is sufficient to drive the HDMI connector. First, consider the TMDS video protocol.

Figure 12-4 shows four serial channels linking the transmitter and receiver. In DVI, three channels carry red, green and blue pixel components in RGB 4:4:4 format. HDMI also defaults to RGB but can carry luminance and chrominance in YCbCr 4:4:4 or 4:2:2 format. The fourth channel carries the pixel clock, providing a frequency reference for data recovery at the receiver.

[]{#p151}

![Figure 12-4 TMDS connection](<RK_7020_FPGA.assets/p151_img1.png>){#fig-12-4 width=71%}

With 24-bit color, each RGB component occupies eight bits. Each channel encoder maps its eight bits to a 10-bit pixel character. A serializer converts the character into a serial stream for the TMDS data channel. The 10:1 conversion produces a bit rate ten times the pixel clock frequency.

During active video, the channels carry encoded pixels. During blanking between lines and frames, they carry control characters. Each channel has two control inputs, giving four possible characters. These convey horizontal and vertical synchronization (HSYNC and VSYNC) and help the receiver locate character boundaries.

DVI uses the entire blanking interval for control characters. HDMI can also send audio and auxiliary data during blanking. The **Auxiliary Data** input in the diagram is marked **HDMI Only**.

The transmitter thus has two main stages. The encoder converts pixels, HDMI audio and auxiliary data, and synchronization signals to streams of 10-bit characters. The serializer converts those characters to serial data for the three differential output channels.

In DVI, Video Data Enable (VDE) selects pixel data when high and control data during blanking when low.

[]{#p152}

![Figure 12-5 DVI encoder output](<RK_7020_FPGA.assets/p152_img1.png>){#fig-12-5 width=70%}

Figure 12-6 shows the three DVI encoders. All three use identical pixel encoding logic. VDE selects pixels or control data. During blanking, the blue channel transmits a 10-bit character encoding HSYNC and VSYNC. The red and green channels also encode C0 and C1 during blanking. DVI reserves these control inputs, so set them to `2'b00`.

![Figure 12-6 DVI encoding](<RK_7020_FPGA.assets/p152_img2.png>){#fig-12-6 width=72%}

The DVI TMDS algorithm maps each 8-bit pixel component to one of 460 designated 10-bit characters. It maintains approximate DC balance by transmitting roughly equal numbers of ones and zeros over time. Each pixel character has at most five transitions.

The four 2-bit control values map to `10'b1101010100`, `10'b0010101011`, `10'b0101010100` and `10'b1010101011`. Each has at least seven transitions. The difference in transition counts helps synchronize the transmitter and receiver.

Dedicated 7-series FPGA hardware serializes the 10-bit characters on all three channels. The Zynq PL uses the same architecture and provides the OSERDESE2 serializer. A single instance supports 8:1 conversion. Width expansion allows 10:1 and 14:1 conversion.

## 12.2 Hardware Design {#ch12-s2}

The following schematic shows the HDMI interface on the board.

[]{#p153}

![Figure 12-7 HDMI interface schematic](<RK_7020_FPGA.assets/p153_img1.png>){#fig-12-7 width=92%}

The three data channels `HDMI_D[2:0]` and clock channel `HDMI_CLK` connect to the PL's differential TMDS pins. D2 and D4 are RCLAMP0524PATCT transient voltage suppressors (TVS) that protect the high-speed interface against damaging transients and reverse current. Each package combines ESD-rated, ultralow-capacitance steering diodes with a TVS clamp. During a transient the diodes steer current to the internal ESD rail or ground. See the RCLAMP0524PATCT data sheet for details.

`HDMI_HPD` is the Hot Plug Detect signal. The connected display drives HPD high to notify the source. A low level indicates disconnection. R95 and R96 form a voltage divider for level conversion.

`HDMI_SCL_LS` and `HDMI_SDA_LS` form the Display Data Channel (DDC), which exchanges configuration information over I²C. The source reads EDID from the display's EEPROM to determine its capabilities and settings and select the audio/video format. The 5 V HDMI I²C signals require translation to the PL's 3.3 V levels.

`HDMI1_SCL` and `HDMI1_SDA` connect to PL I/O, while `HDMI_SCL_LS` and `HDMI_SDA_LS` connect to the HDMI socket. When both PL lines are high and the bus is idle, the MOSFETs are off and R91 and R92 pull the connector lines up to 5 V. Pulling either PL line low turns on its MOSFET and pulls the corresponding connector line to ground. In the reverse direction, a low on `HDMI_SDA_LS` causes the MOSFET body diode to conduct and pulls `HDMI1_SDA` low. This provides bidirectional level translation.

## 12.3 Objective {#ch12-s3}

Drive the Zynq board's HDMI interface to display 720p color bars at 1280 × 720 with a pixel clock of approximately 75 MHz.

## 12.4 Design {#ch12-s4}

The following diagram shows the system.

[]{#p154}

![Figure 12-8 HDMI system block diagram](<RK_7020_FPGA.assets/p154_img1.png>){#fig-12-8 width=92%}

### 12.4.1 video_driver module {#ch12-s4-1}

The system converts RGB888 video to TMDS output. The `video_driver` module generates horizontal and vertical sync, data enable and pixel coordinates.

1.  Define timing parameters for the target display mode. At 1280 × 720 there are 1280 active pixels per line and 720 active lines.

    ```verilog
    parameter      H_SYNC    =   11'd40;     // Horizontal sync
    parameter      H_BACK    =   11'd220;    // Horizontal back porch
    parameter      H_DISP    =   11'd1280; // Active pixels
    parameter      H_FRONT   =    11'd110;   // Horizontal front porch
    parameter      H_TOTAL   =    11'd1650; // Pixels per line
    parameter      V_SYNC    =   11'd5;      // Vertical sync
    parameter      V_BACK    =   11'd20;     // Vertical back porch
    parameter      V_DISP    =   11'd720;    // Active lines
    parameter      V_FRONT   =    11'd5;     // Vertical front porch
    parameter V_TOTAL = 11'd750; // Lines per frame
    ```

2.  Use horizontal and vertical counters to track the pixel position.

    ```verilog
    // Horizontal counter
    always @(posedge pixel_clk or negedge sys_rst_n) begin
          if (!sys_rst_n)
                cnt_h <= 11'd0;
          else begin
                if(cnt_h < H_TOTAL - 1'b1)
                   cnt_h <= cnt_h + 1'b1;
                else
                   cnt_h <= 11'd0;
          end
    end
    // Vertical counter
    always @(posedge pixel_clk or negedge sys_rst_n) begin
    ```

    []{#p155}

    ```verilog
          if (!sys_rst_n)
                cnt_v <= 11'd0;
          else if(cnt_h == H_TOTAL - 1'b1) begin
                if(cnt_v < V_TOTAL - 1'b1)
                   cnt_v <= cnt_v + 1'b1;
                else
                   cnt_v <= 11'd0;
          end
    end
    ```

3.  Request color data for the visible region.

    ```verilog
    always @(posedge pixel_clk or negedge sys_rst_n) begin
          if(!sys_rst_n)
                data_req <= 1'b0;
          else if(((cnt_h >= H_SYNC + H_BACK - 2'd2) && (cnt_h < H_SYNC +
    H_BACK + H_DISP - 2'd2))
                         && ((cnt_v >= V_SYNC + V_BACK) && (cnt_v < V_SYNC +
    V_BACK+V_DISP)))
                data_req <= 1'b1;
          else
                data_req <= 1'b0;
    end
    ```

4.  Generate the pixel coordinates along with the color request.

    ```verilog
    // Pixel x coordinate
    always@ (posedge pixel_clk or negedge sys_rst_n) begin
          if(!sys_rst_n)
                pixel_xpos <= 11'd0;
          else if(data_req)
                pixel_xpos <= cnt_h + 2'd2 - H_SYNC - H_BACK ;
          else
                pixel_xpos <= 11'd0;
    end
    // Pixel y coordinate
    always@ (posedge pixel_clk or negedge sys_rst_n) begin
          if(!sys_rst_n)
                pixel_ypos <= 11'd0;
          else if((cnt_v >= (V_SYNC + V_BACK)) && (cnt_v < (V_SYNC + V_BACK +
    V_DISP)))
                pixel_ypos <= cnt_v + 1'b1 - (V_SYNC + V_BACK) ;
          else
                pixel_ypos <= 11'd0;
    end
    ```

[]{#p156}

These excerpts show how the driver generates the pixel position. The example project also includes the continuous assignments for `hs`, `vs` and related signals, omitted here for brevity.

### 12.4.2 video_display module {#ch12-s4-2}

This module uses the coordinates from the driver to select the pixel color.

1.  Define each color in RGB888 format.

    ```verilog
    //parameter define
    parameter      H_DISP = 11'd1280;                   // Horizontal resolution
    parameter      V_DISP = 11'd720;                       // Vertical resolution
    localparam WHITE      = 24'b11111111_11111111_11111111;   // RGB888 white
    localparam BLACK      = 24'b00000000_00000000_00000000;   // RGB888 black
    localparam RED        = 24'b11111111_00001100_00000000;   // RGB888 red
    localparam GREEN      = 24'b00000000_11111111_00000000;   // RGB888 green
    localparam BLUE = 24'b00000000_00000000_11111111;         // RGB888 blue
    ```

2.  Assign a color according to the pixel coordinates.

    ```verilog
    // Select the pixel color by position to draw color bars.
    always @(posedge pixel_clk ) begin
          if (!sys_rst_n)
                pixel_data <= 16'd0;
          else begin
                if((pixel_xpos >= 0) && (pixel_xpos < (H_DISP/5)*1))
                   pixel_data <= WHITE;
                else if((pixel_xpos >= (H_DISP/5)*1) && (pixel_xpos <
    (H_DISP/5)*2))
                   pixel_data <= BLACK;
                else if((pixel_xpos >= (H_DISP/5)*2) && (pixel_xpos <
    (H_DISP/5)*3))
                   pixel_data <= RED;
                else if((pixel_xpos >= (H_DISP/5)*3) && (pixel_xpos <
    (H_DISP/5)*4))
                   pixel_data <= GREEN;
                else
                   pixel_data <= BLUE;
          end
    end
    ```

### 12.4.3 RGB2DVI module {#ch12-s4-3}

Begin by examining the top-level RGB2DVI block diagram.

[]{#p157}

![Figure 12-9 RGB2DVI block diagram](<RK_7020_FPGA.assets/p157_img1.png>){#fig-12-9 width=75%}

The encoder processes the data, the serializer converts each encoded word to a bit stream and OBUFDS drives the differential TMDS outputs.

Two clocks enter the system, the video pixel clock and a clock running at five times its frequency. A 10:1 serializer must send ten bits per pixel period. OSERDESE2 operates at double data rate (DDR), sending one bit on each edge of the 5× clock to achieve the required rate.

The TMDS clock channel uses the same serializer logic as the data channels. Serializing `10'b11111_00000` at ten times the pixel rate produces the TMDS reference clock at the pixel frequency.

OSERDESE2 requires active-high reset synchronized to the parallel clock domain. A reset synchronizer converts the active-low asynchronous input to active high, with asynchronous assertion and synchronous release.

The dashed HDMI audio and auxiliary data input at the lower left is unused in this experiment.

![Figure 12-10 Complete RGB2DVI architecture](<RK_7020_FPGA.assets/p157_img2.png>){#fig-12-10 width=83%}

[]{#p158}

The top-level RGB2DVI driver instantiates the encoders and serializers and connects their signals as shown in the block diagram. The instance declarations are lengthy, so refer to the supplied project for the complete implementation.

The `dvi_transmitter_top` module also instantiates four OBUFDS primitives for the three data channels and the clock. Each differential output buffer converts an internal FPGA signal to a differential output and supports TMDS levels.

![Figure 12-11 OBUFDS primitive](<RK_7020_FPGA.assets/p158_img1.png>){#fig-12-11 width=69%}

### 12.4.4 Encoder module {#ch12-s4-4}

The `dvi_encoder` module maps each 8-bit RGB component to a 10-bit TMDS character as described in the HDMI introduction.

![Figure 12-12 Encoder block diagram](<RK_7020_FPGA.assets/p158_img2.png>){#fig-12-12 width=65%}

The implementation follows the Xilinx reference encoder. The next figure shows the algorithm.

[]{#p159}

![Figure 12-13 TMDS encoding algorithm](<RK_7020_FPGA.assets/p159_img1.png>){#fig-12-13 width=79%}

TMDS converts eight input bits to a 10-bit character. The first eight bits come from a logic operation on the input. The ninth indicates XOR (1) or XNOR (0). The tenth indicates whether the encoded data was inverted (1) or left unchanged (0) to maintain DC balance. The transmitter sends the resulting character over a differential pair.

The receiver reverses these operations. The chapter highlights the electromagnetic compatibility of TMDS compared with LVDS and TTL. Limiting transitions helps reduce overshoot and undershoot, and DC balance helps reduce interference on the transmission line. Together these features support high-quality digital transmission over dedicated low-cost cables.

Examine the simulation waveforms for the Xilinx reference encoder.

[]{#p160}

![Figure 12-14 Encoder simulation](<RK_7020_FPGA.assets/p160_img1.png>){#fig-12-14 width=92%}

- When `decision2 = 1` (lines 101–105), `dout = 10'b10_0000_0000` and `cnt = 5'b11000`.
- When `decision2 = 0` and `decision3 = 0` (lines 114–118), `dout = 10'b00_1111_1111` and `cnt = 5'b11110`. On the next cycle, `cnt = 5'b00100`. Since `q_m_reg` stays constant, `dout` also stays constant.
- When `decision2 = 0` and `decision3 = 1` (lines 108–112), `dout = 10'b10_0000_0000` and `cnt = 5'b11100`.

Both outputs are registered, so the results appear one cycle later. Use the expressions at the indicated lines to check the calculations.

### 12.4.5 Serializer design {#ch12-s4-5}

The serializer uses the Xilinx OSERDESE2 primitive to convert each 10-bit encoder output to a serial stream.

![Figure 12-15 Serializer module](<RK_7020_FPGA.assets/p160_img2.png>){#fig-12-15 width=73%}

Before instantiating the primitive, review its architecture. OSERDESE2 includes dedicated serializers for data and three-state control, both supporting SDR and DDR operation. The data path supports ratios up to 8:1, or 10:1 and 14:1 with cascaded primitives. The original text also quotes 14:1 for three-state serialization. A dedicated DDR3 mode supports high-speed memory applications. The following diagram shows the primitive.

[]{#p161}

![Figure 12-16 OSERDESE2 block diagram](<RK_7020_FPGA.assets/p161_img1.png>){#fig-12-16 width=63%}

A single OSERDESE2 supports up to 8:1 conversion. Use width expansion for 10:1 operation.

![Figure 12-17 OSERDESE2 width expansion](<RK_7020_FPGA.assets/p161_img2.png>){#fig-12-17 width=66%}

Cascade two OSERDESE2 instances, one master and one slave. This arrangement supports ratios up to 14:1. Only D3 through D8 are available as data inputs on the slave in this configuration.

For 10-bit DDR serialization, instantiate both primitives. In Vivado, open **Tools → Language Templates**, search for `OSERDESE2` and select the A7 series to locate the Xilinx template.

[]{#p162}

![Figure 12-18 Opening the Tools menu](<RK_7020_FPGA.assets/p162_img1.png>){#fig-12-18 width=53%}

![Figure 12-19 OSERDESE2 primitive](<RK_7020_FPGA.assets/p162_img2.png>){#fig-12-19 width=92%}

Instantiate the primitives in the serializer module. The full listing is lengthy.

[]{#p163}

Refer to the supplied project for the complete implementation.

For this 10:1 configuration, follow UG471 and set `DATA_RATE_OQ` to `DDR` and `DATA_RATE_TQ` to `SDR`.

![Figure 12-20 OSERDESE2 attributes](<RK_7020_FPGA.assets/p163_img1.png>){#fig-12-20 width=92%}

![Figure 12-21 Serializer simulation](<RK_7020_FPGA.assets/p163_img2.png>){#fig-12-21 width=92%}

The rising edge at point 1 captures `10'b1101010100`. Four serial clock cycles later, at point 2, the output sequence begins with `0-0-1-0-1-0-1-0-1-1`. This is the captured word sent least significant bit first.

### 12.4.6 Top-level module {#ch12-s4-6}

The top-level color bar module instantiates the individual blocks described above and connects their signals. The following excerpts show `hdmi_colorbar_top`.

1.  Define the inputs and outputs.

    ```verilog
    module   hdmi_colorbar_top(
    input         sys_clk,
    input         sys_rst_n,
    output       tmds_clk_p,          // TMDS clock channel
    output       tmds_clk_n,
    output [2:0] tmds_data_p,         // TMDS data channels
    output [2:0] tmds_data_n
    );
    ```

2.  Instantiate the video driver, display and serializer modules.

    ```verilog
    // Instantiate the video display driver.
    video_driver    u_video_driver(
         .pixel_clk        ( pixel_clk ),
         .sys_rst_n        ( sys_rst_n ),
         .video_hs         ( video_hs ),
         .video_vs         ( video_vs ),
         .video_de         ( video_de ),
         .video_rgb        ( video_rgb ),
         .data_req         (),
         .pixel_xpos       ( pixel_xpos_w ),
         .pixel_ypos       ( pixel_ypos_w ),
         .pixel_data       ( pixel_data_w )
    );
    ```

    []{#p164}

    ```verilog
    // Instantiate the video display module.
    video_display      u_video_display(
         .pixel_clk        (pixel_clk),
         .sys_rst_n        (sys_rst_n),
         .pixel_xpos       (pixel_xpos_w),
         .pixel_ypos       (pixel_ypos_w),
         .pixel_data       (pixel_data_w)
         );
    // Instantiate the HDMI driver.
    dvi_transmitter_top u_rgb2dvi_0(
         .pclk             (pixel_clk),
         .pclk_x5          (pixel_clk_5x),
         .reset_n          (sys_rst_n & clk_locked),
         .video_din        (video_rgb),
         .video_hsync      (video_hs),
         .video_vsync      (video_vs),
         .video_de         (video_de),
         .tmds_clk_p       (tmds_clk_p),
         .tmds_clk_n       (tmds_clk_n),
         .tmds_data_p      (tmds_data_p),
         .tmds_data_n      (tmds_data_n),
         .tmds_oen         ()                      // Reserved port, unused here
        );
    ```

These instances connect the modules described earlier. Configure the PLL for 75 MHz and 375 MHz outputs as shown below.

[]{#p165}

![Figure 12-22 PLL output clocks](<RK_7020_FPGA.assets/p165_img1.png>){#fig-12-22 width=92%}

## 12.5 HDMI Color Bar Simulation and Results {#ch12-s5}

1.  With the individual modules in place, simulate the top-level color bar design that instantiates them and connects their signals.

    ```verilog
    module SIM_TB_HDMI();
    reg          sys_clk        ;
    reg          sys_rst_n      ;
    wire         tmds_clk_p     ;      // TMDS clock channel
    wire         tmds_clk_n     ;
    wire [2:0] tmds_data_p       ;     // TMDS data channels
    wire [2:0] tmds_data_n       ;
    initial begin
          sys_clk = 1'b1;
          sys_rst_n <= 1'b0;
          #201
          sys_rst_n <= 1'b1;
    end
    always #10 sys_clk <= ~sys_clk;
    hdmi_colorbar_top        hdmi_colorbar_top_inst(
          .sys_clk          (sys_clk     ),
          .sys_rst_n        (sys_rst_n   ),
          .tmds_clk_p       (tmds_clk_p ),    // TMDS clock channel
          .tmds_clk_n       (tmds_clk_n ),
          .tmds_data_p       (tmds_data_p),   // TMDS data channels
          .tmds_data_n       (tmds_data_n)
    );
    endmodule
    ```

2.  []{#p166}Run the simulation in Vivado and inspect the waveforms.

    ![Figure 12-23 HDMI color bar simulation](<RK_7020_FPGA.assets/p166_img1.png>){#fig-12-23 width=92%}

    The top-level differential clock and data signals behave as expected. While `lcd_hs` is high, `lcd_rgb` shows five RGB888 colors, white (`24'hffffff`), black (`24'h000000`), red (`24'hff0000`), green (`24'h00ff00`) and blue (`24'h0000ff`). The earlier sections examined the encoder and serializer waveforms. For the driver and display waveforms, refer to the module descriptions in the RGB LCD color bar experiment. The design is now ready for hardware testing.

## 12.6 Adding an Integrated Logic Analyzer {#ch12-s6}

1.  Check the timing of horizontal sync, vertical sync and data enable (DE). Verify that pixel data appears during the active interval. Mark the signals as shown below.

    ![Figure 12-24 Marking signals for debug](<RK_7020_FPGA.assets/p166_img2.png>){#fig-12-24 width=57%}

2.  Synthesize the project and set the capture depth.

    []{#p167}

    ![Figure 12-25 Setting the capture depth](<RK_7020_FPGA.assets/p167_img1.png>){#fig-12-25 width=92%}

3.  Check that Vivado has written the debug settings to the constraints file.

    ![Figure 12-26 Debug settings in the constraints file](<RK_7020_FPGA.assets/p167_img2.png>){#fig-12-26 width=92%}

With the debug signals in place, add timing constraints.

## 12.7 Adding Timing Constraints {#ch12-s7}

1.  After synthesis, click **Edit Timing Constraints**. In the **Timing Constraints** window, click **+** to add a clock constraint.

    ![Figure 12-27 Adding timing constraints](<RK_7020_FPGA.assets/p167_img3.png>){#fig-12-27 width=92%}

2.  In the **Create Clock** dialog, enter the clock parameters as shown below.

    []{#p168}

    ![Figure 12-28 Constraining the primary clock](<RK_7020_FPGA.assets/p168_img1.png>){#fig-12-28 width=59%}

3.  Save the changes and check the clock constraint in the constraints file.

    ![Figure 12-29 Primary clock constraint in the file](<RK_7020_FPGA.assets/p168_img2.png>){#fig-12-29 width=92%}

Once you have confirmed the clock constraint, proceed to the pin assignments.

## 12.8 Adding Pin Constraints {#ch12-s8}

The design now includes the logic analyzer and timing constraints. The pins still need to be assigned.

1.  After synthesis, click **Open Elaborated Design**.

    ![Figure 12-30 Opening the design for pin assignment](<RK_7020_FPGA.assets/p168_img3.png>){#fig-12-30 width=34%}

2.  Assign the pins as shown below.

    ![Figure 12-31 Pin assignments](<RK_7020_FPGA.assets/p168_img4.png>){#fig-12-31 width=92%}

3.  Save the assignments and verify that they appear in the constraints file.

    []{#p169}

    ![Figure 12-32 Pin constraints in the file](<RK_7020_FPGA.assets/p169_img1.png>){#fig-12-32 width=92%}
 
## 12.9 Testing on the Board {#ch12-s9}

Generate the bitstream after applying all constraints. Check the timing results. The design meets timing.

![Figure 12-33 Timing results](<RK_7020_FPGA.assets/p169_img2.png>){#fig-12-33 width=92%}

Connect the PC to the FPGA Debug port with a data cable. Connect an HDMI display to the board with an HDMI cable. Program the board with the generated bitstream. Color bars on the display confirm that the design works.

[]{#p170}

![Figure 12-34 HDMI color bars](<RK_7020_FPGA.assets/p170_img1.jpg>){#fig-12-34 width=67%}

Capture the signals with the ILA.

![Figure 12-35 ILA capture of HDMI color bars](<RK_7020_FPGA.assets/p170_img2.png>){#fig-12-35 width=92%}

The capture shows the 24-bit values for each color.

## 12.10 Summary {#ch12-s10}

This experiment covered HDMI display fundamentals, TMDS transmission and the OSERDESE2 primitive. Practice using these techniques in other display designs.

[]{#p171}

# Chapter 13. Moving a Square on an HDMI Display {#ch13}

The previous experiment displayed static color bars. We will extend it to display a moving square and demonstrate how to generate a changing image over HDMI.

The HDMI interface and hardware are unchanged. Refer to the previous chapter for details.

## 13.1 Design {#ch13-s1}

### 13.1.1 HDMI display module {#ch13-s1-1}

Only the logic inside `video_display` needs to change. Use both pixel coordinates to draw a square at a specified upper-left corner. The RGB image refreshes continuously under the control of horizontal and vertical sync. Update the coordinates of the upper-left corner and redraw the square at each new position to create motion.

The module interface is identical to that of the color bar generator.

![Figure 13-1 HDMI display module](<RK_7020_FPGA.assets/p171_img1.png>){#fig-13-1 width=92%}

The square measures 40 × 40 pixels. Its display area extends from x = 40 to 1239 and y = 40 to 679 in zero-based coordinates. The registers `block_x` and `block_y` track its upper-left corner. Since the side length is fixed, this point determines the entire square.

The pixel clock runs too fast to control motion directly. Use a counter to generate a 100 Hz enable pulse, `move_en`. Reverse `v_direct` at the top and bottom borders and `h_direct` at the left and right borders. At 100 Hz the square moves 100 pixels per second along each axis. Change the enable frequency to adjust the speed.

1.  Generate a 100 Hz enable pulse by counting pixel clock cycles.

    []{#p172}

    The divider works as follows.

    ```verilog
    // Divide the input clock by counting cycles.
    always @(posedge pixel_clk or negedge sys_rst_n) begin
       if (!sys_rst_n)
             div_cnt <= 22'd0;
       else begin
             if(div_cnt < DIV_CNT)
                div_cnt <= div_cnt + 1'b1;
             else
                div_cnt <= 22'd0;                  // Clear after 10 ms.
       end
    end
    ```

2.  Reverse the direction of motion when the square reaches a boundary. Each boundary corresponds to a known pixel coordinate.

    ```verilog
    // Change direction at the boundaries.
    always @(posedge pixel_clk or negedge sys_rst_n) begin
       if (!sys_rst_n) begin
             h_direct <= 1'b1;                     // Start moving right.
             v_direct <= 1'b1;                     // Start moving down.
       end
       else begin
             if(block_x == SIDE_W + 1'b1)        // Move right at the left edge.
                h_direct <= 1'b1;
             else                                // Move left at the right edge.
             if(block_x == H_DISP - SIDE_W - BLOCK_W + 1'b1)
                h_direct <= 1'b0;
             else
                h_direct <= h_direct;
             if(block_y == SIDE_W + 1'b1)           // Move down at the top edge.
                v_direct <= 1'b1;
             else                                  // Move up at the bottom edge.
             if(block_y == V_DISP - SIDE_W - BLOCK_W + 1'b1)
                v_direct <= 1'b0;
             else
                v_direct <= v_direct;
       end
    end
    ```

3.  Check the position on each pixel clock edge and update it according to the direction of motion when enabled.

    ```verilog
    // Update both coordinates according to the direction of motion.
    always @(posedge pixel_clk or negedge sys_rst_n) begin
    ```

    []{#p173}

    ```verilog
          if (!sys_rst_n) begin
                block_x <= SIDE_W + 1'b1;                // Initial x coordinate
                block_y <= SIDE_W + 1'b1;                // Initial y coordinate
          end
          else if(move_en) begin
                if(h_direct)
                      block_x <= block_x + 1'b1;         // Move right.
                else
                      block_x <= block_x - 1'b1;         // Move left.
                if(v_direct)
                      block_y <= block_y + 1'b1;         // Move down.
                else
                      block_y <= block_y - 1'b1;         // Move up.
          end
          else begin
                block_x <= block_x;
                block_y <= block_y;
          end
    end
    ```

4.  Use the pixel coordinates from the RGB driver to identify the region containing the current pixel. Assign distinct colors to the border, square and background.

    ```verilog
    // Set the color for each region.
    always @(posedge pixel_clk or negedge sys_rst_n) begin
          if (!sys_rst_n)
                pixel_data <= BLACK;
          else begin
                if(    (pixel_xpos < SIDE_W) || (pixel_xpos >= H_DISP - SIDE_W)
                 || (pixel_ypos <= SIDE_W) || (pixel_ypos > V_DISP - SIDE_W))
                      pixel_data <= BLUE;                // Blue border
                else
                if(    (pixel_xpos >= block_x - 1'b1) && (pixel_xpos < block_x +
    BLOCK_W - 1'b1)
                 && (pixel_ypos >= block_y) && (pixel_ypos < block_y +
    BLOCK_W))
                      pixel_data <= BLACK;               // Black square
                else
                      pixel_data <= WHITE;               // White background
          end
    end
    ```

[]{#p174}

### 13.1.2 Top-level module for the moving square {#ch13-s1-2}

All other modules are identical to those in the HDMI color bar experiment. Instantiate them in the top-level `hdmi_block_move` design as before.

1.  Define the input and output signals.

    ```verilog
    module   top_hdmi_block_move(
         input            sys_clk,
         input            sys_rst_n,
         output           tmds_clk_n,
         output           tmds_clk_p,
         output   [2:0]   tmds_data_n,
         output   [2:0]   tmds_data_p
    );
    ```

2.  Instantiate the display driver, display logic and serializer.

    ```verilog
    // Instantiate the RGB driver.
    video_driver      u_video_driver(
         .pixel_clk        ( pixel_clk ),
         .sys_rst_n        ( sys_rst_n ),
         .video_hs         ( video_hs ),
         .video_vs         ( video_vs ),
         .video_de         ( video_de ),
         .video_rgb        ( video_rgb ),
         .data_req         (),
         .pixel_xpos       ( pixel_xpos_w ),
         .pixel_ypos       ( pixel_ypos_w ),
         .pixel_data       ( pixel_data_w )
    );
    // Instantiate the RGB display module.
    video_display      u_video_display(
         .pixel_clk        ( pixel_clk ),
         .sys_rst_n        ( sys_rst_n ),
         .pixel_xpos       ( pixel_xpos_w ),
         .pixel_ypos       ( pixel_ypos_w ),
         .pixel_data       ( pixel_data_w )
    );
    ```

    []{#p175}

    ```verilog
    // Instantiate the HDMI driver.
    dvi_transmitter_top u_rgb2dvi_0(
          .pclk            (pixel_clk),
          .pclk_x5         (pixel_clk_5x),
          .reset_n         (sys_rst_n ),
          .video_din           (video_rgb),
          .video_hsync         (video_hs),
          .video_vsync         (video_vs),
          .video_de        (video_de),
          .tmds_clk_p          (tmds_clk_p),
          .tmds_clk_n          (tmds_clk_n),
          .tmds_data_p         (tmds_data_p),
          .tmds_data_n         (tmds_data_n),
          .tmds_oen        ()                    // Reserved port, unused here
        );
    ```

The PLL generates 75 MHz and 375 MHz clocks for these modules.

![Figure 13-2 PLL output clocks](<RK_7020_FPGA.assets/p175_img1.png>){#fig-13-2 width=92%}

## 13.2 Moving Square Simulation and Results {#ch13-s2}

1.  Supply a clock and reset to the design. The internal logic generates the required clocks and image data. Set the divider count to 75 to speed up simulation.

    ```verilog
    module TB_SIM_HDMI_MOVE();
    reg              sys_clk      ;
    reg              sys_rst_n    ;
    wire             tmds_clk_n ;
    ```

    []{#p176}

    ```verilog
    wire             tmds_clk_p ;
    wire    [2:0]    tmds_data_n;
    wire    [2:0]    tmds_data_p;
    initial begin
          sys_clk = 1'b1;
          sys_rst_n <= 1'b0;
          #201
          sys_rst_n <= 1'b1;
    end
    always #10 sys_clk <= ~sys_clk;
    defparam top_hdmi_block_move_inst.u_video_display.DIV_CNT = 75;
    top_hdmi_block_move top_hdmi_block_move_inst(
          .sys_clk      (sys_clk     ),
          .sys_rst_n    (sys_rst_n   ),
          .tmds_clk_n (tmds_clk_n ),
          .tmds_clk_p (tmds_clk_p ),
          .tmds_data_n(tmds_data_n),
          .tmds_data_p(tmds_data_p)
    );
    ```

2.  Inspect the divider. With the division factor set to 75, `move_en` goes high for one cycle when `div_cnt` reaches 74. The counter then wraps to zero.

    ![Figure 13-3 Divider counter waveform](<RK_7020_FPGA.assets/p176_img1.png>){#fig-13-3 width=92%}

3.  The horizontal and vertical timing waveforms show pixel coordinates from 1 to 1280 horizontally and 1 to 720 vertically, as designed.

    ![Figure 13-4 Horizontal and vertical pixel coordinates](<RK_7020_FPGA.assets/p176_img2.png>){#fig-13-4 width=92%}

4.  When `block_y` reaches 41, `v_direct` goes high. At 640 it goes low.

    ![Figure 13-5 Vertical direction waveform (a)](<RK_7020_FPGA.assets/p176_img3.png>){#fig-13-5 width=92%}

    ![Figure 13-6 Vertical direction waveform (b)](<RK_7020_FPGA.assets/p176_img4.png>){#fig-13-6 width=92%}

5.  Similarly, `h_direct` goes high at `block_x = 41` and low at `block_x = 1200`.

    []{#p177}

    ![Figure 13-7 Horizontal direction waveform (a)](<RK_7020_FPGA.assets/p177_img1.png>){#fig-13-7 width=92%}

    ![Figure 13-8 Horizontal direction waveform (b)](<RK_7020_FPGA.assets/p177_img2.png>){#fig-13-8 width=92%}

6.  The simulation shows the horizontal active area extending from pixel 41 to 1240. The source identifies `24'hff_ffff` as the square color, although the listing assigns white to the background and black to the square. Proceed to hardware testing.

    ![Figure 13-9 Active area (a)](<RK_7020_FPGA.assets/p177_img3.png>){#fig-13-9 width=92%}

    ![Figure 13-10 Active area (b)](<RK_7020_FPGA.assets/p177_img4.png>){#fig-13-10 width=92%}

## 13.3 Testing on the Board {#ch13-s3}

Reuse the HDMI color bar constraints by copying them from the previous project. Generate the bitstream and check the timing results. This design meets timing.

![Figure 13-11 Timing results](<RK_7020_FPGA.assets/p177_img5.png>){#fig-13-11 width=92%}

Connect the PC to the FPGA Debug port, then connect the HDMI display to the board. Connect the power supply, switch the board on and program it with the generated bitstream. Verify that the square moves on the screen as shown below.

![Figure 13-12 Square near the right edge of the display](<RK_7020_FPGA.assets/p177_img6.jpg>){#fig-13-12 width=65%}

[]{#p178}

![Figure 13-13 Moving square on the HDMI display](<RK_7020_FPGA.assets/p178_img1.jpg>){#fig-13-13 width=65%}

Capture the signals with the ILA.

![Figure 13-14 ILA capture for the moving square](<RK_7020_FPGA.assets/p178_img2.png>){#fig-13-14 width=92%}

The capture shows both the square and background color data.

## 13.4 Summary {#ch13-s4}

This experiment extended the HDMI color bar design to make a square bounce off the display boundaries. Change `DIV_CNT` to adjust the speed. Larger values make the square move more slowly. Try several settings and compare the results.

[]{#p179}

# Chapter 14. I2C-based EEPROM Read/Write Test {#ch14}

Embedded systems such as wearable devices and Internet of Things devices often use EEPROM to store small amounts of data that must survive a power cycle. In this chapter, you will design an I2C controller to read and write EEPROM from the FPGA.

The board has no EEPROM connected to the PL, so this exercise uses an external EEPROM module.

## 14.1 Introduction to EEPROM and I2C {#ch14-s1}

EEPROM stands for electrically erasable programmable read-only memory. This exercise uses the AT24C64 from Atmel’s AT24C series. The manual specifies 100 years of data retention and up to one million erase/write cycles.

The AT24C64 stores 64 Kbit in 256 pages of 32 bytes each, for a total of 8,192 bytes. Reads and writes operate on bytes. Think of it as a book with 256 pages, 32 lines per page and eight characters per line. This gives 256 × 32 × 8 = 65,536 characters, corresponding to 64 × 1,024 = 65,536 bits. The device datasheet is in the example project folder. Now that we know the addressable capacity, how do we read and write the AT24C64?

The AT24C64 uses the two-wire I2C serial bus for both reads and writes.

### I2C Physical Layer {.unnumbered .unlisted}

Philips Semiconductors (now NXP Semiconductors) developed I2C (Inter-Integrated Circuit) in the early 1980s for short-distance communication with low data volumes. The master initiates a transfer and generates the clock. Depending on the direction of the transfer, either the master or the addressed slave receives data.

The I2C bus forms its communication line from the data line SDA and the clock line SCL, and can be used both to send and to receive data. Bidirectional data transfer is possible between the controlling (master) IC and the controlled (slave) ICs. The data rate can reach 100 kbit/s in standard mode, 400 kbit/s in fast mode and 3.4 Mbit/s in high-speed mode, but most I2C devices do not yet support high-speed mode. All controlled (slave) devices are connected in parallel on the bus and are identified by their device address (SLAVE ADDR; see the device datasheet for details). The physical topology of the I2C bus is shown in the figure below.

[]{#p180}

![Figure 14-1 I2C bus physical topology](<RK_7020_FPGA.assets/p180_img1.png>){#fig-14-1 width=92%}

In the figure, I2C_SCL is the serial clock line and I2C_SDA is the serial data line. Because I2C devices are generally connected to the bus with an open-drain structure, both I2C_SCL and I2C_SDA need pull-up resistors. For the same reason, both lines are high when the bus is idle, and any device on the bus that outputs a low level pulls the bus low; that is, the SDA and SCL of all devices are in a "wired-AND" relationship.

The I2C bus supports two operating modes, multi-master and master-slave; it usually works in master-slave mode, and our development board uses master-slave mode. In master-slave mode there is only one master in the system, and all other devices are peripheral slaves with an I2C bus interface. In master-slave mode the master starts the data transmission (issues the start signal) and generates the clock signal, and after the data has been sent it issues the stop signal.

Although the I2C bus structure is simple and uses two-wire transmission, communication between devices requires controlling the timing of SCL and SDA so that it satisfies the I2C bus transfer protocol; only then can data be transferred between devices. So what does the I2C protocol timing look like?

### Protocol Layer {.unnumbered .unlisted}

The overall timing diagram of the I2C protocol is shown below:

![Figure 14-2 I2C overall timing diagram](<RK_7020_FPGA.assets/p180_img2.png>){#fig-14-2 width=92%}

A careful look at [Figure 14-2](#fig-14-2) shows that the overall timing of the I2C protocol consists of four parts, distinguished in the figure above by ①, ②, ③ and ④.

① in the figure: bus idle state. Before the I2C devices start communicating (transferring data), the serial clock line SCL and the serial data line SDA are high because of the pull-ups; the I2C bus is then idle.

② in the figure: start signal. If the master (here the FPGA) wants to start transferring data, it only has to pull the SDA line low while SCL is high, generating a start signal.

③ in the figure: data transfer state. The master can write data to a slave and can also read the data output by a slave; the data is transferred over the bidirectional data line (SDA).

④ in the figure: stop state. When the data transfer is complete, the master only has to generate a stop signal to tell the slave that the data transfer has ended. The stop signal is generated by SDA changing from low to high while SCL is high. After detecting the stop signal, the slave stops receiving data, and the I2C bus returns to the bus idle state.

Since only one data line transfers the data, information would certainly be garbled without well-defined transfer rules, just as driving on a single road with no traffic rules leads to congestion or worse, however good the road. Although I2C with its two-wire structure has only one data line, it also has a clock line that lets the data line transfer data in order under its lead, just as vehicles on a single road move in an orderly way under the direction of traffic police or signal lights. So what rules does I2C follow?

[]{#p181}

![Figure 14-3 I2C detailed timing diagram](<RK_7020_FPGA.assets/p181_img1.png>){#fig-14-3 width=92%}

As [Figure 14-3](#fig-14-3) shows, after the I2C start signal has been sent, the master begins sending the data to be transferred. While the serial clock line SCL is low, SDA is allowed to change the data bit being transferred (1 is high, 0 is low); while SCL is high, SDA must stay stable. This amounts to transferring 1 bit of data per clock cycle; after 8 clock cycles, 8 bits of data, i.e. one byte, have been transferred. At the end of the 8th clock cycle the master releases SDA so that the slave can acknowledge; in the 9th clock cycle the slave pulls SDA low to acknowledge. If in the 9th clock cycle SDA is not detected low while SCL is high, this counts as not acknowledged and indicates that this data transfer failed. At the end of the 9th clock cycle the slave releases SDA so that the master can continue transferring data; if the master sends a stop signal, this transfer ends. Note that data is sent serially in units of 8 bits, i.e. one byte, and the most significant bit of the byte is sent first.

The I2C timing has now basically been covered, but one small question remains: when several I2C devices hang on the bus, how do we communicate with the device we want to transfer data with? This brings in the device address (also called the slave address, SLAVE ADDRESS).

### I2C Device Address {.unnumbered .unlisted}

Every I2C device has a device address. Some I2C devices have a fixed device address, while for others the device address consists of a fixed part and a programmable part. This is because a system may well contain several identical devices, and the programmable part of the device address allows the maximum number of such devices to be connected to the I2C bus. For example, with EEPROM devices, several E2PROMs may be needed to increase the system's EEPROM capacity. The number of programmable address bits of a device is determined by the pins it has available; for example, EEPROM devices usually provide 3 pins for programmable address bits. Some I2C devices, however, have their device address set at the factory and the user cannot change it (for example, the device address of the real-time clock PCF8563 is fixed at `7'h51`). So, when the master wants to send data to a particular device, it only has to send the device address of the receiving device onto the bus.

For the AT24C64, the device address is 1010 plus a 3-bit programmable address. The 3-bit programmable address is determined by the hardware connection of the 3 pins A2, A1 and A0 on the device (see [Figure 14-16](#fig-14-16)). By connecting each of these three pins to GND or VCC in the hardware circuit, different programmable addresses can be set. The slave address can be confirmed from the levels of the A2, A1 and A0 pins on the module: if all three pins are connected to ground, the device address of this EEPROM is `7'h50`.

During a data transfer, the master first issues a start signal on the bus, corresponding to the start bit S, then sends the device address in bit order from high to low, generally 7 bits. The 8th bit is the read/write control bit R/W: when it is 0, the master performs a write to the slave; when it is 1, the master performs a read from the slave. The master then receives the slave's response. For the AT24C64, the format of the transferred device address is shown in the figure below.

[]{#p182}

![Figure 14-4 I2C device address format](<RK_7020_FPGA.assets/p182_img1.png>){#fig-14-4 width=92%}

### Memory Address {.unnumbered .unlisted}

After sending the first byte (7-bit device address and one read/write control bit) and receiving a correct acknowledge from the slave, the master starts sending the word address. Generally speaking, every device compatible with the I2C protocol always contains registers or memory that can be read and written; the EEPROM memory used in this experiment contains a series of sequentially addressed memory cells. So, when we read or write a memory cell (including a register) in a device, we must first specify the address of the cell, i.e. the word address, and then write the content to that address. This address is one or two bytes long; the exact length is determined by the number of memory cells inside the device. When the number of memory cells does not exceed the largest number one byte can represent (2\^8=256), one byte is used; when it exceeds that, two bytes are needed. For example, among EEPROM memories, the AT24C02 has a capacity of 2Kbit=256Byte (bit is generally abbreviated b, Byte abbreviated B), and a one-byte address can address all of its cells, whereas the AT24C64 has a capacity of 64Kb=8KB, which needs 13 address bits (2\^13=8KB). Since I2C transfers in units of bytes, two address bytes are needed to address the whole memory. [Figure 14-5](#fig-14-5) and [Figure 14-6](#fig-14-6) show the address layouts of devices with a one-byte word address and with a two-byte word address respectively. The one-byte word address device is exemplified by the AT24C02, a 2 Kb EEPROM memory, and the two-byte word address device by the AT24C64, a 64 Kb EEPROM memory. WA7 is bit 7 of the Word Address, and so on; WA is used to distinguish it from the A in the device address above.

![Figure 14-5 One-byte word address layout](<RK_7020_FPGA.assets/p182_img2.png>){#fig-14-5 width=92%}

![Figure 14-6 Two-byte word address layout](<RK_7020_FPGA.assets/p182_img3.png>){#fig-14-6 width=92%}

### I2C Read/Write Timing {.unnumbered .unlisted}

[]{#p183}

After the master has sent the word address and the slave has acknowledged it correctly, the slave points its internal memory-cell address pointer at that cell. If the read/write control bit R/W is "0", i.e. a write command, the slave is in the data-receiving state, and the master now starts writing data. Writing data can be divided into a single write (for an EEPROM called a byte write) and a continuous write (for an EEPROM called a page write). Below we first introduce the EEPROM single write and continuous write separately.

The timing of an EEPROM single write (byte write) is shown in the figure below:

![Figure 14-7 Single write (byte write) timing](<RK_7020_FPGA.assets/p183_img1.png>){#fig-14-7 width=79%}

Following the timing diagram, the single write (byte write) operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After receiving the write control command, the slave returns an acknowledge (ACK) signal. If the slave does not acknowledge, an I2C communication error signal is output; if the master receives the ACK signal, writing of the word address starts. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3.

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after the master receives the ACK signal returned by the slave, writing of the single data byte starts;

5.  The single data byte has been written; after the master receives the ACK signal, it sends a stop signal to the slave, and the single write (byte write) is complete.

That completes the introduction of the EEPROM single write (byte write) timing; next we introduce the EEPROM continuous write (page write) timing.

The timing of an EEPROM continuous write (page write) is shown in the figure below:

![Figure 14-8 Continuous write (page write) timing](<RK_7020_FPGA.assets/p183_img2.png>){#fig-14-8 width=91%}

Following the timing diagram, the continuous write (page write) operation flow is as follows:

1.  []{#p184}The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After receiving the write control command, the slave returns an ACK signal. If the slave does not acknowledge (NACK), an I2C communication error signal is output; if the master receives the slave's ACK signal, writing of the word address starts. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The address has been written; after the master receives the ACK signal returned by the slave, writing of the first single data byte starts;

5.  The data byte has been written; after the master receives the ACK signal returned by the slave, writing of the next single data byte starts;

6.  Once all data has been written and the master has received the ACK signal returned by the slave, step 7 is executed. If the data has not all been written yet, jump back to step 5;

7.  The master sends a stop signal to the slave, and the continuous write (page write) operation is complete.

That also completes the introduction of the EEPROM continuous write (page write) timing; next we summarise the difference between the EEPROM single write (byte write) and the EEPROM continuous write (page write):

Comparing [Figure 14-7](#fig-14-7) and [Figure 14-8](#fig-14-8) shows that the difference lies in whether, after one data byte has been sent, the end (stop) signal is sent or the next data byte is sent. If the stop signal is sent, it is called a single write; if the next data byte is sent, it is called a continuous write. [Figure 14-7](#fig-14-7) is the single write (byte write) timing of the AT24C64; for an I2C device with a one-byte word address, the 8-bit data can be sent serially right after the word address has been sent (corresponding to the word address high byte in [Figure 14-7](#fig-14-7)) and the slave has acknowledged. [Figure 14-8](#fig-14-8) is the continuous write (page write) timing of the AT24C64. Note that all I2C devices support single-byte data writes, but only some I2C devices support page writes. For an AT24C64 page write, no more data than the cell capacity of one page may be sent; the cell capacity of one AT24C64 page is 32 bytes. When the last cell of a page has been written, the address pointer points to the start of that page, and if more data is written, it overwrites the data at the start of the page.

With the I2C write timing covered, we next introduce the I2C read timing. Depending on how much data one read operation reads, read operations can be divided into random read operations and sequential read operations, explained in detail below.

When the control command is sent, if the read/write control bit R/W is "1", i.e. a read command, the master is in the data-receiving state and the slave outputs data from that address cell. There are three ways to read data: current address read, random read and continuous read. A current address read is a read operation issued after a read or write operation. Because the internal address pointer of an I2C device is automatically incremented by one after a read or write operation, a current address read reads the data at the next word address. In other words, if the cell address of the previous read or write operation was 02, a current address read returns the cell data at address 03; the timing diagram is shown in [Figure 14-9](#fig-14-9).

![Figure 14-9 Current address read timing](<RK_7020_FPGA.assets/p184_img1.png>){#fig-14-9 width=92%}

Following the timing diagram, the current address read operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the read control command to the slave device, with the read/write control bit set high, meaning a data read from the slave. Note that the read control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command, if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, then after receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

3.  After the data has been received, the master generates a no-acknowledge signal (high for one clock);

4.  The master sends a stop signal to the slave, and the current address read operation is complete.

Because a current address read makes it very inconvenient to read the data of an arbitrary address cell, there is the random read. The random read timing is a little strange; see [Figure 14-10](#fig-14-10).

[]{#p185}

![Figure 14-10 Random address read timing](<RK_7020_FPGA.assets/p185_img1.png>){#fig-14-10 width=92%}

Following the timing diagram, the current address read (sic: random address read) operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command (sic: write control command, see the previous step), if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, the master starts writing the word address after receiving the ACK signal. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after receiving the ACK signal returned by the slave, the master sends a start signal to the slave once more;

5.  The master sends the read control command to the slave, with the read/write control bit set high, meaning a data read from the slave;

6.  After receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

7.  After the data has been received, the master generates a no-acknowledge signal (high for one clock);

8.  The master sends a stop signal to the slave, and the single-byte read operation is complete.

That completes the steps of the random address read timing. What needs to be understood is that, after sending the device address and the word address, the random address read surprisingly sends a start signal and the device address again; moreover, the read/write control bit after the device address is "0" the first time, i.e. a write command, and "1" the second time, i.e. a read. Why such a strange operation? Because we need to make the memory-cell address pointer inside the slave point at the memory-cell address we want to read, a Dummy Write is sent first. It is called a dummy write because we do not really want to write data; this dummy write only makes the address pointer point at the word address given in the dummy write, and after the slave acknowledges, the data can be read in the current-address-read manner. As [Figure 14-10](#fig-14-10) shows, the random address read is the combination of a single write operation without the data byte and a current address read operation.

That completes the introduction of the random address read timing; next we introduce the continuous read. Current address reads and random reads both read one byte at a time; a continuous read changes the master's NACK of the current address read or random read into an ACK, meaning that reading continues. [Figure 14-11](#fig-14-11) is a continuous read based on the current address read.

[]{#p186}

![Figure 14-11 Current address continuous read timing](<RK_7020_FPGA.assets/p186_img1.png>){#fig-14-11 width=92%}

1.  The master generates a start signal and sends it to the slave, and sends the read control command to the slave device, with the read/write control bit set high, meaning a data read from the slave. Note that the read control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command, if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, then after receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

3.  After the data has been received, the master generates an ACK signal and returns it to the slave; on receiving the ACK signal the slave starts transferring the next data byte. If the data transfer is complete, the master generates a NACK signal and returns it to the slave, and the next operation step is executed; if the data transfer is not complete, step 3 is executed again;

4.  The master sends a stop signal to the slave, and the current address continuous read operation is complete.

Where there is a current address continuous read, there is of course also a random address continuous read. The random address continuous read is based on the random address read timing of [Figure 14-10](#fig-14-10), with the master's NACK changed into an ACK, meaning that reading continues; [Figure 14-12](#fig-14-12) is the random address continuous read.

![Figure 14-12 Random address continuous read timing](<RK_7020_FPGA.assets/p186_img2.png>){#fig-14-12 width=92%}

Following the timing diagram, the random address continuous read operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command (sic: write control command), if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, the master starts writing the word address after receiving the ACK signal. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  []{#p187}Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after receiving the ACK signal returned by the slave, the master sends a start signal to the slave once more;

5.  The master sends the read control command to the slave, with the read/write control bit set high, meaning a data read from the slave;

6.  After receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

7.  After the data has been received, the master generates an ACK signal and returns it to the slave; on receiving the ACK signal the slave starts transferring the next data byte. If the data transfer is complete, the master generates a NACK signal and returns it to the slave, and the next operation step is executed; if the data transfer is not complete, step 7 is executed again;

8.  The master sends a stop signal to the slave, and the random address continuous read operation is complete.

The I2C read/write methods above are briefly summarised in the figure below:

![Figure 14-13 I2C read/write operation methods](<RK_7020_FPGA.assets/p187_img1.png>){#fig-14-13 width=92%}

At this point the I2C protocol has basically been covered. In this chapter we mainly use single writes and random reads for the EEPROM read/write test.

## 14.2 Hardware Design {#ch14-s2}

This experiment uses the AT24C64 module shown below.

![Figure 14-14 AT24C64 module](<RK_7020_FPGA.assets/p187_img2.jpg>){#fig-14-14 width=55%}

[]{#p188}

![Figure 14-15 AT24C64 chip pinout](<RK_7020_FPGA.assets/p188_img1.png>){#fig-14-15 width=35%}

The AT24C64 pin functions are as follows:

A2, A1, A0: programmable address inputs;

GND: power ground pin;

SDA: SDA (Serial Data) is the bidirectional serial data input/output;

SCL: SCL (Serial clock) is the serial clock input;

WP (write protect): the AT24C64 has a write-protect pin that provides data protection. When the write-protect pin is connected to GND, the chip can be written normally; when the write-protect pin is connected to VCC, write protection is enabled, writing data to the chip is then prohibited, and only read operations are possible;

![Figure 14-16 AT24C64 module schematic](<RK_7020_FPGA.assets/p188_img2.png>){#fig-14-16 width=92%}

As the figure above shows, the programmable address pins A2, A1 and A0 of this EEPROM module are connected to ground, so the device address of the AT24C64 is 1010000, as shown in the figure below:

![Figure 14-17 AT24C64 device address](<RK_7020_FPGA.assets/p188_img3.png>){#fig-14-17 width=92%}

Connect VCC on the module to VCC on the 40-pin expansion header and GND to the corresponding ground pin.

[]{#p189}

## 14.3 Objective {#ch14-s3}

The experiment task of this section is to first write the data 0 to 255 to the memory addresses 0 to 255 of the EEPROM (AT24C64) respectively; after writing, the data at memory addresses 0 to 255 is read back. If all values read are correct, the LED stays on; otherwise the LED blinks.

## 14.4 Program Design {#ch14-s4}

The FPGA acts as the I2C master and the external EEPROM as the slave. The top-level module connects three modules. `i2c_dri` drives the bus, `e2prom_rw` writes and verifies the test data, and `rw_result_led` displays the result. The LED stays on if all values match and blinks if the test fails.

The system clock and reset are inputs. Reset returns the logic to its initial state if a fault occurs. The FPGA drives the LED and serial clock (SCL). The serial data line (SDA) is bidirectional. See [Figure 14-18](#fig-14-18).

![Figure 14-18 EEPROM read/write test system block diagram](<RK_7020_FPGA.assets/p189_img1.png>){#fig-14-18 width=92%}

[]{#p190}

### 14.4.1 I2C Driver Module Design {#ch14-s4-1}

The I2C driver reads and writes the EEPROM as shown in [Figure 14-19](#fig-14-19).

![Figure 14-19 I2C driver module block diagram](<RK_7020_FPGA.assets/p190_img1.png>){#fig-14-19 width=81%}

As [Figure 14-19](#fig-14-19) shows, the I2C driver module has 13 input/output signals: 7 input signals, 5 output signals, and one more, sda, which can be used both as an output and as an input. Among the input signals, clk and rst_n are the system clock and reset signal passed from the top level into the instantiated I2C driver module; i2c_exec is the I2C trigger signal, generated by and passed in from the e2prom read/write module, active high; i2c_rh_wl is the I2C read/write control signal: i2c_rh_wl = 1 means a read operation, i2c_rh_wl = 0 means a write operation. Passed in together with the i2c_exec signal are the word address i2c_addr[15:0] and the byte to be written, i2c_data_w[7:0]. When the I2C trigger (execute) signal is active and the i2c_rh_wl signal is 0, the module performs a single write operation, writing the data i2c_data_w to the EEPROM at the I2C device word address i2c_addr; when i2c_rh_wl is 1, the module performs a random data read operation, reading the data from the EEPROM at the I2C device word address i2c_addr. As mentioned earlier, I2C device word addresses come as one-byte and two-byte addresses. To handle this, we feed a bit_ctrl signal into the module. bit_ctrl is the word address bit control signal, a parameter defined in the top-level module and passed into the I2C driver module through instantiation. bit_ctrl = 1 means a two-byte word address: in data read/write operations all 16 bits of the word address i2c_addr are written; bit_ctrl = 0 means a one-byte word address: in data read/write operations only the low 8 bits of the word address i2c_addr are written.

Among the output signals, dri_clk is the working clock of this module, divided down from the system clock sys_clk; its clock frequency is 4 times the frequency of the serial clock scl.

The I2C start signal is generated by pulling sda low while scl is high, and the I2C stop signal is generated by sda going from low to high while scl is high. The waveforms of detecting these start and stop signals with dri_clk are shown in the figure below:

![Figure 14-20 dri_clk, the 4x-frequency clock of scl](<RK_7020_FPGA.assets/p190_img2.png>){#fig-14-20 width=92%}

[Figure 14-20](#fig-14-20) shows that when the frequency of dri_clk is at least 4 times that of scl, the I2C start and stop signals can be generated correctly.

The clock signal dri_clk is passed to the e2prom read/write module (e2prom_rw) as that module's working clock. Output to the e2prom read/write module (e2prom_rw) is the I2C operation-done signal i2c_done, active high, which indicates that one I2C operation has completed; the i2c_data_r[7:0] signal is the single data byte read from the EEPROM, output to the e2prom read/write module (e2prom_rw); scl and sda are the serial clock signal and the serial data signal, generated by the module and passed to the EEPROM memory chip.

Given the operation flows of the I2C device single write and random read, it is very convenient to implement the I2C device read/write operations with a state machine. Following the operation flows of the I2C device single write and random read, the I2C read/write state transition diagram is as follows.

[]{#p191}

![Figure 14-21 I2C driver module state transition diagram](<RK_7020_FPGA.assets/p191_img1.png>){#fig-14-21 width=80%}

The state transitions in [Figure 14-21](#fig-14-21) are as follows:

1.  When `i2c_exec` goes high, the driver leaves `st_idle` and enters `st_sladdr`. The FPGA sends the slave address with the write bit.

2.  The driver then sends the word address (`i2c_addr[15:0]`). If `bit_ctrl` is low, the driver sends one byte in `st_addr8`. The AT24C64 uses a two-byte address, so `bit_ctrl` is high and the driver enters `st_addr16` first.

3.  In `st_addr16`, the driver sends the high byte. It then sends the low byte in `st_addr8`, the same state used for a one-byte address. The original also calls this word address the device address in steps 3 and 4.

4.  The driver checks `wr_flag`, which captures `i2c_rh_wl` while `i2c_exec` is high. A low value selects a write (step 5). A high value selects a read (step 6). For a random read, steps 1–3 constitute a dummy write.

5.  In `st_data_wr`, the driver writes `i2c_data_w[7:0]` to the EEPROM and proceeds directly to step 8.

6.  []{#p192}In `st_addr_rd`, the FPGA issues a repeated START and sends the slave address with the read bit.

7.  In `st_data_rd`, the driver reads one byte from the EEPROM into `i2c_data_r[7:0]`.

8.  The driver issues a STOP in `st_stop`. When `st_done` goes high, the state machine returns to `st_idle` and waits for the next `i2c_exec` pulse. The original describes `st_done` as a signal sent to the EEPROM. In the listing, it indicates completion of a state within the driver.

The output serial data sda is a bidirectional port through which the master sends control commands, addresses and data to the slave and receives the ACK signals returned by the slave as well as the read data. The ACK signal returned to the master is one of the conditions for checking whether the master's transmission succeeded.

The signal sda_in buffers the serial data sda, and the i2c_ack signal is the ACK signal. If, after the master has finished sending, the slave sends a NACK signal (sda_in = 1), the i2c_ack signal is assigned a high level, indicating a data transfer error; this makes the led blink to signal an I2C communication error. Next, the cnt counter is cleared and the machine jumps to the next state to continue working.

The i2c_ack signal is assigned from the sda_in signal only while the state machine is in one of the acknowledge states, when sda_in carries the ACK signal returned by the slave; in all other states it stays low.

While the I2C bus is idle, the I2C data direction control signal (sda_dir) is set high, setting the direction of the sda bus to data output by the master FPGA. Why define an I2C data direction control signal at all? Because the data line SDA is bidirectional, as shown in [Figure 14-22](#fig-14-22); to avoid the master and the slave driving the data line at the same time, a tri-state gate structure can be used inside the FPGA to prevent this. sda_dir is the I2C data direction: 1 means the master (FPGA) outputs the signal, 0 means the FPGA outputs high impedance, i.e. releases control. This is shown in [Figure 14-23](#fig-14-23):

![Figure 14-22 SDA bidirectional data line](<RK_7020_FPGA.assets/p192_img1.png>){#fig-14-22 width=46%}

![Figure 14-23 sda_dir controls the I2C data direction](<RK_7020_FPGA.assets/p192_img2.png>){#fig-14-23 width=46%}

So in an I2C single write operation, i.e. every time the FPGA outputs data, sda_dir must first be pulled high before the data transfer, and pulled low again after the data transfer is complete, handing control of the SDA bus to the slave so that it can send its acknowledge.

In the idle state, when the I2C trigger signal for executing an I2C operation is received and the received read/write control signal i2c_rh_wl is also low, the state machine jumps from the idle state to the send write command state (st_sladdr); it assigns the received I2C read/write control signal (i2c_rh_wl) to the write flag wr_flag, registers the received I2C word address as addr_t and the received I2C write data as data_wr_t, and the I2C ACK signal i2c_ack stays in the acknowledged state.

The above is the basic operation of the I2C protocol; next we write the code for the I2C protocol directly.

Define the parameters of the state machine described above and control the tri-state gate that drives SDA. Throughout an I2C transfer, the SCL signal is the clock signal sent from the master module to the slave module, while SDA can carry signals sent by the master and received by the slave as well as signals sent by the slave and received by the master, so the SDA line is a bidirectional signal, represented in RTL by an inout port. This involves implementing a tri-state gate: when the I2C transfer is master-transmit/slave-receive, the sda_dir signal is set high and the signal on the sda line is the signal sent by the master; when it is slave-transmit/master-receive, the sda_dir signal is pulled low, sda and the sda_out signal are then separated by high impedance, i.e. disconnected, and the input data on the sda line is obtained through the sda_in signal.

[]{#p193}

```verilog
//localparam define
localparam  st_idle     = 8'b0000_0001; //idle state
localparam  st_sladdr   = 8'b0000_0010; //send device address (slave address)
localparam  st_addr16   = 8'b0000_0100; //send 16-bit word address
localparam  st_addr8    = 8'b0000_1000; //send 8-bit word address
localparam  st_data_wr  = 8'b0001_0000; //write data (8 bit)
localparam  st_addr_rd  = 8'b0010_0000; //send device address + read
localparam  st_data_rd  = 8'b0100_0000; //read data (8 bit)
localparam  st_stop     = 8'b1000_0000; //end I2C operation
//SDA control
assign  sda        = sda_dir ?  sda_out : 1'bz   ;  //SDA data output or high-Z
assign  sda_in     = sda                         ;  //SDA data input
```

Generate a 4x-frequency clock as the drive clock of the I2C module:

```verilog
//generate a drive clock at 4x the I2C SCL frequency to drive the I2C operations
always @(posedge clk or negedge rst_n) begin
    if(!rst_n) begin
        dri_clk <=  1'b0;
        clk_cnt <= 10'd0;
    end
    else if(clk_cnt == (clk_divide[8:1] - 9'd1)) begin
        clk_cnt <= 10'd0;
        dri_clk <= ~dri_clk;
    end
    else
        clk_cnt <= clk_cnt + 10'b1;
end
```

State transitions of the three-process state machine: every state jumps as shown in [Figure 14-21](#fig-14-21); the state transition code below converts [Figure 14-21](#fig-14-21) into RTL code.

```verilog
//combinational logic: evaluate the state transition conditions
```

[]{#p194}

```verilog
always @(*) begin
    next_state = st_idle;
    case(cur_state)
        st_idle: begin                          //idle state
           if(i2c_exec) begin
               next_state = st_sladdr;
           end
           else
               next_state = st_idle;
        end
        st_sladdr: begin
            if(st_done) begin
                if(bit_ctrl)                    //16-bit or 8-bit word address?
                   next_state = st_addr16;
                else
                   next_state = st_addr8 ;
            end
            else
                next_state = st_sladdr;
        end
        st_addr16: begin                        //write 16-bit word address
            if(st_done) begin
                next_state = st_addr8;
            end
            else begin
                next_state = st_addr16;
            end
        end
        st_addr8: begin                         //8-bit word address
            if(st_done) begin
                if(wr_flag==1'b0)               //read or write?
                    next_state = st_data_wr;
                else
                    next_state = st_addr_rd;
            end
            else begin
                next_state = st_addr8;
            end
        end
        st_data_wr: begin                       //write data (8 bit)
            if(st_done)
                next_state = st_stop;
            else
                next_state = st_data_wr;
        end
        st_addr_rd: begin                       //write address in order to read data
            if(st_done) begin
                next_state = st_data_rd;
            end
            else begin
                next_state = st_addr_rd;
            end
        end
```

[]{#p195}

```verilog
        st_data_rd: begin                       //read data (8 bit)
            if(st_done)
                next_state = st_stop;
            else
                next_state = st_data_rd;
        end
        st_stop: begin                          //end I2C operation
            if(st_done)
                next_state = st_idle;
            else
                next_state = st_stop ;
        end
        default: next_state= st_idle;
    endcase
end
```

Next comes the code of the third process of the three-process state machine, which uses sequential logic to describe the state outputs. Taking the writing of the device address as the main example: when SDA is pulled low, a transfer begins, and then the device address is sent. The code is as follows:

```verilog
st_sladdr: begin                         //write address (device address and word address)
    case(cnt)
        7'd1 : sda_out <= 1'b0;          //start I2C
        7'd3 : scl <= 1'b0;
        7'd4 : sda_out <= SLAVE_ADDR[6]; //send device address
        7'd5 : scl <= 1'b1;
        7'd7 : scl <= 1'b0;
        7'd8 : sda_out <= SLAVE_ADDR[5];
        7'd9 : scl <= 1'b1;
        7'd11: scl <= 1'b0;
        7'd12: sda_out <= SLAVE_ADDR[4];
        7'd13: scl <= 1'b1;
        7'd15: scl <= 1'b0;
        7'd16: sda_out <= SLAVE_ADDR[3];
        7'd17: scl <= 1'b1;
        7'd19: scl <= 1'b0;
        7'd20: sda_out <= SLAVE_ADDR[2];
        7'd21: scl <= 1'b1;
        7'd23: scl <= 1'b0;
        7'd24: sda_out <= SLAVE_ADDR[1];
        7'd25: scl <= 1'b1;
        7'd27: scl <= 1'b0;
        7'd28: sda_out <= SLAVE_ADDR[0];
        7'd29: scl <= 1'b1;
        7'd31: scl <= 1'b0;
        7'd32: sda_out <= 1'b0;          //0: write
        7'd33: scl <= 1'b1;
        7'd35: scl <= 1'b0;
        7'd36: begin
            sda_dir <= 1'b0;
            sda_out <= 1'b1;
        end
    endcase
end
```

With this, the code of the I2C driver module is complete; next we start writing the code of the EEPROM module.

[]{#p196}

### 14.4.2 EEPROM Read/Write Module {#ch14-s4-2}

The EEPROM read/write module mainly controls the I2C read/write process, including providing the word address and the data to be written to that address, starting I2C read/write operations, and checking whether the data read and the data written match.

The block diagram and input/output ports of the EEPROM read/write module are shown in [Figure 14-24](#fig-14-24).

![Figure 14-24 EEPROM read/write module block diagram](<RK_7020_FPGA.assets/p196_img1.png>){#fig-14-24 width=92%}

The EEPROM read/write module has 11 input/output signals, 5 input signals and 6 output signals (sic: the figure shows 12 signals, 7 of them outputs incl. bit_ctrl). Among the inputs, clk and rst_n are the I2C drive clock dri_clk and the system reset signal, instantiated from the top level into the EEPROM read/write module; i2c_data_r is the data read from the EEPROM, i2c_done is the done signal of one I2C operation, and i2c_ack is the I2C acknowledge flag. These three signals all come in from the I2C driver module (i2c_dri.v). i2c_rh_wl is the I2C read/write control signal; its initial value is 0, meaning single writes are in progress; after 256 data have been written, this signal is pulled high and I2C starts random reads. i2c_exec is the I2C trigger-execute signal: pulling i2c_exe (sic: i2c_exec) high for one cycle triggers one I2C operation. i2c_addr is the I2C device word address and i2c_data_w is the data I2C is to write; both start at 0 and are incremented by 1 each time the single-write done signal i2c_done arrives. rw_done is the EEPROM read/write test done signal, pulled high for one cycle when the I2C reading and writing is finished; rw_result is the EEPROM read/write test result: the data read are compared with the data written, and if they match, the EEPROM read/write test has succeeded and rw_result is driven high. rw_done and rw_result are passed to the read/write test result display module (rw_result_led.v).

[]{#p197}

To start a write, set `i2c_exec` high and `i2c_rh_wl` low. Write values 0 through 255 to the corresponding EEPROM addresses, allowing 5 ms between writes. The listing shows the key steps.

```verilog
case(flow_cnt)
            2'd0 : begin
                wait_cnt <= wait_cnt + 14'b1;               //delay count
                if(wait_cnt == (WR_WAIT_TIME - 14'b1)) begin  // Write delay elapsed
                    wait_cnt <= 14'b0;
                    if(i2c_addr == MAX_BYTE) begin    //256 bytes written
                        i2c_addr  <= 16'b0;
                        i2c_rh_wl <= 1'b1;
                        flow_cnt  <= 2'd2;
                    end
                    else begin
                        flow_cnt <= flow_cnt + 2'b1;
                        i2c_exec <= 1'b1;
                    end
                end
            end
            2'd1 : begin
                if(i2c_done == 1'b1) begin           //EEPROM single write done
                    flow_cnt   <= 2'd0;
                    i2c_addr   <= i2c_addr + 16'b1;  //write to addresses 0~255 in turn
                    i2c_data_w <= i2c_data_w + 8'b1;  //data 0~255
                end
            end
```

[]{#p198}

To start a read, set both `i2c_exec` and `i2c_rh_wl` high. Read addresses 0 through 255 and compare each byte with the value written. The test passes only if every byte matches and the EEPROM acknowledges every operation (`i2c_ack` low). The excerpt continues the write logic above.

```verilog
            2'd2 : begin
    flow_cnt <= flow_cnt + 2'b1;
    i2c_exec <= 1'b1;
end
2'd3 : begin
    if(i2c_done == 1'b1) begin       //EEPROM single read done
        //value read is wrong or I2C did not ACK: read/write test failed
        if((i2c_addr[7:0] != i2c_data_r) || (i2c_ack == 1'b1)) begin
            rw_done <= 1'b1;
            rw_result <= 1'b0;
        end
        else if(i2c_addr == (MAX_BYTE - 16'b1))begin //read/write test passed
            rw_done   <= 1'b1;
            rw_result <= 1'b1;
        end
        else begin
            flow_cnt <= 2'd2;
            i2c_addr <= i2c_addr + 16'b1;
        end
    end
end
default : ;
endcase
```

### 14.4.3 EEPROM Read/Write Test Result Display Module {#ch14-s4-3}

[]{#p199}

After the read/write test is complete, the rw_done and rw_result signals are output: rw_done is the EEPROM read/write test done signal and rw_result is the result of the read/write test, 0 meaning the read/write failed and 1 meaning it was correct. This part of the code is very simple: just feed the read/write result into this module and use it to drive the LED.

```verilog
//read/write test done flag
always @(posedge clk or negedge rst_n) begin
    if(!rst_n)
        rw_done_flag <= 1'b0;
    else if(rw_done)
        rw_done_flag <= 1'b1;
end

//when the error flag is 1, PL_LED0 blinks, otherwise PL_LED0 stays on
always @(posedge clk or negedge rst_n) begin
    if(!rst_n) begin
        led_cnt <= 17'd0;
        led <= 1'b0;
    end
    else begin
        if(rw_done_flag) begin
            if(rw_result)                          //read/write test correct
                led <= 1'b1;                       //LED stays on
            else begin                             //read/write test error
                led_cnt <= led_cnt + 17'd1;
                if(led_cnt == (L_TIME - 17'b1)) begin
                    led_cnt <= 17'd0;
                    led <= ~led;                   //LED blinks
                end
                else
                    led <= led;
            end
        end
        else
            led <= 1'b0;                         // LED off until test ends
    end
end
```

Finally, simply instantiate the three modules together in the top level.

## 14.5 Simulating the I2C EEPROM Interface {#ch14-s5}

### 14.5.1 Adding the EEPROM Simulation Files {#ch14-s5-1}

1.  As in the preceding simulations, start by generating the clock and reset signals. To speed up simulation, shorten the LED blink interval on line 11 from 0.25 s to 1 µs and reduce the number of bytes to write and read on line 12 from 256 to three.

    ```verilog
    module TB_SIM_EEPROM;

    // Parameters
    parameter T          = 20;             // Clock period: 20 ns
    parameter SLAVE_ADDR = 7'b1010000;     // Device address
    parameter BIT_CTRL   = 1'b1;           // Word address width (16 or 8 bits)
    parameter CLK_FREQ   = 26'd50_000_000; // i2c_dri input clock frequency
    parameter I2C_FREQ   = 18'd250_000;    // I2C SCL frequency
    ```

    []{#p200}

    ```verilog
    parameter L_TIME     = 17'd1;          // LED blink interval
    parameter MAX_BYTE   = 16'd3;          // Number of bytes to test

    // Registers
    reg sys_clk;                           // Clock
    reg sys_rst_n;                         // Reset

    // Wires
    wire iic_scl;
    wire iic_sda;
    wire led;
    ```

2.  Initialize the inputs and generate the 50 MHz system clock, `sys_clk`. Pull SDA high when its driver is in the high-impedance state. On the board, a pull-up resistor performs this function.

    ```verilog
    // Initialize the inputs
    initial begin
        sys_clk           = 1'b0;
        sys_rst_n         = 1'b0;  // Assert reset
        #(T+1) sys_rst_n  = 1'b1;  // Release reset at 21 ns
    end

    // The period at 50 MHz is 20 ns, so toggle every 10 ns.
    always #(T/2) sys_clk = ~sys_clk;

    // Pull up the SDA line
    pullup(iic_sda);
    ```

3.  Finally, instantiate `e2prom_top`. I2C transfers require an acknowledgment from the slave, so the simulation also needs an EEPROM model. Obtain the model for the actual device (`E2PROM_AT24C64.v`) from the manufacturer's website and add it to the simulation sources. The listing is omitted for brevity. The following figure shows the location of the model.

    ![Figure 14-25 EEPROM simulation model](<RK_7020_FPGA.assets/p200_img1.png>){#fig-14-25 width=92%}

    []{#p201}

    ![Figure 14-26 Adding the EEPROM model to the simulation sources](<RK_7020_FPGA.assets/p201_img1.png>){#fig-14-26 width=92%}

Once the I2C driver testbench is complete and the EEPROM model has been added, run the simulation.

### 14.5.2 EEPROM Simulation Results {#ch14-s5-2}

1.  Inspect the top-level EEPROM read/write test module after 30 ms of simulation.

    ![Figure 14-27 Top-level EEPROM read/write test simulation](<RK_7020_FPGA.assets/p201_img2.png>){#fig-14-27 width=92%}

    The data read back matches the data written. When the test finishes, the module outputs the completion signal `rw_done` and the comparison result `rw_result`. The LED stays on.

2.  Inspect the EEPROM write waveform.

    ![Figure 14-28 EEPROM write waveform](<RK_7020_FPGA.assets/p201_img3.png>){#fig-14-28 width=92%}

    The read/write control signal `i2c_rh_wl` is low, indicating a write.

    []{#p202}

    The write starts when the trigger signal `i2c_exec` goes high. At the end of the operation, `i2c_done` goes high. The acknowledgment flag `i2c_ack` remains low throughout the write, indicating that the EEPROM responded to the master and acknowledged the transfer.

3.  Finally, inspect the EEPROM read waveform.

    ![Figure 14-29 EEPROM read waveform](<RK_7020_FPGA.assets/p202_img1.png>){#fig-14-29 width=92%}

    The read/write control signal `i2c_rh_wl` is high, indicating a read. The read starts when `i2c_exec` goes high. At the end of the operation, `i2c_done` goes high. The acknowledgment flag `i2c_ack` remains low throughout the read, indicating that the EEPROM acknowledged the transfer. The simulated waveforms match the expected waveforms, completing verification.

## 14.6 Adding an Integrated Logic Analyzer {#ch14-s6}

1.  As can be seen in the previous chapter, the i2c_rh_wl signal mainly controls the read/write state, and while it controls the read/write state the trigger signal i2c_exec is also needed. In other words, by observing the state of these two signals we can observe whether the address and the data are written. So the Debug signals are added as follows:

    ![Figure 14-30 Adding the I2C Debug signals](<RK_7020_FPGA.assets/p202_img2.png>){#fig-14-30 width=75%}

2.  []{#p203}After the Debug signals have been added, the current project is synthesized and the depth of the signals to be captured is set.

    ![Figure 14-31 Setting the depth of the Debug signals](<RK_7020_FPGA.assets/p203_img1.png>){#fig-14-31 width=92%}

3.  Use the system oscillator clock to capture the I2C signals. Do not select a clock generated by a divider.

    ![Figure 14-32 Selecting the ILA capture clock](<RK_7020_FPGA.assets/p203_img2.png>){#fig-14-32 width=92%}

4.  Check whether it has been written to the constraints file.

    ![Figure 14-33 Debug information written to the constraints file](<RK_7020_FPGA.assets/p203_img3.png>){#fig-14-33 width=92%}

With the Debug signals added, timing constraints can be applied next.

## 14.7 Adding Timing Constraints {#ch14-s7}

1.  After synthesis completes, open the timing constraints: after you click the "Edit Timing Constraints" button, Vivado opens the "Timing Constraints" view; clicking the "+" button in that view adds a clock constraint, as shown in the figure below:

    []{#p204}

    ![Figure 14-34 Adding the primary clock timing constraint](<RK_7020_FPGA.assets/p204_img1.png>){#fig-14-34 width=92%}

2.  After clicking "+", fill in the information of the clock to be constrained in the "Create Clock" dialog that pops up, as shown in the figure below:

    ![Figure 14-35 Constraining the primary clock](<RK_7020_FPGA.assets/p204_img2.png>){#fig-14-35 width=61%}

3.  After saving, check whether the clock constraint has been written to the constraints file, as shown in the figure below:

    ![Figure 14-36 Primary clock constraint written](<RK_7020_FPGA.assets/p204_img3.png>){#fig-14-36 width=92%}

The constraints file shows that the clock constraint has now been written to it; next come the pin constraints.

## 14.8 Adding Pin Constraints {#ch14-s8}

The steps above added timing constraints, but the pins to be used have not been constrained yet; next the pin constraints are added.

The PL side has no integrated AT24C64. Connect the module through the 40-pin expansion header. Connect VCC to the board’s 3.3 V supply and GND to board ground. Connect SDA to V12 and SCL to W12. Set both I/O standards to LVCMOS33. You can also select two other I/O pins on this header for SCL and SDA.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 14-37 Opening the pin constraints](<RK_7020_FPGA.assets/p204_img4.png>){#fig-14-37 width=34%}

2.  []{#p205}The pin constraints, as shown in the figure below:

    ![Figure 14-38 Constraining the pins](<RK_7020_FPGA.assets/p205_img1.png>){#fig-14-38 width=92%}

3.  Once the pins have been assigned, save; after saving you can check whether the current pin constraints have been written to the constraints file, as shown in the figure below:

    ![Figure 14-39 Pin constraints written to the constraints file](<RK_7020_FPGA.assets/p205_img2.png>){#fig-14-39 width=92%}

## 14.9 Testing on the Board {#ch14-s9}

Once the whole FPGA project has been constrained, the Bit file can be generated for on-board verification. After the Bit file has been generated, check whether there are timing errors; this design has no timing errors, as shown in the figure below:

![Figure 14-40 Timing results](<RK_7020_FPGA.assets/p205_img3.png>){#fig-14-40 width=92%}

1.  []{#p206}Connect the PC to the FPGA Debug port with a data cable and plug the module into the FPGA 40-pin expansion header. Then connect the power supply and switch on the board.

    ![Figure 14-41 Hardware connections](<RK_7020_FPGA.assets/p206_img1.jpg>){#fig-14-41 width=60%}

    The PL header pin assignments are printed on the back of the board. Check the silkscreen before connecting the module.

2.  Download the BIT file generated by this experiment to the development board. In the ILA, the trigger condition is i2c_rh_wl low and i2c_exec high, capturing the address and the data written.

    Because writing is fast, after setting the capture condition and starting the trigger, press reset and then release it to capture the write operation. Also, if the ILA is set to only one window, only the write of 0 to address 0 can be seen, so the number of windows must be set to 2. The window settings are shown in [Figure 14-42](#fig-14-42), and the write result captured by the Integrated Logic Analyzer in [Figure 14-43](#fig-14-43).

    ![Figure 14-42 Setting the ILA windows](<RK_7020_FPGA.assets/p206_img2.png>){#fig-14-42 width=67%}

    ![Figure 14-43 Write operation signal capture](<RK_7020_FPGA.assets/p206_img3.png>){#fig-14-43 width=92%}

    [Figure 14-43](#fig-14-43) shows that when a write operation is performed and the I2C signal is triggered, data 0 is written to address 0, then data 1 to address 1, which matches the simulation design; so the write address and the write data are correct.

3.  []{#p207}The ILA capture for reading data is the same as for the write operation, except that the number of windows is set to 4, because with 2 the data read is 0 and one cannot see whether the data is correct. The window settings are shown in [Figure 14-44](#fig-14-44), and the read result captured by the Integrated Logic Analyzer in [Figure 14-45](#fig-14-45):

    ![Figure 14-44 Setting the ILA windows](<RK_7020_FPGA.assets/p207_img1.png>){#fig-14-44 width=92%}

    ![Figure 14-45 Write operation signal capture (sic: read operation)](<RK_7020_FPGA.assets/p207_img2.png>){#fig-14-45 width=92%}

    [Figure 14-45](#fig-14-45) shows that when a read operation is performed and the I2C signal is triggered, reading starts from address 0; when the done signal goes high, the data written to address 0 is output, and the results read from the other locations match the addresses and data written.

4.  Finally, the EEPROM test result is captured: when it is high, writing and reading were correct. The captured result is shown in [Figure 14-46](#fig-14-46).

    ![Figure 14-46 EEPROM read/write result](<RK_7020_FPGA.assets/p207_img3.png>){#fig-14-46 width=92%}

[]{#p208}

## 14.10 Experiment Summary {#ch14-s10}

Because the FPGA is characterised by parallel execution, a state machine is needed to handle events that have a sequential order. Developing with a state machine breaks a complex control flow into several mutually independent states, which simplifies the design process and improves the reliability and performance of the system.

[]{#p209}

# Chapter 15. Ethernet UDP Protocol Stack Experiment {#ch15}

UDP is a connectionless transport-layer protocol and belongs to the TCP/IP protocol suite. UDP has the advantages of low resource consumption and high communication efficiency, and is usually used to transmit audio, video and the like in applications with high real-time requirements.

## 15.1 Introduction to Network Transmission Formats {#ch15-s1}

UDP (User Datagram Protocol) is a connectionless transport-layer protocol. Connectionless means that no logical connection is established between the sender and the receiver of the data when the data is transmitted. Simply put, when one computer sends data to another computer, the sender sends the data without confirming whether the receiver exists, and likewise the receiver does not report back to the sender whether it has received the data. Because UDP consumes few resources and communicates efficiently, it is usually used for transmitting audio, video and ordinary data (for example, video conferencing is transmitted over UDP); in such cases even the occasional loss of one or two packets does not have much effect on the received result.

UDP and TCP are two very important protocols of the transport layer, located at the fourth layer (the transport layer) of the OSI (Open System Interconnection) reference model. UDP is a connectionless transport-layer protocol that provides a simple, unreliable, transaction-oriented information transfer service, and sits above the IP protocol layer (the network layer). OSI divides the computer network architecture into seven layers: physical layer, data link layer, network layer, transport layer, session layer, presentation layer and application layer. The OSI reference model is shown in the figure below.

![Figure 15-1 OSI reference model](<RK_7020_FPGA.assets/p209_img1.png>){#fig-15-1 width=71%}

The format of a single Ethernet UDP data packet is shown in [Figure 15-2](#fig-15-2). As the figure shows, an Ethernet data packet transfers data by encapsulating the protocols of the individual layers one inside another. User data is packed in the UDP protocol, UDP in turn is based on the IP protocol, and IP is sent through the MAC layer; that is, in terms of containment, the data field of the MAC frame is the IP datagram, the data field of the IP packet is the UDP packet, and the data field of the UDP packet is the data content the user wants to transmit. Next, the data formats of the different layers are introduced protocol by protocol, layer by layer.

[]{#p210}

![Figure 15-2 Ethernet UDP data packet format](<RK_7020_FPGA.assets/p210_img1.png>){#fig-15-2 width=75%}

In Ethernet communication, data is transmitted in the form of "frames". Seeing [Figure 15-2](#fig-15-2) for the first time is a little bewildering, so the Ethernet frame is introduced in detail next.

### Ethernet MAC layer {.unnumbered .unlisted}

The formal standard of Ethernet technology is IEEE802.3, which specifies the frame structure for transmitting data over Ethernet. The Ethernet MAC layer can be thought of as a highway: you must follow its rules to travel on it. The Ethernet MAC layer frame format is shown in [Figure 15-3](#fig-15-3).

![Figure 15-3 MAC layer frame format](<RK_7020_FPGA.assets/p210_img2.png>){#fig-15-3 width=92%}

Preamble: to achieve correct synchronization of the low-level data, the physical layer uses a 7-byte synchronization code (alternating 0s and 1s (55-55-55-55-55-55-55)) to synchronize the data.

Start Frame Delimiter (SFD): a 1-byte SFD (fixed value 0xd5) marks the start of a frame; that is, what immediately follows it is the Ethernet frame header.

Destination MAC address: the physical MAC address of the receiver, occupying 6 bytes. By application, MAC addresses can be divided into unicast, multicast and broadcast addresses. Unicast address: the lowest bit of the first byte is 0, for example 00-00-00-11-11-11; generally used to identify a unique device. Multicast address: the lowest bit of the first byte is 1, for example 01-00-00-11-11-11; generally used to identify several devices belonging to the same group. Broadcast address: all 48 bits are 1, i.e. FF-FF-FF-FF-FF-FF; it is used to identify all devices in the same network segment.

Source MAC address: the physical MAC address of the sender, occupying 6 bytes.

Length/Type: the Length/Type field in the figure above has two meanings. When the value of these two bytes is less than 1536 (hexadecimal 0x0600), it gives the length of the data field of the Ethernet frame; if the value of these two bytes is greater than 1536, it indicates which upper-layer protocol the data in the Ethernet frame belongs to, for example 0x0800 stands for the IP protocol (Internet Protocol), 0x0806 for the ARP protocol (Address Resolution Protocol), and so on.

Data: the data field of an Ethernet frame is at least 46 bytes and at most 1500 bytes long. The maximum value of 1500 is called the Ethernet maximum transmission unit (MTU, Maximum Transmission Unit). The maximum transmission unit is limited because, when the data frames of several computers are queued waiting for transmission, a data frame that is too large makes the other frames wait longer and degrades the experience. It is like the traffic light at a crossroads: you could keep the green light on for an hour, but the people waiting at the red light would certainly not like it. In addition, factors such as the buffer resources of the network I/O controller and the maximum carrying capacity of the network have to be considered, so the maximum transmission unit is determined by a combination of factors. To avoid extra configuration, the payload field of Ethernet is usually kept below 1500 bytes.

Frame Check Sequence (FCS): to ensure that the data is transmitted correctly, a 4-byte cyclic redundancy check code (CRC check) is appended to the end of the data to detect whether the data was transmitted with errors. The CRC check covers the data starting from the Ethernet frame header, i.e. it does not include the preamble and the start frame delimiter. Common CRC standards are CRC-8, CRC-16, CRC-32 and CRC-CCIT, of which CRC-32 is the most widely used in network communication systems.

Another point to note here is the time interval between two adjacent Ethernet frames, i.e. the interframe gap (IFG, Interpacket Gap). The interframe gap is the short time that network devices and components need after receiving a frame to recover and prepare for receiving the next frame. The minimum IFG is 96 bit times, i.e. the time needed to send 96 bits of raw data on the medium; the minimum IFG differs between media. Whether the Ethernet is 10M, 100M or 1000M, there must be at least 96 bit times between two frames. The minimum IFG time is calculated as follows:

10 Mbit/s minimum time: 96\*100ns = 9600ns;

100 Mbit/s minimum time: 96\*10ns = 960ns;

1000 Mbit/s minimum time: 96\*1ns = 96ns.

### Ethernet IP layer {.unnumbered .unlisted}

TCP/IP is the most basic communication protocol used in networking. Although judging by its name TCP/IP consists of two protocols, TCP and IP, TCP/IP is actually a family of protocols that includes over a hundred protocols with various functions, such as TCP, IP, ARP and UDP. TCP and IP are the two important protocols that guarantee complete data transmission, so "TCP/IP" is used to denote the Internet protocol suite.

IP is the core protocol of the TCP/IP suite and also the carrier of the TCP/IP protocols; IP specifies the basic unit and format of data transmission. As can be seen from [Figure 15-2](#fig-15-2), IP sits in the data field of the Ethernet MAC frame, and the IP content consists of the IP header and the data field. All TCP, UDP and ICMP data is transmitted in the IP datagram format. The IP datagram format is shown in [Figure 15-4](#fig-15-4).

[]{#p211}

![Figure 15-4 Datagram format](<RK_7020_FPGA.assets/p211_img1.png>){#fig-15-4 width=92%}

The first 20 bytes and the optional field that immediately follows them form the header of the IP datagram. The first 20 bytes are fixed, while the optional field that follows may or may not be present. Each row of the header is 32 bits (4 bytes) wide. Within each byte the bits are sent one by one from the most significant bit to the least significant bit, and a 4-byte 32-bit value is transmitted in the following order: first bits 7-0, then bits 15-8, then bits 23-16, and finally bits 31-24.

[]{#p212}

Version: 4-bit IP version number (Version). A value of binary 0100 means IPv4, and a value of 0110 means IPv6; the IP version currently in wide use is 4.

Header length: 4-bit header length (IHL, Internet Header Length), giving how many 32-bit units (4 bytes each) the IP header contains. Without the optional field the IP header is 20 bytes long, so the header length value is 5.

Type of service: 8-bit type of service (TOS, Type of service). This field is divided into two subfields: a 3-bit precedence field (now basically ignored) and a 4-bit TOS field; the last bit is fixed at 0. A type of service of 0 means normal service.

Total length: 16-bit IP datagram total length (Total Length), covering the IP header and the IP data, in bytes. Using the IP header length and the IP datagram total length, we can work out the start position and the length of the data content in the IP datagram. Because this field is 16 bits long, an IP datagram can be up to 65535 bytes long. Although in theory an IP datagram of up to 65535 bytes can be transmitted, in practice factors such as the maximum carrying capacity of the network must also be considered.

Identification: 16-bit identification (Identification) field, used to identify each datagram sent by the host. Usually its value is incremented by 1 for each packet sent.

Flags: 3-bit flags (Flags) field. The 1st bit is reserved; the 2nd bit means Don't Fragment (1: do not fragment, 0: fragmenting allowed); the 3rd bit means More Fragments (it is 1 for every fragment except the last fragment of the datagram).

Fragment offset: 13-bit fragment offset (Fragment Offset), used by the receiver to identify the order of the fragments when reassembling the datagram.

Time to live: 8-bit time-to-live field; the TTL (Time To Live) field keeps lost packets from circulating endlessly. It is generally set to 64 or 128.

Protocol: 8-bit protocol (Protocol) type, giving the protocol used by the upper-layer data carried by this datagram: ICMP is 1, TCP is 6, UDP is 17.

Header checksum: 16-bit header checksum (Header Checksum). This field checks only the header of the datagram, not the data part; it checks whether the IP datagram header has been corrupted, tampered with, lost and so on.

Source IP address: 32-bit source IP address (Source Address), i.e. the IP address of the sender, such as 192.168.1.123.

Destination IP address: 32-bit destination IP address (Destination Address), i.e. the IP address of the receiver, such as 192.168.1.102.

Options: variable-length optional information in the datagram. The options field is bounded on 32 bits; when it falls short, padding bytes of value 0 are inserted so that the IP header is always a whole multiple of 32 bits.

The above is a detailed description of the IP header format. What remains to be added is the calculation method of the IP header checksum. The calculation steps are as follows:

Set the 16-bit checksum field to 0, then split the IP header into 16-bit units;

Add the units with one's-complement addition (i.e. a carry out of the high bit is added back into the low bits, whereas ordinary two's-complement arithmetic simply drops the overflowing high bit);

A carry may still occur at this point, so split the resulting sum again into its high 16 bits and low 16 bits and add them;

Finally write the one's complement of the resulting sum into the checksum field.

For example, the IP protocol is used to send a packet whose IP datagram total length is 60 bytes (40 bytes of payload); the sender IP address is 192.168.1.10 and the receiver IP address is 192.168.1.102. The IP header data is then as follows:

[]{#p213}

![Figure 15-5 IP header data](<RK_7020_FPGA.assets/p213_img1.png>){#fig-15-5 width=92%}

*Translator's note:* the figure shows the two addresses the other way round (source 192.168.1.102, destination 192.168.1.10); the calculation below follows the text (source 192.168.1.10 = 0xc0a8, 0x010a; destination 192.168.1.102 = 0xc0a8, 0x0166). The sum is the same either way.

Calculating the IP header checksum with the method described above gives:

0x4500 + 0x003C + 0x0000 + 0x4000 + 0x4001 + 0x0000 (forced to 0 for the calculation) + 0xc0a8 + 0x010a + 0xc0a8 + 0x0166 = 0x248FD

0x0002 + 0x48FD = 0x000048FF (no carry occurs in this case)

0x0000 + 0x48FF = 0x48FF (no carry occurs in this case)

check\_sum = \~0x48FF (bitwise inversion) = 0xb700

The ICMP protocol or the ARP protocol is also commonly carried at the IP layer; they are not covered in much detail here, only the data types of each layer are introduced.

### Ethernet UDP layer {.unnumbered .unlisted}

First, why is the UDP protocol needed at all? In fact, data can be encapsulated directly in the IP protocol without using TCP, UDP or any other upper-layer protocol. However, in network transmission the same IP server needs to provide many different services, and the different service types are distinguished by port numbers, for example port 80 for web browsing and port 21 for FTP (File Transfer Protocol). Both TCP and UDP use two-byte port numbers, which in theory can represent the range 0~65535, enough for all the different service types.

Then, why choose UDP instead of the more reliable TCP? TCP and UDP are the two most commonly used transport-layer protocols, and both use IP as their network-layer protocol. The differences between TCP and UDP are as follows:

1.  TCP is connection-oriented and is a stream protocol that sends data over a connection, whereas UDP needs no connection and is a datagram protocol;

2.  TCP is a reliable transport protocol, while UDP is an unreliable one. That is, TCP can guarantee the integrity and ordering of the data, while UDP cannot;

3.  Because UDP needs no connection, it transmits faster than TCP and uses fewer resources than TCP;

4.  Applications: TCP is commonly used where high integrity of data files is required, such as file transfer. UDP is commonly used where communication speed matters or little data is transmitted, for example live video streaming, which demands high speed, and QQ, which transmits little data.

First of all, we can tell you with certainty that implementing TCP on an FPGA is entirely feasible. However, even now there are very few RTL-level TCP designs that have been commercially successful, and most Ethernet transmission is based on the simpler UDP protocol. TCP was originally designed around the flexibility of software; implementing it in hardware logic would be a huge amount of work, and its functionality and performance could not be guaranteed, so TCP is not well suited to a hardware-logic implementation. UDP is an unreliable transport: the sender is only responsible for sending the data out and does not care whether the receiver receives it correctly. In many applications this potential unreliability is acceptable, for example real-time video transmission and display. The UDP data format is shown in [Figure 15-6](#fig-15-6):

[]{#p214}

![Figure 15-6 UDP data format](<RK_7020_FPGA.assets/p214_img1.png>){#fig-15-6 width=92%}

The UDP header is 8 bytes in total; like the IP header, each row is 32 bits (4 bytes) wide.

Source port number: 16-bit port number of the sender, used to distinguish the ports of different services; port numbers range from 0 to 65535.

Destination port number: 16-bit port number of the receiver.

UDP length: 16-bit UDP length, consisting of the UDP header length + the data length, in bytes.

UDP checksum: 16-bit UDP checksum. UDP computes its checksum in a way similar to the IP datagram header checksum, but whereas the IP datagram checksum covers only the IP datagram header, the UDP checksum covers three parts: the UDP pseudo-header, the UDP header and the UDP data. The pseudo-header data is taken from the IP datagram header and the UDP datagram header and includes the source IP address, the destination IP address, the protocol type and the UDP length; its purpose is to let UDP double-check that the data has reached the correct destination, and it is used purely for the checksum. In most use cases the receiver does not check the UDP checksum, so it is not described further here.

User data is packed in the UDP protocol, UDP in turn is based on the IP protocol, and IP is sent over the MAC layer; that is, in terms of containment, the data field of the MAC frame is the IP datagram, the data field of the IP packet is the UDP packet, and the data field of the UDP packet is the data content the user wants to transmit. Looking back at [Figure 15-2](#fig-15-2) now, it is very easy to understand.

## 15.2 Hardware Design {#ch15-s2}

The development board has two Gigabit Ethernet ports, one on the PL side and one on the PS side. This experiment uses the PL port, with an RJ45 connector for the network cable. Its schematic (taking the RTL8211-F chip as an example) is shown in the figure below:

![Figure 15-7 Ethernet port hardware design](<RK_7020_FPGA.assets/p214_img2.jpg>){#fig-15-7 width=92%}

In the figure above, PHY\_LED1 and PHY\_LED2 are LED signals output by the PHY that drive the LEDs on the RJ45 connector; PHY2\_MDI0\_P/0\_N \~ PHY2\_MDI3\_P/3\_N are the differential signal lines between the PHY and the RJ45 connector, used to transmit data.

Ethernet data transmission relies on an Ethernet PHY (physical layer) chip. The physical layer defines the electrical signals, line states, clock reference, data encoding, circuitry and so on needed to send and receive data, and provides a standard interface to the data link layer device. 

[]{#p215}

The PHY chip used on the development board is the RTL8211F made by Realtek Semiconductor. The RTL8211F is a Gigabit Ethernet physical-layer transceiver that supports 1000/100/10 Mbps communication rates; its internal parameters can be configured through the MDIO interface. As can be seen from [Figure 15-7](#fig-15-7), PHYAD2 and PHYAD1 of the Ethernet PHY chip on the development board are connected to pull-down resistors and PHYAD0 to a pull-up resistor, so the PHY address is 5'h01.

## 15.3 Objective {#ch15-s3}

The task of this experiment is: the host PC sends data to the FPGA through a network debugging assistant, the FPGA receives the data through the Ethernet interface and sends the received data back to the host PC, completing an Ethernet UDP data loopback. At the same time, the PC can send a ping command to the FPGA from a command-line window; the FPGA receives the data through the Ethernet interface and sends the received data back to the PC, completing the test in which the PC pings the development board.

## 15.4 Program Design {#ch15-s4}

### 15.4.1 MAC Layer Module {#ch15-s4-1}

From the earlier introduction to the Ethernet protocol frame we know that the MAC layer is the lowest layer of the whole communication protocol stack, so the code is written starting with the MAC layer. The MAC code mainly covers the GMII-to-RGMII conversion and the assembly of the data into packets. The differences between GMII and RGMII are not described further here; this interface is the communication interface between the FPGA and the PHY chip, and interested readers can study it on their own.

First, design the GMII_TO_RGMII module. This module converts between double-edge (DDR) data and single-edge (SDR) data. The GMII_TO_RGMII module mainly instantiates two modules, rgmii_rx (RGMII transmit) and rgmii_tx (RGMII receive) (sic: rgmii_rx is the RGMII receive module and rgmii_tx the RGMII transmit module). The block diagram of the gmii_to_rgmii module is as follows:

![Figure 15-8 GMII_TO_RGMII module](<RK_7020_FPGA.assets/p215_img1.png>){#fig-15-8 width=86%}

The rgmii_rx module mainly calls the BUFG, BUFIO, IDDR, IDELAYCTRL and IDELAY2 primitives to convert the DDR data input on the RGMII interface into SDR data; the input rgmii_rx_ctl control signal is converted in a similar way. The signal conversion of the rgmii_rx module is shown in the figure below:

[]{#p216}

![Figure 15-9 Signal conversion in the rgmii_rx module](<RK_7020_FPGA.assets/p216_img1.png>){#fig-15-9 width=92%}

The rgmii_rxc clock, input on a dedicated clock pin, passes through a BUFG to give rgmii_rxc_bufg (gmii_rx_clk). This is a global buffered clock whose delay and jitter to the IOBs, CLBs and block RAMs inside the FPGA are very small, and it provides the operating clock for the other modules. In addition, the rgmii_rxc clock also passes through a BUFIO, which is used only to capture the data on the I/O ports.

The rgmii_rx_ctl control signal and the 4-bit rgmii_rxd data are first delayed by IDELAY2 and then converted by IDDR from double-edge 1-bit data into single-edge 2-bit data. The IDELAY2 primitive must be used together with the IDELAYCTRL primitive.

This part of the code is too long, so only the key code is shown:

```verilog
//rgmii_rxd input delay and double-edge sampling
genvar i;
generate for (i=0; i<4; i=i+1)
    (* IODELAY_GROUP = "rgmii_rx_delay" *)
    begin : rxdata_bus
        //input delay
        (* IODELAY_GROUP = "rgmii_rx_delay" *)
        IDELAYE2 #(
```

[]{#p217}

```verilog
          .IDELAY_TYPE     ("FIXED"),           // FIXED,VARIABLE,VAR_LOAD,VAR_LOAD_PIPE
          .IDELAY_VALUE    (IDELAY_VALUE),      // Input delay tap setting (0-31)
          .REFCLK_FREQUENCY(200.0)              // IDELAYCTRL clock input frequency in MHz
        )
        u_delay_rxd (
          .CNTVALUEOUT     (),                  // 5-bit output: Counter value output
          .DATAOUT         (rgmii_rxd_delay[i]),// 1-bit output: Delayed data output
          .C               (1'b0),              // 1-bit input: Clock input
          .CE              (1'b0),              // 1-bit input: enable increment/decrement
          .CINVCTRL        (1'b0),              // 1-bit input: Dynamic clock inversion
          .CNTVALUEIN      (5'b0),              // 5-bit input: Counter value input
          .DATAIN          (1'b0),              // 1-bit input: Internal delay data input
          .IDATAIN         (rgmii_rxd[i]),      // 1-bit input: Data input from the I/O
          .INC             (1'b0),              // 1-bit input: Inc/Decrement tap delay
          .LD              (1'b0),              // 1-bit input: Load IDELAY_VALUE input
          .LDPIPEEN        (1'b0),              // 1-bit input: Enable PIPELINE register
          .REGRST          (1'b0)               // 1-bit input: Active-high reset tap-delay
        );

        //input double-edge sampling register
        IDDR #(
            .DDR_CLK_EDGE("SAME_EDGE_PIPELINED"),// "OPPOSITE_EDGE", "SAME_EDGE"
                                                //    or "SAME_EDGE_PIPELINED"
            .INIT_Q1  (1'b0),                   // Initial value of Q1: 1'b0 or 1'b1
            .INIT_Q2  (1'b0),                   // Initial value of Q2: 1'b0 or 1'b1
```

[]{#p218}

```verilog
            .SRTYPE   ("SYNC")                  // Set/Reset type: "SYNC" or "ASYNC"
        ) u_iddr_rxd (
            .Q1       (gmii_rxd[i]),            // 1-bit output for positive edge of clock
            .Q2       (gmii_rxd[4+i]),          // 1-bit output for negative edge of clock
            .C        (rgmii_rxc_bufio),        // 1-bit clock input rgmii_rxc_bufio
            .CE       (1'b1),                   // 1-bit clock enable input
            .D        (rgmii_rxd_delay[i]),     // 1-bit DDR data input
            .R        (1'b0),                   // 1-bit reset
            .S        (1'b0)                    // 1-bit set
        );
    end
endgenerate
```

The code instantiates IDELAY2 and IDDR with a generate for statement. Because the input data pins carry 4-bit data, they are instantiated 4 times here in total. This is equivalent to instantiating the input IDELAY2 and IDDR 4 times each; writing it with generate for saves a lot of code, and when a module has to be instantiated many times this style greatly improves efficiency.

The data delay is adjusted here because, when the data lines on the PCB are not length-matched, data reception goes wrong; idelay2 is used to adjust the received data so that the data can be captured stably on both clock edges.

Next, look at the rgmii_tx module. The rgmii_tx module calls the ODDR primitive to convert the input single-edge 8-bit data (gmii_txd) into 4-bit data sampled on both edges (rgmii_txd); gmii_tx_en and the rgmii_tx_ctl signal are handled in a similar way. The signal conversion of the rgmii_tx module is shown in the figure below:

![Figure 15-10 Signal conversion in the rgmii_tx module](<RK_7020_FPGA.assets/p218_img1.png>){#fig-15-10 width=92%}

[]{#p219}

The gmii_tx_en data enable signal and the 8-bit gmii_txd data pass through ODDR, which converts single-edge 2-bit data into double-edge 1-bit data. The code is as follows:

```verilog
genvar i;
generate for (i=0; i<4; i=i+1)
    begin : txdata_bus
        //output double-edge sampling register (rgmii_txd)
        ODDR #(
            .DDR_CLK_EDGE  ("SAME_EDGE"),  // "OPPOSITE_EDGE" or "SAME_EDGE"
            .INIT          (1'b0),         // Initial value of Q: 1'b0 or 1'b1
            .SRTYPE        ("SYNC")        // Set/Reset type: "SYNC" or "ASYNC"
        ) ODDR_inst (
            .Q             (rgmii_txd[i]), // 1-bit DDR output
            .C             (gmii_tx_clk),  // 1-bit clock input
            .CE            (1'b1),         // 1-bit clock enable input
            .D1            (gmii_txd[i]),  // 1-bit data input (positive edge)
            .D2            (gmii_txd[4+i]),// 1-bit data input (negative edge)
            .R             (1'b0),         // 1-bit reset
            .S             (1'b0)          // 1-bit set
        );
    end
endgenerate
```

The code module above processes the input data source to form single-edge data that the FPGA can handle, while the MAC-layer packet assembly is controlled by a state machine. The code is as follows:

```verilog
//sequential logic describing the state outputs: send Ethernet data
always @(posedge clk or negedge rst_n) begin
    if(!rst_n) begin
        skip_en <= 1'b0;
        cnt <= 6'd0;
        data_cnt <= 5'd0;
        crc_en <= 1'b0;
        gmii_tx_en <= 1'b0;
        gmii_txd <= 8'd0;
        tx_done_t <= 1'b0;

        //initialise the arrays
        //preamble: 7 x 8'h55 + 1 x 8'hd5
        preamble[0] <= 8'h55;
```

[]{#p220}

```verilog
        preamble[1] <= 8'h55;
        preamble[2] <= 8'h55;
        preamble[3] <= 8'h55;
        preamble[4] <= 8'h55;
        preamble[5] <= 8'h55;
        preamble[6] <= 8'h55;
        preamble[7] <= 8'hd5;
        //Ethernet frame header
        eth_head[0] <= DES_MAC[47:40];      //destination MAC address
        eth_head[1] <= DES_MAC[39:32];
        eth_head[2] <= DES_MAC[31:24];
        eth_head[3] <= DES_MAC[23:16];
        eth_head[4] <= DES_MAC[15:8];
        eth_head[5] <= DES_MAC[7:0];
        eth_head[6] <= BOARD_MAC[47:40];    //source MAC address
        eth_head[7] <= BOARD_MAC[39:32];
        eth_head[8] <= BOARD_MAC[31:24];
        eth_head[9] <= BOARD_MAC[23:16];
        eth_head[10] <= BOARD_MAC[15:8];
        eth_head[11] <= BOARD_MAC[7:0];
        eth_head[12] <= ETH_TYPE[15:8];     //Ethernet frame type
        eth_head[13] <= ETH_TYPE[7:0];
        //ARP data
        arp_data[0] <= HD_TYPE[15:8];       //hardware type
        arp_data[1] <= HD_TYPE[7:0];
        arp_data[2] <= PROTOCOL_TYPE[15:8]; //upper-layer protocol type
        arp_data[3] <= PROTOCOL_TYPE[7:0];
        arp_data[4] <= 8'h06;               //hardware address length, 6
        arp_data[5] <= 8'h04;               //protocol address length, 4
        arp_data[6] <= 8'h00;               //OP, opcode 8'h01: ARP request 8'h02: ARP reply
        arp_data[7] <= 8'h01;
        arp_data[8] <= BOARD_MAC[47:40];    //sender (source) MAC address
        arp_data[9] <= BOARD_MAC[39:32];
        arp_data[10] <= BOARD_MAC[31:24];
        arp_data[11] <= BOARD_MAC[23:16];
        arp_data[12] <= BOARD_MAC[15:8];
        arp_data[13] <= BOARD_MAC[7:0];
        arp_data[14] <= BOARD_IP[31:24];    //sender (source) IP address
        arp_data[15] <= BOARD_IP[23:16];
        arp_data[16] <= BOARD_IP[15:8];
        arp_data[17] <= BOARD_IP[7:0];
        arp_data[18] <= DES_MAC[47:40];     //target (destination) MAC address
        arp_data[19] <= DES_MAC[39:32];
```

[]{#p221}

```verilog
        arp_data[20] <= DES_MAC[31:24];
        arp_data[21] <= DES_MAC[23:16];
        arp_data[22] <= DES_MAC[15:8];
        arp_data[23] <= DES_MAC[7:0];
        arp_data[24] <= DES_IP[31:24];      //target (destination) IP address
        arp_data[25] <= DES_IP[23:16];
        arp_data[26] <= DES_IP[15:8];
        arp_data[27] <= DES_IP[7:0];
    end
```

The code above holds the initial values of the MAC side when the FPGA sends data. On every clock an 8-bit value is output; the data is organised in bytes and follows the MAC-layer data frame structure.

The data of the receive module is consistent with that of the transmit module; it is not analysed here to save space in the document, and interested readers can work through the code themselves.

### 15.4.2 ARP Module {#ch15-s4-2}

Before designing the ARP module, first look at what the ARP protocol is and what it is for. The ARP protocol is briefly introduced below:

The basic function of the ARP protocol is to look up the MAC address of the destination device from its IP address, so that communication can proceed smoothly. In a network the MAC address identifies the network card; every network card needs, and has, exactly one MAC address. After the destination MAC address has been obtained, it is entered into the ARP cache table; this is called ARP mapping. For the next communication it can be taken directly from the ARP cache table instead of being obtained again through ARP. However, ARP cache tables usually have an expiry time, after which the address has to be obtained again through the ARP protocol.

ARP mapping means mapping IP addresses to MAC addresses; it is divided into static mapping and dynamic mapping.

Static mapping means creating an ARP table by hand that associates IP addresses with MAC addresses. After manual binding, the source host can look up the MAC address belonging to an IP address directly in the ARP table before communicating. This approach has limitations, however, because MAC addresses can change, for example:

A machine may have its NIC (network adapter) replaced, which gives it a new physical address;

In some local area networks the physical address of a computer changes every time it is powered on;

A mobile computer can move from one physical network to another, which changes its physical address.

To avoid these problems the ARP table must be maintained and updated regularly, which is troublesome and affects network performance.

Dynamic mapping means using a protocol to obtain the corresponding physical address. The word "dynamic" is used because the process is completed automatically, and the users of ordinary applications or the system administrators need not be concerned with it. Two protocols have been designed to implement dynamic mapping, ARP and RARP (Reverse Address Resolution Protocol), as shown in the figure below:

![Figure 15-11 Address resolution protocols: ARP and RARP](<RK_7020_FPGA.assets/p221_img1.png>){#fig-15-11 width=40%}

[]{#p222}

ARP maps an IP address to a physical address, and RARP maps a physical address to an IP address. RARP is used by systems without a disk drive (usually diskless workstations or X terminals); such applications are rare and are not discussed in this chapter.

The ARP protocol is divided into ARP requests and ARP replies. The message with which the source host queries the destination MAC address is called an ARP request; the message with which the destination host responds to the source host, containing its own MAC address, is called an ARP reply.

When a host needs to find the physical address of another host in the network, it can send an ARP request message. This message contains the MAC address and IP address of the sender and the IP address of the receiver. Because the sender does not know the physical address of the receiver, this query packet is broadcast at the network layer (sic: the ARP broadcast is a data-link-layer (Ethernet) broadcast), i.e. in an ARP request the receiver physical address sent is the broadcast address, written as 48'hff_ff_ff_ff_ff_ff. An ARP request is illustrated in the figure below:

![Figure 15-12 ARP request](<RK_7020_FPGA.assets/p222_img1.jpg>){#fig-15-12 width=80%}

In the figure above, host A starts an ARP request. Because the destination MAC address sent is the broadcast address, all hosts in the local network receive and process this ARP request message and then verify it, checking whether the receiver IP address is their own address. If it is, they return an ARP reply message; if not, they do not respond.

Only the host whose verification succeeds returns an ARP reply message; this reply message contains the IP address and the physical address of the receiver. An ARP reply is illustrated in the figure below:

![Figure 15-13 ARP reply](<RK_7020_FPGA.assets/p222_img2.jpg>){#fig-15-13 width=60%}

Host B uses the requester's physical address from the received ARP request message to send the reply directly to host A as a unicast. Host A extracts the destination MAC address from the received ARP reply message and enters the destination MAC address and destination IP address into its ARP cache table. When it communicates with host A again (sic: host B), it can take the address directly from the ARP cache table without starting a new ARP request. Note that the entries in the ARP cache table have an expiry time (usually 20 minutes); after it expires, a new ARP request has to be started to obtain the destination MAC address.

The ARP protocol is on the same layer as the IP protocol; that is, both the ARP transmission format and the IP-layer transmission are upper-layer protocols of MAC. The ARP packet format is as follows:

[]{#p223}

![Figure 15-14 ARP data frame format](<RK_7020_FPGA.assets/p223_img1.png>){#fig-15-14 width=92%}

The ARP top-level module implements the whole Ethernet frame format and the ARP protocol functions. It consists roughly of the ARP receive module (arp_rx), the ARP transmit module (arp_tx) and the CRC check module (crc32_d8).

The code below is the state that sends the ARP data. As described earlier, the data part of the Ethernet frame format is at least 46 bytes, while the ARP data is only 28 bytes, so after the ARP data has been sent another 18 bytes are sent; the padding data is 0.

```verilog
st_arp_data : begin                          //send ARP data
    crc_en <= 1'b1;
    gmii_tx_en <= 1'b1;
    //send at least 46 bytes
    if (cnt == MIN_DATA_NUM - 1'b1) begin
        skip_en <= 1'b1;
        cnt <= 1'b0;
        data_cnt <= 1'b0;
    end
    else
        cnt <= cnt + 1'b1;
    if(data_cnt <= 6'd27) begin
        data_cnt <= data_cnt + 1'b1;
        gmii_txd <= arp_data[data_cnt];
    end
    else
        gmii_txd <= 8'd0;                    //Padding, fill with 0
end
```

The code below is the part that sends the CRC. The CRC of the transmit module is computed by the crc32_d8 module; the transmit module swaps the high and low bits of every 4 bits (sic: the code reverses the bit order within each byte) of the input CRC result, inverts each bit and sends it out. The CRC calculation is explained later.

```verilog
st_crc      : begin                          //send the CRC value
    gmii_tx_en <= 1'b1;
    cnt <= cnt + 1'b1;
    if(cnt == 6'd0)
        gmii_txd <= {~crc_next[0], ~crc_next[1], ~crc_next[2],~crc_next[3],
                     ~crc_next[4], ~crc_next[5], ~crc_next[6],~crc_next[7]};
```

[]{#p224}

```verilog
    else if(cnt == 6'd1)
        gmii_txd <= {~crc_data[16], ~crc_data[17], ~crc_data[18],
                     ~crc_data[19], ~crc_data[20], ~crc_data[21],
                     ~crc_data[22],~crc_data[23]};
    else if(cnt == 6'd2) begin
        gmii_txd <= {~crc_data[8], ~crc_data[9], ~crc_data[10],
                     ~crc_data[11],~crc_data[12], ~crc_data[13],
                     ~crc_data[14],~crc_data[15]};

    end
    else if(cnt == 6'd3) begin
        gmii_txd <= {~crc_data[0], ~crc_data[1], ~crc_data[2],~crc_data[3],
                     ~crc_data[4], ~crc_data[5], ~crc_data[6],~crc_data[7]};
        tx_done_t <= 1'b1;
        skip_en <= 1'b1;
        cnt <= 1'b0;
    end
    else;
end
default :;
```

ARP receive module (arp_rx): the ARP receive module parses the Ethernet data, checks whether the destination MAC address and destination IP address are those of the development board, and then extracts the data according to the ARP protocol. When a correct ARP packet has been parsed, the arp_rx_done signal is pulled high for one clock cycle. arp_rx_type indicates the type of the ARP packet: 0 means an ARP request packet was received, 1 means an ARP reply packet was received. src_mac and src_ip are the parsed MAC address and IP address of the peer device.

The receive module uses a three-segment state machine to parse the Ethernet packet. The figure above (sic: no state diagram is shown) gives a fairly intuitive view of the function of each state and of the condition for jumping to the next state. One point to note here is that on errors in an intermediate state, such as a preamble error, a MAC address error or an IP address error, the state machine jumps to the st_rx_end state and not to the st_idle state. Because when an intermediate state detects a data error, the reception of the single packet is not yet finished; jumping to st_idle at that moment would wrongly parse valid data as a preamble, so the state jumps to st_rx_end. Only when the gmii_rx_dv signal is 0 is the reception of the single packet finished, so the condition for st_rx_end to jump to st_idle is eth_rxdv=0 (sic: gmii_rx_dv in the code below), ready to receive the next packet. Because the code is long, only the receive-ARP-data state and the receive-end state of the third segment of the state machine are shown. The code is as follows:

```verilog
st_arp_data : begin
    if(gmii_rx_dv) begin
        cnt <= cnt + 5'd1;
        if(cnt == 5'd6)
            op_data[15:8] <= gmii_rxd;           //opcode
        else if(cnt == 5'd7)
            op_data[7:0] <= gmii_rxd;
        else if(cnt >= 5'd8 && cnt < 5'd14)      //source MAC address
```

[]{#p225}

```verilog
            src_mac_t <= {src_mac_t[39:0],gmii_rxd};
        else if(cnt >= 5'd14 && cnt < 5'd18)     //source IP address
            src_ip_t<= {src_ip_t[23:0],gmii_rxd};
        else if(cnt >= 5'd24 && cnt < 5'd28)     //target IP address
            des_ip_t <= {des_ip_t[23:0],gmii_rxd};
        else if(cnt == 5'd28) begin
            cnt <= 5'd0;
            if(des_ip_t == BOARD_IP) begin       // Check destination IP and opcode
                if((op_data == 16'd1) || (op_data == 16'd2)) begin
                    skip_en <= 1'b1;
                    arp_rx_done <= 1'b1;
                    src_mac <= src_mac_t;
                    src_ip <= src_ip_t;
                    src_mac_t <= 48'd0;
                    src_ip_t <= 32'd0;
                    des_mac_t <= 48'd0;
                    des_ip_t <= 32'd0;
                    if(op_data == 16'd1)
                        arp_rx_type <= 1'b0;     //ARP request
                    else
                        arp_rx_type <= 1'b1;     //ARP reply
                end
                else
                    error_en <= 1'b1;
            end
            else
                error_en <= 1'b1;
        end
        else;
    end
end
st_rx_end : begin
    cnt <= 5'd0;
    //reception of one packet finished
    if(gmii_rx_dv == 1'b0 && skip_en == 1'b0)
        skip_en <= 1'b1;
    else;
end
default : ;
```

The st_arp_data state parses the data according to the ARP protocol. The code checks whether the destination IP address and the OP opcode are correct; if not, the packet is discarded. Then arp_rx_type (the type of the received ARP packet) is assigned from the opcode: when an ARP request packet is received, arp_rx_type is 0; when an ARP reply packet is received, arp_rx_type is 1.

[]{#p226}

### 15.4.3 UDP Module {#ch15-s4-3}

UDP receive module (udp_rx): the UDP receive module is fairly simple, because it neither checks the IP header of the data nor performs a CRC (cyclic redundancy check); it only needs to check whether the destination MAC address matches the development board MAC address and whether the destination IP address matches the development board IP address. The receive module parses in this order: preamble + start frame delimiter → Ethernet frame header → IP header → UDP header → UDP data (payload) → end of reception.

The receive module uses a three-segment state machine to parse the Ethernet packet. The figure above (sic: no state diagram is shown) gives a fairly intuitive view of the function of each state and of the condition for jumping to the next state. One point to note here is that on errors in an intermediate state, such as a preamble error, a MAC address error, a protocol type error, a not-UDP error or an IP address error, the state machine jumps to the st_rx_end state and not to the st_idle state. Because when an intermediate state detects a data error, the reception of the single packet is not yet finished; jumping to st_idle at that moment would wrongly parse valid data as a preamble, so the state jumps to st_rx_end. Only when the eth_rxdv signal is 0 is the reception of the single packet finished, so the condition for st_rx_end to jump to st_idle is eth_rxdv=0, ready to receive the next packet. Because the code is long, only the receive-data state and the receive-end state of the third segment of the state machine are shown (sic: the listing below is the second, next-state segment). The code is as follows:

```verilog
st_rx_data : begin                                  //receive payload data
    if(skip_en)
        next_state = st_rx_end;
    else
        next_state = st_rx_data;
end
st_rx_end : begin                                   //reception finished
    if(skip_en)
        next_state = st_idle;
    else
        next_state = st_rx_end;
end
default : next_state = st_idle;
```

The st_rx_data state receives the UDP payload; line 230 of the program passes the received data to rec_data. After the payload has been received, rec_pkt_done (payload of one packet received) is pulled high, as shown in line 236 of the program.

UDP transmit module (udp_tx): the UDP transmit module is similar to the receive module, but it additionally calculates the IP header checksum and the CRC. The CRC is not calculated in the transmit module but in the CRC check module (crc32_d8). The transmit module sends in this order: preamble + start frame delimiter → Ethernet frame header → IP header → UDP header → UDP data (payload) → CRC.

Among the output signals, tx_done is the Ethernet transmit-done signal: when a packet has been sent and the CRC is finished, tx_done goes high for one clock cycle, indicating that the UDP transmission is complete. gmii_tx_en is the GMII output data valid signal and gmii_txd the GMII output data: when gmii_tx_en goes high, GMII starts sending data, and when gmii_tx_en goes low the data transmission is complete. crc_en is the CRC calculation enable signal: crc_en goes high when the CRC calculation starts and goes low when it is finished. crc_clr is the CRC data reset signal: it goes high for one clock cycle after a UDP transmission is complete, clearing the CRC data.

[]{#p227}

```verilog
//send data
always @(posedge clk or negedge rst_n) begin
    if(!rst_n) begin
        skip_en <= 1'b0;
        cnt <= 5'd0;
        check_buffer <= 32'd0;
        ip_head[1][31:16] <= 16'd0;
        tx_bit_sel <= 2'b0;
        crc_en <= 1'b0;
        gmii_tx_en <= 1'b0;
        gmii_txd <= 8'd0;
        tx_req <= 1'b0;
        tx_done_t <= 1'b0;
        data_cnt <= 16'd0;
        real_add_cnt <= 5'd0;
        //initialise the arrays
        //preamble: 7 x 8'h55 + 1 x 8'hd5
        preamble[0] <= 8'h55;
        preamble[1] <= 8'h55;
        preamble[2] <= 8'h55;
        preamble[3] <= 8'h55;
        preamble[4] <= 8'h55;
        preamble[5] <= 8'h55;
        preamble[6] <= 8'h55;
        preamble[7] <= 8'hd5;
        //destination MAC address
        eth_head[0] <= DES_MAC[47:40];
        eth_head[1] <= DES_MAC[39:32];
        eth_head[2] <= DES_MAC[31:24];
        eth_head[3] <= DES_MAC[23:16];
        eth_head[4] <= DES_MAC[15:8];
        eth_head[5] <= DES_MAC[7:0];
        //source MAC address
        eth_head[6] <= BOARD_MAC[47:40];
        eth_head[7] <= BOARD_MAC[39:32];
        eth_head[8] <= BOARD_MAC[31:24];
        eth_head[9] <= BOARD_MAC[23:16];
        eth_head[10] <= BOARD_MAC[15:8];
        eth_head[11] <= BOARD_MAC[7:0];
        //Ethernet type
        eth_head[12] <= ETH_TYPE[15:8];
        eth_head[13] <= ETH_TYPE[7:0];
```

[]{#p228}

The code below is the initial state: according to the input transmit type, destination MAC address and IP address, it updates the values in the arrays.

```verilog
st_idle     : begin
    if(trig_tx_en) begin
        skip_en <= 1'b1;
        //version: 4  header length: 5 (unit: 32 bit, 20 bytes/4 = 5)
        ip_head[0] <= {8'h45,8'h00,total_num};
        //16-bit identification, incremented by 1 on every transmission
        ip_head[1][31:16] <= ip_head[1][31:16] + 1'b1;
        //bit[15:13]: 010 means do not fragment
        ip_head[1][15:0] <= 16'h4000;
        //protocol: 17 (UDP)
        ip_head[2] <= {8'h40,8'd17,16'h0};
        //source IP address
        ip_head[3] <= BOARD_IP;
        //destination IP address
        if(des_ip != 32'd0)
            ip_head[4] <= des_ip;
        else
            ip_head[4] <= DES_IP;
            //16-bit source port: 1234  16-bit destination port: 1234
            ip_head[5] <= {16'd1234,16'd1234};
            //16-bit UDP length, 16-bit UDP checksum
            ip_head[6] <= {udp_num,16'h0000};
            //update the MAC address
        if(des_mac != 48'b0) begin
            //destination MAC address
            eth_head[0] <= des_mac[47:40];
            eth_head[1] <= des_mac[39:32];
            eth_head[2] <= des_mac[31:24];
            eth_head[3] <= des_mac[23:16];
            eth_head[4] <= des_mac[15:8];
            eth_head[5] <= des_mac[7:0];
        end
```

The code below is the data-sending part:

```verilog
st_tx_data  : begin                           //send data
    crc_en <= 1'b1;
    gmii_tx_en <= 1'b1;
    gmii_txd <= tx_data;
    tx_bit_sel <= tx_bit_sel + 3'd1;
    if(data_cnt < tx_data_num - 16'd1)
        data_cnt <= data_cnt + 16'd1;
```

[]{#p229}

```verilog
    else if(data_cnt == tx_data_num - 16'd1)begin
        //if fewer than 18 bytes of valid data are sent, append padding after them
        //the padding value is the last valid data byte sent
        if(data_cnt + real_add_cnt < real_tx_data_num - 16'd1)
            real_add_cnt <= real_add_cnt + 5'd1;
        else begin
            skip_en <= 1'b1;
            data_cnt <= 16'd0;
            real_add_cnt <= 5'd0;
            tx_bit_sel <= 3'd0;
        end
    end
    else ;

    if(data_cnt == tx_data_num - 16'd2)
        tx_req <= 1'b0;
    else ;

end
```

### 15.4.4 TOP Module {#ch15-s4-4}

The TOP level mainly instantiates the individual modules. The most important part is the generation of two IP cores: one is a PLL that generates a 200 MHz clock, which serves as the reference clock of the IDELAY module, and the other is an asynchronous FIFO, which handles the clock-domain crossing between the receive module and the transmit module.

The PLL module settings are shown in the figure below:

[]{#p230}

![Figure 15-15 PLL IP core settings](<RK_7020_FPGA.assets/p230_img1.png>){#fig-15-15 width=92%}

![Figure 15-16 Asynchronous FIFO IP core settings](<RK_7020_FPGA.assets/p230_img2.png>){#fig-15-16 width=92%}

Here the depth of the FIFO is set to 2048. The maximum length of one Ethernet frame sent or received by the UDP protocol stack is 1472 bytes, so 2048 is fully sufficient.

## 15.5 Protocol Stack Module Simulation {#ch15-s5}

Because the protocol stack consists of many modules, each module of the stack has to be simulated separately.

### 15.5.1 ARP Simulation and Verification {#ch15-s5-1}

Based on the introduction of the ARP module, the ARP simulation code is written by instantiating the top-level ARP module and driving its input signals with stimuli. Note that, to show the ARP receive and transmit code going from a request to a reply, the simulation code sets the IP address of the development board equal to the destination IP address.

The ARP listing includes the signal declarations and assignments between `DES_IP` and `initial` from `13_UDP_STACK/Simulation/TB_SIM_ARP.v` in `RK_XC7Z020_FPGA_DEMO.zip`. The original PDF omits these lines.

```verilog

//parameter  define
```

[]{#p231}

```verilog
parameter  T = 8;                       //clock period is 8 ns
parameter  OP_CYCLE = 100;              //operation period

//development board MAC address 00-11-22-33-44-55
parameter  BOARD_MAC = 48'h00_11_22_33_44_55;
//actual development board IP address 192.168.1.10
// Use the destination IP as the board IP to simulate a reply.
parameter  BOARD_IP  = {8'd192,8'd168,8'd1,8'd102};
//destination MAC address ff_ff_ff_ff_ff_ff
parameter  DES_MAC   = 48'hff_ff_ff_ff_ff_ff;
//destination IP address 192.168.1.102
parameter  DES_IP    = {8'd192,8'd168,8'd1,8'd102};

//reg define
reg           gmii_clk;    //clock signal
reg           sys_rst_n;   //reset signal
reg           arp_tx_en  ; //ARP transmit enable signal
reg           arp_tx_type; //ARP transmit type 0: request  1: reply
reg   [3:0]   flow_cnt   ;
reg   [13:0]  delay_cnt  ;

//wire define
wire          gmii_rx_clk; //GMII receive clock
wire          gmii_rx_dv ; //GMII receive data valid signal
wire  [7:0]   gmii_rxd   ; //GMII receive data
wire          gmii_tx_clk; //GMII transmit clock
wire          gmii_tx_en ; //GMII transmit data enable signal
wire  [7:0]   gmii_txd   ; //GMII transmit data
wire          arp_rx_done; //ARP receive done signal
wire          arp_rx_type; //ARP receive type 0: request  1: reply
wire  [47:0]  src_mac    ; //received source MAC address
wire  [31:0]  src_ip     ; //received source IP address
wire  [47:0]  des_mac    ; //destination MAC address to send to
wire  [31:0]  des_ip     ; //destination IP address to send to
wire          tx_done    ; //Ethernet transmit done signal

assign gmii_rx_clk = gmii_clk   ;
assign gmii_tx_clk = gmii_clk   ;
assign gmii_rx_dv  = gmii_tx_en ;
assign gmii_rxd    = gmii_txd   ;
assign des_mac = src_mac;
assign des_ip = src_ip;

//give the input signals initial values
initial begin
    gmii_clk           = 1'b0;
    sys_rst_n          = 1'b0;     //reset
    #(T+1)  sys_rst_n  = 1'b1;     //drive the reset signal high at (T+1) ns
end

//125 MHz clock, period = 1/125 MHz = 8 ns, so the level toggles every 4 ns
always #(T/2) gmii_clk = ~gmii_clk;
always @(posedge gmii_clk or negedge sys_rst_n) begin
    if(!sys_rst_n) begin
        arp_tx_en <= 1'b0;
        arp_tx_type <= 1'b0;
        delay_cnt <= 1'b0;
        flow_cnt <= 1'b0;
    end
    else begin
        case(flow_cnt)
            'd0 : flow_cnt <= flow_cnt + 1'b1;
            'd1 : begin
                arp_tx_en <= 1'b1;
                arp_tx_type <= 1'b0;  //send ARP request
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd2 : begin
                arp_tx_en <= 1'b0;
                flow_cnt <= flow_cnt + 1'b1;
            end
```

[]{#p232}

```verilog
            'd3 : begin
                if(tx_done)
                    flow_cnt <= flow_cnt + 1'b1;
            end
            'd4 : begin
                delay_cnt <= delay_cnt + 1'b1;
                if(delay_cnt == OP_CYCLE - 1'b1)
                    flow_cnt <= flow_cnt + 1'b1;
            end
            'd5 : begin
                arp_tx_en <= 1'b1;
                arp_tx_type <= 1'b1;  //send ARP reply
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd6 : begin
                arp_tx_en <= 1'b0;
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd7 : begin
                if(tx_done)
                    flow_cnt <= flow_cnt + 1'b1;
            end
            default:;
        endcase
    end
end

//ARP communication
arp
   #(
    .BOARD_MAC     (BOARD_MAC),      //parameter instantiation
    .BOARD_IP      (BOARD_IP ),
    .DES_MAC       (DES_MAC  ),
    .DES_IP        (DES_IP   )
    )
   u_arp(
    .rst_n         (sys_rst_n  ),

    .gmii_rx_clk   (gmii_rx_clk),
    .gmii_rx_dv    (gmii_rx_dv ),
    .gmii_rxd      (gmii_rxd   ),
    .gmii_tx_clk   (gmii_tx_clk),
```

[]{#p233}

```verilog
    .gmii_tx_en    (gmii_tx_en ),
    .gmii_txd      (gmii_txd   ),

    .arp_rx_done   (arp_rx_done),
    .arp_rx_type   (arp_rx_type),
    .src_mac       (src_mac    ),
    .src_ip        (src_ip     ),
    .arp_tx_en     (arp_tx_en  ),
    .arp_tx_type   (arp_tx_type),
    .des_mac       (des_mac    ),
    .des_ip        (des_ip     ),
    .tx_done       (tx_done    )
    );

```

The simulation waveforms of the ARP module are as follows:

![Figure 15-17 Data waveform of the ARP simulation module](<RK_7020_FPGA.assets/p233_img1.png>){#fig-15-17 width=92%}

The overall simulation waveform shows that flow_cnt counts from 0 to 8, i.e. one complete ARP data transmission takes place.

![Figure 15-18 Simulation waveform of sending an ARP request](<RK_7020_FPGA.assets/p233_img2.png>){#fig-15-18 width=92%}

When flow_cnt equals 1, arp_tx_en (ARP transmit enable signal) is pulled high for one cycle while arp_tx_type (ARP transmit type) stays low, so ARP enters the send-request state.

[]{#p234}

![Figure 15-19 Simulation waveform of sending an ARP reply](<RK_7020_FPGA.assets/p234_img1.png>){#fig-15-19 width=92%}

When flow_cnt equals 5, arp_tx_en (ARP transmit enable signal) is pulled high for one cycle and arp_tx_type (ARP transmit type) is pulled high, so ARP enters the send-reply state.

![Figure 15-20 Simulation waveform of the transmit-done signal](<RK_7020_FPGA.assets/p234_img2.png>){#fig-15-20 width=92%}

When the transmission has finished, the tx_done signal is pulled high for one clock cycle, indicating that one complete ARP transmission sequence has been completed.

### 15.5.2 UDP Simulation and Verification {#ch15-s5-2}

Instantiate the top-level UDP module and drive its inputs. To exercise the receive path, set the board and destination IP addresses to the same value, as in the ARP simulation. The original refers to an ICMP simulation here, but this chapter provides no such example.

The UDP listing includes the declarations and assignments between `DES_IP` and `initial` from `13_UDP_STACK/Simulation/TB_SIM_UDP.v` in the same archive. The original PDF omits these lines. Both `BOARD_IP` and `DES_IP` are 192.168.1.10. The original comment for `DES_IP` gives 192.168.1.102.

The UDP module simulation code is as follows:

```verilog
module TB_SIM_UDP();

//parameter  define
parameter  T = 8;                       //clock period is 8 ns
parameter  OP_CYCLE = 100;              //operation period (interval between transmissions)

//development board MAC address 00-11-22-33-44-55
parameter  BOARD_MAC = 48'h00_11_22_33_44_55;
//development board IP address 192.168.1.10
parameter  BOARD_IP  = {8'd192,8'd168,8'd1,8'd10};
```

[]{#p235}

```verilog
//destination MAC address ff_ff_ff_ff_ff_ff
parameter  DES_MAC   = 48'hff_ff_ff_ff_ff_ff;
//destination IP address 192.168.1.102
parameter  DES_IP    = {8'd192,8'd168,8'd1,8'd10};

//reg define
reg           gmii_clk;    //clock signal
reg           sys_rst_n;   //reset signal

reg           tx_start_en;
reg   [7 :0]  tx_data    ;
reg   [15:0]  tx_byte_num;
reg   [47:0]  des_mac    ;
reg   [31:0]  des_ip     ;

reg   [3:0]   flow_cnt   ;
reg   [13:0]  delay_cnt  ;

wire          gmii_rx_clk; //GMII receive clock
wire          gmii_rx_dv ; //GMII receive data valid signal
wire  [7:0]   gmii_rxd   ; //GMII receive data
wire          gmii_tx_clk; //GMII transmit clock
wire          gmii_tx_en ; //GMII transmit data enable signal
wire  [7:0]   gmii_txd   ; //GMII transmit data

wire          tx_done    ;
wire          tx_req     ;
assign gmii_rx_clk = gmii_clk   ;
assign gmii_tx_clk = gmii_clk   ;
assign gmii_rx_dv  = gmii_tx_en ;
assign gmii_rxd    = gmii_txd   ;

//give the input signals initial values
initial begin
    gmii_clk           = 1'b0;
    sys_rst_n          = 1'b0;     //reset
    #(T+1)  sys_rst_n  = 1'b1;     //drive the reset signal high at (T+1) ns
end

//125 MHz clock, period = 1/125 MHz = 8 ns, so the level toggles every 4 ns
always #(T/2) gmii_clk = ~gmii_clk;

always @(posedge gmii_clk or negedge sys_rst_n) begin
    if(!sys_rst_n) begin
        tx_start_en <= 1'b0;
        tx_data <= 8'h00;
        tx_byte_num <= 1'b0;
        des_mac <= 1'b0;
        des_ip <= 1'b0;
        delay_cnt <= 1'b0;
        flow_cnt <= 1'b0;
    end
    else begin
        case(flow_cnt)
            'd0 : flow_cnt <= flow_cnt + 1'b1;
            'd1 : begin
                tx_start_en <= 1'b1;  //drive the start-transmit enable signal high
                tx_byte_num <= 16'd10;//set the number of bytes to send
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd2 : begin
                tx_start_en <= 1'b0;
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd3 : begin
                if(tx_req)
                    tx_data <= tx_data + 8'h11;
                if(tx_done) begin
```

[]{#p236}

```verilog
                    flow_cnt <= flow_cnt + 1'b1;
                    tx_data <= 8'h00;
                end
            end
            'd4 : begin
                delay_cnt <= delay_cnt + 1'b1;
                if(delay_cnt == OP_CYCLE - 1'b1)
                    flow_cnt <= flow_cnt + 1'b1;
            end
            'd5 : begin
                tx_start_en <= 1'b1;  //drive the start-transmit enable signal high
                tx_byte_num <= 16'd30;//set the number of bytes to send
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd6 : begin
                tx_start_en <= 1'b0;
                flow_cnt <= flow_cnt + 1'b1;
            end
            'd7 : begin
                if(tx_req)
                    tx_data <= tx_data + 8'h11;
                if(tx_done) begin
                    flow_cnt <= flow_cnt + 1'b1;
                    tx_data <= 8'h00;
                end
            end
            default:;
        endcase
    end
end
//instantiate the UDP module
udp
   #(
    .BOARD_MAC     (BOARD_MAC),      //parameter instantiation
    .BOARD_IP      (BOARD_IP ),
    .DES_MAC       (DES_MAC  ),
    .DES_IP        (DES_IP   )
    )
   u_udp(
    .rst_n         (sys_rst_n   ),
```

[]{#p237}

```verilog
    .gmii_rx_clk   (gmii_rx_clk ),
    .gmii_rx_dv    (gmii_rx_dv  ),
    .gmii_rxd      (gmii_rxd    ),
    .gmii_tx_clk   (gmii_tx_clk ),
    .gmii_tx_en    (gmii_tx_en),
    .gmii_txd      (gmii_txd),

    .rec_pkt_done  (),
    .rec_en        (),
    .rec_data      (),
    .rec_byte_num  (),
    .tx_start_en   (tx_start_en),
    .tx_data       (tx_data    ),
    .tx_byte_num   (tx_byte_num),
    .des_mac       (des_mac    ),
    .des_ip        (des_ip     ),
    .tx_done       (tx_done    ),
    .tx_req        (tx_req)
    );

```

The simulation waveforms of the UDP module are as follows:

![Figure 15-21 Data waveform of the UDP simulation module](<RK_7020_FPGA.assets/p237_img1.png>){#fig-15-21 width=92%}

The overall simulation waveform shows that flow_cnt counts from 0 to 8, i.e. two complete UDP data transmissions take place: the first sends 10 bytes and the second sends 30 bytes. When a transmission has finished, the tx_done signal is pulled high for one clock cycle to indicate that the transmission is complete.

[]{#p238}

## 15.6 Adding an Integrated Logic Analyzer {#ch15-s6}

1.  In the UDP protocol stack, the main way to check whether the data is correct is to capture the transmitted and received frames. One could add the logic-analyzer signals directly at the output ports, but the FPGA cannot capture double-edge (DDR) data, so the data can only be captured on the GMII signals. The Debug signals added are as follows:

    ![Figure 15-22 Debug of the UDP transmit and receive data](<RK_7020_FPGA.assets/p238_img1.png>){#fig-15-22 width=92%}

2.  After the Debug signals have been added, the current project is synthesized and the depth of the signals to be captured is set.

    ![Figure 15-23 Setting the depth of the Debug signals](<RK_7020_FPGA.assets/p238_img2.png>){#fig-15-23 width=92%}

3.  Check whether it has been written into the constraints file:

    ![Figure 15-24 Debug information written into the constraints file](<RK_7020_FPGA.assets/p238_img3.png>){#fig-15-24 width=92%}

[]{#p239}

The Debug signals are now added; the timing constraints can be added next.

## 15.7 Adding Timing Constraints {#ch15-s7}

1.  After synthesis completes, open the timing constraints: click the "Edit Timing Constraints" button and Vivado opens the "Timing Constraints" view. Click the "+" button in this view to add a clock constraint, as shown in the figure below:

    ![Figure 15-25 Adding the primary clock timing constraint](<RK_7020_FPGA.assets/p239_img1.png>){#fig-15-25 width=92%}

2.  After clicking "+", fill in the information of the clock to be constrained in the "Create Clock" dialog that pops up, as shown in the figure below:

    ![Figure 15-26 Constraining the primary clock](<RK_7020_FPGA.assets/p239_img2.png>){#fig-15-26 width=59%}

3.  After the primary clock has been constrained, the input RXC clock must be constrained in the same way as the primary clock. After clicking 2 in [Figure 15-26](#fig-15-26), the flow shown in Figure 15-27 appears:

    ![Figure 15-27 Constraining the Ethernet input RXC clock](<RK_7020_FPGA.assets/p239_img3.png>){#fig-15-27 width=59%}

4.  After saving, check whether the clock constraints have been written into the constraints file, as shown in the figure below:

    []{#p240}

    ![Figure 15-28 Clock constraints written](<RK_7020_FPGA.assets/p240_img1.png>){#fig-15-28 width=92%}

The constraints file shows that the current clock constraints have been written into it. The next step is to constrain the pins.

## 15.8 Adding Pin Constraints {#ch15-s8}

The steps above added the timing constraints, but the pins to be used have not been constrained yet, so the pin constraints are added next.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 15-29 Opening the pin constraints](<RK_7020_FPGA.assets/p240_img2.png>){#fig-15-29 width=34%}

2.  Pin constraints, as shown in the figure below:

    ![Figure 15-30 Constraining the Ethernet pins](<RK_7020_FPGA.assets/p240_img3.png>){#fig-15-30 width=92%}

3.  After the pins have been assigned, save; after saving you can check whether the current pin constraints have been written into the constraints file, as shown in the figure below:

    []{#p241}

    ![Figure 15-31 Pin constraints written into the constraints file](<RK_7020_FPGA.assets/p241_img1.png>){#fig-15-31 width=83%}

## 15.9 Testing on the Board {#ch15-s9}

After the whole FPGA project has been constrained, the Bit file can be generated for on-board verification. After the Bit file has been generated, check whether there are any timing errors; this design has no timing errors, as shown in the figure below:

![Figure 15-32 Timing results](<RK_7020_FPGA.assets/p241_img2.png>){#fig-15-32 width=92%}

[]{#p242}

### 15.9.1 Hardware Connection and Changing the IP Address {#ch15-s9-1}

#### Hardware connection {.unnumbered .unlisted}

Connect one end of the network cable to the PL Ethernet port of the FPGA development board and the other end to the host PC. After connecting, power on the development board. The connection is shown in the figure below:

![Figure 15-33 Development board connection](<RK_7020_FPGA.assets/p242_img1.jpg>){#fig-15-33 width=92%}

After the FPGA has been powered on, you can check the speed negotiated between the RTL8211 PHY chip and the PC. Taking Windows 11 as an example, the check is done as follows:

1.  Type "Control Panel" in the Start menu and click it to open the Control Panel.

    ![Figure 15-34 Finding the Control Panel](<RK_7020_FPGA.assets/p242_img2.jpg>){#fig-15-34 width=57%}

2.  Click "Network and Internet".

    []{#p243}

    ![Figure 15-35 Clicking Network](<RK_7020_FPGA.assets/p243_img1.png>){#fig-15-35 width=60%}

3.  Click "Network and Sharing Center".

    ![Figure 15-36 Clicking Network and Sharing Center](<RK_7020_FPGA.assets/p243_img2.png>){#fig-15-36 width=78%}

4.  Click "Change adapter settings".

    ![Figure 15-37 Clicking Change adapter settings](<RK_7020_FPGA.assets/p243_img3.png>){#fig-15-37 width=86%}

5.  Double-click the detected network adapter to open its options, as shown in the figure below:

    ![Figure 15-38 Clicking Ethernet](<RK_7020_FPGA.assets/p243_img4.png>){#fig-15-38 width=79%}

6.  As shown in the red box in the figure below, the negotiated speed is 1 Gbps.

    []{#p244}

    ![Figure 15-39 Ethernet negotiated speed](<RK_7020_FPGA.assets/p244_img1.png>){#fig-15-39 width=48%}

7.  Change the PC's IP address according to the IP address used in the design: the destination IP written in the code is 192.168.1.102, so the host PC's IP must be changed to 192.168.1.102. Click "Properties" in the figure below to change it.

    ![Figure 15-40 Clicking Properties](<RK_7020_FPGA.assets/p244_img2.png>){#fig-15-40 width=44%}

8.  Double-click "Internet Protocol Version 4".

    []{#p245}

    ![Figure 15-41 Double-clicking Internet Protocol Version 4](<RK_7020_FPGA.assets/p245_img1.png>){#fig-15-41 width=48%}

9.  Change the IP address; the subnet mask can stay at its default.

    ![Figure 15-42 Changing the IP](<RK_7020_FPGA.assets/p245_img2.png>){#fig-15-42 width=45%}

[]{#p246}

### 15.9.2 ICMP Verification {#ch15-s9-2}

1.  After the bit file has been downloaded, open "Start" and search for CMD to open the Control Panel (sic: this opens the Command Prompt), as shown in the figure below:

    ![Figure 15-43 Searching for CMD](<RK_7020_FPGA.assets/p246_img1.png>){#fig-15-43 width=59%}

2.  Open CMD and run the ping command: enter the command "ping 192.168.1.10". If the information shown in the figure below is printed, the PC has pinged the development board successfully.

    ![Figure 15-44 Output of the ping command](<RK_7020_FPGA.assets/p246_img2.png>){#fig-15-44 width=88%}

    The figure above shows that the development board replies normally: the PC pinged the development board successfully.

3.  In addition, before sending the pin (sic: ping) command you can open the ILA and observe whether the data received by the FPGA matches the ICMP protocol format. The data in the ILA is as follows:

    ![Figure 15-45 ILA GMII receive data](<RK_7020_FPGA.assets/p246_img3.png>){#fig-15-45 width=92%}

    The figure above shows that when the PC runs the ping command, the FPGA development board receives a message that matches the MAC-layer receive data format; the part marked with a red box in [Figure 15-45](#fig-15-45) shows that this is an ICMP request message.

    ![Figure 15-46 ILA GMII receive data (sic: the capture shows the GMII transmit data, gmii_txd)](<RK_7020_FPGA.assets/p246_img4.png>){#fig-15-46 width=92%}

    The figure above shows that when the PC runs the ping command, after receiving the message the FPGA development board replies with a message that matches the MAC-layer transmit data format; the part marked with a red box in [Figure 15-46](#fig-15-46) shows that this is an ICMP reply message.

[]{#p247}

![Figure 15-47 Wireshark Ethernet capture window](<RK_7020_FPGA.assets/p247_img1.png>){#fig-15-47 width=92%}

The figure above shows that packets sent over Ethernet by other applications have already been captured, but they are not packets sent by the development board. Now send the "ping 192.168.1.10" command again in the PC's Command Prompt window, and the data captured by Wireshark can be seen, as shown in the figure below.

![Figure 15-48 Data captured in Wireshark](<RK_7020_FPGA.assets/p247_img2.png>){#fig-15-48 width=92%}

In the figure above, row 23 is the ICMP request packet sent by the host PC, and row 24 is the ICMP reply packet returned by the development board. Click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

![Figure 15-49 Detailed data captured by Wireshark](<RK_7020_FPGA.assets/p247_img3.png>){#fig-15-49 width=87%}

The figure above shows that the protocol is ICMP, the source IP address (the development board's IP address) is 192.168.1.10 and the destination IP address (the PC's IP address) is 192.168.1.102 (sic: Figure 15-49 shows frame 23, the PC's request, with source 192.168.1.102 and destination 192.168.1.10). The lower red box in the figure above is the hexadecimal data sent by the development board (without the preamble, SFD and CRC value); the ICMP user data corresponds to the ASIC (sic: ASCII) characters "abcdefghijklmn opqrstuvwabcdefg hi".

[]{#p248}

### 15.9.3 UDP Loopback Verification {#ch15-s9-3}

Next, let us look at the UDP loopback test. Open the network debug assistant, select UDP as the protocol type, select the IP address of the local connection as the local host address (here 192.168.1.102), and enter 1234 as the local host port. When the settings are done, click the "Open" button. The settings window is shown in the figure below:

![Figure 15-50 Network debug assistant settings](<RK_7020_FPGA.assets/p248_img1.png>){#fig-15-50 width=92%}

After these settings, enter "RK-ZYNQ7020-F" in the network debug assistant and send it as ASCII; the FPGA returns the same characters. The result is shown in the figure below:

[]{#p249}

![Figure 15-51 Loopback result in the network assistant](<RK_7020_FPGA.assets/p249_img1.png>){#fig-15-51 width=92%}

Next, capture the packets of the Ethernet port with Wireshark; the window is shown in the figure below:

![Figure 15-52 Wireshark capture result](<RK_7020_FPGA.assets/p249_img2.png>){#fig-15-52 width=86%}

In the figure above, row 11 is the ARP request packet sent by the host PC, row 12 is the ARP reply packet returned by the development board, row 17 is the UDP packet sent by the host PC, and row 18 is the UDP packet returned by the development board. Double-click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

[]{#p250}

![Figure 15-53 Detailed data captured by Wireshark](<RK_7020_FPGA.assets/p250_img1.png>){#fig-15-53 width=92%}

The figure above shows that the source IP address (the PC's IP address) is 192.168.1.102 and the destination IP address (the development board's IP address) is 192.168.1.10 (sic: these addresses belong to the PC's UDP packet, not to the packet returned by the board), and that both the source and destination port numbers are 1234. The UDP user data corresponds to the ASIC (sic: ASCII) characters "RK-ZYNQ7020-F".

## 15.10 Chapter Summary {#ch15-s10}

This concludes the Ethernet UDP test. You should now have a basic understanding of UDP and how it works. Spend some time reviewing the protocol to consolidate what you have learned in this chapter.
