---
title: "RK-XCZU15EG FPGA Development Tutorial"
lang: en
---

```{=typst}
#set figure(numbering: none, gap: 0.6em)
#show figure: set block(above: 1.1em, below: 1.2em)
#show figure.caption: set text(size: 9.5pt)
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

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.07.12 | Initial release |

[]{#p3}

*Original pages 3–4 contained the table of contents. It is replaced by the generated Contents at the start of this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

# Chapter 1. The PL "Hello World": LED Experiment {#ch-1}

In this example we carry out an LED control experiment: the LEDs on the development board are toggled once per second, so that they go on, off, on, off. Once you can control LEDs, you will gradually learn to control other peripherals as well.

## 1.1 LED Hardware {#s-1-1}

Three LEDs are connected to the PL part of the 15EG core board and are controlled by the PL. The schematic shows that all three LEDs are lit by a low level. They are connected to pins AP14, AN14 and AP12 in BANK 44.

![](<RK_15EG_FPGA.assets/p5_img1.png>){width=64%}

Note: if the signal names of an FPGA bank start with PS XXX, as in the schematic below, that bank is a PS resource and its pins cannot be assigned to the PL. The PS banks of this board are Bank 500, Bank 501, Bank 502, Bank 502 (sic: evidently Bank 503), Bank 504 and Bank 505.

![](<RK_15EG_FPGA.assets/p5_img2.png>){width=30%}

[]{#p6}

## 1.2 Creating a Vivado Project {#s-1-2}

1.  Start Vivado by double-clicking its shortcut on the desktop.

    ![](<RK_15EG_FPGA.assets/p6_img1.png>){width=11%}

2.  In the Vivado development environment, click "Create New Project" to create a new project.

    ![](<RK_15EG_FPGA.assets/p6_img2.jpg>){width=92%}

3.  The New Project wizard opens. Click "Next".

    ![](<RK_15EG_FPGA.assets/p6_img3.png>){width=92%}

4.  []{#p7}In the dialog box that opens, enter the project name and the directory where the project will be stored. Here we name the project led. Note that the project path, "Project location", must not contain Chinese characters or spaces, and the path must not be too long.

    ![](<RK_15EG_FPGA.assets/p7_img1.png>){width=86%}

5.  Select "RTL Project" as the project type, then click Next.

    ![](<RK_15EG_FPGA.assets/p7_img2.png>){width=92%}

6.  []{#p8}Click Next.

    ![](<RK_15EG_FPGA.assets/p8_img1.png>){width=92%}

7.  Click Next.

    ![](<RK_15EG_FPGA.assets/p8_img2.png>){width=92%}

8.  []{#p9}Enter xczu15eg-ffvb1156-2-i in the red box in the figure below, double-click the device listed below it, then click Next.

    ![](<RK_15EG_FPGA.assets/p9_img1.png>){width=92%}

9.  When the window below appears, click Finish to complete the project creation.

    ![](<RK_15EG_FPGA.assets/p9_img2.png>){width=92%}

[]{#p10}

## 1.3 Test Program Design {#s-1-3}

### 1.3.1 Creating a Verilog File {#s-1-3-1}

1.  Add a source file. Clicking any of the places marked with red boxes in the figure below lets you create a source file.

    ![](<RK_15EG_FPGA.assets/p10_img1.png>){width=92%}

2.  Create the source file. To create a Verilog file, click item 2 in the figure below. (Note: if you need simulation, click item 3 in the figure below.) Then click Next.

    ![](<RK_15EG_FPGA.assets/p10_img2.png>){width=92%}

3.  []{#p11}After you click Next, the window below appears. Usually you click item 1 to create a Verilog file directly.

    ![](<RK_15EG_FPGA.assets/p11_img1.png>){width=92%}

4.  After you click item 1, the window below appears. Here you normally enter the name of the Verilog file and select where to save it, then click OK.

    ![](<RK_15EG_FPGA.assets/p11_img2.png>){width=67%}

5.  []{#p12}In the window below, click Finish to complete the creation of the Verilog file.

    ![](<RK_15EG_FPGA.assets/p12_img1.png>){width=77%}

### 1.3.2 Writing the LED Driver Code {#s-1-3-2}

The goal of this experiment: **the three LEDs on the core board turn on and off at 1 s intervals.**

Write "led.v". It defines a 32-bit counter `r_cnt` (sic: the code declares it as `[32:0]`, that is, 33 bits), which counts cyclically from 0 to 199999999 (1 second). When the count reaches 199999999 (1 second), the register `r_cnt` returns to 0 and the three LEDs on the core board are toggled: an LED that was off turns on, and an LED that was on turns off. Since the input clock is a 200 MHz differential clock, an IBUFDS primitive must be added to connect the differential signals. The finished code is as follows:

```verilog
module led
(
    input  wire            i_clk_200m_p    ,   //On-board differential clock input
    input  wire            i_clk_200n_n    ,   //On-board differential clock input

    input  wire            i_rst_n          ,  //Reset button, active low

    output  wire   [2:0]   o_led               //Three LEDs on the core board
);

reg         [2 :0]      ro_led         ;//Output register
reg         [32:0]      r_cnt          ;//Clock divider counter

wire                    w_clk          ;//200 MHz single-ended clock converted from differential

assign o_led  =   ro_led;

IBUFDS IBUFDS_u0
(
    .O  (w_clk          ),     //Single-ended output
    .I  (i_clk_200m_p   ),     //Differential clock, P input
    .IB (i_clk_200n_n   )      //Differential clock, N input
);

