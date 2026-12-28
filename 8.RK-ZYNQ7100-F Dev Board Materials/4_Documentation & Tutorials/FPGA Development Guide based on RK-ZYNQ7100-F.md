---
title: "RK-ZYNQ7100-F FPGA Development Tutorial"
lang: en
---

```{=typst}
#set figure(numbering: none)
```

[]{#p1}

*(Page 1 of the original is the cover page: "RK-ZYNQ7100-F FPGA Development Tutorial". The title is used as the document title above.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description                                                        |
|:--------------|:---------------|:-------------------------------------------------------|
| V0.1    | 2024.10.24 | Initial release                                                    |
| V0.2    | 2025.12.11 | Changed the IBERT reference clock from CLK0 of BANK112 to CLK1 |

[]{#p3}

*(Pages 3-5 of the original hold the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

[]{#p4}

*(Page 4 of the original: table of contents, continued; omitted.)*

[]{#p5}

*(Page 5 of the original: table of contents, continued; omitted.)*

[]{#p6}

# Chapter 1. FPGA LED Flash Design {#ch1}

In every development board tutorial (whether for FPGA, ARM or microcontrollers), lighting an LED is an essential step. As the simplest peripheral on the board, an LED is not just for getting started; it can also be used for things such as debugging signals. Next, we will describe how an LED is lit.

## 1.1 LED Hardware {#ch1-s1}

The PL part of the development board is connected to 4 LEDs, and these 4 LEDs can be driven from the PL side. The schematic of one of the LEDs is shown below. From the schematic and the switching behaviour of the transistor, you can see that the LED lights up when the pin assigned to it is driven high; the other 3 LEDs are driven in the same way.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p6_img1.png>){width=69%}

## 1.2 Creating the Project and Writing the Design Files {#ch1-s2}

Before creating the project, we create folders with the following structure in the directory where we keep our project files. This is for our own convenience during development; readers may change it to suit their own habits:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p6_img2.png>){width=49%}

Here, prj is where the project is stored, rtl is where the design files are stored, sim is where the simulation files are stored, and xdc is where the constraint files are stored.

Next, we double-click Vivado to create our project:

[]{#p7}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p7_img1.png>){width=18%}

This brings up the following screen; choose to create our project:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p7_img2.png>){width=92%}

Click the location in the red box in the figure below to choose our project path, and set the project name to led\_flash:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p7_img3.png>){width=92%}

Here, select our prj folder and click Next to go to the next step:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p7_img4.png>){width=34%}

[]{#p8}

Then keep clicking Next until you reach this screen, which is used to select our device. Because the chip on our development board is the xc7z100ffg900-2, we only need to type the part number into the search box, click it, and continue with Next:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p8_img1.png>){width=92%}

On the next screen, click Finish to complete the creation of the project and enter our development environment:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p8_img2.png>){width=92%}

Next, we add our design file, i.e. our rtl file. To add an rtl file: first click Add Source in the navigation pane on the left -> then select Add or create design sources and click Next -> click Create File -> enter our module name LED and choose where our rtl code is stored -> select the rtl directory mentioned above -> click OK for everything else, and the rtl file is created.

[]{#p9}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p9_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p9_img2.png>){width=92%}

[]{#p10}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p10_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p10_img2.png>){width=46%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p10_img3.png>){width=92%}

[]{#p11}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p11_img1.png>){width=38%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p11_img2.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p11_img3.png>){width=51%}

Code analysis:

```verilog
module LED(
    input        i_clk,
    output [3:0] o_led
);
reg [3: 0]ro_led=0;
```

[]{#p12}

```verilog
reg [15:0]r_cnt =0;
localparam P_MAX_CNT = 50_000_000/2;
assign o_led = ro_led;
always@(posedge i_clk)
begin
    if(r_cnt == P_MAX_CNT - 1)
        r_cnt <= 0;
    else
        r_cnt <= r_cnt + 1;
end
always@(posedge i_clk)
begin
    if(r_cnt == P_MAX_CNT - 1)
        ro_led <= ~ro_led;
    else
        ro_led <= ro_led;
end
endmodule
```

This code is a simple LED flash module written in Verilog. Below is a line-by-line explanation of the code:

1.  `module LED(`: defines a module named LED and starts the module definition.

2.  `input i_clk,`: declares an input signal i\_clk; this is our on-board 50 MHz clock.

3.  `output [3:0] o_led`: declares a 4-bit-wide output port o\_led, used to control the four LEDs.

4.  `reg [3:0] ro_led=0;`: defines a 4-bit-wide register ro\_led, initialised to 0. This register stores the state of the LEDs.

5.  `reg [15:0] r_cnt =0;`: defines a 16-bit-wide register r\_cnt, initialised to 0. This register is used for counting, to generate a timing signal. (sic: a 16-bit counter can only reach 65535, not P\_MAX\_CNT - 1 = 24999999 of the on-board setting; at least 25 bits are needed there.)

6.  `localparam P_MAX_CNT = 50000000/2;`: defines a local parameter P\_MAX\_CNT whose value is 50000000 divided by 2. This parameter sets the maximum value of the counter and thereby controls the LED flash frequency. To save time in simulation we will set it to 5000/2; for the on-board test it is set to the value above.

7.  `assign o_led = ro_led;`: assigns the value of ro\_led to the output port o\_led.

8.  `always@(posedge i_clk)`: a clock-edge-triggered always block, triggered on the rising edge of the clock signal.

9.  `if(r_cnt == P_MAX_CNT - 1)`: checks whether the counter r\_cnt has reached the maximum value minus 1.

10. `r_cnt <= 0;`: if the counter has reached the maximum value minus 1, it is reset to 0.

11. `else r_cnt <= r_cnt + 1;`: if the counter has not reached the maximum value, the counter is incremented by 1.

12. The second `always@(posedge i_clk)`: another clock-edge-triggered always block.

13. `if(r_cnt == P_MAX_CNT - 1)`: again checks whether the counter r\_cnt has reached the maximum value minus 1.

14. `ro_led <= ~ro_led;`: if the counter has reached the maximum value minus 1, the value of ro\_led is inverted, which changes the state of the LEDs.

15. `else ro_led <= ro_led;`: if the counter has not reached the maximum value, the value of ro\_led is kept unchanged.

16. `endmodule`: ends the module definition.

The purpose of this module is that every time the counter r\_cnt reaches the preset maximum value, the state of the LEDs toggles (from on to off, or from off to on).

[]{#p13}

By adjusting the value of P\_MAX\_CNT, the flash frequency of the LEDs can be changed. This module can be used for a simple LED flash test or as a component of a more complex system.

## 1.3 Testbench and Simulation {#ch1-s3}

After designing our RTL function, we need to verify it by functional simulation. Next we show how to set up a simulation test bench in Vivado.

First we click Add Source. This time we do not choose to create design files but to create simulation sources, as shown in the figure, and then click Next:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p13_img1.png>){width=80%}

Then click Create File to create our simulation file:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p13_img2.png>){width=73%}

Now name the file sim\_led and choose the directory where it is stored; here we store it in the sim directory that we created at the beginning:

[]{#p14}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p14_img1.png>){width=53%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p14_img2.png>){width=54%}

Then click Finish to complete the creation of the simulation file.

Next, find the simulation file we created in this directory, right-click it and set it as top. Note that the top must be set under the Simulation Sources directory:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p14_img3.png>){width=45%}

This is how it looks once the top has been set:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p14_img4.png>){width=35%}

Next, double-click the simulation file and enter the following code:

```verilog
module sim_led();
reg clk ;
wire [3:0] led;
```

[]{#p15}

```verilog
initial clk = 0;
always#10 clk = ~clk;

LED LED_inst(
    .i_clk(clk),
    .o_led(led)
);
endmodule
```

First we can see that we define a reg-type clk and a wire-type led. The reason is that the inputs of an instantiated module must be constants or of reg type, while the outputs must be of wire type. Then we initialise the clock to 0 and let it run with a clock frequency of 20 ns (sic: 20 ns is the clock period, i.e. 50 MHz). Next we run our simulation, as shown below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p15_img1.png>){width=42%}

Once the simulation is running, we can observe the signals inside the module as follows:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p15_img2.png>){width=62%}

After adding waveforms, the simulation must be run again to update the added signals:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p15_img3.png>){width=78%}

From the figure below we can see that the time our led needs to go from 1 to 0 is 2500 – 1, which matches the intended function of our program. This concludes the simulation.

[]{#p16}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p16_img1.png>){width=92%}

## 1.4 Synthesis, Place & Route and Bitstream Generation {#ch1-s4}

Synthesis is a key step in Vivado: it converts the register-transfer-level (RTL) code written by the designer in a hardware description language (such as Verilog or VHDL) into a gate-level netlist. This conversion includes logic optimisation, resource allocation and timing adjustment, with the aim of minimising the resource consumption on the FPGA while meeting the performance and timing requirements of the design. Based on the timing constraints and design requirements provided by the designer, the synthesis tool intelligently arranges the logic cells and connections to achieve the best clock frequency and logic paths. In addition, synthesis generates detailed reports, including resource utilisation, timing analysis results and so on; these reports are essential for the subsequent design verification and debugging. In the Vivado interface we click Run Synthesis to start synthesis:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p16_img2.png>){width=50%}

This indicates that synthesis is running:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p16_img3.png>){width=73%}

When synthesis has finished, this window pops up:

[]{#p17}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p17_img1.png>){width=45%}

Next we need to assign the pin constraints: the FPGA does not know in which bank our peripherals are located or what their voltage is, so we need to constrain them. First we click Open Synthesized Design and find the I/O Ports tab at the bottom:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p17_img2.png>){width=92%}

Then, according to the schematic, constrain Package Pin and I/O Std. When the assignment is done, press Ctrl + S to save, name the file led, and as the save location choose the xdc folder in the project directory:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p17_img3.png>){width=40%}

[]{#p18}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p18_img1.png>){width=56%}

Next, place and route can start.

Place and route is a key step in the FPGA design flow: it maps the logic cells of the gate-level netlist obtained from synthesis onto physical locations of the FPGA chip and makes the electrical connections between these locations, while optimising the physical locations of the logic cells and the connection paths to meet the performance and timing requirements of the design. During this process Vivado performs a design rule check (DRC) and a timing violation check (TCL) (sic: Tcl is the Vivado scripting language, not a check), to ensure that place and route complies with the design rules and timing requirements of the FPGA. If timing violations are found, the placement or routing may have to be adjusted again, or the design may even have to go back to the synthesis stage for optimisation. In the tab on the right we select Run Implementation:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p18_img2.png>){width=44%}

Place and route is now running:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p18_img3.png>){width=52%}

When place and route has completed, we directly choose to generate the bitstream:

[]{#p19}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p19_img1.png>){width=30%}

The bitstream is now being generated:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p19_img2.png>){width=51%}

## 1.5 On-board Verification {#ch1-s5}

1.  When the bitstream has been generated successfully, select Open Hardware Manager:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p19_img3.png>){width=38%}

2.  Connect the hardware as shown in the figure below: connect the debug port to the computer via Type-C, plug the power cable into the power connector of the FPGA board and press the switch:

    []{#p20}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p20_img1.jpg>){width=92%}

3.  Open Hardware Manager to enter this screen:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p20_img2.png>){width=92%}

4.  Click Open target -> Auto Connect:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p20_img3.png>){width=70%}

5.  Then click Program device to download the bitstream:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p20_img4.png>){width=77%}

6.  []{#p21}Select our bit file, then choose to download (Program):

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p21_img1.png>){width=92%}

7.  When the program has finished downloading, you can see that the fan starts running and the 4 LEDs start flashing:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p21_img2.jpg>){width=92%}

[]{#p22}

# Chapter 2. Running LED Test {#ch2}

## 2.1 Running LED Principle {#ch2-s1}

Running lights and breathing lights are two common LED lighting effects, widely used in electronics and decoration. Their working principles are described in detail below:

### Running LED principle {.unnumbered .unlisted}

A running light usually means a group of LEDs that light up one after another, creating a flowing effect. It works as follows:

1.  **Sequential lighting**: the running light lights each LED in turn through a control circuit. For example, with 8 LEDs, they light up one after another in the order 1-2-3-4-5-6-7-8.

2.  **Timing control**: the time for which each LED is lit can be controlled by a timer or counter. When the timer reaches the preset value, the currently lit LED goes out and the next LED lights up.

3.  **Looping**: after the last LED has lit, lighting can start again from the first LED, creating a looping effect.

4.  **Direction control**: the running light can flow in one direction or in both directions. When flowing in both directions, the LEDs can light in reverse order 8-7-6-5-4-3-2-1, or forward and reverse alternately.

5.  **Speed control**: the speed of the running light can be controlled by adjusting the period of the timer; the shorter the period, the higher the rate at which the LEDs light up and the faster the running light flows.

## 2.2 Creating the Project and Writing the Design Files {#ch2-s2}

Following the earlier steps, open Vivado and create the project, then create our RTL design file. Click Add Source -> select the option the arrow points to, to add or create design sources, and click NEXT -> in the next screen select create file -> enter the module name in the second line and select the directory for the design file in the third line -> select the rtl folder under the corresponding project folder to store the design files; finally complete the creation of the design file.

As this is the same as in the previous section, it is not repeated here. The result after adding the file is shown below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p22_img1.png>){width=60%}

The code analysis follows:

```verilog
module led_run(
    input        i_clk ,
    output [3:0] o_led
);
reg [3: 0]ro_led = 4'b0001;
reg [15:0]r_cnt  = 16'd0;
localparam P_MAX_CNT = 50_000_000/2;
```

[]{#p23}

```verilog
assign o_led = ro_led;
always@(posedge i_clk)
begin
    if(r_cnt == P_MAX_CNT - 1)
        r_cnt <= 0;
    else
        r_cnt <= r_cnt + 1;
end
always@(posedge i_clk)
begin
    if(r_cnt == P_MAX_CNT - 1 && ro_led == 4'b1000)
        ro_led <= 4'b0001;
    else if(r_cnt == P_MAX_CNT - 1)
        ro_led <= ro_led << 1;
    else
        ro_led <= ro_led;
end
endmodule
```

The function of this Verilog module led\_run is to implement a simple running LED (marquee) effect. It uses two always blocks to light the four LEDs in sequence:

1.  The first always block does the counting: when the counter r\_cnt reaches the preset maximum value P\_MAX\_CNT (sic: the code compares with P\_MAX\_CNT - 1), the counter is reset to 0; otherwise the counter is incremented.

2.  The second always block controls the state of the LEDs. Each time the counter r\_cnt reaches the maximum value, the value of the ro\_led register is shifted left by one bit, so that the LEDs light up in sequence. After all LEDs have been lit once (i.e. when ro\_led is `4'b1000`), ro\_led is reset to `4'b0001` and a new round starts.

In this way the four LEDs light up one after another, forming a looping running-light effect.

## 2.3 Testbench Design and Simulation Results {#ch2-s3}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p23_img1.png>){width=92%}

Running the simulation as in the previous section, we can observe that led keeps cycling 1->2->4->8, producing the running-light effect.

[]{#p24}

## 2.4 Synthesis, Place & Route and Bitstream Generation {#ch2-s4}

Since the pins are exactly the same as in the previous section, simply follow the steps of the previous section.

## 2.5 On-board Verification {#ch2-s5}

Following the steps of the previous section, program the bitstream into the FPGA and observe the result: you can see the LEDs shifting right in a loop.

[]{#p25}

# Chapter 3. Key-Controlled LED Test {#ch3}

## 3.1 Creating the Project and Writing the Design Files {#ch3-s1}

Following the earlier steps, open vivado and create the project, then create our RTL design file. Click Add Source -\> select the option the arrow points to (add or create design sources) and click NEXT -\> in the next window choose create file -\> enter the module name in the second row and select the directory where the design file is stored in the third row -\> select the rtl folder under the corresponding project folder to store the design file, and finally complete the creation of the design file.

### Code analysis {.unnumbered .unlisted}

This is a module named button\_filter. It mainly filters the input button signal (i\_button) and outputs the filtered button signal (o\_button).

Its working principle is to delay the input button signal through several registers (one clock cycle per stage) and to use a counter (r\_cnt). When the button signal differs between two consecutive stages (i.e. a level change may have occurred, for example when the button is pressed or released), the counter is loaded with a count value corresponding to about 40 milliseconds (the value set by P\_40MS\_CNT, converted, is roughly the number of clock cycles in 40 ms). Then, while the counter is not 0, it is decremented by 1 every cycle; when it has counted down to 1, the button signal value delayed by two stages (r\_button\_2\` (sic: r\_button\_2d)) is assigned to the final output ro\_button (i.e. o\_button).

The overall purpose is to debounce the button signal, avoiding misjudgement caused by the level bounce that occurs at the moment a mechanical button is pressed or released, and to provide a relatively stable and reliable button state signal for the downstream circuits or modules.

```verilog
module button_filter(
    input  i_clk    ,
    input  i_button ,
    output o_button
);
reg r_button_1d = 1;
reg r_button_2d = 1;
reg ro_button  = 1;
reg [15:0] r_cnt;
localparam P_40MS_CNT = 20000000;
assign o_button = ro_button;
always@(posedge i_clk)
begin
    if(r_button_1d != r_button_2d)
        r_cnt <= P_40MS_CNT - 1;
    else if(r_cnt > 0)
        r_cnt <= r_cnt - 1;
    else
        r_cnt <= r_cnt;
end
always@(posedge i_clk)
begin
    r_button_1d <= i_button;
```

[]{#p26}

```verilog
    r_button_2d <= r_button_1d;
end
always@(posedge i_clk)
begin
    if(r_cnt == 1)
        ro_button <= r_button_2d;
end
endmodule
```

Top module: the main function of the button\_led module is to receive the clock signal i\_clk and the 4-bit button input signal i\_button, filter each of these 4 button inputs separately (by instantiating 4 button\_filter modules), and output the inverted filtered button signals to the 4-bit o\_led port. This controls the corresponding LEDs on and off, so that the LED display changes according to the button operation, while the filtering removes the effect of button bounce.

```verilog
module button_led(
    input  i_clk    ,
    input  [3:0] i_button ,
    output [3:0] o_led
);
wire [3:0]  w_button;
genvar i;
generate
    for(i = 0;i < 4;i = i + 1) begin:button_filter_gen
        button_filter button_filter_u0(
            .i_clk    (i_clk      ),
            .i_button (i_button[i]    ),
            .o_button (w_button[i]   )
        );
        assign o_led[i] = ~w_button[i];
    end
endgenerate

endmodule
```

## 3.2 Synthesis, Place & Route and Bitstream Generation {#ch3-s2}

As in the previous lesson, after synthesis assign the pins of the keys, the clock and the LEDs, as shown in the figure below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p26_img1.png>){width=92%}

[]{#p27}

When this is done, simply run place & route and generate the bitstream.

## 3.3 On-board Verification {#ch3-s3}

On the board you can observe that while a key is pressed the LED stays lit, and after the key is released the LED goes out.

[]{#p28}

# Chapter 4. Clock\_Wizard Tutorial {#ch4}

Background: for an FPGA, the most obvious difference from a CPLD is that an FPGA mainly uses sequential logic, and the heart that drives sequential logic is our clock. For an FPGA, the clock can be a fixed clock output by an external crystal oscillator, such as the 50 MHz crystal on this board and the 156.25 MHz crystal used as the reference clock of the GT transceivers; or a clock chip can generate clocks of different frequencies for the FPGA. Whichever way is used, the clock has to enter through the dedicated clock pins of the FPGA, such as MRCC and SRCC. The incoming clock is only 50 MHz, but what should we do if we want our circuit to run at a higher or a lower frequency? Below we introduce the first IP core we need: CLOCK\_WIZARD, which can provide us with clocks of different frequencies.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p28_img1.png>){width=92%}

## 4.1 IP Core Introduction {#ch4-s1}

1.  First create our folders and our project as described in the previous lesson, then click here to open our IP selection interface. As you can see, this interface contains all kinds of IP. These are functional modules that XILINX provides to developers, similar to libraries in the C language: we only need to instantiate the corresponding IP core to get the corresponding function, without writing the RTL ourselves, which greatly improves our development efficiency:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p28_img2.png>){width=45%}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p28_img3.png>){width=92%}

2.  Next, enter CLOCK\_WIZARD in the search box and double-click it to open the IP configuration interface:

    []{#p29}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p29_img1.png>){width=92%}

    Let us first look at the first row: the clock monitor is a tool for tracking and managing the clock signal inputs of the Clocking Wizard, and it can monitor up to four clock sources at the same time. It mainly targets the input signals of advanced clock generation blocks such as the MMCM (multi-purpose clock management module) or the PLL (phase-locked loop).

    The monitor has several functions, including:

    a.  Detecting any change in the clock frequency.

    b.  Identifying jitter in the clock signal.

    c.  Sensing an interruption or stop of the clock signal.

    In addition, the clock monitor lets the user set a specific tolerance value, so that a warning is issued when the clock frequency goes outside this set range. For example, if the user wants to receive an error indication when the clock frequency deviates by more than 1 MHz, 1 MHz must be set as the tolerance threshold.

    This tool is extremely useful for system debugging and for real-time monitoring of clock performance; especially in applications with very high clock-stability requirements, the clock monitor helps maintain the stability and reliability of the system. We do not need it here, so we leave it unchecked.

    Next we look at the second row: here we select the clocking component we need. The MMCM is a digital phase-locked loop with fractional division, while the PLL is an analog phase-locked loop without fractional division. In later use we use the MMCM as our frequency-division component by default.

    The third row selects the functions we need from our IP core:

    a.  **Frequency Synthesis:**

        Allows output clocks with different frequencies to be generated. This is the function we use, so it must be checked.

    b.  **Phase Alignment:**

        Allows the phase of the output clock to be locked to a reference, such as an input clock pin of the device. Phase alignment ensures synchronisation between different clock domains. We need to check this one as well.

    c.  **Dynamic Reconfiguration:**

        Allows the programming of the primitives to be changed after the device has been configured. When this option is selected, the AXI4-Lite interface is used by default to reconfigure the clocking primitives.

        This provides greater flexibility and maintainability, allowing the system to adapt to different operating conditions or to recover from faults at run time. We do not need it here, so we leave it unchecked.

    d.  **Balanced**

        By selecting the balanced mode, the software automatically selects the correct bandwidth to optimise jitter performance.

        This helps reduce jitter in the clock signal while keeping the system stable, improving system performance. Here we select the balanced mode by default. For the other functions, refer to the official XILINX manual PG-065.

    []{#p30}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p30_img1.png>){width=77%}

3.  Below is the input clock of our IP core; enter the frequency of the clock we want to divide at the arrow:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p30_img2.png>){width=92%}

    **Important: if our clock pin is single-ended, select Single ended clock capable pin as the Source; if our clock pin is differential, select Differential clock clock capable pin (sic: Differential clock capable pin).**

4.  Next we set the divided output clocks. Here we choose to generate 4 different clock frequencies and observe the IP outputs by simulation. Phase(degress) (sic: Phase (degrees)) adjusts the phase of the output clock and can be used to delay the clock; Duty Cycle sets output clocks with different duty cycles. We keep both at their defaults.

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p30_img3.png>){width=77%}

5.  Clocking Feedback

    The feedback options can only be selected when phase alignment is enabled. If phase alignment is not enabled, the output feedback is connected directly to the input feedback. For designs with phase alignment enabled, if you want the insertion delay of the feedback path to match CLK\_OUT1, select Automatic Control On-Chip. If the feedback path is external, you can select user-controlled feedback: if the whole feedback path is inside the FPGA, select On-Chip; if part of the path is outside the FPGA, select Off-Chip. For designs that need external feedback and the associated I/O logic, select Automatic Control Off-Chip; in this mode, single-ended or differential feedback can be selected. The clocking wizard generates the clocking IP core logic as well as the logic needed to route the feedback signal to the I/O. Here we keep the default.

    **Note: when you select the UltraScale PLL, the clock feedback options cannot be selected.**

    []{#p31}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p31_img1.png>){width=33%}

6.  Here we leave reset unchecked, but the locked signal must be checked: the locked signal goes high only after the phase-locked loop has locked, and it is usually used for the global reset of our circuit. Keep everything else at the defaults.

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p31_img2.png>){width=54%}

At this point our IP core is configured. Next we generate our IP: click OK.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p31_img3.png>){width=36%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p31_img4.png>){width=35%}

There are two options for generating the IP. In Global mode every synthesis run has to synthesize all the IP files, whereas IP generated in OOC mode does not need to be synthesized in the synthesis stage, which greatly saves development time. Here we choose OOC mode.

[]{#p32}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p32_img1.png>){width=38%}

After generation, find our instantiation template file under the IP Sources tab, in preparation for the simulation that follows.

## 4.2 Testbench and Simulation {#ch4-s2}

The following is our test code:

```verilog
module sim_pll();
reg clk;
initial clk = 0;
always#10 clk = ~clk;
wire w_clk_100M ;
wire w_clk_200M ;
wire w_clk_300M ;
wire w_clk_25M  ;
wire w_locked   ;
clk_wiz_0 clk_wiz_0
(
 .clk_out1 (w_clk_100M),
 .clk_out2 (w_clk_200M),
 .clk_out3 (w_clk_300M),
 .clk_out4 (w_clk_25M ),
 .locked   (w_locked  ),
 .clk_in1  (clk       )
);
endmodule
```

As with the earlier simulation template, we define a clk register to generate the clock stimulus. The clock period here is 20 ns, i.e. 50 MHz, which matches the input of our pll. Then we define the outputs as wire type to bring the signals out of the ip core so that we can observe them. The locked signal is the pll lock signal: only after this signal goes high are the clocks we generate valid, and in projects we usually use this signal as part of the global reset.

## 4.3 Results {#ch4-s3}

Next, run the simulation, add the signal waveforms and observe our signal waveforms.

[]{#p33}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p33_img1.png>){width=84%}

Below is the waveform we obtained from the simulation. So how do we confirm that the clock frequencies we generate are correct?

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p33_img2.png>){width=92%}

We can move the yellow line to the left edge of the clock, as in the figure below, and then click at the arrow to place a marker; the blue marker line now shows the current time. Next we place a marker at the end of one period of each clock frequency; the time obtained minus our start time is the duration of one period, as follows:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p33_img3.png>){width=92%}

The start of one period of all clocks is now marked, at a time of 2190.000ns.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p33_img4.png>){width=92%}

This is the end time of the 300M clock: one period lasts 2193.333-2190.000 = 3.333ns, so the time agrees with the clock frequency.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p33_img5.png>){width=92%}

Likewise, one period of the 200M clock lasts 2195.000-2190.000 = 5ns, which is correct. Readers can calculate and verify the other clocks themselves; we do not go into further detail here.

[]{#p34}

## 4.4 Summary {#ch4-s4}

If you want to output waveforms of other frequencies, you can change the clock output to clk\_out2, clk\_out3 or clk\_out4 of clk\_wiz\_0. You can also change clk\_out4 of clk\_wiz\_0 to the frequency you want. Note here as well that, because the clock output is obtained from the PLL's multiplication and division factors applied to the input clock signal, not every clock frequency can be generated exactly by the PLL; however, the PLL automatically calculates the closest achievable output frequency for you. Also note that some users' oscilloscopes have too low a bandwidth and sampling rate, so when high-frequency clock signals are measured the high-frequency components are attenuated too much and the measured waveform amplitude becomes lower.

[]{#p35}

# Chapter 5. RAM Read/Write Test {#ch5}

## 5.1 IP Introduction {#ch5-s1}

Before we look at the RAM IP core: memories are broadly divided into random-access memory (RAM) and read-only memory (ROM), and random-access memory includes static RAM and dynamic RAM. Static RAM does not lose its stored data as long as it is powered; dynamic RAM, while powered, must additionally refresh the stored data at the intervals it requires so that the stored data is not lost. The RAM inside an FPGA exists in the form of static memory and generally includes single-port RAM (Single Port RAM, abbreviated SP RAM), simple dual-port RAM (Simple Dual Port RAM, abbreviated SDP RAM, also called pseudo dual-port RAM) and true dual-port RAM (True Dual Port RAM, abbreviated TDP RAM). Static RAM is characterised by a relatively small storage capacity but very high read/write speed. It is a very important component in both FPGA and ASIC designs; one could say that look-up tables, registers, combinational logic and static RAM make up the whole digital-circuit system, which shows how important static RAM is. The RAM used in this experiment is static RAM. Let us look at the characteristics and differences of the several kinds of static RAM:

Table: Table 5-1 Differences between the static RAM types {#tbl-5-1}

| RAM type | Description | Number of read/write ports | Number of address ports |
|------|----------------------|----|----|
| Single-port RAM | Allows read/write access to the memory through one port. Has only one set of data bus, address bus, clock signal and read/write enable signals. | 1 | 1 |
| Pseudo dual-port RAM | Provides two ports, A and B; port A can only be used for write access and port B only for read access. Has two sets of data buses, address buses, clock signals and read/write enable signals. | 1 | 2 |
| True dual-port RAM | Provides two ports, A and B; both ports can be used for read and write access to the memory. Has two sets of data buses, address buses, clock signals and read/write enable signals. | 2 | 2 |

As the table shows, single-port RAM has only one port for reading and writing, i.e. reads and writes can only go through this one port. Pseudo dual-port RAM also has two ports that can be used for reading and writing, but one of them can only read and not write, and the other can only write and not read. True dual-port RAM has two ports that can be used for reading and writing, and both ports can either read or write.

In FPGA designs, RAM is mainly used to store programs and data; in practice, RAM is generally used as temporary storage for key data. Next we briefly introduce the RAM IP core in Vivado.

The Block Memory Generator IP core that comes with the Vivado software (abbreviated BMG, i.e. a block RAM generator) can be configured to generate RAM or ROM. RAM is a random-access memory: not only can the stored data be read out, the stored data can also be modified. ROM is a read-only memory, which means that the data must be written into the ROM in advance, before the ROM is used; during operation data can only be read out, not written. Note that the RAM or ROM generated by this configuration uses the BRAM resources inside the FPGA (Block RAM, i.e. block random-access memory: dedicated RAM block resources that the FPGA vendor adds to the FPGA in addition to the logic resources); when it is configured as ROM, only the read data port of the embedded BRAM is used. This chapter shows you how to configure the BMG IP core as RAM.

[]{#p36}

## 5.2 Creating the Project and Writing the Design Files {#ch5-s2}

Following the earlier steps, open vivado and create the project, then create our RTL design file. Click Add Source -\> select the option the arrow points to (add or create design sources) and click NEXT -\> in the next window choose create file -\> enter the module name in the second row and select the directory where the design file is stored in the third row -\> select the rtl folder under the corresponding project folder to store the design file, and finally complete the creation of the design file.

IP configuration:

First select true dual-port ram: one port is used to write data and the other port to read data. For the algorithm type, Minimum Area is sufficient.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p36_img1.png>){width=92%}

In the second tab, select the write and read widths, both 8; you can also choose different write and read widths for width conversion. For the write/read depth, 1024 is sufficient. Select No Change as the mode, and untick the output register (Primitives Output Register) and the core register (Core Output Register); the read latency is then 1 clk. If both of these are ticked, the read latency is 3 clk.

[]{#p37}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p37_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p37_img2.png>){width=92%}

[]{#p38}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p38_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p38_img2.png>){width=92%}

Next we select an ila to capture the data read out of the bram.

[]{#p39}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p39_img1.png>){width=92%}

For the interface select native, for the probes select one, and for the capture depth select 1024, because our bram depth is 1024.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p39_img2.png>){width=92%}

Select 64bit as the output width; the width chosen here only needs to be larger than the total width of the signals we need to capture.

[]{#p40}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p40_img1.png>){width=92%}

The following code controls the reading and writing of the ram with the keys: key\[0\] controls writing and key\[1\] controls reading, and the read enable can only go high once the write enable is high. Pressing key 1 turns on the write-port enable and makes the write address and the write data self-incrementing. Because we chose an address depth of 1024 for the bram, once 1024 data words have been written the write data and the write address stay unchanged (sic: in the code only r\_wr\_addr holds at 1023; r\_wr\_data keeps counting, but r\_wr\_en drops to 0 at address 1023), so the bram data does not change even though the write enable is on. Then press the read-enable key and you can see the incrementing numbers being read out.

```verilog
module dp_ram(
    input       i_clk ,
    input [1:0] i_key
);
wire [1:0] w_button;
reg [1:0] r_button;
genvar i;
generate
    for(i = 0;i < 2;i = i + 1) begin:button_filter_gen
        button_filter button_filter_u0(
            .i_clk    (i_clk      ),
            .i_button (i_key[i]    ),
            .o_button (w_button[i]   )
        );
    end

endgenerate
reg  r_wr_tri=0;
reg  r_rd_tri=0;
```

[]{#p41}

```verilog
always@(posedge i_clk)
begin
    if(r_wr_tri || ~w_button[0])
       r_wr_tri <= 1;
    else
       r_wr_tri <= r_wr_tri;
end
always@(posedge i_clk)
begin
    if(r_rd_tri || r_wr_tri &&  ~w_button[1])
       r_rd_tri <= 1;
    else
       r_rd_tri <= r_rd_tri;
end
reg        r_wr_en  =0;
reg [9: 0] r_wr_addr=0;
reg [7: 0] r_wr_data=0;
reg [9: 0] r_rd_addr=0;
wire [7: 0] w_rd_data;
always@(posedge i_clk)
begin
    if(r_wr_addr == 1023)
        r_wr_addr <= r_wr_addr;
    else if(r_wr_tri)
        r_wr_addr <= r_wr_addr + 1;
    else
        r_wr_addr <= 0;
end
always@(posedge i_clk)
begin
    if(r_wr_tri)
        r_wr_data <= r_wr_data + 1;
    else
        r_wr_data <= 0;
end
always@(posedge i_clk)
begin
    if(r_rd_addr == 1023)
        r_rd_addr <= r_rd_addr;
    else if(r_rd_tri)
        r_rd_addr <= r_rd_addr + 1;
end
always@(posedge i_clk)
begin
```

[]{#p42}

```verilog
    if(r_wr_addr == 1023)
        r_wr_en <= 0;
    else if(r_wr_tri)
        r_wr_en <= 1;
end
blk_mem_gen_0 blk_mem_gen_0 (
  .clka     (i_clk    ),
  .ena      (r_wr_tri ),
  .wea      (r_wr_en  ),
  .addra    (r_wr_addr),
  .dina     (r_wr_data),
  .douta    (),
  .clkb     (i_clk    ),
  .enb      (r_rd_tri ),
  .web      (0        ),
  .addrb    (r_rd_addr),
  .dinb     (0        ),
  .doutb    (w_rd_data)
);
ila_0 ila_0 (
  .clk(i_clk), // input wire clk
  .probe0({
    r_wr_tri ,
    r_wr_en  ,
    r_wr_addr,
    r_wr_data,
    r_rd_tri,
    r_rd_addr,
    w_rd_data
  }) // input wire [63:0] probe0
);

endmodule
```

We then bind the pins after synthesis and complete place & route and bitstream generation.

## 5.3 On-board Verification {#ch5-s3}

Program the code into the fpga; the ila window pops up automatically. We now need to select our trigger signal: click at the red box below.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p42_img1.png>){width=29%}

[]{#p43}

Select r\_wr\_tri and select 1 as the trigger value, which means that signal capture is triggered when r\_wr\_tri is 1.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img1.png>){width=19%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img2.png>){width=92%}

Now click the trigger button: it shows that it is waiting. If we never press key 1, the trigger keeps waiting until we press key 1.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img3.png>){width=92%}

After key 1 is pressed, the bram write is completed; you can see that the data address and the data are written into the bram at the same time.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img4.png>){width=92%}

Next we choose to trigger on the bram read function; select the following trigger signal and trigger mode:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img5.png>){width=92%}

Press key 2 to perform the bram read; you can see that the bram read address and the read data are 1 clock cycle apart. This is a property of the bram.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p43_img6.png>){width=92%}

## 5.4 Summary {#ch5-s4}

In this lesson we gained a first understanding of the bram resources, configured the IP of a true dual-port ram, implemented read/write control of a true dual-port bram and made first use of the ila. You can see that the ila is very convenient when we debug a program; readers who want to learn more can study the official manuals.

[]{#p44}

# Chapter 6. ROM Read/Write Test {#ch6}

## 6.1 IP Introduction {#ch6-s1}

The ROM IP is the same IP as the RAM IP of the previous chapter; only a different mode is selected, so it is not described again here.

## 6.2 Creating the Project and Writing the Design Files {#ch6-s2}

Following the earlier steps, open vivado and create the project, then create our RTL design file. Click Add Source -\> select the option the arrow points to (add or create design sources) and click NEXT -\> in the next window choose create file -\> enter the module name in the second row and select the directory where the design file is stored in the third row -\> select the rtl folder under the corresponding project folder to store the design file, and finally complete the creation of the design file.

First we need to create the ROM IP core. As in the previous section, find the block ram IP by searching in the IP Catolog (sic: IP Catalog). Double-click the IP to configure it: first name the IP sp\_rom\_wave -\> select Single Port ROM and keep the other settings of the basic page at their defaults -\> in Port A Options set the width we need; in this section we set a width of 8bit and a depth of 1024. Keep the rest at the defaults -\> then, in the Other Options tab, find the place where our coe file is added and select the path where our coe file is located -\> finally click OK at the bottom right, select OOC (out-of-context) synthesis and wait until it has finished.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p44_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p44_img2.png>){width=92%}

[]{#p45}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p45_img1.png>){width=92%}

Next we write our rtl code. By reading the coe file data stored in the single-port rom, we observe whether the output waveform has the properties of a sine wave. The coe file can be generated with python/matlab scripts; interested readers can find the code of coe.py in the python folder in the directory and study it, so we do not go into detail here. Before writing the rtl code, as in the previous section, we find our instantiation template in the file at the arrow, copy the instantiation template into our design file, connect the required signals, tie unneeded input signals to 0 and leave unneeded output signals unconnected.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p45_img2.png>){width=88%}

Below is the design code of the whole program. Its content is basically the same as the ram read operation of the previous section: the read enable is controlled through a VIO and the output signal is captured with an ILA for observation, so it is not explained again. The only difference is that the rom can only be read.

```verilog
module sp_rom_wave(
    input i_clk
);
wire w_rden;
reg  [9:0] r_addr;
wire [7:0] w_data;
vio_0 vio_0 (
  .clk       (i_clk ),
  .probe_out0(w_rden)
);
sp_rom_wave sp_rom_wave_inst (
  .clka  (i_clk),
  .ena   (w_rden),
  .addra (r_addr),
  .douta (w_data)
);
ila_0 ila_0 (
    .clk   (i_clk),
    .probe0(w_data)
```

[]{#p46}

```verilog
);
always@(posedge i_clk)
begin
    if(r_addr == 1023)
        r_addr <= 0;
    else if(w_rden)
        r_addr <= r_addr + 1;
end
endmodule
```

## 6.3 Testbench Design and Simulation Results {#ch6-s3}

Following the method of the previous section, create a simulation file named sim\_sp\_rom\_wave and observe the waveform of w\_data while repeatedly changing the read enable. Its code is as follows:

```verilog
module sim_sp_rom_wave();
reg clk , rden;
wire [7:0]w_data;
initial begin
    clk = 0;
    rden = 0;
    #2000;
    rden = 1;
    #2000;
    rden = 0;
    #2000;
    rden = 1;
end
always #5 clk = ~clk;
sp_rom_wave sp_rom_wave_inst(
    .i_clk  (clk ),
    .i_rden (rden),
    .o_data (w_data)
);
endmodule
```

Run the simulation, set w\_data to unsigned decimal and set the waveform to an analog waveform. You can observe that while rden is high the output signal is a sine wave, and after rden stops being high the last data value is held.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p46_img1.png>){width=92%}

Note that I added input and output ports for the simulation. This is because in simulation we can generate the read enable with the stimulus file, whereas on the board we cannot connect to the on-board peripherals, so we use a vio to emulate the read enable and the ila captures our data output.

[]{#p47}

## 6.4 Synthesis, Place & Route and Bitstream Generation {#ch6-s4}

Following the previous section, complete synthesis step by step, constrain the voltage and location of the input pin of the clock signal, and then generate the bitstream directly; vivado then automatically performs place & route and bitstream generation for us.

## 6.5 On-board Verification {#ch6-s5}

After the program has been flashed, the debug window pops up automatically. Select our vio window; you can see that the read enable is 0 at this point.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p47_img1.png>){width=83%}

If we now trigger signal capture, we can see that the data is 0.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p47_img2.png>){width=92%}

Set the read enable to 1.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p47_img3.png>){width=73%}

Set the waveform to an analog waveform of unsigned numbers and you can see that the data read out is a sine wave.

[]{#p48}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p48_img1.png>){width=92%}

## 6.6 Summary {#ch6-s6}

In this experiment we briefly learned how to use a single-port ram (sic: single-port ROM) and successfully generated a sine signal. In fact, when we drive a dac, the dds module works in a similar way; readers who want to learn more can look up material online.

[]{#p49}

# Chapter 7. FIFO Read/Write Test {#ch7}

## 7.1 IP Introduction {#ch7-s1}

A FIFO is essentially a first-in, first-out data buffer built from RAM plus read/write control logic. It differs from an ordinary RAM memory in that a FIFO has no external read/write address lines, which makes it very simple to use. However, a FIFO can only write data sequentially and read data out in the same order; its data address is advanced by 1 automatically by the internal read/write pointers, and it cannot read or write a specific address selected by address lines as an ordinary memory can. Precisely because of this property, a FIFO does not suffer from the read/write conflicts that a RAM can have.

According to the clock domains a FIFO works in, FIFOs can be divided into synchronous FIFOs and asynchronous FIFOs. A synchronous FIFO is one whose read clock and write clock are the same clock; reads and writes take place at the same clock edge. It is often used as a temporary buffer when the data-processing bandwidths of the two sides differ. An asynchronous FIFO is one whose read and write clocks differ and are independent of each other; it is generally used to pass data signals across clock domains.

Since the FIFO is the most widely used IP, you should have a basic understanding of its common parameters:

1.  FIFO width: the data bit width N of one FIFO read or write operation.

2.  FIFO depth: how many N-bit-wide data words the FIFO can store.

3.  Almost-empty flag: almost_empty, the FIFO is about to be read empty.

4.  Empty flag: empty, a signal sent by the FIFO status circuit when the FIFO is empty, to stop read operations from continuing to read data out of the FIFO and thus reading invalid data.

5.  Almost-full flag: almost_full, the FIFO is about to be written full.

6.  Full flag: full, a signal sent by the FIFO status circuit when the FIFO is full, to stop write operations from continuing to write data into the FIFO and thus causing an overflow.

7.  Write clock: the clock followed when writing to the FIFO; triggered on the rising edge of each clock.

8.  Read clock: the clock followed when reading from the FIFO; triggered on the rising edge of each clock.

9.  Programmable full threshold: determines when the programmable full signal becomes valid; its configurable range is generally 3 to (write depth - 3).

10. Programmable full signal: prog_full, indicates that the amount of data stored in the FIFO has reached the value set as the programmable full threshold.

11. Programmable empty threshold: determines when the programmable empty signal becomes valid; its configurable range is generally 2 to (read depth - 3).

12. Programmable empty signal: prog_empty, indicates that the amount of data remaining in the FIFO has decreased to the value set as the programmable empty threshold.

Two more points need special attention here:

1.  The two signals "almost_empty" and "almost_full" are regarded as warning signals for "empty" and "full" respectively; each of them goes high one clock cycle earlier than the real empty and full.

2.  In a FIFO, data written first is placed in the high bits and data written later in the low bits; because of its first-in, first-out property, the data read out also comes high bits first, low bits last. This is particularly important when the read and write data widths differ. For example, with a write data width of 8 and a read data width of 2, when the data written is 11000111, the data read out is 11, 00, 01, 11 in turn, as shown below:

    []{#p50}

    ![Figure 7-1 Data ordering when the write width is greater than the read width](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p50_img1.png>){#fig-7-1 width=92%}

    When the read width is greater than the write width, the principle is the same; the diagram is as follows:

    ![Figure 7-2 Data ordering when the read width is greater than the write width](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p50_img2.png>){#fig-7-2 width=92%}

That is enough basic FIFO knowledge for now. In logic design, and especially in FPGA design, what ways are there to implement a FIFO?

1.  Design and write the FIFO control logic yourself according to your requirements; this method can be used when there are special functional requirements on the FIFO.

2.  Use an open-source IP core provided by a third party, generally supplied as source code, which can be applied quickly in the user's system; when there are special requirements on the FIFO, you can modify this source code yourself to suit your own design requirements.

3.  Call the FIFO IP core provided free of charge in the vendor's development software. We can configure the FIFO's parameters and structure through the graphical interface in the software, the generated FIFO IP core can also be structurally optimized for the vendor's different device families, and its configurable functions are sufficient for most design requirements. Therefore, in practical applications we recommend using the IP core to implement FIFO designs.

In the Vivado software, the IP core used to implement FIFO designs is the FIFO Generato (sic: FIFO Generator) IP core; its signal block diagram is shown below:

[]{#p51}

![Figure 7-3 FIFO signal block diagram of the native interface](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p51_img1.png>){#fig-7-3 width=87%}

First, note that in the figure above a black arrow marks a mandatory signal, a blue arrow an optional signal, and a grey arrow an optional sideband signal.

As [Figure 7-3](#fig-7-3) shows, when the core is configured as a synchronous FIFO, only wr_clk is used, and all input and output signals are synchronous to the wr_clk signal. When it is configured as an asynchronous FIFO, the write port and the read port each have their own independent clock: all write-related signals are synchronous to the write clock wr_clk, and all read-related signals are synchronous to the read clock rd_clk.

What needs special attention when using an asynchronous FIFO: the full and empty signals are each based on their own clock domain, so take special care with clock-domain crossing when using them; otherwise clock-crossing problems occur very easily. Keep the read and write clock domains isolated as far as possible: do not use write-clock-domain signals to control read signals, or read-clock-domain signals to control write signals.

## 7.2 Creating the Project and Writing the Design Files {#ch7-s2}

Following the earlier steps, open vivado and create the project, then create our RTL design file. Click Add Source -\> select the option the arrow points to (add or create design sources) and click NEXT -\> in the next window choose create file -\> enter the module name in the second row and select the directory where the design file is stored in the third row -\> select the rtl folder under the corresponding project folder to store the design file, and finally complete the creation of the design file.

[]{#p52}

### 7.2.1 Stand (sic: Standard) Mode FIFO {#ch7-s2-1}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p52_img1.png>){width=89%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p52_img2.png>){width=92%}

[]{#p53}

### 7.2.2 FWFT Mode FIFO {#ch7-s2-2}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p53_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p53_img2.png>){width=92%}

[]{#p54}

## 7.3 Testbench Design and Simulation Results {#ch7-s3}

Next, let us look at the simulation code:

### 7.3.1 Standard Mode FIFO {#ch7-s3-1}

This code reads when the fifo is not empty and writes when it is not full.

```verilog
`timescale 1ns / 1ns
module sim_fifo_std();

reg clk;
reg [7:0] r_wr_data = 0;
reg       r_wr_en  ;
reg       r_rd_en  ;
wire[7:0] w_rd_data;
wire      w_full   ;
wire      w_empty  ;
initial begin
    clk = 0;
    r_rd_en = 0;
    r_wr_en = 0;
end
always#5 clk = ~clk;
always@(posedge clk)
begin
    if(w_empty)
        r_rd_en <= 0;
    else if(!w_empty)
        r_rd_en <= 1;
    else
        r_rd_en <= r_rd_en;
end
always@(posedge clk)
begin
    if(w_full)
        r_wr_en <= 0;
    else if(!w_full)
        r_wr_en <= 1;
    else
        r_wr_en <= r_wr_en;
end
always@(posedge clk)
begin
```

[]{#p55}

```verilog
    if(r_wr_en)
        r_wr_data <= r_wr_data + 1;
end
fifo_std fifo_std_u0 (
  .clk    (clk      ),
  .din    (r_wr_data),
  .wr_en  (r_wr_en  ),
  .rd_en  (r_rd_en  ),
  .dout    (w_rd_data),
  .full    (w_full   ),
  .empty  (w_empty  )
);
endmodule
```

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p55_img1.png>){width=92%}

### 7.3.2 FWFT Mode FIFO {#ch7-s3-2}

This code reads when the fifo is not empty and writes when it is not full.

```verilog
module sim_fifo_fwft();
reg clk;
reg [7:0] r_wr_data = 0;
reg       r_wr_en  ;
reg       r_rd_en  ;
wire[7:0] w_rd_data;
wire      w_full   ;
wire      w_empty  ;
initial begin
    clk = 0;
    r_rd_en = 0;
    r_wr_en = 0;
end
always#5 clk = ~clk;
always@(posedge clk)
begin
    if(w_empty)
        r_rd_en <= 0;
```

[]{#p56}

```verilog
    else if(!w_empty)
        r_rd_en <= 1;
    else
        r_rd_en <= r_rd_en;
end
always@(posedge clk)
begin
    if(w_full)
        r_wr_en <= 0;
    else if(!w_full)
        r_wr_en <= 1;
    else
        r_wr_en <= r_wr_en;
end
always@(posedge clk)
begin
    if(r_wr_en)
        r_wr_data <= r_wr_data + 1;
end
fifo_fwft fifo_fwft_u0 (
  .clk    (clk      ),
  .din    (r_wr_data),
  .wr_en  (r_wr_en  ),
  .rd_en  (r_rd_en  ),
  .dout    (w_rd_data),
  .full    (w_full   ),
  .empty  (w_empty  )
);
endmodule
```

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p56_img1.png>){width=92%}

It can be seen that in fwft mode the fifo empty signal is pulled low later than in standard mode; this is because the fifo has to perform a pre-read internally. Interested readers can study the official documentation.

## 7.4 Summary {#ch7-s4}

In fact, the fifo is very powerful: it can be used not only for width conversion and data buffering, but it also plays an important role in clock-domain crossing. For deeper study, refer to other materials.

[]{#p57}

# Chapter 8. I2C-based EEPROM Read/Write Test {#ch8}

## 8.1 Principle and Operation Timing of Reading/Writing an EEPROM over the IIC Bus {#ch8-s1}

EEPROM is a non-volatile memory used in computer systems. It is also often used as a data storage device in the embedded field, and is widely used in scenarios that need to store small amounts of data, such as the Internet of Things and wearable devices. In this chapter we learn to design an IIC read/write controller and carry out an experiment in which the FPGA controls reads and writes of an EEPROM memory.

### EEPROM and IIC Introduction {.unnumbered .unlisted}

EEPROM (Electrically Erasable Progammable (sic: Programmable) Read Only Memory, E2PROM) is an electrically erasable programmable read-only memory, a commonly used non-volatile memory (data is not lost at power-off). There are many types of E2PROM products; the model chosen here is the AT24C256 of the AT24C series made by ATMEL. The AT24C256 is highly reliable: it can retain stored data for 100 years and can be erased and written many times, up to one million erase/write cycles.

Generally speaking, for a storage chip the storage capacity deserves attention. The AT24C256 used in this experiment has a capacity of 256 Kbit, divided internally into 256 pages of 32 bytes each, 8192 bytes in total (sic: AT24C256 datasheet: 512 pages of 64 bytes = 32 KB), and its read and write operations all use the byte as the basic unit. You can think of the AT24C256 as a book: the book has 1024 pages, each page has 32 lines and each line has 8 characters, for a total of 1024\*32\*8=65536 (sic: = 262144) characters, corresponding to the 256\*1024 = 262,144 bits of the AT24C256. The chip datasheet can be found in the folder of the example project provided with this experiment. So, knowing the storage capacity of the AT24C256, we know the size of the read/write space. How, then, should the AT24C256 be read and written?

Because the AT24C256 implements its read and write operations with a bidirectional data transfer protocol over a two-wire serial interface, the I2C protocol, it is necessary to understand the I2C protocol.

### IIC Physical Layer {.unnumbered .unlisted}

I2C, Inter-Integrated Circuit (integrated circuit bus), is a simple, bidirectional, two-wire bus standard designed by Philips Semiconductors (now NXP Semiconductors) in the early 1980s. It is mostly used for master-slave communication between a master and slaves where the data volume is small and the transmission distance short. The master starts the bus and generates the clock used to transfer data; at that time any device receiving data is regarded as a slave.

The I2C bus forms its communication line from the data line SDA and the clock line SCL, and can be used both to send and to receive data. Bidirectional data transfer is possible between the controlling (master) IC and the controlled (slave) ICs. The data rate can reach 100 kbit/s in standard mode, 400 kbit/s in fast mode and 3.4 Mbit/s in high-speed mode, but most I2C devices do not yet support high-speed mode. All controlled (slave) devices are connected in parallel on the bus and are identified by their device address (SLAVE ADDR; see the device datasheet for details). The physical topology of the I2C bus is shown in the figure below.

[]{#p58}

![Figure 8-1 I2C bus physical topology](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p58_img1.png>){#fig-8-1 width=92%}

In the figure, I2C_SCL is the serial clock line and I2C_SDA is the serial data line. Because I2C devices are generally connected to the bus with an open-drain structure, both I2C_SCL and I2C_SDA need pull-up resistors. For the same reason, both lines are high when the bus is idle, and any device on the bus that outputs a low level pulls the bus low; that is, the SDA and SCL of all devices are in a "wired-AND" relationship.

The I2C bus supports two operating modes, multi-master and master-slave; it usually works in master-slave mode, and our development board uses master-slave mode. In master-slave mode there is only one master in the system, and all other devices are peripheral slaves with an I2C bus interface. In master-slave mode the master starts the data transmission (issues the start signal) and generates the clock signal, and after the data has been sent it issues the stop signal.

Although the I2C bus structure is simple and uses two-wire transmission, communication between devices requires controlling the timing of SCL and SDA so that it satisfies the I2C bus transfer protocol; only then can data be transferred between devices. So what does the I2C protocol timing look like?

### Protocol Layer {.unnumbered .unlisted}

The overall timing diagram of the IIC protocol is shown below:

![Figure 8-2 I2C overall timing diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p58_img2.png>){#fig-8-2 width=92%}

A careful look at [Figure 8-2](#fig-8-2) shows that the overall timing of the IIC protocol consists of four parts, distinguished in the figure above by ①, ②, ③ and ④.

① in the figure: bus idle state. Before the I2C devices start communicating (transferring data), the serial clock line SCL and the serial data line SDA are high because of the pull-ups; the I2C bus is then idle.

② in the figure: start signal. If the master (here the FPGA) wants to start transferring data, it only has to pull the SDA line low while SCL is high, generating a start signal.

[]{#p59}

③ in the figure: data transfer state. The master can write data to a slave and can also read the data output by a slave; the data is transferred over the bidirectional data line (SDA).

④ in the figure: stop state. When the data transfer is complete, the master only has to generate a stop signal to tell the slave that the data transfer has ended. The stop signal is generated by SDA changing from low to high while SCL is high. After detecting the stop signal, the slave stops receiving data, and the I2C bus returns to the bus idle state.

Since only one data line transfers the data, information would certainly be garbled without well-defined transfer rules, just as driving on a single road with no traffic rules leads to congestion or worse, however good the road. Although I2C with its two-wire structure has only one data line, it also has a clock line that lets the data line transfer data in order under its lead, just as vehicles on a single road move in an orderly way under the direction of traffic police or signal lights. So what rules does I2C follow?

![Figure 8-3 I2C detailed timing diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p59_img1.png>){#fig-8-3 width=92%}

As [Figure 8-3](#fig-8-3) shows, after the I2C start signal has been sent, the master begins sending the data to be transferred. While the serial clock line SCL is low, SDA is allowed to change the data bit being transferred (1 is high, 0 is low); while SCL is high, SDA must stay stable. This amounts to transferring 1 bit of data per clock cycle; after 8 clock cycles, 8 bits of data, i.e. one byte, have been transferred. At the end of the 8th clock cycle the master releases SDA so that the slave can acknowledge; in the 9th clock cycle the slave pulls SDA low to acknowledge. If in the 9th clock cycle SDA is not detected low while SCL is high, this counts as not acknowledged and indicates that this data transfer failed. At the end of the 9th clock cycle the slave releases SDA so that the master can continue transferring data; if the master sends a stop signal, this transfer ends. Note that data is sent serially in units of 8 bits, i.e. one byte, and the most significant bit of the byte is sent first.

The I2C timing has now basically been covered, but one small question remains: when several I2C devices hang on the bus, how do we communicate with the device we want to transfer data with? This brings in the device address (also called the slave address, SLAVE ADDRESS).

### IIC Device Address {.unnumbered .unlisted}

Every I2C device has a device address. Some I2C devices have a fixed device address, while for others the device address consists of a fixed part and a programmable part. This is because a system may well contain several identical devices, and the programmable part of the device address allows the maximum number of such devices to be connected to the I2C bus. For example, with E2PROM devices, several E2PROMs may be needed to increase the system's E2PROM capacity. The number of programmable address bits of a device is determined by the pins it has available; for example, E2PROM devices usually provide 3 pins for programmable address bits. Some I2C devices, however, have their device address set at the factory and the user cannot change it (for example, the device address of the real-time clock PCF8563 is fixed at `7'h51`). So, when the master wants to send data to a particular device, it only has to send the device address of the receiving device onto the bus.

For the AT24C256, the device address is 1010 plus a 3-bit programmable address. The 3-bit programmable address is determined by the hardware connection of the 3 pins A2, A1 and A0 on the device (see [Figure 8-15](#fig-8-15)). By connecting each of these three pins to GND or VCC in the hardware circuit, different programmable addresses can be set. The slave address can be confirmed from the levels of the A2, A1 and A0 pins on the module: if all three pins are connected to ground, the device address of this E2PROM is `7'h50`.

[]{#p60}

During a data transfer, the master first issues a start signal on the bus, corresponding to the start bit S, then sends the device address in bit order from high to low, generally 7 bits. The 8th bit is the read/write control bit R/W: when it is 0, the master performs a write to the slave; when it is 1, the master performs a read from the slave. The master then receives the slave's response. For the AT24C256, the format of the transferred device address is shown in the figure below.

![Figure 8-4 I2C device address format](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p60_img1.png>){#fig-8-4 width=92%}

### Memory Address {.unnumbered .unlisted}

After sending the first byte (7-bit device address and one read/write control bit) and receiving a correct acknowledge from the slave, the master starts sending the word address. Generally speaking, every device compatible with the I2C protocol always contains registers or memory that can be read and written; the E2PROM memory used in this experiment contains a series of sequentially addressed memory cells. So, when we read or write a memory cell (including a register) in a device, we must first specify the address of the cell, i.e. the word address, and then write the content to that address. This address is one or two bytes long; the exact length is determined by the number of memory cells inside the device. When the number of memory cells does not exceed the largest number one byte can represent (2\^8=256), one byte is used; when it exceeds that, two bytes are needed. For example, among E2PROM memories, the AT24C02 has a capacity of 2Kbit=256Byte (bit is generally abbreviated b, Byte abbreviated B), and a one-byte address can address all of its cells, whereas the AT24C256 has a capacity of 64Kb=8KB (sic: 256 Kbit = 32 KB), which needs 13 address bits (2\^13=8KB) (sic: 15-bit word address, 2\^15 = 32 KB). Since I2C transfers in units of bytes, two address bytes are needed to address the whole memory. [Figure 8-5](#fig-8-5) and [Figure 8-6](#fig-8-6) show the address layouts of devices with a one-byte word address and with a two-byte word address respectively. The one-byte word address device is exemplified by the AT24C02, a 2 Kb E2PROM memory, and the two-byte word address device by the AT24C256, a 256 Kb E2PROM memory. WA7 is bit 7 of the Word Address, and so on; WA is used to distinguish it from the A in the device address above.

![Figure 8-5 One-byte word address layout](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p60_img2.png>){#fig-8-5 width=92%}

![Figure 8-6 Two-byte word address layout](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p60_img3.png>){#fig-8-6 width=92%}

### IIC Read/Write Timing {.unnumbered .unlisted}

[]{#p61}

After the master has sent the word address and the slave has acknowledged it correctly, the slave points its internal memory-cell address pointer at that cell. If the read/write control bit R/W is "0", i.e. a write command, the slave is in the data-receiving state, and the master now starts writing data. Writing data can be divided into a single write (for an E2PROM called a byte write) and a continuous write (for an E2PROM called a page write). Below we first introduce the E2PROM single write and continuous write separately.

The timing of an E2PROM single write (byte write) is shown in the figure below:

![Figure 8-7 Single write (byte write) timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p61_img1.png>){#fig-8-7 width=79%}

Following the timing diagram, the single write (byte write) operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After receiving the write control command, the slave returns an acknowledge (ACK) signal. If the slave does not acknowledge, an I2C communication error signal is output; if the master receives the ACK signal, writing of the word address starts. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3.

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after the master receives the ACK signal returned by the slave, writing of the single data byte starts;

5.  The single data byte has been written; after the master receives the ACK signal, it sends a stop signal to the slave, and the single write (byte write) is complete.

That completes the introduction of the E2PROM single write (byte write) timing; next we introduce the E2PROM continuous write (page write) timing.

The timing of an E2PROM continuous write (page write) is shown in the figure below:

![Figure 8-8 Continuous write (page write) timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p61_img2.png>){#fig-8-8 width=91%}

Following the timing diagram, the continuous write (page write) operation flow is as follows:

1.  []{#p62}The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After receiving the write control command, the slave returns an ACK signal. If the slave does not acknowledge (NACK), an I2C communication error signal is output; if the master receives the slave's ACK signal, writing of the word address starts. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The address has been written; after the master receives the ACK signal returned by the slave, writing of the first single data byte starts;

5.  The data byte has been written; after the master receives the ACK signal returned by the slave, writing of the next single data byte starts;

6.  Once all data has been written and the master has received the ACK signal returned by the slave, step 7 is executed. If the data has not all been written yet, jump back to step 5;

7.  The master sends a stop signal to the slave, and the continuous write (page write) operation is complete.

That also completes the introduction of the E2PROM continuous write (page write) timing; next we summarise the difference between the E2PROM single write (byte write) and the E2PROM continuous write (page write):

Comparing [Figure 8-7](#fig-8-7) and [Figure 8-8](#fig-8-8) shows that the difference lies in whether, after one data byte has been sent, the end (stop) signal is sent or the next data byte is sent. If the stop signal is sent, it is called a single write; if the next data byte is sent, it is called a continuous write. [Figure 8-7](#fig-8-7) is the single write (byte write) timing of the AT24C256; for an I2C device with a one-byte word address, the 8-bit data can be sent serially right after the word address has been sent (corresponding to the word address high byte in [Figure 8-7](#fig-8-7)) and the slave has acknowledged. [Figure 8-8](#fig-8-8) is the continuous write (page write) timing of the AT24C256. Note that all I2C devices support single-byte data writes, but only some I2C devices support page writes. For an AT24C256 page write, no more data than the cell capacity of one page may be sent; the cell capacity of one AT24C256 page is 32 bytes (sic: AT24C256 page = 64 bytes). When the last cell of a page has been written, the address pointer points to the start of that page, and if more data is written, it overwrites the data at the start of the page.

With the I2C write timing covered, we next introduce the I2C read timing. Depending on how much data one read operation reads, read operations can be divided into random read operations and sequential read operations, explained in detail below.

When the control command is sent, if the read/write control bit R/W is "1", i.e. a read command, the master is in the data-receiving state and the slave outputs data from that address cell. There are three ways to read data: current address read, random read and continuous read. A current address read is a read operation issued after a read or write operation. Because the internal address pointer of an I2C device is automatically incremented by one after a read or write operation, a current address read reads the data at the next word address. In other words, if the cell address of the previous read or write operation was 02, a current address read returns the cell data at address 03; the timing diagram is shown in [Figure 8-9](#fig-8-9).

![Figure 8-9 Current address read timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p62_img1.png>){#fig-8-9 width=92%}

Following the timing diagram, the current address read operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the read control command to the slave device, with the read/write control bit set high, meaning a data read from the slave. Note that the read control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command, if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, then after receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

3.  []{#p63}After the data has been received, the master generates a no-acknowledge signal (high for one clock);

4.  The master sends a stop signal to the slave, and the current address read operation is complete.

Because a current address read makes it very inconvenient to read the data of an arbitrary address cell, there is the random read. The random read timing is a little strange; see [Figure 8-10](#fig-8-10).

![Figure 8-10 Random address read timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p63_img1.png>){#fig-8-10 width=92%}

Following the timing diagram, the current address read (sic: random address read) operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command (sic: write control command, see the previous step), if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, the master starts writing the word address after receiving the ACK signal. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after receiving the ACK signal returned by the slave, the master sends a start signal to the slave once more;

5.  The master sends the read control command to the slave, with the read/write control bit set high, meaning a data read from the slave;

6.  After receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

7.  After the data has been received, the master generates a no-acknowledge signal (high for one clock);

8.  The master sends a stop signal to the slave, and the single-byte read operation is complete.

That completes the steps of the random address read timing. What needs to be understood is that, after sending the device address and the word address, the random address read surprisingly sends a start signal and the device address again; moreover, the read/write control bit after the device address is "0" the first time, i.e. a write command, and "1" the second time, i.e. a read. Why such a strange operation? Because we need to make the memory-cell address pointer inside the slave point at the memory-cell address we want to read, a Dummy Write is sent first. It is called a dummy write because we do not really want to write data; this dummy write only makes the address pointer point at the word address given in the dummy write, and after the slave acknowledges, the data can be read in the current-address-read manner. As [Figure 8-10](#fig-8-10) shows, the random address read is the combination of a single write operation without the data byte and a current address read operation.

That completes the introduction of the random address read timing; next we introduce the continuous read. Current address reads and random reads both read one byte at a time; a continuous read changes the master's NACK of the current address read or random read into an ACK, meaning that reading continues. [Figure 8-11](#fig-8-11) is a continuous read based on the current address read.

[]{#p64}

![Figure 8-11 Current address continuous read timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p64_img1.png>){#fig-8-11 width=92%}

1.  The master generates a start signal and sends it to the slave, and sends the read control command to the slave device, with the read/write control bit set high, meaning a data read from the slave. Note that the read control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command, if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, then after receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

3.  After the data has been received, the master generates an ACK signal and returns it to the slave; on receiving the ACK signal the slave starts transferring the next data byte. If the data transfer is complete, the master generates a NACK signal and returns it to the slave, and the next operation step is executed; if the data transfer is not complete, step 3 is executed again;

4.  The master sends a stop signal to the slave, and the current address continuous read operation is complete.

Where there is a current address continuous read, there is of course also a random address continuous read. The random address continuous read is based on the random address read timing of [Figure 8-10](#fig-8-10), with the master's NACK changed into an ACK, meaning that reading continues; [Figure 8-12](#fig-8-12) is the random address continuous read.

![Figure 8-12 Random address continuous read timing](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p64_img2.png>){#fig-8-12 width=92%}

Following the timing diagram, the random address continuous read operation flow is as follows:

1.  The master generates a start signal and sends it to the slave, and sends the write control command to the slave device, with the read/write control bit set low, meaning a data write to the slave. Note that the write control command is sent most significant bit first, least significant bit last;

2.  After the slave receives the read control command (sic: write control command), if it returns a NACK signal, an I2C communication error signal is output; if it returns an ACK signal, the master starts writing the word address after receiving the ACK signal. Depending on the device type, we first have to determine whether the device uses a one-byte or a two-byte address. For a two-byte address, the high 8 address bits are first written to the slave, most significant bit first; after the ACK signal returned by the slave is received, the low 8 address bits are written, most significant bit first, and once the two-byte word address has been written, step 4 is executed; for a one-byte address, jump to step 3;

3.  []{#p65}Write the one-byte memory address, most significant bit first; once the one-byte word address has been written, execute step 4;

4.  The word address has been written; after receiving the ACK signal returned by the slave, the master sends a start signal to the slave once more;

5.  The master sends the read control command to the slave, with the read/write control bit set high, meaning a data read from the slave;

6.  After receiving the ACK signal returned by the slave, the master starts receiving the single data byte returned by the slave;

7.  After the data has been received, the master generates an ACK signal and returns it to the slave; on receiving the ACK signal the slave starts transferring the next data byte. If the data transfer is complete, the master generates a NACK signal and returns it to the slave, and the next operation step is executed; if the data transfer is not complete, step 7 is executed again;

8.  The master sends a stop signal to the slave, and the random address continuous read operation is complete.

The IIC read/write methods above are briefly summarised in the figure below:

![Figure 8-13 IIC read/write operation methods](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p65_img1.png>){#fig-8-13 width=92%}

At this point the I2C protocol has basically been covered. In this chapter we mainly use single writes and random reads for the E2PROM read/write test.

![Figure 8-14 AT24C256 chip pinout](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p65_img2.png>){#fig-8-14 width=35%}

The AT24C256 pin functions are as follows:

A2, A1, A0: programmable address inputs;

GND: power ground pin;

SDA: SDA (Serial Data) is the bidirectional serial data input/output;

SCL: SCL (Serial clock) is the serial clock input;

WP (write protect): the AT24C256 has a write-protect pin that provides data protection. When the write-protect pin is connected to GND, the chip can be written normally; when the write-protect pin is connected to VCC, write protection is enabled, writing data to the chip is then prohibited, and only read operations are possible;

[]{#p66}

![Figure 8-15 AT24C256 module schematic](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p66_img1.png>){#fig-8-15 width=92%}

As the figure above shows, the programmable address pins A2, A1 and A0 of this E2PROM module are connected to ground, so the device address of the AT24C256 is 1010000, as shown in the figure below:

![Figure 8-16 AT24C256 device address](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p66_img2.png>){#fig-8-16 width=92%}

## 8.2 Creating the Project and Writing the Design Files {#ch8-s2}

### Experiment Task {.unnumbered .unlisted}

The experiment task of this section is to first write the data 0 to 255 to the memory addresses 0 to 255 of the E2PROM (AT24C256) respectively; after writing, the data at memory addresses 0 to 255 is read back. If all values read are correct, the LED stays on; otherwise the LED blinks.

### Program Design {.unnumbered .unlisted}

From the experiment task, the function is a read/write test of the E2PROM module, with the result of the read/write test shown on the LED. For the read/write test of the E2PROM module, the FPGA is the master and the E2PROM module is the slave, and the FPGA controls reading and writing of the E2PROM module over the IIC protocol. So the module partitioning needs an IIC driver module and an E2PROM read/write module, named i2c_dri and e2prom_rw respectively. The result of the read/write test is shown on the LED, i.e. if all values read are correct the LED stays on, otherwise the LED blinks, so an E2PROM read/write test result display module is also needed; this module is named rw_result_led. Finally, a top-level module is needed that instantiates the sub-function modules and connects the corresponding signals of the function modules. This experiment needs the system clock, and a system reset is also indispensable in an FPGA system: when the program runs away or behaves abnormally in some other way, it restores the program to its default state. From the analysis above, this experiment needs 2 input ports, the system clock and the system reset; the outputs are the LED port, the IIC serial clock signal SCL and the IIC serial data signal SDA. In summary, the overall block diagram of the experiment project is shown in [Figure 8-17](#fig-8-17).

[]{#p67}

![Figure 8-17 E2PROM read/write test system block diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p67_img1.png>){#fig-8-17 width=92%}

#### IIC Driver Module Design {.unnumbered .unlisted}

First we introduce the design of the IIC driver module. The main function of the I2C driver module is to perform data read and write operations on the E2PROM memory chip according to the I2C protocol. The block diagram of the I2C driver module is shown in [Figure 8-18](#fig-8-18).

![Figure 8-18 IIC driver module block diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p67_img2.png>){#fig-8-18 width=81%}

As [Figure 8-18](#fig-8-18) shows, the I2C driver module has 13 input/output signals: 7 input signals, 5 output signals, and one more, sda, which can be used both as an output and as an input. Among the input signals, clk and rst_n are the system clock and reset signal passed from the top level into the instantiated I2C driver module; i2c_exec is the I2C trigger signal, generated by and passed in from the e2prom read/write module, active high; i2c_rh_wl is the I2C read/write control signal: i2c_rh_wl = 1 means a read operation, i2c_rh_wl = 0 means a write operation. Passed in together with the i2c_exec signal are the word address i2c_addr[15:0] and the byte to be written, i2c_data_w[7:0]. When the I2C trigger (execute) signal is active and the i2c_rh_wl signal is 0, the module performs a single write operation, writing the data i2c_data_w to the E2PROM at the I2C device word address i2c_addr; when i2c_rh_wl is 1, the module performs a random data read operation, reading the data from the E2PROM at the I2C device word address i2c_addr. As mentioned earlier, I2C device word addresses come as one-byte and two-byte addresses. To handle this, we feed a bit_ctrl signal into the module. bit_ctrl is the word address bit control signal, a parameter defined in the top-level module and passed into the I2C driver module through instantiation. bit_ctrl = 1 means a two-byte word address: in data read/write operations all 16 bits of the word address i2c_addr are written; bit_ctrl = 0 means a one-byte word address: in data read/write operations only the low 8 bits of the word address i2c_addr are written.

Among the output signals, dri_clk is the working clock of this module, divided down from the system clock sys_clk; its clock frequency is 4 times the frequency of the serial clock scl.

[]{#p68}

The I2C start signal is generated by pulling sda low while scl is high, and the I2C stop signal is generated by sda going from low to high while scl is high. The waveforms of detecting these start and stop signals with dri_clk are shown in the figure below:

![Figure 8-19 dri_clk, the 4x-frequency clock of scl](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p68_img1.png>){#fig-8-19 width=92%}

[Figure 8-19](#fig-8-19) shows that when the frequency of dri_clk is at least 4 times that of scl, the I2C start and stop signals can be generated correctly.

The clock signal dri_clk is passed to the e2prom read/write module (e2prom_rw) as that module's working clock. Output to the e2prom read/write module (e2prom_rw) is the I2C operation-done signal i2c_done, active high, which indicates that one I2C operation has completed; the i2c_data_r[7:0] signal is the single data byte read from the E2PROM, output to the e2prom read/write module (e2prom_rw); scl and sda are the serial clock signal and the serial data signal, generated by the module and passed to the E2PROM memory chip.

Given the operation flows of the I2C device single write and random read, it is very convenient to implement the I2C device read/write operations with a state machine. Following the operation flows of the I2C device single write and random read, the I2C read/write state transition diagram is as follows.

![Figure 8-20 I2C driver module state transition diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p68_img2.png>){#fig-8-20 width=80%}

[]{#p69}

The state transitions in [Figure 8-20](#fig-8-20) are as follows:

1.  After the I2C driver module receives the I2C trigger (execute) signal (i2c_exec), the IIC control bus jumps from the idle state to the write control command state (st_sladdr), and the FPGA starts sending the write control command (slave address + write control) to the E2PROM;

2.  After the write control command has been sent, the FPGA starts sending the word address (i2c_addr[15:0]) to the E2PROM. The I2C driver module decides according to the received word address bit control signal (bit_ctrl): if bit_ctrl is 0, a one-byte word address is written (st_addr8); if bit_ctrl is 1, a two-byte word address is written (st_addr16). The E2PROM used here is an AT24C256, so the word address bit control signal received by the I2C driver module is 1, and it jumps from the write control command state (st_sladdr) to the write two-byte word address state (st_addr16);

3.  The defined write address state (st_addr16) is the state that writes the high eight bits of the two-byte word device address (sic: word address; likewise "device address" in the rest of this step and at the start of the next); because the state that writes the low eight bits of a two-byte word address is the same as the state that writes a one-byte word address, st_addr8 is both the state for the low eight bits of a two-byte word address and the state for a one-byte word address. After the high eight bits of the two-byte device address have been sent, the next state is the state that sends the low eight bits of the two-byte word address;

4.  After the device address has been sent, the I2C driver module uses the write flag signal (wr_flag, registered from i2c_rh_wl while i2c_exec is high) to decide whether the next step is a read or a write operation. If the i2c_rh_wl signal is 0, the write data state (st_data_wr) is entered next and step 5 is executed in order; if the i2c_rh_wl signal is 1, it jumps to step 6, the send read control command state st_addr_rd (steps 1, 2 and 3 are the dummy write before the random read);

5.  In the write data state (st_data_wr), the I2C driver module writes the received data to be written (i2c_data_w[7:0]) into the E2PROM memory chip; after the write operation is done it jumps directly to step 8 and enters the stop state;

6.  st_addr_rd: the FPGA starts sending the read control command (repeated start + device address + read control) to the E2PROM; after the read control command has been sent, the next step, the read data operation (st_data_rd), starts;

7.  The read data operation (st_data_rd) is where the I2C driver module reads the data to be read (i2c_data_r[7:0]) out of the E2PROM memory chip; after the read operation is done, the next step follows in order;

8.  After entering the stop state (st_stop), the FPGA sends the I2C operation-done signal (st_done) to the E2PROM, one I2C operation is complete, and the state machine then jumps back to st_idle (initial state) to wait for the next I2C trigger (execute) signal (i2c_exec).

The output serial data sda is a bidirectional port through which the master sends control commands, addresses and data to the slave and receives the ACK signals returned by the slave as well as the read data. The ACK signal returned to the master is one of the conditions for checking whether the master's transmission succeeded.

The signal sda_in buffers the serial data sda, and the i2c_ack signal is the ACK signal. If, after the master has finished sending, the slave sends a NACK signal (sda_in = 1), the i2c_ack signal is assigned a high level, indicating a data transfer error; this makes the led blink to signal an I2C communication error. Next, the cnt counter is cleared and the machine jumps to the next state to continue working.

The i2c_ack signal is assigned from the sda_in signal only while the state machine is in one of the acknowledge states, when sda_in carries the ACK signal returned by the slave; in all other states it stays low.

While the I2C bus is idle, the I2C data direction control signal (sda_dir) is set high, setting the direction of the sda bus to data output by the master FPGA. Why define an I2C data direction control signal at all? Because the data line SDA is bidirectional, as shown in [Figure 8-21](#fig-8-21); to avoid the master and the slave driving the data line at the same time, a tri-state gate structure can be used inside the FPGA to prevent this. sda_dir is the I2C data direction: 1 means the master (FPGA) outputs the signal, 0 means the FPGA outputs high impedance, i.e. releases control. This is shown in [Figure 8-22](#fig-8-22):

[]{#p70}

![Figure 8-21 SDA bidirectional data line](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p70_img1.png>){#fig-8-21 width=46%}

![Figure 8-22 sda_dir controls the I2C data direction](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p70_img2.png>){#fig-8-22 width=46%}

So in an I2C single write operation, i.e. every time the FPGA outputs data, sda_dir must first be pulled high before the data transfer, and pulled low again after the data transfer is complete, handing control of the SDA bus to the slave so that it can send its acknowledge.

In the idle state, when the I2C trigger signal for executing an I2C operation is received and the received read/write control signal i2c_rh_wl is also low, the state machine jumps from the idle state to the send write command state (st_sladdr); it assigns the received I2C read/write control signal (i2c_rh_wl) to the write flag wr_flag, registers the received I2C word address as addr_t and the received I2C write data as data_wr_t, and the I2C ACK signal i2c_ack stays in the acknowledged state.

The above is the basic operation of the I2C protocol; next we write the code for the I2C protocol directly.

Define the parameters of the state machine described above and control the tri-state gate that drives SDA. Throughout an IIC transfer, the SCL signal is the clock signal sent from the master module to the slave module, while SDA can carry signals sent by the master and received by the slave as well as signals sent by the slave and received by the master, so the SDA line is a bidirectional signal, represented in RTL by an inout port. This involves implementing a tri-state gate: when the IIC transfer is master-transmit/slave-receive, the sda_dir signal is set high and the signal on the sda line is the signal sent by the master; when it is slave-transmit/master-receive, the sda_dir signal is pulled low, sda and the sda_out signal are then separated by high impedance, i.e. disconnected, and the input data on the sda line is obtained through the sda_in signal.

```verilog
//localparam define
localparam  st_idle     = 8'b0000_0001; //idle state
localparam  st_sladdr   = 8'b0000_0010; //send device address (slave address)
localparam  st_addr16   = 8'b0000_0100; //send 16-bit word address
localparam  st_addr8    = 8'b0000_1000; //send 8-bit word address
localparam  st_data_wr  = 8'b0001_0000; //write data (8 bit)
localparam  st_addr_rd  = 8'b0010_0000; //send device address + read
localparam  st_data_rd  = 8'b0100_0000; //read data (8 bit)
```

[]{#p71}

```verilog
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

State transitions of the three-process state machine: every state jumps as shown in [Figure 8-20](#fig-8-20); the state transition code below converts [Figure 8-20](#fig-8-20) into RTL code.

```verilog
//combinational logic: evaluate the state transition conditions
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
```

[]{#p72}

```verilog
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
```

[]{#p73}

```verilog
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

With this, the code of the I2C driver module is complete; next we start writing the code of the E2PROM module.

#### E2PROM Read/Write Module {.unnumbered .unlisted}

[]{#p74}

The E2PROM read/write module mainly controls the I2C read/write process, including providing the word address and the data to be written to that address, starting I2C read/write operations, and checking whether the data read and the data written match.

The block diagram and input/output ports of the E2PROM read/write module are shown in [Figure 8-23](#fig-8-23).

![Figure 8-23 E2PROM read/write module block diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p74_img1.png>){#fig-8-23 width=92%}

The E2PROM read/write module has 11 input/output signals, 5 input signals and 6 output signals (sic: the figure shows 12 signals, 7 of them outputs incl. bit_ctrl). Among the inputs, clk and rst_n are the I2C drive clock dri_clk and the system reset signal, instantiated from the top level into the E2PROM read/write module; i2c_data_r is the data read from the E2PROM, i2c_done is the done signal of one I2C operation, and i2c_ack is the I2C acknowledge flag. These three signals all come in from the I2C driver module (i2c_dri.v). i2c_rh_wl is the I2C read/write control signal; its initial value is 0, meaning single writes are in progress; after 256 data have been written, this signal is pulled high and I2C starts random reads. i2c_exec is the I2C trigger-execute signal: pulling i2c_exe (sic: i2c_exec) high for one cycle triggers one I2C operation. i2c_addr is the I2C device word address and i2c_data_w is the data I2C is to write; both start at 0 and are incremented by 1 each time the single-write done signal i2c_done arrives. rw_done is the E2PROM read/write test done signal, pulled high for one cycle when the I2C reading and writing is finished; rw_result is the E2PROM read/write test result: the data read are compared with the data written, and if they match, the E2PROM read/write test has succeeded and rw_result is driven high. rw_done and rw_result are passed to the read/write test result display module (rw_result_led.v).

First a write operation is issued to the I2C driver module, i.e. i2c_exec is pulled high and i2c_rh_wl is pulled low (low means write); then data 0 to 255 are written to E2PROM addresses 0 to 255 respectively, with a 5 ms delay added between successive write operations. As the code is long, only the key parts are shown for analysis.

```verilog
case(flow_cnt)
            2'd0 : begin
                wait_cnt <= wait_cnt + 14'b1;               //delay count
                if(wait_cnt == (WR_WAIT_TIME - 14'b1)) begin  //EEPROM write-operation delay done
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
```

[]{#p75}

```verilog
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

After all data have been written, a read operation is issued, i.e. i2c_exec is pulled high and i2c_rh_wl is pulled high (high means read); then data are read from E2PROM addresses 0 to 255 respectively, and each value read is checked against the value written. Only if the data match and every IIC operation produced an acknowledge (i2c_ack) is the E2PROM read/write test correct; otherwise the read/write test fails. This code is part of the same code as the write-flow code above, so only the key code is shown.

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

#### E2PROM Read/Write Test Result Display Module {.unnumbered .unlisted}

After the read/write test is complete, the rw_done and rw_result signals are output: rw_done is the E2PROM read/write test done signal and rw_result is the result of the read/write test, 0 meaning the read/write failed and 1 meaning it was correct. In the E2PROM read/write test result display module, we show the result of the E2PROM read/write test by the state of the LED: the LED staying on means the E2PROM read/write test succeeded, and the LED blinking at 0.25 s intervals means the E2PROM read/write test failed.

[]{#p76}

After the read/write test is complete, the rw_done and rw_result signals are output: rw_done is the E2PROM read/write test done signal and rw_result is the result of the read/write test, 0 meaning the read/write failed and 1 meaning it was correct. This part of the code is very simple: just feed the read/write result into this module and use it to drive the LED.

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
            led <= 1'b0;                         //before the read/write test is done, the LED is off
    end
end
```

Finally, simply instantiate the three modules together in the top level.

## 8.3 Synthesis, Place & Route and Bitstream Generation {#ch8-s3}

### Adding the Integrated Logic Analyzer {.unnumbered .unlisted}

1.  []{#p77}As can be seen in the previous chapter, the i2c_rh_wl signal mainly controls the read/write state, and while it controls the read/write state the trigger signal i2c_exec is also needed. In other words, by observing the state of these two signals we can observe whether the address and the data are written. So the Debug signals are added as follows:

    ![Figure 8-24 Adding the IIC Debug signals](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p77_img1.png>){#fig-8-24 width=75%}

2.  After the Debug signals have been added, the current project is synthesized and the depth of the signals to be captured is set.

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p77_img2.png>){width=92%}

    []{#p78}

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p78_img1.png>){width=92%}

    ![Figure 8-25 Setting the depth of the Debug signals](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p78_img2.png>){#fig-8-25 width=92%}

3.  Check whether it has been written to the constraints file.

    []{#p79}

    ![Figure 8-26 Debug information written to the constraints file](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p79_img1.jpg>){#fig-8-26 width=92%}

With the Debug signals added, timing constraints can be applied next.

### Adding Timing Constraints {.unnumbered .unlisted}

1.  After synthesis completes, open the timing constraints: after you click the "Edit Timing Constraints" button, Vivado opens the "Timing Constraints" view; clicking the "+" button in that view adds a clock constraint, as shown in the figure below:

    ![Figure 8-27 Adding the primary clock timing constraint](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p79_img2.png>){#fig-8-27 width=92%}

2.  After clicking "+", fill in the information of the clock to be constrained in the "Create Clock" dialog that pops up, as shown in the figure below:

    ![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p79_img3.png>){width=46%}

    []{#p80}

    ![Figure 8-28 Constraining the primary clock](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p80_img1.png>){#fig-8-28 width=61%}

3.  After saving, check whether the clock constraint has been written to the constraints file, as shown in the figure below:

    ![Figure 8-29 Primary clock constraint written](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p80_img2.png>){#fig-8-29 width=92%}

The constraints file shows that the clock constraint has now been written to it; next come the pin constraints.

### Adding Pin Constraints {.unnumbered .unlisted}

The steps above added timing constraints, but the pins to be used have not been constrained yet; next the pin constraints are added.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 8-30 Opening the pin constraints](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p80_img3.png>){#fig-8-30 width=34%}

2.  The pin constraints, as shown in the figure below:

    ![Figure 8-31 Constraining the pins](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p80_img4.png>){#fig-8-31 width=92%}

3.  []{#p81}Once the pins have been assigned, save; after saving you can check whether the current pin constraints have been written to the constraints file, as shown in the figure below:

    ![Figure 8-32 Pin constraints written to the constraints file](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p81_img1.png>){#fig-8-32 width=92%}

### On-board Verification {.unnumbered .unlisted}

Once the whole FPGA project has been constrained, the Bit file can be generated for on-board verification. After the Bit file has been generated, check whether there are timing errors; this design has no timing errors, as shown in the figure below:

![Figure 8-33 Timing results](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p81_img2.png>){#fig-8-33 width=92%}

## 8.4 On-board Verification {#ch8-s4}

1.  First connect the computer to the FPGA Debug interface with the data cable; see the hardware connection diagram, [Figure 8-34](#fig-8-34).

    ![Figure 8-34 Hardware connection diagram](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p81_img3.jpg>){#fig-8-34 width=92%}

2.  []{#p82}Download the BIT file generated by this experiment to the development board. In the ILA, the trigger condition is i2c_rh_wl low and i2c_exec high, capturing the address and the data written.

    Because writing is fast, after setting the capture condition and starting the trigger, press reset and then release it to capture the write operation. Also, if the ILA is set to only one window, only the write of 0 to address 0 can be seen, so the number of windows must be set to 2. The window settings are shown in [Figure 8-35](#fig-8-35), and the write result captured by the Integrated Logic Analyzer in [Figure 8-36](#fig-8-36).

    ![Figure 8-35 Setting the ILA windows](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p82_img1.png>){#fig-8-35 width=67%}

    ![Figure 8-36 Write operation signal capture](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p82_img2.png>){#fig-8-36 width=92%}

    [Figure 8-36](#fig-8-36) shows that when a write operation is performed and the IIC signal is triggered, data 0 is written to address 0, then data 1 to address 1, which matches the simulation design; so the write address and the write data are correct.

3.  The ILA capture for reading data is the same as for the write operation, except that the number of windows is set to 4, because with 2 the data read is 0 and one cannot see whether the data is correct. The window settings are shown in [Figure 8-37](#fig-8-37), and the read result captured by the Integrated Logic Analyzer in [Figure 8-38](#fig-8-38):

    ![Figure 8-37 Setting the ILA windows](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p82_img3.png>){#fig-8-37 width=92%}

    []{#p83}

    ![Figure 8-38 Write operation signal capture (sic: read operation)](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p83_img1.png>){#fig-8-38 width=92%}

    [Figure 8-38](#fig-8-38) shows that when a read operation is performed and the IIC signal is triggered, reading starts from address 0; when the done signal goes high, the data written to address 0 is output, and the results read from the other locations match the addresses and data written.

4.  Finally, the EEPROM test result is captured: when it is high, writing and reading were correct. The captured result is shown in [Figure 8-39](#fig-8-39).

    ![Figure 8-39 EEPROM read/write result](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p83_img2.png>){#fig-8-39 width=92%}

### Summary {.unnumbered .unlisted}

Because the FPGA is characterised by parallel execution, a state machine is needed to handle events that have a sequential order. Developing with a state machine breaks a complex control flow into several mutually independent states, which simplifies the design process and improves the reliability and performance of the system.

[]{#p84}

# Chapter 9. DDR3 Read/Write Test Based on the AXI Bus {#ch9}

## 9.1 AXI Bus Introduction {#ch9-s1}

### 9.1.1 AXI Features {#ch9-s1-1}

The AXI4 (Advanced eXtensible Interface 4) bus is a high-performance, high-bandwidth, low-latency on-chip bus protocol. Some of its main features and related information follow:

Advantages:

- Because it supports burst transfers, it is suitable for high-bandwidth, low-latency designs
- It provides high-frequency operation without complex bridges
- It can meet the interface requirements of many kinds of components
- It suits memory controllers with a high initial access latency, such as DDR3, DDR4, etc.
- It gives flexibility in implementing the interconnect architecture: components with different interfaces can all be converted to the AXI4 bus for data exchange
- It is backward compatible with the AHB and APB interfaces

In addition, the protocol has the following features:

- Separate address/control and data phases
- Support for unaligned data transfers by means of byte strobe signals
- Only the start address needs to be transferred for a burst transfer
- Address information may be issued ahead of the actual data transfer
- Separate read and write data channels, so that DMA can be read-only or write-only, which reduces extra power consumption
- Support for issuing multiple outstanding addresses
- Support for out-of-order transfers (outstanding)
- Registers may be added to achieve timing closure

The AXI protocol also contains the signal extensions needed for low-power operation, and it includes the AXI4-Lite protocol, a subset of AXI4 with a simpler control-register interface and components, used for example to configure the various IP cores provided by XILINX.

### 9.1.2 AXI4 Channel Overview {#ch9-s1-2}

#### 9.1.2.1 Write Address Channel {#ch9-s1-2-1}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| AWID | Master | Write address ID; this signal identifies the write address group |
| AWADDR | Master | Write address: the address of the first data transfer in a write burst |
| AWLEN | Master | Burst length: this field indicates the number of transfers in each burst |
| AWSIZE | Master | Burst size: this field indicates the size of each transfer in the burst |
| AWBURST | Master | Burst type: contains the burst type and burst size information; this field determines how the address is calculated for each transfer of the burst |
| AWLOCK | Master | Lock type: provides additional information about the atomic characteristics of the transfer |

[]{#p85}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| AWCACHE | Master | Memory type |
| AWPROT | Master | Protection type |
| AWQOS | Master | Quality of service, i.e. the QoS identifier of each write transfer; AXI4 only |
| AWREGION | Master | Region identifier: allows a single physical interface of a slave to be used as multiple logical interfaces; AXI4 only |
| AWUSER | Master | User-defined signal, optional |
| AWVALID | Master | The address and associated control signals given by the master are valid |
| AWREADY | Slave | The slave is ready to accept the address and associated control signals |

#### 9.1.2.2 Write Data Channel {#ch9-s1-2-2}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| WID | Master | Write data ID; this signal identifies the write data transfer; AXI3 only |
| WDATA | Master | Write data |
| WSTRB | Master | Byte strobes of the data: every 8 bits of data correspond to 1 bit here, so that a byte can be masked as invalid |
| WLAST | Master | Indicates whether the current transfer is the last transfer of a burst |
| WUSER | Master | User-defined signal, optional |
| WVALID | Master | The data and byte strobe signals given by the master are valid |
| WREADY | Slave | The slave is ready to accept the data and strobe signals |

#### 9.1.2.3 Write Response Channel {#ch9-s1-2-3}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| BID | Slave | Write response ID; this signal identifies the write response transfer |
| BRESP | Slave | Write response: this signal indicates the status of the write transfer |
| BUSER | Slave | User-defined signal, optional |
| BVALID | Slave | The write response signal given by the slave is valid |
| BREADY | Master | The master is ready to accept the write response signal |

#### 9.1.2.4 Read Address Channel {#ch9-s1-2-4}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| ARID | Master | Read address ID; this signal identifies the read address group |
| ARADDR | Master | Read address: the address of the first data transfer in a read burst |
| ARLEN | Master | Burst length: indicates the number of transfers in the burst |
| ARSIZE | Master | Burst size: indicates the size of each transfer in the burst |

[]{#p86}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| ARBURST | Master | Burst type: contains the burst type and burst size information; this signal determines how the address is calculated for each transfer of the burst |
| ARLOCK | Master | Lock type: provides additional information about the atomic characteristics of the transfer |
| ARCACHE | Master | Memory type |
| ARPORT (sic: ARPROT) | Master | Protection type |
| ARQOS | Master | Quality of service, i.e. the QoS identifier of each read transfer; AXI4 only |
| AREGION (sic: ARREGION) | Master | Region identifier: allows a single physical interface of a slave to be used as multiple logical interfaces; AXI4 only |
| ARUSER | Master | User-defined signal, optional |
| ARVALID | Master | The address and associated control signals given by the master are valid |
| ARREADY | Slave | The slave is ready to accept the address and associated control signals |

#### 9.1.2.5 Read Data Channel {#ch9-s1-2-5}

| Signal | Source | Description |
|:-----------|:-------|:-------------------------------------------|
| RID | Slave | Read data ID; this signal identifies the read data transfer |
| RDATA | Slave | The data read out |
| RRESP | Slave | Read response: this signal indicates the status of the read transfer |
| RLAST | Slave | Indicates whether the current transfer is the last transfer of a burst |
| RUESR (sic: RUSER) | Slave | User-defined signal, optional |
| RVALID | Slave | The data and response information given by the slave are valid |
| RREADY | Master | The master is ready to accept the read data and response information |

### 9.1.3 Read/Write Channel Timing Diagrams {#ch9-s1-3}

#### 9.1.3.1 Clock {#ch9-s1-3-1}

##### Single clock domain {.unnumbered .unlisted}

The AXI4 bus normally works in a single clock domain (ACLK). This means that all transactions on the bus, including address transfers, data transfers and handshake signals, are triggered on the rising or falling edge of this clock signal (depending on the design).

For example, in a synchronous circuit design both the master and the slave use ACLK as the reference clock, and their operation timing is coordinated by this common clock. This guarantees the accuracy and stability of the data transfers.

##### Clock frequency {.unnumbered .unlisted}

The AXI4 protocol itself places no strict limit on the clock frequency; the clock frequency is determined by the specific chip or system design. A higher clock frequency does, however, allow a faster data transfer rate. In the 7 series, 100MHZ-200MHZ is usually chosen.

In practical applications, however, raising the clock frequency is limited by many factors, such as the chip manufacturing process, routing delay and signal integrity. If the clock frequency is too high, it can cause signal transmission errors or system instability.

##### Clock synchronisation requirements {.unnumbered .unlisted}

[]{#p87}

The clock signals of the master and the slave must be strictly synchronous. Ideally they should come from exactly the same clock source. In some complex systems, however, clock buffers, clock distribution networks and the like may be used to keep the master and slave clocks synchronous.

For example, in a system on chip (SoC) the clock signal is generated by a common clock generator and then distributed to every master and slave through a clock tree, so that they can carry out data transfers, handshakes and other operations exactly as the AXI4 protocol requires.

##### Relationship with the reset signal {.unnumbered .unlisted}

The reset signal of the AXI4 bus (ARESETN) is generally active low. The reset signal is normally used together with the clock signal to initialise the system and return the bus to its initial state.

While the reset signal is active, all AXI4 interface signals should be set to their initial values, and only after the reset signal is released can the system start normal bus operation, triggered by the clock signal. For example, at system power-up the reset signal first initialises all devices; then, after the reset signal becomes inactive, normal read/write operations begin, triggered by the clock signal.

#### 9.1.3.2 Reset {#ch9-s1-3-2}

##### Reset signal type {.unnumbered .unlisted}

The AXI4 bus uses an active-low reset signal (ARESETN). This means that when the reset signal is low, the whole AXI4 interface and its associated components (such as the master and the slave) enter the reset state. When the reset signal goes high, the system starts normal operation. This active-low design matches the reset convention of many digital circuit designs and makes system integration and control easier.

##### Reset scope {.unnumbered .unlisted}

The reset signal acts on the whole AXI4 interface. It affects all channels, including the read address channel, read data channel, write address channel, write data channel and write response channel. For example, during reset all transactions in progress are aborted and all internal status registers are initialised.

##### Initial state after reset {.unnumbered .unlisted}

When the reset signal is released (goes from low to high), all AXI4 interface signals should be initialised to their default state. For example, all output signals should be set to the inactive state (for the valid - ready handshake mechanism, the valid signal should be inactive), to prevent erroneous data transfers just after the system starts. At the same time, all internal counters, state machines, etc. should be reset to their initial values, so that the system starts running from a stable initial state.

##### Synchronous reset considerations {.unnumbered .unlisted}

To keep the system stable, the reset operation is best performed synchronously with the clock signal. In a real design the reset signal may be processed by a synchronising circuit (such as a synchronous reset flip-flop) before it acts on the AXI4 interface. This avoids metastability caused by an asynchronous release of the reset signal. For example, when the reset signal is released without synchronisation, some registers may enter an undefined state because of the asynchronous relationship between the reset signal and the clock signal; a synchronous reset effectively avoids this.

##### Cooperation with other reset mechanisms {.unnumbered .unlisted}

A complex system may have reset mechanisms at several levels. The reset signal of the AXI4 bus (ARESETN) may need to cooperate with system-level reset signals and with the reset signals inside the individual IP modules. For example, in a system on chip (SoC), a system-level reset may first reset the whole SoC, and the AXI4 bus reset signal then further refines the reset of the bus interface and its associated devices, to make sure that every module starts up and works together correctly.

[]{#p88}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p88_img1.png>){width=86%}

#### 9.1.3.3 Channel Signal Requirements {#ch9-s1-3-3}

Each channel has its own pair of handshake signals:

- Write address channel: the AWVALID/AWREADY handshake pair.
- Write data channel: the corresponding WVALID/WREADY handshake signals.
- Write response channel: BVALID/BREADY are the handshake signals of this channel.
- Read address channel: its handshake signals are ARVALID/ARREADY.
- Read data channel: the handshake signals are RVALID/RREADY.

##### Write address channel {.unnumbered .unlisted}

The master may assert the AWVALID signal only when it outputs a valid address and control information. In addition, the master's AWVALID signal must remain asserted until the first rising clock edge after the slave's AWREADY signal becomes valid.

The initial level of the AWREADY signal may be high or low, but the specification prefers it to be high. When AWREADY is high, the slave can accept a valid address at any time.

**Note that the specification does not really encourage AWREADY to default to low, because this lengthens a transfer to at least two clock cycles: one cycle to activate the AWVALID signal and another cycle to activate the AWREADY signal.**

##### Write data channel {.unnumbered .unlisted}

During a write burst, the master may activate the WVALID signal only when it outputs valid data. In addition, WVALID must remain asserted until the first rising clock edge after the slave's WREADY signal becomes valid.

The default level of the WREADY signal may be high, which means that the slave can accept the data to be written within one clock cycle.

The master must assert the WLAST signal on the last write transfer of a burst transaction.

##### Write response channel {.unnumbered .unlisted}

The slave may drive the BVALID signal only after it outputs a valid write response. In addition, BVALID must remain asserted until the first rising clock edge after the BREADY signal becomes valid.

The BREADY signal may default to high; in that case the master must be able to accept the write response within one clock cycle.

##### Read address channel {.unnumbered .unlisted}

The master may assert the ARVALID signal only when it outputs a valid address and control information. The master's ARVALID signal must remain asserted until the first rising clock edge after the slave's ARREADY signal becomes valid.

The default level of the ARREADY signal may be high or low, but the specification recommends high. When ARREADY is high, the slave can definitely accept a valid address.

**Note that the specification does not recommend ARREADY to default to low, because this lengthens a transfer to at least two clock cycles: one cycle to enable the ARREADY signal and another cycle to enable the ARVALID signal.**

[]{#p89}

##### Read data channel {.unnumbered .unlisted}

The slave may assert the RVALID signal only when it outputs valid read data. In addition, RVALID must remain asserted until the first rising clock edge after the master's RREADY signal becomes valid. **Even if the slave has only one source of read data, it may assert RVALID only after it has received a data request.**

The master interface uses the RREADY signal to indicate that it can accept data. The RREADY signal may default to high; in that case the master must be able to accept data as soon as it starts a read transaction.

The slave must assert the RLAST signal on the last transfer of a burst transaction.

#### 9.1.3.4 Relationships Between the Channels {#ch9-s1-3-4}

The AXI protocol explicitly specifies that certain relationships must be maintained between the channels, as follows:

First, a write response must follow closely after the last write transfer of the write transaction it belongs to; it must not be detached or out of order. Only then are the integrity of the write operation and the correctness of the subsequent processing guaranteed.

Second, read data must always appear after the read address it corresponds to, so that the read operation proceeds in the correct logical order.

Third, the channel handshakes must strictly follow the channel handshake dependencies, which ensures reliable and well-defined communication between the channels.

Beyond these, the AXI protocol specifies no other relationships. This means that within a transaction the write data may appear before the write address; this tends to happen when the write address channel passes through more register stages. Likewise, the write data may also appear at the same time as the write address.

Note: when the interconnect has to determine the target address space or the slave address space, it must reorder the address and the write data; only then is it ensured that the write data acts only on the slave it is associated with, and problems such as data being written to the wrong address space are avoided.

#### 9.1.3.5 Address Channel Control Signals and Address Description {#ch9-s1-3-5}

##### Address ID {.unnumbered .unlisted}

**AWID \[3:0\] and ARID \[3:0\]**: with only one master and one slave device, they may be set to any value.

##### Address structure {.unnumbered .unlisted}

**AWADDR \[31:0\] and ARADDR \[31:0\]**: the AXI protocol is based on burst transfers; the master only gives the address of the first byte of a burst, and the slave has to calculate the following addresses.

A burst must not cross a 4KB boundary; this prevents a burst from crossing the boundary between two slaves and limits the number of address increments a slave has to support.

##### Burst length {.unnumbered .unlisted}

**AWLEN \[7:0\] and ARLEN \[7:0\]**: ARLEN \[7:0\] determines the burst length of a read transfer, and AWLEN \[7:0\] determines the burst length of a write transfer.

AXI4 extends the burst length to support 1 to 256 transfers for the INCR burst type; the other transfer types still support bursts of 1 to 16 transfers (Burst\_Length = AxLEN \[7:0\]+1).

The burst transfer rules include: a wrapping burst must have a length of 2, 4, 8 or 16; a burst must not cross a 4KB boundary; early termination of a burst is not supported, all components must complete every burst, but the master can reduce the number of write transfers by deasserting the write strobes, and in a read burst the master can ignore the remaining read data to reduce the number of reads.

[]{#p90}

##### Burst size {.unnumbered .unlisted}

**ARSIZE \[2:0\] (read burst) and AWSIZE \[2:0\] (write burst)**: the value of AxSIZE is determined by the data width; for example, a 16-bit data width (2 bytes) corresponds to an AxSIZE of `3'b001`, a 32-bit width (4 bytes) to `3'b010`, and a 64-bit width to `3'b011`. AXI interfaces commonly use data widths of 32, 64 and 128 bits.

##### Burst type {.unnumbered .unlisted}

**AWBURST \[1:0\] and ARBURST \[1:0\]**:

FIXED: the address stays fixed during the burst; used for FIFO accesses.

INCR: incrementing burst; the address increments during the transfer, by an amount that depends on the value of AxSIZE.

WRAP: wrapping burst; similar to an incrementing burst, but it wraps around to a lower address at a specific high-address boundary. Its length can only be 2, 4, 8 or 16 transfers; the start address of the transfer is aligned to the size of each transfer, and the lowest address is aligned to the data size of the whole transfer. In applications the INCR incrementing burst is commonly used.

| AXBURST | Burst type |
|---|---|
| `2'b00` | FIXED |
| `2'b01` | INCR |
| `2'b10` | WRAP |
| `2'b11` | Reserved |

##### Other signals {.unnumbered .unlisted}

**WDATA and RDATA**: the write and read data line signals.

**WSTRB**: the byte-valid signal, indicating which bytes of the write data are valid. When WVALID is high, the byte lanes whose WSTRB is high must carry valid data. In typical applications all bits can be set to 1 so that all data is valid. The read channel has no such signal.

**WLAST and RLAST**: the write and read last-byte signals; driven high to indicate the last byte of the transfer, which means the transfer is ending.

#### 9.1.3.6 Dependencies Between the Channel Handshake Signals {#ch9-s1-3-6}

To prevent deadlock, the following dependency rules must be followed:

**During every transaction**:

The VALID signal issued by the AXI interface that sends information must not depend on the READY signal of the AXI interface that receives the information. In other words, the sender must not keep withholding its own VALID signal (data or address valid) just because it has not yet received the receiver's ready (READY) signal.

The AXI interface that receives information may wait for the other side's VALID signal before asserting its own READY signal. This means that the receiver may first check whether the sender has issued valid data or a valid address and then decide whether it is ready to receive.

Note: the VALID signal may become valid before the READY signal, and the READY signal may also be valid before VALID is detected; both cases help improve the efficiency of data transfers.

**In the related dependency diagrams**:

A signal pointed to by a single-headed arrow may become valid before or after the signal at the start of the arrow becomes valid.

A signal pointed to by a double-headed arrow may become valid only after the signal at the start of the arrow has become valid.

##### Read transfer dependency rules explained in detail {.unnumbered .unlisted}

**Master and ARREADY**:

[]{#p91}

When the master is ready to send a read address, i.e. to assert the ARVALID signal, it must not make this conditional on whether the slave has asserted ARREADY. The master must initiate the read address transfer on its own; it must not keep withholding a valid read address (not asserting ARVALID) just because the slave has not yet indicated that it is ready to accept the address (ARREADY valid), otherwise the transfer may never start and stall.

**Slave and ARVALID**:

When deciding whether it is ready to accept a read address (asserting ARREADY), the slave may first wait for the master to issue a valid read address (assert ARVALID). However, the slave may also assert ARREADY without waiting for ARVALID, to indicate that it can accept a read address at any time; this gives the slave some flexibility.

**Condition for the slave to assert RVALID**:

The slave may assert the RVALID signal, and thus get ready to send read data, only after it has confirmed that the master has sent a valid read address (ARVALID valid) and that it is itself ready to accept that read address (ARREADY valid), i.e. only after both ARVALID and ARREADY are asserted. This ensures that read data is sent only on the basis of a correctly transferred read address.

**Slave and RREADY**:

The slave must first assert the RVALID signal, indicating that it has valid read data to send; only after that may it wait for the master to assert RREADY, i.e. wait for the master to be ready to receive the read data. If the slave waited for RREADY before asserting RVALID, that would be an invalid order and would disrupt the normal read data transfer.

**Master and RVALID**:

When deciding whether it is ready to receive read data (asserting RREADY), the master may first wait for the slave to issue valid read data (assert RVALID), which matches the normal logic of waiting to receive data. The master also has autonomy: even if the slave has not yet asserted RVALID, the master may assert RREADY in advance to indicate that it is ready to receive read data, which likewise provides some flexibility.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p91_img1.png>){width=77%}

##### Write transfer dependency rules analysed in detail {.unnumbered .unlisted}

**Condition for the master to wait for the slave's READY signal**:

Only after the master has asserted AWVALID on the write address channel (indicating that a valid write address is to be sent) or WVALID on the write data channel (indicating that valid write data is to be sent) may it wait for the slave to assert the corresponding AWREADY signal (the slave is ready to accept the write address) or WREADY signal (the slave is ready to accept the write data). This means that the master must first be sure that it has valid content to transfer before it has any reason to look at whether the slave is ready to receive, which follows a sensible transfer order.

**Slave asserting AWREADY**:

When deciding whether to assert AWREADY (ready to accept the write address), the slave may first wait for the master's AWVALID or WVALID signal to become valid. In other words, the slave may first check whether the master has started a write address or write data transfer and then decide whether it is ready to accept the write address. The slave also has some autonomy, however: even if the master has not yet asserted AWVALID or WVALID, the slave may assert AWREADY in advance to indicate that it can accept a write address at any time, which gives it flexible room to operate.

[]{#p92}

**Slave asserting WREADY**:

Similarly, when asserting WREADY (ready to accept the write data), the slave may first wait until both the master's AWVALID and WVALID signals are valid, i.e. make sure that both the write address and the write data are under way before it gets ready to accept the write data; alternatively, the slave may assert WREADY before the master has asserted AWVALID or WVALID, to indicate that it is ready to accept the write data. This lets the slave operate flexibly according to the actual situation.

**Conditions for the slave to assert BVALID**:

To assert BVALID on the write response channel (indicating that a valid write response is to be sent), the slave must satisfy two important conditions at the same time. First, it must wait until both WVALID and WREADY on the write data channel are valid, which ensures that the write data has been transferred completely, because a write response can only be given once the data has actually been transferred. Second, it must wait for the WLAST signal to be valid, because the write response must by rule occur after the last data transfer of a write transaction; only when the last data transfer has finished may the slave send a valid write response. This guarantees the correct order and association between the write response and the write data transfer.

**Slave and master regarding the BREADY signal**:

The slave must first assert BVALID, indicating that it has a valid write response to send to the master; only after that may it wait for the master to assert BREADY, i.e. wait for the master to be ready to receive this write response. Reversing this order does not match the normal write response flow and causes transfer problems.

**Master waiting for and asserting BREADY**:

When deciding whether to assert BREADY (ready to receive the write response), the master has two options. It may first wait for the slave to assert BVALID, i.e. wait until a valid write response arrives from the slave, and then get ready to receive it; alternatively, it may assert BREADY in advance, before the slave has asserted BVALID, to indicate that it is ready to receive the write response. This shows the master's flexibility in this respect.

**The dependency diagram is as follows:**

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p92_img1.png>){width=86%}

##### Compatibility with AXI3 and related background {.unnumbered .unlisted}

**Compatibility**:

The write response dependencies of AXI4 differ from AXI3 in some respects. AXI3 has a specific expectation: it does not expect any component to accept write data and provide a write response before it has received a valid write address. The AXI4 protocol, however, allows by its rules the write data and the write response to be issued before the write address has been accepted, which makes AXI4 slaves not fully compatible with AXI3 slaves. Fortunately, AXI4 masters and AXI3 masters are fully compatible. In view of this, it is strongly recommended that AXI3 slaves implement the stricter AXI4 write response dependency diagram; this better ensures compatibility and correct data transfer when switching between, or mixing, applications of the different protocol versions.

**The slave's hazard-checking responsibility**:

Throughout a write transaction, by issuing the write response the slave takes on the important responsibility of hazard checking for the write transaction and all subsequent transactions. This hazard checking mainly serves to avoid situations, such as data conflicts or wrong transfer order, that could affect normal system operation, and to make sure that every write operation and the subsequent related operations proceed in the correct logic and order.

[]{#p93}

##### Detailed interpretation of the write response dependencies {.unnumbered .unlisted}

**Starting condition for the master to wait for the slave's READY signal**:

Only after the master has asserted AWVALID on the write address channel (meaning that the master is ready to send a valid write address) or WVALID on the write data channel (meaning that the master is ready to send valid write data) may it wait for the slave to assert the corresponding AWREADY signal (the slave is ready to accept the write address) or WREADY signal (the slave is ready to accept the write data). This reflects a sensible order: the master must first be sure that it has valid content to transfer before it has any reason to look at whether the slave is ready to receive.

**Flexibility of the condition for the slave to assert AWREADY**:

When deciding to assert AWREADY (ready to accept the write address), the slave may first wait for the master's AWVALID or WVALID signal to become valid. In other words, the slave may first check whether the master has started a write address or write data transfer and then decide whether it is ready to accept the write address. The slave also has some autonomy: even if the master has not yet asserted AWVALID or WVALID, the slave may assert AWREADY in advance to indicate that it can accept a write address at any time, which gives it room to operate flexibly according to the actual situation.

**Flexibility of the condition for the slave to assert WREADY**:

Similarly, when asserting WREADY (ready to accept the write data), the slave may first wait until both the master's AWVALID and WVALID signals are valid, i.e. make sure that both the write address and the write data are under way before it gets ready to accept the write data; alternatively, the slave may assert WREADY before the master has asserted AWVALID or WVALID, to indicate that it is ready to accept the write data. This shows the slave's flexibility: it can prepare for reception in advance depending on the specific scenario.

**Strict conditions for the slave to assert BVALID**:

To assert BVALID on the write response channel (indicating that a valid write response is to be sent), the slave must wait until several key signals are valid. Specifically, it must wait until AWVALID (write address valid), AWREADY (ready to accept the write address), WVALID (write data valid) and WREADY (ready to accept the write data) are all valid, which ensures that the preliminary exchange for both the write address and the write data transfer has completed correctly. In addition, it must wait for the WLAST signal to be valid, because by rule the write response must occur after the last data transfer of a write transaction; only when the last data transfer has fully completed does the slave have the basis and the conditions to send a valid write response. This guarantees the close association and correct order of the write response with the whole write data and write address flow.

**Order requirement between slave and master regarding the BREADY signal**:

The slave must first assert BVALID, indicating that it has a valid write response to send to the master; only after that may it wait for the master to assert BREADY, i.e. wait for the master to be ready to receive this write response. Violating this order does not match the normal write response flow and is likely to cause transfer anomalies, such as data loss or a stalled transfer.

**Flexibility of the master in waiting for and asserting BREADY**:

When deciding whether to assert BREADY (ready to receive the write response), the master has two possible ways of operating. It may first wait for the slave to assert BVALID, i.e. wait until a valid write response arrives from the slave, and then get ready to receive it; alternatively, it may assert BREADY in advance, before the slave has asserted BVALID, to indicate that it is ready to receive the write response. This flexibility allows the master to arrange its readiness for the write response according to the actual situation, for example the expected response time of the slave.

**The dependency diagram is as follows:**

[]{#p94}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p94_img1.png>){width=86%}

#### 9.1.3.7 Read/Write Timing Diagrams {#ch9-s1-3-7}

The following is a more detailed interpretation of each state of the AXI4 burst write timing:

##### Purpose of the state division {.unnumbered .unlisted}

An AXI4 burst write is divided into 7 states: write idle, write channel write-address wait, write channel write address, write data wait, write data loop, accept write response, and write end. This fine-grained division mainly makes it easier to build a state machine when writing the program later, so that the whole burst write proceeds in clear, orderly logic and the developer can precisely control and manage the operation flow and the signal changes of every phase.

##### Detailed description of each state {.unnumbered .unlisted}

**Write idle state**:

In this state the system is waiting, as if "on standby", for the burst trigger signal to arrive. Only when this trigger signal is received does the burst write formally start and move on to the following phases. For example, in a system on chip (SoC), a specific instruction or a signal generated by some external event may serve as this burst trigger signal and start a burst write to a memory location or another slave.

**Write channel write-address wait state**:

This phase mainly prepares the write address. First, the exact write address information is prepared, i.e. the value of AWADDR is fixed; this address specifies the target location the data is to be written to (for example the address of a specific storage location in the memory). Then the AWVALID signal is driven high; by driving it high the master tells the slave that it has a valid write address ready and waits for the slave to be ready to accept it, as if the master were "calling out" to the slave: "I have an address to write here, get ready to receive it".

**Write channel write address state**:

After the master drives AWVALID high, the slave monitors this signal. As soon as the slave detects that AWVALID is high, which means it has received the master's notice that a write address is ready, the slave responds with the AWREADY signal to indicate that it is ready to accept the write address. This process is like a simple "handover" between master and slave that ensures the write address passes smoothly from the master to the slave.

**Write data wait state**:

In this state the master starts preparing the data to be written. The master prepares the write data WDATA and drives WVALID high. Driving WVALID high again tells the slave that the master now has valid data to be written and is waiting for the slave to respond; it is similar to the notification in the write address phase, except that this time it concerns the data.

**Write data loop state**:

[]{#p95}

After the slave receives the WVALID signal from the master, it confirms that the data WDATA is valid and accepts it, then issues the WREADY signal to tell the master that it is ready to accept this data. Because AXI4 uses burst transfers, this data transfer repeats in a loop as long as the flag WLAST, which marks the last data item, has not been received. In other words, the master keeps sending the data items of a batch in this way and the slave accepts them one by one, until all the data of the burst write has been transferred. The whole process is like a repeating "data relay chain" that ensures the batch of data is transferred in order from the master to the slave.

**Accept write response state**:

After the slave has successfully received all the data of the burst write, it issues the BVALID signal, indicating that a valid write response has been generated for this burst write; the response may include feedback such as whether the write succeeded. When the master receives the BVALID signal from the slave, it responds with the BREADY signal to indicate that it is ready to receive this write response, which completes the transfer of the write response between master and slave.

**Write end state**:

When the write response has been transferred, this burst write is essentially finished. The master now has to drive low the related signals that are still high, returning all signals to their initial or idle state; the whole system then re-enters the write idle state and waits for the trigger signal of the next burst write, ready for the next round of data writing, like "tidying up" after finishing a job and waiting for the next one to start.

Through the orderly switching between these 7 states and the correct handling of the signals in each state, an AXI4 burst write accurately and efficiently completes the writing of a batch of data and the related response feedback between master and slave, ensuring the integrity of the data transfer and the normal operation of the system.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p95_img1.png>){width=86%}

##### AXI4 burst read timing states explained {.unnumbered .unlisted}

**Read idle state**

This is the initial state of the whole burst read. In this state the system is as if "on standby", waiting for a burst trigger signal to start the read operation. This trigger signal may come from a processor instruction or another control module; its appearance indicates that a batch of data has to be read from a memory location or a slave.

**Read channel write-address wait state (sic: read address; also in the next state name)**

In this phase the master prepares the target address for the read operation. The master determines the location of the data to be read and prepares the corresponding read address information (ARADDR). The master then drives the ARVALID signal high; this signal acts like a "notification flag" telling the slave that the master has a valid read address ready and is waiting for the slave to confirm acceptance.

**Read channel write address state**

[]{#p96}

The slave continuously monitors the ARVALID signal. When it detects that ARVALID is high, it knows that the master has sent a valid read address. The slave then responds with the ARREADY signal, indicating that it is ready to accept this read address. This step completes the handover of the read address between master and slave.

**Read data wait state**

After receiving and confirming the read address, the slave starts preparing the data requested by the master. When the slave has the data (RDATA) ready, it drives the RVALID signal high. Driving this signal high tells the master that the slave has valid data to send and is waiting for the master to be ready to receive it.

**Read data loop state**

When the master detects the RVALID signal from the slave, it confirms that the data (RDATA) is valid and gets ready to receive it. The master then sends the RREADY signal to the slave, indicating that it is ready to receive this data. Because AXI4 uses burst transfers, this data transfer repeats in a loop as long as the flag RLAST, which marks the last data item, has not been received. During this loop the master keeps receiving the data sent by the slave, and the slave keeps sending the next data item according to the master's RREADY signal, until all the data of the burst read has been transferred.

**Read end state**

When the master has received all the data of the burst read, this read operation is nearly finished. The master now has to drive low the signals that are still high, returning all signals to their initial or idle state; the system then re-enters the read idle state and waits for the trigger signal of the next burst read.

##### Understanding the two relationships that must be maintained {.unnumbered .unlisted}

**Read data must always follow the address its data is associated with**

This is the key rule that guarantees the accuracy of data reads. In an AXI4 burst read, the read address is sent first, and the slave uses this address to look up and prepare the corresponding data. Only after the master has sent a valid read address and the slave has confirmed acceptance of this address does the slave prepare and send the data. If the read data did not follow the correct address, the data read could fail to match the expected storage location. For example, in a memory-read scenario, not following this rule could lead to data being read from the wrong memory location, causing a system error or a wrong calculation result.

**The write response must always appear at the end of the write transaction it is associated with**

In a write operation, the write response is the slave's feedback on the master's write transaction. It informs the master of the completion status of the write, for example whether the data was written successfully. The write response must appear after the whole write transaction has completed, in particular after the last write data transfer has finished. This is because the write response is produced on the basis of the result of the whole write operation; if the write response appeared early or out of order with the write transaction, the master could misinterpret the state of the write operation. For example, when writing data to a storage device, if the write response appeared before all the data had been written, the master could assume that the write had completed successfully while the data had in fact not been fully stored, leading to data loss or inconsistent system data.

[]{#p97}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p97_img1.jpg>){width=92%}

## 9.2 DDR3 Introduction {#ch9-s2}

### 9.2.1 Basic Concepts of DDR3 {#ch9-s2-1}

The full name is "Double-Data-Rate Three Synchronous Dynamic Random Access Memory", i.e. "third-generation double-data-rate synchronous dynamic random-access memory" or "synchronous dynamic random-access memory"; it is a member of the DRAM family.

Its performance characteristics show outwardly as synchronous, dynamic and random; these three concepts are the distinctive labels that set it apart from other memories.

#### Analysis of the performance characteristics {.unnumbered .unlisted}

**Double data rate:**

DDR3 SDRAM and the other memories whose names begin with DDR (such as DDR1, DDR2, DDR4, etc.) all input and output data on both clock edges, i.e. data is output twice in one cycle, once on the rising edge and once on the falling edge.

SDRAM, by contrast, outputs data only once per cycle, on the rising edge, so at the same frequency DDR3 SDRAM is twice as fast as SDRAM.

**Synchronous:**

Unlike asynchronous DRAM, DDR3 SDRAM has a synchronous interface: its operating clock frequency is the same as that of the corresponding controller (CPU/FPGA), and internal command issue and data transfer are both referenced to this clock, achieving synchronous operation.

**Dynamic:**

DDR3 SDRAM must be refreshed continuously so that the data in the memory array is not lost.

**Random:**

Data in DDR3 SDRAM is not stored linearly in sequence; any address can be specified freely for reading and writing.

#### Development history {.unnumbered .unlisted}

1.  SDRAM has gone through five generations so far: the first generation SDR SDRAM, the second DDR SDRAM, the third DDR2 SDRAM, the fourth DDR3 SDRAM and the fifth DDR4 SDRAM.

2.  The first generation, SDR SDRAM, uses a single-ended clock signal and samples data only on the rising clock edge; because of their higher operating frequencies, the following four generations use a differential clock signal and double-edge sampling, which is faster and consumes less power.

3.  As technology has developed and manufacturing processes have improved, the integration density of the five SDRAM generations has kept increasing and the core voltage has kept decreasing (SDR: 3.3 V, DDR: 2.5 V, DDR2: 1.8 V, DDR3: 1.5 V, DDR4: 1.2 V); this is also an important reason for the higher speed and lower power consumption.

[]{#p98}

#### Advantages and disadvantages {.unnumbered .unlisted}

**Advantages:** large storage capacity, fast read/write speed and a relatively low price; it is widely used in the memory field.

**Disadvantages:** it must be refreshed continuously to keep the data reliable, and the row and column address lines are time-multiplexed, so the operation timing requirements are strict and the control logic is fairly complex, which beginners find difficult.

### 9.2.2 Operating Principle of DDR3 SDRAM {#ch9-s2-2}

#### Storage structure and data storage method {.unnumbered .unlisted}

**Memory array:**

DDR3 SDRAM consists of memory arrays, and data is stored in memory cells. These memory cells are arranged as a matrix, forming a structure of rows and columns.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p98_img1.png>){width=82%}

**Random access:**

Data can be read and written at freely specified addresses, which means that a specific memory cell can be accessed by specifying a row address and a column address. The data is not stored linearly in sequence; this random-access property lets DDR3 SDRAM respond quickly to read/write requests at different addresses.

#### Clock synchronisation and data transfer {.unnumbered .unlisted}

**Synchronous interface:** DDR3 SDRAM has a synchronous interface: the frequency of its operating clock is the same as the clock frequency of the corresponding controller (such as a CPU or FPGA). This lets the memory work synchronously with the controller and ensures that commands and data are transferred accurately.

**Double-edge sampling:**

DDR3 SDRAM inputs and outputs data on both clock edges, i.e. within one clock cycle data is output once on the rising edge and once on the falling edge. This greatly increases the data transfer rate: compared with conventional SDRAM (which outputs data only on the rising clock edge), it is twice as fast.

[]{#p99}

**Differential clock signal:**

To reduce interference, DDR3 SDRAM and the later SDRAM generations use a differential clock signal as the synchronous clock. A differential clock signal has better noise immunity and provides a more stable clock reference in high-speed data transfer.

#### Refresh mechanism {.unnumbered .unlisted}

**Dynamic nature:** DDR3 SDRAM is a dynamic memory, which means that the data in the memory cells must be refreshed continuously to remain valid. Because the capacitors in the memory cells gradually discharge over time, data may be lost. DDR3 SDRAM therefore has to be refreshed periodically to recharge the capacitors in the memory cells and ensure that no data is lost.

**Refresh process:** a refresh operation is usually started by a refresh command issued by the controller. DDR3 SDRAM then automatically refreshes the rows of the memory array one after another to keep the data intact. The refresh frequency depends on the characteristics of the memory and the operating environment, generally between a few milliseconds and a few tens of milliseconds.

#### Time-multiplexed address lines {.unnumbered .unlisted}

**Address multiplexing:** DDR3 SDRAM time-multiplexes the row and column address lines. At the start of a read or write operation, the row address is sent first and then the column address. This reduces the number of address lines, increases the packaging density and lowers the cost.

**Address decoding:** the address decoder inside the memory selects the corresponding memory cell for the read/write operation according to the received row address and column address. Address decoding takes a certain amount of time, so the operation timing requirements are strict.

In summary, DDR3 SDRAM achieves high-speed, high-capacity data storage and access through techniques such as the synchronous interface, double-edge sampling, the refresh mechanism and time-multiplexed address lines. However, these features also make its control logic fairly complex, and strict operation timing is needed to ensure correct data transfer and storage.

### 9.2.3 DDR3 SDRAM Device Pin Description {#ch9-s2-3}

DDR3 SDRAM pin diagram

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p99_img1.png>){width=47%}

Note that "x4", "x8" and "x16" here stand for data widths of 4 bit, 8 bit and 16 bit respectively. The "#" symbol means that the corresponding signal is active low. A dash means that the pin function is the same for x8 and x4, whereas for x16 the pin functions, although alike, differ from those of the other two; here we discuss x16.

[]{#p100}

Because DDR3 SDRAM devices differ in capacity, data width, manufacturer and so on, the bank address, address bus, data bus, data mask, etc. may differ in width. However, the names of the input/output pins and the functions they perform are the same. The figure above shows in some detail the pin diagrams of DDR3 SDRAM chips of different widths. For the more important input/output pins, we take a DDR3 SDRAM chip made by Micron with a capacity of 4Meg x 16 x 4Banks (sic: DDR3 has 8 banks, BA is 3 bits below) as the example to introduce their functions, i.e. to describe the pin functions of DDR3 SDRAM.

| Pin | Width | Type | Function |
|:-------|:------|:------|:----------------------------------------------|
| CLK, CLK# | 2bit | input | System clock: the DDR3 SDRAM is driven by the system differential clock; all DDR3 SDRAM input signals are sampled on the rising and falling clock edges. CLK also increments the internal burst counter and controls the output registers. |
| CKE | 1bit | input | Clock enable: masks the system clock and freezes the current operation; active high. Only while this signal is active can all signals be passed correctly into the SDRAM. |
| CS# | 1bit | input | Chip select: masks and enables all input/output ports except CLK, CKE and DQM; active low. When high, all commands are masked, but read/write bursts already in progress are not affected. |
| CAS# | 1bit | input | Column address strobe: active low; when low, A[8:0] carries the column address. |
| RAS# | 1bit | input | Row address strobe: active low; when low, A[12:0] carries the row address. |
| WE# | 1bit | input | Write enable, active low; when low, it enables write operations and precharge. {CS#, CAS#, RAS#, WE#} form the DDR3 SDRAM operation command. |
| LDM | 1bit | input | Data mask: LDM is the low-byte mask; if the signal is high, the low byte of the data bus is high-impedance at the rising clock edge of the next clock cycle. |
| UDM | 1bit | input | Data mask: UDM is the high-byte mask; if the signal is high, the low byte (sic: high byte) of the data bus is high-impedance at the rising clock edge of the next clock cycle. |
| LDQS/# | 2bit | input | Low-byte data strobe: differential clock |
| UDQS/# | 2bit | input | High-byte data strobe: differential clock |
| BA | 3bit | input | L-Bank address: selects the logical bank on which the data operation is performed. |
| A | 12bit | input | Address bus (sic: A[12:0] is 13 bits): its meaning differs with the command; this is described in detail later. |
| DQ | 16bit | inout | Data bus: multiplexed data input/output. |

[]{#p101}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p101_img1.png>){width=92%}

As the figure above shows:

DDR3 SDRAM contains a logic control unit that includes the mode register and the command decoder. Commands are input to this logic control unit from outside via CS_N, RAC_N (sic: RAS_N), CAS_N, WE_N and the address bus. After these commands are decoded by the command decoder, the control parameters are stored in the mode register, and the logic control unit then controls the operation of the logic. The address information input from outside via the address bus assists the logic control unit in its logic control. In addition, the multiplexed address bus works together with internal blocks such as the bank control logic, the row address multiplexer, the column address counter/latch and the column decoder, so that the memory cell in the memory array corresponding to the row and column address can be selected accurately for the data access.

### 9.2.4 Storage Capacity and Speed Grade of DDR3 SDRAM {#ch9-s2-4}

In the text above we mentioned terms such as the capacity and data width of DDR3 SDRAM several times, and many readers may be puzzled by them: how, for example, is the capacity of a DDR3 SDRAM calculated, and how are the parameters related to each other? Next, taking three DDR3 SDRAM chips made by Micron as examples, we explain to readers the meaning of the parameters related to the storage capacity of DDR3 SDRAM chips and how the storage capacity is calculated. A screenshot of the SDRAM storage capacity parameters is also shown.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p101_img2.png>){width=92%}

The figure shows three DDR3 SDRAM chips from Micron; we pick one of them, "MT41J64M16", to introduce the capacity calculation. "Micron" and "MT41J64M16" stand for the manufacturer and the part number of this DDR3 SDRAM chip respectively.

[]{#p102}

"8Meg×16×8Banks" is the actual parameter that expresses the storage capacity of the SDRAM. Here, "8Meg" is the number of memory cells contained in a single L-Bank, calculated as the product of the number of row addresses and the number of column addresses of a single memory array. For this chip, the row address bus is A0 - A12 and the row address width is 13 bits, so the number of row addresses is 8192 (2^13, i.e. 8K) rows; the column address width is 10 bits, so the number of column addresses is 1024 (2^10, i.e. 1K) columns. The number of memory cells in a single L-Bank is the number of row addresses (8192) multiplied by the number of column addresses (1024), which gives 8M (8K×1K = 8M). "16" is the data width, i.e. the number of bits stored in each memory cell. 8Meg multiplied by 16 is the number of bits that can be stored in a single L-Bank. "8BANKS" is the number of L-Banks in one SDRAM; this DDR3 SDRAM chip contains 8 L-Banks. It follows that the storage capacity of the DDR3 SDRAM chip is 1024MBit (8Meg×16×8BANKS).

The capacity calculation can be simplified to: storage capacity (bit) = memory cells per L-Bank × data width (bit) × number of L-Banks. In the same way, readers can use this method to calculate the storage capacity of other SDRAM chips.

That completes the calculation of the DDR3 SDRAM storage capacity. Next we explain another concept of DDR3 SDRAM chips: the speed grade. A screenshot of the parameters related to the DDR3 SDRAM speed grade is also shown.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p102_img1.png>){width=92%}

Six related parameters, including the speed grade, are listed here.

First is the clock frequency (Clock Frequency) in MHz (sic: the table lists Data Rate in MT/s); the listed value is the maximum clock frequency at which the SDRAM operates normally, and in operation the SDRAM may only run at or below this clock frequency.

Next is tRCD, the waiting time from writing the activate command to the start of the data read/write; the listed value is the minimum waiting time, in ns.

Then there is tRP, the waiting time from writing the precharge command until the precharge is complete; the listed value is also the minimum waiting time, likewise in ns.

There is also CL (CAS(READ) latency), the column address strobe latency, which is the waiting time from writing the data read command until the first valid data is output, in ns.

Last is Target tRCD - tRP - CL, the minimum number of clock cycles of the tRCD, tRP and CL waits at the maximum operating frequency.

Depending on the differences in all of these parameters, DDR3 SDRAM chips of the same part number are divided into different speed grades, which is rather similar to the way FPGA speed grades are divided. When selecting or using DDR3 SDRAM chips, readers should pay attention to these parameters to avoid problems.

IP configuration:

First, search for mig in the IP Catalog. This IP is a controller developed by Xilinx for controlling DDR reads and writes; we only need to provide the corresponding bus timing to read and write the DDR. MIG provides two kinds of bus: one is the app interface and the other is the AXI bus interface used in this section.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p102_img2.png>){width=92%}

[]{#p103}

Double-click the IP core to open the configuration interface.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p103_img1.png>){width=92%}

Select the AXI interface in the red box (AXI4 Interface); if it is not selected, the default is the app interface. Then click Next:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p103_img2.png>){width=92%}

Keep the defaults here and click Next:

[]{#p104}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p104_img1.png>){width=92%}

Since we are using DDR3 memory chips, select DDR3 SDRAM here, then click Next:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p104_img2.png>){width=92%}

Following the order of the red boxes, select the DDR3 operating frequency, the memory part and the DDR3 data width:

[]{#p105}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p105_img1.png>){width=92%}

Here set the AXI data width to the maximum, 256, then click Next. Xilinx recommends using a wide data path at a low frequency wherever possible in a design to achieve a higher data bandwidth:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p105_img2.png>){width=92%}

Select 200 MHz for the input clock, then configure the settings in the order shown in the figures:

[]{#p106}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p106_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p106_img2.png>){width=92%}

[]{#p107}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p107_img1.png>){width=92%}

Select the option to import a UCF and click Next:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p107_img2.png>){width=92%}

[]{#p108}

Select Read XDC/UCF, locate the ucf file provided in the cloud drive materials, then click Validate, and after that just keep clicking Next.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p108_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p108_img2.png>){width=92%}

[]{#p109}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p109_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p109_img2.png>){width=92%}

[]{#p110}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p110_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p110_img2.png>){width=92%}

[]{#p111}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p111_img1.png>){width=48%}

## 9.3 Code Analysis {#ch9-s3}

Following the earlier steps, open vivado and create the project, then create our RTL design file. Click Add Source -\> select the option the arrow points to (add or create design sources) and click NEXT -\> in the next window choose create file -\> enter the module name in the second row and select the directory where the design file is stored in the third row -\> select the rtl folder under the corresponding project folder to store the design file, and finally complete the creation of the design file.

```verilog
`timescale 1ns / 1ps
module AXI_Master_Drive(
    input                   aclk                   ,
    input                   aresetn                ,
    input                   i_init_calib_complete   ,
    output reg    [3 :0]    M_AXI_AWID              ,
    output reg    [29:0]    M_AXI_AWADDR            ,
    output reg    [7 :0]    M_AXI_AWLEN             ,
    output reg    [2 :0]    M_AXI_AWSIZE            ,
    output reg    [1 :0]    M_AXI_AWBURST           ,
    output reg    [0 :0]    M_AXI_AWLOCK            ,
    output reg    [3 :0]    M_AXI_AWCACHE           ,
    output reg    [2 :0]    M_AXI_AWPROT            ,
    output reg    [3 :0]    M_AXI_AWQOS             ,
    output reg              M_AXI_AWVALID           ,
    input                   M_AXI_AWREADY           ,
```

[]{#p112}

```verilog
    output reg    [255:0]   M_AXI_WDATA             ,
    output reg    [31:0]    M_AXI_WSTRB             ,
    output reg              M_AXI_WLAST             ,
    output reg              M_AXI_WVALID            ,
    input                   M_AXI_WREADY            ,
    input [3 :0]            M_AXI_BID               ,
    input [1 :0]            M_AXI_BRESP             ,
    input                   M_AXI_BVALID            ,
    output  reg             M_AXI_BREADY            ,
    output  reg   [3 :0]    M_AXI_ARID              ,
    output  reg   [29:0]    M_AXI_ARADDR            ,
    output  reg   [7 :0]    M_AXI_ARLEN             ,
    output  reg   [2 :0]    M_AXI_ARSIZE            ,
    output  reg   [1 :0]    M_AXI_ARBURST           ,
    output  reg   [0 :0]    M_AXI_ARLOCK            ,
    output  reg   [3 :0]    M_AXI_ARCACHE           ,
    output  reg   [2 :0]    M_AXI_ARPROT            ,
    output  reg   [3 :0]    M_AXI_ARQOS             ,
    output  reg             M_AXI_ARVALID           ,
    input                   M_AXI_ARREADY           ,
    input [3 :0]            M_AXI_RID               ,
    input [255:0]           M_AXI_RDATA             ,
    input [1 :0]            M_AXI_RRESP             ,
    input                   M_AXI_RLAST             ,
    input                   M_AXI_RVALID            ,
    output             reg  M_AXI_RREADY
);
localparam                  P_ST_INIT   =   0   ,
                            P_ST_IDLE   =   1   ,
                            P_ST_WRITE  =   2   ,
                            P_ST_READ   =   3   ;
localparam                  P_LEN       =   256  ;
reg  [7 :0]                 r_st_current        ;
reg  [7 :0]                 r_st_next           ;
reg  [15:0]                 r_st_cnt            ;
reg  [15:0]                 r_read_cnt;
wire                        w_aw_act            ;
wire                        w_w_act             ;
wire                        w_br_act            ;
wire                        w_ar_act            ;
wire                        w_r_act             ;
assign w_aw_act      = M_AXI_AWVALID & M_AXI_AWREADY   ;
assign w_w_act       = M_AXI_WVALID  & M_AXI_WREADY    ;
assign w_br_act      = M_AXI_BVALID  & M_AXI_BREADY    ;
```

[]{#p113}

```verilog
assign w_ar_act      = M_AXI_ARVALID & M_AXI_ARREADY   ;
assign w_r_act       = M_AXI_RVALID  & M_AXI_RREADY    ;
always@(posedge aclk)
begin
    if(!aresetn)
        r_st_current <= P_ST_IDLE;
    else
        r_st_current <= r_st_next;
end
always@(*)
begin
    case(r_st_current)
        P_ST_INIT   : r_st_next <= i_init_calib_complete ? P_ST_IDLE : P_ST_INIT;
        P_ST_IDLE   : r_st_next <= P_ST_WRITE;
        P_ST_WRITE  : r_st_next <= w_br_act     ? P_ST_READ : P_ST_WRITE;
        P_ST_READ   : r_st_next <= r_read_cnt == P_LEN - 1 && w_r_act  ? P_ST_IDLE : P_ST_READ;
        default     : r_st_next <= P_ST_IDLE;
    endcase
end

always@(posedge aclk)
begin
    if(!aresetn)
        r_st_cnt <= 'd0;
    else if(r_st_current != r_st_next)
        r_st_cnt <= 'd0;
    else
        r_st_cnt <= r_st_cnt + 1;
end
always@(posedge aclk)
begin
    if(!aresetn) begin
        M_AXI_AWID       <= 'd0;
        M_AXI_AWADDR     <= 'd0;
        M_AXI_AWLEN      <= 'd0;
        M_AXI_AWSIZE     <= 'd0;
        M_AXI_AWBURST    <= 'd0;
        M_AXI_AWLOCK     <= 'd0;
        M_AXI_AWCACHE    <= 'd0;
        M_AXI_AWPROT     <= 'd0;
        M_AXI_AWQOS      <= 'd0;
```

[]{#p114}

```verilog
        M_AXI_AWVALID    <= 'd0;
    end else if(w_aw_act) begin
        M_AXI_AWID       <= 'd0;
        M_AXI_AWADDR     <= 'd0;
        M_AXI_AWLEN      <= 'd0;
        M_AXI_AWSIZE     <= 'd0;
        M_AXI_AWBURST    <= 'd0;
        M_AXI_AWLOCK     <= 'd0;
        M_AXI_AWCACHE    <= 'd0;
        M_AXI_AWPROT     <= 'd0;
        M_AXI_AWQOS      <= 'd0;
        M_AXI_AWVALID    <= 'd0;
    end else if(r_st_current == P_ST_WRITE && r_st_cnt == 0) begin
        M_AXI_AWID       <= 'd0;
        M_AXI_AWADDR     <= 'd0;
        M_AXI_AWLEN      <= P_LEN - 1;
        M_AXI_AWSIZE     <= 3'b101;
        M_AXI_AWBURST    <= 'd1;
        M_AXI_AWLOCK     <= 'd0;
        M_AXI_AWCACHE    <= 4'b0010;
        M_AXI_AWPROT     <= 'd0;
        M_AXI_AWQOS      <= 'd0;
        M_AXI_AWVALID    <= 'd1;
    end
end
always@(posedge aclk)
begin
    if(!aresetn)
        M_AXI_WDATA <= 'd0;
    else if(M_AXI_WDATA == P_LEN - 1 && w_w_act)
        M_AXI_WDATA <= 'd0;
    else if(w_w_act)
        M_AXI_WDATA <= M_AXI_WDATA + 1;
    else
        M_AXI_WDATA <= M_AXI_WDATA;
end
always@(posedge aclk)
begin
    if(!aresetn)
        M_AXI_WVALID <= 'd0;
    else if(M_AXI_WDATA == P_LEN - 1 && w_w_act)
        M_AXI_WVALID <= 'd0;
    else if(w_aw_act)
        M_AXI_WVALID <= 'd1;
```

[]{#p115}

```verilog
    else
        M_AXI_WVALID <= M_AXI_WVALID;
end
always@(posedge aclk)
begin
    if(!aresetn)
        M_AXI_WLAST <= 'd0;
    else if(M_AXI_WDATA == P_LEN - 1 && w_w_act)
        M_AXI_WLAST <= 'd0;
    else if(M_AXI_WDATA == P_LEN - 2)
        M_AXI_WLAST <= 'd1;
    else
        M_AXI_WLAST <= M_AXI_WLAST;
end
always@(*)
begin
    M_AXI_WSTRB = 32'hffffffff;
end
always@(posedge aclk)
begin
    if(!aresetn)
        M_AXI_BREADY <= 'd0;
    else if(w_br_act)
        M_AXI_BREADY <= 'd0;
    else if(M_AXI_WLAST)
        M_AXI_BREADY <= 'd1;
    else
        M_AXI_BREADY <= M_AXI_BREADY;
end
always@(posedge aclk)
begin
    if(!aresetn) begin
        M_AXI_ARID     <= 'd0;
        M_AXI_ARADDR   <= 'd0;
        M_AXI_ARLEN    <= 'd0;
        M_AXI_ARSIZE   <= 'd0;
        M_AXI_ARBURST  <= 'd0;
        M_AXI_ARLOCK   <= 'd0;
        M_AXI_ARCACHE  <= 'd0;
        M_AXI_ARPROT   <= 'd0;
        M_AXI_ARQOS    <= 'd0;
        M_AXI_ARVALID  <= 'd0;
    end else if(w_ar_act) begin
        M_AXI_ARID     <= 'd0;
```

[]{#p116}

```verilog
        M_AXI_ARADDR   <= 'd0;
        M_AXI_ARLEN    <= 'd0;
        M_AXI_ARSIZE   <= 'd0;
        M_AXI_ARBURST  <= 'd0;
        M_AXI_ARLOCK   <= 'd0;
        M_AXI_ARCACHE  <= 'd0;
        M_AXI_ARPROT   <= 'd0;
        M_AXI_ARQOS    <= 'd0;
        M_AXI_ARVALID  <= 'd0;
    end else if(r_st_current == P_ST_READ && r_st_cnt == 0) begin
        M_AXI_ARID     <= 'd0;
        M_AXI_ARADDR   <= 'd0;
        M_AXI_ARLEN    <= P_LEN - 1;
        M_AXI_ARSIZE   <= 3'b101;
        M_AXI_ARBURST  <= 'd1;
        M_AXI_ARLOCK   <= 'd0;
        M_AXI_ARCACHE  <= 4'b0010;
        M_AXI_ARPROT   <= 'd0;
        M_AXI_ARQOS    <= 'd0;
        M_AXI_ARVALID  <= 'd1;
    end
end
always@(posedge aclk)
begin
    if(!aresetn)
        M_AXI_RREADY <= 'd0;
    else if(r_read_cnt == P_LEN - 1 && w_r_act)
        M_AXI_RREADY <= 'd0;
    else if(w_ar_act)
        M_AXI_RREADY <= 'd1;
    else
        M_AXI_RREADY <= M_AXI_RREADY;
end
always@(posedge aclk)
begin
    if(!aresetn)
        r_read_cnt <= 'd0;
    else if(r_read_cnt == P_LEN - 1 && w_r_act)
        r_read_cnt <= 'd0;
    else if(w_r_act)
        r_read_cnt <= r_read_cnt + 1;
    else
        r_read_cnt <= r_read_cnt;
end
```

[]{#p117}

```verilog
endmodule
```

This code mainly uses a state machine to control the AXI timing; its function is to perform a burst write and a burst read starting at address 0. Interested readers can read through it on their own: the code is fairly simple and meets the AXI bus timing.

## 9.4 Synthesis, Place & Route and Bitstream Generation {#ch9-s4}

### Setting up mark debug for debugging {.unnumbered .unlisted}

Add the debug core in the following order, then save:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p117_img1.png>){width=24%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p117_img2.png>){width=92%}

[]{#p118}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p118_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p118_img2.png>){width=92%}

[]{#p119}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p119_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p119_img2.png>){width=92%}

[]{#p120}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p120_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p120_img2.png>){width=63%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p120_img3.jpg>){width=92%}

[]{#p121}

## 9.5 On-board Verification {#ch9-s5}

After downloading the bitstream, open the VIO window and set the reset to 0, so that the AXI master module is held in reset all the time. Then press key1 to reset the MIG core: LED4 lights up, which shows that MIG initialization has completed.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p121_img1.png>){width=92%}

Open the ILA window, set the trigger to wdata not equal to 0 and start the trigger: it keeps waiting, because our master module is still held in reset. The VIO reset control must be released before write data can be generated.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p121_img2.png>){width=92%}

Here we set the VIO to 1, and the master is released from reset.

[]{#p122}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p122_img1.png>){width=92%}

After the trigger, the write data can be seen to start from 0: data transfer begins when the handshake signals are valid, the write data is held unchanged while valid is inactive, and last goes high when the last data word is written.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p122_img2.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p122_img3.png>){width=92%}

Reading the data gives the same result.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p122_img4.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p122_img5.png>){width=92%}

This completes the DDR3 read/write test over the AXI interface. Interested readers can refer to other materials for more thorough study.

[]{#p123}

# Chapter 10. Eye-Diagram Test over the Optical Fiber Interface {#ch10}

## 10.1 Optical Fiber Introduction {#ch10-s1}

An optical fiber interface, or optical port for short, is the physical interface used to connect fiber-optic cables. It works on the principle of total internal reflection, which occurs when light passes from an optically denser medium into an optically thinner one. By the structure of the connector, optical fiber interfaces are divided into many types, including FC, SC, ST, LC, D4, DIN, MU, MT and others.

Here we focus on the LC-type optical fiber interface. The LC-type connector was developed by Bell Labs and is built on the easy-to-operate modular jack (RJ) latch principle. The pin and sleeve it uses are 1.25 mm in size, half the size used by ordinary SC, FC and similar interfaces. This size allows a higher density of fiber connectors in a fiber distribution frame. At present, the LC-type connector dominates in the single-mode SFF field, and its use in the multi-mode field is also growing fast.

![LC connector and SFP optical module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p123_img1.jpg>){width=92%}

As shown in the figure, the LC connector mates with the SFP optical module. There are 2 channels: one is used to transmit data, and the other is used as the connection channel.

The optical module is a vital component of an optical fiber communication system. It converts between optical and electrical signals and has both receive and transmit functions. An optical module generally consists of optoelectronic devices, functional circuits, an optical interface and other parts, and the optoelectronic devices in turn comprise a transmitter part and a receiver part.

SFP (Small Form - factor Pluggable) is a small form-factor pluggable optical module.

### Appearance and Size {.unnumbered .unlisted}

The SFP optical module is small and has a compact design, so it is easy to plug in and pull out. Its small size makes it widely used in network equipment with limited space; for example, switches, routers and similar equipment can integrate more interfaces in a limited port space.

### Application Scenarios {.unnumbered .unlisted}

SFP optical modules are mainly used in data communication and telecommunications. In a data center, they provide high-speed data transmission and connect different network devices, for example servers to switches. In telecom networks, they are used in access networks, metropolitan area networks and so on, for long-distance signal transmission.

### Functional Features {.unnumbered .unlisted}

**Optical-Electrical Conversion**

The SFP optical module converts between optical and electrical signals. At the transmitting end, it converts the electrical signal into an optical signal, which is transmitted over the optical fiber; at the receiving end, it converts the received optical signal back into an electrical signal for the network equipment to process. This optical-electrical conversion is the core of optical fiber communication.

[]{#p124}

**Support for Multiple Data Rates**

It can support many different data rates, from 100 Mbps to 10 Gbps and even higher. SFP optical modules of different rates meet the needs of different network applications. For example, an enterprise LAN may need only 100 Mbps or 1 Gbps, while backbone connections inside a large data center need high-rate SFP optical modules of 10 Gbps or even 40 Gbps or 100 Gbps.

**Support for Multiple Transmission Distances**

SFP optical modules support different transmission distances. Depending on the module type, the distance ranges from a few hundred meters (e.g. short-distance transmission over multi-mode fiber) to tens of kilometers or even over a hundred kilometers (e.g. long-distance transmission over single-mode fiber). For example, data transmission within one building may need only a few hundred meters, while connecting different data centers in a metropolitan area network may need tens of kilometers.

**Wavelength Diversity**

SFP optical modules come in several operating wavelengths. Common ones are 850 nm (for short-distance transmission over multi-mode fiber), 1310 nm and 1550 nm (for long-distance transmission over single-mode fiber), among others. Modules of different wavelengths have different transmission characteristics in the fiber; choosing a module of a suitable wavelength optimizes the transmission performance and distance of the network.

### Types {.unnumbered .unlisted}

**Electrical SFP Module**

The electrical SFP module is used for short-distance copper cable connections: it transmits the electrical signal over copper cable, with no optical-electrical conversion. This module is usually used for short connections between devices, such as devices in the same cabinet.

**Optical SFP Module**

The optical SFP module is the most common type. It is further divided into single-mode and multi-mode optical modules.

A single-mode SFP optical module uses single-mode fiber and is suited to long-distance, high-rate transmission. Single-mode fiber has a thin core in which the optical signal propagates in a single mode, which reduces signal attenuation and allows long-distance transmission.

A multi-mode SFP optical module uses multi-mode fiber and is suited to short-distance, relatively low-rate transmission. Multi-mode fiber has a thicker core in which the optical signal propagates in multiple modes; its cost is relatively low, and it is commonly used for data networks inside buildings.

## 10.2 GT Transceiver Introduction {#ch10-s2}

In Xilinx FPGAs, the GT transceiver is a fairly complex component. Different families support GT transceivers of different rates, e.g. the 7 series (A7-GTP, K7-GTX, V7-GTH/GTZ) and the UltraScale/UltraScale+ series (GTH, GTY); among them GTY has the highest line rate and GTP the lowest. The development board contains 4 GT_QUADs, and each GT_QUAD contains 4 GT_CHANNELs, so the development board has 4\*4 GT transceivers in total. The structure is shown below:

[]{#p125}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p125_img1.jpg>){width=70%}

[]{#p126}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p126_img1.png>){width=88%}

The GTX interface forms one Quad (one BANK) from 4 pairs of high-speed transceivers; within the Quad, each pair of high-speed transceivers is one Channel. Each Channel has its own private clock phase-locked loop, the CPLL, which provides the reference clock for the GTX interface. In addition, the Quad has one shared clock phase-locked loop, the QPLL.

The main difference between the CPLL and the QPLL is the clock rate they support. The CPLL provides clocks in the range 1.6 GHz - 3.3 GHz, corresponding to a maximum line rate of 6.6 Gb/s; above this rate the QPLL must be used. The QPLL operates at 5.93 GHz - 8.0 GHz in the low-band mode and at 9.8 GHz - 10 GHz in the high band.

Around the Quad there are IBUFDS buffers: since the external physical pins (PIN) of GTX communication all carry differential signals, a BUFDS (sic: IBUFDS) is needed to convert between differential and single-ended signals.

Using the GTX correctly requires understanding its clock topology. In a Quad, each CPLL belongs to an individual Channel module and can only provide the reference clock to its own private channel, while the QPLL belongs to the Common module; it is a shared clock phase-locked loop that can provide the reference clock to all channels of the whole Quad.

For the source clocks of the CPLL and the QPLL, refer to the figures below:

[]{#p127}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p127_img1.png>){width=88%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p127_img2.png>){width=80%}

As can be seen, both the CPLL and the QPLL have 7 reference clock sources. Next we describe these 7 sources:

| Clock channel | Port description |
|---|---|
| `GTREFCLK0` | Clock input from a dedicated external pin |
| `GTREFCLK1` | Clock input from a dedicated external pin |
| `GTNORTHREFCLK0` | Clock provided by the QUAD below |
| `GTNORTHREFCLK1` | Clock provided by the QUAD below |
| `GTSOUTHREFCLK0` | Clock provided by the QUAD above |
| `GTSOUTHREFCLK1` | Clock provided by the QUAD above |
| `GTGREFCLK` | Clock generated by internal logic, for testing only |
| `CPLLREFCLKSEL[2:0]` | Clock domain selection: |

[]{#p128}

| Clock channel (cont.) | Port description (cont.) |
|---|---|
| | `2'b000: Reserved` (sic: 3'b, the select is 3 bits wide) |
| | `2'b001: GTREFCLK0` |
| | `2'b010: GTREFCLK1` |
| | `2'b011: GTNORTHREFCLK0` |
| | `2'b100: GTNORTHREFCLK0` (sic: GTNORTHREFCLK1) |
| | `2'b101: GTSOUTHREFCLK0` |
| | `2'b110: GTSOUTHREFCLK0` (sic: GTSOUTHREFCLK1) |
| | `2'b111: GTGREFCLK` |

From the table above, the CPLL has seven clock sources in total. Two of them come from external clock pin pairs; after conversion by IBUFDS_GTE2 they become single-ended clock signals that can then be connected to the CPLL. Another four clock sources come from the Quads above and below: when more than one Quad is configured in the FPGA, the reference clock of a GTX in the current Quad can be taken from either of the two Quads above or either of the two Quads below; note, however, that such cross-Quad clock sourcing can span at most two Quads. Besides these, one clock source is generated by internal logic, but this clock can only be used for internal testing.

In this section, we choose an external clock source as the reference clock of the QPLL and the CPLL; the detailed structure is shown in the figure below.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p128_img1.png>){width=88%}

Having understood the clock topology, let us look at the two usage modes provided by Xilinx, single input and multiple input, as shown in the figures below:

[]{#p129}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p129_img1.png>){width=72%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p129_img2.png>){width=72%}

[]{#p130}

However, we usually use the first one.

Having understood the clock structure, let us now look at the structure of the GT_CHANNEL. The structure of a single GT_CHANNEL is shown below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p130_img1.png>){width=92%}

As can be seen, the whole GT_CHANNEL consists mainly of TX and RX, and TX and RX each consist of a PCS and a PMA; the PCS and the PMA carry out the functions of our GT transceiver.

Let us look at the related circuit structure: the smaller block on the left corresponds to the PMA, and the larger block on the right is the PCS.

To make it easier to understand, here is a brief description of the functions of the PMA:

First, serial-parallel conversion, i.e. the SIPO (Serial In Parallel Out) and PISO (Parallel In Serial Out) operations shown in the figure;

Second, the functions related to the analog part.

From this description of the PMA we can infer the characteristics of the PCS in reverse: the functions in the PCS are essentially all processing done by parallel digital circuits.

In theory, the minimum necessary unit of the GTX is in fact the PMA, mainly because it contains the core analog part. The PCS, in theory, could be implemented entirely in ordinary FPGA logic. Note, however, that the PCS provided as a hard core has more functions, better performance and is more convenient to use.

Next, the Elastic Buffer, usually called the elastic buffer: its basic structure is a FIFO (First In First Out queue). It is often used to deal with clock-domain crossing between the two sides of the buffer; of course, that is not its only use: it also comes into play in scenarios such as Clock Correction or Channel Bonding.

In addition, there is a mode that does not use the Elastic Buffer, generally called buffer bypass mode. This counts as a relatively advanced application; if you are interested in learning more about it, you can refer to the related documents and study it.

[]{#p131}

Next, 8b10b: it usually refers to an encoding scheme, and it is also a module in the GTX PCS. From the encoding point of view, 8b10b balances the signal level (DC balance) and prevents long runs of consecutive 1s or 0s. Its codes divide into positive/negative (running-disparity) codes and special K codes; the most commonly used K code is k28.5. The biggest advantage of 8b10b is its built-in error detection: an 8b10b code error most likely means there is a problem with the link quality. It also has a disadvantage: the coding efficiency is relatively low, with 20% extra overhead, so it is commonly used at line rates below 8G. Above 8G line rate, the most common case that still uses 8b10b seems to be CPRI Rate7, whose line rate reaches about 9.8G.

As a GTX module, it provides an easy-to-use encoding interface at the transmitting end and convenient output indications at the receiving end; users can use them directly.

In addition, the GTX has a Gearbox. Apart from 8b10b there are many other encoding schemes, such as 64b66b, and the Gearbox is there for this kind of encoding.

As for PRBS, it is a pseudo-random binary sequence. The GTX has a built-in PRBS generator (inside TX) and a PRBS receive/check module (inside RX); the bit-error-rate check performed in IBERT relies on this built-in PRBS module.

The structure diagram shows that there is no direct connection between PRBS and 8b10b, so the IBERT test does not use 8b10b encoding (nor any other encoding), and the internal PRBS does not support other encodings either. Therefore, if you want to use a PRBS signal source outside the GTX, you have to build a separate PRBS generator and checker yourself; Xilinx seems to have a reference design for this.

Next, IBERT: it is an IP provided by Xilinx to assist GT debugging. First, note that it is an IP, so IBERT can be used in the following two ways: the first is to use the example design directly as a standalone design;

the second is to integrate it into a specific project.

The two most common uses of IBERT are:

first, bit-error-rate checking based on the PRBS module;

second, measuring the near-end eye diagram with the eye-scan module.

Moreover, all GTX parameters can be set conveniently in IBERT, which makes it a very good parameter test platform.

Usually, we can try adjusting a few parameters to see whether they affect the GTX bit error rate or eye diagram; these parameters mainly concern the pre-emphasis of the TX part. On the receiving end, the setting is mainly the equalization mode; however, because the principle of equalization is complex and in most cases it is adjusted automatically, it is hard to see an obvious change by simply adjusting a few parameters.

Let us now look at how the GTX transceivers are distributed. In 7 series FPGAs they are usually divided by bank. A bank containing GTX transceivers is generally called a Quad, because one bank contains 4 independent GTX channels, and each channel is called a Channel; that is why the GTX code contains the low-level primitive Channel.

Each Quad has two reference clock pins, and where there are Quads above and below (if present), it can also take reference clocks from those two Quads.

As for the QPLL and the CPLL: knowing that four GTX transceivers form a group called a Quad and that each GTX is called a Channel, the QPLL and the CPLL are relatively easy to understand. The QPLL is the PLL shared by a Quad, i.e. one GTX Quad has only one QPLL, while the CPLL is the PLL owned by each Channel.

From the low-level point of view, since the CPLL belongs to each Channel, all CPLL interfaces are in the Channel low-level module. In contrast, the QPLL uses another low-level module called common.

[]{#p132}

Apart from the differences in number (one QPLL and four CPLLs per Quad) and in ownership (the QPLL belongs to the common module, the CPLL to the Channel module), the biggest difference between the QPLL and the CPLL of the GTX is the maximum line rate they support. The CPLL supports a maximum line rate of only 6.xG, while the QPLL can exceed 10G (the exact value depends on the speed grade of the device; look it up in the DataSheet).

Even when the QPLL runs at a very high line rate, a Channel can still work at a lower line rate. There are two ways to do this: one is to use the Channel's own CPLL instead of the QPLL; the other is for the Channel to divide the QPLL rate by a power of 2. In this way, with the same reference clock, different GTX transceivers in one Quad can run at different line rates. Of course, this requires more work; the IP alone cannot achieve it.

Finally, the Clock Correction function, which requires the Elastic Buffer. Its principle is to specify a key field (similar to the binary value of k28.5); the transmitting end sends this key field periodically, and after receiving it the receiving end checks where the field sits in the FIFO and then adjusts by inserting invalid data or deleting data, so as to keep the field as close as possible to the middle of the FIFO and thus prevent the FIFO from overflowing. The main purpose of this function is to solve FIFO overflow caused by different clocks.

There is also the Channel Bonding function, which likewise requires the Elastic Buffer.

Its principle is to specify a key field first (a value similar to k28.5); when several GTX transceivers receive this field, they align with each other according to the pre-configured requirements, so that the parallel data are output synchronously. The main purpose of this function is to synchronize multiple GTX transceivers.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p132_img1.png>){width=92%}

From the figure above, path 1 is the near-end PCS loopback: put simply, a loopback formed between the PCS blocks inside a single transceiver. However, this loopback is rarely used in practice, because looping back only between logic blocks inside a single transceiver does not effectively reflect the actual performance of the channel.

Path 2 is the near-end PMA loopback: within a single channel, the data are looped back between TX (transmitter) and RX (receiver); in this way the receive and transmit communication performance of a single channel can be verified.

Paths 3 and 4 are the far-end PMA and PCS loopbacks respectively; these two loopbacks can be used to verify the performance of the opposite GTX.

In this section, since two GTX transceivers are used, the far-end PCS loopback is the method used for the optical-port eye-diagram verification.

[]{#p133}

## 10.3 IP Core Introduction {#ch10-s3}

Xilinx IBERT (Integrated Bit Error Ratio Tester) is a very important IP core, used mainly to test and evaluate the high-speed serial transceivers inside Xilinx FPGA chips. The IBERT IP is described in detail below:

### Function overview {.unnumbered .unlisted}

**Bit error rate test:** this is one of the core functions of the IBERT IP. It can generate test patterns, send this test data through the transmitter, then receive it at the receiver and compare it with the data that was sent, and from this calculate the bit error rate. This helps evaluate the accuracy and reliability of the high-speed serial transceivers during data transmission; it can detect very small numbers of bit errors, generally with a bit error detection capability down to the order of ten to the power of minus twelve.

**Eye diagram test:** the eye diagram is an important tool for measuring the quality of high-speed signals. The IBERT IP can perform eye-diagram scans and measurements on the signals of the high-speed serial transceivers: by collecting data over a period of time, it presents how the signal changes in the form of an eye diagram. The user can directly observe characteristics of the signal such as amplitude, rise time, fall time and jitter, and judge from them whether the signal quality meets the requirements.

**Parameter configuration and monitoring:** the IBERT IP lets the user configure and adjust parameters of the high-speed serial transceivers, for example the pre-emphasis of the transmitter and the equalization mode of the receiver. At the same time, it can monitor the working state of the transceivers in real time, such as the amount of data sent and received, the clock frequency and the link status.

### Working principle {.unnumbered .unlisted}

**Transmitter operation:** the transmit module in the IBERT IP generates the corresponding test data according to the test mode and parameters set by the user. After being serialized by the transmitter of the high-speed serial transceiver, this data is sent out over optical fiber or another high-speed transmission medium.

**Receiver operation:** after receiving the data, the receiver deserializes it and compares it with the data sent by the transmitter. If the received data differs from the data that was sent, this is recorded as a bit error. At the same time, the receiver also samples and analyses the received data to generate signal-quality information such as the eye diagram.

### Loopback test support {.unnumbered .unlisted}

**Near-end loopback:** includes near-end PCS (Physical Coding Sublayer) loopback and near-end PMA (Physical Media Attachment) loopback. In near-end PCS loopback, the data stream passes only through the PCS part of the near-end GTX, which can be used to verify the transmit and receive settings of the PCS in the near-end GTX; in near-end PMA loopback, the data stream passes through the PCS and PMA of the near-end GTX, which can be used to verify the transmit and receive settings of the near-end GTX.

**Far-end loopback:** includes far-end PCS loopback and far-end PMA loopback. In far-end PMA loopback, the data stream passes through the PCS and PMA of the near-end GTX and the PMA part of the far-end GTX; over the physical connection between the two GTXs, this verifies the reliability of the physical connection between the two GTXs and the correctness of the PMA settings of both GTXs. Far-end PCS loopback is used to verify the communication between the near-end transceiver and the far-end transceiver.

### How to use it {.unnumbered .unlisted}

**IP core configuration:** in the Xilinx Vivado development tool, the user can find the IBERT IP in the IP Catalog and configure it. Configuration includes selecting parameters such as the test protocol, the reference clock and the line rate. For example, the reference clock must be chosen according to the actual hardware and the test requirements, to ensure that the test is accurate.

**Project creation and use of the example design:** after configuration, the user can open the example project provided by Xilinx and modify and extend it. The example project usually contains the basic test framework and code, and the user can add extra functions and test logic as needed.

**Generating and downloading the bitstream:** after synthesis and implementation of the project, generate the bitstream file and download it into the FPGA chip. The user can then observe the test results, such as the bit error rate and the eye diagram, with tools such as the Vivado Serial I/O Analyzer.

[]{#p134}

### Application scenarios {.unnumbered .unlisted}

**Hardware debugging:** during FPGA development, it helps developers quickly check whether the hardware connections of the high-speed serial transceivers are correct and whether the performance of the transceivers meets the requirements. For example, on a newly designed circuit board, the IBERT IP can quickly reveal problems in the hardware connections, such as signal interference or an unstable clock.

**Performance optimization:** by adjusting parameters of the high-speed serial transceivers, such as pre-emphasis and equalization, the signal transmission quality can be optimized and the performance and reliability of the system improved. Developers can adjust and optimize the parameters repeatedly based on the results of IBERT IP tests until the best performance is reached.

**Production testing:** in FPGA chip production, the IBERT IP is used for batch testing of the high-speed serial transceivers of the chips, to ensure that the quality and performance of the chips meet the standards. This can raise production efficiency and lower the defect rate.

## 10.4 Creating the Project and Writing the Design Files {#ch10-s4}

Open Vivado and create a project following the earlier steps.

Find the IBERT IP core in the IP Catalog.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p134_img1.png>){width=92%}

Select a line rate of 10 Gbps and a data width of 40; because the on-board oscillator frequency is 156.25 MHz, select this frequency; check QPLL.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p134_img2.png>){width=92%}

[]{#p135}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p135_img1.png>){width=43%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p135_img2.png>){width=47%}

From the schematic we can see that the SFP ports are in bank 112, so enable 112.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p135_img3.png>){width=92%}

Here we select CLK1 of Quad 112 as the reference clock, because our 156.25 MHz oscillator is fed in there.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p135_img4.png>){width=92%}

[]{#p136}

Click OK to finish creating the IBERT.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p136_img1.png>){width=92%}

Click Generate.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p136_img2.png>){width=53%}

Wait until the IBERT has been generated, then right-click and open the example.

[]{#p137}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p137_img1.png>){width=80%}

This opens the example project.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p137_img2.jpg>){width=92%}

Double-click the top-level file, add the following optical-fiber transmit control signal to the outputs, and set it to 0.

[]{#p138}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p138_img1.png>){width=92%}

## 10.5 Synthesis, Place & Route and Bitstream Generation {#ch10-s5}

Run synthesis following the steps of the earlier chapters. After synthesis completes, open the synthesized design and assign pins to the two outputs just added.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p138_img2.png>){width=92%}

After saving, run place and route and generate the bitstream; the program can then be downloaded.

## 10.6 On-board Verification {#ch10-s6}

Hardware connection: insert a pair of optical modules into the shielding cage as shown in the figure below.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p138_img3.jpg>){width=92%}

After the program has been downloaded, the view below shows that the GTs have established their links; because there are only two SFP ports, only the lower two GTs link successfully.

[]{#p139}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p139_img1.png>){width=87%}

Next, in the IO\_LINKS tab below you can see that the links are now running; if errors is not 0, try clicking reset on the right and observe.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p139_img2.png>){width=92%}

Then select the IO\_SCANS tab next to it and create a scan to observe the eye diagram; in the dialog that pops up, simply select OK.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p139_img3.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p139_img4.png>){width=31%}

This shows the eye diagram of one of the links.

[]{#p140}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p140_img1.png>){width=92%}

**Summary:** in engineering practice, IBERT is often used to test the hardware. When we software engineers troubleshoot a high-speed interface, we should first use IBERT to rule things out, to make sure the bug is not caused by a hardware problem.

[]{#p141}

# Chapter 11. Test Based on AURORA 8b/10b {#ch11}

## 11.1 8b/10b Coding and AXI\_Stream Interface Introduction {#ch11-s1}

### 11.1.1 8b/10b Coding {#ch11-s1-1}

8B/10B coding is a commonly used coding scheme in today's high-speed serial communication. Put simply, it encodes what was originally 8-bit data into 10 bits in a specific way and then transmits it. Why introduce such a coding mechanism? The core reason is to achieve "DC balance". When many bits of logic 1 or logic 0 in a high-speed serial data stream remain unchanged for a long time, errors easily occur during signal transitions because of the effect of the voltage level, and the greatest advantage of the DC-balance mechanism is that it effectively overcomes this kind of problem.

After 8-bit data is encoded into 10 bits, the numbers of 0s and 1s in these 10 bits can only take the following 3 forms:

First, 5 zeros and 5 ones;

Second, 6 zeros and 4 ones;

Third, 4 zeros and 6 ones.

This leads to a new term, "Disparity", which means the difference between the number of 1s and the number of 0s. For the 3 cases above, the corresponding Disparity values are 0, -2 and +2.

Next, let us look at how it works.

The original 8-bit data is split into two parts: the low 5 bits undergo 5B/6B coding and the high 3 bits undergo 3B/4B coding; the mappings for these two codings have long been standardized as tables in the field. By convention, 8-bit data is written in the form Dx.y, where x corresponds to the 5 LSBs (least significant bits) and y to the 3 MSBs (most significant bits).

For example, take the 8-bit data 101 10101: its x value is 10101 (21 in decimal) and its y value is "101" (5 in decimal), so this 8-bit data can be written as D21.5. Clear enough, isn't it?

The Dx.y notation makes the 5B/6B and 3B/4B coding process more intuitive. Next, let us look at the two related coding tables:

For 8-bit data, the bit order in the tables is HGFEDCBA, where H is the most significant bit and A the least significant bit. The 5 bits EDCBA become abcdei after 5B/6B coding, and the 3 bits HGF become fghj after 3B/4B coding. When the 10-bit code is transmitted, the order is abcdeifghj.

[]{#p142}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p142_img1.png>){width=92%}

A 5-bit data width corresponds to 32 original data values, so in the 5B/6B coding table above, 0 to 31 are all original data. In this coding table, "EDCBA" stands for the original data and "abcdei" for the data after coding.

The table shows that most data values have two corresponding codes; in actual use, one of them is chosen according to the value of RD. In addition, some data values carry a marker symbol, such as D.23, D.27, D.29 and D.30. These marked values are not only original data but also part of the control codes, used mainly for K.x.7.

Among them, K28 is special: it is an independent control code, not shared with data, and is used mainly for the control codes K.28.y. Control codes are explained further later.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p142_img2.png>){width=92%}

The 3B/4B coding table is similar in structure to the 5B/6B coding table; the difference is that 3B/4B coding encodes the high 3 bits of the original data, whereas 5B/6B coding encodes the low 5 bits of the original data.

[]{#p143}

In 3B/4B coding there is one point that needs special attention: the number "7" has two codings, D.x.P7 and D.x.A7. The key purpose of having these two codings is to prevent runs of 5 consecutive "0"s or "1"s. For example, when RD is 1 and D(11,7) is encoded, 11 encodes to "110100"; in this case only the "D.x.A7" coding rule can be used for the number "7". If the "D.x.P7" coding rule were used, the encoded data would become "1101000001", which clearly contains 5 consecutive "0"s. So when encoding, the appropriate coding rule must be chosen.

Now look at the codes starting with "K" on the right of the table above: this is the coding table of the control codes. In this control-code table, the three control codes "K.x.1", "K.x.5" and "K.x.7" carry a special mark. These three special codes are combined with the "K28" mentioned earlier in the 5B/6B coding to form the three special codes "K.28.1", "K.28.5" and "K.28.7". These three special codes may contain runs of 5 consecutive "0"s or "1"s; such special codes are also called "comma symbols". They never appear in the data payload, and whenever one appears it is certainly a control code; they are usually used as frame start and end markers, or as control characters for data-stream alignment.

Besides the three special codes "K.28.1", "K.28.5" and "K.28.7" above, also note the special values D.23, D.27, D.29 and D.30 mentioned earlier in the 5B/6B coding. In control codes they can only be used together with "K.x.7", forming the four special control codes "K.23.7", "K.27.7", "K.29.7" and "K.30.7". The reason is the same as for the two coding rules of the number "7": to avoid runs of 5 consecutive "0"s or "1"s.

That is a brief introduction to 8b/10b coding; readers who want to study it in depth can refer to other material online or the official IEEE protocol.

### 11.1.2 AXI\_Stream Interface {#ch11-s1-2}

In the DDR chapter we studied the Axi\_full protocol in detail and saw that axi\_full is mainly aimed at burst read/write operations on storage devices, whereas the Axi\_stream protocol we use today is aimed at data streams. Axi\_stream is the protocol with the fewest ports and the simplest operation on the AXI bus; Aurora uses only its handshake signals: when valid and ready are both active, the transferred data is valid.

## 11.2 AURORA Protocol Introduction {#ch11-s2}

Aurora 8B/10B is a scalable, lightweight link-layer protocol for high-speed serial communication. The protocol is open and can be implemented with Xilinx FPGA technology. It is typically used in applications that need a simple, low-cost, high-rate data channel, and to transfer data between devices using one or more transceivers.

[]{#p144}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p144_img1.png>){width=92%}

When the Aurora 8B/10B core is connected to both Aurora partners, it initializes the channel automatically and transfers data freely over the channel in the form of frames or data streams. With the Aurora protocol, when the two partners are connected, the channel is initialized automatically and data is transferred freely over it as frames or data streams. Aurora frames can be of any size and can be interrupted at any time. Gaps between valid data bytes are automatically filled with idles to maintain lock and prevent excessive electromagnetic interference. Flow control can be used to reduce the rate of incoming data or to send short high-priority messages over the channel.

A data stream is a single, endless frame. When there is no data, idle frames are transmitted to keep the link alive. The Aurora 8B/10B core uses the 8B/10B coding rules to detect single-bit and most multi-bit errors. Excessive bit errors, disconnection or device failure cause the core to reset and attempt to initialize a new channel.

## 11.3 IP Core Introduction {#ch11-s3}

Search for aurora in the IP Catalog and double-click the first IP core:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p144_img2.png>){width=92%}

[]{#p145}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p145_img1.png>){width=92%}

1.  Lane Width: selects the number of bytes the user transfers in a single lane; set 2 Byte here, i.e. 16 bit.

2.  Lane Rate: selects the link speed; aurora8b10b allows at most 6.6 Gbps; here we select 5 Gbps.

3.  GT Refclk: selects the reference clock of the GT; here it comes from our on-board 156.25 MHz oscillator, so select this frequency.

4.  INIT clk: initialization clock, used to initialize the GT core.

5.  DRP clk: DRP clock; when the GT line rate is adjusted dynamically, register values can be changed through the DRP interface.

6.  Dataflow Mode: data transfer mode; full duplex, simplex or half duplex can be selected.

7.  Interface: interface mode; Streaming or Frame mode can be selected. Here we simply select streaming mode; the difference is that Frame has a last signal while Streaming mode does not.

8.  Scrambler/Descrambler: lets you scramble/descramble the data; with 64b66b scrambling is mandatory, otherwise DC balance cannot be achieved.

9.  Little Endian Support: little-endian support; when enabled, the data becomes little-endian, with the little end in the high position. Leave it unchecked here.

[]{#p146}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p146_img1.png>){width=92%}

1.  Lanes: selects the number of lanes used by the IP core; select 1 here.

2.  Lane Assignment: selects the physical location of the GT transceiver; from the schematic we know it is at Q0.

3.  GT Refclk1: selects the source of the GT reference clock; select the same QUAD here.

[]{#p147}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p147_img1.png>){width=92%}

1.  Shared Logic: selects whether the clock logic is shared out; select "include Shared Logic in example design" only when several Aurora IPs are used. In all other cases simply select the first option.

2.  Single Ended INIT clk: selects a single-ended or differential clock input.

3.  Single Ended GTREF clk: selects a single-ended or differential clock input.

The Aurora IP is now fully configured. Below we verify the function of the IP with a simple incrementing-number speed test.

## 11.4 Creating the Project and Writing the Design Files {#ch11-s4}

Code analysis:

Aurora reset module: from the screenshots of the manual below we can see that reset must be asserted at least 128 initclk cycles later than gt\_reset (sic: the manual excerpt asks for reset to be asserted at least 128 user\_clk periods before gt\_reset; the code below asserts reset first and releases it after gt\_reset).

[]{#p148}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p148_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p148_img2.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p148_img3.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p148_img4.png>){width=92%}

Here, to make the link run normally with the greatest possible certainty, we set the reset time to more than 1 s, and gt\_reset is pulled low 4096-256 cycles later than reset (sic: in the code below gt\_reset is released at RST\_TIME + 256 and reset at RST\_TIME + 4096, i.e. gt\_reset is released 4096-256 cycles earlier). Once the link has been established, rstcnt (sic: rst\_cnt; the code clears it when link\_ready\[4:3\] == 2'b10, i.e. when the link goes down) is cleared directly to release the reset.

[]{#p149}

```verilog
module reset_ctrl (
    input   wire        initclk,
    input   wire        fpga_rst_n,
    input   wire        channelup,
    input   wire        laneup,
    output  reg         reset,
    output  reg         gt_reset
);
parameter  RST_TIME    =   100000000;
reg     [31:0]  rst_cnt=0;
(*ASYNC_REG="TRUE"*)reg     [4:0]   link_ready=0;
(*ASYNC_REG="TRUE"*)reg   [4:0] rstn_pipe=0;
always @ (posedge initclk) begin
        link_ready<={link_ready[3:0],channelup&laneup};
        rstn_pipe <= {rstn_pipe[3:0],fpga_rst_n};
end
 always @ (posedge initclk) begin
  if (link_ready[4:3] == 2'b10) begin
    rst_cnt <='d0;
  end
  else if (rstn_pipe[4] == 1'b0) begin
    rst_cnt <='d0;
  end
  else if(rst_cnt <= (RST_TIME + 4096))begin
    rst_cnt<=rst_cnt + 1'b1;
  end
 end
always @ (posedge initclk) begin
    if(rst_cnt == 'd1024)
        gt_reset <= 1'b1;
    else if (rst_cnt == (RST_TIME + 256)) begin
        gt_reset <= 1'b0;
    end
end
always @ (posedge initclk) begin
    if(rst_cnt == 'd1)
        reset <= 1'b1;
    else if (rst_cnt == (RST_TIME + 4096)) begin
        reset <= 1'b0;
    end
end
endmodule
```

[]{#p150}

Data generation module: this module is relatively simple. Data can be transferred as soon as tready is seen high, and the data is incremented by 1 each time it is high.

```verilog
module aurora_test_data(

    input         user_clk_out   ,
    input         user_reset_out,
    input         m_axis_tready  ,
    output        m_axis_tvalid  ,
    output [15:0] m_axis_tdata
);

reg [15:0]r_test_data;

assign m_axis_tvalid = m_axis_tready;
assign m_axis_tdata  = r_test_data;

always@(posedge user_clk_out)
begin
    if(user_reset_out)
        r_test_data <= 0;
    else if(r_test_data == 1023 && m_axis_tvalid)
        r_test_data <= 0;
    else if(m_axis_tvalid)
        r_test_data <= r_test_data + 1;
end
endmodule
```

## 11.5 Synthesis, Place & Route and Bitstream Generation {#ch11-s5}

Run synthesis following the steps of the previous chapters. When synthesis is complete, open the synthesized design and assign pins to the two newly added outputs.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p150_img1.png>){width=92%}

After saving, run place & route and generate the bitstream; the program can then be downloaded.

## 11.6 On-board Verification {#ch11-s6}

Connect both ends of the same optical fiber to the same optical module, then insert the optical module into the shielding cage:

[]{#p151}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p151_img1.jpg>){width=92%}

After downloading the program you can see that the ILA does not pop up. This is because the clock used by our ILA is recovered by the GT, so we have to wait until the clock has been recovered after power-up before the ILA window can pop up:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p151_img2.jpg>){width=92%}

Specifically, after downloading the program click Refresh device:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p151_img3.png>){width=92%}

When the ILA window has popped up, set our trigger condition to m\_axis\_tx\_data (sic: m\_axis\_tx\_tdata) == 0001:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p151_img4.png>){width=92%}

Click capture: you can see that the data we send is an incrementing count, and the received data is an incrementing count as well:

[]{#p152}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p152_img1.png>){width=92%}

Now set the received data as the trigger condition, triggering when s\_axis\_rx\_tdata == 0001:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p152_img2.png>){width=92%}

You can see that the received data is also an incrementing count starting from 0:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p152_img3.png>){width=92%}

Summary: from this section you can see that the Aurora IP is a very simple and easy-to-use IP. As long as the reset, the AXIS handshake and the user data are controlled properly, data can be transferred. Readers who have the means and are interested can also try to implement board-to-board transfer themselves.

[]{#p153}

# Chapter 12. Test Based on AURORA 64b/66b {#ch12}

## 12.1 64b/66b Coding Introduction {#ch12-s1}

### 64B/66B introduction {.unnumbered .unlisted}

Background and purpose:

Bandwidth utilisation requirements: in high-speed communication, efficient use of bandwidth is crucial. The earlier 8B/10B coding optimises DC balance well, but its bandwidth utilisation is low, only 80% (of 10G of bandwidth, 2G is used for coding and only 8G for transferring payload data). To raise bandwidth utilisation and reduce coding overhead, 64B/66B coding was proposed.

Support for high-speed communication standards: 64B/66B coding is one of the standard coding schemes proposed by the IEEE 802.3 working group for 10G Ethernet. Its purpose is to meet the ever-growing demand for high-speed communication, reduce hardware complexity, and support new programs and data transfers. Today this coding scheme is widely used in Fibre Channel 10GFC and 16GFC, 10G Ethernet, 100G Ethernet, 10G EPON, InfiniBand, Thunderbolt, Xilinx's Aurora protocol and others.

### Coding principle {.unnumbered .unlisted}

Overall structure: 64B/66B coding encodes 64 bits of data or control information into a 66-bit data block for transmission. The first 2 of these 66 bits are the sync header (SYNC Header), used by the receiver for data alignment and for synchronising the received bit stream; the remaining 64 bits are data or control information.

Meaning of the sync header:

"01": the following 64 bits are all pure data. For example, during data transfer over Ethernet, if the sync header of a frame is "01", the following 64 bits of that frame are the user's actual data and contain no control information.

"10": the following 64 bits are control data or a mix of data and control data. The 8 bits immediately after the sync header are the type field (Type Field), which indicates the specific type and amount of control information or data in the following 56 bits; the following 56 bits are control information, data, or a mix of both.

### Classification of coding formats {.unnumbered .unlisted}

Pure data frame (Data Frame): the sync header is "01", followed by 64 bits of actual data. This frame type is mainly used to transfer large amounts of user data; for example, in scenarios such as file transfer or video streaming, most data frames are pure data frames.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p153_img1.png>){width=70%}

Mixed data frame (Mixed Data Frame): the sync header is "10", and it contains a one-byte type field and 56 bits of control information or data. Different values in the type field correspond to different frame structures and meanings; for example, "0x78" indicates a start frame followed by seven bytes of data, "0x7F" indicates a start frame followed by seven control words, "0x87" indicates an end frame followed by eight control words, and so on. These mixed data frames are mainly used to mark the start and end of frames and to transfer some special control information, so that the receiver can parse and process the data frames correctly.

[]{#p154}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p154_img1.jpg>){width=84%}

### Scrambling {.unnumbered .unlisted}

Necessity: during data transfer, if no processing is done, pure data frames may contain long runs of "0" or long runs of "1". This affects the quality of signal transmission and causes problems such as difficult clock extraction at the receiver and an increased bit error rate. Scrambling is therefore used to reduce this effect.

Principle and method: scrambling is a method of rearranging or encoding data so that it is optimised. It randomises the digital signal at the bit level, reducing runs of "0" and "1" so that "0" and "1" occur with roughly equal probability, which ensures the DC balance of the signal. In 64B/66B coding the scrambler normally used is X58 + X39 + 1 (i.e. x^58^ + x^39^ + 1), a polynomial-based scrambler. It works by XORing the input data with the internal state of the scrambler, thereby scrambling the data. At the receiver, the same scrambler and the inverse operation (descrambling) are used to recover the original data.

### Data transfer process {.unnumbered .unlisted}

Transmit process: first, the transmitter applies 64B/66B coding to the data to be transferred, adding the sync header and the necessary control information. Then the coded data is scrambled to ensure the signal quality. Next, the scrambled 66-bit data is sent as required by the high-speed communication interface. The transmit process may involve a gearbox (Gearbox) operation, which performs the rate conversion between parallel and serial data and ensures that the data can be transferred correctly over the high-speed interface.

Receive process: the receiver first performs data alignment and synchronisation on the received data, finding the start position of the data frames. Then the data is descrambled to recover the original coded data. Finally, using the information in the sync header and the type field, the data is parsed and the payload data and control information are extracted for use by the subsequent processing modules.

### Advantages and drawbacks {.unnumbered .unlisted}

Advantages:

High bandwidth utilisation: the bandwidth utilisation of 64B/66B coding is about 96.9%, a significant improvement over 8B/10B coding. Bandwidth resources can be used more effectively in high-speed communication, meeting the needs of high-volume data transfer.

High coding efficiency: the coding process is relatively simple and does not need complex bit-insertion operations as 8B/10B coding does, which reduces coding complexity and processing latency and improves the efficiency of data transfer.

Drawbacks:

Long alignment time: the receiver has to align the data blocks using the valid sync bits in the data stream and enters the locked state only after a correct match. This can lead to a long alignment time and affects the real-time behaviour of data transfer.

DC imbalance: because electrical transmission has associated time constants, high-speed interfaces often cannot reach the full voltage swing before the next bit is sent. A sustained imbalance in the number of "1"s or "0"s therefore shifts the centre potential of the eye diagram of the differential pair, which increases the complexity of the receiver circuit design and the bit error rate.

High demands on the scrambler and descrambler: to ensure correct transfer and recovery of the data, the performance and stability requirements on the scrambler at the transmitter and the descrambler at the receiver are high; they need good randomisation and error-correction capability.

### Implementation of 64B/66B coding {.unnumbered .unlisted}

**Implementation of the coding rules:**

[]{#p155}

Data grouping and adding the sync header: first, the input data is divided into groups of 64 bits. For pure data, "01" is added in front of each group as the sync header; for control information or mixed information, "10" is added as the sync header. For example, in an Ethernet data transfer application, the data blocks coming from the upper-layer protocol are cut into 64-bit units, and if these units are user data, "01" is added in front of them.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p155_img1.png>){width=70%}

Coding of control information (when the sync header is "10"): when the sync header is "10", the 8 bits immediately after the sync header serve as the type field, which indicates the content of the following 56 bits. These 56 bits can be pure control information or a mix of data and control information. The exact coding rules for the type field depend on the communication protocol and the application. For example, in some high-speed communication protocols, specific type-field values indicate the start or end of a frame or other special control operations.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p155_img2.png>){width=66%}

**Implementation of scrambling:**

Scrambler design: 64B/66B coding normally uses a scrambler with the polynomial X58 + X39 + 1 (i.e. x^58^ + x^39^ + 1). The scrambler can be implemented with a linear feedback shift register (LFSR). An LFSR consists of a shift register and feedback logic, and its initial state can be set as specified by the protocol or as required by the system design.

Scrambling process: for each 66-bit coded unit, its 64-bit data part (excluding the sync header) is fed into the scrambler bit by bit. Based on its internal feedback logic and current state, the scrambler XORs the input bit to obtain the scrambled bit. For example, assuming the current state of the scrambler is S and the input bit is b, the scrambled bit is b' = b ⊕ f(S), where f(S) is the feedback value computed from the feedback logic and the current state S. The scrambled bits replace the original 64-bit data part one after another, forming the final scrambled 66-bit data for transmission.

[]{#p156}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p156_img1.png>){width=92%}

### Implementation of the gearbox {.unnumbered .unlisted}

**Basic principle:**

Parallel-serial conversion: the gearbox is mainly used in high-speed communication interfaces to adapt data rates, usually by performing parallel-serial conversion. For example, in a 10G Ethernet application the internal data may exist as parallel data of a certain width (e.g. 16-bit parallel), while the physical-layer interface must send high-speed data serially. The gearbox converts the parallel data into serial data and adjusts the data rate to match the transmission requirements of the physical layer.

Rate adaptation and data buffering: it is also responsible for resolving data-rate differences between clock domains. In both the receive and transmit process, the gearbox uses data buffers to store data. For example, at the receiver it buffers the high-speed serial data received from the physical layer and then outputs the data in parallel to the subsequent processing modules at the rate of the internal clock domain; at the transmitter it buffers the internal parallel data and then sends it at the serial rate of the physical layer.

## 12.2 IP Core Introduction {#ch12-s2}

The IP settings are basically the same as in the previous section; readers can refer to the previous section.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p156_img2.png>){width=92%}

[]{#p157}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p157_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p157_img2.png>){width=92%}

[]{#p158}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p158_img1.png>){width=92%}

## 12.3 Creating the Project and Writing the Design Files {#ch12-s3}

Here the code is unchanged except that, in the instantiation, the two reset ports of the previous section have become pma\_init and reset\_pb.

## 12.4 Synthesis, Place & Route and Bitstream Generation {#ch12-s4}

Run synthesis following the steps of the previous chapters. When synthesis is complete, open the synthesized design and assign pins to the two newly added outputs.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p158_img2.png>){width=92%}

After saving, run place & route and generate the bitstream; the program can then be downloaded.

## 12.5 On-board Verification {#ch12-s5}

This is also the same as in the previous section, so it is not repeated here.

[]{#p159}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p159_img1.jpg>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p159_img2.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p159_img3.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p159_img4.png>){width=92%}

[]{#p160}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p160_img1.png>){width=92%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p160_img2.png>){width=92%}

[]{#p161}

# Chapter 13. Ethernet Loopback Test Based on the RGMII Interface {#ch13}

## 13.1 Ethernet Introduction {#ch13-s1}

Ethernet is one of the Internet technologies. Because it holds by far the largest share among networking technologies, many people simply equate Ethernet with the Internet.

In fact, Ethernet refers to local area networks built according to the IEEE 802.3 standard. The IEEE 802.3 standard mainly specifies the physical layer (PHY) of the reference model and the media access control sublayer (MAC) of the data link layer. Most of the PC local area networks we set up at home, in companies and in schools use the Ethernet form; its typical feature is the connection with network cables with RJ45 ("crystal head") plugs (other connection forms exist as well, of course).

IEEE has also defined other LAN standards, for example IEEE 802.11, which corresponds to wireless LAN, i.e. what we usually call Wi-Fi; IEEE 802.15 covers personal area networks, and Bluetooth technology belongs to this standard family; in particular, the 802.15.4 standard corresponds to ZigBee technology.

At the present stage, embedded devices in industrial control, environmental monitoring and smart homes all need to connect to the Internet, and with Ethernet technology these embedded devices can join existing computer networks very conveniently.

### 13.1.1 PHY Layer Introduction {#ch13-s1-1}

At the physical layer, the IEEE 802.3 standard specifies the transmission media, transmission speeds, data encoding schemes and collision detection mechanism used by Ethernet. The physical layer function is usually implemented by a PHY chip or a GT transceiver.

#### 13.1.1.1 PHY Chip {#ch13-s1-1-1}

##### Basic concepts and functions {.unnumbered .unlisted}

Definition: a PHY (Physical Layer) chip is the key component that implements the physical layer functions in Ethernet communication. It is mainly responsible for transmitting and receiving signals over the physical medium (such as twisted pair or optical fiber) and is the bridge between the data link layer and the physical transmission medium.

Functional overview:

Signal modulation and demodulation: converts the digital signals coming from the data link layer into analog signals suitable for transmission over the physical medium (modulation), and converts the analog signals received from the physical medium back into digital signals (demodulation). For example, in an Ethernet that transmits over twisted pair, the PHY chip modulates the digital signal into a corresponding electrical signal for transmission.

Signal encoding and decoding: processes the data according to the encoding schemes specified by the IEEE 802.3 standard. For example, 10Base-T Ethernet uses Manchester encoding. When sending data, the PHY chip encodes the raw data into a signal format that complies with the standard, and when receiving it decodes it again.

Transmission medium adaptation: can adapt to many different transmission media. A PHY chip used for optical fiber transmission has a dedicated optical interface to handle optical signals; one used for twisted-pair transmission has a corresponding electrical interface to handle electrical signals. The PHY chip also adapts well to different types of twisted pair (such as Cat5, Cat6, etc.).

[]{#p162}

Physical connection management: responsible for establishing and maintaining the physical connection. It can detect whether the physical link is connected properly, for example by detecting whether a cable is plugged in or whether the link is broken. When the link state changes, e.g. on connection or disconnection, the PHY chip can notify the upper-layer device promptly.

Rate adaptation: supports several transmission rates. In the course of Ethernet development there have been many rate standards, such as 10 Mbps, 100 Mbps, 1 Gbps and 10 Gbps. The PHY chip can automatically adapt to the appropriate transmission rate according to the actual network environment and the device requirements.

##### Internal structure and modules {.unnumbered .unlisted}

Analog front-end (AFE) module:

This is the part of the PHY chip close to the physical medium. For electrical signal transmission it includes differential drivers and receivers, which convert digital signals into differential electrical signals for transmission and convert the received differential electrical signals into digital signals. In optical fiber transmission, the AFE module instead contains an optical transmitter and an optical receiver, which handle the transmission and reception of optical signals.

The AFE module also has some signal conditioning circuits, such as filter circuits, which remove noise and interference from the signal and improve the signal quality.

Digital signal processing (DSP) module:

Mainly responsible for encoding and decoding. For example, when sending data, the DSP module encodes the data according to the selected encoding scheme (such as 8B/10B encoding). When receiving data, it decodes the received encoded signal and recovers the original data.

The DSP module can also perform signal equalization. In long-distance or high-rate transmission the signal suffers attenuation and distortion; equalization compensates for this distortion so that the receiving end can recover the signal correctly.

Media access control (MAC) interface module:

This module communicates with the MAC sublayer of the data link layer above. It implements the functions of the MAC interface, including receiving and sending data frames and reporting the link status.

The MAC interface module follows a certain interface standard (such as MII or GMII) to ensure compatibility with the MAC sublayer. For example, the MII (Media Independent Interface) defines the number of pins for data transfer, the signal timing, etc.; the PHY chip exchanges data with the MAC sublayer through this interface.

##### Operation {.unnumbered .unlisted}

Transmit process:

When the MAC sublayer of the data link layer has data to send, the data first enters the PHY chip through the MAC interface module.

Then the data is encoded and possibly further processed in the DSP module (e.g. adding the preamble, frame delimiter, etc.), converting it into a format suitable for transmission.

Finally, the analog front-end (AFE) module converts the digital signal into an analog signal (a differential electrical signal for electrical transmission, an optical signal for optical transmission) and sends it out over the physical medium (twisted pair, optical fiber, etc.).

Receive process:

The signal on the physical medium (an analog signal) is first received by the AFE module and converted into a digital signal.

Next, the digital signal enters the DSP module for decoding, equalization and other processing, which restores the format of the original data frame.

Finally, the data frame is passed through the MAC interface module to the MAC sublayer of the data link layer above for further processing.

##### Application scenarios and advantages {.unnumbered .unlisted}

Application scenarios:

Widely used in all kinds of Ethernet equipment, including network devices such as computer network adapters, switches and routers. In a computer network adapter, the PHY chip converts the data inside the computer into signals that can be transmitted over the network cable, connecting the computer to the external network. In switches and routers, PHY chips connect the physical media of the different ports and enable data exchange between the ports.

They are also used in industrial Ethernet equipment such as industrial switches and industrial controllers. In industrial environments, the PHY chip can adapt to the complex electromagnetic environment, guarantee reliable data transmission and enable interconnection and interoperability between industrial devices.

[]{#p163}

Advantages:

Improved compatibility: by implementing the standard physical layer functions, network devices made by different vendors are compatible with each other. As long as the devices follow the IEEE 802.3 standard and use standard-compliant PHY chips, they can communicate normally in the same network.

Easy to upgrade and maintain: when the network needs a higher transmission rate or a different transmission medium, replacing the corresponding PHY chip or updating its firmware largely meets the new requirements. For example, upgrading from 100 Mbps Ethernet to 1 Gbps Ethernet only requires replacing the PHY chip with one that supports the higher rate.

Performance optimization: PHY chip vendors can continuously optimize the internal circuit design and algorithms of the chip to improve signal processing capability and reduce signal transmission loss and interference, thereby improving the performance of the whole Ethernet system.

#### 13.1.1.2 GT Transceiver {#ch13-s1-1-2}

##### Basic concepts and functions {.unnumbered .unlisted}

Definition: a GT (Gigabit Transceiver) is a high-speed serial transceiver, mainly used to send and receive high-speed data; it plays a key role in high-speed communication fields such as Ethernet.

Functional overview:

High-speed data transfer: handles data transfer at extremely high speeds. For example, in some high-end Ethernet applications it can support 10 Gbps or even higher transmission rates, sending and receiving data quickly to meet applications with large data volumes and strict real-time requirements.

Signal conversion: converts between serial and parallel data. At the transmit end it converts the data coming from the internal logic (usually parallel data) into a high-speed serial signal and sends it out; at the receive end it converts the received high-speed serial signal into parallel data for further processing by the internal circuits. This conversion is very important for adapting between different data processing formats.

Clock management: involves complex clock handling. A GT transceiver usually contains phase-locked loop (PLL) circuits to generate and manage the clock signals needed for high-speed data transfer. For example, a PLL produces a precise and stable clock that ensures correct timing for sending and receiving data, and the clock frequency can be adjusted for different application scenarios to suit different transmission rate requirements.

Signal conditioning and equalization: during high-speed signal transmission, the signal is distorted by line attenuation, crosstalk and many other factors. The GT transceiver can condition and equalize the received signal. For example, with pre-emphasis and equalization techniques, the signal is pre-emphasized at the transmit end to boost the amplitude of its high-frequency components, and an equalizer at the receive end compensates for the signal attenuation and restores the signal integrity, thereby improving the transmission quality and distance.

##### Internal structure and modules {.unnumbered .unlisted}

Physical medium attachment (PMA) module:

This is the part close to the physical medium and is mainly responsible for handling the analog signals of the physical layer. When sending data, it converts digital signals into analog signals suitable for transmission over the physical medium (such as optical fiber or high-speed cable); when receiving, it converts the analog signals received from the physical medium into digital signals. It contains high-speed driver and receiver circuits; for optical fiber transmission, for example, there are optical transmit and optical receive circuits.

The PMA module also covers some signal-integrity-related functions, such as common-mode rejection and differential signal processing. These functions reduce external noise interference and improve the signal's immunity to interference.

Physical coding sublayer (PCS) module:

Mainly responsible for encoding and decoding the data. Before sending, it encodes the data according to a certain encoding rule (such as 8B/10B encoding), converting the parallel data into a format suitable for serial transmission. When receiving data, it decodes the received encoded signal and recovers the original parallel data.

[]{#p164}

The PCS module can also process some control signals, performing operations such as frame synchronization and byte alignment, to ensure that the data is received and parsed correctly.

Clock management unit (e.g. PLL):

As a key part of the GT transceiver, the PLL generates and manages the clock signals. From the reference clock input it can produce, by phase locking, several clock signals of different frequencies and phases to meet the clock requirements of the different modules inside the transceiver. For example, it provides independent clocks for the transmit and receive modules, and can adjust clock frequency and phase according to the transmission rate and data format requirements, ensuring correct timing of the data transfer.

##### Operation {.unnumbered .unlisted}

Transmit process:

The internal parallel data first enters the PCS module, where it is encoded and format-converted into a format suitable for serial transmission, and the necessary control signals (such as start-of-frame and end-of-frame markers) are added.

The encoded and format-converted signal enters the PMA module, which converts the digital signal into an analog signal and sends it out over the physical medium (such as optical fiber or high-speed cable). During this process, the clock signal provided by the clock management unit ensures that the data is sent with the correct timing.

Receive process:

The analog signal received from the physical medium first enters the PMA module, which converts it into a digital signal.

The digital signal then enters the PCS module for decoding and format recovery: the control signals are removed and the serial data is converted back into the original parallel data format. Finally, the recovered parallel data is sent to the internal logic for further processing. The whole process likewise relies on the accurate clock signal provided by the clock management unit to ensure correct receive timing.

##### Application scenarios and advantages {.unnumbered .unlisted}

Application scenarios:

Widely used in high-speed Ethernet communication equipment, such as high-speed switches and server network adapters. In high-speed network connections inside data centers, GT transceivers enable 10 Gbps or faster communication between servers and switches, meeting the need for fast exchange of large amounts of data.

They are also used in long-distance high-speed communication, such as optical fiber links in metropolitan and wide area networks. With the signal conditioning and equalization techniques of the GT transceiver, signal quality is maintained over long distances, enabling long-distance data transmission.

Advantages:

High-speed performance: supports extremely high transmission rates and meets the needs of modern high-speed communication networks, e.g. fast data transfer and processing in large data centers and cloud computing environments.

Signal quality optimization: advanced signal processing techniques (such as pre-emphasis and equalization) effectively improve the quality of high-speed signals during transmission, reduce signal attenuation and distortion, and increase transmission distance and reliability.

Flexibility: the internal modules (such as PCS and PMA) and the clock management unit allow the GT transceiver to be configured flexibly for different application scenarios and standards (such as different Ethernet standards), supporting many data formats and transmission rates.

### 13.1.2 MII, GMII, RGMII Interface Introduction {#ch13-s1-2}

#### 13.1.2.1 MII Interface {#ch13-s1-2-1}

100 Mbit Ethernet interface, single-edge sampling.

[]{#p165}

#### 13.1.2.2 GMII Interface {#ch13-s1-2-2}

##### Basic concepts and functions {.unnumbered .unlisted}

GMII is a standard interface for connecting the Ethernet MAC (Media Access Control) layer and the physical layer (PHY); it is mainly used for Gigabit Ethernet (1000 Mbps) data transfer. It provides an interface that is independent of the physical medium, so that the MAC layer and the PHY layer can be designed and upgraded relatively independently.

**Data transfer function:** the GMII interface supports both full-duplex and half-duplex data transfer modes. In full-duplex mode, data can be transferred in the transmit and receive directions at the same time, which effectively improves the bandwidth utilization of the network. For example, on a Gigabit Ethernet connection it can achieve 1000 Mbps of data transfer in both directions.

**Signal definition and transfer method:** the GMII interface contains a set of signal pins for transferring data, control signals and clock signals. The data signals include transmit data (TXD) and receive data (RXD), both 8-bit wide parallel signals. For example, the MAC layer sends 8-bit wide parallel data through the TXD pins to the PHY layer for processing. There are also control signals such as transmit enable (TX\_EN) and receive enable (RX\_EN) (sic: the standard GMII receive signal is RX\_DV, receive data valid), which indicate the validity of the data. On the clock side there are separate transmit clock (GTX\_CLK) and receive clock (RX\_CLK) signals, usually at 125 MHz, which synchronize the sending and receiving of data.

##### Principle of operation {.unnumbered .unlisted}

**Transmit process:** when the MAC layer has data to send, it first places the data on the TXD lines as 8 parallel bits and at the same time indicates the valid bytes with the TX\_EN signal. The transmit clock GTX\_CLK synchronizes the sending of data at a frequency of 125 MHz. The data is sampled by the PHY layer on the rising edge of GTX\_CLK, and the PHY layer then converts the parallel data into a signal format suitable for transmission over the physical medium (such as a serial signal) and sends it.

**Receive process:** after receiving the signal from the physical medium, the PHY layer converts it into 8-bit parallel data and sends it to the MAC layer over the RXD lines. At the same time, the RX\_EN signal indicates the validity of the data. The receive clock RX\_CLK synchronizes the reception of data; the MAC layer samples the data on RXD on the rising edge of RX\_CLK.

##### Application scenarios and limitations {.unnumbered .unlisted}

**Application scenarios:** the GMII interface is widely used in traditional Gigabit Ethernet equipment, such as early Gigabit Ethernet switches and server network adapters. It provides a stable and reliable connection between the MAC layer and the PHY layer and is suitable for high-speed data transfer in relatively fixed network environments.

**Limitations:** because the GMII interface uses 8-bit parallel data transfer, many pins are needed to implement the interface, which limits its use in small devices with tight circuit board space requirements. In addition, the relatively high clock frequency and the parallel data transfer can also cause signal integrity and electromagnetic compatibility problems.

[]{#p166}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p166_img1.png>){width=92%}

#### 13.1.2.3 RGMII Interface {#ch13-s1-2-3}

##### Basic concepts and functions {.unnumbered .unlisted}

RGMII is a simplified version of the GMII interface. Its main purpose is to reduce the number of interface pins while keeping the Gigabit Ethernet data transfer function, making the interface more versatile and widely applicable. It is likewise used to connect the Ethernet MAC layer and the PHY layer.

**Data transfer function:** the RGMII interface also supports full-duplex and half-duplex data transfer modes and achieves the 1000 Mbps data transfer of Gigabit Ethernet. Unlike the GMII interface, it uses a more compact signal transfer method.

**Signal definition and transfer method:** the RGMII interface redefines and optimizes the signals. It reduces the width of the data signals TXD and RXD from 8 bits to 4 bits and keeps the Gigabit Ethernet data rate by transferring data on both the rising and the falling edge of the clock (double-edge triggering). For example, when sending data, the MAC layer places 4 bits of data on the TXD lines and transfers data on both the rising and the falling edge of GTX\_CLK, which amounts to transferring 8 bits of data per clock cycle. The RGMII interface also has the corresponding control signals such as transmit enable (TX\_EN) and receive enable (RX\_EN), as well as the transmit clock (GTX\_CLK) and receive clock (RX\_CLK), but the exact definition and use of these signals differ slightly from the GMII interface.

##### Principle of operation {.unnumbered .unlisted}

**Transmit process:** the MAC layer places the data to be sent on the TXD lines as 4 parallel bits and controls the sending of data with the TX\_EN signal. The frequency of the transmit clock GTX\_CLK is still 125 MHz, but because of the double-edge data transfer, 8 bits of data can be transferred per clock cycle.

[]{#p167}

The data is sampled by the PHY layer on the rising and the falling edge of GTX\_CLK; the PHY layer combines the received 4-bit data into complete 8-bit data blocks and then converts them into a signal format suitable for transmission over the physical medium and sends them.

**Receive process:** after receiving the signal from the physical medium, the PHY layer converts it into 4-bit parallel data and sends it to the MAC layer over the RXD lines. At the same time, the RX\_EN signal indicates the validity of the data. The receive clock RX\_CLK synchronizes the reception of data; the MAC layer samples the data on RXD on the rising and the falling edge of RX\_CLK and combines the received 4-bit data into complete 8-bit data blocks for further processing.

##### Application scenarios and advantages {.unnumbered .unlisted}

**Application scenarios:** thanks to its small pin count and flexible signal transfer method, the RGMII interface is widely used in modern Ethernet equipment. Especially in miniaturized, high-density network devices (such as small switches and embedded Ethernet devices), it can implement a Gigabit Ethernet connection within limited circuit board space.

**Advantages:** the main advantage of the RGMII interface is its reduced pin count: it saves half of the pins compared with the GMII interface, which in circuit board design effectively reduces board size and cost. At the same time, the double-edge data transfer improves the signal transfer efficiency to some extent, and with a sensible signal design, signal integrity and electromagnetic compatibility problems can also be solved well.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p167_img1.png>){width=92%}

TX\_CLK: transmit clock line. For a nominal transfer rate of 10 Mbit/s it is 2.5 MHz; for 100 Mbit/s it is 25 MHz; for 1000 Mbit/s it is 125 MHz.

TX\_CTL: transmit control/enable. It stays at the active level during the whole transmission.

TXD\[7:0\] or TXD\[3:0\]: transmit data lines. GMII has 8 bits, sampled on the rising clock edge; RGMII has only 4 bits, sampled on both clock edges. The data lines are valid only while TX\_CTL is at the active level.

[]{#p168}

RX\_CLK: receive clock line, driven by the PHY chip. For a nominal transfer rate of 10 Mbit/s it is 2.5 MHz; for 100 Mbit/s it is 25 MHz; for 1000 Mbit/s it is 125 MHz.

RX\_CTL: receive data valid signal; it works like TX\_CTL but for receiving data, and is driven by the PHY chip.

RXD\[7:0\] or RXD\[3:0\]: receive data lines, driven by the PHY chip. GMII has 8 bits, RGMII only 4 bits. The data lines are valid only while RX\_CTL is at the active level.

### 13.1.3 MAC Layer {#ch13-s1-3}

#### Basic concepts and functional role {.unnumbered .unlisted}

Definition: in Gigabit Ethernet, the MAC (Media Access Control) layer is a sublayer of the data link layer. It sits between the physical layer and the network layer and plays the key role of linking the layers above and below.

Functional role: the MAC layer is mainly responsible for controlling and coordinating access to the shared network medium (such as twisted pair or optical fiber), ensuring that several devices can transfer data efficiently and in an orderly way over the same physical medium. It also handles the operations related to data frames, including building, encapsulating, parsing and forwarding data frames.

#### Data frame processing functions {.unnumbered .unlisted}

Building and encapsulating data frames:

Frame format definition: the MAC layer specifies the format of the Gigabit Ethernet data frame. A typical Ethernet data frame consists of the preamble (Preamble), the start frame delimiter (SFD), the destination MAC address (Destination MAC Address), the source MAC address (Source MAC Address), the type/length field (Type/Length), the data field (Data) and the frame check sequence (FCS). The MAC layer builds the data frame in this format from the data passed down by the network layer. For example, when an IP packet from the network layer is passed to the MAC layer, the MAC layer adds information such as the destination MAC address and the source MAC address; these addresses uniquely identify the sending and receiving devices within the local area network.

Encapsulation process: the MAC layer encapsulates the packet passed down from the upper layer in the data field of the Ethernet data frame. During encapsulation it fills in the corresponding fields according to the data length and type, and performs any necessary byte alignment. For example, for an IP packet, the MAC layer checks its length and marks it correctly in the type/length field of the data frame, so that the receiving end can parse it correctly.

Parsing data frames and extracting data:

Frame header parsing: when a data frame has been received from the physical layer, the MAC layer first parses the frame header. By reading the destination MAC address field, it determines whether the data frame is addressed to itself. If the destination MAC address does not match its own MAC address and the frame is not a broadcast or multicast frame, the MAC layer discards the frame directly, avoiding unnecessary processing.

Data extraction and forwarding: if the data frame is addressed to itself, the MAC layer extracts the contents of the data field and passes them to the network layer above. During extraction it checks the frame check sequence (FCS) to verify the integrity of the data frame. If the FCS check fails, the data frame may have been corrupted during transmission; the MAC layer then also discards the frame and may report the error to the upper layer.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p168_img1.png>){width=92%}

A MAC packet consists of several parts.

1.  First comes the preamble field, 7 bytes long, also called the packet header. It has the form of a square wave, and its main purpose is to synchronize the clocks of the sending and receiving nodes. This field consists of 7 consecutive bytes of 0x55. Note that when the MAC receives a packet, the preamble field and the start frame delimiter are removed automatically.

2.  []{#p169}The start frame delimiter (SFD) is 1 byte long; it separates the preamble from the data part, and its content is 0xD5.

3.  A MAC address is 6 bytes long and consists of 48 bits; it is the physical address of the network adapter. At the most basic level of Ethernet transmission, data is sent and received by MAC address. Some MAC addresses are used for broadcast and multicast. Within the same network, MAC addresses must not be duplicated. For a PC network adapter the MAC address is set at the factory, but it can also be changed with certain software; in an embedded Ethernet controller the MAC address can be configured by the program. In the packet, DA stands for the destination address and SA for the source address.

4.  The packet type field is 2 bytes long and has several uses. It can indicate whether the MAC packet is an IP packet, an ARP packet or an SNMP packet of the TCP/IP protocol layers, and it can also describe the length of the data part of the MAC packet. If the value of this field is set greater than 0x0600, it is not a length but indicates the kind of MAC client protocol associated with the Ethernet frame.

    The data part is the key part of the MAC packet; its length varies between 46 and 1500 bytes, and it contains data from the layer above the MAC.

5.  The padding field exists because the protocol requires the whole MAC packet to be at least 64 bytes long. A received packet shorter than 64 bytes is judged to be the result of a collision and is discarded automatically. Therefore, when the data part has fewer than 46 bytes, the padding field is automatically filled with some invalid data so that the packet length meets the requirement.

    The checksum field is at the end of the MAC packet and is 4 bytes long; it holds the CRC check sequence, whose main purpose is error detection.

6.  In addition, IEEE 802.3 also specifies an extended MAC packet, in which a 4-byte QTag prefix field is inserted between the SA and the packet type of the standard MAC packet, used to obtain tagged MAC frames. Of these 4 bytes, the first 2 bytes are fixed at 0x8100 and identify whether a QTag prefix is present; the last 2 bytes contain a 3-bit user priority, a 1-bit canonical format indicator (CFI) and a 12-bit VLAN identifier.

#### Media access control functions {.unnumbered .unlisted}

Implementation of the medium access mechanism:

CSMA/CD mechanism (carrier sense multiple access with collision detection): in a half-duplex Gigabit Ethernet environment, the MAC layer uses the CSMA/CD mechanism to control access to the shared medium. Before sending data, a device first listens whether any other device is currently sending on the medium (carrier sense). If the medium is idle, the device may send; if the medium is busy, it waits for a while and then listens again. While sending, the device keeps checking whether a collision has occurred (collision detection). If it detects a collision, it stops sending immediately, sends a jam signal, and then waits a random time before trying to send again; this random time is calculated with a backoff algorithm to avoid another collision.

Flow control in full-duplex mode: in a full-duplex Gigabit Ethernet environment, the MAC layer mainly uses a flow control mechanism to ensure orderly data transfer. For example, with the IEEE 802.3x flow control mechanism, the sending and receiving ends negotiate the sending rate by exchanging control frames. When the receiving end's buffer is about to overflow, it sends a pause frame (Pause Frame) to the sending end; on receiving the pause frame, the sending end pauses sending data until the receiving end sends a signal to resume, thereby avoiding data loss.

#### Address management functions {.unnumbered .unlisted}

MAC address learning and maintenance:

Learning process: in devices such as Ethernet switches, the MAC layer takes part in MAC address learning. When the device receives a data frame, it records the source MAC address in the frame and the number of the port through which the frame entered the device. By continuously receiving and recording this information, the device builds a MAC address table, which it uses to decide to which port a data frame with a particular destination MAC address is forwarded. For example, when the switch receives for the first time a data frame from MAC address A that entered through port 1, it adds the record "MAC address A - port 1" to the MAC address table.

[]{#p170}

Address table maintenance: the MAC layer also periodically updates and maintains the MAC address table. For example, if no data frame has been received from a certain MAC address for a long time, the record for that MAC address may be deleted from the table to keep the table current and accurate. Also, if the source MAC address in a received data frame conflicts with an existing record in the MAC address table (e.g. same MAC address but a different port), the table may be updated or the error handled accordingly.

#### Interaction with other layers {.unnumbered .unlisted}

Interaction with the physical layer:

Signal transfer cooperation: the MAC layer works closely with the physical layer to transfer data. It passes the built data frames to the physical layer for signal conversion and transmission. For example, in Gigabit Ethernet the MAC layer passes the data frame to the physical layer as parallel data (e.g. through the GMII or RGMII interface), and the physical layer converts it into a signal format (e.g. a serial signal) suitable for transmission over the physical medium (such as optical fiber or twisted pair). When receiving data, the physical layer converts the received signal into a digital data frame and passes it to the MAC layer for parsing.

Rate adaptation and link state awareness: the MAC layer also has to adapt its rate to the characteristics of the physical layer. For example, the physical layer may support several transmission rates (such as 10 Mbps, 100 Mbps and 1000 Mbps), and the MAC layer must adjust the rate at which it sends and receives data frames to the actual link rate. The MAC layer can also sense the state of the physical link (e.g. whether the link is connected or has failed) and take appropriate action according to the link state, such as pausing data transmission or reporting a link failure to the upper layer.

Interaction with the network layer:

Data transfer and protocol conversion: the MAC layer receives packets from the network layer and encapsulates them in Ethernet data frames for transmission; when receiving data, it extracts the data from the data frames and passes it to the network layer. In this process the MAC layer may also be involved in some protocol conversion work. For example, some parameters have to be converted and adapted between the IP protocol of the network layer and the Ethernet protocol of the MAC layer, such as the mapping between IP addresses and MAC addresses.

Quality of service (QoS) cooperation: the MAC layer can also cooperate with the network layer to provide quality-of-service support. For example, the network layer may classify and mark packets according to the needs of different applications (such as voice, video and data), and the MAC layer can give them different priorities in medium access control and frame transmission according to these marks, so that applications with strict real-time requirements (such as video conferencing) get better transmission performance.

### 13.1.4 IP Layer {#ch13-s1-4}

#### Basic concepts and functional role {.unnumbered .unlisted}

Definition: the IP (Internet Protocol) layer is the network layer protocol of the TCP/IP protocol suite. It is mainly responsible for addressing and routing packets between different networks, so that data can be transferred across several networks from the source to the destination.

Functional role: the IP layer sits between the transport layer and the data link layer and provides the upper layer with a connectionless, unreliable datagram service. This means that the IP layer does not guarantee the order, completeness or reliability of packets; it only makes a best effort to deliver packets from the source host to the destination host, encapsulating the problems of complex network topology and path selection and offering upper-layer applications a relatively simple network communication interface.

#### Packet format and components {.unnumbered .unlisted}

IP header (Header):

Version field: 4 bits long, specifies the version number of the IP protocol, such as IPv4 or IPv6. IPv4 is currently the most widely used, with version number 4; IPv6 has 6. This field helps the receiving end identify the protocol version the IP packet follows, so that it can be parsed and processed correctly.

Header Length field: 4 bits long, gives the length of the IP header in units of 32-bit words. Because the length of the IP header can vary with the presence of the options field, this field lets the receiving end determine exactly where the data part starts.

[]{#p171}

Type of Service (TOS) field: 8 bits long, indicates the quality of service (QoS) requirements of the packet. It can set different priority, delay, throughput and reliability parameters, and network devices (such as routers) can handle packets differently according to these parameters, for example forwarding delay-sensitive packets first.

Total Length field: 16 bits long, gives the length of the whole IP packet in bytes, including the header and the data part. The maximum value of this field is 65535 bytes; it determines the complete length of the packet and prevents incomplete reception of data or buffer overruns.

Identification field: 16 bits long, identifies the fragments that belong to the same IP datagram. When an IP packet has to be fragmented because of the maximum transmission unit (MTU) limit of the link, all fragments carry the same identification so that they can be reassembled correctly at the destination.

Flags field: 3 bits long, controls fragmentation. The highest bit is reserved, the middle bit (DF - Don't Fragment) indicates whether fragmentation is allowed, and the lowest bit (MF - More Fragments) indicates whether more fragments follow. These flags are very important for correct handling of fragmentation and reassembly.

Fragment Offset field: 13 bits long, gives, in units of 8 bytes, the offset of the fragment relative to the start of the data part of the original IP packet. With this field the destination can reassemble the received fragments in the correct order into the original packet.

Time to Live (TTL) field: 8 bits long, gives the maximum number of hops the IP packet may pass through in the network. Each router decrements the TTL by 1; when the TTL reaches 0 the packet is discarded. This prevents packets from looping endlessly in the network and avoids network congestion.

Protocol field: 8 bits long, specifies the type of upper-layer protocol carried by the IP packet, such as TCP (protocol number 6) or UDP (protocol number 13) (sic: the UDP protocol number is 17). The receiving end uses this field to pass the data part of the IP packet to the corresponding upper-layer protocol for processing.

Header Checksum field: 16 bits long, checks the integrity of the IP header during transmission. The sending end calculates the header checksum when sending the packet, and the receiving end recalculates the checksum and compares it with the received value to determine whether the header contains an error. If the checksums do not match, the packet is usually discarded.

Source IP Address and Destination IP Address fields: each 32 bits long, giving the IP addresses of the sending and the receiving end of the packet respectively. These two addresses are the key information for addressing and routing at the IP layer and ensure that the packet finds the destination host accurately in a complex network.

Data part (Data):

This is the actual content of the IP packet and contains the data from the upper-layer protocol (such as TCP or UDP). The IP layer neither checks nor modifies the data part; it only encapsulates it in the IP packet for transmission. The length of the data part can be calculated from the total length and the header length.

#### Main functional mechanisms {.unnumbered .unlisted}

Addressing and routing:

IP address assignment and identification: the IP layer uniquely identifies hosts in the network by their IP addresses. In IPv4, an IP address is a 32-bit binary number, usually written in dotted decimal notation (e.g. 192.168.1.1). Networks are divided into subnets, and the subnet mask determines the network part and the host part of the IP address. In IPv6 the IP address is extended to 128 bits, providing a much larger address space to meet the ever-growing number of connected network devices.

Routing tables and routing algorithms: every network device (such as a router) maintains a routing table that contains path information for reaching different networks. When an IP packet arrives at a router, the router looks up the routing table using the destination IP address of the packet, selects a suitable path with a routing algorithm (such as distance-vector or link-state algorithms), and forwards the packet to the next router or to the destination host. This process may involve forwarding through several routers until the packet reaches its final destination host.

[]{#p172}

Packet fragmentation and reassembly:

Reason for fragmentation: when the size of an IP packet exceeds the maximum transmission unit (MTU) of the link, the packet has to be fragmented. Different network links (such as Ethernet or PPP) have different MTU values; the MTU of Ethernet, for example, is usually 1500 bytes. If a packet is larger than the MTU, the IP layer splits it into several smaller fragments so that it can be transmitted over that link.

Fragmentation process: the sending end calculates the number of fragments and the size of each fragment from the MTU and the packet size. During fragmentation, the relevant IP header fields of each fragment, such as identification, flags and fragment offset, are updated. The fragments are then sent one after another, and each fragment travels through the network independently.

Reassembly process: the destination reassembles the received fragments into the original IP packet using the identification, flags and fragment offset fields of the IP header. Reassembly is considered complete only when all fragments have been received correctly and the MF flag is 0; the reassembled packet is then passed to the upper-layer protocol for processing.

#### Interaction with upper- and lower-layer protocols {.unnumbered .unlisted}

Interaction with the transport layer: the IP layer receives data from the transport layer and encapsulates it as required by the transport layer protocol (such as TCP or UDP). For example, for a TCP connection the IP layer encapsulates the TCP segment in an IP packet and sets the protocol field to 6. At the receiving end, the IP layer passes the data part of the received packet to the corresponding transport layer protocol for processing.

Interaction with the data link layer: the IP layer relies on the data link layer for the actual transmission in the physical network. At the sending end, the IP layer hands the IP packet to the data link layer, which encapsulates it in a frame (such as an Ethernet frame), adds information such as the physical layer address (e.g. the MAC address) and sends it. At the receiving end, the data link layer decapsulates the received frame, extracts the IP packet and passes it to the IP layer for processing.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p172_img1.png>){width=92%}

#### Calculating the IP checksum {.unnumbered .unlisted}

The IP checksum is mainly used to check the integrity of the IP header during transmission. Because an IP packet may be corrupted by various kinds of interference during network transmission, the checksum provides a simple and effective way to detect whether the header contains an error. If the checksum calculated by the receiving end does not match the checksum sent by the sending end, the header is usually considered faulty and the packet is discarded.

#### Calculation steps {.unnumbered .unlisted}

Initialize the checksum field: before calculating the IP header checksum, first set the checksum field of the IP header (16 bits) to 0. This is because the calculation includes this field as well, so it must be cleared first to avoid affecting the result.

Divide the IP header into 16-bit words: treat the IP header (excluding the data part) as a series of 16-bit words (2-byte units).

[]{#p173}

If the length of the IP header is not an integer multiple of 16 bits, padding bytes have to be added at the end to make it an integer multiple of 16 bits. For example, an IPv4 header is usually 20 bytes long, which divides exactly into 10 16-bit words.

Calculate the one's complement sum of all 16-bit words:

Starting with the first 16-bit word, convert each 16-bit word in turn to a binary number and add them up. The addition follows the rules of binary addition and produces carries. For example, assume three 16-bit words 0x1234, 0x5678 and 0x9ABC: first convert them to binary numbers, then add them.

When a carry occurs during the summation, the carry has to be added to the lowest bit of the sum and the addition continued until no carry remains. For example, adding the two 16-bit words 0xFFFF and 0x0001 gives 0x10000, which produces a carry; the carry (1) is added to the lowest bit, giving 0x0000 (sic: adding the carry back gives 0x0001).

Invert to obtain the checksum: take the one's complement of the above sum; the result is the checksum of the IP header. The one's complement changes every 0 bit into 1 and every 1 bit into 0. For example, if the sum is 0x1234, inverting it gives 0xEDCB; this 0xEDCB is the final IP checksum, which is written into the checksum field of the IP header before the packet is sent.

#### Verification at the receiving end {.unnumbered .unlisted}

After receiving an IP packet, the receiving end recalculates the checksum in the same way as the sending end (first clear the checksum field, divide the header into 16-bit words, add them up). If the result is 0xFFFF (all ones), the header was not corrupted during transmission; if the result is not 0xFFFF, the header is considered faulty and the packet is usually discarded. This is because the checksum sent by the sending end has been inverted, so under normal conditions the receiving end's recalculated sum plus the sender's checksum (the one's complement) should give an all-ones result.

#### Example {.unnumbered .unlisted}

Assume a simplified IP header (only some of the fields, 8 bytes long, i.e. four 16-bit words) as follows:

Version (4 bits) and header length (4 bits) fields: 0x45 (01000101), taken as the upper 8 bits of the first 16-bit word.

Type of service (8 bits) field: 0x00, taken as the lower 8 bits of the first 16-bit word; the first 16-bit word is therefore 0x4500.

Total length (16 bits) field: 0x0014, taken as the second 16-bit word.

Identification (16 bits) field: 0x0000, taken as the third 16-bit word.

Protocol (8 bits) and header checksum (8 bits) fields (checksum cleared first) (sic: the header checksum field is 16 bits): 0x0600, taken as the fourth 16-bit word.

The calculation is as follows:

Add the four 16-bit words: 0x4500 + 0x0014 + 0x0000 + 0x0600 = 0x4B14.

As there is no carry, invert directly to obtain the checksum: 0xB4EF (sic: the one's complement of 0x4B14 is 0xB4EB). Write this checksum into the checksum field of the IP header and send the packet.

After receiving the packet, the receiving end recalculates the checksum. If the header was not corrupted during transmission, the recalculated sum, once inverted, should again be 0xB4EF. If it differs, the header contains an error.

### 13.1.5 UDP Layer {#ch13-s1-5}

#### Basic concept and functional role {.unnumbered .unlisted}

Definition: UDP (User Datagram Protocol) is a simple transport layer protocol that provides a connectionless, unreliable end-to-end data transfer service. Compared with TCP (Transmission Control Protocol), UDP has a simpler design and suits applications that do not need highly reliable data transfer but have high demands on real-time behaviour and transfer efficiency.

Functional role: the UDP layer sits above the IP layer and below the application layer. Its main task is to encapsulate application layer data in UDP datagrams and transmit them over the network via the IP layer. Because UDP is connectionless, it does not need to set up a connection before sending data, as TCP does, so data transfer has low latency and data can be sent out quickly.

[]{#p174}

#### UDP datagram format and components {.unnumbered .unlisted}

UDP header:

Source Port field: 16 bits long; identifies the port number of the application sending the UDP datagram. Port numbers range from 0 - 65535; this port number tells the receiving end which application the data comes from. For example, in a simple network communication application, the source port number of the UDP datagrams sent by a client may be a randomly assigned temporary port that is used to receive the server's response.

Destination Port field: 16 bits long; identifies the port number of the application receiving the UDP datagram. The receiving end delivers the datagram to the corresponding application according to this port number. For example, in a DNS (Domain Name System) query the destination port number of the UDP datagram is usually 53, because DNS servers listen for UDP requests on this port.

Length field: 16 bits long; gives the total length of the UDP datagram in bytes, including the header and the data part. The minimum value of this field is 8 bytes (the fixed length of the UDP header) and the maximum is 65535 bytes. With this field the receiving end can determine the complete length of the datagram, which prevents incomplete reception or buffer overruns.

Checksum field: 16 bits long; used to check the integrity of the UDP datagram during transmission. The UDP checksum is calculated over the UDP header, the UDP data part and a pseudo-header (which contains some IP layer information such as the source IP address and the destination IP address). If the sending end calculated a checksum and the checksum verification at the receiving end fails, the UDP datagram is usually discarded. However, some applications may choose not to use the checksum; in that case this field is set to 0.

Data part (Data):

This is the actual content of the UDP datagram and contains the data from the application layer. UDP places few restrictions on the length and content of the data part, as long as the total length of the UDP datagram does not exceed the maximum length (65535 bytes). For example, in a simple network chat application the chat messages are carried in the data part of UDP datagrams.

#### Main functional mechanisms {.unnumbered .unlisted}

Data encapsulation and decapsulation:

Encapsulation: when the application layer has data to send, the UDP layer encapsulates the application layer data in a UDP datagram. It first fills in the source port, destination port, length and checksum (optional) fields of the UDP header, then adds the application layer data to the data part of the UDP datagram. The UDP datagram is then passed to the IP layer, which encapsulates it in an IP packet for transmission over the network. For example, in a UDP-based video streaming application the video data is passed from the application layer to the UDP layer, which encapsulates it as described above and hands it to the IP layer.

Decapsulation: after the receiving end receives an IP packet, the IP layer decapsulates the packet and passes the UDP datagram to the UDP layer. The UDP layer first checks the destination port number in the UDP header to determine which application the datagram belongs to, then extracts the data part and passes it to that application. For example, in a client device receiving a video stream, the UDP layer decapsulates the received UDP datagrams and passes the video data to the video player application.

Connectionless communication:

UDP is a connectionless protocol, which means that no connection to the receiving end has to be set up before UDP datagrams are sent. As long as the sending end knows the IP address and destination port number of the receiving end, it can send datagrams directly. This makes UDP very useful in scenarios with high real-time demands, such as online games and real-time video and audio transmission. For example, in a multiplayer online game the players' actions can be sent to the server quickly over UDP without the complex connection set-up of TCP, which reduces latency.

Unreliable transfer:

UDP does not provide the reliability mechanisms of TCP, such as acknowledgement, retransmission and flow control. UDP datagrams may be lost, duplicated or reordered during transmission. Lost datagrams are not retransmitted automatically by UDP; duplicated datagrams must be handled by the receiving end itself; and reordered datagrams must likewise be sorted or handled by the receiving end as the application requires.

[]{#p175}

However, precisely because of this simple design, UDP performs well in applications that can tolerate data loss or have their own error handling, for example simple monitoring systems, where the occasional loss of one or two datagrams has little effect on the overall function.

#### Application scenarios and advantages {.unnumbered .unlisted}

Application scenarios:

Real-time multimedia applications: such as real-time video conferencing, online games and voice over IP (VoIP). These applications have very high real-time demands, and a small amount of data loss is acceptable to some extent; the low latency of UDP meets their needs. For example, in a video conference, occasionally losing a frame is better than the delay caused by waiting for retransmitted data.

Simple query - response applications: such as DNS queries and the Simple Network Management Protocol (SNMP). These applications usually follow a request - response pattern, the amount of data is relatively small and the reliability requirements are not particularly high. The simplicity and efficiency of UDP make it well suited to these scenarios, where query and response data can be sent and received quickly.

Advantages:

Low latency: because no connection has to be set up and no complex reliability mechanisms are used, UDP datagrams travel through the network quickly, which reduces transfer latency; this is very important for real-time applications.

Low overhead: the UDP header is only 8 bytes, much simpler than the TCP header (usually at least 20 bytes), so less network bandwidth and processing resources are used during data transfer, which improves transfer efficiency.

Simple to use: the connectionless and simple design of UDP makes it easier to implement in software; developers can control sending and receiving more flexibly, and for applications with low reliability requirements network communication can be implemented quickly.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p175_img1.png>){width=92%}

#### Calculating the UDP checksum {.unnumbered .unlisted}

The UDP checksum is mainly used to detect whether a UDP datagram was corrupted during transmission. It is a simple error detection mechanism: a value is calculated and compared at the sending end and the receiving end to determine whether the datagram is complete and correct.

#### Parts included in the calculation {.unnumbered .unlisted}

The UDP checksum is calculated over the UDP header and the data part, plus a pseudo-header. The pseudo-header is not really part of the UDP datagram; it is included in the checksum calculation to cover some IP layer information, so that erroneous changes to key information such as the IP addresses can be detected. The pseudo-header contains the source IP address, the destination IP address, the protocol number (17 for UDP) and the UDP length (the total length of the UDP header and data part).

[]{#p176}

#### Calculation steps {.unnumbered .unlisted}

Build the calculation units:

First divide the UDP header and data part into units of 16 bits (2 bytes). If the total length is not an integer multiple of 16 bits, padding bytes (all 0) are added at the end to make it an integer multiple of 16 bits. For example, if a UDP datagram has an 8-byte header and a 10-byte data part, they are first combined (18 bytes in total), then 2 padding bytes are added to make 20 bytes, which divide into 10 16-bit units.

At the same time, build the pseudo-header in the same way. The pseudo-header is 12 bytes long (source IP address 4 bytes, destination IP address 4 bytes, protocol number 2 bytes, UDP length 2 bytes) and is likewise divided into 6 16-bit units.

Calculate the one's complement sum:

Add all 16-bit units of the pseudo-header, the UDP header and the data part in order. This is binary addition, and carries must be taken into account. For example, if the first unit is 0x1234 and the second is 0x5678, the sum is 0x68AC; if there is a carry, the carry is added to the lowest bit of the sum and the addition continued until no carry remains.

Take the one's complement of the sum of all units. The one's complement changes every 0 bit into 1 and every 1 bit into 0. For example, if the sum is 0x1234, inverting it gives 0xEDCB; this one's complement is the UDP checksum.

#### Sending end {.unnumbered .unlisted}

After calculating the UDP checksum, the sending end writes it into the checksum field of the UDP header and then sends the UDP datagram.

#### Verification at the receiving end {.unnumbered .unlisted}

After receiving a UDP datagram, the receiving end builds the pseudo-header in the same way as above (using the source IP address, destination IP address and other information from the received IP packet), divides the UDP header and data part into units, then adds them up and inverts the sum.

If the result is all ones (0xFFFF), the UDP datagram was not corrupted during transmission; if the result is not 0xFFFF, the datagram may contain an error and the receiving end usually discards it. The exact handling can, however, be decided by the application; some applications may choose to ignore checksum errors.

#### Example {.unnumbered .unlisted}

Assume a UDP datagram with source IP address 192.168.1.1 (0xC0A80101 in hexadecimal) and destination IP address 192.168.1.2 (0xC0A80102); the source port in the UDP header is 1024 (0x0400), the destination port is 53 (0x0035), the UDP length (header + data) is 28 bytes (0x001C), and the UDP data part is "Hello" (in ASCII, 5 bytes in total; in hexadecimal and padded: 0x48656C6C6F).

Building the pseudo-header and the UDP datagram units:

Pseudo-header (12 bytes, 6 16-bit units): 0xC0A80101, 0xC0A80102, 0x0011 (protocol number 17 in hexadecimal), 0x001C.

UDP header (8 bytes, 4 16-bit units): 0x0400, 0x0035, 0x001C, 0x0000 (checksum set to 0 first).

UDP data part (10 bytes, 5 16-bit units, after padding): 0x4865, 0x6C6C, 0x6F00, 0x0000, 0x0000.

Summation:

Add all units: 0xC0A80101 + 0xC0A80102 + 0x0011 + 0x001C + 0x0400 + 0x0035 + 0x001C + 0x0000 + 0x4865 + 0x6C6C + 0x6F00 + 0x0000 + 0x0000 = 0x39957877.

After carry handling the result is 0x39957878; inverting it gives the checksum 0xC66A8787 (sic: the example adds 32-bit words although 16-bit units are stated; a UDP checksum is a 16-bit value).

The sending end writes 0xC66A8787 into the checksum field of the UDP header and sends the datagram. The receiving end recalculates the checksum with the same steps; if the result is 0xFFFF, it accepts the datagram, otherwise it discards it.

[]{#p177}

### 13.1.6 ARP Layer {#ch13-s1-6}

Definition: ARP (Address Resolution Protocol) is a protocol that resolves the IP address of the network layer (IP layer) into the physical address (MAC address) of the data link layer (such as Ethernet). In local area networks such as Ethernet, communication between network devices is ultimately carried out using MAC addresses, while applications usually only know the IP address of the target device; the purpose of ARP is to establish the mapping between IP addresses and MAC addresses.

Functional role: ARP sits between the network layer and the data link layer of the TCP/IP protocol stack, a protocol between the IP protocol and the Ethernet protocol. It supplies the MAC address information needed to transmit IP packets in a local area network, so that IP packets can be encapsulated correctly in Ethernet frames and sent to the target device.

#### ARP packet format and components {.unnumbered .unlisted}

Hardware Type field: 16 bits long; specifies the type of network hardware. For Ethernet, for example, this value is usually 1, meaning an Ethernet network interface. This field helps the receiving end identify the network hardware type used by the sending end so that it can interpret the MAC address correctly.

Protocol Type field: 16 bits long; specifies the type of network layer protocol. In ARP this value is usually 0x0800, meaning the IP protocol. It indicates that the ARP request or reply concerns IP address resolution.

Hardware Address Length field: 8 bits long; specifies the length of the hardware address (such as the MAC address). For Ethernet the MAC address is 6 bytes long, so the value of this field is 6.

Protocol Address Length field: 8 bits long; specifies the length of the protocol address (such as the IP address). In IPv4 the IP address is 4 bytes long, so the value of this field is 4.

Opcode field: 16 bits long; specifies the type of the ARP packet. There are two common opcodes: ARP request (value 1) and ARP reply (value 2). When a device wants to obtain the MAC address of another device, it sends an ARP request; when the target device receives the request and returns its own MAC address, it sends an ARP reply.

Sender Hardware Address field: its length is the number of bytes given by the hardware address length, 6 bytes for Ethernet. This field contains the MAC address of the device sending the ARP packet.

Sender Protocol Address field: its length is the number of bytes given by the protocol address length, 4 bytes for IPv4. This field contains the IP address of the device sending the ARP packet.

Target Hardware Address field: its length is the number of bytes given by the hardware address length, 6 bytes for Ethernet. In an ARP request this field is usually all zeros, meaning that the MAC address of the target device is unknown; in an ARP reply this field contains the MAC address of the target device.

Target Protocol Address field: its length is the number of bytes given by the protocol address length, 4 bytes for IPv4. This field contains the IP address of the target device; it is known information and is used to request or announce the MAC address of the target device.

#### Main functional mechanisms {.unnumbered .unlisted}

ARP request and reply:

ARP request: when a device (host or router) needs to send an IP packet to another device but does not know the MAC address of the target device, it broadcasts an ARP request packet in the local area network. In the ARP request packet, the target hardware address field is all zeros, the target protocol address field is the IP address of the target device, and the sender hardware address and sender protocol address fields are the MAC address and IP address of the requesting device itself. For example, host A wants to send an IP packet to host B but only knows host B's IP address, so it broadcasts an ARP request asking "Who has the MAC address of the device with IP address \[host B's IP address\]?".

[]{#p178}

ARP reply: all devices in the local area network receive this ARP request, but only the target device (whose IP address matches the target protocol address in the ARP request) replies. The replying device sends an ARP reply packet that contains its own MAC address. In the ARP reply packet, the target hardware address field is the MAC address of the device that sent the ARP request, the target protocol address field is the IP address of the device that sent the ARP request, and the sender hardware address and sender protocol address fields are the MAC address and IP address of the replying device itself. For example, after host B receives host A's ARP request, it sends an ARP reply telling host A its own MAC address.

ARP cache:

To reduce the frequency of ARP requests and improve network communication efficiency, devices maintain an ARP cache. The ARP cache is a table that stores the mappings between IP addresses and MAC addresses. When a device has obtained the MAC address for an IP address through an ARP request and reply, it stores this mapping in the ARP cache. When it later sends IP packets, it checks the ARP cache first; if the cache holds the MAC address of the target device, that address is used directly and no new ARP request has to be sent.

Entries in the ARP cache have a certain lifetime (TTL); when an entry has been in the cache for longer than the TTL, it is deleted. This is because a MAC address may change, for example when a device's network interface card is replaced or the network topology changes; periodically clearing expired cache entries keeps the information in the cache accurate.

#### Interaction with other layers {.unnumbered .unlisted}

Interaction with the IP layer:

When the IP layer needs to send an IP packet but does not know the MAC address of the target device, it invokes ARP to obtain it. The IP layer passes the IP address of the target device to the ARP layer; the ARP layer handles the ARP request and reply and returns the obtained MAC address to the IP layer, which then encapsulates the IP packet in an Ethernet frame and sends it with the obtained MAC address as the destination MAC address.

At the receiving end, the data link layer decapsulates the received Ethernet frame and passes the IP packet to the IP layer; by then the ARP layer has already resolved the MAC address, so the IP layer can process the IP packet correctly.

Interaction with the data link layer:

ARP relies on the data link layer to transmit ARP request and reply packets. When an ARP request or reply is sent, the ARP layer encapsulates the ARP packet in a data link layer frame (such as an Ethernet frame) and sends it as a broadcast or unicast via the data link layer. On reception, the data link layer decapsulates the received frame and passes the ARP packet to the ARP layer for processing.

#### Application scenarios and importance {.unnumbered .unlisted}

Application scenarios:

ARP is indispensable in any IP network based on Ethernet or other local area network technologies. For example, in home LANs, office LANs and campus networks, whenever devices communicate with each other, such as sharing files between computers or sharing printers, the MAC addresses have to be resolved via ARP so that IP packets reach the target device correctly.

Importance:

ARP is a key element for IP network communication in local area networks. Without ARP, a device could not obtain the MAC address of the target device, and IP packets could not be transmitted correctly in the local area network. It solves the translation between IP addresses and MAC addresses and is one of the foundations of smooth network communication.

[]{#p179}

## 13.2 Introduction to the Low-level FPGA IOB Primitives {#ch13-s2}

### 13.2.1 BUFX {#ch13-s2-1}

#### 13.2.1.1 BUFG {#ch13-s2-1-1}

##### BUFG (Global Clock Buffer) {.unnumbered .unlisted}

**Function**

Can be used as a clock enable circuit to enable or disable a clock that spans several clock regions.

As a glitch-free multiplexer, it can select between two clock sources or switch over when a clock source fails.

Usually driven by a CMT; used to remove the clock distribution delay and to adjust the delay relative to other clocks.

**Usage requirements**

A BUFG must be used to access the global clock lines.

Each clock region supports up to 12 global clock lines (via the 12 horizontal clock lines in the clock region).

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p179_img1.png>){width=92%}

#### 13.2.1.2 BUFR {#ch13-s2-1-2}

##### BUFR (Regional Clock Buffer) {.unnumbered .unlisted}

**Function**

Can drive a clock signal onto the dedicated clock network within a clock region, independent of the global clock tree.

Can drive the I/O logic and logic resources (CLBs, block RAM, etc.), and can also divide the input clock rate by an integer from 1 - 8.

Suitable for source-synchronous applications that require clock-domain crossing or serial-to-parallel conversion.

**Usage requirements**

Driven by SRCC and MRCC (in the same clock region), MRCC (in an adjacent clock region, using a BUFMR), MMCM clock outputs 0 - 3 (driving the HPC in the same region), MMCM clock outputs 0 - 3, and general interconnect.

Regional clock buffers are supported in every I/O column; each clock region has four BUFRs.

[]{#p180}

**Notes**

When it is used for divided clocks in non-source-synchronous I/O use cases, pay particular attention to timing and skew, because this is not its main purpose.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p180_img1.png>){width=31%}

#### 13.2.1.3 BUFIO {#ch13-s2-1-3}

##### BUFIO (I/O Clock Buffer) {.unnumbered .unlisted}

**Function**

A clock input/output buffer with a phase delay between input and output.

The main purpose of combining it with BUFIO is to support source-synchronous interfaces: in source-synchronous applications it drives the SelectIOs on the high-speed side and provides the clock-domain crossing function for the FPGA logic.

**Usage requirements**

Driven by MRCC (dedicated 1:1), SRCC (dedicated 1:1), MMCM.CLKOUT0 - MMCM.CLKOUT3, CLKFBOUT, and BUFMR (in the same clock region and the clock regions above and below).

Used to drive the sequential I/O resources within the same I/O bank; used when the interface lies within a single region.

**Notes**

For interfaces that need more logic / I/O than a single clock region / bank provides, a BUFMR must be used to extend the clock-domain crossing function.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p180_img2.png>){width=31%}

[]{#p181}

### 13.2.2 DELAY {#ch13-s2-2}

#### 13.2.2.1 IDELAYCTRL {#ch13-s2-2-1}

##### Principle {.unnumbered .unlisted}

Whenever an IDELAYE2 or ODELAYE2 primitive is instantiated, an IDELAYCTRL module must be instantiated as well. It continuously calibrates the individual delay taps (IDELAY/ODELAY) in its region to reduce the effects of process, voltage and temperature variations. Calibration uses the REFCLK supplied by the user.

##### Usage {.unnumbered .unlisted}

**Port connections**

**Reset input (RST)**: an active-high asynchronous reset pin. After configuration, once the REFCLK signal is stable, IDELAYCTRL must be reset; a minimum reset pulse width has to be met.

**Reference clock input (REFCLK)**: provides the time reference for IDELAYCTRL. It must be driven by a global or horizontal clock buffer (BUFG or BUFH) and must meet a frequency accuracy requirement.

**Ready output (RDY)**: indicates whether the IDELAY and ODELAY modules in the given region are calibrated. If REFCLK stays high or low for more than one clock period, the RDY signal is deasserted (low); the IDELAYCTRL module must then be reset.

##### Notes {.unnumbered .unlisted}

Ensure a correct reset sequence and a stable, accurate REFCLK signal.

Note how the IDELAYCTRL module behaves and is handled in different situations (for example when the RDY signal is not connected).

Primitive instantiation template:

```verilog
(* IODELAY_GROUP = <iodelay_group_name> *)
IDELAYCTRL IDELAYCTRL_inst (
      .RDY(RDY),
      .REFCLK(REFCLK),
      .RST(RST)
);
```

IODELAY_GROUP is the delay I/O group; grouping is only needed when a data interface spans several BANKs. IDELAYCTRL uses the reference clock REFCLK to calibrate the delay value of each IDELAY2 tap; usable REFCLK frequencies are 190Mhz~210Mhz or 290Mhz~310Mhz. The higher the clock frequency, the smaller the average tap delay, i.e. the finer the delay adjustment. With a 200Mhz reference clock, one tap is 78ps.

#### 13.2.2.2 IDELAY2 {#ch13-s2-2-2}

(sic: the Xilinx primitives are named IDELAYE2 and ODELAYE2; the headings here and in 13.2.2.3 write IDELAY2/ODELAY2.)

##### Principle {.unnumbered .unlisted}

Every I/O block contains a programmable delay primitive, IDELAYE2: a 31-tap, wraparound delay primitive with calibrated tap resolution. It can be connected to an ILOGICE2/ISERDESE2 or ILOGICE3/ISERDESE2 block, or accessed directly from the FPGA logic. The tap delay resolution is calibrated continuously using the IDELAYCTRL reference clock from the specified range.

##### Usage {.unnumbered .unlisted}

**Port connections**

**Data input**: comprises IDATAIN from the IOB and DATAIN from the FPGA logic; the delayed data is output on the DATAOUT port.

[]{#p182}

**Clock input**: in VARIABLE, VAR_LOAD or VAR_LOAD_PIPE mode a clock (C) must be connected; C can be inverted locally and must be supplied by a global or regional clock buffer.

**Other control ports**: for example REGRST resets the pipeline register, LD loads the module, CE enables the increment/decrement function, INC increments or decrements the tap delay, CINVCTRL dynamically inverts the clock polarity, CNTVALUEIN dynamically loads the tap value, CNTVALUEOUT reports the loaded tap value, and LDPIPEEN enables loading data into the pipeline register.

**Mode selection**

**Fixed delay mode (IDELAY_TYPE = FIXED)**: the delay is preset at configuration to the number of taps given by the IDELAY_VALUE attribute and cannot be changed after configuration; the IDELAYCTRL primitive must be instantiated.

**Variable delay mode (IDELAY_TYPE = VARIABLE)**: after configuration the delay can be changed with the control signals CE and INC; the IDELAYCTRL primitive must also be instantiated.

**Loadable variable delay mode (IDELAY_TYPE = VAR_LOAD)**: in addition to the functions of the variable delay mode, the tap value can be loaded from the FPGA logic via CNTVALUEIN; the IDELAY_VALUE attribute is then ignored.

##### Notes {.unnumbered .unlisted}

The control pins are used differently in the different modes and must be set correctly for the mode in use.

When operating with the IDELAY control pins, observe the related settings and restrictions, such as the operating requirements when the CINVCTRL pin switches the polarity.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p182_img1.png>){width=92%}

| Signal | Type | Width | Description |
|--------|-----|----|-------------------------|
| `C` | `input` | `1` | Clock input used in VARIABLE, VAR_LOAD or VAR_LOAD_PIPE mode |
| `REGEST` (sic: `REGRST`) | `input` | `1` | Resets the `pipeline` register; only valid in `VAR_LOAD_PIPE` mode |
| `LD` | `input` | `1` | In VARIABLE mode, loads the IDELAYE2 delay value; used together with LD, CD (sic: CE) and INC |
| `CE` | `input` | `1` | Enables delay increment or decrement |

[]{#p183}

| Signal | Type | Width | Description |
|--------|-----|----|-------------------------|
| `INC` | `input` | `1` | Increments or decrements the number of taps (tap) |
| `CINVCTRL` | `input` | `1` | Dynamically inverts the clock polarity |
| `CNTVALIUEIN` (sic: `CNTVALUEIN`) | `input` | `5` | Delay `tap` input |
| `IDATAIN` | `input` | `1` | Input from the port |
| `LDPIPEEN` | `input` | `1` | Enables loading data into the `pipeline` register |
| `DATAIN` | `input` | `1` | Internal logic data input |
| `DATAOUT` | `output` | `1` | Delayed data output |
| `CNTVALUEOUT` | `output` | `5` | Reports the current delay `tap` |

Primitive template:

```verilog
IDELAYE2 #(
    .CINVCTRL_SEL("FALSE"),
    .DELAY_SRC("IDATAIN"),
    .HIGH_PERFORMANCE_MODE("FALSE"),
    .IDELAY_TYPE("FIXED"),
    .IDELAY_VALUE(0),
    .PIPE_SEL("FALSE"),
    .REFCLK_FREQUENCY(200.0),
    .SIGNAL_PATTERN("DATA")
)
IDELAYE2_inst (
    .CNTVALUEOUT(CNTVALUEOUT),
    .DATAOUT(DATAOUT),
    .C(C),
    .CE(CE),
    .CINVCTRL(CINVCTRL),
    .CNTVALUEIN(CNTVALUEIN),
    .DATAIN(DATAIN),
    .IDATAIN(IDATAIN),
    .INC(INC),
    .LD(LD),
    .LDPIPEEN(LDPIPEEN),
    .REGRST(REGRST)
);
```

#### 13.2.2.3 ODELAY2 {#ch13-s2-2-3}

ODELAY2 works in the same way as IDELAY2; only the object of the delay changes from an input port to an output port. For more detail, refer to \<\<UG-472_Select io\>\> (sic: the SelectIO user guide is UG471) provided by XILINX.

[]{#p184}

### 13.2.3 DDR {#ch13-s2-3}

#### 13.2.3.1 IDDR {#ch13-s2-3-1}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p184_img1.png>){width=32%}

##### Principle {.unnumbered .unlisted}

The devices of the series have dedicated registers in the ILOGIC blocks for implementing input double-data-rate (DDR) registers. Several operating modes are supported for sampling and processing data on different clock edges.

##### Usage {.unnumbered .unlisted}

**Port connections**

**Data input (D)**: receives data from the IOB.

**Clock input (C)**: the clock input pin.

**Clock enable input (CE)**: controls the loading of data into the DDR flip-flops; when low, clock transitions are ignored; when high, new data is loaded.

**Data outputs (Q1 and Q2)**: the outputs of the IDDR register.

**Set / reset input (S/R)**: synchronous / asynchronous set / reset pin, active high; however, the IDDR primitive can only use either the set or the reset function at a time.

**Mode selection**

**OPPOSITE_EDGE mode**: the traditional input DDR solution; data is output through Q1 on the rising clock edge and through Q2 on the falling clock edge.

**SAME_EDGE mode**: data enters the FPGA logic on the same clock edge; similar to the Virtex - 6 architecture, it saves CLB and clock resources and improves performance.

**SAME_EDGE_PIPELINED mode**: similar to SAME_EDGE mode, but the data pair is not separated by one clock period; an additional clock latency is needed to remove the separation effect of SAME_EDGE mode.

##### Notes {.unnumbered .unlisted}

Note how data is sampled and output in the different modes, and the restrictions on the use of the set / reset pins.

When using the IDDR primitive, make sure the clock and data are configured correctly to meet the design requirements.

Primitive template

```verilog
IDDR #(
    .DDR_CLK_EDGE("OPPOSITE_EDGE"), // "OPPOSITE_EDGE", "SAME_EDGE"
                                    //    or "SAME_EDGE_PIPELINED"
    .INIT_Q1(1'b0), // Initial value of Q1: 1'b0 or 1'b1
    .INIT_Q2(1'b0), // Initial value of Q2: 1'b0 or 1'b1
    .SRTYPE("SYNC") // Set/Reset type: "SYNC" or "ASYNC"
```

[]{#p185}

```verilog
 ) IDDR_inst (
    .Q1(Q1), // 1-bit output for positive edge of clock
    .Q2(Q2), // 1-bit output for negative edge of clock
    .C(C),   // 1-bit clock input
    .CE(CE), // 1-bit clock enable input
    .D(D),   // 1-bit DDR data input
    .R(R),   // 1-bit reset
    .S(S)    // 1-bit set
 );
```

C: synchronous clock input;

D: 1-bit DDR data input;

Q1 and Q2: the SDR data output synchronously on the rising and falling edges of clock "C" respectively.

CE: clock enable signal;

S/R: set/reset signals; these two signals must not be driven high at the same time

The DDR_CLK_EDGE parameter selects one of the three capture modes of the IDDR: "OPPOSITE_EDGE", "SAME_EDGE" and "SAME_EDGE_PIPELINED".

The timing diagram of OPPOSITE_EDGE mode is shown in the figure below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p185_img1.png>){width=92%}

In OPPOSITE_EDGE mode, Q1 is output on the rising clock edge and Q2 on the falling clock edge.

The timing diagram of SAME_EDGE mode is shown in the figure below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p185_img2.png>){width=92%}

In SAME_EDGE_PIPELINED mode, Q1 and Q2 are output on the rising clock edge; although Q1 and Q2 are output in the same cycle, the whole output is delayed by one clock period. This mode is the one usually used with the IDDR.

[]{#p186}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p186_img1.png>){width=92%}

#### 13.2.3.2 ODDR {#ch13-s2-3-2}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p186_img2.png>){width=28%}

C: synchronous clock input;

Q: 1-bit DDR data output;

D1 and D2: the SDR data input synchronously on the rising and falling edges of clock "C" respectively.

CE: clock enable signal;

S/R: set/reset signals; these two signals must not be driven high at the same time.

The ODDR primitive template is as follows:

```verilog
ODDR #(
    .DDR_CLK_EDGE("OPPOSITE_EDGE"), // "OPPOSITE_EDGE" or "SAME_EDGE"
    .INIT(1'b0),    // Initial value of Q: 1'b0 or 1'b1
    .SRTYPE("SYNC") // Set/Reset type: "SYNC" or "ASYNC"
 ) ODDR_inst (
    .Q(Q),   // 1-bit DDR output
    .C(C),   // 1-bit clock input
    .CE(CE), // 1-bit clock enable input
    .D1(D1), // 1-bit data input (positive edge)
    .D2(D2), // 1-bit data input (negative edge)
    .R(R),   // 1-bit reset
    .S(S)    // 1-bit set
 );
```

The DDR_CLK_EDGE parameter selects one of the two output modes of the ODDR: "OPPOSITE_EDGE" and "SAME_EDGE".

The timing diagram of OPPOSITE_EDGE mode is shown in the figure below:

[]{#p187}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p187_img1.png>){width=92%}

In this mode, two inverted clocks are needed inside the FPGA to synchronise D1 and D2; this mode is rarely used. The timing diagram of SAME_EDGE mode is shown in the figure below:

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p187_img2.png>){width=92%}

In this mode, the data can be output to Q on the same clock edge; this mode is the one generally used.

## 13.3 Code Analysis {#ch13-s3}

### 13.3.1 MAC Layer Module {#ch13-s3-1}

From the earlier introduction to the Ethernet protocol frame we know that the MAC layer is the lowest layer of the whole communication protocol stack, so the code is written starting with the MAC layer. The MAC code mainly covers the GMII-to-RGMII conversion and the assembly of the data into packets. The differences between GMII and RGMII are not described further here; this interface is the communication interface between the FPGA and the PHY chip, and interested readers can study it on their own.

First, design the GMII_TO_RGMII module. This module converts between double-edge (DDR) data and single-edge (SDR) data. The GMII_TO_RGMII module mainly instantiates two modules, rgmii_rx (RGMII transmit) and rgmii_tx (RGMII receive) (sic: rgmii_rx is the RGMII receive module and rgmii_tx the RGMII transmit module). The block diagram of the gmii_to_rgmii module is as follows:

[]{#p188}

![Figure 13-1 GMII_TO_RGMII module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p188_img1.png>){#fig-13-1 width=86%}

The rgmii_rx module mainly calls the BUFG, BUFIO, IDDR, IDELAYCTRL and IDELAY2 primitives to convert the DDR data input on the RGMII interface into SDR data; the input rgmii_rx_ctl control signal is converted in a similar way. The signal conversion of the rgmii_rx module is shown in the figure below:

![Figure 13-2 Signal conversion in the rgmii_rx module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p188_img2.png>){#fig-13-2 width=92%}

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

[]{#p189}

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

[]{#p190}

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

![Figure 13-3 Signal conversion in the rgmii_tx module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p190_img1.png>){#fig-13-3 width=92%}

[]{#p191}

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

[]{#p192}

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

[]{#p193}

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

### 13.3.2 ARP Module {#ch13-s3-2}

Before designing the ARP module, first look at what the ARP protocol is and what it is for. The ARP protocol is briefly introduced below:

The basic function of the ARP protocol is to look up the MAC address of the destination device from its IP address, so that communication can proceed smoothly. In a network the MAC address identifies the network card; every network card needs, and has, exactly one MAC address. After the destination MAC address has been obtained, it is entered into the ARP cache table; this is called ARP mapping. For the next communication it can be taken directly from the ARP cache table instead of being obtained again through ARP. However, ARP cache tables usually have an expiry time, after which the address has to be obtained again through the ARP protocol.

ARP mapping means mapping IP addresses to MAC addresses; it is divided into static mapping and dynamic mapping.

Static mapping means creating an ARP table by hand that associates IP addresses with MAC addresses. After manual binding, the source host can look up the MAC address belonging to an IP address directly in the ARP table before communicating. This approach has limitations, however, because MAC addresses can change, for example:

A machine may have its NIC (network adapter) replaced, which gives it a new physical address;

In some local area networks the physical address of a computer changes every time it is powered on;

A mobile computer can move from one physical network to another, which changes its physical address.

To avoid these problems the ARP table must be maintained and updated regularly, which is troublesome and affects network performance.

Dynamic mapping means using a protocol to obtain the corresponding physical address. The word "dynamic" is used because the process is completed automatically, and the users of ordinary applications or the system administrators need not be concerned with it. Two protocols have been designed to implement dynamic mapping, ARP and RARP (Reverse Address Resolution Protocol), as shown in the figure below:

![Figure 13-4 Address resolution protocols: ARP and RARP](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p193_img1.png>){#fig-13-4 width=40%}

[]{#p194}

ARP maps an IP address to a physical address, and RARP maps a physical address to an IP address. RARP is used by systems without a disk drive (usually diskless workstations or X terminals); such applications are rare and are not discussed in this chapter.

The ARP protocol is divided into ARP requests and ARP replies. The message with which the source host queries the destination MAC address is called an ARP request; the message with which the destination host responds to the source host, containing its own MAC address, is called an ARP reply.

When a host needs to find the physical address of another host in the network, it can send an ARP request message. This message contains the MAC address and IP address of the sender and the IP address of the receiver. Because the sender does not know the physical address of the receiver, this query packet is broadcast at the network layer (sic: the ARP broadcast is a data-link-layer (Ethernet) broadcast), i.e. in an ARP request the receiver physical address sent is the broadcast address, written as 48'hff_ff_ff_ff_ff_ff. An ARP request is illustrated in the figure below:

![Figure 13-5 ARP request](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p194_img1.jpg>){#fig-13-5 width=80%}

In the figure above, host A starts an ARP request. Because the destination MAC address sent is the broadcast address, all hosts in the local network receive and process this ARP request message and then verify it, checking whether the receiver IP address is their own address. If it is, they return an ARP reply message; if not, they do not respond.

Only the host whose verification succeeds returns an ARP reply message; this reply message contains the IP address and the physical address of the receiver. An ARP reply is illustrated in the figure below:

![Figure 13-6 ARP reply](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p194_img2.jpg>){#fig-13-6 width=60%}

Host B uses the requester's physical address from the received ARP request message to send the reply directly to host A as a unicast. Host A extracts the destination MAC address from the received ARP reply message and enters the destination MAC address and destination IP address into its ARP cache table. When it communicates with host A again (sic: host B), it can take the address directly from the ARP cache table without starting a new ARP request. Note that the entries in the ARP cache table have an expiry time (usually 20 minutes); after it expires, a new ARP request has to be started to obtain the destination MAC address.

The ARP protocol is on the same layer as the IP protocol; that is, both the ARP transmission format and the IP-layer transmission are upper-layer protocols of MAC. The ARP packet format is as follows:

[]{#p195}

![Figure 13-7 ARP data frame format](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p195_img1.png>){#fig-13-7 width=92%}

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

[]{#p196}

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

[]{#p197}

```verilog
            src_mac_t <= {src_mac_t[39:0],gmii_rxd};
        else if(cnt >= 5'd14 && cnt < 5'd18)     //source IP address
            src_ip_t<= {src_ip_t[23:0],gmii_rxd};
        else if(cnt >= 5'd24 && cnt < 5'd28)     //target IP address
            des_ip_t <= {des_ip_t[23:0],gmii_rxd};
        else if(cnt == 5'd28) begin
            cnt <= 5'd0;
            if(des_ip_t == BOARD_IP) begin       //check the destination IP address and the opcode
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

[]{#p198}

### 13.3.3 UDP Module {#ch13-s3-3}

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

[]{#p199}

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

[]{#p200}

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

[]{#p201}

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

### 13.3.4 TOP Module {#ch13-s3-4}

The TOP level mainly instantiates the individual modules. The most important part is the generation of two IP cores: one is a PLL that generates a 200 MHz clock, which serves as the reference clock of the IDELAY module, and the other is an asynchronous FIFO, which handles the clock-domain crossing between the receive module and the transmit module.

The PLL module settings are shown in the figure below:

![Figure 13-8 PLL IP core settings](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p201_img1.png>){#fig-13-8 width=92%}

[]{#p202}

![Figure 13-9 Asynchronous FIFO IP core settings](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p202_img1.png>){#fig-13-9 width=92%}

Here the depth of the FIFO is set to 2048. The maximum length of one Ethernet frame sent or received by the UDP protocol stack is 1472 bytes, so 2048 is fully sufficient.

## 13.4 Protocol Stack Module Simulation {#ch13-s4}

Because the protocol stack consists of many modules, each module of the stack has to be simulated separately.

### 13.4.1 ARP Simulation and Verification {#ch13-s4-1}

Based on the introduction of the ARP module, the ARP simulation code is written by instantiating the top-level ARP module and driving its input signals with stimuli. Note that, to show the ARP receive and transmit code going from a request to a reply, the simulation code sets the IP address of the development board equal to the destination IP address.

The ARP simulation code is as follows:

```verilog
module TB_SIM_ARP();

//parameter  define
parameter  T = 8;                       //clock period is 8 ns
parameter  OP_CYCLE = 100;              //operation period

//development board MAC address 00-11-22-33-44-55
parameter  BOARD_MAC = 48'h00_11_22_33_44_55;
//actual development board IP address 192.168.1.10
//to get a reply back, the simulation sets the board address equal to the destination IP address
parameter  BOARD_IP  = {8'd192,8'd168,8'd1,8'd102};
```

[]{#p203}

```verilog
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
```

[]{#p204}

```verilog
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
```

[]{#p205}

```verilog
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

endmodule
```

The simulation waveforms of the ARP module are as follows:

[]{#p206}

![Figure 13-10 Data waveform of the ARP simulation module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p206_img1.png>){#fig-13-10 width=92%}

The overall simulation waveform shows that flow_cnt counts from 0 to 8, i.e. one complete ARP data transmission takes place.

![Figure 13-11 Simulation waveform of sending an ARP request](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p206_img2.png>){#fig-13-11 width=92%}

When flow_cnt equals 1, arp_tx_en (ARP transmit enable signal) is pulled high for one cycle while arp_tx_type (ARP transmit type) stays low, so ARP enters the send-request state.

![Figure 13-12 Simulation waveform of sending an ARP reply](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p206_img3.png>){#fig-13-12 width=92%}

When flow_cnt equals 5, arp_tx_en (ARP transmit enable signal) is pulled high for one cycle and arp_tx_type (ARP transmit type) is pulled high, so ARP enters the send-reply state.

[]{#p207}

![Figure 13-13 Simulation waveform of the transmit-done signal](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p207_img1.png>){#fig-13-13 width=92%}

When the transmission has finished, the tx_done signal is pulled high for one clock cycle, indicating that one complete ARP transmission sequence has been completed.

### 13.4.2 UDP Simulation and Verification {#ch13-s4-2}

Based on the introduction of the UDP module, we can write the UDP simulation code by instantiating the top-level UDP module and driving its input signals with stimuli. Note that, as in the ICMP simulation code (sic: this tutorial has no ICMP simulation; the ARP simulation above does the same), to simulate the receive path of the UDP protocol we need to set the IP address of the development board equal to the destination IP address.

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
```

[]{#p208}

```verilog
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
```

[]{#p209}

```verilog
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
```

[]{#p210}

```verilog
    .BOARD_MAC     (BOARD_MAC),      //parameter instantiation
    .BOARD_IP      (BOARD_IP ),
    .DES_MAC       (DES_MAC  ),
    .DES_IP        (DES_IP   )
    )
   u_udp(
    .rst_n         (sys_rst_n   ),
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

endmodule
```

The simulation waveforms of the UDP module are as follows:

![Figure 13-14 Data waveform of the UDP simulation module](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p210_img1.png>){#fig-13-14 width=92%}

The overall simulation waveform shows that flow_cnt counts from 0 to 8, i.e. two complete UDP data transmissions take place: the first sends 10 bytes and the second sends 30 bytes. When a transmission has finished, the tx_done signal is pulled high for one clock cycle to indicate that the transmission is complete.

[]{#p211}

## 13.5 Adding the Integrated Logic Analyzer {#ch13-s5}

1.  In the UDP protocol stack, the main way to check whether the data is correct is to capture the transmitted and received frames. One could add the logic-analyzer signals directly at the output ports, but the FPGA cannot capture double-edge (DDR) data, so the data can only be captured on the GMII signals. The Debug signals added are as follows:

    ![Figure 13-15 Debug of the UDP transmit and receive data](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p211_img1.png>){#fig-13-15 width=92%}

2.  After the Debug signals have been added, the current project is synthesized and the depth of the signals to be captured is set.

    ![Figure 13-16 Setting the depth of the Debug signals](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p211_img2.png>){#fig-13-16 width=92%}

3.  Check whether it has been written into the constraints file:

    ![Figure 13-17 Debug information written into the constraints file](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p211_img3.png>){#fig-13-17 width=92%}

[]{#p212}

The Debug signals are now added; the timing constraints can be added next.

## 13.6 Adding Timing Constraints {#ch13-s6}

1.  After synthesis completes, open the timing constraints: click the "Edit Timing Constraints" button and Vivado opens the "Timing Constraints" view. Click the "+" button in this view to add a clock constraint, as shown in the figure below:

    ![Figure 13-18 Adding the primary clock timing constraint](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p212_img1.png>){#fig-13-18 width=92%}

2.  After clicking "+", fill in the information of the clock to be constrained in the "Create Clock" dialog that pops up, as shown in the figure below:

    ![Figure 13-19 Constraining the primary clock](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p212_img2.png>){#fig-13-19 width=59%}

3.  After the primary clock has been constrained, the input RXC clock must be constrained in the same way as the primary clock. After clicking 2 in [Figure 13-19](#fig-13-19), the flow shown in [Figure 13-20](#fig-13-20) appears:

    []{#p213}

    ![Figure 13-20 Constraining the Ethernet input RXC clock](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p213_img1.png>){#fig-13-20 width=59%}

4.  After saving, check whether the clock constraints have been written into the constraints file, as shown in the figure below:

    ![Figure 13-21 Clock constraints written](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p213_img2.png>){#fig-13-21 width=92%}

The constraints file shows that the current clock constraints have been written into it. The next step is to constrain the pins.

## 13.7 Adding Pin Constraints {#ch13-s7}

The steps above added the timing constraints, but the pins to be used have not been constrained yet, so the pin constraints are added next.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 13-22 Opening the pin constraints](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p213_img3.png>){#fig-13-22 width=34%}

2.  Pin constraints, as shown in the figure below:

    []{#p214}

    ![Figure 13-23 Constraining the Ethernet pins](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p214_img1.png>){#fig-13-23 width=92%}

3.  After the pins have been assigned, save; after saving you can check whether the current pin constraints have been written into the constraints file, as shown in the figure below:

    ![Figure 13-24 Pin constraints written into the constraints file](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p214_img2.png>){#fig-13-24 width=83%}

## 13.8 On-board Verification {#ch13-s8}

After the whole FPGA project has been constrained, the Bit file can be generated for on-board verification. After the Bit file has been generated, check whether there are any timing errors; this design has no timing errors, as shown in the figure below:

[]{#p215}

![Figure 13-25 Timing results](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p215_img1.png>){#fig-13-25 width=92%}

### 13.8.1 Hardware Connection and Changing the IP Address {#ch13-s8-1}

#### Hardware connection {.unnumbered .unlisted}

Connect one end of the network cable to the PL Ethernet port of the FPGA development board and the other end to the host PC. After connecting, power on the development board. The connection is shown in the figure below:

![Figure 13-26 Development board connection](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p215_img2.jpg>){#fig-13-26 width=92%}

After the FPGA has been powered on, you can check the speed negotiated between the RTL8211 PHY chip and the PC. Taking Windows 11 as an example, the check is done as follows:

1.  Type "Control Panel" in the Start menu and click it to open the Control Panel.

    []{#p216}

    ![Figure 13-27 Finding the Control Panel](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p216_img1.jpg>){#fig-13-27 width=57%}

2.  Click "Network and Internet".

    ![Figure 13-28 Clicking Network](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p216_img2.png>){#fig-13-28 width=60%}

3.  Click "Network and Sharing Center".

    ![Figure 13-29 Clicking Network and Sharing Center](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p216_img3.png>){#fig-13-29 width=78%}

4.  Click "Change adapter settings".

    []{#p217}

    ![Figure 13-30 Clicking Change adapter settings](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p217_img1.png>){#fig-13-30 width=86%}

5.  Double-click the detected network adapter to open its options, as shown in the figure below:

    ![Figure 13-31 Clicking Ethernet](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p217_img2.png>){#fig-13-31 width=79%}

6.  As shown in the red box in the figure below, the negotiated speed is 1 Gbps.

    ![Figure 13-32 Ethernet negotiated speed](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p217_img3.png>){#fig-13-32 width=48%}

7.  Change the PC's IP address according to the IP address used in the design: the destination IP written in the code is 192.168.1.102, so the host PC's IP must be changed to 192.168.1.102. Click "Properties" in the figure below to change it.

    []{#p218}

    ![Figure 13-33 Clicking Properties](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p218_img1.png>){#fig-13-33 width=44%}

8.  Double-click "Internet Protocol Version 4".

    ![Figure 13-34 Double-clicking Internet Protocol Version 4](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p218_img2.png>){#fig-13-34 width=48%}

9.  Change the IP address; the subnet mask can stay at its default.

    []{#p219}

    ![Figure 13-35 Changing the IP](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p219_img1.png>){#fig-13-35 width=45%}

### 13.8.2 ICMP Verification {#ch13-s8-2}

1.  After the bit file has been downloaded, open "Start" and search for CMD to open the Control Panel (sic: this opens the Command Prompt), as shown in the figure below:

    ![Figure 13-36 Searching for CMD](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p219_img2.png>){#fig-13-36 width=59%}

2.  Open CMD and run the ping command: enter the command "ping 192.168.1.10". If the information shown in the figure below is printed, the PC has pinged the development board successfully.

    []{#p220}

    ![Figure 13-37 Output of the ping command](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p220_img1.png>){#fig-13-37 width=88%}

    The figure above shows that the development board replies normally: the PC pinged the development board successfully.

3.  In addition, before sending the pin (sic: ping) command you can open the ILA and observe whether the data received by the FPGA matches the ICMP protocol format. The data in the ILA is as follows:

    ![Figure 13-38 ILA GMII receive data](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p220_img2.png>){#fig-13-38 width=92%}

    The figure above shows that when the PC runs the ping command, the FPGA development board receives a message that matches the MAC-layer receive data format; the part marked with a red box in [Figure 13-38](#fig-13-38) shows that this is an ICMP request message.

    ![Figure 13-39 ILA GMII receive data (sic: the capture shows the GMII transmit data, gmii_txd)](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p220_img3.png>){#fig-13-39 width=92%}

    The figure above shows that when the PC runs the ping command, after receiving the message the FPGA development board replies with a message that matches the MAC-layer transmit data format; the part marked with a red box in [Figure 13-39](#fig-13-39) shows that this is an ICMP reply message.

[]{#p221}

![Figure 13-40 Wireshark Ethernet capture window](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p221_img1.png>){#fig-13-40 width=92%}

The figure above shows that packets sent over Ethernet by other applications have already been captured, but they are not packets sent by the development board. Now send the "ping 192.168.1.10" command again in the PC's Command Prompt window, and the data captured by Wireshark can be seen, as shown in the figure below.

![Figure 13-41 Data captured in Wireshark](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p221_img2.png>){#fig-13-41 width=92%}

In the figure above, row 23 is the ICMP request packet sent by the host PC, and row 24 is the ICMP reply packet returned by the development board. Click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

![Figure 13-42 Detailed data captured by Wireshark](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p221_img3.png>){#fig-13-42 width=87%}

The figure above shows that the protocol is ICMP, the source IP address (the development board's IP address) is 192.168.1.10 and the destination IP address (the PC's IP address) is 192.168.1.102 (sic: [Figure 13-42](#fig-13-42) shows frame 23, the PC's request, with source 192.168.1.102 and destination 192.168.1.10). The lower red box in the figure above is the hexadecimal data sent by the development board (without the preamble, SFD and CRC value); the ICMP user data corresponds to the ASIC (sic: ASCII) characters "abcdefghijklmn opqrstuvwabcdefg hi".

[]{#p222}

### 13.8.3 UDP Loopback Verification {#ch13-s8-3}

Next, let us look at the UDP loopback test. Open the network debug assistant, select UDP as the protocol type, select the IP address of the local connection as the local host address (here 192.168.1.102), and enter 1234 as the local host port. When the settings are done, click the "Open" button. The settings window is shown in the figure below:

![Figure 13-43 Network debug assistant settings](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p222_img1.png>){#fig-13-43 width=92%}

After these settings, enter "HELLO RK-ZYNQ7100-F!" in the network debug assistant and send it as ASCII; the FPGA returns the same characters. The result is shown in the figure below:

![Figure 13-44 Loopback result in the network assistant](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p222_img2.png>){#fig-13-44 width=92%}

[]{#p223}

Next, capture the packets of the Ethernet port with Wireshark; the window is shown in the figure below:

![Figure 13-45 Wireshark capture result](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p223_img1.png>){#fig-13-45 width=86%}

In the figure above, row 11 is the ARP request packet sent by the host PC, row 12 is the ARP reply packet returned by the development board, row 17 is the UDP packet sent by the host PC, and row 18 is the UDP packet returned by the development board. Double-click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

![Figure 13-46 Detailed data captured by Wireshark](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p223_img2.png>){#fig-13-46 width=92%}

The figure above shows that the source IP address (the PC's IP address) is 192.168.1.102 and the destination IP address (the development board's IP address) is 192.168.1.10 (sic: these addresses belong to the PC's UDP packet, not to the packet returned by the board), and that both the source and destination port numbers are 1234. The UDP user data corresponds to the ASIC (sic: ASCII) characters "HELLO RK-ZYNQ7100-F!".

[]{#p224}

# Chapter 14. 10G Ethernet Loopback Test {#ch14}

Here we ported the Ethernet protocol stack written by the GitHub expert alexforencich. Interested readers can refer to [GitHub - alexforencich/verilog-ethernet: Verilog Ethernet components for FPGA implementation](https://github.com/alexforencich/verilog-ethernet). For a detailed explanation of the code, see this blogger's follow-up videos on Bilibili: [Open-source FPGA implementation of a Gigabit/10-Gigabit UDP protocol stack (study notes) \_ Bilibili](https://www.bilibili.com/video/BV1jvDYYdE8n/?vd_source=530746d6e492485ddb387a55a90c98ba) (Bilibili, Chinese).

## 14.1 On-board Verification {#ch14-s1}

The author's setup uses a Thunderbolt dock connected to the computer through the Thunderbolt port. To use this setup, the reader's laptop must have a built-in Thunderbolt port and a Thunderbolt dock is needed; without a Thunderbolt port, the PCIe slot of a desktop host has to be used instead. The 10G network card used here is the Intel X520-DA.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p224_img1.jpg>){width=92%}

After plugging in the network card, our X520 device can be found:

[]{#p225}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p225_img1.png>){width=82%}

However, the program has not been downloaded yet, so no plugged-in cable is detected.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p225_img2.png>){width=92%}

Before downloading the program, set the IP address as follows, using the same method as for setting the IP address earlier.

[]{#p226}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p226_img1.png>){width=92%}

After the program has been downloaded, the device is shown as connected.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p226_img2.png>){width=85%}

Open the network debug assistant, select the host address and port number, open the port, then select the device IP address and port as shown in the figure, and send "HELLO RIGUKE!" in a loop to verify that the loopback works.

[]{#p227}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p227_img1.png>){width=92%}

Verify the ARP function in cmd: the dynamic MAC address has been bound.

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p227_img2.png>){width=21%}

![](<FPGA Development Guide based on RK-ZYNQ7100-F.assets/p227_img3.png>){width=80%}