//Clock counter
always @(posedge w_clk or negedge i_rst_n) begin
    if (!i_rst_n)begin
        r_cnt <= 'd0;
    end else if (r_cnt == 'd199_999_999) begin
        r_cnt <= 'd0;
    end else begin
        r_cnt <= r_cnt + 'd1;
    end
end

//Blink the LEDs
always @(posedge w_clk or negedge i_rst_n) begin
    if (!i_rst_n)begin
        ro_led <= 'd0;
    end else if (r_cnt == 'd199_999_999) begin
        ro_led <= ~ro_led;
    end else begin
        ro_led <= ro_led;
    end
end
endmodule
```

[]{#p13}

[]{#p14}

### 1.3.3 Simulation Program Design and Simulation Results {#s-1-3-3}

After writing the code, you can use the simulator built into Vivado to output waveforms and verify that the running-light program behaves as expected. How to add a simulation file was described in [Section 1.3.1](#s-1-3-1). The simulation steps are as follows:

1.  Write the simulation file. The code is as follows:

    ```verilog
    module tb_led();

    reg clk_p;
    reg clk_n;

    initial begin
        clk_p <= 'd0;
        clk_n <= 'd1;
    end

    always begin
        clk_p = 0;
        clk_n = 1;
        #2.5;
        clk_p = 1;
        clk_n = 0;
        #2.5;
    end

    LED_TOP
    #(
        .P_LED_NUMBER  (3)
    )LED_TOP
    (
        .i_clk_200m_p         (clk_p  ),
        .i_clk_200m_n         (clk_n  ),
        .i_rst_n              (1      )
        . o_led               ()
    );
    endmodule
    ```

    *Translator's note: the listing is reproduced as in the original. A comma is missing after `.i_rst_n (1 )`, and the testbench instantiates a module `LED_TOP` with the parameter `P_LED_NUMBER` and the port `i_clk_200m_n`, whereas the module in [Section 1.3.2](#s-1-3-2) is named `led`, has no parameters and names this port `i_clk_200n_n`. Adjust the instantiation to match your design.*

2.  []{#p15}Click the button shown in the figure below to start the simulation:

    ![](<RK_15EG_FPGA.assets/p15_img1.png>){width=92%}

3.  The simulation window looks like this:

    ![](<RK_15EG_FPGA.assets/p15_img2.png>){width=92%}

4.  []{#p16}The simulation result is shown below. The LEDs toggle, which shows that the design meets the requirements.

    ![](<RK_15EG_FPGA.assets/p16_img1.png>){width=92%}

## 1.4 Synthesis and Pin Constraints {#s-1-4}

After the code is written, it normally has to be synthesized to check it for errors.

### 1.4.1 Synthesis {#s-1-4-1}

To run synthesis, click the button in the red box in the figure below and wait for Vivado to finish.

![](<RK_15EG_FPGA.assets/p16_img2.jpg>){width=92%}

When synthesis succeeds, the window below appears. Then click the item in the red box.

[]{#p17}

![](<RK_15EG_FPGA.assets/p17_img1.png>){width=49%}

### 1.4.2 Assigning Pins {#s-1-4-2}

After synthesis succeeds, click item 1 in the figure below, then item 2.

![](<RK_15EG_FPGA.assets/p17_img2.jpg>){width=92%}

After clicking item 2 in the figure above, select I/O Planning in the box in the upper right corner of the window that opens, and assign the pins as shown in the figure below.

[]{#p18}

![](<RK_15EG_FPGA.assets/p18_img1.png>){width=92%}

Then, as shown in the figure below, set the FPGA pins at item 1 and the I/O standards at item 2. The LED pins are AP14, AN14 and AP12, with the I/O standard LVCMOS33 (sic: "LVCOMS 33" in the original). The reset button pin is F16, also with the I/O standard LVCMOS33. Since the clock is differential, only the P side has to be assigned: the pin is AL8 and the I/O standard is DIFF_SSTL12 (sic: "DIFFT_SSTL 12" in the original). The resulting configuration is shown below. After assigning the pins, save the constraints.

![](<RK_15EG_FPGA.assets/p18_img2.png>){width=92%}

## 1.5 Generating the Bitstream {#s-1-5}

Once the pin configuration is saved, the bitstream has to be generated. Click the button in the red box in the figure below.

[]{#p19}

![](<RK_15EG_FPGA.assets/p19_img1.png>){width=92%}

After a long wait, the window below appears, which means that the bitstream has been generated successfully.

![](<RK_15EG_FPGA.assets/p19_img2.png>){width=60%}

## 1.6 Downloading {#s-1-6}

1.  Connect the JTAG cable to the computer and power on the development board. The connections are shown below:

    []{#p20}

    ![](<RK_15EG_FPGA.assets/p20_img1.jpg>){width=75%}

2.  []{#p21}After connecting JTAG and power, click the button shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p21_img1.png>){width=92%}

3.  The window below then appears. Click the button shown and wait for JTAG to connect.

    ![](<RK_15EG_FPGA.assets/p21_img2.jpg>){width=92%}

4.  []{#p22}Once JTAG is connected, the program can be downloaded as shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p22_img1.png>){width=92%}

5.  In most cases Vivado automatically detects the location of the bit file. After clicking the button, wait for the download dialog box to open, as shown below:

    ![](<RK_15EG_FPGA.assets/p22_img2.png>){width=92%}

6.  Finally, click Program.

## 1.7 Online Debugging {#s-1-7}

Simulation and downloading were described above. Simulation, however, does not require the program to be downloaded to the development board, and its results are rather idealized. This section describes online debugging in Vivado, which lets you observe changes of internal signals. Vivado has an embedded logic analyzer called ILA, which can be used to observe internal signals online and is very helpful for debugging. In this experiment we observe the `timer_cnt` and `led` signals. Two methods are described here. The first is to add an ILA IP core; it is somewhat less flexible. For this reason the second method, Mark Debug, is the one mainly used: it is more flexible and does not require IP cores to be added over and over.

[]{#p23}

### 1.7.1 Adding an ILA IP Core {#s-1-7-1}

1.  Click IP Catalog, search for ila in the search box and double-click the ILA IP.

    ![](<RK_15EG_FPGA.assets/p23_img1.png>){width=92%}

2.  Change the name to ila. Since two signals are to be sampled, set the number of probes to 2. Sample Data Depth is the sampling depth: the higher it is, the more signal data is captured, and the more resources are consumed.

    ![](<RK_15EG_FPGA.assets/p23_img2.png>){width=92%}

3.  On the Probe_Ports page, set the probe widths: set the width of PROBE0 to 32 for sampling `timer_cnt`, and the width of PROBE1 to 1 for sampling `led`. Click OK. Then click OK in the window that opens.

    []{#p24}

    ![](<RK_15EG_FPGA.assets/p24_img1.png>){width=92%}

4.  Then click OK in the window that opens, and click Generate in the settings.

    ![](<RK_15EG_FPGA.assets/p24_img2.png>){width=47%}

5.  []{#p25}Instantiate ila in led.v and save the file.

    ![](<RK_15EG_FPGA.assets/p25_img1.png>){width=87%}

6.  Generate the bitstream again and download the program, following the same procedure as above.

    ![](<RK_15EG_FPGA.assets/p25_img2.png>){width=92%}

7.  The online debugging window now opens and shows the signals we added.

    []{#p26}

    ![](<RK_15EG_FPGA.assets/p26_img1.png>){width=92%}

8.  Click the run button; the signal data appears.

    ![](<RK_15EG_FPGA.assets/p26_img2.png>){width=92%}

Triggered capture is also possible. In the Trigger Setup window, click "+" and select the `timer_cnt` signal.

![](<RK_15EG_FPGA.assets/p26_img3.png>){width=86%}

Change Radix to U, that is, decimal, and set Value to 199999999, the maximum count of `timer_cnt`.

![](<RK_15EG_FPGA.assets/p26_img4.png>){width=92%}

[]{#p27}

### 1.7.2 MARK DEBUG {#s-1-7-2}

[Section 1.7.1](#s-1-7-1) described online debugging by adding an ILA IP core. This section describes how to do online debugging by adding a synthesis attribute in the code, which is a more flexible method.

1.  First, mark the signals to be captured for debugging with the attribute `(* mark_debug = "true" *)`, as shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p27_img1.png>){width=71%}

2.  After marking the key signals for debugging, first click button 1 in the figure below to check the design. If there are no errors, click button 2.

    ![](<RK_15EG_FPGA.assets/p27_img2.png>){width=92%}

3.  The window below appears, where debugging is set up:

    ![](<RK_15EG_FPGA.assets/p27_img3.png>){width=80%}

4.  []{#p28}In this window, keep clicking Next until the following window appears:

    ![](<RK_15EG_FPGA.assets/p28_img1.png>){width=92%}

    Note: if clock detection fails, click the signal whose clock was not detected, right-click it, choose Select Clock and then select the clock. Be sure not to select the wrong clock: go by the detected one, otherwise timing problems are very likely. The complete procedure is shown in the figures below:

    ![](<RK_15EG_FPGA.assets/p28_img2.png>){width=92%}

    []{#p29}

    ![](<RK_15EG_FPGA.assets/p29_img1.png>){width=72%}

5.  When this is set, click OK and then Next. The following window appears:

    ![](<RK_15EG_FPGA.assets/p29_img2.png>){width=80%}

    Then click Next and wait for the setup to finish. The rest is the same as with the ILA method above: generate the bitstream, and you can then start debugging.

[]{#p30}

## 1.8 Experiment Summary {#s-1-8}

This chapter described how to develop programs on the PL side, including project creation, simulation and online debugging. The same methods apply to all the code developed in the following chapters.

[]{#p31}

# Chapter 2. PLL Experiment in Vivado {#ch-2}

Many beginners are puzzled when they see only one 200 MHz clock input on the board: why is the clock 200 MHz? What if the design has to run at 100 MHz or 150 MHz? In fact, many FPGA chips have a PLL integrated inside. Other vendors may not call it a PLL, but they provide similar functional blocks. A PLL can multiply and divide the clock frequency and so generate many other clocks. In this experiment we call the PLL IP core to learn how to use a PLL and how to use IP cores in Vivado. For the use of clocks, you can usually refer to the document "7 Series FPGAs Clocking Resources User Guide" provided by Xilinx.

*Translator's note: the XCZU15EG is an UltraScale+ device; the corresponding document is UG572, "UltraScale Architecture Clocking Resources User Guide".*

## 2.1 PLL Principle {#s-2-1}

PLL stands for phase-locked loop. It is an important resource in an FPGA. Since a complex FPGA system often needs several clock signals with different frequencies and phases, the number of PLLs in an FPGA chip is an important indicator of the chip's capability. In FPGA design, the clock system is extremely important for high-speed designs: a system clock with low jitter and low latency increases the chance of success of the design.

This experiment uses the PLL to output a square wave to the expansion header on the development board, to show you how to use a PLL in the Vivado software.

UltraScale+ FPGAs use dedicated global and regional IO and clocking resources to manage the various clock requirements of a design. The Clock Management Tiles (CMT) provide clock frequency synthesis, deskew and jitter filtering.

Each CMT contains one MMCM (mixed-mode clock manager) and one PLL. As shown in the figure below, the CMT input can be BUFR, IBUFG, BUFG, GT, BUFH or local routing (not recommended); the output must be connected to a BUFG or BUFH before use.

*Translator's note: this description applies to the 7 series. In UltraScale+ devices each CMT contains one MMCM and two PLLs, and BUFR and BUFH no longer exist.*

### Mixed-mode clock manager (MMCM) {.unnumbered .unlisted}

The MMCM is used to generate different clock signals that have a set phase and frequency relationship to a given input clock. The MMCM provides extensive and powerful clock management functions. Its internal functional block diagram is shown below:

![](<RK_15EG_FPGA.assets/p31_img1.png>){width=92%}

[]{#p32}

### Digital phase-locked loop (PLL) {.unnumbered .unlisted}

The phase-locked loop (PLL) is mainly used for frequency synthesis. One PLL can generate several clock signals from one input clock signal. Compared with the MMCM, it cannot deskew clocks, has no advanced phase adjustment, and its multiplier and divider have a smaller adjustment range. The PLL functional block diagram is shown below:

![](<RK_15EG_FPGA.assets/p32_img1.png>){width=92%}

## 2.2 Creating a Vivado Project {#s-2-2}

1.  Create a new project named pll\_test, following the tutorial in [Chapter 1](#ch-1).

2.  Click IP Catalog under Project Manager. Proceed in the order 1, 2, 3 shown in the figure below.

    ![](<RK_15EG_FPGA.assets/p32_img2.png>){width=92%}

3.  []{#p33}Double-click to open the clock IP. You can see that the name of the Clocking Wizard is clk\_wiz\_0; we leave it unchanged here. On the first page, Clocking Options, set the input clock frequency to 200 MHz and select Differential clock capable pin, because the clock input is differential.

    ![](<RK_15EG_FPGA.assets/p33_img1.png>){width=92%}

4.  On the Output Clocks page, select the four clock outputs clk\_out1 to clk\_out4, with frequencies of 200 MHz, 100 MHz, 500 MHz and 25 MHz (sic: the figure sets clk\_out4 to 10 MHz, which is also the value used in the rest of this chapter). You can also set the phase of the output clocks at 2 and their duty cycle at 3. In this experiment we do not change them and keep the default phase. Click OK to finish.

    ![](<RK_15EG_FPGA.assets/p33_img2.png>){width=92%}

5.  In the dialog that pops up, click the Generate button to generate the design files of the PLL IP.

    ![](<RK_15EG_FPGA.assets/p33_img3.png>){width=31%}

6.  []{#p34}A clk\_wiz\_0.xci IP is now added to our pll\_test project automatically; you can double-click it to modify the configuration of this IP. Next, select the IP Sources tab and double-click the clk\_wiz\_0.veo file to open it. This file provides the instantiation template of the IP. We only need to copy the content in the box into our Verilog program to instantiate the IP.

    ![](<RK_15EG_FPGA.assets/p34_img1.png>){width=77%}

    ![](<RK_15EG_FPGA.assets/p34_img2.png>){width=75%}

[]{#p35}

## 2.3 Test Program Design {#s-2-3}

Here we write a top-level design file that instantiates this PLL IP. The code of pll\_test.v is as follows. Note that the PLL reset is active high: while it is high, the PLL stays in reset and does not work. Many beginners overlook this point. Here we bind rst\_n to a button, and the button resets with a low level, so it has to be inverted before it is connected to the PLL reset.

```verilog
module TOP_PLL
(
    input      wire    i_clk_200m_p    ,
    input      wire    i_clk_200m_n    ,

    input      wire    i_rst_n         ,

    output      wire   o_pll_clk
);

wire    clk_out1    ;
wire    clk_out2    ;
wire    clk_out3    ;
wire    clk_out4    ;

assign o_pll_clk = clk_out4;

clk_wiz_0 clk_wiz_0_u0
(
    .clk_out1   (clk_out1   ),// output clk_out1
    .clk_out2   (clk_out2   ),// output clk_out2
    .clk_out3   (clk_out3   ),// output clk_out3
    .clk_out4   (clk_out4   ),// output clk_out4

    .reset      (~i_rst_n   ),// input reset
    .locked     (           ),// output locked

    .clk_in1_p  (i_clk_200m_p),// input clk_in1_p
    .clk_in1_n  (i_clk_200m_n) // input clk_in1_n
);
endmodule
```

In the program, clk\_wiz\_0 is instantiated first; the differential 200 MHz clock signal is fed into clk\_in1\_p and clk\_in1\_n of clk\_wiz\_0, and the output of clk\_out4 is assigned to clk\_out (sic: o\_pll\_clk in the code).

**Note: the purpose of instantiation is to call the instantiated module from the module one level above to complete the function of the code. The format for instantiating signals in Verilog is as follows: the module name must be identical to the name of the module to be instantiated, such as clk\_wiz\_0 in the program, and the signal names of the module must be identical as well, such as clk\_in1, clk\_out1, clk\_out2..... The connecting signals are the signals passed between the TOP program and the modules. Connecting signals between modules must not conflict with each other, otherwise a compilation error occurs.**

[]{#p36}

## 2.4 Simulation Program Design and Simulation {#s-2-4}

Add a tb\_pll simulation file. After it runs, the lock signal of the PLL goes high, which means that the phase-locked loop of the PLL IP has finished initializing. clk\_out outputs a clock signal whose frequency is 1/8 (sic: 1/20) of the input clock frequency, i.e. 10 MHz. For the simulation method, refer to [the PL "Hello World" LED experiment](#ch-1). The simulation code and the simulation results are shown below.

### Simulation code {.unnumbered .unlisted}

```verilog
module tb_pll();
reg     clk_p;
reg     clk_n;
reg     rst_n;
//Initialize the inputs
initial begin
    clk_p <= 'd0;
    clk_n <= 'd1;
    rst_n <= 'd0;
    #100
    rst_n <= 'd1;
end
//Generate the 200 MHz differential clock
always begin
    clk_p = 0;
    clk_n = 1;
    #2.5;
    clk_p = 1;
    clk_n = 0;
    #2.5;
end
//Instantiate the module under test
TOP_PLL TOP_PLL_u0
(
    .i_clk_200m_p    (clk_p),
    .i_clk_200m_n    (clk_n),

    .i_rst_n        (rst_n),

    .o_pll_clk      ()
);
endmodule
```

[]{#p37}

### Simulation results {.unnumbered .unlisted}

![](<RK_15EG_FPGA.assets/p37_img1.png>){width=92%}

The simulation results show that the outputs match the settings in our IP core (sic: the label of clk\_out4 in the figure reads 25Mhz, but the waveform shows 10 MHz).

## 2.5 Experiment Results {#s-2-5}

Measuring the output frequency of the PLL with an oscilloscope is fairly accurate, but an oscilloscope is not always at hand, so the ILA can be used to capture the output clock (**note: the Nyquist sampling theorem must be satisfied, i.e. the ILA clock must be at least twice the output clock**). The ILA clock is CLK\_OUT1 (200 MHz) from the PLL, and CLK\_OUT4 (10 MHz) is captured. The 10 MHz pin is bound to B18 in the 40-pin expansion header.

The ILA settings are similar to those in [Chapter 1](#ch-1) and are not repeated here. The ILA capture result is as follows:

![](<RK_15EG_FPGA.assets/p37_img2.png>){width=92%}

The figure above shows that the period of the output clock is 20 samples. The ILA clock is 200 MHz, so the frequency can be calculated as 200 MHz/20 = 10 MHz. The ILA result meets the design requirements.

## 2.6 Experiment Summary {#s-2-6}

If you want to output waveforms of other frequencies, you can change the clock output to clk\_out2, clk\_out3 or clk\_out4 of clk\_wiz\_0. You can also change clk\_out4 of clk\_wiz\_0 to the frequency you want. Note here as well that, because the clock output is obtained from the PLL's multiplication and division factors applied to the input clock signal, not every clock frequency can be generated exactly by the PLL; however, the PLL automatically calculates the closest achievable output frequency for you. Also note that some users' oscilloscopes have too low a bandwidth and sampling rate, so when high-frequency clock signals are measured the high-frequency components are attenuated too much and the measured waveform amplitude becomes lower.

[]{#p38}

# Chapter 3. FPGA On-Chip RAM Read/Write Test Experiment {#ch-3}

RAM is a commonly used basic module in FPGAs. It is widely used for buffering data, and it is also the basis of ROM and FIFO. This experiment shows you how to use the RAM inside the FPGA and how a program reads and writes the data of this RAM.

Xilinx already provides a RAM IP core in Vivado. We only need to instantiate a RAM through the IP core and then write and read the data stored in the RAM according to the RAM read/write timing. In the experiment, the online logic analyzer ILA integrated in Vivado is used to observe the RAM read/write timing and the data read from the RAM.

## 3.1 Creating a Vivado Project {#s-3-1}

1.  Create a new project named ram\_test, following the tutorial in [Chapter 1](#ch-1).

2.  Click IP Catalog under Project Manager. Proceed in the order shown in the figure below.

    ![](<RK_15EG_FPGA.assets/p38_img1.png>){width=92%}

3.  Change Component Name to ram\_ip. On the Basic page, change Memory Type to Simple Dual Port RAM, i.e. pseudo dual-port RAM. Generally speaking, "Simple Dual Port RAM" is the most commonly used type, because it has two ports and the input and output signals are independent.

    ![](<RK_15EG_FPGA.assets/p38_img2.png>){width=69%}

4.  []{#p39}Switch to the Port A Options page. Change the data width of Port A to 16 and the depth of Port A to 512; the depth is the number of data words that can be stored in the RAM. Change the enable pin setting Enable Port Type to Always Enabled.

    ![](<RK_15EG_FPGA.assets/p39_img1.png>){width=82%}

5.  Switch to the Port B Options tab. Change the RAM width Port B Width to 16 and the enable pin setting Enable Port Type to Always Enabled; you can of course also choose Use ENB Pin, which is equivalent to a read enable signal. Untick Primitives Output Register. Its function is to add a register to the output data, which can effectively improve timing, but the data read out then lags the address by two cycles. In many cases this function is not enabled, so that the data lags the address by one cycle.

    ![](<RK_15EG_FPGA.assets/p39_img2.png>){width=86%}

6.  On the Other Options page, keep the default configuration and click OK directly.

7.  In the dialog that pops up, click the Generate button to generate the design files of the RAM IP.

[]{#p40}

## 3.2 RAM Port Definition and Read/Write Timing {#s-3-2}

The ports of the Simple Dual Port RAM module are described below:

| Signal name | Direction | Description |
|---------------------|-----------------|--------------------------------------------|
| **clka** | in | Port A clock input |
| **wea** | in | Port A enable |
| **addra** | in | Port A address input |
| **dina** | in | Port A data input |
| **clkb** | in | Port B clock input |
| **addrb** | in | Port B address input |
| **clka** (sic: doutb) | in (sic: out) | Port A clock input (sic: Port B data output) |

RAM data is written and read on the rising edge of the clock. To write data through port A, the wea signal must be driven high while the address and the data to be written are provided. The figure below is the timing diagram of writing to the RAM.

![](<RK_15EG_FPGA.assets/p40_img1.png>){width=92%}

Port B cannot write data; it can only read data from the RAM. It is enough to provide the address, and valid data can generally be sampled in the next cycle. The figure below is the timing diagram of reading data from the RAM.

![](<RK_15EG_FPGA.assets/p40_img2.png>){width=92%}

## 3.3 Test Program Design {#s-3-3}

Now we write the RAM test program. To test the RAM function, we write a string of consecutive data to port A of the RAM. The data is written only once; after 512 data words have been written, they are read out from port B, and the data is viewed with the logic analyzer. The code is as follows:

```verilog
module ram_test
(
    input   wire   i_clk_200m_p,//On-board 200 MHz differential clock, P side
    input   wire   i_clk_200m_n,//On-board 200 MHz differential clock, N side

    input   wire   i_rst_n     //On-board button
);

wire        w_clk_200m;
(* mark_debug = "true" *)
wire [15:0] doutb;

reg         wea ;
(* mark_debug = "true" *)
reg [8 :0]  addra;
(* mark_debug = "true" *)
reg [15:0]  dina ;
(* mark_debug = "true" *)
reg [8 :0]  addrb;

IBUFDS IBUFDS_u0
(
    .O  (w_clk_200m  ),//200 MHz single-ended clock
    .I  (i_clk_200m_p),//On-board 200 MHz differential clock, P side
    .IB (i_clk_200m_n) //On-board 200 MHz differential clock, N side
);
//After reset, drive write enable high; drive it low once all 512 addresses are written
always @(posedge w_clk_200m or negedge i_rst_n) begin
    if (!i_rst_n)begin
        wea <= 'd0;
    end else if (&addra) begin
        wea <= 'd0;
    end else begin
        wea <= 'd1;
    end
end
//Write only once
always @(posedge w_clk_200m or negedge i_rst_n) begin
    if (!i_rst_n)begin
        addra <= 'd0;
    end else if (wea && (&addra)) begin
        addra <= addra;
    end else if (wea) begin
        addra <= addra + 'd1;
    end else begin
        addra <= addra;
    end
end
//Generate the write data
always @(posedge w_clk_200m or negedge i_rst_n) begin
    if (!i_rst_n)begin
        dina <= 'd0;
    end else if (wea && (&addra)) begin
        dina <= dina;
    end else if (wea) begin
        dina <= dina + 'd1;
    end else begin
        dina <= dina;
    end
end
//Start reading once all write addresses are filled
always @(posedge w_clk_200m or negedge i_rst_n) begin
    if (!i_rst_n)begin
        addrb <= 'd0;
    end else if (&addrb) begin
        addrb <= addrb;
    end else if (&addra) begin
        addrb <= addrb + 'd1;
    end else begin
        addrb <= 'd0;
    end
end

ram_ip ram_ip_u0
(
  .clka (w_clk_200m),// input wire clka
  .wea  (wea  ),// input wire [0 : 0] wea
  .addra(addra),// input wire [8 : 0] addra
  .dina (dina ),// input wire [15 : 0] dina
  .clkb (w_clk_200m),// input wire clkb
  .addrb(addrb),// input wire [8 : 0] addrb
  .doutb(doutb) // output wire [15 : 0] doutb
);
endmodule
```

[]{#p41}

[]{#p42}

[]{#p43}

## 3.4 Simulation Program Design and Simulation Results {#s-3-4}

### Simulation program {.unnumbered .unlisted}

```verilog
module tb_ram();

reg clk_p;
reg clk_n;
reg rst_n;

initial begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    rst_n <= 'd0;
    #100
    rst_n <= 'd1;
end

always begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    #2.5;
    clk_p <= 'd0;
    clk_n <= 'd1;
    #2.5;
end

ram_test ram_test
(
    .i_clk_200m_p(clk_p),//On-board 200 MHz differential clock, P side
    .i_clk_200m_n(clk_n),//On-board 200 MHz differential clock, N side

    .i_rst_n     (rst_n)//On-board button
);
```

*Translator's note: the closing `endmodule` of this module is missing from the original listing; it is present in the demo source code.*

[]{#p44}

### Simulation results {.unnumbered .unlisted}

After the reset is complete, the wea signal is driven high and data is written to port A. Once 512 data words have been written to port A, the written data is read out from port B. The simulation results of the dual-port RAM are shown below:

![](<RK_15EG_FPGA.assets/p44_img1.png>){width=92%}

## 3.5 Experiment Results {#s-3-5}

In the Waveform window, set addra equal to 510 as the trigger condition. After the reset button is pressed, you can see that addra keeps incrementing and that dina changes along with addra; the addra (sic: dina) data is exactly the 512 data words we wrote into the RAM. Note that when a new address appears on addra, the corresponding dina data appears only after a delay of two clock cycles; the data appears two clock cycles later than the address, which is consistent with the simulation results. The RAM read/write data observed is shown in the figure below.

*Translator's note: the delay described here applies to the read port (addrb and doutb). With Primitives Output Register unticked, both the simulation and the ILA waveform show a delay of one clock cycle, not two.*

![](<RK_15EG_FPGA.assets/p44_img2.png>){width=92%}

[]{#p45}

# Chapter 4. FPGA On-Chip ROM Read/Write Test Experiment {#ch-4}

The FPGA itself is based on an SRAM architecture, so the program is lost after power-off. How, then, can a ROM be implemented in an FPGA? We can use the RAM resources inside the FPGA to implement a ROM. It is not a ROM in the true sense; instead, the initialization values are first written into the RAM at every power-up. This experiment shows you how to use the ROM inside the FPGA and how a program reads the data of this ROM.

Xilinx already provides a ROM IP core in Vivado. We only need to instantiate a ROM through the IP core and then read the data stored in the ROM according to the ROM read timing. In the experiment, we can observe the ROM read timing and the data read from the ROM with the online logic analyzer ILA integrated in Vivado.

## 4.1 Creating the Project {#s-4-1}

### 4.1.1 Creating the ROM Initialization File {#s-4-1-1}

Since it is a ROM, we must prepare its data in advance; when the FPGA actually runs, we simply read the data stored in the ROM beforehand. The on-chip ROM of Xilinx FPGAs supports initialization data. With WaveToMem, a small host-PC tool provided by ALIENTEK, you can create a file named rom\_init.coe. Note that the suffix must be ".coe"; the name before it can of course be anything. WaveToMem can quickly generate a coe file with a 1024\*8bit sine wave; you can of course also use MATLAB to generate it.

The content format of the ROM initialization file is very simple, as shown in the figure below. The first line defines the data format: 16 means that the ROM data is in hexadecimal. From line 3 to the end is the initialization data of this 1024\*8bit ROM. Each number is followed by a comma, and the last number ends with a semicolon.

![](<RK_15EG_FPGA.assets/p45_img1.png>){width=34%}

![](<RK_15EG_FPGA.assets/p45_img2.jpg>){width=14%}

[]{#p46}

### 4.1.2 Creating a Vivado Project {#s-4-1-2}

1.  Create a new project named ram\_test (sic: rom\_test), following the tutorial in [Chapter 1](#ch-1).

2.  Click IP Catalog under Project Manager. Proceed in the order shown in the figure below.

    ![](<RK_15EG_FPGA.assets/p46_img1.png>){width=92%}

3.  Change Component Name to rom\_ip. On the Basic tab, change Memory Type to Single Port ROM.

    ![](<RK_15EG_FPGA.assets/p46_img2.png>){width=92%}

4.  Switch to the Port A Options tab. Change the ROM width Port A Width to 8 and the ROM depth Port A Depth to 1024, change the enable pin setting Enable Port Type to Always Enabled, and untick Primitives Output Register.

    []{#p47}

    ![](<RK_15EG_FPGA.assets/p47_img1.png>){width=92%}

5.  Switch to the Other Options tab, tick Load Init File, click Browse and select the .coe file created earlier. Then click OK.

    ![](<RK_15EG_FPGA.assets/p47_img2.png>){width=92%}

6.  In the dialog that pops up, click the Generate button to generate the design files of the ROM IP.

[]{#p48}

## 4.2 Test Program Design {#s-4-2}

The ROM program design is very simple. In the program we only need to change the ROM address on every clock, and the ROM outputs the data stored at the current address. MARK points are added to the address and the data to be observed so that the data can be monitored. The instantiation of the ROM IP and the program design are as follows:

```verilog
module rom_test
(
    input   wire  i_clk_200m_p,
    input   wire  i_clk_200m_n,
    input   wire  i_rst_n
);

wire       w_clk_200m;
(* mark_debug = "true" *)
wire [7:0] douta;
(* mark_debug = "true" *)
reg  [9:0] addra;
//Generate the ROM read address and read the data in a loop
always @(posedge w_clk_200m or negedge i_rst_n) begin
    if (!i_rst_n)begin
        addra <= 'd0;
    end else if (addra == 'd1023) begin
        addra <= 'd0;
    end else begin
        addra <= addra + 'd1;
    end
end

IBUFDS IBUFDS_U0 (
    .O (w_clk_200m  ),
    .I (i_clk_200m_p),
    .IB(i_clk_200m_n)
);

rom_ip rom_ip_u0
(
  .clka (w_clk_200m),// input wire clka
  .addra(addra),// input wire [9 : 0] addra
  .douta(douta)// output wire [7 : 0] douta
);
endmodule
```

[]{#p49}

## 4.3 Simulation Program Design and Simulation Results {#s-4-3}

### Simulation code {.unnumbered .unlisted}

```verilog
module tb_rom();

reg clk_p;
reg clk_n;
reg rst_n;

initial begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    rst_n <= 'd0;
    #100
    rst_n <= 'd1;
end

always begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    #2.5;
    clk_p <= 'd0;
    clk_n <= 'd1;
    #2.5;
end

rom_test rom_test_u0
(
    .i_clk_200m_p(clk_p),
    .i_clk_200m_n(clk_n),
    .i_rst_n     (rst_n)
);
endmodule
```

*Translator's note: in the original listing the second `clk_n <= 'd1;` line begins with a stray full-width semicolon, which is not valid Verilog; it is omitted here.*

[]{#p50}

### Simulation results {.unnumbered .unlisted}

We generated an 8\*1024 sine wave with the host-PC tool, and the test program reads addresses 0 to 1023 in a loop. The simulation results are shown below. You can see that a sine wave is read out, which meets the design requirements.

![](<RK_15EG_FPGA.assets/p50_img1.png>){width=91%}

## 4.4 Experiment Results {#s-4-4}

The waveform with address 0 as the trigger condition is shown below:

![](<RK_15EG_FPGA.assets/p50_img2.png>){width=92%}

The figure above shows that the data is output one cycle later than the address and matches the values written in the COE file. The data can also be displayed in analog form, in which case the data read out should be a sine wave. After the waveform style is changed to analog, the result is as shown below:

![](<RK_15EG_FPGA.assets/p50_img3.png>){width=92%}

[]{#p51}

# Chapter 5. FPGA On-Chip FIFO Read/Write Test Experiment {#ch-5}

The FIFO is a very important module in FPGA applications and is widely used for data buffering, clock-domain crossing and so on. Learning the FIFO well is key to FPGA development, and using it flexibly is an essential skill for an FPGA engineer. This chapter mainly describes a read/write test using the FIFO IP provided by Xilinx.

## 5.1 Experiment Principle {#s-5-1}

FIFO: First in, First out means that the data that goes in first comes out first, and the data that goes in later comes out later. Xilinx already provides a FIFO IP core in Vivado. We only need to instantiate a FIFO through the IP core and then write and read the data stored in the FIFO according to the FIFO read/write timing.

In fact, a FIFO is a RAM with many functions added. The typical structure of a FIFO is shown below. It is mainly divided into a read part and a write part; in addition there are the status signals, i.e. the empty and full signals, as well as data count status signals. The biggest difference from a RAM is that a FIFO has no address lines, so data cannot be read from random addresses. What is random reading? It means that the data at any address can be read at will. A FIFO is different: random reading is not possible. The advantage is that there is no need to control address lines all the time.

![](<RK_15EG_FPGA.assets/p51_img1.png>){width=40%}

Although the user cannot see any address lines, there are still address operations inside the FIFO, which control the read/write interface of the RAM. The addresses during read and write operations are shown in the figure below, where the depth value is the maximum number of data words that can be stored in the FIFO. In the initial state, both the read address and the write address are 0. After one data word is written into the FIFO, the write address is incremented by 1; after one data word is read from the FIFO, the read address is incremented by 1. The FIFO is now empty, because one data word was written and one was read out.

![](<RK_15EG_FPGA.assets/p51_img2.png>){width=84%}

[]{#p52}

You can think of a FIFO as a water pool: the write channel adds water and the read channel drains it. Suppose water is added and drained continuously. If water is added faster than it is drained, the FIFO will eventually become full; if water is still added when it is full, it overflows (overflow). If water is drained faster than it is added, the FIFO will eventually become empty. Getting the timing and speed of filling and draining right, so that there is always water in the pool, is therefore a demanding task. In other words, the empty and full states are checked to choose the right moment to write or read data.

According to the read and write clocks, FIFOs can be divided into synchronous FIFOs (same read and write clock) and asynchronous FIFOs (different read and write clocks). Controlling a synchronous FIFO is fairly simple and is not described further. This experiment mainly describes the control of an asynchronous FIFO, where the read clock is 75 MHz and the write clock is 100 MHz. In the experiment, we can observe the FIFO read/write timing and the data read from the FIFO with the online logic analyzer ILA integrated in Vivado.

## 5.2 Creating a Vivado Project {#s-5-2}

1.  Create a new project named ram\_test (sic: fifo\_test), following the tutorial in [Chapter 1](#ch-1).

2.  Click IP Catalog under Project Manager. Proceed in the order shown in the figure below.

    ![](<RK_15EG_FPGA.assets/p52_img1.png>){width=92%}

3.  On the configuration page that pops up, you can choose whether the read and write clocks are separate or the same. Generally speaking, we use a FIFO to buffer data, and the clock speeds on the two sides are usually different, so independent clocks are the most common choice. Here we select "Independent Clocks Block RAM" and then click "Next" to go to the next configuration page.

    ![](<RK_15EG_FPGA.assets/p52_img2.png>){width=92%}

    *Translator's note: the figures name the IP fifo\_ip, while the code below instantiates fifo\_generator\_0 (the default name). The two names must match in your project.*

4.  []{#p53}Switch to the Native Ports tab. Select a data width of 16 and a FIFO depth of 512; in actual use, set them according to your needs. There are two options for Read Mode. One is Standard FIFO, the common FIFO, in which the data lags the read signal by one cycle. The other is First Word Fall Through, a data prefetch mode abbreviated as FWFT mode: the FIFO fetches one data word in advance, so when the read signal is valid, the corresponding data is valid too. We first do the experiment with the standard FIFO.

    ![](<RK_15EG_FPGA.assets/p53_img1.png>){width=92%}

5.  Switch to the Data Counts tab and enable Write Data Count (how much data has been written into the FIFO) and Read Data Count (how much data in the FIFO can be read), so that these two values show how much data is inside the FIFO. Click OK, then Generate, to generate the FIFO IP.

### FIFO port definition and timing {.unnumbered .unlisted}

| Signal name | Direction | Description |
|-----------------|---------|------------------------------|
| **rst** | in | Reset signal, active high |
| **wr_clk** | in | Write clock input |
| **rd_clk** | in | Read clock input |
| **din** | in | Write data |
| **wr_en** | in | Write enable, active high |
| **rd_en** | in | Read enable, active high |
| **dout** | out | Read data |
| **full** | out | Full signal |
| **empty** | out | Empty signal |
| **rd_data_count** | out | Number of data words available for reading |
| **wr_data_count** | out | Number of data words written |

FIFO data is written and read on the rising edge of the clock. When the wr\_en signal is high, data is written into the FIFO. When the almost\_full signal is valid, only one more data word can be written into the FIFO; once it has been written, the full signal goes high. If wr\_en is still valid while full is high, i.e. data continues to be written into the FIFO, the overflow signal of the FIFO becomes valid, indicating an overflow. The standard FIFO read (sic: write) timing is as follows:

![](<RK_15EG_FPGA.assets/p53_img2.png>){width=67%}

[]{#p54}

When the rd\_en signal is high, data is read from the FIFO, and the data is valid in the next cycle. valid is the data valid signal. almost\_empty indicates that there is one more data word to read; when it has been read, the empty signal becomes valid. If reading continues, underflow becomes valid, indicating an underflow, and the data read out at this point is invalid. The standard FIFO read timing is shown below:

![](<RK_15EG_FPGA.assets/p54_img1.png>){width=61%}

The timing diagram for reading data in FWFT mode shows that when the rd\_en signal is valid, the valid data D0 is already present on the data lines and is not delayed by another cycle. This is the difference from the standard FIFO. The FWFT FIFO read timing is shown below:

![](<RK_15EG_FPGA.assets/p54_img2.png>){width=69%}

For details on the FIFO, refer to document pg057, which can be downloaded from the AMD Xilinx website.

## 5.3 Test Program Design {#s-5-3}

We design the test around an asynchronous FIFO. A PLL generates two clocks, 100 MHz and 75 MHz, for the write clock and the read clock respectively, so the write clock frequency is higher than the read clock frequency. The code is as follows:

```verilog
module fifo_test
(
    input  wire    i_clk_200m_p,
    input  wire    i_clk_200m_n,

    input  wire    i_rst_n
);

wire    w_pll_locked;   //Goes high after PLL initialization is complete
wire    w_100mhz    ;
wire    w_75mhz     ;

wire        full   ;
wire        empty  ;
wire [15:0] dout;
wire [8:0]  rd_data_count;
wire [8:0]  wr_data_count;
wire         wr_en;
wire         rd_en;

reg [15:0]  din;
reg [2:0]   r_w_current;
reg [2:0]   r_w_next;
reg [15:0]  r_w_cnt;    //Wait counter after reset
reg [2:0]   r_r_current;
reg [2:0]   r_r_next;
reg [15:0]  r_r_cnt;    //Wait counter after reset

//Write state machine
localparam P_W_IDLE  = 0;
localparam P_W_WRITE = 1;
//Read state machine
localparam P_R_IDLE  = 0;
localparam P_R_READ  = 1;

always @(posedge w_100mhz or negedge w_pll_locked) begin
    if (~w_pll_locked) begin
        r_w_current <= P_W_IDLE;
    end else begin
        r_w_current <= r_w_next;
    end
end

always @(*) begin
    case (r_w_current)
P_W_IDLE :r_w_next <= r_w_cnt == 'd80 ? P_W_WRITE : P_W_IDLE;
P_W_WRITE:r_w_next <= P_W_WRITE;
        default  :r_w_next <= P_W_IDLE;
    endcase
end

always @(posedge w_100mhz or negedge w_pll_locked) begin
    if (~w_pll_locked) begin
        r_w_cnt <= 'd0;
    end else if (r_w_current == P_W_IDLE) begin
        r_w_cnt <= r_w_cnt + 'd1;
    end else begin
        r_w_cnt <= 'd80;
    end
end

assign wr_en = (r_w_current == P_W_WRITE) ? ~full : 1'b0;

always @(posedge w_100mhz or negedge w_pll_locked) begin
    if (~w_pll_locked) begin
        din <= 'd0;
    end else if (wr_en) begin
        din <= din + 'd1;
    end else begin
        din <= din;
    end
end

always @(posedge w_75mhz or negedge w_pll_locked) begin
    if (~w_pll_locked) begin
        r_r_current <= P_R_IDLE;
    end else begin
        r_r_current <= r_r_next;
    end
end

always @(*) begin
    case (r_r_current)
P_R_IDLE :r_r_next <= r_r_cnt == 'd80 ? P_R_READ : P_W_IDLE;
P_R_READ :r_r_next <= P_R_READ;
        default  :r_r_next <= P_R_IDLE;
    endcase
end

always @(posedge w_75mhz or negedge w_pll_locked) begin
    if (~w_pll_locked) begin
        r_r_cnt <= 'd0;
    end else if (r_w_current == P_W_IDLE) begin
        r_r_cnt <= r_r_cnt + 'd1;
    end else begin
        r_r_cnt <= 'd80;
    end
end

assign rd_en = (r_r_current == P_R_READ) ? ~empty : 1'b0;

clk_wiz_0 clk_wiz_0_u0
(
    .clk_out1(w_100mhz),
    .clk_out2(w_75mhz ),
    .locked  (w_pll_locked),
    .reset   (!i_rst_n),
    .clk_in1_p(i_clk_200m_p),
    .clk_in1_n(i_clk_200m_n)
);

fifo_generator_0 fifo_generator_0_u0
(
  .rst      (~w_pll_locked),
  .wr_clk   (w_100mhz),
  .rd_clk   (w_75mhz),
  .din      (din),
  .wr_en    (wr_en),
  .rd_en    (rd_en),
  .dout     (dout),
  .full     (full),
  .empty    (empty),
  .rd_data_count(rd_data_count),
  .wr_data_count(wr_data_count)
);
endmodule
```

[]{#p55}

[]{#p56}

[]{#p57}

One point needs attention: the FIFO uses the safety circuit by default. This function ensures that the input signals reaching the internal RAM are synchronous. In this case, after an asynchronous reset it is necessary to wait for 60 cycles of the slowest clock. In this experiment that is 60 cycles of the 75 MHz clock, so the 100 MHz clock needs approximately (100/75)x60=80 cycles. Therefore both the read and the write state machine wait 80 cycles before entering the write (sic: read/write) FIFO state.

[]{#p58}

## 5.4 Simulation Program Design and Simulation Results {#s-5-4}

The simulation code is as follows:

```verilog
module tb_fifo();

reg clk_p;
reg clk_n;
reg rst_n;

initial begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    rst_n <= 'd0;
    #100
    rst_n <= 'd1;
end

always begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    #2.5;
    clk_p <= 'd0;
    clk_n <= 'd1;
    #2.5;
end

fifo_test fifo_test_u0
(
    .i_clk_200m_p(clk_p),
    .i_clk_200m_n(clk_n),

    .i_rst_n     (rst_n)
);

endmodule
```

The simulation results are as follows:

Below are the simulation results. You can see that data is written once the write enable wr\_en becomes valid, with an initial value of 0001 (sic: the figure shows 0 as the first value). It takes a certain number of cycles from the start of writing until empty indicates that the FIFO is not empty, because synchronization also has to be performed internally. Once the FIFO is not empty, data is read; the data read out lags rd\_en by one cycle.

[]{#p59}

![](<RK_15EG_FPGA.assets/p59_img1.png>){width=92%}

Later on you can see that when the FIFO is full, no more data is written into it, as designed in the program, and wr\_en goes low. Why does it become full? Because the write clock is faster than the read clock. If the write clock and the read clock are swapped, so that the read clock is faster, the FIFO will be read empty instead; you can try this yourself.

![](<RK_15EG_FPGA.assets/p59_img2.png>){width=92%}

Change the Read Mode of the FIFO to First Word Fall Through:

![](<RK_15EG_FPGA.assets/p59_img3.png>){width=92%}

The simulation results for First Word Fall Through are as follows. You can see that the data is valid at the same time as rd\_en, without a difference of one cycle.

![](<RK_15EG_FPGA.assets/p59_img4.png>){width=92%}

## 5.5 Experiment Results {#s-5-5}

Generate the bit file and download it; two ILA windows appear. Look at the write channel first: you can see that when the full signal is high, wr\_en is low and no more data is written.

[]{#p60}

![](<RK_15EG_FPGA.assets/p60_img1.png>){width=92%}

*Translator's note: the label at hw\_ila\_1 in the original figure reads "read-channel ILA"; the captured signals (wr\_en, din, full) belong to the write channel, so the label has been corrected.*

The read channel is also consistent with the simulation.

![](<RK_15EG_FPGA.assets/p60_img2.png>){width=92%}

Use the rising edge of rd\_en as the trigger condition, click run, and then press reset, i.e. the PL KEY1 that we bound. The result below appears. It is consistent with the simulation: in standard FIFO mode the data lags rd\_en by one cycle.

![](<RK_15EG_FPGA.assets/p60_img3.png>){width=92%}

[]{#p61}

# Chapter 6. Key Experiment in Vivado {#ch-6}

Keys are the most common and simplest peripherals in FPGA design. In this chapter, a key detection experiment is used to check whether the keys on the development board work properly, to understand how a hardware description language relates to the FPGA, and to learn how to use Vivado RTL ANALYSIS.

## 6.1 Key Hardware Circuit {#s-6-1}

![](<RK_15EG_FPGA.assets/p61_img1.png>){width=92%}

The hardware schematic shows that the FPGA pin is high when the key is released and low when the key is pressed.

![](<RK_15EG_FPGA.assets/p61_img2.png>){width=92%}

The LED circuit schematic shows that the LED is on when the signal is high and off when it is low.

## 6.2 Program Design {#s-6-2}

This program is deliberately simple: a few lines of hardware description language are enough to show how the language relates to the FPGA hardware. The key input first passes through an inverter and then through two D flip-flops. A signal entering a D flip-flop is latched on the rising edge of the flip-flop's clock input and then passed to the output.

[]{#p62}

![](<RK_15EG_FPGA.assets/p62_img1.png>){width=63%}

The hardware structure was worked out before any hardware description code was written; this is the normal development flow. With a hardware design concept in hand, the design can be completed by drawing schematics or by using Verilog HDL or VHDL. Choose the tool according to the complexity of the design and your familiarity with the language.

## 6.3 Creating a Vivado Project {#s-6-3}

1.  First create a key test project, add the Verilog test code, and complete compilation, pin assignment and the other steps.

    ![](<RK_15EG_FPGA.assets/p62_img2.png>){width=92%}

2.  The key code is as follows:

    ```verilog
    module key_test
    (
        input   wire        i_clk_200m_p,
        input   wire        i_clk_200m_n,

        input   wire        i_key,
        output  wire        o_led
    );

    wire    sys_clk_200m;

    reg led_r;
    reg led_r1;

    IBUFDS IBUFDS_U0 (
        .O(sys_clk_200m),
        .I (i_clk_200m_p),
        .IB(i_clk_200m_n)
    );

    always @(sys_clk_200m) begin
        led_r <= ~i_key;
    end

    always @(sys_clk_200m) begin
        led_r1 <= led_r;
    end

    assign o_led = led_r1;

    endmodule
    ```

    []{#p63}

    *Translator's note: the listing is reproduced as in the original. To obtain the D flip-flops triggered by the rising edge that are described above, the sensitivity lists should read `always @(posedge sys_clk_200m)`.*

3.  The design can be viewed with the RTL ANALYSIS tool.

    ![](<RK_15EG_FPGA.assets/p63_img1.png>){width=60%}

4.  The RTL schematic shows that the input of the first D flip-flop is inverted and the second one is fed directly, which matches the intended design.

    []{#p64}

    ![](<RK_15EG_FPGA.assets/p64_img1.png>){width=92%}

This program is very simple, so it is tested directly on the board without simulation.

## 6.4 Experiment Results {#s-6-4}

After the bit file is downloaded to the development board, the "PL LED" on the board is off. When the "PL KEY" key is pressed, the "PL LED" turns on.

[]{#p65}

# Chapter 7. PWM Breathing LED Experiment {#ch-7}

This chapter explains how to control an LED with PWM to produce a breathing light effect.

## 7.1 Experiment Principle {#s-7-1}

As shown in the figure below, an N-bit counter is used. Its maximum value can be expressed as 2 to the power of N and its minimum value is 0. The counter accumulates in steps of "period"; after reaching the maximum value it overflows and enters the next accumulation cycle. When the counter value is greater than "duty", the pulse output is high, otherwise it is low. This produces the pulse output with adjustable duty cycle shown by the red line in the figure. "period" adjusts the pulse frequency and can be understood as the step value of the counter.

![](<RK_15EG_FPGA.assets/p65_img1.png>){width=92%}

When square waves with different duty cycles are applied to the LED, it shows different brightness levels. Continuously adjusting the duty cycle of the square wave therefore adjusts the brightness of the LED.

## 7.2 Test Program Design {#s-7-2}

The design of the PWM module is very simple. The principle was explained above and is not repeated here.

| Signal name | Direction | Description |
|-------------------|-----------------|---------------------------------------------|
| **clk** | in | 200 MHz clock input |
| **rst** | in | Asynchronous reset input, active high |
| **period** | in | PWM period (frequency) control. period = PWM output frequency \* (2 to the power of N) / system clock frequency. Obviously, the larger N is, the higher the frequency accuracy. |
| **duty** | in | Duty cycle control. Duty cycle = duty / (2 to the power of N) \* 100% |

*Translator's note: in the code below the output is high while the counter is greater than or equal to `duty`, so duty / (2 to the power of N) is actually the low-level share of the period.*

The PWM driver module is designed as follows:

```verilog
module pwm_drive
#(
    parameter N = 16
)(
    input   wire clk,
    input   wire rst,
    input [N-1 : 0] period,
    input [N-1 : 0] duty,
    output wire     pwm_out
);

reg[N - 1:0] period_r; //period register
reg[N - 1:0] duty_r;   //duty register
reg[N - 1:0] period_cnt; //period counter
reg pwm_r;
assign pwm_out = pwm_r;

always@(posedge clk or posedge rst) begin
    if(rst==1) begin
        period_r <= { N {1'b0} };
        duty_r <= { N {1'b0} };
    end else begin
        period_r <= period;
        duty_r <= duty;
    end
end
always@(posedge clk or posedge rst) begin
    if(rst==1)
        period_cnt <= { N {1'b0} };
    else
        period_cnt <= period_cnt + period_r;
end
always@(posedge clk or posedge rst) begin
    if(rst==1) begin
        pwm_r <= 1'b0;
    end else begin
        if(period_cnt >= duty_r) //if period counter is bigger or equals to duty value, then set pwm value to high
            pwm_r <= 1'b1;
        else
            pwm_r <= 1'b0;
        end
end
endmodule
```

[]{#p66}

[]{#p67}

How is the breathing effect achieved? The LED gradually changes from dark to bright and then from bright to dark. Its brightness is set by the duty cycle, so what we mainly have to control is the duty cycle, that is, the value of `duty`. In the test code below, the PWM frequency is set to 200 Hz through the value of `period`. The `PWM_PLUS` state increases the `duty` value; when it reaches the maximum, `pwm_flag` is set to 1 and the `duty` value starts to decrease; when it has decreased to the minimum, it starts to increase again, and so on in a loop. The `PWM_GAP` state is the adjustment interval, which is 100 us. The PWM test module code is as follows:

```verilog
pwm_test
#(
    parameter N = 32
)
(
    input   sys_clk_p,
    input   sys_clk_n,
    input   rst_n    ,

    output   led
);

localparam CLK_FREQ = 200 ; //200MHz
localparam US_COUNT = CLK_FREQ ; //1 us counter
localparam MS_COUNT = CLK_FREQ*1000 ; //1 ms counter
localparam DUTY_STEP = 32'd100000 ; //duty step
localparam DUTY_MIN_VALUE = 32'h6fffffff ;

localparam DUTY_MAX_VALUE = 32'hffffffff ;
localparam IDLE      = 0; //IDLE state
localparam PWM_PLUS  = 1; //PWM duty plus state
localparam PWM_MINUS = 2; //PWM duty minus state
localparam PWM_GAP   = 3; //PWM duty adjustment gap
wire pwm_out; //pwm output
wire clk ;
reg[31:0] period; //pwm step value
reg[31:0] duty; //duty value
reg pwm_flag ; //duty value plus and minus flag, 0: plus; 1: minus
reg[3:0] state;
reg[31:0] timer; //duty adjustment counter
assign led = pwm_out ; //led high active

IBUFDS IBUFDS_inst
(
    .O(clk),
    .I(sys_clk_p),
    .IB(sys_clk_n)
);

always@(posedge clk or negedge rst_n)
begin
    if(rst_n == 1'b0) begin
        period <= 32'd0;
        timer <= 32'd0;
        duty <= 32'd0;
        pwm_flag <= 1'b0 ;
        state <= IDLE;
    end else begin
        case(state)
        IDLE:
        begin
            period <= 32'd17179;
            state <= PWM_PLUS;
            duty <= DUTY_MIN_VALUE;
        end
        PWM_PLUS:
        begin
            if (duty > DUTY_MAX_VALUE - DUTY_STEP)
            begin
                pwm_flag <= 1'b1 ;
                duty <= duty - DUTY_STEP ;
            end
            else
            begin
                pwm_flag <= 1'b0 ;
                duty <= duty + DUTY_STEP ;
            end
                state <= PWM_GAP ;
        end
        PWM_MINUS :
        begin
            if (duty < DUTY_MIN_VALUE + DUTY_STEP)
                begin
                    pwm_flag <= 1'b0 ;
                    duty <= duty + DUTY_STEP ;
                end
            else
                begin
                    pwm_flag <= 1'b1 ;
                    duty <= duty - DUTY_STEP ;
                end
                state <= PWM_GAP ;
        end
            PWM_GAP:
            begin
                if(timer >= US_COUNT*100)
                begin
                    if (pwm_flag)
                        state <= PWM_MINUS ;
                    else
                        state <= PWM_PLUS ;
                    timer <= 32'd0;
                end
                else
                begin
                    timer <= timer + 32'd1;
                end
            end
            default:
            begin
                state <= IDLE;
            end
        endcase
    end
end

pwm_drive
#(
    .N (N)
)pwm_drive_u0
(
    .clk    (clk),
    .rst    (~rst_n),

    .period (period),
    .duty   (duty),
    .pwm_out(pwm_out)
);
endmodule
```

[]{#p68}

[]{#p69}

*Translator's note: the listing is reproduced as in the original; the keyword `module` is missing before `pwm_test`. With the 200 MHz clock and N = 32, the value 17179 gives a PWM frequency of about 800 Hz; 200 Hz corresponds to `period` = 4295.*

[]{#p70}

## 7.3 Simulation Program Design and Simulation Results {#s-7-3}

The simulation code is as follows:

```verilog
module tb_pwm();

reg clk_p;
reg clk_n;
reg rst_n;

initial begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    rst_n <= 'd0;
    #100
    rst_n <= 'd1;
end

always begin
    clk_p <= 'd1;
    clk_n <= 'd0;
    #2.5;
    clk_p <= 'd0;
    clk_n <= 'd1;
    #2.5;
end

pwm_test
#(
    .N (32)
)pwm_test_u0
(
    .sys_clk_p(clk_p),
    .sys_clk_n(clk_n),
    .rst_n    (rst_n),

    .led     ()
);

endmodule
```

[]{#p71}

The simulation result is shown in the figure below:

![](<RK_15EG_FPGA.assets/p71_img1.png>){width=92%}

## 7.4 Experiment Results {#s-7-4}

Generate the bitstream and download the bit file. The PL LED shows a breathing effect. PWM is a widely used module, for example in fan speed control and motor speed control.

[]{#p72}

# Chapter 8. UART Experiment {#ch-8}

This chapter uses the UART interface circuit on the PL side of the development board for UART data transmission. The serial port discussed here means asynchronous serial communication, that is, UART (Universal Asynchronous Receiver/Transmitter). The program sends "HELLO RIGUKE" to the serial port every second. If data is received on RXD, the received data is sent back, which implements a loopback.

## 8.1 Experiment Principle {#s-8-1}

### 8.1.1 Introduction to the Asynchronous Serial Communication Protocol {#s-8-1-1}

A message frame of the asynchronous serial protocol begins with a low start bit, followed by 7 or 8 data bits, an optional parity bit and one or more high stop bits. When the receiver detects the start bit, it knows that data is about to be sent and tries to synchronize with the transmitter's clock frequency. If parity is selected, the UART adds a parity bit after the data bits. The parity bit can be used to help with error checking. During reception, the UART removes the start and stop bits from the message frame, checks the parity of the incoming bytes and converts the data bytes from serial to parallel. The UART transmission timing is shown in the figure below:

![](<RK_15EG_FPGA.assets/p72_img1.jpg>){width=92%}

The waveform shows that the start bit is low, while the stop bit and the idle bit are both high. In other words, the line is high when no data is being transmitted. This property lets us receive data accurately: when a falling edge occurs, we assume that a data transmission is about to take place.

### 8.1.2 Definition of the Baud Rate {#s-8-1-2}

Common baud rates for serial communication are 2400, 9600, 115200 and so on. The transmitter and receiver must use the same baud rate to communicate correctly. The baud rate is the maximum number of data bits transmitted in 1 second, including the start bit, data bits, parity bit and stop bit. If the baud rate is set to 9600, the duration of one data bit is 1/9600 second. The baud rate in this experiment is generated from a 50 MHz clock (sic: the top-level module in [Section 8.2.4](#s-8-2-4) uses a 200 MHz clock).

## 8.2 Test Program Design {#s-8-2}

### 8.2.1 Receiver Module Design {#s-8-2-1}

The serial receiver module `uart_rx` is a parameterized, configurable module. The parameter "CLK_FRE" defines the system clock frequency of the receiver module in MHz, and the parameter "BAUD_RATE" is the baud rate. The state transition diagram of the receiver state machine is as follows:

[]{#p73}

![](<RK_15EG_FPGA.assets/p73_img1.png>){width=92%}

"S_IDLE" is the idle state, which is entered after power-on. A falling edge on the signal "rx_pin" is taken as the start bit of the serial port, and the state machine enters "S_START". After one bit time, when the start bit ends, it enters the data bit receiving state "S_REC_BYTE". In this experiment there are 8 data bits. When they have been received, the state machine enters "S_STOP". In "S_STOP" it waits only half a bit time rather than a full bit period, because waiting a full period could cause the start bit of the next data to be missed. Finally it enters "S_DATA" and passes the received data to other modules. One point should be noted about this module: to satisfy the sampling theorem, each data bit is sampled at the midpoint of the baud rate counter period during reception, which avoids data errors. Note: no parity bit is implemented in this experiment.

The key code of the receiver module is as follows:

```verilog
always@(posedge clk or negedge rst_n)
begin
    if(rst_n == 1'b0)
        cycle_cnt <= 16'd0;
    else if((state == S_REC_BYTE && cycle_cnt == CYCLE - 1) || next_state != state)
        cycle_cnt <= 16'd0;
    else
        cycle_cnt <= cycle_cnt + 16'd1;
end
```

### 8.2.2 Transmitter Module Design {#s-8-2-2}

The transmitter module `uart_tx` is designed similarly to the receiver module and also uses a state machine. The state transition diagram is as follows:

![](<RK_15EG_FPGA.assets/p73_img2.png>){width=92%}

After power-on, the state machine enters the idle state "S_IDLE". If there is a transmit request, it enters the start bit state "S_START". After the start bit is sent, it enters the data bit state "S_SEND_BYTE". After the data bits are sent, it enters the stop bit state "S_STOP", and after the stop bit is sent, it returns to the idle state. In the transmitter module, data written from the top-level module is passed directly to the register `tx_reg`, which imitates the serial transmission protocol and sends the data as the state machine moves through its states.

[]{#p74}

The key code of the UART transmitter module is as follows:

```verilog
always@(posedge clk or negedge rst_n)
begin
    if(rst_n == 1'b0)
        tx_reg <= 1'b1;
    else
        case(state)
            S_IDLE,S_STOP:
                tx_reg <= 1'b1;
            S_START:
                tx_reg <= 1'b0;
            S_SEND_BYTE:
                tx_reg <= tx_data_latch[bit_cnt];
            default:
                tx_reg <= 1'b1;
        endcase
end
```

### 8.2.3 Baud Rate Generation {#s-8-2-3}

The transmitter and receiver modules declare the parameter `CYCLE`, which is the count value for one UART bit period; the counting is done with the 50 MHz clock (sic: see the note in [Section 8.1.2](#s-8-1-2)). The user only needs to set the two parameters `CLK_FRE` and `BAUD_RATE`. The baud rate generation code is as follows:

```verilog
uart_rx#(
    parameter CLK_FRE = 50,      //clock frequency(Mhz)
    parameter BAUD_RATE = 115200 //serial baud rate
)
(
    Input              clk,              //clock input
    input              rst_n,
    output reg[7:0]    rx_data,
    output reg         rx_data_valid,
    input              rx_data_ready,
    input              rx_pin
);
//calculates the clock cycle for baud rate
localparam   CYCLE = CLK_FRE * 1000000 / BAUD_RATE;
```

*Translator's note: the listing is reproduced as in the original; the keyword `module` is missing before `uart_rx`, and `Input` must be written `input`.*

[]{#p75}

### 8.2.4 Top-Level Module Design {#s-8-2-4}

In the test program, the FPGA sends "HELLO RIGUKE\\r\\n" to the serial port once per second. While it is not sending, any data received from the serial port is passed directly to the transmitter module and returned. "\\r\\n" has the same meaning here as in C: carriage return and line feed. The test program instantiates the transmitter and receiver modules and passes the parameters to them; the baud rate is set to 115200.

```verilog
module uart_test(
    input            sys_clk_p,
    input            sys_clk_n,
    input            rst_n,
    input            uart_rx,
    output           uart_tx
);

parameter            CLK_FRE = 200;//Mhz
localparam           IDLE = 0;
localparam           SEND = 1;    //send HELLO RIGUKE\r\n
localparam           WAIT = 2;
reg[7:0]             tx_data;
reg[7:0]             tx_str;
reg                  tx_data_valid;
wire                 tx_data_ready;
reg[7:0]             tx_cnt;
wire[7:0]            rx_data;
wire                 rx_data_valid;
wire                 rx_data_ready;
reg[31:0]            wait_cnt;
reg[3:0]             state;


wire sys_clk ;

IBUFDS #(
   .DIFF_TERM("FALSE"),
   .IBUF_LOW_PWR("TRUE"),
   .IOSTANDARD("DEFAULT")
) IBUFDS_inst (
   .O(sys_clk),
   .I(sys_clk_p),
   .IB(sys_clk_n)
);

assign rx_data_ready = 1'b1;

always@(posedge sys_clk or negedge rst_n)
begin
    if(rst_n == 1'b0)
    begin
        wait_cnt <= 32'd0;
        tx_data <= 8'd0;
        state <= IDLE;
        tx_cnt <= 8'd0;
        tx_data_valid <= 1'b0;
    end
    else
    case(state)
        IDLE:
            state <= SEND;
        SEND:
        begin
            wait_cnt <= 32'd0;
            tx_data <= tx_str;

            if(tx_data_valid == 1'b1 && tx_data_ready == 1'b1 && tx_cnt < 8'd12) //Send 12 bytes data
            begin
                tx_cnt <= tx_cnt + 8'd1; //Send data counter
            end
            else if(tx_data_valid && tx_data_ready)
                tx_cnt <= 8'd0;
                tx_data_valid <= 1'b0;
                state <= WAIT;
            end
            else if(~tx_data_valid)
            begin
                tx_data_valid <= 1'b1;
            end
        end
        WAIT:
        begin
            wait_cnt <= wait_cnt + 32'd1;

            if(rx_data_valid == 1'b1)
            begin
                tx_data_valid <= 1'b1;
                tx_data <= rx_data;
            end
            else if(tx_data_valid && tx_data_ready)
            begin
                tx_data_valid <= 1'b0;
            end
            else if(wait_cnt >= CLK_FRE * 1000000)
                state <= SEND;
        end
        default:
            state <= IDLE;
    endcase
end

always@(*)
begin
    case(tx_cnt)
        8'd0 : tx_str <= "H";
        8'd1 : tx_str <= "E";
        8'd2 : tx_str <= "L";
        8'd3 : tx_str <= "L";
        8'd4 : tx_str <= "O";
        8'd5 : tx_str <= " ";
        8'd6 : tx_str <= "R";
        8'd7 : tx_str <= "I";
        8'd8 : tx_str <= "G";
        8'd9 : tx_str <= "U";
        8'd10: tx_str <= "K";
        8'd11: tx_str <= "\r";
        8'd12: tx_str <= "\n";
        default:tx_str <= 8'd0;
    endcase
end

uart_rx#
(
    .CLK_FRE(CLK_FRE),
    .BAUD_RATE(115200)
) uart_rx_inst
(
    .clk                  (sys_clk              ),
    .rst_n                (rst_n                ),
    .rx_data              (rx_data              ),
    .rx_data_valid        (rx_data_valid        ),
    .rx_data_ready        (rx_data_ready        ),
    .rx_pin               (uart_rx              )
);

uart_tx#
(
    .CLK_FRE(CLK_FRE),
    .BAUD_RATE(115200)
) uart_tx_inst
(
    .clk                  (sys_clk              ),
    .rst_n                (rst_n                ),
    .tx_data              (tx_data              ),
    .tx_data_valid        (tx_data_valid        ),
    .tx_data_ready        (tx_data_ready        ),
    .tx_pin               (uart_tx              )
);
endmodule
```

[]{#p76}

[]{#p77}

[]{#p78}

*Translator's note: the listing is reproduced as in the original. In the `SEND` state, `begin` is missing after `else if(tx_data_valid && tx_data_ready)`. The string in the code has no final "E", so the program actually sends "HELLO RIGUK\\r\\n" (13 bytes), as the screenshot in [Section 8.4](#s-8-4) also shows.*

## 8.3 Simulation Program Design and Simulation Results {#s-8-3}

Here we add a serial receive stimulus program, the file tb_uart.v, to simulate UART reception. It sends the data 0xa3 to `uart_rx` of the serial port module. The bits are sent at a baud rate of 115200, with 1 start bit, 8 data bits and 1 stop bit. The simulation code is as follows:

```verilog
module tb_uart();

reg sys_clk_p;
wire sys_clk_n;
reg rst_n;
reg uart_rx;
wire uart_tx;

uart_test uart_test_u0
(
  .sys_clk_p             (sys_clk_p ),
  .sys_clk_n             (sys_clk_n ),
  .rst_n                 (rst_n     ),
  .uart_rx               (uart_rx   ),
  .uart_tx               (uart_tx   )
);

Initial
begin
  sys_clk_p = 0;
  rst_n     = 0;
  #100;
  rst_n = 1;
  #20000;
end
always #2.5 sys_clk_p = ~ sys_clk_p;    //5 ns period, generates the 200 MHz clock source

assign sys_clk_n = ~ sys_clk_p;
parameter        BPS_115200 = 8680;//Duration of one bit
parameter        SEND_DATA = 8'b1010_0011;//Data to send

integer i = 0;
  initial begin
  uart_rx = 1'b1;    //bus idle
  #1000 uart_rx = 1'b0;     //transmit start bit
  for (i=0;i<8;i=i+1)
  #BPS_115200 uart_rx = SEND_DATA[i];     //transmit data bit
  #BPS_115200 uart_rx = 1'b0;     //transmit stop bit
  #BPS_115200 uart_rx = 1'b1;     //bus idle
  end
endmodule
```

[]{#p79}

*Translator's note: the listing is reproduced as in the original. `Initial` must be written `initial`. The testbench drives the stop bit low (`1'b0`), whereas a UART stop bit is high.*

The simulation result is as follows. When the program has received the 8 data bits, `rx_data_valid` becomes active and the data on `rx_data[7:0]` is a3, as shown in the figure below:

![](<RK_15EG_FPGA.assets/p79_img1.png>){width=92%}

## 8.4 Experiment Results {#s-8-4}

1.  Connect the PL_UART interface to the computer with a USB cable.

    []{#p80}

    ![](<RK_15EG_FPGA.assets/p80_img1.jpg>){width=63%}

2.  Find the serial port number, "COM5", in Device Manager.

    ![](<RK_15EG_FPGA.assets/p80_img2.png>){width=81%}

3.  Open the serial port debugging tool. Select "COM5" as the port (choose according to your own setup), set the baud rate to 115200, parity to None, data bits to 8 and stop bits to 1, then click "Open Port". The result is shown in the figure below:

    []{#p81}

    ![](<RK_15EG_FPGA.assets/p81_img1.png>){width=92%}

[]{#p82}

# Chapter 9. RS485 Transmission Test Experiment {#ch-9}

## 9.1 Experiment Principle {#s-9-1}

The UART experiment was described earlier. RS485 uses differential signaling, but it is half-duplex, which means that data can be transmitted in only one direction at a time. The bus has only the differential signals A and B, while the signals connected to the ARM or FPGA are DE (direction select), DI (input signal, TXD) and RO (output signal, RXD).

![](<RK_15EG_FPGA.assets/p82_img1.png>){width=92%}

According to the MAX3485 documentation, in the transmit direction, when DE is 1, that is, when the output is enabled, a DI value of 1 gives 1 and 0 on the differential signals A and B; otherwise they are 0 and 1.

*Translator's note: the original names the MAX3485. The board schematic shows the SP3485EN-L/TR, an equivalent RS485 transceiver; the DE and DI logic described here applies to it as well.*

![](<RK_15EG_FPGA.assets/p82_img2.png>){width=82%}

On the receiving side, when DE is 0 and the difference between A and B is greater than or equal to +0.2 V, RO is 1; otherwise it is 0.

![](<RK_15EG_FPGA.assets/p82_img3.png>){width=83%}

[]{#p83}

## 9.2 Test Program Design {#s-9-2}

Since RS485 is half-duplex, a transmission protocol has to be defined for handshaking. The first byte is set to 8'h55 and marks the start of a data frame. It is followed by the data length, which ranges from 1 to 255 because of the FIFO size limit (256), and then by the data. The format is therefore: start byte 8'h55 + data length + data.

`uart_tx` and `uart_rx` are the same as in the UART experiment; only `uart_test` needs to be modified here. The function we design is as follows. In the initial state DE is set to 0, that is, input, and the program waits for data from the host computer and buffers it in the FIFO, whose size is set to 256. DE is then switched to 1, that is, output, and the received data is read from the FIFO and sent out. Note that the buffered data does not include the start byte 8'h55 or the length.

In the `RCV_HEAD` state, the program checks whether the received data is "55".

```verilog
RCV_HEAD:
     begin
       if (rx_data_valid == 1'b1 && rx_data == 8'h55)
                state <= RCV_COUNT ;
     end
```

In the `RCV_COUNT` state, if the data length is less than 0 (sic: the code checks for a length equal to 0), the program jumps to the `IDLE` state; if it is greater than 0, it enters the data receiving state.

```verilog
RCV_COUNT:
        begin
            if (rx_data_valid == 1'b1)  //record data counter
            begin
                if (rx_data > 0)
                    state <= RCV_DATA ;
                else
                    state <= IDLE ;

                data_count <= rx_data ;
            end
        end
```

In the `RCV_DATA` state, the data is written to the FIFO and the data length is checked; then the RS485 direction is switched to output and the state changes.

```verilog
RCV_DATA:
        begin
            fifo_wren  <= rx_data_valid ;
            fifo_wdata <= rx_data ;

            if (rx_data_valid == 1'b1)
            begin
                if (rx_cnt == data_count - 1)
                begin
                    rx_cnt      <= 8'd0 ;
                    rs485_de    <= 1'b1 ;
                    state       <= WAIT ;
                end
                else
                    rx_cnt <= rx_cnt + 1'b1 ;
            end
        end
```

[]{#p84}

For reliable operation when the bus direction is switched, the `WAIT` state adds a delay of 1 ms for the switchover.

```verilog
WAIT:
   begin
       fifo_wren <= 1'b0 ;
       if (wait_cnt >= CLK_FRE * 1000)
         begin
           wait_cnt <= 32'd0 ;
           state <= SEND_WAIT;
         end else begin
           wait_cnt <= wait_cnt + 32'd1;
         end
   end
```

Next, the data in the FIFO is sent. The `SEND_WAIT` state controls the read enable signal `fifo_rden` and checks whether all the data has been sent; when it has, the program enters the `IDLE` state.

```verilog
SEND_WAIT:
        begin
            if (tx_data_ready == 1'b1)
            begin
                if (tx_cnt == data_count)
                begin
                    tx_cnt          <= 8'd0 ;
                    fifo_rden       <= 1'b0 ;
                    state           <= IDLE ;
                end
                else
                begin
                    fifo_rden       <= 1'b1 ;
                    state           <= SEND ;
                end
            end
            tx_data_valid   <= 1'b0 ;
        end
        SEND:
        begin
            fifo_rden       <= 1'b0 ;
            tx_data_valid   <= 1'b1 ;

            if(tx_data_valid == 1'b1 && tx_data_ready == 1'b1 && tx_cnt < data_count)
            begin
                tx_cnt <= tx_cnt + 8'd1; //Send data counter
                state <= SEND_WAIT ;
            end
        end
```

[]{#p85}

## 9.3 Experiment Results {#s-9-3}

This experiment uses a UGREEN USB-to-RS485 adapter. Wire your own USB-to-RS485 adapter to the development board as follows: connect RS485 terminal A on the board to terminal A of the adapter, and RS485 terminal B on the board to terminal B of the adapter. The wiring is shown in the figure below:

![](<RK_15EG_FPGA.assets/p85_img1.jpg>){width=72%}

[]{#p86}

Open the serial port tool, set the port number and baud rate, and select hexadecimal sending. Start the data to be sent with 8'h55, 8'h08 and click Send; the returned data appears in the receive window. The result is shown in the figure below:

![](<RK_15EG_FPGA.assets/p86_img1.png>){width=80%}

On this basis, the other RS485 channel can be tested as well.

[]{#p87}

# Chapter 10. PL-Side DDR4 Read/Write Test Experiment {#ch-10}

## 10.1 Hardware Introduction {#s-10-1}

The PL side of the development board has two 16-bit DDR4 chips. This makes it much easier to port existing FPGA projects to the ZYNQ system and also provides more bandwidth.

![](<RK_15EG_FPGA.assets/p87_img1.png>){width=65%}

![](<RK_15EG_FPGA.assets/p87_img2.png>){width=65%}

[]{#p88}

## 10.2 Test Program Design {#s-10-2}

### 10.2.1 Creating the DDR4 IP Core {#s-10-2-1}

1.  Create a PL-side DDR4 test project and configure the DDR4 IP. Type "mig" in the search box of "IP Catalog" to quickly find "Memory Interface Generator", and double-click it.

    ![](<RK_15EG_FPGA.assets/p88_img1.png>){width=92%}

2.  Component Name can be changed. Set Controller/PHY Mode to "Controller and physical layer" and Memory Device Interface Speed (ps) to 833, that is, 1200 MHz. Set the reference clock to 200 MHz, that is, 4998 ps (sic: the figure shows 4997), Memory Part to "MT40A512M16HA-083E" and Data Width to 32. Keep the defaults for the other settings and click OK.

    *Translator's note: the board schematic shows MT40A512M16LY-062E. It has the same capacity and organization (512M x 16) and a faster speed grade. The supplied demo project also selects MT40A512M16HA-083E, which matches the 833 ps setting used here.*

    ![](<RK_15EG_FPGA.assets/p88_img2.png>){width=92%}

3.  In the dialog box that opens, click the Generate button to generate the design files of the DDR4 IP.

[]{#p89}

### 10.2.2 Adding the DDR4 Test Code {#s-10-2-2}

The main function of the test code is to write to and read from the DDR4 and compare whether the data read matches the data written. It is not described in detail here; refer to the project code and add it to the Vivado project. Since the DDR has a large number of pins, you can simply copy the pin constraint file provided in the project to constrain the DDR4 pins.

![](<RK_15EG_FPGA.assets/p89_img1.png>){width=64%}

Add `mark_debug` in mem_test.v for debugging. For the detailed procedure, see [the PL "Hello World" LED experiment](#ch-1).

![](<RK_15EG_FPGA.assets/p89_img2.png>){width=92%}

## 10.3 Experiment Results {#s-10-3}

After the bit file is generated, download it to the development board over JTAG. The MIG_1 window shows DDR4 calibration and other information. The calibration information is shown in the figure below:

[]{#p90}

![](<RK_15EG_FPGA.assets/p90_img1.png>){width=92%}

The debug signals can be viewed in hw_ila_1. The DDR test result is as follows:

![](<RK_15EG_FPGA.assets/p90_img2.png>){width=92%}

As shown above, the `error` signal going high is used as the indicator for the full DDR test. The program was run for 24 hours and `error` never went high, which shows that reading and writing the entire DDR works correctly.

In this experiment, Verilog code on the PL side reads and writes the DDR4 directly. The DDR4 can also be configured with an AXI interface, which makes it easy to exchange data with the ARM system.

[]{#p91}

# Chapter 11. IBERT Experiment: GT Transceiver Bit Error Rate Test {#ch-11}

GT transceiver development is something you cannot avoid in FPGA development, and the bit error rate must be tested before the GT transceivers are used. The Vivado software provides a powerful bit error rate tester, IBERT, which can test not only the bit error rate but also the eye diagram. This makes using high-speed transceivers much more convenient. This experiment is a starting point and briefly introduces the use of IBERT.

Testing the bit error rate and the eye diagram with IBERT requires hardware with a transmit/receive loopback. The development board has 4 SFP optical fiber interfaces. In this experiment, the transmit and receive sides of the 4 optical interfaces are connected in pairs to form 4 loopback links, and an eye diagram and bit error rate test is run on the 4 fiber channels at 12.5 Gbps.

## 11.1 Hardware Introduction {#s-11-1}

Testing the bit error rate and the eye diagram with IBERT requires hardware with a transmit/receive loopback. The development board has 4 SFP optical fiber interfaces. In this experiment, the transmit and receive sides of the 4 optical interfaces are connected in pairs to form 4 loopback links. The wiring of the 4 SFP channels on the development board is shown below:

![](<RK_15EG_FPGA.assets/p91_img1.jpg>){width=94%}

[]{#p92}

Optical fiber is usually used for high-speed transmission, so inside Xilinx chips the high-speed transfer goes through a GT BANK. In the 15EG chip, GT BANK signals are usually identified by names starting with MGT. The BANK is shown below:

![](<RK_15EG_FPGA.assets/p92_img1.png>){width=27%}

The figure above shows that one GT BANK contains 4 sets of differential data pairs and two differential clock pairs. The schematic shows that the 15EG has a 156.25 MHz reference clock connected to BANK 129. This 156.25 MHz clock is used as the reference clock of this IBERT experiment. The clock circuit is shown below:

![](<RK_15EG_FPGA.assets/p92_img2.png>){width=92%}

## 11.2 Test Program Design {#s-11-2}

The fiber loopback test uses the IBERT IP core in Vivado to test the eye diagram. The procedure is as follows:

1.  Create a new Vivado project named "ibert\_test".

2.  Search for "ibert" in the "IP Catalog" to find "IBERT Ultrascale GTH" quickly, and double-click it.

    ![](<RK_15EG_FPGA.assets/p92_img3.png>){width=92%}

3.  []{#p93}Change "Component Name" to "ibert", enter 12.5 G for LineRate, and for Refclk (MHz) select the on-board 156.25 MHz clock of the development board.

    ![](<RK_15EG_FPGA.assets/p93_img1.png>){width=92%}

4.  On the "Protocol Selection" tab, use the row of GTH Location QUAD\_129 (note: this option depends on the hardware design; the SFP interfaces of this development board are in BANK 129, so QUAD\_129 is selected). Select "Custom 1 / 12.5 Gbps" for "Protocol Selected" and "MGTREFCLK0 129" for "Refclk Selection".

    ![](<RK_15EG_FPGA.assets/p93_img2.png>){width=92%}

5.  On the "Clock Settings" page, select "QUAD129 0" for "Source" and click "OK" to generate the IP core.

    ![](<RK_15EG_FPGA.assets/p93_img3.png>){width=92%}

6.  After the IP core has been generated, wait a while, then select the IP, right-click it and choose "Open IP Example Design..." to generate a test example for the IP. Many IPs come with a test example.

    []{#p94}

    ![](<RK_15EG_FPGA.assets/p94_img1.png>){width=64%}

7.  Select the path of the test project and click "OK".

    ![](<RK_15EG_FPGA.assets/p94_img2.png>){width=88%}

8.  Vivado automatically generates a project and opens it. On the development board, the SFP interfaces have an additional transmit enable control, so the example has to be modified before it can be used. The hardware circuit is shown below:

    ![](<RK_15EG_FPGA.assets/p94_img3.png>){width=92%}

    The figure above shows that both the transmit side and the receive side of the SFP have an enable control. When the transmit enable is low, the SFP can transmit; when the receive enable is high, the SFP can receive. Because the receive enable signal is already pulled up to a high level through a 4.7K resistor, only the transmit enable signal has to be controlled.

    *Translator's note: the schematic shows no receive enable. The signal in question, SFP1\_LOSS (pin 8, LOS), is an open-drain output of the module that indicates loss of the receive signal; it needs no control.*

    The control program is shown below:

    []{#p95}

    ![](<RK_15EG_FPGA.assets/p95_img1.png>){width=66%}

9.  Add the pin constraints, generate the bit file, and then download it to the FPGA.

## 11.3 Experiment Results {#s-11-3}

1.  Insert the optical modules, connect the 4 optical ports to each other with optical fibers, connect the JTAG download cable and power on the development board. The connection is shown below:

    ![](<RK_15EG_FPGA.assets/p95_img2.jpg>){width=81%}

2.  Download the BIT file to the development board over JTAG. You can see that 4 links are locked, at a speed of 12.5 Gbps. The experiment results are shown below:

    []{#p96}

    ![](<RK_15EG_FPGA.assets/p96_img1.png>){width=58%}

3.  Click "Serial I/O Links"; you can see that Errors is 0 everywhere. If it is not 0, click "Reset" to restart the test.

    ![](<RK_15EG_FPGA.assets/p96_img2.png>){width=92%}

4.  Select any link, right-click it and choose "Create Scan...".

    ![](<RK_15EG_FPGA.assets/p96_img3.png>){width=92%}

5.  Select 2D Full Eye.

    []{#p97}

    ![](<RK_15EG_FPGA.assets/p97_img1.png>){width=58%}

6.  This is the eye diagram obtained with the default configuration. Note: the measured eye diagram may differ between software versions, and using different SFP converters also leads to different eye sizes. The test results are shown below:

    ![](<RK_15EG_FPGA.assets/p97_img2.png>){width=92%}

IBERT provides powerful debugging functions, and this experiment shows only some of them. For more detailed usage, refer to the Xilinx document PG173.

[]{#p98}

# Chapter 12. Implementing the Gigabit UDP Protocol Based on RTL8211 {#ch-12}

## 12.1 Introduction to Gigabit Ethernet and the UDP Protocol {#s-12-1}

### 12.1.1 Introduction to Gigabit Ethernet {#s-12-1-1}

Gigabit Ethernet is a technology built on the basic Ethernet standard. It is fully compatible with the widely used Ethernet and Fast Ethernet, and uses all the technical specifications defined by the original Ethernet standard, including the CSMA/CD protocol, the Ethernet frame, full duplex, flow control and the managed objects defined in the IEEE803.18.3 (sic: IEEE 802.3) standard. As part of Ethernet, Gigabit Ethernet also supports traffic management technologies that ensure quality of service on Ethernet, including IEEE 803.18.1P (sic: IEEE 802.1p) layer 2 priority, the QoS coding bits of layer 3 priority, special services and the Resource Reservation Protocol (RSVP).

Gigabit Ethernet also makes use of IEEE 803.18.1QVLAN (sic: IEEE 802.1Q VLAN) support, layer 4 filtering and gigabit layer 3 switching. Gigabit Ethernet was originally designed as a switching technology that uses optical fiber as the uplink for connections between buildings. Later it came into wide use for server connections and in backbone networks. With the release of the IEEE803.18.3ab (sic: IEEE 802.3ab) standard (the Gigabit Ethernet standard for Category 5 or better unshielded twisted pair), Gigabit Ethernet became suitable for enterprises and institutions of any size.

Gigabit Ethernet has developed into a mainstream network technology. From large enterprises with tens of thousands of people to small and medium-sized enterprises with a few dozen people, Gigabit Ethernet is the first choice of high-speed network technology when building a local area network. Gigabit Ethernet is even replacing ATM technology and becoming the main force in building metropolitan area networks.

*Translator's note: parts of the previous paragraph are repeated several times in the original text; the repetitions are omitted here.*

### 12.1.2 Introduction to the UDP Protocol {#s-12-1-2}

UDP is a transport layer protocol. Its function is to add the most basic services on top of the IP datagram service: multiplexing and demultiplexing, and error detection.

TCP is connection-oriented and needs a three-way handshake to establish a connection before data is transmitted. UDP, in contrast, is connectionless: it does not guarantee delivery or in-order delivery of messages, does not track the connection state and does not need congestion control.

To understand UDP and why it is often called a "null protocol", we first need to look at the Internet Protocol (IP), which sits below the TCP and UDP layers. The main task of the IP layer is to send datagrams from the source host to the destination host based on their addresses. To do this, messages are encapsulated in an IP packet that identifies the source and destination addresses as well as some other routing parameters.

Let us stress once more the meaning of the term datagram mentioned above: the IP layer provides unreliable data transmission, with neither message acknowledgement nor loss notification, and it exposes this unreliability directly to the layer above. If a datagram is lost in transit because a routing node is congested, because of high load or for any other reason, it is up to a protocol above IP to detect this, recover and retransmit the data; of course, only if the upper layer needs this!

The structure of the IPV4 header is as follows:

[]{#p99}

![](<RK_15EG_FPGA.assets/p99_img1.png>){width=73%}

The UDP protocol encapsulates user information in its own packet structure. Its data format is as follows:

![](<RK_15EG_FPGA.assets/p99_img2.png>){width=78%}

*Translator's note: in the original figure both port fields are labelled "source port"; the second one is the destination port and has been corrected.*

As shown in the figure above, the source port and the destination port are added to the UDP datagram. When the IP packet reaches the receiving end, the receiver can unpack the UDP packet, find the corresponding application by the destination port, and then pass the data to the application.

The IP and UDP data formats show that both headers carry a checksum, and both can be used to verify data. Even if an application ignores the UDP checksum, data integrity is not affected; the checksum field is optional. This means that all error detection and correction at the UDP layer can be delegated to checks in the application layer above. In the end, UDP merely provides an "application multiplexing" mechanism on top of the IP layer by embedding the source and destination ports of the applications.

*Translator's note: the IPv4 header checksum covers only the IP header, not the data. If the UDP checksum is not used, the application itself must verify the data.*

From this, the characteristics of UDP are as follows:

No guarantee of message delivery: no acknowledgement, no retransmission, no timeout;

No guarantee of delivery order: no packet sequence numbers, no reordering, no head-of-line blocking;

No tracking of connection state: no need to establish a connection or restart a state machine;

No congestion control: no built-in client (sic: the original sentence breaks off here; presumably "no built-in client or network feedback mechanism").

This example is based on the RTL8211 chip and implements the UDP protocol in pure logic, looping UDP data back to the host-PC software (LOOP).

## 12.2 Test Program Design {#s-12-2}

1.  Create a new Vivado project named "udp\_test".

2.  Add the example code to the Vivado project. After it has been added, you can see the code files in the Design Sources folder. These are the files that implement UDP (open the code files to see the actual code). The program structure is shown below:

    []{#p100}

    ![](<RK_15EG_FPGA.assets/p100_img1.png>){width=69%}

### Hardware connection {.unnumbered .unlisted}

Connect one end of the network cable to the PL Ethernet port of the FPGA development board and the other end to the host PC. After connecting, power on the development board. The connection is shown in the figure below:

![](<RK_15EG_FPGA.assets/p100_img2.jpg>){width=71%}

[]{#p101}

After the FPGA has been powered on, you can check the speed negotiated between the RTL8211 PHY chip and the PC. Taking Windows 11 as an example, the check is done as follows:

1.  Type "Control Panel" in the Start menu and click it to open the Control Panel.

    ![](<RK_15EG_FPGA.assets/p101_img1.jpg>){width=57%}

2.  Click "Network and Internet".

    ![](<RK_15EG_FPGA.assets/p101_img2.png>){width=60%}

3.  Click "Network and Sharing Center".

    ![](<RK_15EG_FPGA.assets/p101_img3.png>){width=78%}

4.  Click "Change adapter settings".

    []{#p102}

    ![](<RK_15EG_FPGA.assets/p102_img1.png>){width=86%}

5.  Double-click the detected network adapter to open its options, as shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p102_img2.png>){width=79%}

6.  As shown in the red box in the figure below, the negotiated speed is 1 Gbps.

    ![](<RK_15EG_FPGA.assets/p102_img3.png>){width=48%}

7.  Change the host PC's IP address according to the IP address used in the design. The destination IP set in the code is 192.168.1.102, so the host PC's IP must be changed to 192.168.1.102. Click "Properties" in the figure below.

    []{#p103}

    ![](<RK_15EG_FPGA.assets/p103_img1.png>){width=44%}

8.  Double-click "Internet Protocol Version 4".

    ![](<RK_15EG_FPGA.assets/p103_img2.png>){width=45%}

9.  []{#p104}Change the IP address; the subnet mask can stay at its default.

    ![](<RK_15EG_FPGA.assets/p104_img1.png>){width=45%}

## 12.3 Experiment Results {#s-12-3}

After the bit file has been generated, download it to the development board over JTAG.

1.  After the download is complete, open cmd and ping the FPGA to check whether the link is up. The ping result is shown below:

    ![](<RK_15EG_FPGA.assets/p104_img2.png>){width=69%}

2.  []{#p105}Then open the network debug assistant and set the local IP, the local port number, the destination IP and the destination port number. The settings window is shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p105_img1.png>){width=74%}

    After these settings, enter "HELLO RK-XCZU15EG" in the network debug assistant and send it as ASCII; the FPGA returns the same characters. The experiment result is shown in the figure below:

    ![](<RK_15EG_FPGA.assets/p105_img2.png>){width=82%}

[]{#p106}

Next, capture the packets of the Ethernet port with Wireshark; the window is shown in the figure below:

![](<RK_15EG_FPGA.assets/p106_img1.png>){width=89%}

Double-click Ethernet in the figure above, or select Ethernet first and then click the blue button in the red box at the top, to start capturing the packets of the local connection. The capture window is shown in the figure below:

![](<RK_15EG_FPGA.assets/p106_img2.png>){width=80%}

In the figure above, row 29 is the ARP request packet sent by the host PC, and row 40 (sic: 30) is the ARP reply packet returned by the development board.

Then send data with the network debug assistant and observe the captured data in Wireshark. The experiment result is shown in the figure below:

![](<RK_15EG_FPGA.assets/p106_img3.png>){width=80%}

Row 112 is the UDP packet sent by the host PC, and row 113 is the UDP packet returned by the development board. Double-click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

[]{#p107}

![](<RK_15EG_FPGA.assets/p107_img1.png>){width=60%}

The figure above shows that the source IP address (the development board's IP address) is 192.168.1.10 and the destination IP address (the PC's IP address) is 192.168.1.102, and that both the source and destination port numbers are 1234. The lower red box in the figure above is the hexadecimal data sent by the development board (without the preamble, SFD and CRC value); the UDP user data corresponds to the ASIC (sic: ASCII) characters "HELLO RK-XCZU15EG" (sic: the capture in the figure shows "HELLOW RIGUKE ZYNQ UTRAL+ 15EG").
