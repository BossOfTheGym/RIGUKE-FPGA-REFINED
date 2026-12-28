---
title: "RK-XCKU5P Development Tutorial"
lang: en
---

```{=typst}
// captions carry their own numbers
#set figure(numbering: none)
```

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description                                                                                  |
|------------|--------------|------------------------------------------------------------|
| V0.1    | 2026.01.18 | Initial release                                                                              |
| V0.2    | 2026.06.17 | Changed the UART baud rate in the 4K daughter card experiment and added the MicroBlaze (MB) flash-programming tutorial |

[]{#p3}

*Original pages 3 to 5 contained the table of contents. It is replaced by the generated Contents at the start of this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

[]{#p6}

# Chapter 1. LED Running Light Experiment {#ch1}

The LED running light experiment introduces the basic flow of developing an FPGA with the Vivado software: device selection and settings, code writing, compilation, pin assignment, downloading, programming the FLASH, erasing, and so on. It also checks whether the LEDs on the board work properly.

In this example, the on-board LEDs are made to produce a running-light effect: once every second one LED on the development board toggles, giving an on, off, on, off control pattern. Once you can control an LED, the other peripherals will gradually become easy to learn as well.

## 1.1 Experiment Objective {#ch1-s1}

The RK KU5P development board has 4 LEDs soldered on it. The goal of this experiment is to control the 4 on-board LEDs so that they turn on and off at an interval of 1 s.

## 1.2 LED Hardware Circuit {#ch1-s2}

The schematic of the LED circuit on the RK KU5P development board is shown in [Figure 1-1](#fig-1-1):

![Figure 1-1 RK KU5P LED circuit diagram](<RK_KU5P.assets/p6_img1.png>){#fig-1-1 width=54%}

[]{#p7}

As [Figure 1-1](#fig-1-1) shows, the cathodes of the 4 LEDs are connected through 240 Ω resistors to the collectors of NPN transistors. The 240 Ω resistor limits the current, preventing excessive current from burning out the LED when the transistor conducts. The anodes of all 4 LEDs are connected to VCC 3.3 V, and an IO pin of the KU5P is connected to the base of the NPN transistor. The transistor conducts when the base level is high; that is, when the KU5P IO pin outputs a high level "1", the LED lights up, and conversely, when the KU5P IO pin outputs a low level "0", the LED goes out.

## 1.3 Creating a New Project {#ch1-s3}

The development tool used in the board tutorials is Vivado, version 2023.1. A brand-new project can be created with the Vivado development tool. The procedure for creating a new project is as follows:

1.  Double-click the Vivado icon on the desktop to open Vivado. The Vivado start page is shown in the figure below. Click "Create Project" to create a new project.

    ![Figure 1-2 Vivado start page](<RK_KU5P.assets/p7_img1.png>){#fig-1-2 width=92%}

2.  The window shown below appears. Simply click "Next", as shown below:

    ![Figure 1-3 New project wizard](<RK_KU5P.assets/p7_img2.png>){#fig-1-3 width=92%}

3.  Next, enter the project name and path. The name should reflect the function the project implements. This project implements []{#p8}lighting LEDs, so the project is named "led". The project path is the 01\_LED/Project folder mentioned earlier in the project management section; uncheck the "Create project subdirectory" option. Note that the project path must not contain Chinese characters, spaces or other special symbols. Use English letters, digits and underscores wherever possible, otherwise project creation will fail.

    ![Figure 1-4 Entering the project name and path](<RK_KU5P.assets/p8_img1.png>){#fig-1-4 width=92%}

4.  Continue by clicking the "Next" button. Next comes the choice of project type; select "RTL Project", as shown below:

    ![Figure 1-5 Project type and selection](<RK_KU5P.assets/p8_img2.png>){#fig-1-5 width=92%}

    RTL Project is the type chosen for the normal design flow and is the commonly used type. The other design types are generally not used and are not covered in this tutorial. The options below RTL Project mean the following:

    a.  "Do not specify sources at this time": sets whether design files are added during the project-creation wizard. If it is checked, no design files are created or added now and they must be added later; since design files are needed later, leave this option unchecked.

    b.  "Project is an extensible Vitis platform": whether the created project needs to extend the Vitis development platform. Experiments such as lighting LEDs do not need the Vitis platform, so this option does not need to be checked either.

5.  After selecting "RTL Project", click "Next" to enter the page for adding source files. Note that if "Do not specify sources at this time" under "RTL Project" in [Figure 1-5](#fig-1-5) is checked, the add-sources page will not appear. No file needs to be created on this page; just click "Next"

    []{#p9}

    ![Figure 1-6 Adding source files](<RK_KU5P.assets/p9_img1.png>){#fig-1-6 width=90%}

6.  After clicking Next in [Figure 1-6](#fig-1-6), a window for adding constraints pops up. Since no code has been designed yet, simply click "Next" here as well.

    ![Figure 1-7 Adding constraint files](<RK_KU5P.assets/p9_img2.png>){#fig-1-7 width=89%}

7.  Next, select the chip model of the development board. You can enter the full chip model directly in the search box; enter "**xcku5p-ffvb676-2-i**" directly, and the search looks as shown below:

    []{#p10}

    ![Figure 1-8 Selecting the chip model of the KU5P development board](<RK_KU5P.assets/p10_img1.png>){#fig-1-8 width=92%}

    After the full chip model is entered in the search box, a single matching model appears in the "Part" column; click the chip model in the "Part" column to select it. Of course, users can also select by the chip's series, package, speed grade, industrial/commercial grade and other information.

8.  Once the chip model is selected, click "Next" to go to the settings of the next page, as shown below:

    ![Figure 1-9 Project summary page](<RK_KU5P.assets/p10_img2.png>){#fig-1-9 width=92%}

    The project summary page lists all the settings made in the previous steps for the user to check; choosing a different chip model changes the model listed on the summary page. Simply click the "Finish" button to complete the creation of the project. After the project is created, you enter the main Vivado project interface, as shown below:

    []{#p11}

    ![Figure 1-10 Vivado main project interface](<RK_KU5P.assets/p11_img1.jpg>){#fig-1-10 width=92%}

9.  Create a new Source file. A source file can be created by clicking anywhere in the red-framed area shown below.

    ![Figure 1-11 Creating a new Source](<RK_KU5P.assets/p11_img2.png>){#fig-1-11 width=92%}

10. After clicking the red frame in [Figure 1-11](#fig-1-11), the following window pops up. To create a Verilog file, click item 2 in the figure below. **(Note: if simulation is needed, click item 3 in the figure below.)** Then click Next.

    ![Figure 1-12 Selecting the type of new file](<RK_KU5P.assets/p11_img3.png>){#fig-1-12 width=92%}

11. []{#p12}After clicking Next, the following picture appears. To create a Verilog file, click item 1 in the figure below directly.

    ![Figure 1-13 Creating a new Verilog file](<RK_KU5P.assets/p12_img1.png>){#fig-1-13 width=84%}

12. In the window that pops up, enter the name of the Verilog file, choose the save location, and click OK.

    ![Figure 1-14 Name and save location of the Verilog file](<RK_KU5P.assets/p12_img2.png>){#fig-1-14 width=85%}

13. In the window shown below, simply click OK to finish creating the Verilog file.

    ![Figure 1-15 Finishing project creation](<RK_KU5P.assets/p12_img3.png>){#fig-1-15 width=63%}

    []{#p13}

    After clicking OK, the Source window looks as shown below, which means the current Verilog file has been created.

    ![Figure 1-16 Source window after the file has been created](<RK_KU5P.assets/p13_img1.png>){#fig-1-16 width=83%}

At this point, a Vivado project containing a Verilog file named LED\_TOP has been created.

## 1.4 LED Driver Design {#ch1-s4}

As described above, to achieve a running-light effect the LEDs must be driven, so an LED driver is written first, while the control of the running light is placed at the TOP level.

1.  The experiment objective states that the LED state is toggled every 1 s, so a counter with a 1 s interval must be generated first. The clock of the KU5P is 200 MHz, so to generate a 1 s counter it must count to 199999999, and each time this time is reached the LED is simply toggled once. The Verilog implementation is as follows:

    ```verilog
    module led_driver
    #(
        parameter       P_OSC_CLK   =   32'd200_000_000 //PLL output frequency
    )
    (
        input           wire           i_clk       ,   //PLL clock
        input           wire           i_rst       ,

        input           wire          i_frame_en  ,   //Enable the current LED driver, 1 pulse

        output          wire            o_led
    );

    reg     [31:0]      led_1s_cnt          ;
    reg                 ri_frame_en = 1'b0  ;
    reg                 ro_led               ;

    assign  o_led = ro_led;
    ```

    []{#p14}

    ```verilog
    always @(posedge i_clk) begin
        ri_frame_en <= i_frame_en;
    end

    always @(posedge i_clk or posedge i_rst) begin
        if (i_rst)
            led_1s_cnt <= 32'd0;
        else if (led_1s_cnt == P_OSC_CLK - 1'd1)
            led_1s_cnt <= 32'd0;
        else if(ri_frame_en || led_1s_cnt)
            led_1s_cnt <= led_1s_cnt + 1'd1;
        else
            led_1s_cnt <= led_1s_cnt;
    end

    always @(posedge i_clk or posedge i_rst) begin
        if (i_rst)
            ro_led <= 1'b0;
        else if (led_1s_cnt == P_OSC_CLK - 'd2)
            ro_led <= 1'b0;
        else if (ri_frame_en)
            ro_led <= 1'b1;
        else
            ro_led <= ro_led;
    end
    endmodule
    ```

    The above implements a low-level LED driver. After the upper level outputs an en signal, the LED starts to light, and after being lit for 1 s the LED goes out, which makes it possible to implement a running-light effect.

2.  The first step above only implements the low-level LED driver, not yet the running-light effect. The running-light effect is implemented in the layer above the driver. The code is as follows:

    ```verilog
    module xcku5p_led_top
    (
        input       wire            i_sys_clk_p ,
        input       wire            i_sys_clk_n ,
        input       wire            i_sys_rst_n ,
        (* mark_debug = "true" *)
        output      wire    [3:0]   o_led
    );

    localparam  P_OSC_CLK   =   32'd200_000_000;
    ```

    []{#p15}

    ```verilog
    wire    sys_clk ;
    wire    sys_rst ;

    reg     [31:0]      led_1s_cnt          ;
    reg                 frame_flag          ;
    reg     [ 7:0]      frame_cnt           ;

    (* mark_debug = "true" *)
    reg     [3:0]       flow_led_en         ;

    assign  sys_rst =~i_sys_rst_n;

    IBUFDS IBUFDS_U0
    (
        .O  (sys_clk    ),  // Buffer output
        .I  (i_sys_clk_p),  // Diff_p buffer input (connect directly to top-level port)
        .IB (i_sys_clk_n) // Diff_n buffer input (connect directly to top-level port)
    );

    always @(posedge sys_clk or posedge sys_rst) begin
        if (sys_rst)
            led_1s_cnt <= 32'd0;
        else if (led_1s_cnt == P_OSC_CLK - 'd3)
            led_1s_cnt <= 32'd0;
        else
            led_1s_cnt <= led_1s_cnt + 1'd1;
    end

    always @(posedge sys_clk or posedge sys_rst) begin
        if (sys_rst)
            frame_flag <= 1'b0;
        else if (led_1s_cnt == P_OSC_CLK - 'd3)
            frame_flag <= 1'b1;
        else
            frame_flag <= 1'b0;
    end

    always @(posedge sys_clk or posedge sys_rst) begin
        if (sys_rst)
            frame_cnt <= 8'd0;
    ```

    []{#p16}

    ```verilog
        else if (frame_flag && frame_cnt == 8'd3)
            frame_cnt <= 8'd0;
        else if (frame_flag)
            frame_cnt <= frame_cnt + 1'd1;
        else
            frame_cnt <= frame_cnt;
    end

    always @(posedge sys_clk or posedge sys_rst) begin
        if (sys_rst)
            flow_led_en <= 1'b0;
        else if (frame_flag)
            begin
                case (frame_cnt)
                    0: flow_led_en <= 4'b0001;
                    1: flow_led_en <= 4'b0010;
                    2: flow_led_en <= 4'b0100;
                    3: flow_led_en <= 4'b1000;
                    default: flow_led_en <= 4'b0000;
                endcase
            end
        else
            flow_led_en <= 4'b0000;
    end

    led_driver
    #(
        .P_OSC_CLK      (P_OSC_CLK)
    )led_driver_u0
    (
        .i_clk          (sys_clk        ),   //PLL clock
        .i_rst          (sys_rst        ),

        .i_frame_en     (flow_led_en[0] ),   //Enable the current LED driver, 1 pulse

        .o_led          (o_led[0]       )
    );

    led_driver
    #(
        .P_OSC_CLK      (P_OSC_CLK)
    )led_driver_u1
    ```

    []{#p17}

    ```verilog
    (
        .i_clk          (sys_clk        ),   //PLL clock
        .i_rst          (sys_rst        ),

        .i_frame_en     (flow_led_en[1] ),   //Enable the current LED driver, 1 pulse

        .o_led          (o_led[1]       )
    );

    led_driver
    #(
        .P_OSC_CLK      (P_OSC_CLK)
    )led_driver_u2
    (
        .i_clk          (sys_clk        ),   //PLL clock
        .i_rst          (sys_rst        ),

        .i_frame_en     (flow_led_en[2] ),   //Enable the current LED driver, 1 pulse

        .o_led          (o_led[2]       )
    );

    led_driver
    #(
        .P_OSC_CLK      (P_OSC_CLK)
    )led_driver_u3
    (
        .i_clk          (sys_clk        ),   //PLL clock
        .i_rst          (sys_rst        ),

        .i_frame_en     (flow_led_en[3] ),   //Enable the current LED driver, 1 pulse

        .o_led          (o_led[3]       )
    );
    ```

    The top level above uses the EN signal to control the 4 low-level LED driver modules; the EN signal controls the blinking of each module, which achieves the running-light effect of the 4 LEDs.

## 1.5 Simulation of the LED Running Light {#ch1-s5}

After the driver code is written, the whole project needs to be simulated, so as to make it as likely as possible that the function works on the board. The whole module therefore needs to be simulated. Building the simulation environment is very simple: it is enough to give the whole module a clock signal.

[]{#p18}

Note that because the on-board crystal oscillator provides a 200M clock, counting simulated time with a 200M clock would take extremely long, so the parameter needs to be changed to 20 to speed up the simulation.

![Figure 1-17 Modifying the simulation time](<RK_KU5P.assets/p18_img1.png>){#fig-1-17 width=92%}

After the simulation ends, the 20 needs to be changed back to 200M.

1.  Create a new simulation file, as shown below:

    ![Figure 1-18 Creating a new simulation file](<RK_KU5P.assets/p18_img2.png>){#fig-1-18 width=92%}

    ![Figure 1-19 Saving the simulation file and the simulation file path](<RK_KU5P.assets/p18_img3.png>){#fig-1-19 width=92%}

2.  []{#p19}Write the simulation file. It is enough to give the whole system a clock; the simulation code is written as shown below:

    ```verilog
    module SIM_TB_LED();

    reg sys_clk_p   ;
    reg sys_clk_n   ;
    reg sys_rst     ;

    /* Initialize system clock and reset */
    initial begin
        sys_clk_p = 1'b0;
        sys_clk_n = 1'b1;
        sys_rst   = 1'b0;
        #100
        sys_rst   = 1'b1;
    end

    /* Generate the 200M clock */
    always begin
        sys_clk_p = 1'b0;
        sys_clk_n = 1'b1;
        #2.5;
        sys_clk_p = 1'b1;
        sys_clk_n = 1'b0;
        #2.5;
    end

    xcku5p_led_top xcku5p_led_top_u0
    (
        .i_sys_clk_p    (sys_clk_p  ),
        .i_sys_clk_n    (sys_clk_n  ),
        .i_sys_rst      (sys_rst    ),
        .o_led          ()
    );

    endmodule
    ```

    The code above simply generates a 200M clock and a reset signal and feeds them into the LED module.

3.  After the simulation code has been written, the simulation can be started, as shown below:

    []{#p20}

    ![Figure 1-20 Starting the simulation](<RK_KU5P.assets/p20_img1.png>){#fig-1-20 width=92%}

    Click the button in [Figure 1-20](#fig-1-20), then select the first option to run a behavioral simulation, as shown below:

    ![Figure 1-21 Running a behavioral simulation](<RK_KU5P.assets/p20_img2.png>){#fig-1-21 width=92%}

    ![Figure 1-22 LED output states](<RK_KU5P.assets/p20_img3.png>){#fig-1-22 width=92%}

    [Figure 1-22](#fig-1-22) shows that each LED goes out after being lit for 1 s, forming a running-light effect.

## 1.6 Synthesis and Pin Assignment {#ch1-s6}

1.  After the code is written, synthesis is normally run to check the code for errors. To synthesize, click the button in the red frame in the figure below and wait for Vivado to finish synthesis.

    []{#p21}

    ![Figure 1-23 Waiting for synthesis](<RK_KU5P.assets/p21_img1.jpg>){#fig-1-23 width=92%}

    After synthesis passes, the following window appears; click the red-framed item.

    ![Figure 1-24 Synthesis completed](<RK_KU5P.assets/p21_img2.png>){#fig-1-24 width=45%}

    After synthesis completes, first click item 1 in the figure below, then item 2.

    ![Figure 1-25 Synthesis completed](<RK_KU5P.assets/p21_img3.jpg>){#fig-1-25 width=92%}

    After clicking item 2 in the figure above, select I/O Planning in the box at the upper right of the window that pops up to assign the pins, as shown in the figure below.

    []{#p22}

    ![Figure 1-26 Assigning pins](<RK_KU5P.assets/p22_img1.jpg>){#fig-1-26 width=92%}

    Then, as shown in the figure below, constrain the FPGA pins at item 1 and the I/O standard at item 2. The LED pins are **H9, J9, G11, H11**, with the I/O standard **LVCMOS33** (the original text writes "LVCOMS 33"); the reset key pin is **K9**, with the I/O standard **LVCMOS33**; the system oscillator is a differential oscillator, so only the P side needs to be bound, pin **T24**, with the I/O standard **DIFF\_SSTL12**. After the assignment is done, simply save.

2.  After the pins are assigned, one more step is needed: constraints for compressing the Bin file and speeding up configuration, so that the FPGA can start quickly once the design is programmed into Flash. After assigning the pins there is no need to leave this window; click the item shown in the figure below to configure.

    ![Figure 1-27 Bin compression configuration](<RK_KU5P.assets/p22_img2.png>){#fig-1-27 width=92%}

    []{#p23}

    ![Figure 1-28 Enabling Bin file compression](<RK_KU5P.assets/p23_img1.png>){#fig-1-28 width=92%}

    ![Figure 1-29 Configuring the SPI read speed](<RK_KU5P.assets/p23_img2.png>){#fig-1-29 width=92%}

    After the two settings above are made, the configuration can be saved. This adds two more constraints to the constraint file, which let the FPGA read the bitstream out of the flash quickly. The constraints are as follows:

    []{#p24}

    ![Figure 1-30 Pin constraints and compressed-Bin constraints](<RK_KU5P.assets/p24_img1.png>){#fig-1-30 width=92%}

## 1.7 Timing Constraints {#ch1-s7}

After synthesis is complete, open the timing constraints button. After clicking the "Edit Timing Constraints" button, Vivado opens the "Timing Constraints" window; click the "+" button in this window to add a clock constraint, as shown in the figure below:

![Figure 1-31 Creating the primary clock constraint](<RK_KU5P.assets/p24_img2.jpg>){#fig-1-31 width=92%}

After clicking "+", fill in the information of the clock to be constrained in the "Create Clock" window that pops up, as shown in the figure below:

![Figure 1-32 Constraining the primary clock](<RK_KU5P.assets/p24_img3.png>){#fig-1-32 width=92%}

[]{#p25}

After filling in the constraint and saving it, the following constraint is seen in the constraint file, as shown in the figure below:

![Figure 1-33 Primary clock constraint completed](<RK_KU5P.assets/p25_img1.png>){#fig-1-33 width=92%}

## 1.8 Using the Online Logic Analyzer {#ch1-s8}

Although the code above has been simulated and meets the design requirements, all kinds of uncertainties appear on the actual board, so a logic analyzer is needed to capture and analyze the internal signals of the FPGA. Traditional board-level FPGA debugging connects an external logic analyzer to the control pins of the FPGA, brings the internal signals out to IO pins, and debugs at board level. The drawback of this approach is that it requires a logic analyzer, which is usually expensive, and when dozens of signals have to be tested, using an external logic analyzer becomes rather cumbersome. The online logic analyzer overcomes all of these drawbacks: it borrows the concept and most of the functions of the traditional logic analyzer and uses the logic resources inside the FPGA to embed these functions in the FPGA design. The block diagram of how the online logic analyzer is applied is shown below:

![Figure 1-34 Working principle of the FPGA internal logic analyzer](<RK_KU5P.assets/p25_img2.png>){#fig-1-34 width=66%}

Here the Design Under Test (DUT) is the user logic, and it and the on-chip online logic analyzer are both located in the FPGA. The online logic analyzer collects the signals to be observed through one or more probes, then passes the captured data through the on-chip JTAG hard-core component to the downloader, and on to Vivado for the user to view. Vivado can also send control information in reverse to the online logic analyzer in the FPGA along the same data path. It can be seen that the online logic analyzer does not need the signals under test to be brought out to I/O, nor PCB traces or test points, and certainly no external logic analyzer; the online logic analyzer can be added to the design directly in Vivado. However, the online logic analyzer occupies a certain amount of internal logic resources, such as block RAM, look-up tables and flip-flops.

The above has introduced the basic principle of the online logic analyzer. Next, two ways of using the online logic analyzer are implemented on the Xilinx platform.

### 1.8.1 Instantiating Debug Probes in HDL {#ch1-s8-1}

1.  The "HDL instantiation of debug probes" flow requires instantiating the ILA IP core in the HDL source code. Click the "IP Catalog" button in the "Flow Navigator" window, as shown in the figure below:

    []{#p26}

    ![Figure 1-35 The "IP Catalog" button](<RK_KU5P.assets/p26_img1.png>){#fig-1-35 width=40%}

2.  The "IP Catalog" window is now open; enter "ILA" in the search bar, as shown in the figure below:

    ![Figure 1-36 Searching for the ila IP](<RK_KU5P.assets/p26_img2.png>){#fig-1-36 width=92%}

3.  Double-click "ILA (Integrated Logic Analyzer)" and the configuration page of the "ILA IP" core pops up. The default configuration page of the ILA IP core is shown in the figure below:

    ![Figure 1-37 Default window of the ila IP](<RK_KU5P.assets/p26_img3.png>){#fig-1-37 width=92%}

4.  This experiment mainly captures the counter signal and the LED pin signal, so 2 probes can be designed, with widths set to 31 bits and 2 bits respectively, as follows:

    []{#p27}

    ![Figure 1-38 Probe and sample depth settings](<RK_KU5P.assets/p27_img1.png>){#fig-1-38 width=92%}

    ![Figure 1-39 Probe widths](<RK_KU5P.assets/p27_img2.png>){#fig-1-39 width=92%}

    Leave the other settings at their defaults and generate the IP directly.

    ![Figure 1-40 IP generated successfully](<RK_KU5P.assets/p27_img3.png>){#fig-1-40 width=85%}

5.  Instantiate the generated IP in the project file by copying the instantiation template provided with the Xilinx IP.

    []{#p28}

    ![Figure 1-41 Locating the IP core](<RK_KU5P.assets/p28_img1.png>){#fig-1-41 width=86%}

    Then open the instantiation template of the ILA IP, as shown in the figure below:

    ![Figure 1-42 Opening the instantiation template](<RK_KU5P.assets/p28_img2.png>){#fig-1-42 width=81%}

    Double-click to open the instantiation template in [Figure 1-42](#fig-1-42); the instantiation template provided by Xilinx can be seen as follows:

    ![Figure 1-43 Instantiation template](<RK_KU5P.assets/p28_img3.png>){#fig-1-43 width=76%}

6.  []{#p29}Copy this instantiation template into the project file and connect the signals to be observed to the ILA signals; the ILA clock is the 50M system clock. The ILA instantiation is shown in the figure below:

    ![Figure 1-44 Instantiating the ILA](<RK_KU5P.assets/p29_img1.png>){#fig-1-44 width=90%}

This completes the design flow of instantiating debug probes in HDL. Using an IP in the way above is rather troublesome and does not allow many debug signals to be added at once, so most of the time the following method of adding Debug marks is used to create the ILA debug environment.

### 1.8.2 Creating the ILA Debug Environment with Debug Marks {#ch1-s8-2}

1.  Creating an ILA with Debug marks means adding the "Mark Debug" synthesis attribute to the reg or wire signals to be observed in the HDL code before synthesis; the usage is shown in the figure below:

    ![Figure 1-45 Creating the ILA debug environment with Debug marks](<RK_KU5P.assets/p29_img2.png>){#fig-1-45 width=70%}

2.  After adding the "Make Debug" attribute (sic; the attribute is "Mark Debug"), save the code again, then click "Run Synthesis" in the "Flow Navigator" → "SYNTHESIS" window to synthesize, and then add the Debug environment, as []{#p30}shown in the figure below:

    ![Figure 1-46 Clicking the "Set Up Debug" button](<RK_KU5P.assets/p30_img1.png>){#fig-1-46 width=38%}

3.  After clicking the "Set Up Debug" button, the guide page that associates Debug signals with probes is entered, as shown in the figure below; simply click "Next".

    ![Figure 1-47 Probe association guide page](<RK_KU5P.assets/p30_img2.png>){#fig-1-47 width=92%}

4.  []{#p31}After clicking "Next" on the guide page, the pin configuration page is entered. Normally Vivado connects the Debug signals automatically; if some signals do not need to be connected, you can look up a detailed ILA Debug tutorial and handle them yourself. The connections are shown in the figure below:

    ![Figure 1-48 Adding Debug signals](<RK_KU5P.assets/p31_img1.png>){#fig-1-48 width=92%}

5.  Then click Next. The next page is used to set the ILA capture depth, as shown in the figure below:

    ![Figure 1-49 ILA sample depth](<RK_KU5P.assets/p31_img2.png>){#fig-1-49 width=88%}

    Then click Finish and save the file; the Bitstream can then be generated.

[]{#p32}

## 1.9 Generating the Bitstream and Verification on the Board {#ch1-s9}

1.  Because the design will later be programmed into Flash, the bin file must be checked when generating the Bitstream; configure it as shown in the figure below:

    ![Figure 1-50 Setting up generation of the Bin file](<RK_KU5P.assets/p32_img1.png>){#fig-1-50 width=54%}

    ![Figure 1-51 Enabling generation of the Bin file](<RK_KU5P.assets/p32_img2.png>){#fig-1-51 width=92%}

2.  After enabling it, save the configuration and then generate the Bitstream. The whole process is rather slow; just wait for the Vivado compilation to finish. After the Bit file has been generated, download the compiled Bit file to the FPGA: open the Hardware Manager and select auto-connect to JTAG.

    ![Figure 1-52 Opening the Hardware Manager](<RK_KU5P.assets/p32_img3.png>){#fig-1-52 width=54%}

    The interface after a successful connection is shown in the figure below:

    []{#p33}

    ![Figure 1-53 Connecting the board](<RK_KU5P.assets/p33_img1.png>){#fig-1-53 width=73%}

3.  Select the FPGA and right-click to program it; Vivado automatically detects the location of the BIT file. As shown in the figure below:

    ![Figure 1-54 Selecting the file to download](<RK_KU5P.assets/p33_img2.png>){#fig-1-54 width=53%}

    ![Figure 1-55 Automatically detected locations of the BIT file and the waveform (probes) file](<RK_KU5P.assets/p33_img3.png>){#fig-1-55 width=92%}

4.  Then click Program; the window is shown in the figure below:

    []{#p34}

    ![Figure 1-56 ILA startup window](<RK_KU5P.assets/p34_img1.png>){#fig-1-56 width=92%}

    After the download completes, the running light can be seen blinking from left to right.

5.  The LEDs blinking is a phenomenon visible to the naked eye, but since we set up an ILA earlier, we can also check whether the captured signals match the simulation. Set the ILA trigger condition to LED output equal to 4'b1000, then click Trigger, as shown in the figure below:

    ![Figure 1-57 Setting the ILA trigger condition](<RK_KU5P.assets/p34_img2.png>){#fig-1-57 width=92%}

    It can be seen that when LED4 starts to light, our ILA also triggers; the result after triggering is shown in the figure below:

    ![Figure 1-58 LED trigger completed](<RK_KU5P.assets/p34_img3.png>){#fig-1-58 width=92%}

The effect seen by the naked eye is consistent with the ILA trigger, which shows that our design is correct.

## 1.10 Programming the Flash {#ch1-s10}

After the FPGA development board is powered on again, the configuration program is lost and JTAG downloading is needed again. The following describes how to program the configuration program into the Flash on the development board, so that you no longer need to worry about the program being lost after power-off.

The RK KU5P development board has one 512 Mbit Flash soldered on it, model **MX25U51245GZ4I00**, which stores the configuration program. We cannot download the Bit file directly into this Flash; the Bit file must be converted into a Bin file or an MCS file. The following takes downloading a Bin file as an example to describe programming the Flash.

The generation of the Bin file was checked when the Bitstream was generated, so the Bin file can be used directly when programming it.

1.  Add the Flash model, as shown in the figure below:

    []{#p35}

    ![Figure 1-59 Adding the Flash](<RK_KU5P.assets/p35_img1.png>){#fig-1-59 width=72%}

2.  Enter the Flash model and select the following Flash, as shown in the figure below:

    ![Figure 1-60 Selecting the Flash](<RK_KU5P.assets/p35_img2.png>){#fig-1-60 width=92%}

3.  []{#p36}By default the bin file is in impl\_1 under the run folder of the project directory, as shown in the figure below:

    ![Figure 1-61 Selecting the Bin file](<RK_KU5P.assets/p36_img1.png>){#fig-1-61 width=92%}

    After selecting the Bin file, click OK and wait for it to be downloaded into the Flash.

4.  After the download is complete, unplug the JTAG cable, power the board off and on again, and wait for the FPGA to start up and the done LED to light. The running light can then be seen blinking normally, which shows that programming succeeded.

[]{#p37}

# Chapter 2. Key Debounce Experiment {#ch2}

A key, as a basic human-machine input interface, is found in many electronic designs. Because of its mechanical characteristics, the key input value bounces when the key is pressed or released; however smoothly the key is pressed, the bounce is hard to eliminate. There are many ways to debounce a key; this experiment mainly performs the debouncing in the FPGA. In the experiment a counter is designed: it starts counting when a rising edge of the key input is seen, is cleared when a falling edge is detected, and otherwise keeps accumulating until a preset value (for example 10 ms) is reached, at which point the key is considered stable and the key value is output, which gives a key value without bounce. Since many places need detection of the falling or rising edge of a key, the key debounce module directly integrates rising-edge and falling-edge detection.

## 2.1 Experiment Objective {#ch2-s1}

The RK KU5P development board has 4 LEDs and 4 keys soldered on it. The goal of this experiment is to use one key press to toggle an LED.

## 2.2 Key Hardware Circuit and Operating Principle {#ch2-s2}

![Figure 2-1 Hardware schematic of the keys and LEDs](<RK_KU5P.assets/p37_img1.png>){#fig-2-1 width=92%}

As [Figure 2-1](#fig-2-1) shows, the cathodes of the 4 LEDs are connected through 240 Ω resistors to the collectors of NPN transistors. The 240 Ω resistor limits the current, preventing excessive current from burning out the LED when the transistor conducts; the anodes of all 4 LEDs are connected to VCC 3.3 V, and an IO pin of the KU5P is connected to the base of the NPN transistor. The transistor conducts when []{#p38}the base level is high; that is, when the KU5P IO pin outputs a high level "1", the LED lights up, and conversely, when the KU5P IO pin outputs a low level "0", the LED goes out.

The KU5P pin is connected to VCC 3.3 V through a 4.7 K resistor, and a 100 nF capacitor is connected in parallel across the key; the bounce signal when the key is pressed is hardware-filtered by this capacitor. When the key is not pressed, the signal detected by the FPGA is high; when the key is pressed, the FPGA detects a low level. The function of toggling an LED with a key can therefore be implemented.

Operating principle: most keys become stable in about 20 milliseconds, so it is only necessary to look, each time, for a rising edge when the key is pressed or released, which means the key is bouncing at that moment. If no rising edge is detected within a period of time, such as 20 milliseconds, the current state is stable, and the state of the LED can then be inverted.

## 2.3 Key Debounce Module and LED Control Design {#ch2-s3}

The design of the key debounce module is very simple: whenever a rising edge or a falling edge is detected, the counter is cleared to 0, because detecting a rising or falling edge means the key is still bouncing, so counting must start over. The whole code logic is as follows:

```verilog
module key_led_driver
#(
    parameter       P_CNT_20MS  =   22'd4_000_000
)
(
    input           wire            i_clk   ,
    input           wire            i_rst   ,

    input           wire            i_key   ,
    output          wire            o_led
);

wire                    key_pos             ;
wire                    key_neg             ;

reg     [21:0]          filter_cnt          ;

reg     [2:0]           ri_key  = 3'b000    ;
reg                     filter_over_flag    ;

reg                     ro_led              ;

assign key_pos =  ri_key[1] & ~ri_key[2];
assign key_neg =  ~ri_key[1] & ri_key[2];
assign o_led   =  ro_led;

always @(posedge i_clk) begin
```

[]{#p39}

```verilog
    ri_key <= {ri_key[1:0],i_key};
end

always @(posedge i_clk or posedge i_rst) begin
    if (i_rst)
        filter_cnt <= 22'd0;
    else if (key_pos || key_neg)
        filter_cnt <= 22'd0;
    else if (filter_cnt == P_CNT_20MS - 1'd1)
        filter_cnt <= filter_cnt;
    else if (ri_key[2] == 1'b0)
        filter_cnt <= filter_cnt + 1'd1;
    else
        filter_cnt <= filter_cnt;
end

always @(posedge i_clk or posedge i_rst) begin
    if (i_rst)
        filter_over_flag <= 1'b0;
    else if (filter_cnt == P_CNT_20MS - 'd2)
        filter_over_flag <= 1'b1;
    else
        filter_over_flag <= 1'b0;
end

always @(posedge i_clk or posedge i_rst) begin
    if (i_rst)
        ro_led <= 1'b0;
    else if (filter_over_flag)
        ro_led <= ~ro_led;
    else
        ro_led <= ro_led;
end

endmodule
```

The code logic above is very simple: the input key signal is registered through several flip-flop stages (a shift register), and the rising and falling edges of the key signal are then found from the delayed signals. When, while the key is at a low level, there is no rising or falling edge for 20 ms, the current key is considered stable. At this point the state of the LED is inverted.

The upper driver layer mainly handles the clock signal: the differential clock input is converted to a single-ended signal through a primitive, and the input key signal is used as the reset signal. The whole top-level processing is as follows:

```verilog
module key_led_top
(
```

[]{#p40}

```verilog
    input           wire        i_sys_clk_p ,
    input           wire        i_sys_clk_n ,
    input           wire        i_sys_rst   ,

    input           wire        i_key       ,
    output          wire        o_led
);

localparam P_CNT_20MS = 22'd4_000_000;

wire        sys_clk;
wire        sys_rst;

assign  sys_rst = ~i_sys_rst;

IBUFDS IBUFDS_U0
(
    .O  (sys_clk        ),  // Buffer output
    .I  (i_sys_clk_p    ),  // Diff_p buffer input (connect directly to top-level port)
    .IB (i_sys_clk_n    ) // Diff_n buffer input (connect directly to top-level port)
);

key_led_driver
#(
    .P_CNT_20MS         (P_CNT_20MS)
)key_led_driver_u0
(
    .i_clk   (sys_clk),
    .i_rst   (sys_rst),

    .i_key   (i_key),
    .o_led   (o_led)
);
```

## 2.4 Key Debounce Experiment Simulation {#ch2-s4}

To write the simulation file, it is enough to give the whole system a clock and to call a task that simulates a key being pressed and released. The whole simulation code is as follows:

```verilog
module SIM_TB_KEY_LED();
```

[]{#p41}

```verilog
reg sys_clk_p   ;
reg sys_clk_n   ;
reg sys_rst     ;

reg key_in      ;

/* Initialize system clock and reset */
initial begin
    sys_clk_p = 1'b0;
    sys_clk_n = 1'b1;
    sys_rst   = 1'b0;
    #100
    sys_rst   = 1'b1;
end

/* Generate the 200M clock */
always begin
    sys_clk_p = 1'b0;
    sys_clk_n = 1'b1;
    #2.5;
    sys_clk_p = 1'b1;
    sys_clk_n = 1'b0;
    #2.5;
end

//Generate a key-press process with random bounce
task key_bounce(input press);
    integer i, n, delay;
    begin
        // Randomly generate the number of bounces (between 3 and 8)
        n = $urandom_range(3, 8);
        for (i = 0; i < n; i = i + 1)
            begin
                key_in = ~key_in;                   // Toggle the level
                delay = $urandom_range(10, 100);    // Random interval (10~100ns)
                #(delay);
            end
        // Finally settle in the target state
        if (press)
            key_in = 1'b0;  // Press -> low level
        else
```

[]{#p42}

```verilog
            key_in = 1'b1;  // Release -> high level
    end
endtask

// Simulate the key process
initial begin
    key_in = 1'b1;  // Initial released state (high level)
    #200;
    key_bounce(1'b1);  // Simulate key press (with random bounce)

    #500;
    key_bounce(1'b0);   // Simulate key release (with random bounce)
    #500;
end

key_led_top key_led_top_u0
(
    .i_sys_clk_p        (sys_clk_p  ),
    .i_sys_clk_n        (sys_clk_n  ),
    .i_sys_rst          (sys_rst    ),

    .i_key              (key_in     ),
    .o_led              ()
);

endmodule
```

Likewise, to speed up the simulation, the 20 ms delay judgment in the top layer needs to be shortened to reduce the simulation time. The modification is shown in the figure below:

![Figure 2-2 Modifying the simulation judgment time](<RK_KU5P.assets/p42_img1.png>){#fig-2-2 width=66%}

[]{#p43}

The logic of the simulation code is very simple: after the reset is released, task logic generates the random bounce of a key press and release, and this logic is finally fed into the module; the simulation result can then be checked. The simulation result is shown in the figure below:

![Figure 2-3 Key simulation result](<RK_KU5P.assets/p43_img1.png>){#fig-2-3 width=92%}

The figure above shows that after the reset is released, the key press produces bounce; at every rising or falling edge the counter is cleared to 0, and when the input state is 0 the counter starts accumulating; when the counter reaches 20 ms a flag is generated, and then the state of the led starts to toggle. The simulation shows that this matches the design logic.

## 2.5 Adding the ILA, Synthesis and Pin Constraints {#ch2-s5}

1.  The key function has been simulated above, and although it appears to match the design logic, there may still be problems in the logic, so an ILA needs to be added to observe whether the signals while the program runs meet the design requirements. From the design logic, only the rising and falling edges of the key, the counter, and the output state of the LED need to be added; the mark points are added as shown in the figure below:

    ![Figure 2-4 Adding mark points for the key signals](<RK_KU5P.assets/p43_img2.png>){#fig-2-4 width=43%}

2.  After the mark points are added, simply add debug; a depth of 1024 samples is enough, as shown in the figure below:

    ![Figure 2-5 Selecting the debug depth](<RK_KU5P.assets/p43_img3.png>){#fig-2-5 width=71%}

3.  []{#p44}After the debug is added, constrain the pins; the pin constraint result is shown in the figure below:

    ![Figure 2-6 Pin constraints](<RK_KU5P.assets/p44_img1.png>){#fig-2-6 width=92%}

    The LED pin is **H9**, with the I/O standard **LVCMOS33**; the reset key pin is **K9**, with the I/O standard **LVCMOS33**; the key pin is **K10**, with the I/O standard **LVCMOS33**. The system oscillator is a differential oscillator, so only the P side needs to be bound, pin **T24**, with the I/O standard **DIFF\_SSTL12**.

## 2.6 Generating the Bitstream and Verification on the Board {#ch2-s6}

After the constraints are complete, generate the Bit file directly, and after it is generated, download the Bit file into the FPGA, as shown in the figure below:

![Figure 2-7 Downloading to the FPGA](<RK_KU5P.assets/p44_img2.png>){#fig-2-7 width=90%}

After the download is complete, change the ILA trigger condition to the rising edge of the falling edge (sic); when the key is pressed, the counter can be seen being cleared to 0 and, at the same time, the state of the LED toggling, as shown in the figure below:

[]{#p45}

![Figure 2-8 Setting the ILA trigger condition](<RK_KU5P.assets/p45_img1.png>){#fig-2-8 width=92%}

When Key2 is pressed, the LED state can be seen toggling with the naked eye, and the counter above is cleared to 0 at the same time; the ILA state is shown in the figure below:

![Figure 2-9 Falling-edge trigger](<RK_KU5P.assets/p45_img2.png>){#fig-2-9 width=92%}

Because the ILA depth is set to 1024 samples, the LED state cannot be seen (the original reads "can be seen", evidently a typo), so one more state flag can be set, and when that rising edge arrives the state of the LED can be seen, as shown in the figure below:

![Figure 2-10 Setting a different trigger signal](<RK_KU5P.assets/p45_img3.png>){#fig-2-10 width=92%}

When the key is pressed, the state of the LED is also seen to change, as shown in the figure below:

[]{#p46}

![Figure 2-11 Triggered LED state](<RK_KU5P.assets/p46_img1.png>){#fig-2-11 width=92%}

The whole ILA trigger process above shows that the state of the LED toggles each time the key is pressed. Because a capacitor is connected in parallel across the key in hardware, most of the glitches have already been filtered out, so there may be only one rising edge and one falling edge, but this does not affect the key filtering logic.

[]{#p47}

# Chapter 3. IP Core: PLL Experiment {#ch3}

PLL stands for Phase Locked Loop. It is a clock feedback circuit that provides clock multiplication, division, phase shifting, programmable duty cycle and jitter optimization. To make these functions easy to use, Xilinx provides the PLL IP core. This chapter introduces how to use the PLL IP core through a simple example.

## 3.1 Introduction to the PLL IP Core {#ch3-s1}

A phase-locked loop is a feedback control circuit whose characteristic is that it uses an external input reference signal to control the frequency and phase of the oscillating signal inside the loop. Because a phase-locked loop can make the output signal frequency automatically track the input signal frequency, it is normally used in closed-loop tracking circuits. While the loop is working, when the frequency of the output signal equals the frequency of the input signal, the output voltage and the input voltage keep a fixed phase difference, that is, the phases of the output voltage and the input voltage are locked. This is where the name phase-locked loop comes from.

A phase-locked loop is very capable: it can divide, multiply, phase-shift and adjust the duty cycle of the clock signal fed into the FPGA at will, so as to output a desired clock. In addition, in some complex projects, even when we do not need to change any clock parameter, a PLL is often used to optimize the clock jitter and thereby obtain a more stable clock signal. Because these PLL capabilities are all needed in real designs and cannot be achieved by writing code, the PLL IP core has become one of the most commonly used IP cores in program design. Note that the PLL in Xilinx devices is an analog phase-locked loop. Its advantages are high output stability, a short lock time and continuously adjustable phase; its disadvantage is that it easily loses lock in extreme environments (for example extremely high or low temperature, or a strong magnetic field).

## 3.2 Experiment Task {#ch3-s2}

The task of this experiment is to output four clocks with different frequencies or phases on the development board. The four clocks are: a divided clock (100 MHz), a divided clock with a 180-degree phase shift (100 MHz), a clock identical to the system clock (200 MHz), and a divided clock (20 MHz) (*sic*; the clock is configured as 50 MHz in the steps below). The result is verified by simulation in Vivado; finally a bitstream file is generated and downloaded to the development board, and the ILA is used to capture the clocks and check that their frequencies are correct.

## 3.3 Program Design {#ch3-s3}

1.  Create an empty project named "PLL", then click "IP Catalog" in the "Flow Navigator" bar on the left of the Vivado software, as shown in the figure below:

    []{#p48}

    ![Figure 3-1 Clicking "IP Catalog"](<RK_KU5P.assets/p48_img1.png>){#fig-3-1 width=40%}

2.  After clicking "IP Catalog", the "IP Catalog" window pops up. Enter the keyword "clock" and Vivado automatically lists the IP cores whose names match the keyword, as shown in the figure below:

    ![Figure 3-2 Entering a keyword in the search box](<RK_KU5P.assets/p48_img2.png>){#fig-3-2 width=92%}

3.  Double-click "Clocking Wizard" under "FPGA Features and Design" → "Clocking". The "Customize IP" window pops up, as shown in the figure below:

    ![Figure 3-3 The "Customize IP" window](<RK_KU5P.assets/p48_img3.png>){#fig-3-3 width=92%}

    The "Component Name" field at the top sets the name of the IP component. Keep the default name here; of course, it can also be given another name that makes its function obvious at a glance.

    Note that the PLL IP core is used here as an example. When you use an IP core for the first time and want to understand how it is used and what its parameters mean, you can click Product Guide under Documentation to open the product guide of that IP core. Because this chapter mainly explains how to use the PLL IP core, many parameters that we do not need to change may be covered in a single sentence in the documentation, so if you want to learn the meaning of each configuration parameter in detail, you can open this product guide for in-depth study.

4.  Next, configure the clock parameters of the IP core. The parameters of the first tab, "Clocking Options", are configured as shown in the figure below:

    []{#p49}

    ![Figure 3-4 Settings of the "Clocking Options" tab](<RK_KU5P.assets/p49_img1.png>){#fig-3-4 width=92%}

    Using a PLL generally requires attention only to a few parameters in [Figure 3-4](#fig-3-4): the input frequency is changed according to the oscillator frequency on the board, and the input type is also changed according to the oscillator type. If the input clock comes from a differential oscillator, the input source in the figure above must be changed to differential input. The oscillator on the development board is a 200 MHz differential oscillator, so the PLL must be configured as in [Figure 3-4](#fig-3-4). To learn the detailed functions of the PLL IP, it is recommended to read the Xilinx manual.

5.  Next, switch to the "Output Clocks" tab. The parameters of this tab are configured as shown in the figure below:

    ![Figure 3-5 Settings of the "Output Clocks" tab](<RK_KU5P.assets/p49_img2.png>){#fig-3-5 width=92%}

    In the "Output Clock" tab, the parameters in [Figure 3-5](#fig-3-5) have the following meanings:

    **The phase is calculated relative to the active input clock:** used to set the number of output clock channels (one PLL IP core can output up to six clock signals of different frequencies) and their parameters, where:

    The first column, **"OutputClock"**, sets the number of output clocks. Because four clocks need to be output, the first 4 clocks are checked.

    The second column, **"PortName"**, sets the name of each clock. The default names can be kept here.

    The third column, **"Output Freq(MHz)"**, sets the output clock frequency. Here the "Requested" value (the ideal value) must be set. The output frequencies of the four clocks are set to 100, 100, 200 and 50 respectively. After the requested values are set, the corresponding actual output frequencies can be seen under "Actual".

    The fourth column, **"Phase (degrees)"**, sets the phase shift of the clock. Again only the requested value needs to be set. Here the phase shift of the second 100 MHz clock output is set to 180, and the other three signals are not phase-shifted.

    The fifth column, **"Duty cycle"**, is the duty cycle. Normally, unless there is a special requirement, the duty cycle is set to 50%, so the default setting can be kept here.

    The sixth column, **"Drives"**, is the driver type. There are five driver types to choose from:

    BUFG is a global buffer. If a clock signal is to use the global clock network, it must be driven through a BUFG; a BUFG []{#p50}can drive all CLBs, RAMs and IOBs. In this experiment the default option BUFG is kept.

    BUFH is a regional horizontal buffer; a BUFH can drive all CLBs, RAMs and IOBs within its horizontal region.

    BUFGCE is a global buffer with a clock enable; it has an input I, an enable CE and an output O. The BUFGCE produces an output only when its enable CE is active (high).

    BUFHCE is a regional horizontal buffer with a clock enable, used in a similar way to BUFGCE.

    No buffer means no buffer at all; when the output clock does not need to be placed on the global clock network, no buffer can be selected.

    The seventh column, "Max Freqof buffer", is the maximum frequency of the buffer; for example, the BUFG buffer we selected supports a maximum output frequency of 628.141 MHz.

    Note: a reset signal is generally not used in a design, so the reset signal of the PLL is usually removed. When subsequent logic needs a reset, in most cases the locked signal output by the PLL is used as the reset signal.

    ![Figure 3-6 Removing the rst pin](<RK_KU5P.assets/p50_img1.png>){#fig-3-6 width=92%}

6.  The other tabs need no special changes. Look directly at the last tab, "Summary", which summarizes this PLL IP, as shown in the figure below:

    ![Figure 3-7 Settings of the "Summary" tab](<RK_KU5P.assets/p50_img2.png>){#fig-3-7 width=92%}

7.  If everything is correct, click "OK" and then click "Generate" to generate the IP, as shown in the figure below:

    []{#p51}

    ![Figure 3-8 Generating the IP](<RK_KU5P.assets/p51_img1.png>){#fig-3-8 width=65%}

After a wait, the IP generation is complete, and we can start writing code that calls the IP core we have configured. The purpose of this experiment is to output four clocks of different frequencies or phases through the PLL IP core. To output them, a reference clock must be supplied as input, so the experiment uses the system clock.

The system clock of the development board is 200 MHz, that is, one clock period is 5 ns. The period of the 100 MHz clock is 10 ns; the 100 MHz clock with a 180° phase shift is equivalent to inverting the high and low levels of the 100 MHz clock; the 200 MHz clock is the same as the system clock; the period of the 50 MHz clock is 20 ns. Note that the PLL IP core also outputs a clock lock signal (locked). All clocks generated by the PLL IP core are stable only while locked is high (that is, the clock is locked).

One more point: before the clock lock signal (locked) goes high, the clock signals are unstable. They may be high, may be low, or may be unstable clock signals (on an oscilloscope or spectrum analyzer they can be seen drifting unpredictably).

The code logic is as follows:

```verilog
module PLL_TOP
(
    input       wire        i_sys_clk_p ,
    input       wire        i_sys_clk_n
);
```

[]{#p52}

```verilog
wire        locked      ;
wire        clk_100m    ;
wire        clk_100m_180;
wire        clk_200m    ;
wire        clk_50m     ;

clk_wiz_0 clk_wiz_0_U0
(
    .clk_out1   (clk_100m       ),     // output clk_out1
    .clk_out2   (clk_100m_180   ),     // output clk_out2
    .clk_out3   (clk_200m       ),     // output clk_out3
    .clk_out4   (clk_50m        ),     // output clk_out4

    .locked     (locked         ),       // output locked

    .clk_in1_p  (i_sys_clk_p    ),    // input clk_in1_p
    .clk_in1_n  (i_sys_clk_n    )    // input clk_in1_n
);
```

The whole code logic is very simple: just feed the 200 MHz differential system clock into the PLL IP and, after the locked signal goes high, the corresponding clock signals are produced.

## 3.4 PLL Simulation Design and Results {#ch3-s4}

1.  Simulating the PLL clock is very simple: only a 200 MHz differential clock and a reset signal need to be generated for the clocks to be output. The simulation code is as follows:

    ```verilog
    module TB_SIM_PLL();

    reg sys_clk_p   ;
    reg sys_clk_n   ;

    /* Initialize the system clock and reset */
    initial begin
        sys_clk_p = 1'b0;
        sys_clk_n = 1'b1;
    end

    /* Generate the 200M clock */
    always begin
        sys_clk_p = 1'b0;
        sys_clk_n = 1'b1;
        #2.5;
    ```

    []{#p53}

    ```verilog
        sys_clk_p = 1'b1;
        sys_clk_n = 1'b0;
        #2.5;
    end

    PLL_TOP PLL_TOP_U0
    (
        .i_sys_clk_p    (sys_clk_p),
        .i_sys_clk_n    (sys_clk_n)
    );
    endmodule
    ```

2.  Then start the simulation and observe the output signals, as shown in the figure below:

    ![Figure 3-9 Simulation output result](<RK_KU5P.assets/p53_img1.png>){#fig-3-9 width=92%}

    [Figure 3-9](#fig-3-9) shows that the PLL locks at 262.500 ns, which means the clocks output after 262.500 ns are stable. Looking at the first 100 MHz clock signal, after the PLL has locked, its rising edge is at 272.500 ns and the next rising edge is at 282.500 ns. The difference between the two is 10 ns, and taking the reciprocal of this difference gives a frequency of 100 MHz. In the same way, the frequencies of the other signals can be calculated as 100 MHz, 50 MHz and 20 MHz respectively (*sic*; the clocks configured above are 100, 100, 200 and 50 MHz).

## 3.5 Adding the Internal Logic Analyzer {#ch3-s5}

Because the **Nyquist sampling theorem** must be satisfied, that is, the sampling frequency must be more than twice the frequency of the sampled signal, capturing a 100 MHz clock requires the clock driving the ILA to be at least 200 MHz. The clock signal captured this time is the 50 MHz one, and the ILA is driven by the 200 MHz clock. Set up Debug as shown in the figure below:

![Figure 3-10 Setting up Debug](<RK_KU5P.assets/p53_img2.png>){#fig-3-10 width=69%}

[]{#p54}

After Debug is set up, run synthesis directly and set the depth of the signals captured by the ILA. This step is the same as in the earlier chapters. The clock is set as shown in the figure below:

![Figure 3-11 Setting PLL OUT3 as the sampling clock](<RK_KU5P.assets/p54_img1.png>){#fig-3-11 width=92%}

Because the PLL IP core is used, the IP creates its timing constraints automatically, so there is no need to write timing constraints.

## 3.6 Adding Pin Constraints {#ch3-s6}

In the steps above, the logic analyzer and the timing constraints were added, but the pins to be used have not been constrained yet. Next, add the pin constraints.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 3-12 Opening the pin constraints](<RK_KU5P.assets/p54_img2.png>){#fig-3-12 width=34%}

2.  Constrain the pins, as shown in the figure below:

    ![Figure 3-13 Constraining the pins](<RK_KU5P.assets/p54_img3.png>){#fig-3-13 width=92%}

3.  After the pins are assigned, save the file; after saving, you can check whether the current pin constraints have been written to the constraint file, as shown in the figure below:

    ![Figure 3-14 Pin constraints written to the constraint file](<RK_KU5P.assets/p54_img4.png>){#fig-3-14 width=90%}

[]{#p55}

## 3.7 Verification on the Board {#ch3-s7}

Download the Bit file to the FPGA, then open the ILA and trigger directly. The trigger result is shown in the figure below:

![Figure 3-15 Trigger waveform result](<RK_KU5P.assets/p55_img1.png>){#fig-3-15 width=92%}

[Figure 3-15](#fig-3-15) shows that the interval between the two pulses is 4. The current sampling clock is 200 MHz, which converts to 5 ns, so 4\*5 ns = 20 ns, which converts to a frequency of 50 MHz. The result meets the design requirement. Because the author has no oscilloscope at hand, the 50 MHz output could only be verified with the ILA. If you want to verify this signal with an oscilloscope, bind it to any pin of the 40-pin expansion port and measure the signal frequency with the oscilloscope.

## 3.8 Experiment Summary {#ch3-s8}

This chapter mainly explained how to call, configure and use the PLL IP core in the Vivado software. Readers should keep it firmly in mind: it is essential for learning the following chapters and can greatly improve development efficiency.

The PLL IP core will be used frequently in future projects. You can become more familiar with how to use this IP core, and you can also check the options that were not checked in this experiment to see what different output effects result.

[]{#p56}

# Chapter 4. UART Serial Communication Experiment {#ch4}

UART stands for Universal Asynchronous Receiver/Transmitter. "Serial port" is short for serial interface, and together they form the universal asynchronous serial communication interface. It covers interface and bus standards such as RS232, RS499, RS423, RS422 and RS485, so serial ports are widely used in embedded systems, industrial control and other fields. The KU5P board carries an on-board USB-to-UART chip (FT2232), which makes it very convenient to run experiments with the serial port.

## 4.1 Introduction to UART Serial Communication {#ch4-s1}

Communication is generally divided into serial communication and parallel communication. First, the definition of parallel communication: parallel communication means that multiple bits of data are sent simultaneously over parallel lines, generally in units of words or bytes. This transmission method uses many data lines. Over a short communication distance this is no problem, but when the communication speed rises, the data may fail to reach the receiver at the same time, so parallel communication is generally suitable for short-distance, low-rate communication, usually with a transmission distance of less than 30 meters.

Serial communication means that data is transferred bit after bit, in order, over a single data line, which is different from parallel communication. Take the transmission of one byte (8 bits) as an example. In parallel communication, the byte is sent from the source to the destination simultaneously over 8 parallel transmission lines; in serial communication, because the data is sent one bit after another over a single transmission line, one byte must be sent in 8 steps. If T is taken as one time unit, parallel communication needs only 1T to send a byte, while serial communication needs 8T. From this the characteristics of serial communication can be summarized: first, it saves transmission lines and greatly reduces the cost; second, the data transfer speed is slow, which is especially noticeable for wide data. In summary, serial communication is mainly used in long-distance, low-rate communication, and serial-port communication is a kind of serial communication.

Serial communication generally has 2 communication modes: synchronous serial communication and asynchronous serial communication. Synchronous serial communication requires both parties to transmit data synchronously under the control of the same clock; asynchronous serial communication refers to serial data transmission with irregular data segments. Among common communication bus protocols, I2C and SPI are synchronous communication, while UART is asynchronous communication. In synchronous communication the two parties must first establish synchronization, that is, their clocks must be adjusted to the same frequency, and the sender and receiver continuously send and receive a continuous synchronous bit stream. In asynchronous communication, the sender may start sending a character at any moment, so in UART communication the start bit and stop bit of the data are indispensable.

UART is a universal asynchronous receiver-transmitter that uses asynchronous serial communication. When sending data it converts parallel data into serial data for transmission, and when receiving data it converts the received serial data into parallel data.

UART serial communication needs two signal lines: one for serial transmission and the other for serial reception. The TX of the PC must be connected to the RX of the FPGA, and likewise the RX of the PC must be connected to the TX of the FPGA. If two TX or two RX are connected together, the data cannot be communicated properly. A simple connection diagram of serial communication between the FPGA and the PC is shown in the figure below.

[]{#p57}

![Figure 4-1 Connection between the serial port and the PC](<RK_KU5P.assets/p57_img1.png>){#fig-4-1 width=92%}

A frame of data sent or received by the UART consists of 4 parts: the start bit, the data bits, the parity bit and the stop bit, as shown in the figure below.

![Figure 4-2 Asynchronous serial communication data format](<RK_KU5P.assets/p57_img2.png>){#fig-4-2 width=92%}

**Start bit:** when the UART is not transmitting data, the receive and transmit buses normally stay high. To start a data transmission, the transmitter pulls the transmission line from high to low and holds it for one baud-rate period. When the receiver detects that the UART bus level changes from high to low, it can begin reading the bits of the data frame at the frequency corresponding to the baud rate.

**Data frame:** the data frame contains the data information transmitted by the UART. If a parity bit is used, the data frame length can be 5 to 8 bits. If no parity bit is used, the data frame length can be 9 bits. In most cases the data is sent least significant bit first.

**Parity:** the UART uses the parity bit to determine whether data has changed during transmission. Such changes are usually caused by electromagnetic radiation, inconsistent baud rates or long-distance data transmission. After the UART has received the data frame, it checks whether the count in the received data is even or odd. If the parity bit is 0 (even), the total number of "1"s in the data frame should be even. If the parity bit is 1 (odd), the total number of 1s, or logic-high bits, in the data frame should be odd. When the parity bit matches the data, the UART considers the transmission error-free. But if the parity bit is 0 and the sum is odd, or the parity bit is 1 and the sum is even, the UART considers that bits in the data frame have changed.

**Stop bit:** it marks the end of the UART data packet transmission. The transmitting UART changes the data transmission line from low to high and holds it for 1 to 2 baud-rate periods.

The data format and transmission rate of UART communication are configurable. For correct communication, the sender and receiver should agree on, and follow, the same settings. The number of data bits can be 5, 6, 7 or 8, of which 8 is the most common and is generally chosen in practical applications; the parity bit can be odd parity, even parity or no parity; the stop bit can be 1 bit (default), 1.5 bits or 2 bits. The rate of serial communication is expressed by the baud rate, which is the number of binary data bits transmitted per second, in bps (bits per second). Common baud rates are 9600, 19200, 38400, 57600 and 115200.

After the data format and transmission rate are set, the UART is responsible for the serial-to-parallel conversion of the data, while the transmission of the signals is performed by the external driver circuit. Electrical signal transmission follows different level standards and interface specifications. The interface standards for asynchronous serial communication include RS232, RS422 and RS485, which define different electrical characteristics of the interface; for example, RS-232 uses single-ended input and output, while RS-422/485 use differential input and output.

This is as far as the introduction to UART goes here. If readers want to learn in detail about the standards of common interfaces such as UART and RS485, []{#p58}they can look them up on their own.

## 4.2 Experiment Task {#ch4-s2}

The task of this experiment is that the PC sends data to the development board through a serial debugging assistant; the development board receives the data through the on-board FT2232 chip and sends the received data back to the host PC through the FT2232 chip, completing a serial data loopback.

## 4.3 Program Design {#ch4-s3}

First, analyze which functional modules this design needs. As the experiment task shows, the FPGA receives the data sent by the PC through the USB-to-serial chip, so the FPGA needs a serial receive module (uart\_rx). This module takes the serial data on the serial receive port (uart\_rx) and parses it into the parallel data used inside the FPGA, and the parsed parallel data (user\_rx\_data) is the module's output signal for use by other modules. Note that the data is not valid all the time, so to tell the other modules when the output uart\_rx\_data is valid, a signal indicating that serial data reception is complete must also be output. This signal indicates that the currently output uart\_rx\_data is complete and valid, and it is named user\_rx\_valid.

At the same time, a serial transmit module (uart\_tx) is needed to send the received data to the host PC. This module converts the parallel data (uart\_rx\_data) parsed by the uart\_rx module into serial data and sends it back to the host PC through the serial transmit port (uart\_tx). The uart\_rx\_data therefore has to be passed to the uart\_tx module, that is, the uart\_tx module needs an input port to receive uart\_rx\_data; this port is named uart\_tx\_data here, and its width is equal to that of uart\_rx\_data. In addition, because the uart\_tx module does not need to run continuously, an enable signal (usert\_tx\_valid) (*sic*; the user\_rx\_valid signal described below) is needed to control when the uart\_tx module works. Since the data should be sent back to the host PC as soon as the uart\_rx module has parsed the data sent by the host PC, the user\_rx\_valid signal output by the uart\_rx module can be used as the enable signal of the uart\_tx module. It is worth mentioning that in some complex projects, the data the uart\_tx module has to send may be some internal data of another functional module. To avoid bit errors and lost data caused by the internal data changing while it is being sent, the uart\_rx module (*sic*; in the block diagram below the busy signal is an output of UART\_TX) is also usually made to output a busy signal (uart\_tx\_busy); when it is pulled high, it indicates that the uart\_tx module can send data normally (*sic*; in the UART\_TX code below uart\_tx\_busy is high while a frame is being sent).

In summary, the system block diagram can be drawn as shown below:

![Figure 4-3 Top-level system block diagram](<RK_KU5P.assets/p58_img1.png>){#fig-4-3 width=92%}

### 4.3.1 UART\_RX Module {#ch4-s3-1}

First, the design of the serial receive module. The input signals of the serial receive module are mainly the system clock signal, the system reset signal and the serial receive port. When a frame of data has been received, the downstream module must be told that a frame of data has been received []{#p59}completely, so the outputs are the received-data valid flag and the serial received data signal.

The prerequisite for writing the code is to determine the data format and baud rate of the serial communication. Here a commonly used serial mode is taken: 8 data bits, 1 stop bit, no parity bit, and a baud rate of 115200 bps. The timing diagram for transmitting one frame of data is shown in the figure below:

![Figure 4-4 Serial communication timing diagram](<RK_KU5P.assets/p59_img1.png>){#fig-4-4 width=92%}

If a baud rate of 115200 is used, the bit rate of the serial port is 115200 Bps × 1 bit = 115200 bps. The calculation shows that the time to send or receive 1 bit over the serial port is one baud, that is, 1/115200 s. The oscillator used on the development board is a 200 MHz differential oscillator (period 5 ns). At the beginning we used one PLL stage, which converts the differential clock to a single-ended clock and at the same time outputs a 50 MHz clock with a period of 20 ns. The number of counts for the 115200 baud rate is then cnt = (1 s × 10⁹ ns / 115200 bit) ns / 20 ns ≈ 434 system clock cycles, that is, the interval between data bits must be counted as 434 cycles at a 50 MHz clock frequency. A clock-divider module can therefore be used to reduce the 50 MHz clock to the clock needed by the serial module.

Note that the serial input data signal needs to be registered twice (two flip-flop stages) to reduce metastability. So what is metastability? Metastability arises from violating the setup and hold times of a flip-flop. Register sampling must satisfy a certain setup time (setup) and hold time (holdup), but an asynchronous circuit cannot guarantee the setup time (setup) and hold time (holdup), so metastability occurs. The figure below is a schematic of two registers on different clocks: register B may sample any state of the output of register A, including the signal's transition edge on Q.

![Figure 4-5 Register sampling across different clocks](<RK_KU5P.assets/p59_img2.png>){#fig-4-5 width=64%}

However, the signal at the D input of the register must meet the setup time Tsu and hold time Th requirements; otherwise the Q output samples an indeterminate value, which is commonly known as metastability.

![Figure 4-6 Metastable timing circuit](<RK_KU5P.assets/p59_img3.png>){#fig-4-6 width=57%}

When sampling picks up different level states (the signal's transition edge is a process of the signal rising, so sampling the clock on the transition edge can pick up different levels), this leads to different resolution times. The resolution time is the duration for the final logic to go from an indeterminate value to 0 or 1, which means the output level of that cell cannot be predicted, and this indeterminate output level can propagate in cascade through the flip-flops along the signal path. Metastability causes such serious consequences, so what methods are there to resolve it? Metastability can be resolved in the following ways:

Single-bit signals: use direct multi-stage register synchronization. Generally 2-3 register stages are used for synchronization; these 2-3 register stages are also called a synchronizer. In ASIC design a dedicated synchronizer library is generally provided, because a synchronizer requires the multi-stage registers to be placed as close together as possible, and the closer they are, the higher the probability that metastability disappears. In FPGA design, simply use 2-3 register stages []{#p60}for synchronization.

Multi-bit signals: use an asynchronous FIFO or a multi-step handshake synchronization method. In a handshake protocol, the asynchronous REQ/ACK must also be synchronized with single-bit synchronization techniques, and the same applies to the asynchronous FIFO.

The serial port is a single-bit signal, so the multi-stage register synchronization method is used, which reduces the probability of metastability when crossing clock domains. Next, write the code:

1.  Register the current input signal twice for signal synchronization, as follows:

    ```verilog
    //Synchronization of the asynchronous signal
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n) begin
            uart_rxd_d0 <= 1'b0;
            uart_rxd_d1 <= 1'b0;
            uart_rxd_d2 <= 1'b0;
        end
        else begin
            uart_rxd_d0 <= uart_rxd;
            uart_rxd_d1 <= uart_rxd_d0;
            uart_rxd_d2 <= uart_rxd_d1;
        end
    end
    ```

2.  Capture the start bit by detecting the falling edge of the serial receive port uart\_rxd. Once the start bit is detected, a one-clock-cycle pulse start\_en is output and the serial receive process begins. The serial receive state is marked by rx\_flag: when rx\_flag is high, the serial receive process is in progress, and at this point the system clock counter clk\_cnt and the receive data counter rx\_cnt are started.

    ```verilog
    //Capture the falling edge (start bit) of the receive port to obtain a one-clock-cycle pulse
    assign start_en = uart_rxd_d2 & (~uart_rxd_d1) & (~rx_flag);
    //Assign the receive flag
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
            rx_flag <= 1'b0;
        else if(start_en)    //Start bit detected
            rx_flag <= 1'b1; //During reception, the flag signal rx_flag is pulled high
        //Halfway through the stop bit the receive process ends and the flag signal rx_flag is pulled low
        else if((rx_cnt == 4'd9) && (baud_cnt == BAUD_CNT_MAX/2 - 1'b1))
            rx_flag <= 1'b0;
        else
            rx_flag <= rx_flag;
    end

    //Baud-rate counter assignment
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
    ```

    []{#p61}

    ```verilog
            baud_cnt <= 16'd0;
        else if(rx_flag) begin     //During reception, the baud-rate counter (baud_cnt) counts cyclically
            if(baud_cnt < BAUD_CNT_MAX - 1'b1)
                baud_cnt <= baud_cnt + 16'b1;
            else
                baud_cnt <= 16'd0; //Clear after counting one baud-rate period
        end
        else
            baud_cnt <= 16'd0;     //Clear the counter when reception ends
    end

    //Assign the receive data counter (rx_cnt)
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
            rx_cnt <= 4'd0;
        else if(rx_flag) begin                  //rx_cnt counts only during reception
            if(baud_cnt == BAUD_CNT_MAX - 1'b1) //When the baud-rate counter has counted one baud-rate period
                rx_cnt <= rx_cnt + 1'b1;        //Increment the receive data counter
            else
                rx_cnt <= rx_cnt;
        end
        else
            rx_cnt <= 4'd0;                     //Clear the counter when reception ends
    end
    ```

    In the code above, BAUD\_CNT\_MAX = CLK\_FREQ/UART\_BPS means that BAUD\_CNT\_MAX is the number of system clock cycles needed to transmit one bit over the serial port at the current baud rate. Therefore, when baud\_cnt counts from zero to BAUD\_CNT\_MAX-1, the serial port has just completed the transmission of one bit. Since the receive data counter rx\_cnt is incremented by 1 each time baud\_cnt counts to BAUD\_CNT\_MAX-1, the value of rx\_cnt tells which bit the serial port is currently transmitting.

3.  Then, according to the receive counter, perform serial-to-parallel conversion on the received data. Because serial data is sent least significant bit first and most significant bit last, the received serial data must be assembled starting from the least significant bit, until after 8 clock periods (*sic*; 8 bit periods are meant) one parallel data word has been assembled.

    ```verilog
    //Latch the data on the rxd port according to rx_cnt
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
            rx_data_t <= 8'b0;
        else if(rx_flag) begin                          //While the system is in the receive process
            if(baud_cnt == BAUD_CNT_MAX/2 - 1'b1) begin  //Check whether baud_cnt has counted to the middle of the data bit
    ```

    []{#p62}

    ```verilog
               case(rx_cnt)
                   4'd1 : rx_data_t[0] <= uart_rxd_d2;   //Latch the least significant bit of the data
                   4'd2 : rx_data_t[1] <= uart_rxd_d2;
                   4'd3 : rx_data_t[2] <= uart_rxd_d2;
                   4'd4 : rx_data_t[3] <= uart_rxd_d2;
                   4'd5 : rx_data_t[4] <= uart_rxd_d2;
                   4'd6 : rx_data_t[5] <= uart_rxd_d2;
                   4'd7 : rx_data_t[6] <= uart_rxd_d2;
                   4'd8 : rx_data_t[7] <= uart_rxd_d2;   //Latch the most significant bit of the data
                   default : ;
                endcase
            end
            else
                rx_data_t <= rx_data_t;
        end
        else
            rx_data_t <= 8'b0;
    end
    ```

4.  Finally, when reception is complete, pull a done signal high and assign the data.

    ```verilog
    //Assign the receive-done signal and the received data
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n) begin
            uart_rx_done <= 1'b0;
            uart_rx_data <= 8'b0;
        end
        //When the receive data counter has reached the stop bit and baud_cnt has counted to the middle of the stop bit
        else if(rx_cnt == 4'd9 && baud_cnt == BAUD_CNT_MAX/2 - 1'b1) begin
            uart_rx_done <= 1'b1     ;  //Pull the receive-done signal high
            uart_rx_data <= rx_data_t;  //and assign the data received by the UART
        end
        else begin
            uart_rx_done <= 1'b0;
            uart_rx_data <= uart_rx_data;
        end
    end
    ```

### 4.3.2 UART\_TX Module {#ch4-s3-2}

The serial transmit module works on the same principle as the serial receive module: the receive module performs serial-to-parallel conversion, and the transmit module performs parallel-to-serial conversion. The ports of the serial transmit module are shown in the figure below:

[]{#p63}

![Figure 4-7 Serial transmit module diagram](<RK_KU5P.assets/p63_img1.png>){#fig-4-7 width=72%}

The serial transmit module therefore also needs a 16-bit system clock counter (baud\_cnt) and a 4-bit transmit data counter (tx\_cnt). When the serial transmit module receives the high-level transmit enable (uart\_tx\_en) from the serial receive module, it pulls the transmit busy flag (uart\_tx\_busy) high and at the same time latches the data to be sent (tx\_data\_t). Throughout the transmission the busy flag stays high, tx\_cnt counts the serial data bits, and the bits of tx\_data\_t are sent out one after another through the serial transmit port uart\_txd. When tx\_cnt counts to 9, the serial data transmission is complete and the stop bit starts to be sent. After the stop bit has been sent for one baud-rate period, the serial transmit process ends and the uart\_tx\_busy signal is pulled low, indicating that the serial transmit module has entered the idle state.

1.  First, when the transmit module receives the EN signal from the receive module, the Busy signal is pulled high to indicate that the module is currently sending data.

    ```verilog
    //When uart_tx_en is high, latch the input parallel data and pull the BUSY signal high
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n) begin
            tx_data_t <= 8'b0;
            uart_tx_busy <= 1'b0;
        end
        //When transmit is enabled, latch the data to be sent and pull the BUSY signal high
        else if(uart_tx_en) begin
            tx_data_t <= uart_tx_data;
            uart_tx_busy <= 1'b1;
        end
        //When the count reaches the end of the stop bit, stop the transmit process
        else if(tx_cnt == 4'd9 && baud_cnt == BAUD_CNT_MAX - 1) begin
            tx_data_t <= 8'b0;     //Clear the transmit data register
            uart_tx_busy <= 1'b0;  //and pull the BUSY signal low
        end
        else begin
            tx_data_t <= tx_data_t;
            uart_tx_busy <= uart_tx_busy;
        end
    end
    ```

2.  While in the transmit state, count the transmit data counter.

    ```verilog
    //Assign tx_cnt
    ```

    []{#p64}

    ```verilog
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
            tx_cnt <= 4'd0;
        else if(uart_tx_en)
            tx_cnt <= 16'd0;
        else if(uart_tx_busy) begin             //tx_cnt counts only during transmission
            if(baud_cnt == BAUD_CNT_MAX - 1'b1) //When the baud-rate counter has counted one baud-rate period
                tx_cnt <= tx_cnt + 1'b1;        //Increment the transmit data counter
            else
                tx_cnt <= tx_cnt;
        end
        else
            tx_cnt <= 4'd0;                     //Clear the counter when transmission ends
    end
    ```

3.  Finally, in the transmit state, assign the serial output according to the transmit counter.

    ```verilog
    //Drive the UART transmit port according to tx_cnt
    always @(posedge clk or negedge rst_n) begin
        if(!rst_n)
            uart_txd <= 1'b1;
        else if(uart_tx_busy) begin
            case(tx_cnt)
                4'd0 : uart_txd <= 1'b0        ; //Start bit
                4'd1 : uart_txd <= tx_data_t[0]; //Least significant data bit
                4'd2 : uart_txd <= tx_data_t[1];
                4'd3 : uart_txd <= tx_data_t[2];
                4'd4 : uart_txd <= tx_data_t[3];
                4'd5 : uart_txd <= tx_data_t[4];
                4'd6 : uart_txd <= tx_data_t[5];
                4'd7 : uart_txd <= tx_data_t[6];
                4'd8 : uart_txd <= tx_data_t[7]; //Most significant data bit
                4'd9 : uart_txd <= 1'b1        ; //Stop bit
                default : uart_txd <= 1'b1;
            endcase
        end
        else
            uart_txd <= 1'b1;                    //The transmit port is high when idle
    end
    ```

[]{#p65}

## 4.4 UART Driver Simulation and Simulation Results {#ch4-s4}

To drive the serial port, generate a clock, a reset and incrementing data. The simulation code is as follows:

```verilog
//reg define
reg            sys_clk_p    ;  //Clock signal, P side
wire           sys_clk_n    ;  //Clock signal, N side
reg            uart_rxd     ;  //UART receive port

//wire define
wire           uart_txd ;  //UART transmit port

//*****************************************************
//**                    main code
//*****************************************************

//Send 8'h55  8'b0101_0101
initial begin
    sys_clk_p   <= 1'b0;
    uart_rxd    <= 1'b1;
    wait(sys_rst_n);
    #10000
    uart_rxd <= 1'b0;   //Start bit
    #8680
    uart_rxd <= 1'b1;   //D0
    #8680
    uart_rxd <= 1'b0;   //D1
    #8680
    uart_rxd <= 1'b1;   //D2
    #8680
    uart_rxd <= 1'b0;   //D3
    #8680
    uart_rxd <= 1'b1;   //D4
    #8680
    uart_rxd <= 1'b0;   //D5
    #8680
    uart_rxd <= 1'b1;   //D6
    #8680
    uart_rxd <= 1'b0;   //D7
    #8680
    uart_rxd <= 1'b1;   //Stop bit
    #8680
```

[]{#p66}

```verilog
    uart_rxd <= 1'b1;   //Idle state
end

//The 200MHz clock has a period of 1/200MHz = 5ns, so the level is inverted every 2.5ns
always #2.5 sys_clk_p = ~sys_clk_p;

assign sys_clk_n = ~sys_clk_p;
assign sys_rst_n = uart_loopback_top_u0.w_sys_rst;

//Instantiate the top-level module
uart_top  uart_top_u0(
    .sys_clk      (sys_clk  ),
    .sys_rst_n    (sys_rst_n),
    .uart_rxd     (uart_rxd ),
    .uart_txd     (uart_txd )
    );
```

After the PLL has locked, and after another 10000 ns, uart\_rxd is pulled low, indicating that the start bit has begun to be sent. After 8680 ns (434\*20 ns = 8680 ns, which is one baud-rate period at 115200 baud), bit0 is sent. After looping 8 times, all 8 bits of data have been sent, and the stop bit is sent next.

The simulation result of the uart\_rx module is shown below:

![Figure 4-8 uart\_rx module](<RK_KU5P.assets/p66_img1.png>){#fig-4-8 width=92%}

[Figure 4-8](#fig-4-8) shows that when the uart\_rxd signal is pulled low, the start\_en signal line goes high, indicating that data reception has started. Looking at the receive data counter, we see that the done signal is pulled high after 8 data bits have been received, as shown in the figure below:

![Figure 4-9 The whole receive module](<RK_KU5P.assets/p66_img2.png>){#fig-4-9 width=92%}

[Figure 4-9](#fig-4-9) shows that when the uart\_rx\_done signal goes high, one frame of data has been received completely; the parsed data at this moment is 55, which is consistent with the simulation data.

When the uart\_rx\_done signal goes high, the uart\_tx module starts to send. The simulation result is shown below:

[]{#p67}

![Figure 4-10 Data sent by the serial transmit module](<RK_KU5P.assets/p67_img1.png>){#fig-4-10 width=92%}

When the uart\_tx\_en signal is high, the serial tx signal is pulled low, indicating that data transmission has started; the uart\_tx\_busy signal is then pulled high, indicating that the module is currently in the data-sending state. After 8 data bits have been sent, the uart\_txd signal line is pulled high, indicating that the transmission of one frame of data has ended.

The lowest bit of 8'd1 is sent first as 1, followed by 0. Because the current parity mode is odd parity (*sic*; this paragraph does not match this experiment, which uses no parity and sends 8'h55) and the data sent is 8'b01, which already has an odd number of 1s, the final parity bit is 0, as shown in the red box in [Figure 4-10](#fig-4-10), after which uart\_tx is pulled high to indicate the end of one frame of data.

## 4.5 Adding the Internal Logic Analyzer {#ch4-s5}

1.  In the UART loopback experiment, the main signals are the two serial data lines of the UART. Their period is quite long and the ILA cannot capture it completely, so it is enough to capture the data after the UART conversion directly. Add the Debug signals as shown in the figure below:

    ![Figure 4-11 Adding Debug signals](<RK_KU5P.assets/p67_img2.png>){#fig-4-11 width=74%}

2.  After the Debug signals are added, the current project is synthesized and the depth of the signals to be captured is set.

    ![Figure 4-12 Setting the depth of the Debug signals](<RK_KU5P.assets/p67_img3.png>){#fig-4-12 width=86%}

3.  []{#p68}Check whether it has been written to the constraint file

    ![Figure 4-13 Debug information written to the constraint file](<RK_KU5P.assets/p68_img1.png>){#fig-4-13 width=92%}

After the Debug signals have been added, timing constraints can be applied. Because the PLL IP core is used and the IP already contains the timing constraints, there is no need to add a constraint for the primary clock.

## 4.6 Adding Pin Constraints {#ch4-s6}

In the steps above, the logic analyzer and the timing constraints were added, but the pins to be used have not been constrained yet. Next, add the pin constraints.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 4-14 Opening the pin constraints](<RK_KU5P.assets/p68_img2.png>){#fig-4-14 width=34%}

2.  Constrain the pins, as shown in the figure below:

    ![Figure 4-15 Constraining the pins](<RK_KU5P.assets/p68_img3.png>){#fig-4-15 width=92%}

3.  After the pins are assigned, save the file; after saving, you can check whether the current pin constraints have been written to the constraint file, as shown in the figure below:

    ![Figure 4-16 Pin constraints written to the constraint file](<RK_KU5P.assets/p68_img4.png>){#fig-4-16 width=92%}

[]{#p69}

## 4.7 Verification on the Board {#ch4-s7}

After all the constraints of the FPGA project are complete, the Bit file can be generated for on-board verification. After the Bit file is generated, pay attention to whether there are timing errors; no timing errors are found in this design, as shown in the figure below:

![Figure 4-17 Timing result](<RK_KU5P.assets/p69_img1.png>){#fig-4-17 width=92%}

The development board integrates one FT2232, with one channel used for JTAG and one for the FPGA-side UART, so a single USB cable can be used for debugging and also for UART communication. The circuit is shown in the figure below:

![Figure 4-18 FT2232 to JTAG and UART](<RK_KU5P.assets/p69_img2.png>){#fig-4-18 width=92%}

After connecting the debug interface with a USB cable, download the code into the FPGA, then open the serial assistant and connect it to the port of the external serial module. Set the serial assistant to 8 data bits, 1 stop bit, no parity and a baud rate of 115200, then send "RK-XCKU5P-F" and check the data returned in the serial assistant. The serial loopback result is as follows:

[]{#p70}

![Figure 4-19 Serial loopback test](<RK_KU5P.assets/p70_img1.png>){#fig-4-19 width=92%}

You can also check whether the data received on the FPGA side is correct. Set the ILA trigger condition to the rising edge of uart\_rx\_done, then send data through the serial assistant and wait for the trigger inside the FPGA, as shown in the figure below:

![Figure 4-20 Setting the serial receive trigger condition](<RK_KU5P.assets/p70_img2.png>){#fig-4-20 width=92%}

After the trigger completes, the first received data is "00", and the first data sent is also "00", which shows that the data parsed by the serial port is correct.

[]{#p71}

![Figure 4-21 Serial data-parsing trigger](<RK_KU5P.assets/p71_img1.png>){#fig-4-21 width=92%}

![Figure 4-22 Sending data in Hex mode](<RK_KU5P.assets/p71_img2.png>){#fig-4-22 width=92%}

## 4.8 Experiment Summary {#ch4-s8}

This is the end of the explanation of the basic knowledge of the serial port in this chapter. Through the experiment, we believe readers now understand the basic knowledge and concepts of serial transmission. Through this experiment you should understand and master the following points:

1.  Understand the cause of metastability and how to eliminate it;

2.  Master serial-to-parallel conversion, because serial-to-parallel conversion is a very commonly used method in interfaces.

[]{#p72}

# Chapter 5. SD Card Read/Write Experiment {#ch5}

The SD memory card is a new generation of memory device based on semiconductor flash memory. It has the advantages of small size, fast transfer speed and hot-plug support, and is widely used in portable devices such as digital cameras, multimedia players and notebook computers. In this chapter we use the RK KU5P FPGA development board to learn how to read and write an SD card (this chapter uses a TF card, that is, a MicroSD card, hereafter called the SD card) and carry out an SD card read/write test experiment.

## 5.1 Introduction to the SD Card {#ch5-s1}

The full English name of the SD card is Secure Digital Card (also called a secure digital memory card). It was developed on the basis of the MMC card (Multimedia Card) and mainly adds two features: higher security and faster read/write speed. The SD card and the MMC card are both 32mm x 24mm in length and width; the difference is that the SD card is 2.1mm thick while the MMC card is 1.4mm thick. The SD card is slightly thicker than the MMC card in order to hold larger-capacity storage cells, and it also has more contact pins than the MMC card plus a write-protect switch on its side. The SD card remains upward compatible with the MMC card, that is, an MMC card can be accessed by newer SD devices (compatibility depends on the application software), but an SD card cannot be accessed by an MMC device. SD and MMC cards can be told apart by the markings on the card: in the figure below, the card on the left marked with the lettering "MultiMediaCard" is an MMC card, and the card on the right marked with the "SD" lettering is an SD card.

```{=typst}
#figure(
  grid(columns: 2, column-gutter: 3cm, align: bottom,
    image("RK_KU5P.assets/p72_img2.jpg", width: 3.4cm),
    image("RK_KU5P.assets/p72_img1.jpg", width: 3.4cm)),
  caption: [Figure 5-1 MMC card appearance (left) and SD card appearance (right)],
) <fig-5-1>
```

The SD card on the right of the figure above is actually an SDHC card. By storage capacity, SD cards are divided into 3 classes: the SD card, the SDHC card (Secure Digital High Capacity) and the SDXC card (SD eXtended Capacity). The SD card was developed from the MMC card and uses the FAT12/FAT16 file system; it follows the SD1.0 specification, which limits the maximum capacity of an SD card to 2GB. The SDHC card is a high-capacity SD card and uses the FAT32 file system; it follows the SD2.0 specification, which sets the capacity range of SDHC cards at 2GB to 32GB. The SDXC card is a newly proposed standard; unlike the FAT file systems used by SD and SDHC cards, the SDXC card uses the exFAT file system, i.e. the extended FAT file system. The SDXC card follows the SD3.0 specification, which sets the capacity range of SDXC cards at 32GB to 2TB (2048GB); these cards are generally used in mid- to high-end DSLR cameras and HD camcorders.

SD cards of different specifications express speed grades in different ways. The SD1.0 specification (rarely used now) uses "X" to denote the speed grades; the SD2.0 specification uses the Speed Class; the SD3.0 specification uses UHS (Ultra High Speed). The SD2.0 specification divides SD card speed grades into normal cards (Class2, Class4, Class6) and high-speed cards (Class10); the SD3.0 specification divides them into UHS speed grades 1 and 3. The read/write speeds and applications of the different grades are shown in the []{#p73}figure below.

![Figure 5-2 Speed class symbols of SD cards](<RK_KU5P.assets/p73_img1.png>){#fig-5-2 width=92%}

The SD card has 9 pins in total and can work in SDIO mode or SPI mode. In SDIO mode, six signal lines are used: CLK, CMD and DAT\[3:0\]; in SPI mode, four signal lines are used: CS (SDIO\_DAT\[3\]), CLK (SDIO\_CLK), MISO (SDIO\_DAT\[0\]) and MOSI (SDIO\_CMD). The SD card interface definition and the function of each pin are shown in the figure below.

![Figure 5-3 SD card interface definition and pin functions](<RK_KU5P.assets/p73_img2.png>){#fig-5-3 width=92%}

Besides the standard SD card, the market also offers the Micro SD card (originally called the TF card), an extremely small flash memory card invented by SanDisk and mainly used in mobile phones. Inserted into an adapter, a MicroSD card can be used as an SD card, and its operating timing is the same as that of the SD card. The MicroSD card interface definition and the function of each pin are shown in the figure below.

![Figure 5-4 MicroSD card interface definition and pin functions](<RK_KU5P.assets/p73_img3.png>){#fig-5-4 width=92%}

[]{#p74}

In version 2.0 of the standard SD card specification, the operating clock frequency can reach 50Mhz. In SDIO mode a 4-bit data width is used, which in theory gives a transfer rate of 200Mbps (50Mx4bit); in SPI mode a 1-bit data width is used, which in theory gives a transfer rate of 50Mbps. The SD card is therefore faster in SDIO mode, but its operating timing is also more complex there. FPGAs usually drive SD cards in SPI mode, which is also a chance to learn the SPI transfer format.

### 5.1.1 Introduction to the SD Communication Protocol {#ch5-s1-1}

Before normal read/write operations, the SD card must first be initialized. Initializing the SD card means writing commands to it so that it works in the expected operating mode. Reading and writing the SD card likewise requires first sending a write command or a read command, so the SD card command format is an important part of learning about the SD card. An SD card command consists of 6 bytes and is sent MSB first. The format of a command written to the SD card is shown in the figure below:

![Figure 5-5 SD card command format](<RK_KU5P.assets/p74_img1.png>){#fig-5-5 width=92%}

Byte1: the first byte of the command is the command number (such as CMD0, CMD1), in the format "0 1 x x x x x x". The most significant bit of the command number is always 0 and is the start bit of the command; the next bit is always 1 and is the transmission bit of the command; the low 6 bits are the actual command number (for example CMD55: 8'd55 = 8'b0011\_0111, so the command byte is 0 1 1 1 0 1 1 1 = 0x77).

Byte2\~Byte5: command arguments. Some command arguments are reserved bits whose content is not defined; reserved bits should be set to 0.

Byte6: the first 7 bits are the CRC (cyclic redundancy check) bits, and the last bit is the stop bit 0.

In SPI mode the SD card does not enable CRC checking by default; in SDIO mode CRC checking is enabled. That is, in SPI mode the CRC bits must still be sent, but the SD card automatically ignores them when it reads them, so the check bits can simply all be set to 1. Note that the SD card is in SDIO mode by default after power-up; when it receives CMD0 and returns its response with chip select CS pulled low, it enters SPI mode. So when the CMD0 command is sent the SD card is still in SDIO mode and the CRC must be valid. In addition, the CRC of CMD8 is always checked, so it must also have a valid CRC. Apart from these two commands, no CRC calculation is needed for the other commands.

SD card commands are divided into standard commands (such as CMD0) and application-specific commands (such as ACMD41). ACMD commands are special commands that are sent in the same way as standard commands, but before an application-specific command is sent, the CMD55 command must be sent first to tell the SD card that the next command is an application-specific command and not a standard command. After a command has been sent, the SD card returns a response; different CMD commands return different types of values. The common response types are R1, R3 and R7 (type R7 is dedicated to the CMD8 command). The common SD card commands are described in the table below.

```{=typst}
#[
#show figure: set block(breakable: true)
#show figure.where(kind: table): set figure.caption(position: top)
#set text(hyphenate: false)
#figure(
  kind: table,
  caption: [Table 5-1 Common SD card commands],
  table(
    columns: (15%, 14%, 30%, 12%, 29%),
    stroke: 0.5pt,
    align: (center + horizon, center + horizon, left + horizon, center + horizon, left + horizon),
    table.header([*Command index*], [*Command code (HEX)*], [*Argument*], [*Response type*], [*Description*]),
    [CMD0], [0x40], [Reserved bits], [R1],
      [Resets the SD card into the default state; if the return value is 0x01, the SD card has been reset successfully],
    [CMD8], [0x48],
      [Bit\[31:12\]: reserved bits \
       Bit\[11:8\]: host voltage range (VHS). \
       0: undefined \
       1: 2.7V\~3.6V \
       2: low voltage \
       4: reserved \
       8: reserved \
       Others: undefined \
       Bit\[7:0\]: check byte. Note that the check byte is not the CRC check bits; instead the check byte returned is identical to this byte. If this byte is written as "0Xaa", the check byte received with the reply data of the CMD8 command is also "0XAA".],
      [R7],
      [Sends the host's voltage range and queries the voltage range supported by the SD card. Note that version V1.0 cards do not support this command; only version V2.0 cards support it. If the value returned by the SD card is 0x01, the card is a V2.0 card; otherwise it is an MMC card or a V1.0 card],
    [CMD17], [0x51], [Bit\[31:0\]: SD card read sector address], [R1], [SD card read command],
    [CMD24], [0x58], [Bit\[31:0\]: SD card write sector address], [R1], [SD card write command],
    [CMD55], [0x77], [Bit\[31:16\]: RCA (relative card address), not used in SPI mode; Bit\[15:0\]: reserved bits], [R1],
      [Tells the SD card that the next command is an application-specific command rather than a standard command],
    [ACMD41], [0x69], [Bit\[31\]: reserved bit; Bit\[30\]: HCS (OCR\[30\]), set this bit to 1 if the host supports SDHC or SDXC cards; Bit\[29:0\]: reserved bits], [R3],
      [Asks the addressed SD card to send the contents of its operating conditions register (OCR)],
  ),
) <tbl-5-1>
]
```

[]{#p75}

The R1 response format of the SD card is shown in the figure below:

![Figure 5-6 SD card R1 response format](<RK_KU5P.assets/p75_img1.png>){#fig-5-6 width=56%}

As the figure above shows, the R1 response consists of 1 byte. The most significant bit is always 0, and each of the other bits is a flag []{#p76}for the corresponding state, active high. The R3 response format of the SD card is shown in the figure below:

![Figure 5-7 SD card R3 response format](<RK_KU5P.assets/p76_img1.png>){#fig-5-7 width=92%}

As the figure above shows, the R3 response consists of 5 bytes. The first byte returned is the R1 content introduced above, and the remaining bytes are the contents of the OCR (Operation Conditions Register).

![Figure 5-8 SD card R7 response format](<RK_KU5P.assets/p76_img2.png>){#fig-5-8 width=92%}

As the figure above shows, the R7 response consists of 5 bytes. The first byte returned is the R1 content introduced above, and the remaining bytes contain the SD card operating voltage information, the check byte and so on. The voltage range is a fairly important parameter; its details are as follows:

Bit\[11:8\]: operating voltage feedback.

0: undefined;

1: 2.7V\~3.6V;

2: low voltage;

4: reserved;

8: reserved;

Others: undefined.

### 5.1.2 Introduction to the SD Card Communication Flow {#ch5-s1-2}

Before normal read/write operations, the SD card must first be initialized so that it works in the expected operating mode. The SD card version 1.0 and version 2.0 protocols differ in the initialization process: only SD cards following the SD2.0 protocol support the CMD8 command, so an SD card that responds to this command can be identified as an SD2.0 card; otherwise it is an SD1.0 card or an MMC card. If there is no response to CMD8, the CMD55 + ACMD41 commands can be sent: if 0 is returned, an SD1.0 card has been initialized successfully; if an error is returned, the card is identified as an MMC card. Once it has been identified as an MMC card, the CMD1 command is sent to the card: if 0 is returned, the MMC card has been initialized successfully; otherwise the card is judged to be faulty.

Since most SD cards on the market follow the SD2.0 protocol, only the SD2.0 initialization flow is described below. The SD card mentioned below always refers to an SDHC card based on the SD 2.0 protocol. The detailed initialization steps are as follows:

1.  After the SD card has been powered up, the host FPGA first sends at least 74 synchronization clocks to the slave SD card. During this power-up synchronization the chip select CS pin and the MOSI pin must be high (the MOSI pin is high at all times except when a command or data is being sent);

2.  Pull the chip select CS pin low and send the command CMD0 (0x40) to reset the SD card; after the command has been sent, wait for the SD card to return its response data;

3.  []{#p77}After the SD card has returned its response data, first wait 8 clock cycles and then pull the chip select CS signal high, and evaluate the returned response data. If the returned data is the reset-complete signal 0x01 and chip select CS was low while the response was being received, the SD card has now entered SPI mode and the next step begins; if the returned value is anything else, step 2 is executed again;

4.  Pull the chip select CS pin low and send the command CMD8 (0x48) to query the version of the SD card (only SD2.0 cards support this command); after the command has been sent, wait for the SD card to return its response data;

5.  After the SD card has returned its response data, first wait 8 clock cycles and then pull the chip select CS signal high, and evaluate the returned response data. If the returned voltage range is 4'b0001, i.e. 2.7V\~3.6V, the SD card is a version 2.0 card and the next step follows; otherwise step 4 is executed again;

6.  Pull the chip select CS pin low and send the command CMD55 (0x77) to tell the SD card that the next command sent is an application-specific command; after the command has been sent, wait for the SD card to return its response data;

7.  After the SD card has returned its response data, first wait 8 clock cycles and then pull the chip select CS signal high, and evaluate the returned response data. If the returned data is the idle signal 0x01, the next step begins; otherwise step 6 is executed again.

8.  Pull the chip select CS pin low and send the command ACMD41 (0x69) to ask whether the SD card has finished initializing; after the command has been sent, wait for the SD card to return its response data;

9.  After the SD card has returned its response data, first wait 8 clock cycles and then pull the chip select CS signal high, and evaluate the returned response data. If the returned data is 0x00, initialization is complete; otherwise step 6 is executed again.

The power-up reset and initialization command timing of the SD card is shown in the figure below:

![Figure 5-9 SD card reset timing diagram](<RK_KU5P.assets/p77_img1.png>){#fig-5-9 width=88%}

![Figure 5-10 SD card initialization timing diagram](<RK_KU5P.assets/p77_img2.png>){#fig-5-10 width=82%}

At this point the SD card has completed the reset and initialization operations and moves on to read/write operations in SPI mode. Note the following:

[]{#p78}

During initialization of the SD card, the clock frequency of SPI\_CLK must not exceed 400KHz; after initialization is complete, the SPI\_CLK clock frequency is switched to the maximum clock frequency of the SD card. Although many SD cards on the market today support initialization at a faster clock frequency, the clock frequency during SD card initialization must not exceed 400KHz in order to stay compatible with more SD cards. The amount of data read from or written to the SD card at one time must be an integer multiple of 512 bytes, that is, the minimum amount of data for a read or write operation on the SD card is 512 bytes. The command CMD16 can be used to configure the data length of a single read/write operation so that each read or write transfers (n\*512) bytes (n≥1); the SD card read/write operations in this experiment use the default configuration of the SD card, i.e. 512 bytes per single read/write operation. Once the SD card has been initialized, it can be given a read/write test: data is first written to the SD card and then read back from it, and the correctness of the data is verified.

The write operation timing of the SD card is shown in the figure below:

![Figure 5-11 SD card write operation timing diagram](<RK_KU5P.assets/p78_img1.png>){#fig-5-11 width=92%}

The write operation flow of the SD card is as follows:

1.  Pull the chip select CS pin low and send the command CMD24 (0x58) to read a single data block (*sic*; CMD24 writes a single data block); after the command has been sent, wait for the SD card to return its response data;

2.  After the SD card has returned the correct response data 0x00, wait at least 8 clock cycles and then start sending the data token 0xfe;

3.  After the data token 0xfe has been sent, start sending the 512 bytes of data;

4.  When the data has been sent, send the 2-byte CRC check data. Since data is not CRC-checked in SPI mode, simply sending two 0xff bytes is enough;

5.  After the check data has been sent, wait for the SD card's response;

6.  After returning its response data the SD card enters the write-busy state (the MISO pin is low), during which no other operation is allowed. When the MISO pin is detected high, the SD card has left the write-busy state;

7.  Pull the CS pin high; after waiting 8 clock cycles, other operations are allowed.

[]{#p79}

The read operation timing of the SD card is shown in the figure below:

![Figure 5-12 SD card read operation timing diagram](<RK_KU5P.assets/p79_img1.png>){#fig-5-12 width=92%}

The read operation flow of the SD card is as follows:

1.  Pull the chip select CS pin low and send the command CMD17 (0x51) to read a single data block; after the command has been sent, wait for the SD card to return its response data;

2.  After the SD card has returned the correct response data 0x00, get ready to parse the data token 0xfe returned by the SD card;

3.  After the data token 0xfe has been parsed, receive the 512 bytes of data returned by the SD card;

4.  When the data has been parsed, receive the two-byte CRC check value. Since data is not CRC-checked in SPI mode, these two bytes can simply be ignored;

5.  After the check data has been received, wait 8 clock cycles;

6.  Pull the chip select CS pin high; after waiting 8 clock cycles, other operations are allowed.

### 5.1.3 SPI Communication Protocol {#ch5-s1-3}

The SD card read/write operations described above use the SPI mode of the SD card, that is, reads and writes are performed with the SPI protocol. SPI and IIC are both communication protocols commonly used on chips; compared with IIC, SPI offers a higher communication rate but occupies more pins. Next we look at the SPI protocol and its transfer timing.

SPI (Serial Peripheral interface) is a serial peripheral interface defined by Motorola. It is a high-speed, full-duplex, synchronous communication bus that needs only four signal lines to communicate, which simplifies the PCB layout. Precisely because it is so simple and easy to use, more and more chips now integrate the SPI communication protocol, such as FLASH memories and AD converters.

The principle of SPI communication is fairly simple. It works in master/slave fashion, usually with one master device (here the FPGA) and one or more slave devices (here the SD card). SPI communication needs four lines: SPI\_CS, SPI\_CLK, SPI\_MOSI and SPI\_MISO. SPI\_CS, SPI\_CLK and SPI\_MOSI are outputs from the master to the slave, while SPI\_MISO is an output from the slave to the master. SPI\_CS controls whether the chip is selected, that is, operations on the chip are valid only while the chip select signal is active (for the SD card it is active low); SPI\_CLK is the synchronization clock generated by the master and is used to synchronize the data; SPI\_MOSI and SPI\_MISO are the data pins on which the master sends and receives.

In general, SPI communication has 4 different modes. Each slave device is configured by its manufacturer to one of these modes at the factory, and the user is not allowed to change the mode. The master and the slave must communicate in the same mode, otherwise the data will be []{#p80}received incorrectly. The SPI communication mode is determined by CPOL (clock polarity) and CPHA (clock phase); the four communication modes are as follows:

Mode 0: CPOL = 0, CPHA = 0;

Mode 1: CPOL = 0, CPHA = 1;

Mode 2: CPOL = 1, CPHA = 0;

Mode 3: CPOL = 1, CPHA = 1.

CPOL controls the clock polarity of SPI\_CLK; the clock polarity variants are shown in the figure below:

![Figure 5-13 SPI\_CLK clock polarity](<RK_KU5P.assets/p80_img1.png>){#fig-5-13 width=92%}

When CPOL = 1, SPI\_CLK is high when idle, and the first clock edge after communication starts is a falling edge;

When CPOL = 1 (*sic*; CPOL = 0 is meant), the SPI clock signal SPI\_CLK is low when idle, and the first clock edge after communication starts is a rising edge. CPHA controls how the data is aligned with the clock; the timing diagrams for its different modes are shown in the figure below:

![Figure 5-14 Timing diagrams for the different CPHA modes](<RK_KU5P.assets/p80_img2.png>){#fig-5-14 width=92%}

As the figure above shows, when CPHA=1 the data starts to change on the first transition edge of the clock (rising or falling edge), which means the data is latched on the 2nd transition edge of the clock (the opposite of the first edge); when CPHA=0 the data has already changed and is stable before the first transition edge of the clock, which means the data is latched on the first transition edge of the clock.

For the SPI mode of the SD card, the SPI communication mode used is mode 3, i.e. CPOL=1, CPHA=1; in the SD card version 2.0 protocol the SPI\_CLK clock frequency can reach 50Mhz.

Some background on the FAT file system is also needed here. If the SD card read/write test, like an EEPROM test, only writes data, reads it back and verifies that it is correct, no FAT file system is needed. However, SD cards are often used to store and retrieve data on the Windows operating system, and they must use a FAT file system supported by Windows to work properly on a computer.

[]{#p81}

FAT (File Allocation Table) is a file system used by the Windows operating system; it has gone through three stages of development: FAT12, FAT16 and FAT32. The FAT file system uses the "cluster" as its data unit. A "cluster" consists of a group of consecutive sectors, and a sector consists of 512 bytes. The number of sectors in a cluster must be an integer power of 2, with a maximum of 64 sectors, i.e. 32KB (512Byte \* 64 = 32KB). All clusters are numbered starting from 2, every cluster has its own address number, and user files and directories are stored in clusters.

The basic structure of the FAT file system consists, in order, of: the partition boot record, the file allocation tables (FAT table 1 and FAT table 2), the root directory and the data area.

Partition boot record: the partition boot record area usually occupies the first sector of the partition, 512 bytes in total. It contains four parts: the BIOS parameter block BPB (BIOS Parameter Block), the disk signature table, the partition boot record code area and the end marker 0x55AA.

File allocation table (FAT table 1 and FAT table 2): files are stored on the disk in units of clusters, but the data of one file is not necessarily stored complete in one contiguous region of the disk; it is often split into several clusters. The FAT table records how the clusters of a stored file are linked to each other; this is the chained storage of files. The FAT16 file system uses 16 bits per cluster entry in the file allocation table, while the FAT32 file system uses 32 bits per entry; this is the most important difference between the two.

Root directory: the root directory gives the first cluster numbers of files or directories. In the FAT32 file system the location of the root directory is no longer fixed; it can be stored in any addressable cluster in the partition. However, since the root directory is usually the earliest directory table created (it is generated by formatting), what we see is almost always that the first cluster of the root directory immediately follows FAT2 and is the 1st cluster in the cluster area (i.e. cluster number 2).

Data area: the data area immediately follows the root directory; it is where files and other data are stored and occupies most of the disk space.

## 5.2 SD Card Hardware Design {#ch5-s2}

The RK KU5P development board has one SD card slot for inserting an SD card; its schematic is shown in the figure below:

![Figure 5-15 SD card interface schematic](<RK_KU5P.assets/p81_img1.png>){#fig-5-15 width=62%}

This experiment uses only the SPI mode of the SD card, so only the SD\_D3 (SPI\_CS), SD\_CMD (SPI\_MOSI), SD\_CLK (SPI\_SCK) and SD\_D0 (SPI\_MISO) pins are used; the other two pins are used in the SDIO mode of the SD card.

[]{#p82}

## 5.3 Experiment Objective {#ch5-s3}

After power-up, press key KEY2: a number is incremented by 1 and written to the SD card, then the data is read back and the current value is shown in binary on the LEDs.

## 5.4 Program Design Approach {#ch5-s4}

From the SD card initialization, write operation and read operation described above we know that these three operations of the SD card are independent of each other and cannot run at the same time. A state machine can therefore be used to control the commands sent to the SD card; this serves as the PHY layer of the SD card, and below the PHY layer sits the SPI driver. The overall logic is shown in the figure below:

![Figure 5-16 SD card interface schematic (*sic*; the figure shows the overall logic block diagram)](<RK_KU5P.assets/p82_img1.png>){#fig-5-16 width=81%}

The sd\_card\_wr\_rd module contains a state machine that first completes the SD card initialization. The figure below is the initialization state-transition diagram of the module: first the CMD0 command is sent, then the CMD8 command, then CMD55, followed by ACMD41 and CMD16. If the responses are correct, the SD card initialization is complete and the module waits for sector read/write commands for the SD card.

![Figure 5-17 SD card initialization flow](<RK_KU5P.assets/p82_fig1.svg>){#fig-5-17 width=97%}

It then waits for a sector read/write instruction and completes the sector read/write operation. The figure below is the read/write state-transition diagram of the module.

![Figure 5-18 SD card read/write flow](<RK_KU5P.assets/p82_img2.png>){#fig-5-18 width=92%}

[]{#p83}

Two parameters are defined in this module: the SD card initialization process must first use a slow clock to send the commands and configuration, and after initialization has succeeded a fast clock is used for data reads and writes.

```verilog
parameter  SPI_LOW_SPEED_DIV = 248, // spi clk speed = clk speed /((SPI_LOW_SPEED_DIV + 2) * 2 )
parameter  SPI_HIGH_SPEED_DIV = 0 // spi clk speed = clk speed /((SPI_HIGH_SPEED_DIV + 2) * 2 )
```

The sd\_card\_cmd module mainly implements the basic SD card command operations, as well as the 88-cycle clock for power-up initialization (*sic*; [Figure 5-19](#fig-5-19) shows 80 SPI clocks and [section 5.1.2](#ch5-s1-2) requires at least 74). The state machine for the data block commands and for reading and writing is shown below.

![Figure 5-19 SD card read/write state machine](<RK_KU5P.assets/p83_img1.png>){#fig-5-19 width=92%}

As mentioned at the very beginning of the SD card introduction, when the master device writes a command to the SD card, the two most significant bits, bits 47\~46, must be "01", which marks the start of command transmission. The code therefore always ORs the high eight bits of the 48-bit command with hexadecimal 0x40 and writes the result, which guarantees that the data written meets the design requirement.

The SPI\_Master\_Driver module mainly reads and writes one SPI byte. When the SPI state machine is in IDLE and detects that the wr\_req signal is high, it generates 8 DCLK cycles and shifts the datain data out onto the MOSI signal line, most significant bit first. This driver is fairly simple and is a general-purpose module, so it is not described in detail here.

This part has a lot of code; to save space the code is not reproduced here. If you are interested, you can simulate the code to examine its logic.

## 5.5 SD Card Read/Write Experiment Simulation {#ch5-s5}

Following the initialization process described in [section 5.1.2](#ch5-s1-2), the whole SD card is initialized by the FPGA master in the order CMD 0, CMD 8, CMD55, CMD 41, CMD16. While sending the commands, the master uses the returned ACK status to judge whether the current initialization CMD command is correct. The input data parsed by the SD card model is shown in the figure below:

![Figure 5-20 Data parsed by the SD card model](<RK_KU5P.assets/p83_img2.png>){#fig-5-20 width=92%}

As the figure above shows, every CMD command sent is parsed and answered back to the SPI master in the SD card response format. When the responses to all the commands have been received by the master, initialization is complete, and at the same time the initial signal of the TOP layer is pulled high, indicating that the SD card has been initialized, as shown in the figure below:

[]{#p84}

![Figure 5-21 SD card initialization complete](<RK_KU5P.assets/p84_img1.png>){#fig-5-21 width=92%}

The simulation model only verifies the SD card initialization process and does not verify reading and writing the SD card. Interested readers can extend this SD card model to verify reading and writing as well.

## 5.6 Adding Pin Constraints {#ch5-s6}

Because the clock is a 50M clock generated by one MMCM stage, no timing constraint is needed; only the pins have to be constrained. The MISO pin of the SD card has to be pulled low in the idle state (*sic*; the constraint below is a pull-up, which holds the pin high when idle), and there is no pull-up resistor on the hardware, so a pull-up constraint has to be applied to the FPGA pin. The constraint is shown in the figure below:

![Figure 5-22 Constraining the MISO pin returned by the SD card as pull-up](<RK_KU5P.assets/p84_img2.png>){#fig-5-22 width=92%}

The constraint file looks as shown in the figure below:

```tcl
# system clk
set_property PACKAGE_PIN T24 [get_ports i_sys_clk_p]
set_property IOSTANDARD DIFF_SSTL12 [get_ports i_sys_clk_p]

set_property PACKAGE_PIN K10 [get_ports rst_n]
set_property IOSTANDARD LVCMOS33 [get_ports rst_n]

set_property IOSTANDARD LVCMOS33 [get_ports key]
set_property PACKAGE_PIN K9 [get_ports key]

# SD card
set_property PACKAGE_PIN Y15 [get_ports sd_dclk]
set_property PACKAGE_PIN AB14 [get_ports sd_miso]
set_property PACKAGE_PIN AA15 [get_ports sd_mosi]
set_property PACKAGE_PIN AB15 [get_ports sd_ncs]

set_property IOSTANDARD LVCMOS33 [get_ports sd_dclk]
set_property IOSTANDARD LVCMOS33 [get_ports sd_miso]
set_property IOSTANDARD LVCMOS33 [get_ports sd_mosi]
set_property IOSTANDARD LVCMOS33 [get_ports sd_ncs]
set_property PULLUP true [get_ports sd_miso]

# LED
set_property PACKAGE_PIN H11 [get_ports {led[3]}]
set_property PACKAGE_PIN G11 [get_ports {led[2]}]
set_property PACKAGE_PIN J9 [get_ports {led[1]}]
set_property PACKAGE_PIN H9 [get_ports {led[0]}]

set_property IOSTANDARD LVCMOS33 [get_ports {led[3]}]
set_property IOSTANDARD LVCMOS33 [get_ports {led[2]}]
set_property IOSTANDARD LVCMOS33 [get_ports {led[1]}]
set_property IOSTANDARD LVCMOS33 [get_ports {led[0]}]
```

[Figure 5-23 Pull-up constraint in the XDC file (the original figure is a screenshot of the XDC file in which line 21, the PULLUP line, is boxed)]{#fig-5-23}

After the constraints are done, some debug signals can be added, for example the initialization-done signal, to check whether the SD card has been initialized.

[]{#p85}

## 5.7 Verification on the Board {#ch5-s7}

Once the constraints of the whole FPGA project are complete, the Bit file can be generated for verification on the board. After the Bit file has been generated, check whether there are any timing errors; as you can see, this design has no timing errors, as shown in the figure below:

![Figure 5-24 Compilation results](<RK_KU5P.assets/p85_img1.png>){#fig-5-24 width=92%}

After downloading the code, keep the reset key held down, trigger on the rising edge of the initial signal, and then release the rst key; you can see that the SD card has been initialized successfully, as shown in the figure below:

![Figure 5-25 SD card initialized successfully](<RK_KU5P.assets/p85_img2.png>){#fig-5-25 width=92%}

Then press the key button: you can see the led lights blink as the key is pressed, and at the same time the LED output state can be observed in the ILA. The initial output state is shown in the figure below:

![Figure 5-26 Initial LED output](<RK_KU5P.assets/p85_img3.png>){#fig-5-26 width=92%}

After the key is pressed, the output is as shown in the figure below:

![Figure 5-27 State changed after the key is pressed](<RK_KU5P.assets/p85_img4.png>){#fig-5-27 width=92%}

The LED states show that the initialization and read/write test of the whole SD card work correctly.

[]{#p86}

## 5.8 Notes {#ch5-s8}

Note that after the SD card has been read and written via SPI, the card cannot simply be partitioned again directly, and a quick format does not work either. It can only be force-cleared with an SD card tool (see the 15eg factory tutorial on how to burn the factory image) and then partitioned under Linux before it can be used normally, as shown in the figures below:

![Figure 5-28 SD card shown in the Ubuntu Disks tool](<RK_KU5P.assets/p86_img1.jpg>){#fig-5-28 width=92%}

![Figure 5-29 Deleting all partitions of the SD card](<RK_KU5P.assets/p86_img2.png>){#fig-5-29 width=92%}

[]{#p87}

# Chapter 6. DDR4 Read/Write Experiment over the AXI Bus {#ch6}

DDR4 SDRAM (Double-Data-Rate Fourth Generation Synchronous Dynamic Random Access Memory, DDR4 SDRAM for short) is a high-speed dynamic random-access memory. It belongs to the SDRAM family of memory products, offers higher performance and a lower voltage than DDR3 SDRAM, and is widely used as working memory in computers. In this experiment we use the Xilinx MIG IP core to show you how to drive the DDR4 chips and implement simple read and write functions.

## 6.1 Introduction to MIG {#ch6-s1}

The development board carries two Micron DDR4 chips, part number MT40A512M16LY-062E. Let us take a brief look at this on-board DDR4 chip.

![Figure 6-1 DDR4 block diagram](<RK_KU5P.assets/p87_img1.png>){#fig-6-1 width=92%}

From the figure above we can see that the row address of this DDR4 chip is 16 bits wide and the column address is 10 bits wide, and the whole storage area is divided into two BANK groups, each made up of 4 sub-BANKs, so the capacity of the whole DDR4 chip is 2\^16\*2\^10\*8\*16bit=512M\*16bit. Compared with DDR3, DDR4 also changes the command pins: DDR4 drops the familiar enable WE, column activate CAS and row activate RAS command pins and instead multiplexes these three command pins with address lines A14, A15 and A16. In addition, addressing no longer goes directly to a BANK; first a BANK group is addressed, and then a particular sub-BANK within that BANK group is found. Data throughput uses 8n prefetch, so on the user side data is read and written in amounts of 16bit\*8=128bit (note that although the prefetch is 8n, each transfer on the IO pins is still 16 bits, because there are only 16 data lines; how the 8n prefetch is achieved has to do with the DDR4's internal double-edge sampling, FIFO buffering and write-data logic structure).

Because DDR4 timing is very complex, writing DDR4 controller code directly would be a huge amount of work, and its performance would be hard to guarantee. It is worth noting that Vivado comes with a DDR4 controller IP core, so users can read and write DDR4 directly with the help of the IP core, which greatly reduces the difficulty of DDR4 development. This experiment uses the Xilinx MIG (Memory Interface Generators) IP core to implement a DDR4 read/write test.

The MIG IP core is an IP developed by Xilinx for DDR memories. It integrates a memory controller module that implements the control flow of DDR read and write operations; the figure below is the block diagram of the MIG IP core. The MIG IP core exposes two groups of interfaces. On the left is the user interface, i.e. the interface through which the user (FPGA) interacts with MIG; only by fully mastering these interfaces can the user []{#p88}operate MIG. On the right is the DDR physical chip interface, which generates the actual operation timing and drives the chip pins directly; on this side the user is only responsible for assigning the correct pins and does not need to care about anything else.

![Figure 6-2 MIG IP core block diagram](<RK_KU5P.assets/p88_img1.png>){#fig-6-2 width=86%}

With this IP core the user can read and write DDR4 without being familiar with the detailed DDR4 read/write control timing. Of course, the user must master the operation timing of the user interface side and write the code strictly according to that timing; only then can DDR4 be read and written correctly. Before looking at the timing in detail, you need to know the related signal definitions. The figure below gives the signals of the MIG IP core user interface and their descriptions.

![Figure 6-3 MIG IP core user interface signal definitions](<RK_KU5P.assets/p88_img2.png>){#fig-6-3 width=66%}

[]{#p89}

The MIG IP core has 26 ports on the user side in total. Of course, the user does not need to care about all of the signals, only about the few groups of important signals used in this experiment. These signals are explained one by one below and presented in a table. To stay consistent with the official documentation, the signal directions given in the table are referenced to the MIG IP core; for example, a signal whose direction is defined as output in the table is actually an input from the point of view of the user side (FPGA).

```{=typst}
#[
#show figure: set block(breakable: true)
#show figure.where(kind: table): set figure.caption(position: top)
#set text(hyphenate: false)
#set par(justify: false)
#figure(
  kind: table,
  caption: [Table 6-1 Partial signal definitions of the MIG IP core user interface],
  table(
    columns: (40%, 13%, 47%),
    stroke: 0.5pt,
    align: (center + horizon, center + horizon, center + horizon),
    table.header([Signal name], [Direction], [Port description]),
    [ui\_clk], [output], [User clock, output by the MIG IP core],
    [ui\_clk\_sync\_rst], [output], [Reset, provided by the MIG IP core, active high],
    [init\_calib\_complete], [output], [Initialization complete: indicates that the DDR4 chip has finished initialization, active high],
    [app\_en], [input], [MIG IP core command write enable, active high. This signal must be driven high when writing a command],
    [app\_cmd\[2:0\]], [input], [Read/write control command \ Read: 001; write: 000. Other values are reserved.],
    [app\_rdy], [output], [The MIG IP core is ready to accept read/write commands, active high.],
    [app\_wdf\_wren], [input], [MIG IP core data write enable, active high. This signal must be driven high when writing data.],
    [app\_wdf\_rdy], [output], [The MIG IP core is ready to accept data, active high.],
    [app\_wdf\_end], [input], [The current clock is the last clock of the burst write, active high.],
    [app\_wdf\_data\u{200b}\[APP\_DATA\_WIDTH-1:0\]], [input], [User write data input],
    [app\_rd\_data \[APP\_DATA\_WIDTH–1:0\]], [output], [Used by the user to read the data sent by the IP core],
    [app\_rd\_data\_valid], [output], [Read data valid signal, active high.],
    [app\_en], [input], [MIG IP core command write enable, active high. This signal must be driven high when writing a command],
  ),
) <tbl-6-1>
]
```

The last row of the table repeats app\_en, as in the original.

The above are the signals the user needs; please look up the other signals yourself.

Both DDR4 reads and writes include a command write operation: the value of the command (app\_cmd) for a write operation is 0, and the value of app\_cmd for a read operation is 1. First let us look at the command write timing, shown in the figure below. First check app\_rdy: when it is high, the IP core is ready to accept commands and can receive a user command. In the current clock drive app\_en high and at the same time send the command (app\_cmd) and the address (app\_addr); the command and address are then written.

![Figure 6-4 MIG IP command write timing](<RK_KU5P.assets/p89_img1.png>){#fig-6-4 width=75%}

[]{#p90}

Next let us look at the data write timing, shown in the figure below.

![Figure 6-5 Non-back-to-back write timing](<RK_KU5P.assets/p90_img1.png>){#fig-6-5 width=92%}

As shown in the figure above, the write data is written correctly in all three of the following cases:

1.  the write data timing and the write command timing occur in the same clock cycle;

2.  the write data timing is one clock cycle earlier than the write command timing;

3.  the write data timing is delayed by at most two clock cycles after the write command timing.

Based on the figure above, the write timing can be summarized as follows. First check app\_wdf\_rdy: when this signal is high, the IP core is ready to accept data and can receive the data sent by the user. In the current clock drive the write enable (app\_wdf\_wren) high and present the write data (app\_wdf\_data). Together with the issued write command, this successfully writes the data to the IP core. There is also a signal app\_wdf\_mask, which is used to mask the data being written: when it is high the corresponding byte is masked, and when it is 0 (the default) no byte is masked.

It should be pointed out here that DDR4 read and write operations can both be divided into two cases: back-to-back and non-back-to-back. Back-to-back means that reads or writes proceed continuously on every clock with no gaps in between; non-back-to-back means reads and writes that are not continuous.

Back-to-back writes also come in three cases; the only difference is that there is no maximum delay limit, as shown in the figure below.

[]{#p91}

![Figure 6-6 Back-to-back write timing](<RK_KU5P.assets/p91_img1.png>){#fig-6-6 width=92%}

Next let us look at reading data, shown in the figure below:

![Figure 6-7 Read timing](<RK_KU5P.assets/p91_img2.png>){#fig-6-7 width=92%}

The read timing is fairly simple: after issuing a read command, the user only has to wait for the data valid signal (app\_rd\_data\_valid) to go high; when it is high, the data on the data bus is valid returned data. Note that after the read command is issued, the valid read data appears on the data bus only several cycles later. The back-to-back read case is shown in the figure below.

![Figure 6-8 Back-to-back read timing](<RK_KU5P.assets/p91_img3.png>){#fig-6-8 width=92%}

Note that during continuous reads, the order of the data read corresponds to the order of the requested commands/addresses. In []{#p92}normal use of DDR4, to maximize DDR4 efficiency and take full advantage of burst writes, non-back-to-back operation is rarely used and back-to-back operation is used much more. The read and write operations in this chapter's experiment are based on back-to-back mode.

## 6.2 Hardware Design {#ch6-s2}

The DDR4 hardware schematic is shown in the figure below. The PCB design follows the Xilinx DDR4 hardware design rules completely, with strict length matching and impedance control, to ensure reliable transmission of the high-speed signals. There are 2 DDR4 chips here; only one is shown.

![Figure 6-9 DDR4 hardware schematic](<RK_KU5P.assets/p92_img1.jpg>){#fig-6-9 width=92%}

## 6.3 Introduction to the AXI Bus {#ch6-s3}

AXI4 is relatively complex, but Xilinx FPGA and SoC developers must master it; for ZYNQ developers, the author recommends being able to modify existing template code. For the details of the AXI protocol, see the Xilinx UG761 AXI Reference Guide. Here we take only a brief look at it.

AXI4 uses a READY/VALID handshake mechanism: before the master and slave modules exchange data, they first handshake on each of the data and address channels used by the operation. The basic operation is that transfer sender A waits for the READY signal of transfer receiver B, and then A sends the data together with the VALID signal to B; this is a typical handshake mechanism.

[]{#p93}

![Figure 6-10 AXI handshake mechanism](<RK_KU5P.assets/p93_img1.png>){#fig-6-10 width=80%}

The AXI bus is divided into five channels:

- Read address channel, containing the ARVALID, ARADDR, ARREADY signals;
- Write address channel, containing the AWVALID, AWADDR, AWREADY signals;
- Read data channel, containing the RVALID, RDATA, RREADY, RRESP signals;
- Write data channel, containing the WVALID, WDATA, WSTRB, WREADY signals;
- Write response channel, containing the BVALID, BRESP, BREADY signals;
- System channel, containing the ACLK, ARESETN signals.

Here ACLK is the AXI bus clock and ARESETN is the AXI bus reset signal, active low; the read/write data and read/write address signals are all 32 bits wide; READY and VALID are the handshake signals of the corresponding channel; each bit of the WSTRB signal corresponds to one valid data byte of WDATA, so WSTRB is 32bit/8=4bit wide; BRESP and RRESP are the write response signal and the read response signal respectively, both 2 bits wide, where 0 means success and any other value is an error.

A read proceeds as follows: the master and the slave handshake on the read address channel and transfer the address, then they handshake on the read data channel and transfer the data read together with the response of the read operation; signals are valid on the rising clock edge. As shown in the figure:

![Figure 6-11 AXI read communication flow](<RK_KU5P.assets/p93_img2.jpg>){#fig-6-11 width=58%}

A write proceeds as follows: the master and the slave handshake on the write address channel and transfer the address, then they handshake on the write data channel and transfer the data being written (*sic*; the original says "the read content"), and finally they handshake on the write response channel and transfer the write response data; signals are valid on the rising clock edge. As shown in the figure:

[]{#p94}

![Figure 6-12 AXI write communication flow](<RK_KU5P.assets/p94_img1.jpg>){#fig-6-12 width=47%}

When we are not good at writing some kinds of FPGA code, we often borrow other people's code or use an IP core. Here the author found AXI master code on GitHub, at <https://github.com/aquaxis/IPCORE/tree/master/aq_axi_vdma>. This project is a self-written VDMA and contains a lot of code worth referring to. The author mainly uses the aq\_axi\_master.v code from it for AXI master read and write operations. Borrowing other people's code can sometimes save a lot of time, but if you borrow it without understanding it, problems are hard to solve when they appear. For details see the aq\_axi\_master.v code, which has been partly modified.

## 6.4 Experiment Task {#ch6-s4}

The task of this experiment is to generate test data with a test module, convert the test data to the AXI4 bus, and finally write the data into the MIG IP over the AXI bus. That is, test data is first written into the DDR4 memory, and after writing, the data at this range of memory addresses is read back. If initialization succeeds, LED 1 stays on, otherwise it is off; if a value read back is wrong, LED 2 stays on, and if there are no errors LED 2 is off.

## 6.5 Program Design {#ch6-s5}

### 6.5.1 MIG IP Configuration {#ch6-s5-1}

This section describes how to configure the MIG IP core. First create a new project in Vivado; in this experiment it is named DDR 4. Then click IP Catalog under the Project Manager view to open the IP Catalog. Enter MIG in the search bar; the MIG IP cores appear. Find DDR4 SDRAM (MIG), as shown in the figure below:

[]{#p95}

![Figure 6-13 Searching for the MIG IP](<RK_KU5P.assets/p95_img1.png>){#fig-6-13 width=92%}

Double-click DDR4 SDRAM (MIG) to open it, and configure the following parts:

![Figure 6-14 Configuring the MIG IP](<RK_KU5P.assets/p95_img2.png>){#fig-6-14 width=92%}

The figure above shows the Basic configuration page of the MIG IP core. Here we explain several important configuration items:

Component Name: the name of the MIG IP core; you can keep the default or choose a name yourself.

Mode and Interface: the controller mode and interface options; you can select the AXI4 interface or the normal mode, and the corresponding PHY components are generated (for details see the official document PG150).

Memory Device Interface Speed: the IO bus speed of the on-board DDR4 chip; the KU5P chip supports at most 750ps (1333MHz).

[]{#p96}

PHY to controller clock frequency ratio: the user clock division ratio. Only 4:1 can be selected here, so the user clock frequency in this experiment is one quarter of the DDR4 chip drive clock frequency, i.e. 333.25MHz.

Specify MMCM M and D on Advanced Clocking Page to calculate Ref Clk: special reference clock selection. If the reference clock frequency is not listed in the "Reference input Clock Speed" option list, this option can be enabled; once it is enabled, the Reference input Clock Speed clock can be set by configuring the values of M and D on the Advanced Clocking configuration page, and the special reference clock frequency you want is calculated with the formula.

Reference input Clock Speed: the reference clock; this experiment selects 5000ps (the reference clock frequency is kept the same as the system clock frequency, i.e. 200MHz).

Controller Options: the controller configuration section. If you use one of the DDR4 chips built into the MIG IP core, you only need to select the corresponding DDR4 part number, or a similar part number, in the Memory Part field. For example, the on-board DDR4 chip is the MT40A512M16LY-062E, but what we actually select in MIG is the MT40A512M16HA-075E. If the DDR4 chip you use is not in the default configurations of the MIG IP core and no similar part number is available, you have to define the DDR4 chip's parameter file by hand; in that case enable the custom part (Enable Custom Parts Data File) and then load the configuration file (Custom Parts Data File).

Memory Options: configures the burst length and the CAS latency; keep the defaults here (if you need to change them, see the DDR4 chip datasheet).

Configuration: the DDR4 component type. Components means DDR4 chips; the other entries are memory modules. This experiment works with chips, so select Components.

Slot: when a memory module is selected as the DDR4 type, the number of slots can be selected. This experiment works with chips, so only a single slot can be selected.

IO Memory Voltage: the IO voltage level; select 1.2V here.

Data Width: the data width; the DDR4 chip data width used in this experiment is 32 bits.

ECC: settings related to ECC error correction.

Force Read and Write commands to use AutoPrecharge when Column Address bitA3 is asserted high: forces auto-precharge when column address bit A3 is driven high.

Enable AutoPrecharge Input: enables the auto-precharge input port.

Enable User Refresh and ZQCS Input: enables the ZQCS refresh input ports.

The corresponding widths also have to be set under AXI Options; the width values depend on the program design, and you can also refer to the official PG150 document for the design. The settings used here are shown in the figure below:

![Figure 6-15 Configuring the AXI interface](<RK_KU5P.assets/p96_img1.png>){#fig-6-15 width=92%}

Keep the defaults on the remaining pages. Finally, let us look at the IO Planning and Design Checklist page, as shown in the figure below:

[]{#p97}

![Figure 6-16 IP core configuration page](<RK_KU5P.assets/p97_img1.jpg>){#fig-6-16 width=92%}

The IO Planning and Design Checklist page tells us that the way DDR4 IO pins are assigned has changed: unlike DDR3 before, the pins no longer have to be assigned inside the MIG IP core; for DDR4 the pins can be assigned in the IO Planning window (or by writing the XDC file directly).

### 6.5.2 Brief Code Walkthrough {#ch6-s5-2}

If an AXI master were used directly to read and write the DDR4 chips, the large number of AXI master signals would make reading and writing complicated. A burst read/write module is therefore used here, which turns the complex AXI protocol into a generic read/write module. The main function of this module is to convert burst reads and writes into the AXI protocol. It is not complicated overall: it mainly maps each burst, according to its length, onto the AXI protocol. If you are interested, you can read it yourself; it is not explained in detail here.

After DDR4 initialization completes and the design is in the initialization-complete state, it starts generating test data continuously; the data is then written onto the AXI bus and, over the AXI bus, into the DDR4 chips.

The test program mainly implements DDR burst read and burst write. The program generates the read/write request signals, the addresses and the test data, and checks whether the data read and written are correct; the burst data length here is 128. If DDR read/write data is wrong (the data written and the data read back do not match), the error signal goes high and the LED assigned to it lights up.

## 6.6 DDR Read/Write Simulation Experiment {#ch6-s6}

DDR4 simulation needs a DDR4 simulation model, which can be obtained from the official example design. If the DDR4 IP core is configured correctly, in this experiment you can simply click the IP to generate an example project, find the simulation TB files in the example project, copy all of the TB files directly into your own simulation files, and replace the simulation object in them with the top level of your own project.

1.  Right-click the DDR IP and select "Open IP Example Design...", as shown in the figure below:

    []{#p98}

    ![Figure 6-17 Opening the DDR IP example design](<RK_KU5P.assets/p98_img1.png>){#fig-6-17 width=74%}

2.  In the dialog that pops up, just choose the save location. Then, in the saved path, copy all files in the imports folder into your own simulation path, as shown in the figure below:

    ![Figure 6-18 Copying the simulation files into your own simulation folder](<RK_KU5P.assets/p98_img2.jpg>){#fig-6-18 width=92%}

3.  Add all of the above files to the project in Vivado. Then, in the file "sim\_tb\_top.sv", comment out the code under the comment "FPGA Memory Controller instantiation" and add the top level of your own code, as shown in the figure below:

    []{#p99}

    ```verilog
    ddr4_top ddr4_top
    (
      .c0_ddr4_act_n            (c0_ddr4_act_n    ),
      .c0_ddr4_adr              (c0_ddr4_adr      ),
      .c0_ddr4_ba               (c0_ddr4_ba       ),
      .c0_ddr4_bg               (c0_ddr4_bg       ),
      .c0_ddr4_cke              (c0_ddr4_cke      ),
      .c0_ddr4_odt              (c0_ddr4_odt      ),
      .c0_ddr4_cs_n             (c0_ddr4_cs_n     ),
      .c0_ddr4_ck_t             (c0_ddr4_ck_t_int ),
      .c0_ddr4_ck_c             (c0_ddr4_ck_c_int ),
      .c0_ddr4_reset_n          (c0_ddr4_reset_n  ),
      .c0_ddr4_dm_dbi_n         (c0_ddr4_dm_dbi_n ),
      .c0_ddr4_dq               (c0_ddr4_dq       ),
      .c0_ddr4_dqs_t            (c0_ddr4_dqs_t    ),
      .c0_ddr4_dqs_c            (c0_ddr4_dqs_c    ),

        //Differential system clocks
      .c0_sys_clk_p             (c0_sys_clk_p),
      .c0_sys_clk_n             (c0_sys_clk_n),
      .error                    (),
      .c0_init_calib_complete   (c0_init_calib_complete),
      .sys_rst                  (sys_rst)
    );
      // example_top
      //   u_example_top
      //   (
      //    .sys_rst           (sys_rst),

      //    .c0_data_compare_error  (c0_data_compare_error),
      //    .c0_init_calib_complete (c0_init_calib_complete),
      //    .c0_sys_clk_p           (c0_sys_clk_p),
      //    .c0_sys_clk_n           (c0_sys_clk_n),

      //    .c0_ddr4_act_n          (c0_ddr4_act_n),
      //    .c0_ddr4_adr            (c0_ddr4_adr),
      //    .c0_ddr4_ba             (c0_ddr4_ba),
      //    .c0_ddr4_bg             (c0_ddr4_bg),
      //    .c0_ddr4_cke            (c0_ddr4_cke),
      //    .c0_ddr4_odt            (c0_ddr4_odt),
      //    .c0_ddr4_cs_n           (c0_ddr4_cs_n),
      //    .c0_ddr4_ck_t           (c0_ddr4_ck_t_int),
      //    .c0_ddr4_ck_c           (c0_ddr4_ck_c_int),
      //    .c0_ddr4_reset_n        (c0_ddr4_reset_n),
      //    .c0_ddr4_dm_dbi_n       (c0_ddr4_dm_dbi_n),
      //    .c0_ddr4_dq             (c0_ddr4_dq),
      //    .c0_ddr4_dqs_c          (c0_ddr4_dqs_c),
      //    .c0_ddr4_dqs_t          (c0_ddr4_dqs_t)
      //    );
    ```

    [Figure 6-19 Modifying the instantiation part of the official example (the original figure is a VS Code screenshot of lines 216-265 of sim\_tb\_top.sv; lines 240-264 are boxed with the note "Comment out the official example and connect the signals to your own top level", and c0\_data\_compare\_error on line 245 is highlighted)]{#fig-6-19}

    Note also that the official simulation uses an active-high reset, whereas the whole logic needs an active-low reset, so the reset logic below has to be modified, as shown in the figure below:

    []{#p100}

    ```verilog
    //**************************************************************************//
    // Reset Generation
    //**************************************************************************//
    initial begin
        sys_rst = 1'b1;
        #200
        sys_rst = 1'b0;
        en_model = 1'b0;
        #5 en_model = 1'b1;
        #200;
        sys_rst = 1'b1;
        #100;
    end
    ```

    [Figure 6-20 Modifying the reset part of the official example (the original figure is a VS Code screenshot of the "Reset Generation" block of sim\_tb\_top.sv)]{#fig-6-20}

4.  Once the above modifications are done, the simulation can be started. After waiting for a while the simulation is running. There are many signals in it; look mainly at the part that converts the burst signals to AXI: if this part is correct, DDR read/write basically has no problems. The read/write is shown in the figure below:

    ![Figure 6-21 DDR write mechanism](<RK_KU5P.assets/p100_img2.png>){#fig-6-21 width=92%}

    From the figure above the operating mechanism of the whole controller can basically be seen: once DDR4 initialization succeeds, data is written first. Because the simulation takes a very long time, only the write part was simulated here; the read part is captured directly on the board with the ILA.

## 6.7 Adding Pin Constraints {#ch6-s7}

After the simulation is done, you can add some debug probes (*sic*; the original says "add some simulation"), for example probes on the initialization signal, the read/write signals and other signals, to test whether the data is correct. How to add debug constraints has already been covered at length earlier, so it is not repeated here. The signals added are as follows:

[]{#p101}

```verilog
(*mark_debug="true"*)wire            wr_burst_data_req    ;
(*mark_debug="true"*)wire            wr_burst_finish      ;
(*mark_debug="true"*)wire            rd_burst_finish      ;
(*mark_debug="true"*)wire            rd_burst_req         ;
(*mark_debug="true"*)wire            wr_burst_req         ;
(*mark_debug="true"*)wire[9:0]       rd_burst_len         ;
(*mark_debug="true"*)wire[9:0]       wr_burst_len         ;
(*mark_debug="true"*)wire[31:0]      rd_burst_addr        ;
(*mark_debug="true"*)wire[31:0]      wr_burst_addr        ;
(*mark_debug="true"*)wire            rd_burst_data_valid  ;
(*mark_debug="true"*)wire[63 : 0]    rd_burst_data        ;
(*mark_debug="true"*)wire[63 : 0]    wr_burst_data        ;
```

[Figure 6-22 Adding debug signals (the original figure is a VS Code screenshot)]{#fig-6-22}

After the debug signals have been added, the DDR pins can be constrained. The pin constraints are shown in the figure below:

```tcl
# RST PIN
set_property PACKAGE_PIN K9 [get_ports sys_rst_n]
set_property IOSTANDARD LVCMOS33 [get_ports sys_rst_n]

set_property PACKAGE_PIN G11 [get_ports {led[1]}]
set_property PACKAGE_PIN H11 [get_ports {led[0]}]
set_property IOSTANDARD LVCMOS33 [get_ports {led[1]}]
set_property IOSTANDARD LVCMOS33 [get_ports {led[0]}]

set_property PACKAGE_PIN T24 [get_ports sys_clk_p]

set_property PACKAGE_PIN AC26 [get_ports {c0_ddr4_dqs_t[0]}]
set_property PACKAGE_PIN AA22 [get_ports {c0_ddr4_dqs_t[1]}]
set_property PACKAGE_PIN AC18 [get_ports {c0_ddr4_dqs_t[2]}]
set_property PACKAGE_PIN AB17 [get_ports {c0_ddr4_dqs_t[3]}]

set_property PACKAGE_PIN AE25 [get_ports {c0_ddr4_dm_dbi_n[0]}]
set_property PACKAGE_PIN AE22 [get_ports {c0_ddr4_dm_dbi_n[1]}]
set_property PACKAGE_PIN AD20 [get_ports {c0_ddr4_dm_dbi_n[2]}]
set_property PACKAGE_PIN Y20 [get_ports {c0_ddr4_dm_dbi_n[3]}]

set_property PACKAGE_PIN P19 [get_ports c0_ddr4_reset_n]
set_property PACKAGE_PIN R23 [get_ports c0_ddr4_odt]
set_property PACKAGE_PIN P25 [get_ports c0_ddr4_cs_n]
set_property PACKAGE_PIN V24 [get_ports c0_ddr4_ck_t]
set_property PACKAGE_PIN P24 [get_ports c0_ddr4_act_n]
set_property PACKAGE_PIN R22 [get_ports c0_ddr4_bg]
set_property PACKAGE_PIN P20 [get_ports c0_ddr4_cke]
# DDR ADDR PIN
set_property PACKAGE_PIN Y22  [get_ports {c0_ddr4_adr[0]}]
set_property PACKAGE_PIN Y25  [get_ports {c0_ddr4_adr[1]}]
set_property PACKAGE_PIN W23  [get_ports {c0_ddr4_adr[2]}]
set_property PACKAGE_PIN V26  [get_ports {c0_ddr4_adr[3]}]
set_property PACKAGE_PIN R26  [get_ports {c0_ddr4_adr[4]}]
set_property PACKAGE_PIN U26  [get_ports {c0_ddr4_adr[5]}]
set_property PACKAGE_PIN R21  [get_ports {c0_ddr4_adr[6]}]
set_property PACKAGE_PIN W25  [get_ports {c0_ddr4_adr[7]}]
set_property PACKAGE_PIN R20  [get_ports {c0_ddr4_adr[8]}]
set_property PACKAGE_PIN Y26  [get_ports {c0_ddr4_adr[9]}]
set_property PACKAGE_PIN R25  [get_ports {c0_ddr4_adr[10]}]
set_property PACKAGE_PIN V23  [get_ports {c0_ddr4_adr[11]}]
set_property PACKAGE_PIN AA24 [get_ports {c0_ddr4_adr[12]}]
set_property PACKAGE_PIN W26  [get_ports {c0_ddr4_adr[13]}]
set_property PACKAGE_PIN P23  [get_ports {c0_ddr4_adr[14]}]
set_property PACKAGE_PIN AA25 [get_ports {c0_ddr4_adr[15]}]
set_property PACKAGE_PIN T25  [get_ports {c0_ddr4_adr[16]}]

set_property PACKAGE_PIN P21 [get_ports {c0_ddr4_ba[0]}]
set_property PACKAGE_PIN P26 [get_ports {c0_ddr4_ba[1]}]
```

[Figure 6-23 DDR pin constraints (the original figure is a VS Code screenshot of lines 1-49 of the XDC file)]{#fig-6-23}

The constraints above cover only some of the pins; there are also the data pins, which for reasons of space are not all shown in the document. You can open the project and copy the pin constraints directly from it.

After the pins are assigned, compile directly, and after compilation download to the FPGA. If the assigned pins are correct, []{#p102}you can see that calibration passes straight away, as shown in the figure below:

![Figure 6-24 DDR pin calibration check](<RK_KU5P.assets/p102_img1.png>){#fig-6-24 width=61%}

![Figure 6-25 DDR read/write data](<RK_KU5P.assets/p102_img2.png>){#fig-6-25 width=92%}

The figure above shows that once MIG IP core calibration is complete, data is continuously written into the DDR and continuously read back out. This part of the code can be examined in detail together with the simulation. After running, the initialization LED normally lights up and the error LED stays off.

[]{#p103}

# Chapter 7. Ethernet UDP Protocol Stack Loopback Experiment {#ch7}

UDP is a connectionless transport-layer protocol and belongs to the TCP/IP protocol suite. UDP has the advantages of low resource consumption and high communication efficiency, and is usually used to transmit audio, video and the like in applications with high real-time requirements.

## 7.1 Introduction to Network Transmission Formats {#ch7-s1}

UDP (User Datagram Protocol) is a connectionless transport-layer protocol. Connectionless means that no logical connection is established between the sender and the receiver of the data when the data is transmitted. Simply put, when one computer sends data to another computer, the sender sends the data without confirming whether the receiver exists, and likewise the receiver does not report back to the sender whether it has received the data. Because UDP consumes few resources and communicates efficiently, it is usually used for transmitting audio, video and ordinary data (for example, video conferencing is transmitted over UDP); in such cases even the occasional loss of one or two packets does not have much effect on the received result.

UDP and TCP are two very important protocols of the transport layer, located at the fourth layer (the transport layer) of the OSI (Open System Interconnection) reference model. UDP is a connectionless transport-layer protocol that provides a simple, unreliable, transaction-oriented information transfer service, and sits above the IP protocol layer (the network layer). OSI divides the computer network architecture into seven layers: physical layer, data link layer, network layer, transport layer, session layer, presentation layer and application layer. The OSI reference model is shown in the figure below.

![Figure 7-1 OSI reference model](<RK_KU5P.assets/p103_img1.png>){#fig-7-1 width=71%}

The format of a single Ethernet UDP data packet is shown in [Figure 7-2](#fig-7-2). As the figure shows, an Ethernet data packet transfers data by encapsulating the protocols of the individual layers one inside another. User data is packed in the UDP protocol, UDP in turn is based on the IP protocol, and IP is sent through the MAC layer; that is, in terms of containment, the data field of the MAC frame is the IP datagram, the data field of the IP packet is the UDP packet, and the data field of the UDP packet is the data content the user wants to transmit. Next, the data formats of the different layers are introduced protocol by protocol, layer by layer.

[]{#p104}

![Figure 7-2 Ethernet UDP data packet format](<RK_KU5P.assets/p104_img1.png>){#fig-7-2 width=75%}

In Ethernet communication, data is transmitted in the form of "frames". Seeing [Figure 7-2](#fig-7-2) for the first time is a little bewildering, so the Ethernet frame is introduced in detail next.

### Ethernet MAC layer {.unnumbered .unlisted}

The formal standard of Ethernet technology is IEEE802.3, which specifies the frame structure for transmitting data over Ethernet. The Ethernet MAC layer can be thought of as a highway: you must follow its rules to travel on it. The Ethernet MAC layer frame format is shown in [Figure 7-3](#fig-7-3).

![Figure 7-3 MAC layer frame format](<RK_KU5P.assets/p104_img2.png>){#fig-7-3 width=92%}

Preamble: to achieve correct synchronization of the low-level data, the physical layer uses a 7-byte synchronization code (alternating 0s and 1s (55-55-55-55-55-55-55)) to synchronize the data.

Start Frame Delimiter (SFD): a 1-byte SFD (fixed value 0xd5) marks the start of a frame; that is, what immediately follows it is the Ethernet frame header.

Destination MAC address: the physical MAC address of the receiver, occupying 6 bytes. By application, MAC addresses can be divided into unicast, multicast and broadcast addresses. Unicast address: the lowest bit of the first byte is 0, for example 00-00-00-11-11-11; generally used to identify a unique device. Multicast address: the lowest bit of the first byte is 1, for example 01-00-00-11-11-11; generally used to identify several devices belonging to the same group. Broadcast address: all 48 bits are 1, i.e. FF-FF-FF-FF-FF-FF; it is used to identify all devices in the same network segment.

Source MAC address: the physical MAC address of the sender, occupying 6 bytes.

Length/Type: the Length/Type field in the figure above has two meanings. When the value of these two bytes is less than 1536 (hexadecimal 0x0600), it gives the length of the data field of the Ethernet frame; if the value of these two bytes is greater than 1536, it indicates which upper-layer protocol the data in the Ethernet frame belongs to, for example 0x0800 stands for the IP protocol (Internet Protocol), 0x0806 for the ARP []{#p105}protocol (Address Resolution Protocol), and so on.

Data: the data field of an Ethernet frame is at least 46 bytes and at most 1500 bytes long. The maximum value of 1500 is called the Ethernet maximum transmission unit (MTU, Maximum Transmission Unit). The maximum transmission unit is limited because, when the data frames of several computers are queued waiting for transmission, a data frame that is too large makes the other frames wait longer and degrades the experience. It is like the traffic light at a crossroads: you could keep the green light on for an hour, but the people waiting at the red light would certainly not like it. In addition, factors such as the buffer resources of the network I/O controller and the maximum carrying capacity of the network have to be considered, so the maximum transmission unit is determined by a combination of factors. To avoid extra configuration, the payload field of Ethernet is usually kept below 1500 bytes.

Frame Check Sequence (FCS): to ensure that the data is transmitted correctly, a 4-byte cyclic redundancy check code (CRC check) is appended to the end of the data to detect whether the data was transmitted with errors. The CRC check covers the data starting from the Ethernet frame header, i.e. it does not include the preamble and the start frame delimiter. Common CRC standards are CRC-8, CRC-16, CRC-32 and CRC-CCIT, of which CRC-32 is the most widely used in network communication systems.

Another point to note here is the time interval between two adjacent Ethernet frames, i.e. the interframe gap (IFG, Interpacket Gap). The interframe gap is the short time that network devices and components need after receiving a frame to recover and prepare for receiving the next frame. The minimum IFG is 96 bit times, i.e. the time needed to send 96 bits of raw data on the medium; the minimum IFG differs between media. Whether the Ethernet is 10M, 100M or 1000M, there must be at least 96 bit times between two frames. The minimum IFG time is calculated as follows:

10 Mbit/s minimum time: 96\*100ns = 9600ns;

100 Mbit/s minimum time: 96\*10ns = 960ns;

1000 Mbit/s minimum time: 96\*1ns = 96ns.

### Ethernet IP layer {.unnumbered .unlisted}

TCP/IP is the most basic communication protocol used in networking. Although judging by its name TCP/IP consists of two protocols, TCP and IP, TCP/IP is actually a family of protocols that includes over a hundred protocols with various functions, such as TCP, IP, ARP and UDP. TCP and IP are the two important protocols that guarantee complete data transmission, so "TCP/IP" is used to denote the Internet protocol suite.

IP is the core protocol of the TCP/IP suite and also the carrier of the TCP/IP protocols; IP specifies the basic unit and format of data transmission. As can be seen from [Figure 7-2](#fig-7-2), IP sits in the data field of the Ethernet MAC frame, and the IP content consists of the IP header and the data field. All TCP, UDP and ICMP data is transmitted in the IP datagram format. The IP datagram format is shown in [Figure 7-4](#fig-7-4).

![Figure 7-4 Datagram format](<RK_KU5P.assets/p105_img1.png>){#fig-7-4 width=92%}

The first 20 bytes and the optional field that immediately follows them form the header of the IP datagram. The first 20 bytes are fixed, while the optional field that follows may or may not be present. Each row of the header is 32 bits (4 bytes) wide. Within each byte the bits are sent one by one from the most significant bit to the least significant bit, and a 4-byte 32-bit value is transmitted in the following order: first bits 7-0, then bits 15-8, then bits 23-16, and finally bits 31-24.

[]{#p106}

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

1.  Set the 16-bit checksum field to 0, then split the IP header into 16-bit units;

2.  Add the units with one's-complement addition (i.e. a carry out of the high bit is added back into the low bits, whereas ordinary two's-complement arithmetic simply drops the overflowing high bit);

3.  A carry may still occur at this point, so split the resulting sum again into its high 16 bits and low 16 bits and add them;

4.  Finally write the one's complement of the resulting sum into the checksum field.

For example, the IP protocol is used to send a packet whose IP datagram total length is 60 bytes (40 bytes of payload); the sender IP address is 192.168.1.10 and the receiver IP address is 192.168.1.102. The IP header data is then as follows:

[]{#p107}

![Figure 7-5 IP header data](<RK_KU5P.assets/p107_img1.png>){#fig-7-5 width=92%}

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

First of all, we can tell you with certainty that implementing TCP on an FPGA is entirely feasible. However, even now there are very few RTL-level TCP designs that have been commercially successful, and most Ethernet transmission is based on the simpler UDP protocol. TCP was originally designed around the flexibility of software; implementing it in hardware logic would be a huge amount of work, and its functionality and performance could not be guaranteed, so TCP is not well suited to a hardware-logic implementation. UDP is an unreliable transport: the sender is only responsible for sending the data out and does not care whether the receiver receives it correctly. In many applications this potential unreliability is acceptable, for example real-time video transmission and display. The UDP data format is shown in [Figure 7-6](#fig-7-6):

[]{#p108}

![Figure 7-6 UDP data format](<RK_KU5P.assets/p108_img1.png>){#fig-7-6 width=92%}

The UDP header is 8 bytes in total; like the IP header, each row is 32 bits (4 bytes) wide.

Source port number: 16-bit port number of the sender, used to distinguish the ports of different services; port numbers range from 0 to 65535.

Destination port number: 16-bit port number of the receiver.

UDP length: 16-bit UDP length, consisting of the UDP header length + the data length, in bytes.

UDP checksum: 16-bit UDP checksum. UDP computes its checksum in a way similar to the IP datagram header checksum, but whereas the IP datagram checksum covers only the IP datagram header, the UDP checksum covers three parts: the UDP pseudo-header, the UDP header and the UDP data. The pseudo-header data is taken from the IP datagram header and the UDP datagram header and includes the source IP address, the destination IP address, the protocol type and the UDP length; its purpose is to let UDP double-check that the data has reached the correct destination, and it is used purely for the checksum. In most use cases the receiver does not check the UDP checksum, so it is not described further here.

User data is packed in the UDP protocol, UDP in turn is based on the IP protocol, and IP is sent over the MAC layer; that is, in terms of containment, the data field of the MAC frame is the IP datagram, the data field of the IP packet is the UDP packet, and the data field of the UDP packet is the data content the user wants to transmit. Looking back at [Figure 7-2](#fig-7-2) now, it is very easy to understand.

## 7.2 Hardware Design {#ch7-s2}

The KU5P development board has one Gigabit Ethernet port, with an RJ45 connector for the network cable. Its schematic (taking the RTL8211-F chip as an example) is shown in the figure below:

![Figure 7-7 Ethernet port hardware design](<RK_KU5P.assets/p108_img2.jpg>){#fig-7-7 width=92%}

In the figure above, PHY\_LED1 and PHY\_LED2 are LED signals output by the PHY that drive the LEDs on the RJ45 connector; PHY2\_MDI0\_P/0\_N \~ PHY2\_MDI3\_P/3\_N are the differential signal lines between the PHY and the RJ45 connector, used to transmit data (the schematic labels these nets PHY1\_MDI0\_P ... PHY1\_MDI3\_N, and the LED nets PHY1\_LED1/PHY1\_LED2).

Ethernet data transmission relies on an Ethernet PHY (physical layer) chip. The physical layer defines the electrical signals, line states, clock reference, data encoding, circuitry and so on needed to send and receive data, and provides a standard interface to the data link layer device. The PHY chip used on the development board is the RTL8211F made by Realtek Semiconductor. The RTL8211F is []{#p109}a Gigabit Ethernet physical-layer transceiver that supports 1000/100/10 Mbps communication rates; its internal parameters can be configured through the MDIO interface. As can be seen from [Figure 7-7](#fig-7-7), PHYAD2 and PHYAD1 of the Ethernet PHY chip on the development board are connected to pull-down resistors and PHYAD0 to a pull-up resistor, so the PHY address is 5'h01.

## 7.3 Experiment Task {#ch7-s3}

The task of this experiment is: the host PC sends data to the FPGA through a network debugging assistant, the FPGA receives the data through the Ethernet interface and sends the received data back to the host PC, completing an Ethernet UDP data loopback. At the same time, the PC can send a ping command to the FPGA from a command-line window; the FPGA receives the data through the Ethernet interface and sends the received data back to the PC, completing the test in which the PC pings the development board.

## 7.4 Program Design {#ch7-s4}

### 7.4.1 MAC Layer Module {#ch7-s4-1}

From the introduction to the Ethernet protocol frames above, we know that the MAC layer is the lowest layer of the whole communication protocol stack, so the code is written starting from the MAC layer. The MAC code mainly consists of the GMII-to-RGMII conversion and the packet assembly. The difference between GMII and RGMII is not described here; this interface is the communication interface between the FPGA and the PHY chip, and those interested can study it on their own.

First let us design the GMII\_TO\_RGMII module, which converts between double-edge (DDR) data and single-edge (SDR) data. The GMII\_TO\_RGMII module mainly instantiates two modules, rgmii\_rx (RGMII receive) and rgmii\_tx (RGMII transmit) (the original swaps the two here, calling rgmii\_rx "RGMII transmit" and rgmii\_tx "RGMII receive"). The block diagram of the gmii\_to\_rgmii module is as follows:

![Figure 7-8 GMII\_TO\_RGMII module](<RK_KU5P.assets/p109_img1.png>){#fig-7-8 width=67%}

By calling the BUFG, BUFIO and IDDRE1 primitives, this module converts the DDR data input on the RGMII interface into SDR data; the input rgmii\_rx\_ctl control signal is converted in a similar way. The signal conversion of the rgmii\_rx module is illustrated in the figure below:

![Figure 7-9 Signal conversion diagram of the rgmii\_rx module](<RK_KU5P.assets/p109_img2.png>){#fig-7-9 width=68%}

[]{#p110}

The rgmii\_rxc clock input on a dedicated clock pin passes through a BUFG to give gmii\_rx\_clk. This clock is a global buffered clock whose delay and jitter to the IOBs, CLBs and block RAMs inside the FPGA are very small, and it provides the operating clock for the other modules; in addition, the rgmii\_rxc clock also passes through a BUFIO, which is used specifically to capture the data on the IO ports.

The rgmii\_rx\_ctl control signal and the 4-bit rgmii\_rxd data pass through IDDRE1, which converts 1-bit double-edge data into 2-bit single-edge data.

```verilog
genvar i;
generate for (i=0; i<4; i=i+1)
    begin : rxdata_bus
        IDDRE1 #(
           .DDR_CLK_EDGE      ("SAME_EDGE_PIPELINED"),  // IDDRE1 mode (OPPOSITE_EDGE, SAME_EDGE, SAME_EDGE_PIPELINED)
           .IS_CB_INVERTED    (1'b0),                      // Optional inversion for CB
           .IS_C_INVERTED     (1'b0)                       // Optional inversion for C
        )
        IDDRE1_inst (
           .Q1                (gmii_rxd[i]),               // 1-bit output: Registered parallel output 1
           .Q2                (gmii_rxd[4+i]),             // 1-bit output: Registered parallel output 2
           .C                 (rgmii_rxc_bufio),           // 1-bit input: High-speed clock
           .CB                (~rgmii_rxc_bufio),          // 1-bit input: Inversion of High-speed clock C
           .D                 (rgmii_rxd[i]),              // 1-bit input: Serial Data Input
           .R                 (1'b0)                       // 1-bit input: Active High Async Reset
        );
    end
endgenerate
```

Lines 53 to 69 of the program instantiate IDDRE1 with a generate for statement. Because the input data pins are 4 bits wide, IDDRE1 is instantiated 4 times here. This is equivalent to instantiating IDDRE1 separately 4 times for the inputs; the generate for style saves a lot of code, and when a module has to be instantiated many times it greatly improves efficiency.

Next let us look at the rgmii\_tx module. The rgmii\_tx module calls the ODDR primitive to convert the single-edge 8-bit input data (gmii\_txd) into 4-bit data sampled on both edges (rgmii\_txd); the gmii\_tx\_en and rgmii\_tx\_ctl signals are handled in a similar way. The signal conversion of the rgmii\_tx module is illustrated in the figure below:

[]{#p111}

![Figure 7-10 Signal conversion diagram of the rgmii\_tx module](<RK_KU5P.assets/p111_img1.png>){#fig-7-10 width=67%}

The gmii\_tx\_en data enable signal and the 8-bit gmii\_txd data pass through ODDR, which converts 2-bit single-edge data into 1-bit double-edge data. The code is as follows:

```verilog
genvar i;
generate for (i=0; i<4; i=i+1)
    begin : txdata_bus
        //Output DDR (double-edge) register (rgmii_txd)
        ODDRE1 #(
            .DDR_CLK_EDGE  ("SAME_EDGE"),  // "OPPOSITE_EDGE" or "SAME_EDGE"
            .INIT          (1'b0),         // Initial value of Q: 1'b0 or 1'b1
            .SRTYPE        ("SYNC")        // Set/Reset type: "SYNC" or "ASYNC"
        ) ODDRE1_inst (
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

[]{#p112}

The code modules above process the input data source to form single-edge data that the FPGA can handle, while the MAC-layer packet assembly is controlled by a state machine. The code is as follows:

```verilog
//Sequential logic describing state outputs, transmitting Ethernet data
always @(posedge clk or negedge rst_n) begin
    if(!rst_n) begin
        skip_en <= 1'b0;
        cnt <= 6'd0;
        data_cnt <= 5'd0;
        crc_en <= 1'b0;
        gmii_tx_en <= 1'b0;
        gmii_txd <= 8'd0;
        tx_done_t <= 1'b0;

        //Initialize the array
        //Preamble: 7 x 8'h55 + 1 x 8'hd5
        preamble[0] <= 8'h55;
        preamble[1] <= 8'h55;
        preamble[2] <= 8'h55;
        preamble[3] <= 8'h55;
        preamble[4] <= 8'h55;
        preamble[5] <= 8'h55;
        preamble[6] <= 8'h55;
        preamble[7] <= 8'hd5;
        //Ethernet frame header
        eth_head[0] <= DES_MAC[47:40];      //Destination MAC address
        eth_head[1] <= DES_MAC[39:32];
        eth_head[2] <= DES_MAC[31:24];
        eth_head[3] <= DES_MAC[23:16];
        eth_head[4] <= DES_MAC[15:8];
        eth_head[5] <= DES_MAC[7:0];
        eth_head[6] <= BOARD_MAC[47:40];    //Source MAC address
        eth_head[7] <= BOARD_MAC[39:32];
        eth_head[8] <= BOARD_MAC[31:24];
        eth_head[9] <= BOARD_MAC[23:16];
        eth_head[10] <= BOARD_MAC[15:8];
        eth_head[11] <= BOARD_MAC[7:0];
        eth_head[12] <= ETH_TYPE[15:8];     //Ethernet frame type
        eth_head[13] <= ETH_TYPE[7:0];
        //ARP data
        arp_data[0] <= HD_TYPE[15:8];       //Hardware type
        arp_data[1] <= HD_TYPE[7:0];
        arp_data[2] <= PROTOCOL_TYPE[15:8]; //Upper-layer protocol type
```

[]{#p113}

```verilog
        arp_data[3] <= PROTOCOL_TYPE[7:0];
        arp_data[4] <= 8'h06;               //Hardware address length, 6
        arp_data[5] <= 8'h04;               //Protocol address length, 4
        arp_data[6] <= 8'h00;               //OP, opcode 8'h01: ARP request 8'h02: ARP reply
        arp_data[7] <= 8'h01;
        arp_data[8] <= BOARD_MAC[47:40];    //Sender (source) MAC address
        arp_data[9] <= BOARD_MAC[39:32];
        arp_data[10] <= BOARD_MAC[31:24];
        arp_data[11] <= BOARD_MAC[23:16];
        arp_data[12] <= BOARD_MAC[15:8];
        arp_data[13] <= BOARD_MAC[7:0];
        arp_data[14] <= BOARD_IP[31:24];    //Sender (source) IP address
        arp_data[15] <= BOARD_IP[23:16];
        arp_data[16] <= BOARD_IP[15:8];
        arp_data[17] <= BOARD_IP[7:0];
        arp_data[18] <= DES_MAC[47:40];     //Receiver (destination) MAC address
        arp_data[19] <= DES_MAC[39:32];
        arp_data[20] <= DES_MAC[31:24];
        arp_data[21] <= DES_MAC[23:16];
        arp_data[22] <= DES_MAC[15:8];
        arp_data[23] <= DES_MAC[7:0];
        arp_data[24] <= DES_IP[31:24];      //Receiver (destination) IP address
        arp_data[25] <= DES_IP[23:16];
        arp_data[26] <= DES_IP[15:8];
        arp_data[27] <= DES_IP[7:0];
    end
```

The code above sets the initial values on the MAC side for data sent by the FPGA; one 8-bit value is output on every clock, the data is organized in bytes, and it follows the data frame structure of the MAC layer.

The data of the receive module corresponds to that of the transmit module; it is not analysed here to save space in the document, and interested readers can work through the code on their own.

### 7.4.2 ARP Module {#ch7-s4-2}

Before designing the ARP module, we first need to understand what the ARP protocol is and what it does. The ARP protocol is briefly introduced below:

The basic function of ARP is to look up the MAC address of the destination device from its IP address, so that communication can proceed smoothly. In a network a MAC address represents the ID of a network card; every network card needs, and has, exactly one MAC address. After the destination MAC address has been obtained, it is entered into the ARP cache table; this is called ARP mapping. For the next communication the address can be taken directly from the ARP cache table instead of obtaining the MAC address through ARP again. However, the ARP cache table generally has an expiry time, after which the address has to be obtained through ARP again.

ARP mapping means mapping IP addresses to MAC addresses; it is divided into static mapping and dynamic mapping.

Static mapping means manually creating an ARP table that associates IP addresses with MAC addresses. After manual binding, []{#p114}the source host can look up the MAC address corresponding to an IP address directly in the ARP table before communicating. But this has certain limitations, because MAC addresses can change, for example:

a machine may change its NIC (network adapter), which results in a new physical address;

in some LANs the physical address of a computer changes every time it is powered on;

a mobile computer can move from one physical network to another, which changes the physical address.

To avoid these problems, the ARP table must be maintained and updated regularly, which is rather troublesome and affects network performance. Dynamic mapping means using a protocol to obtain the corresponding physical address; the word "dynamic" is used because the process is automatic, and generally neither the users of applications nor the system administrator need to care about it. Two protocols have been designed to implement dynamic mapping, ARP and RARP (Reverse Address Resolution Protocol), as shown in the figure below:

![Figure 7-11 Address resolution protocols: ARP and RARP](<RK_KU5P.assets/p114_img1.png>){#fig-7-11 width=29%}

ARP maps an IP address to a physical address, and RARP maps a physical address to an IP address. RARP is used by systems without disk drives (generally diskless workstations or X terminals); such applications are rare, and it is not discussed in this chapter.

ARP is divided into ARP requests and ARP replies. The packet with which the source host queries the destination MAC address is called an ARP request, and the packet with which the destination host responds to the source host and sends its own MAC address is called an ARP reply.

When a host needs to find out the physical address of another host in the network, it can send an ARP request packet. This packet contains the sender's MAC address and IP address and the receiver's IP address. Because the sender does not know the receiver's physical address, this query packet is broadcast at the network layer; that is, the receiver physical address sent in an ARP request is the broadcast address, written 48'hff\_ff\_ff\_ff\_ff\_ff. The ARP request is illustrated in the figure below:

![Figure 7-12 ARP request diagram](<RK_KU5P.assets/p114_img2.jpg>){#fig-7-12 width=92%}

In the figure above, host A issues an ARP request. Because the destination MAC address being sent is the broadcast address, all hosts in the LAN receive and process this ARP request packet and then check whether the receiver IP address is their own address. If it is, the host returns an ARP reply packet; if not, it does not respond.

Only the host whose check succeeds returns an ARP reply packet; this reply packet contains the receiver's IP address and physical address. The ARP reply is illustrated in the figure below:

[]{#p115}

![Figure 7-13 ARP reply diagram](<RK_KU5P.assets/p115_img1.jpg>){#fig-7-13 width=67%}

Host B uses the requester's physical address from the received ARP request packet to send the reply directly to host A as a unicast. Host A extracts the destination MAC address from the received ARP reply packet and enters the destination MAC address and destination IP address into the ARP cache table. The next time it communicates with host A (*sic*; host B is evidently meant), the address can be taken directly from the ARP cache table without sending another ARP request packet. Note that entries in the ARP cache table have an expiry time (generally 20 minutes); after they expire, a new ARP request has to be sent to obtain the destination MAC address.

ARP is at the same layer as IP; that is, both the ARP transmission format and IP-layer transmission are upper-layer protocols of MAC. The ARP packet format is as follows:

![Figure 7-14 ARP data frame format](<RK_KU5P.assets/p115_img2.png>){#fig-7-14 width=92%}

The ARP top-level module implements the whole Ethernet frame format and the ARP protocol functions. It can be roughly divided into the ARP receive module (arp\_rx), the ARP transmit module (arp\_tx) and the CRC check module (crc32\_d8).

The code below is the state that sends the ARP data. As explained earlier, the data part of an Ethernet frame is at least 46 bytes long, while the ARP data is only 28 bytes, so after the ARP data has been sent another 18 bytes are sent as padding, with the padding data being 0.

```verilog
st_arp_data : begin                          //Transmit ARP data
                crc_en <= 1'b1;
                gmii_tx_en <= 1'b1;
                //Transmit at least 46 bytes
                if (cnt == MIN_DATA_NUM - 1'b1) begin
                    skip_en <= 1'b1;
                    cnt <= 1'b0;
                    data_cnt <= 1'b0;
                end
                else
```

[]{#p116}

```verilog
                    cnt <= cnt + 1'b1;
                if(data_cnt <= 6'd27) begin
                    data_cnt <= data_cnt + 1'b1;
                    gmii_txd <= arp_data[data_cnt];
                end
                else
                    gmii_txd <= 8'd0;                    //Padding, fill with 0
            end
```

Below is the code that sends the CRC check part. The CRC of the transmit module is computed by the crc32\_d8 module; the transmit module swaps the high and low bits of every 4 bits of the input CRC result, inverts them bit by bit and sends them out (*sic*; the code below actually reverses the bit order within each byte). The CRC calculation is described later.

```verilog
            st_crc      : begin                          //Transmit CRC check value
                gmii_tx_en <= 1'b1;
                cnt <= cnt + 1'b1;
                if(cnt == 6'd0)
                    gmii_txd <= {~crc_next[0], ~crc_next[1], ~crc_next[2],~crc_next[3],
                                 ~crc_next[4], ~crc_next[5], ~crc_next[6],~crc_next[7]};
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
```

[]{#p117}

```verilog
                else;
            end
            default :;
```

ARP receive module (arp\_rx): the ARP receive module parses the Ethernet data, checks whether the destination MAC address and the destination IP address are the addresses of the development board, and then extracts the data according to the ARP protocol. When a correct ARP packet has been parsed, it pulls the arp\_rx\_done signal high for one clock cycle. arp\_rx\_type indicates the type of ARP packet: 0 means an ARP request packet was received, 1 means an ARP reply packet was received. src\_mac and src\_ip are the parsed MAC address and IP address of the peer device.

The receive module uses a three-process state machine to parse the Ethernet packet; the figure above (*sic*; no such figure is given) shows quite intuitively the function implemented by each state and the conditions for jumping to the next state. One point to note here is that in the intermediate states, on errors such as a preamble error, a MAC address error or an IP address error, the state machine jumps to the st\_rx\_end state rather than to the st\_idle state. This is because when an intermediate state detects a data error, the reception of the packet has not yet finished; if the machine jumped to st\_idle at this point, it would mistake valid data for a preamble and parse it, so it jumps to st\_rx\_end. Only when the gmii\_rx\_dv signal is 0 has the reception of the packet finished, so the condition for st\_rx\_end to jump to st\_idle is eth\_rxdv=0, ready to receive the next packet. Because the code is long, only the receive-ARP-data state and the receive-end state of the third process of the state machine are shown; the code is as follows:

```verilog
            st_arp_data : begin
                if(gmii_rx_dv) begin
                    cnt <= cnt + 5'd1;
                    if(cnt == 5'd6)
                        op_data[15:8] <= gmii_rxd;           //Opcode
                    else if(cnt == 5'd7)
                        op_data[7:0] <= gmii_rxd;
                    else if(cnt >= 5'd8 && cnt < 5'd14)      //Source MAC address
                        src_mac_t <= {src_mac_t[39:0],gmii_rxd};
                    else if(cnt >= 5'd14 && cnt < 5'd18)     //Source IP address
                        src_ip_t<= {src_ip_t[23:0],gmii_rxd};
                    else if(cnt >= 5'd24 && cnt < 5'd28)     //Destination IP address
                        des_ip_t <= {des_ip_t[23:0],gmii_rxd};
                    else if(cnt == 5'd28) begin
                        cnt <= 5'd0;
                        if(des_ip_t == BOARD_IP) begin       //Check the destination IP address and opcode
                            if((op_data == 16'd1) || (op_data == 16'd2)) begin
                                skip_en <= 1'b1;
                                arp_rx_done <= 1'b1;
                                src_mac <= src_mac_t;
                                src_ip <= src_ip_t;
                                src_mac_t <= 48'd0;
                                src_ip_t <= 32'd0;
                                des_mac_t <= 48'd0;
```

[]{#p118}

```verilog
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
                //Single packet receive done
                if(gmii_rx_dv == 1'b0 && skip_en == 1'b0)
                    skip_en <= 1'b1;
                else;
            end
            default : ;
```

The st\_arp\_data state parses the data according to the ARP protocol; the code checks whether the destination IP address and the OP opcode are correct, and discards the packet if they are not. It then assigns arp\_rx\_type (the type of ARP packet received) according to the opcode: when an ARP request packet is received, arp\_rx\_type is 0; when an ARP reply packet is received, arp\_rx\_type is 1.

### 7.4.3 UDP Module {#ch7-s4-3}

UDP receive module (udp\_rx): the UDP receive module is fairly simple, because it needs neither the IP header checksum nor the CRC cyclic redundancy check on the data; it only has to check that the destination MAC address matches the development board's MAC address and the destination IP address matches the development board's IP address. The receive module parses in this order: preamble + start frame delimiter → Ethernet frame header → IP header → UDP header → UDP data (valid data) → end of reception.

The receive module uses a three-process state machine to parse the Ethernet packet; the figure above (*sic*; no such figure is given) shows quite intuitively the function implemented by each state and the conditions for jumping to the next state. One point to note here is that in the intermediate states, on errors such as a preamble error, a MAC address error, a protocol type error, a not-UDP error or an IP address error, the state machine jumps to the st\_rx\_end state rather than to the st\_idle state. This is because when an intermediate state detects a data error, the reception of the packet has not yet finished; if the machine jumped to st\_idle at this point, it would mistake valid data for a preamble and parse it, so it jumps to st\_rx\_end. Only when the eth\_rxdv signal is 0 has the reception of the packet finished, so the condition for st\_rx\_end to jump to st\_idle is eth\_rxdv=0, ready to receive the next packet. Because the code is long, only the receive-data state and the receive-end state of the third process of the state machine are shown; the code is as follows:

```verilog
        st_rx_data : begin                                  //Receive valid data
```

[]{#p119}

```verilog
            if(skip_en)
                next_state = st_rx_end;
            else
                next_state = st_rx_data;
        end
        st_rx_end : begin                                   //Receive end
            if(skip_en)
                next_state = st_idle;
            else
                next_state = st_rx_end;
        end
        default : next_state = st_idle;
```

The st\_rx\_data state receives the valid UDP data; line 230 of the program passes the received data to rec\_data. After the valid data has been received, the rec\_pkt\_done (single-packet valid data receive complete) signal is pulled high, as shown in line 236 of the program.

UDP transmit module (udp\_tx): the UDP transmit module is similar to the receive module, but additionally computes the IP header checksum and the CRC cyclic redundancy check. The CRC is not computed in the transmit module but in the CRC check module (crc32\_d8). The transmit module sends in this order: preamble + start frame delimiter → Ethernet frame header → IP header → UDP header → UDP data (valid data) → CRC check.

Among the output signals, tx\_done is the Ethernet transmit-done signal: after a packet has been sent and the CRC check is complete, tx\_done is pulled high for one clock cycle to indicate that the UDP transmission is complete. gmii\_tx\_en is the GMII output data valid signal and gmii\_txd is the GMII output data: when gmii\_tx\_en goes high, GMII starts sending data, and when gmii\_tx\_en goes low the data transmission is complete. crc\_en is the CRC check start enable signal: crc\_en goes high when the CRC check starts and goes low when the CRC check is complete. crc\_clr is the CRC data reset signal: it is pulled high for one clock cycle when the UDP transmission is complete, to clear and reset the CRC data.

```verilog
//Transmit data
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
        //Initialize the array
        //Preamble: 7 x 8'h55 + 1 x 8'hd5
```

[]{#p120}

```verilog
        preamble[0] <= 8'h55;
        preamble[1] <= 8'h55;
        preamble[2] <= 8'h55;
        preamble[3] <= 8'h55;
        preamble[4] <= 8'h55;
        preamble[5] <= 8'h55;
        preamble[6] <= 8'h55;
        preamble[7] <= 8'hd5;
        //Destination MAC address
        eth_head[0] <= DES_MAC[47:40];
        eth_head[1] <= DES_MAC[39:32];
        eth_head[2] <= DES_MAC[31:24];
        eth_head[3] <= DES_MAC[23:16];
        eth_head[4] <= DES_MAC[15:8];
        eth_head[5] <= DES_MAC[7:0];
        //Source MAC address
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

The code below is the initial state: according to the input transmit type, destination MAC address and IP address, it updates the values in the arrays.

```verilog
            st_idle     : begin
                if(trig_tx_en) begin
                    skip_en <= 1'b1;
                    //Version: 4  Header length: 5 (unit: 32 bit, 20 byte/4 = 5)
                    ip_head[0] <= {8'h45,8'h00,total_num};
                    //16-bit identification, incremented by 1 on every transmission
                    ip_head[1][31:16] <= ip_head[1][31:16] + 1'b1;
                    //bit[15:13]: 010 means do not fragment
                    ip_head[1][15:0] <= 16'h4000;
                    //Protocol: 17 (udp)
                    ip_head[2] <= {8'h40,8'd17,16'h0};
                    //Source IP address
                    ip_head[3] <= BOARD_IP;
                    //Destination IP address
                    if(des_ip != 32'd0)
```

[]{#p121}

```verilog
                        ip_head[4] <= des_ip;
                    else
                        ip_head[4] <= DES_IP;
                        //16-bit source port number: 1234  16-bit destination port number: 1234
                        ip_head[5] <= {16'd1234,16'd1234};
                        //16-bit udp length, 16-bit udp checksum
                        ip_head[6] <= {udp_num,16'h0000};
                        //Update MAC address
                    if(des_mac != 48'b0) begin
                        //Destination MAC address
                        eth_head[0] <= des_mac[47:40];
                        eth_head[1] <= des_mac[39:32];
                        eth_head[2] <= des_mac[31:24];
                        eth_head[3] <= des_mac[23:16];
                        eth_head[4] <= des_mac[15:8];
                        eth_head[5] <= des_mac[7:0];
                    end
```

Below is the code of the data transmission part:

```verilog
            st_tx_data  : begin                           //Transmit data
                crc_en <= 1'b1;
                gmii_tx_en <= 1'b1;
                gmii_txd <= tx_data;
                tx_bit_sel <= tx_bit_sel + 3'd1;
                if(data_cnt < tx_data_num - 16'd1)
                    data_cnt <= data_cnt + 16'd1;
                else if(data_cnt == tx_data_num - 16'd1)begin
                    //If fewer than 18 valid data bytes are transmitted, pad the end with filler bits
                    //The filler value is the last valid data transmitted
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
```

[]{#p122}

```verilog
                    tx_req <= 1'b0;
                else ;

            end
```

### 7.4.4 TOP Layer Module {#ch7-s4-4}

The TOP layer mainly instantiates the various modules that process the data. The most important thing is that two IPs are generated: one is a PLL that generates a 125 MHz clock, which serves as the FPGA system clock; the other is an asynchronous FIFO that handles the clock-domain crossing between the receive module and the transmit module.

The PLL module settings are shown in the figure below:

![Figure 7-15 PLL IP core settings](<RK_KU5P.assets/p122_img1.jpg>){#fig-7-15 width=92%}

![Figure 7-16 Asynchronous FIFO IP core settings](<RK_KU5P.assets/p122_img2.png>){#fig-7-16 width=92%}

Here the FIFO depth is set to 2048. The maximum data length of one Ethernet frame sent and received by the UDP protocol stack is 1472 bytes, so a setting of 2048 is entirely sufficient.

[]{#p123}

## 7.5 Protocol Stack Module Simulation {#ch7-s5}

Because the protocol stack consists of many modules, each module in the stack has to be simulated separately.

### 7.5.1 ARP Simulation Verification {#ch7-s5-1}

Following the description of the ARP module, the ARP simulation code is written by instantiating the code of the ARP top-level module and driving the signals at its inputs with stimuli. Note that, in order to show the ARP receive and transmit code going from request to reply, the simulation code sets the board IP address and the destination IP address to the same address.

The ARP simulation code is as follows:

```verilog
//parameter  define
parameter  T = 8;                       //Clock period is 8ns
parameter  OP_CYCLE = 100;              //Operation period

//Board MAC address 00-11-22-33-44-55
parameter  BOARD_MAC = 48'h00_11_22_33_44_55;
//Actual development board IP address 192.168.1.10
//To get a reply, the simulation sets the board address equal to the destination IP address
parameter  BOARD_IP  = {8'd192,8'd168,8'd1,8'd102};
//Destination MAC address ff_ff_ff_ff_ff_ff
parameter  DES_MAC   = 48'hff_ff_ff_ff_ff_ff;
//Destination IP address 192.168.1.102
parameter  DES_IP    = {8'd192,8'd168,8'd1,8'd102};

//Give the input signals initial values
initial begin
    gmii_clk           = 1'b0;
    sys_rst_n          = 1'b0;     //Reset
    #(T+1)  sys_rst_n  = 1'b1;     //At (T+1)ns the reset signal is driven high
end

//125MHz clock, period 1/125MHz = 8ns, so toggle the level every 4ns
always #(T/2) gmii_clk = ~gmii_clk;

always @(posedge gmii_clk or negedge sys_rst_n) begin
    if(!sys_rst_n) begin
        arp_tx_en <= 1'b0;
        arp_tx_type <= 1'b0;
        delay_cnt <= 1'b0;
        flow_cnt <= 1'b0;
    end
    else begin
```

[]{#p124}

```verilog
        case(flow_cnt)
            'd0 : flow_cnt <= flow_cnt + 1'b1;
            'd1 : begin
                arp_tx_en <= 1'b1;
                arp_tx_type <= 1'b0;  //Send ARP request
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
                arp_tx_type <= 1'b1;  //Send ARP reply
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
    .BOARD_MAC     (BOARD_MAC),      //Parameter instantiation
```

[]{#p125}

```verilog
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
```

The simulation waveform of the ARP module is as follows:

![Figure 7-17 Data waveform of the ARP simulation module](<RK_KU5P.assets/p125_img1.png>){#fig-7-17 width=92%}

The overall simulation waveform shows that flow\_cnt counts from 0 to 8, performing one complete ARP data transmission.

[]{#p126}

![Figure 7-18 Simulation waveform of sending an ARP request](<RK_KU5P.assets/p126_img1.png>){#fig-7-18 width=78%}

When flow\_cnt equals 1, arp\_tx\_en (the ARP transmit enable signal) is driven high for one cycle and arp\_tx\_type (the ARP transmit type) stays low (active), so ARP enters the send-request state.

![Figure 7-19 Simulation waveform of sending an ARP reply](<RK_KU5P.assets/p126_img2.png>){#fig-7-19 width=82%}

When flow\_cnt equals 5, arp\_tx\_en (the ARP transmit enable signal) is driven high for one cycle and arp\_tx\_type (the ARP transmit type) is driven high, so ARP enters the send-reply state.

![Figure 7-20 Simulation waveform of the transmit-done signal](<RK_KU5P.assets/p126_img3.png>){#fig-7-20 width=81%}

When the transmission is complete, the tx\_done signal is driven high for one clock cycle, indicating that one whole ARP transmit flow has been completed.

### 7.5.2 UDP Simulation Verification {#ch7-s5-2}

Following the description of the UDP module, we can write the UDP simulation code by instantiating the code of the UDP top-level module and driving the signals at its inputs with stimuli. Note that, as with the ICMP simulation code, when simulating the receive process of the UDP protocol we need to set the board IP address and the destination IP address to the same address.

The UDP module simulation code is as follows:

```verilog
module TB_SIM_UDP();
```

[]{#p127}

```verilog
//parameter  define
parameter  T = 8;                       //Clock period is 8ns
parameter  OP_CYCLE = 100;              //Operation period (interval between transmissions)

//Board MAC address 00-11-22-33-44-55
parameter  BOARD_MAC = 48'h00_11_22_33_44_55;
//Board IP address 192.168.1.10
parameter  BOARD_IP  = {8'd192,8'd168,8'd1,8'd10};
//Destination MAC address ff_ff_ff_ff_ff_ff
parameter  DES_MAC   = 48'hff_ff_ff_ff_ff_ff;
//Destination IP address 192.168.1.102
parameter  DES_IP    = {8'd192,8'd168,8'd1,8'd10};


//Give the input signals initial values
initial begin
    gmii_clk           = 1'b0;
    sys_rst_n          = 1'b0;     //Reset
    #(T+1)  sys_rst_n  = 1'b1;     //At (T+1)ns the reset signal is driven high
end

//125MHz clock, period 1/125MHz = 8ns, so toggle the level every 4ns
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
                tx_start_en <= 1'b1;  //Drive the start-transmit enable high
                tx_byte_num <= 16'd10;//Set the number of bytes to transmit
                flow_cnt <= flow_cnt + 1'b1;
```

[]{#p128}

```verilog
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
                tx_start_en <= 1'b1;  //Drive the start-transmit enable high
                tx_byte_num <= 16'd30;//Set the number of bytes to transmit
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

//Instantiate the UDP module
udp
```

[]{#p129}

```verilog
   #(
    .BOARD_MAC     (BOARD_MAC),      //Parameter instantiation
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
```

*Translator's note:* in the UDP simulation code the comment on DES\_IP says 192.168.1.102, but the value is 192.168.1.10; as stated above, the simulation deliberately makes the destination IP address equal to the board IP address.

The simulation waveform of the UDP module is as follows:

![Figure 7-21 Data waveform of the UDP simulation module](<RK_KU5P.assets/p129_img1.png>){#fig-7-21 width=92%}

The overall simulation waveform shows that flow\_cnt counts from 0 to 8, performing two complete UDP data transmissions. The first transmission sends 10 bytes and the second sends 30 bytes. When a transmission has finished, the tx\_done signal []{#p130}is driven high for one clock cycle to indicate that the transmission is complete.

## 7.6 Adding the Internal Logic Analyzer {#ch7-s6}

1.  In the UDP protocol stack, whether the data is correct can mainly be observed by capturing the transmitted and received frames, so the logic analyzer signals could simply be attached to the output ports. However, the FPGA cannot capture double-edge data, so only the GMII signals can be captured. The debug signals added are as follows:

    ```verilog
    wire          gmii_rx_clk         ; //GMII receive clock
    (* mark_debug = "true" *)
    wire          gmii_rx_dv          ; //GMII receive data valid signal
    (* mark_debug = "true" *)
    wire [7:0]    gmii_rxd            ; //GMII receive data
    wire          gmii_tx_clk         ; //GMII transmit clock
    (* mark_debug = "true" *)
    wire          gmii_tx_en          ; //GMII transmit data enable signal
    (* mark_debug = "true" *)
    wire [7:0]    gmii_txd            ; //GMII transmit data
    ```

    [Figure 7-22 Debug signals for UDP transmit and receive data (the original figure is a VS Code screenshot of lines 43-52 of the source file; line 51 is highlighted)]{#fig-7-22}

2.  After the debug signals have been added, the current project is synthesized and the depth of the signals to be captured is set.

    ![Figure 7-23 Setting the depth of the debug signals](<RK_KU5P.assets/p130_img2.png>){#fig-7-23 width=92%}

3.  Check whether the constraint file has been written.

    []{#p131}

    ```tcl
    create_debug_core u_ila_0 ila
    set_property ALL_PROBE_SAME_MU true [get_debug_cores u_ila_0]
    set_property ALL_PROBE_SAME_MU_CNT 1 [get_debug_cores u_ila_0]
    set_property C_ADV_TRIGGER false [get_debug_cores u_ila_0]
    set_property C_DATA_DEPTH 4096 [get_debug_cores u_ila_0]
    set_property C_EN_STRG_QUAL false [get_debug_cores u_ila_0]
    set_property C_INPUT_PIPE_STAGES 0 [get_debug_cores u_ila_0]
    set_property C_TRIGIN_EN false [get_debug_cores u_ila_0]
    set_property C_TRIGOUT_EN false [get_debug_cores u_ila_0]
    set_property port_width 1 [get_debug_ports u_ila_0/clk]
    connect_debug_port u_ila_0/clk [get_nets [list u_clk_wiz_0/inst/clk_out1]]
    set_property PROBE_TYPE DATA_AND_TRIGGER [get_debug_ports u_ila_0/probe0]
    set_property port_width 8 [get_debug_ports u_ila_0/probe0]
    connect_debug_port u_ila_0/probe0 [get_nets [list {gmii_txd[0]} {gmii_txd[1]} {gmii_txd[2]} {gmii_txd[3]} {gmii_txd[4]} {gmii_txd[5]} {gmii_txd[6]} {gmii_txd[7]}]]
    create_debug_port u_ila_0 probe
    set_property PROBE_TYPE DATA_AND_TRIGGER [get_debug_ports u_ila_0/probe1]
    set_property port_width 8 [get_debug_ports u_ila_0/probe1]
    connect_debug_port u_ila_0/probe1 [get_nets [list {gmii_rxd[0]} {gmii_rxd[1]} {gmii_rxd[2]} {gmii_rxd[3]} {gmii_rxd[4]} {gmii_rxd[5]} {gmii_rxd[6]} {gmii_rxd[7]}]]
    create_debug_port u_ila_0 probe
    set_property PROBE_TYPE DATA_AND_TRIGGER [get_debug_ports u_ila_0/probe2]
    set_property port_width 1 [get_debug_ports u_ila_0/probe2]
    connect_debug_port u_ila_0/probe2 [get_nets [list gmii_rx_dv]]
    create_debug_port u_ila_0 probe
    set_property PROBE_TYPE DATA_AND_TRIGGER [get_debug_ports u_ila_0/probe3]
    set_property port_width 1 [get_debug_ports u_ila_0/probe3]
    connect_debug_port u_ila_0/probe3 [get_nets [list gmii_tx_en]]
    set_property C_CLK_INPUT_FREQ_HZ 300000000 [get_debug_cores dbg_hub]
    set_property C_ENABLE_CLK_DIVIDER false [get_debug_cores dbg_hub]
    set_property C_USER_SCAN_CHAIN 1 [get_debug_cores dbg_hub]
    connect_debug_port dbg_hub/clk [get_nets clk_200m]
    ```

    [Figure 7-24 Debug information written to the constraint file (the original figure is a VS Code screenshot of Debug.xdc)]{#fig-7-24}

The debug signals have now been added, and timing constraints can be applied next.

## 7.7 Adding Timing Constraints {#ch7-s7}

1.  After synthesis has completed, open the timing constraints: click the "Edit Timing Constraints" button and Vivado opens the "Timing Constraints" window. Click the "+" button in that window to add a clock constraint. As shown in the figure below, the input RXC clock is constrained; after clicking 2 in [Figure 7-25](#fig-7-25), the flow shown in [Figure 7-26](#fig-7-26) follows:

    ![Figure 7-25 Constraining the Ethernet input clock RXC](<RK_KU5P.assets/p131_img2.png>){#fig-7-25 width=59%}

2.  After saving, check whether the clock constraint has been written to the constraint file, as shown in the figure below:

    []{#p132}

    ```tcl
    create_clock -period 8.000 -name eth_rxc -waveform {0.000 4.000} [get_ports eth_rxc]
    ```

    [Figure 7-26 Clock constraint written (the original figure is a VS Code screenshot of Timing\_Constraint.xdc)]{#fig-7-26}

Looking at the constraint file, you can see that the clock constraint has now been written to it; the next step is to constrain the pins.

## 7.8 Adding Pin Constraints {#ch7-s8}

The steps above added the timing constraints, but the pins to be used have not been constrained yet, so pin constraints are added next.

1.  After synthesis, open "Open Elaborated Design", as shown in the figure below:

    ![Figure 7-27 Opening the pin constraints](<RK_KU5P.assets/p132_img2.png>){#fig-7-27 width=34%}

2.  Constrain the pins, as shown in the figure below:

    ![Figure 7-28 Constraining the Ethernet pins](<RK_KU5P.assets/p132_img3.png>){#fig-7-28 width=92%}

3.  After the pins have been assigned, save; after saving you can check whether the current pin constraints have been written to the constraint file, as shown in the figure below:

    []{#p133}

    ```tcl
    set_property IOSTANDARD LVCMOS33 [get_ports sys_rst_n]
    set_property PACKAGE_PIN K9 [get_ports sys_rst_n]

    set_property PACKAGE_PIN M26 [get_ports eth_tx_ctl]
    set_property IOSTANDARD LVCMOS18 [get_ports eth_tx_ctl]

    set_property PACKAGE_PIN K20 [get_ports {eth_txd[3]}]
    set_property PACKAGE_PIN L20 [get_ports {eth_txd[2]}]
    set_property PACKAGE_PIN L22 [get_ports {eth_txd[1]}]
    set_property PACKAGE_PIN L23 [get_ports {eth_txd[0]}]
    set_property PACKAGE_PIN M25 [get_ports eth_txc]

    set_property IOSTANDARD LVCMOS18 [get_ports {eth_txd[3]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_txd[2]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_txd[1]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_txd[0]}]
    set_property IOSTANDARD LVCMOS18 [get_ports eth_txc]

    set_property PACKAGE_PIN K23 [get_ports eth_rx_ctl]
    set_property IOSTANDARD LVCMOS18 [get_ports eth_rx_ctl]

    set_property PACKAGE_PIN K26 [get_ports {eth_rxd[3]}]
    set_property PACKAGE_PIN K25 [get_ports {eth_rxd[2]}]
    set_property PACKAGE_PIN L25 [get_ports {eth_rxd[1]}]
    set_property PACKAGE_PIN L24 [get_ports {eth_rxd[0]}]
    set_property PACKAGE_PIN K22 [get_ports eth_rxc]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_rxd[3]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_rxd[2]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_rxd[1]}]
    set_property IOSTANDARD LVCMOS18 [get_ports {eth_rxd[0]}]
    set_property IOSTANDARD LVCMOS18 [get_ports eth_rxc]

    # Compress the BIN and speed up FPGA configuration (boot)
    set_property BITSTREAM.GENERAL.COMPRESS TRUE [current_design]
    set_property BITSTREAM.CONFIG.CONFIGRATE 63.8 [current_design]
    ```

    [Figure 7-29 Pin constraints written to the constraint file (the original figure is a VS Code screenshot of lines 1-35 of the XDC file)]{#fig-7-29}

## 7.9 Verification on the Board {#ch7-s9}

Once the whole FPGA project has been constrained, the bit file can be generated for verification on the board. After the bit file has been generated, check whether there are timing errors; as you can see, this design has no timing errors, as shown in the figure below:

![Figure 7-30 Timing results](<RK_KU5P.assets/p133_img2.png>){#fig-7-30 width=92%}

### 7.9.1 Hardware Connection and Changing the IP Address {#ch7-s9-1}

#### Hardware connection {.unnumbered .unlisted}

Connect one end of the network cable to the Ethernet port of the KU5P and the other end to the host PC. After connecting, power up the development board. The connection is shown in the figure below:

[]{#p134}

![Figure 7-31 Development board connection](<RK_KU5P.assets/p134_img1.jpg>){#fig-7-31 width=54%}

After the FPGA has powered up, you can check the negotiated speed between the RTL8211 PHY chip and the PC. Taking a Windows 11 environment as an example, the check is done as follows:

1.  Type "Control Panel" in the Start menu and click it to open the Control Panel.

    ![Figure 7-32 Finding the Control Panel](<RK_KU5P.assets/p134_img2.jpg>){#fig-7-32 width=54%}

2.  Click Network and Internet.

    ![Figure 7-33 Clicking Network](<RK_KU5P.assets/p134_img3.png>){#fig-7-33 width=60%}

3.  []{#p135}Click Network and Sharing Center.

    ![Figure 7-34 Clicking Network and Sharing Center](<RK_KU5P.assets/p135_img1.png>){#fig-7-34 width=78%}

4.  Click the adapter settings.

    ![Figure 7-35 Clicking the adapter settings](<RK_KU5P.assets/p135_img2.png>){#fig-7-35 width=86%}

5.  According to the identified network adapter, double-click it to open its options, as shown in the figure below:

    ![Figure 7-36 Clicking Ethernet](<RK_KU5P.assets/p135_img3.png>){#fig-7-36 width=79%}

6.  As shown in the red box in the figure below, the negotiated speed is 1 Gbps.

    []{#p136}

    ![Figure 7-37 Ethernet negotiated speed](<RK_KU5P.assets/p136_img1.png>){#fig-7-37 width=48%}

7.  Change the IP address of the PC according to the IP address in the program design. The target IP written in the code is 192.168.1.102, so the IP of the host PC must be changed to 192.168.1.102. Click Properties in the figure below to change it.

    ![Figure 7-38 Clicking Properties](<RK_KU5P.assets/p136_img2.png>){#fig-7-38 width=44%}

8.  Double-click Internet Protocol Version 4.

    []{#p137}

    ![Figure 7-39 Double-clicking Internet Protocol Version 4](<RK_KU5P.assets/p137_img1.png>){#fig-7-39 width=48%}

9.  After changing the IP address, the subnet mask can be left at its default.

    ![Figure 7-40 Changing the IP](<RK_KU5P.assets/p137_img2.png>){#fig-7-40 width=45%}

### 7.9.2 ICMP Verification {#ch7-s9-2}

1.  After the bit file has been downloaded, open "Start" and search for CMD to open the command prompt (*sic*; the original says "the Control Panel"), as shown in the figure below:

    []{#p138}

    ![Figure 7-41 Searching for CMD](<RK_KU5P.assets/p138_img1.png>){#fig-7-41 width=59%}

2.  Open CMD and run the ping command by entering "ping 192.168.1.10". If the information shown in the figure below is printed, the PC has successfully pinged the development board.

    ![Figure 7-42 Output of the ping command](<RK_KU5P.assets/p138_img2.png>){#fig-7-42 width=88%}

    The figure above shows that the development board replies normally: the PC has pinged the board successfully.

3.  In addition, before sending the ping (*sic*; the original says "pin") command, you can open the ILA and observe whether the data received by the FPGA conforms to the ICMP protocol format. The data in the ILA is shown below:

    ![Figure 7-43 ILA GMII receive data](<RK_KU5P.assets/p138_img3.png>){#fig-7-43 width=92%}

    The figure above shows that when the PC runs the ping command, the FPGA development board receives a packet that conforms to the MAC-layer receive data format; the red box in [Figure 7-43](#fig-7-43) marks that this is an ICMP request packet.

    ![Figure 7-44 ILA GMII receive data (*sic*; the figure shows the GMII transmit data)](<RK_KU5P.assets/p138_img4.png>){#fig-7-44 width=92%}

    The figure above shows that when the PC runs the ping command, the FPGA development board, after receiving a packet, replies with a []{#p139}packet that conforms to the MAC-layer transmit data format; the red box in [Figure 7-44](#fig-7-44) marks that this is an ICMP reply packet.

![Figure 7-45 Wireshark window after opening the Ethernet interface](<RK_KU5P.assets/p139_img1.png>){#fig-7-45 width=92%}

The figure above shows that packets sent over Ethernet by other applications have already been captured, but these packets were not sent by the development board. If we now send the "ping 192.168.1.10" command again in the PC command prompt window, we can see the data captured by Wireshark, as shown in the figure below.

![Figure 7-46 Data captured in Wireshark](<RK_KU5P.assets/p139_img2.png>){#fig-7-46 width=92%}

In the figure above, line 23 is the ICMP request packet sent by the host PC and line 24 is the ICMP reply packet returned by the development board. Click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

![Figure 7-47 Detailed data captured by Wireshark](<RK_KU5P.assets/p139_img3.png>){#fig-7-47 width=87%}

[]{#p140}

The figure above shows that the communication protocol is ICMP, the source IP address (the development board IP address) is 192.168.1.10 and the destination IP address (the PC IP address) is 192.168.1.102. The lower red box in the figure above is the hexadecimal data sent by the development board (with the preamble, SFD and CRC value removed); you can see that the ASCII (*sic*; the original says "ASIC") characters of the ICMP user data field are "abcdefghijklmn opqrstuvwabcdefg hi".

*Translator's note:* the figure actually shows line 23, the ICMP echo request sent by the PC (source 192.168.1.102, destination 192.168.1.10), not the reply returned by the development board; the user data is the same in both packets.

### 7.9.3 UDP Loopback Verification {#ch7-s9-3}

Next, let us look at the UDP loopback test. Open the network debugging assistant and set the protocol type to UDP; set the local host address to the IP address of the local connection (here 192.168.1.102); set the local host port to 1234; when the settings are done, click the [Open] button. The settings window is shown in the figure below:

![Figure 7-48 Settings in the network debugging assistant window](<RK_KU5P.assets/p140_img1.png>){#fig-7-48 width=57%}

When the above settings are complete, enter "Hello RIGUKE XCKU5P" in the network debugging assistant and send it as ASCII; the FPGA returns the same characters. The experimental result is shown in the figure below:

![Figure 7-49 Loopback result in the network assistant](<RK_KU5P.assets/p140_img2.jpg>){#fig-7-49 width=56%}

*Translator's note:* in the original the greeting "Hello" is typed in Chinese, both in the text and in the figure; the byte counts in the log (ASCII/13, ASCII/20) correspond to the Chinese greeting.

Next, capture the packets of the Ethernet port with Wireshark; the window is shown in the figure below:

[]{#p141}

![Figure 7-50 Wireshark capture result](<RK_KU5P.assets/p141_img1.png>){#fig-7-50 width=86%}

In the figure above, line 11 is the ARP request packet sent by the host PC, line 12 is the ARP reply packet returned by the development board, line 17 is the UDP packet sent by the host PC and line 18 is the UDP packet returned by the development board. Double-click the packet returned by the development board to see the detailed data sent by the board, as shown in the figure below:

![Figure 7-51 Detailed data captured by Wireshark](<RK_KU5P.assets/p141_img2.png>){#fig-7-51 width=92%}

The figure above shows that the source IP address (the PC IP address) is 192.168.1.102, the destination IP address (the development board IP address) is 192.168.1.10, and both the source and destination port numbers are 1234. You can see that the ASCII (*sic*; the original says "ASIC") characters of the UDP user data field are "Hello RIGUKE XCKU5P".

*Translator's note:* the figure actually shows line 17 (the packet sent by the PC, which matches the addresses given above), and its data field reads "RK-ZYNQ7020-F" rather than the string given in the text.

## 7.10 Chapter Summary {#ch7-s10}

This concludes the Ethernet UDP test experiment. Through this experiment, readers should now have some understanding of the concept of UDP and of the UDP protocol. We hope you will spend some more time consolidating your study of the UDP protocol and fully master the UDP content of this chapter.

[]{#p142}

# Chapter 8. QSFP-Based Eye Diagram Test Experiment {#ch8}

In modern communications and data centers, ever more attention is paid to data transfer rates. QSFP, an advanced fiber-optic solution, outperforms the 4-channel CX4 interface in both speed and density, and plays a vital role in connecting equipment and achieving high-bandwidth transmission. In this chapter we use the FPGA development board to perform an eye diagram test of the QSFP interface.

## 8.1 Introduction {#ch8-s1}

### 8.1.1 Introduction to QSFP {#ch8-s1-1}

QSFP, short for Quad Small Form-factor Pluggable, is a four-channel small form-factor pluggable optical module with four independent full-duplex transmit/receive channels. It was originally designed to replace the single-channel SFP with a high-density optical module. It uses a compact modular design whose size is about 30% larger than a traditional SFP module (compliant with the IEEE 802.3ba standard), is compatible with industry-standard slots and supports hot swapping. It integrates four independent full-duplex optical channels, each supporting bidirectional parallel transmission, with the fiber connection made through MPO (Multi-Fiber Push-On) or LC connectors. The single-channel rate ranges from 100 Mbps to 10 Gbps (with flexible 1G/2.5G/5G/10 Gbps configuration), and aggregating the four channels gives a transmission bandwidth of up to 40 Gbps (QSFP-40G). It supports the QSFP+ (enhanced) standard and is compatible with higher rates such as 28 Gbps (QSFP28) and 56 Gbps (QSFP56), meeting the needs of 100G/200G/400G network architectures. It is widely used in high-density interconnect scenarios such as 10G/40G Ethernet, InfiniBand QDR/FDR, OTN (optical transport network) and the aggregation layer of metropolitan area networks.

![Figure 8-1 Comparison of optical module speeds](<RK_KU5P.assets/p142_img1.png>){#fig-8-1 width=92%}

Since its debut in 2006, the QSFP optical module, with its innovative 4-channel transmission design in which each channel supports rates of up to 10 Gbps for a total of 40 Gbps, quickly took an important place in data center interconnects, server connections and switch links. As the technology evolved, QSFP+ followed, raising the per-channel rate substantially to 14 Gbps for a total of 56 Gbps and providing an ideal solution for specific applications that need higher bandwidth. In 2016 the arrival of QSFP28 pushed the rate to a new height, supporting a transmission rate of 100 Gbps and fully meeting the pressing demand for high-speed data transmission.

[]{#p143}

![Figure 8-2 QSFP optical module](<RK_KU5P.assets/p143_img1.png>){#fig-8-2 width=92%}

The QSFP package complies with the MSA standard and IEEE standards, which ensures compatibility and interoperability between different vendors. This compatibility allows QSFP modules to be used interchangeably in equipment of different brands, providing flexibility and scalability. It supports high-speed data transmission of up to 40 Gbps; this high-speed capability lets it meet the requirements for fast data transmission in large-scale data centers and high-performance computing environments. Many mature key technologies of XFP are used in the QSFP design, and its speed and density are both better than those of the 4-channel CX4 interface. The density of QSFP can reach 4 times that of XFP and 3 times that of SFP+; the QSFP interface, with 4 channels and a higher density than CX4, has been adopted by the InfiniBand standard. The QSFP package supports many different transmission protocols, such as Ethernet, Fibre Channel and InfiniBand. This flexibility makes QSFP modules suitable for different types of application scenarios, such as switches, routers, host bus adapters, enterprise storage and multi-channel interconnects, providing a wide range of connectivity solutions. The QSFP package is a commonly used high-speed data transmission solution with advantages such as high density, high-speed transmission, strong compatibility, flexibility, low power consumption and high stability. As data centers and high-performance computing environments continue to develop, the QSFP package will continue to play an important role in providing fast, efficient data transmission.

### 8.1.2 Introduction to the QSFP28 Interfaces {#ch8-s1-2}

Two kinds of QSFP28 interfaces are commonly used on the market today: one is the MTP/MPO interface and the other is the LC interface. Optical modules with different interfaces must be paired with different types of fiber cable, and QSFPs with the two kinds of interface each have their own characteristics:

#### MTP/MPO interface {.unnumbered .unlisted}

MTP is in effect an upgraded version of MPO, and the two are compatible with each other to a certain extent. An optical module with an MTP/MPO interface is usually connected to an 8-fiber or 12-fiber MTP/MPO (female) fiber patch cord.

[]{#p144}

![Figure 8-3 Optical module with an MTP/MPO interface](<RK_KU5P.assets/p144_img1.jpg>){#fig-8-3 width=92%}

The transmission distance is generally short, though a few models reach longer distances. In a 100G optical module with an MTP/MPO interface, at the transmit end the transmitter converts the incoming parallel electrical signals into parallel optical signals through a laser driver array; at the receive end, the receiver converts the optical signals into electrical output signals through a PIN photodetector array and TIA transimpedance amplifiers. A 100G optical module with an MTP/MPO interface can make a 100G direct connection over a single 12-fiber MTP/MPO patch cord, or a 4x25G connection over a single 12-fiber MTP-LC breakout patch cord.

![Figure 8-4 Working principle of an optical module with an MTP/MPO interface](<RK_KU5P.assets/p144_img2.png>){#fig-8-4 width=92%}

#### LC interface {.unnumbered .unlisted}

An optical module with an LC interface is usually connected to an LC duplex fiber patch cord. The transmission distance is generally long, though a few models reach shorter distances.

![Figure 8-5 Optical module with an LC interface](<RK_KU5P.assets/p144_img3.jpg>){#fig-8-5 width=92%}

In a 100G optical module with an LC interface, at the transmit end four 25G serial channels transmit data simultaneously. When this serial data reaches the laser drivers, the laser drivers control the wavelengths using directly modulated semiconductor lasers, and the modulated optical signals are combined by a multiplexer and then transmitted. At the receive end a demultiplexer splits the optical signal back onto 4 channels at 25 Gbps each, each channel having a different wavelength. Finally, the data is recovered by a PIN photodetector array and TIA transimpedance amplifiers and passed on as electrical signals. Unlike the 100G optical module with an MTP interface, the 100G optical module with an LC interface uses duplex bidirectional transmission and cannot be used for 4x25G connections.

[]{#p145}

![Figure 8-6 Working principle of an optical module with an LC interface](<RK_KU5P.assets/p145_img1.png>){#fig-8-6 width=92%}

## 8.2 Hardware Design {#ch8-s2}

The development board carries one QSFP28 interface; its schematic is shown in the figure below:

![Figure 8-7 QSFP hardware schematic](<RK_KU5P.assets/p145_img2.jpg>){#fig-8-7 width=92%}

In the schematic of the QSFP connector, pay attention to the QSFP\_MODSELL, QSFP\_RESETL and QSFP\_LPMODE pins.

ModSelL is an output pin (from the module's point of view) used to select the module (the I2C slave). When it is pulled low by the board under test, I2C communication takes place; when the host PC ticks the ModSelL control box and issues the control signal, the control device pulls []{#p146}it high and disconnects I2C communication with the board under test.

The ResetL pin must be pulled up to a high level; when the host PC issues the RESET control signal, an IO of the control device drives it low and starts resetting the control device and the electrical chip.

LpMode must likewise be pulled up to a high level; it is controlled through the control device. Next let us look at the BANK in which the GTH transceivers are located and the clock selection.

![Figure 8-8 GTH BANK](<RK_KU5P.assets/p146_img1.png>){#fig-8-8 width=92%}

## 8.3 Experiment Task {#ch8-s3}

The task of this experiment is to use the official IBERT IP to verify the communication performance of QSFP. Specifically, the eye diagram of the optical port is observed in the Vivado software, and the quality of the communication is confirmed from the eye diagram.

## 8.4 Program Design {#ch8-s4}

1.  This experiment uses the official example design directly to verify the communication performance of the optical port, so simply create a new project and add the IBERT IP to it, as shown in the figure below:

    ![Figure 8-9 Adding the IBERT IP](<RK_KU5P.assets/p146_img2.png>){#fig-8-9 width=92%}

2.  After double-clicking it, start configuring the IBERT IP as shown in the figure below:

    []{#p147}

    ![Figure 8-10 Protocol Definition options](<RK_KU5P.assets/p147_img1.png>){#fig-8-10 width=92%}

    Component Name: the name given to the current IP.

    Number of Protocols: the number of protocols; up to three custom protocols are supported.

    LineRate(Gbps): the channel rate of the current protocol. As already mentioned in the introduction, GTY supports rates from 500 Mb/s to 32.75 Gb/s; this experiment sets it to 25 Gbps.

    DataWidth: 80 bits by default.

    Refclk(MHz): the dedicated external clock input on the board is 156.25 MHz, so 156.25 MHz is selected here.

    Quad Count: the KU5P has 4 Quads and the QSFP uses only one of them, so the default of 1 is kept.

    PLL: the communication rate here reaches 25 Gbps, so QPLL is recommended.

    **Advanced Settings**

    ![Figure 8-11 Advanced Setting options](<RK_KU5P.assets/p147_img2.png>){#fig-8-11 width=92%}

    Insertion loss at Nyquist (dB): specifies the insertion loss (in dB) of the channel between the transmitter and the receiver at the Nyquist frequency.

    Equalization mode: selects the equalization mode. When Auto is selected, the mode is set automatically from the channel insertion loss: DFE mode is used above 14 dB (*sic*; the original says "14d"), otherwise LPM mode.

    Link coupling: AC or DC can be selected. If external AC coupling is already enabled in the application, select "AC"; otherwise select "DC".

    Termination: selects the receiver termination voltage.

    Programmable termination voltage (mV): when Termination is set to programmable, selects the termination voltage in mV.

    PPM offset between receiver and transmitter: specifies, in PPM, the offset between the received data and the transmitted data. For example, if the protocol specifies ±100 ppm, enter 200 in this field. This offset affects the receive CDR settings.

    Spread spectrum clocking: specifies the spread spectrum clocking (SSC) modulation in PPM; SSC affects the receive CDR.

    **Protocol Selection**

    []{#p148}

    ![Figure 8-12 Protocol Selection options](<RK_KU5P.assets/p148_img1.png>){#fig-8-12 width=92%}

    GTYLocation: selects the Quad location. The chip used in this experiment has only 4 Quads in total; location 225 is selected.

    Protocol Selected: selects the protocol. In this experiment 1 protocol was chosen in the "Number of Protocols" option, so there is only one by default here.

    Refclk Selection: selects the reference clock, i.e. the external input clock of the corresponding optical-port transceiver, so MGTREFCLK1\_225 is selected here (*translator's note:* the figure shows MGTREFCLK0 225).

    **Clocking Setting**

    ![Figure 8-13 Clocking Setting options](<RK_KU5P.assets/p148_img2.png>){#fig-8-13 width=92%}

    Source: the system clock of IBERT can come either from an external input or from a Quad clock; this experiment selects the Quad clock.

3.  At this point the whole IBERT configuration is finished. Next, generate an official test example design: right-click the IP core in the project and select the Open IP Example Design option, as shown in the figure below:

    ![Figure 8-14 Creating the official example design](<RK_KU5P.assets/p148_img3.png>){#fig-8-14 width=60%}

4.  Add the QSFP control signals to the official example design; the signals added are shown in the figure below:

    []{#p149}

    ```verilog
    `define C_NUM_GTY_QUADS 1
    `define C_GTY_TOTAL_CH 4
    `define C_GTY_REFCLKS_USED 1
    module example_ibert_ultrascale_gty_0
    (
      // GT top level ports
      output [(`C_GTY_TOTAL_CH)-1:0]    gty_txn_o,
      output [(`C_GTY_TOTAL_CH)-1:0]    gty_txp_o,
      input  [(`C_GTY_TOTAL_CH)-1:0]      gty_rxn_i,
      input  [(`C_GTY_TOTAL_CH)-1:0]    gty_rxp_i,
      input  [`C_GTY_REFCLKS_USED-1:0]      gty_refclk0p_i,
      input  [`C_GTY_REFCLKS_USED-1:0]      gty_refclk0n_i,
      input  [`C_GTY_REFCLKS_USED-1:0]      gty_refclk1p_i,
      input  [`C_GTY_REFCLKS_USED-1:0]      gty_refclk1n_i,

      output                             qsfp_modsell ,
      output                             qsfp_resetl  ,
      output                             qsfp_lpmode
    );

    assign qsfp_modsell = 0;
    assign qsfp_resetl  = 1;
    assign qsfp_lpmode  = 0;
    ```

    [Figure 8-15 Adding the QSFP control pins (the original figure is a VS Code screenshot of lines 29-52 of the example design; lines 44-51 are boxed)]{#fig-8-15}

    qsfp\_modsell, qsfp\_resetl and qsfp\_lpmode are assigned according to the optical module protocol: qsfp\_modsell is pulled low to enable I2C communication, and qsfp\_resetl and qsfp\_lpmode are pulled high and controlled through the control device. The officially generated code is fairly simple: two pairs of differential clocks are brought in from outside, converted to single-ended clock signals by IBUFDS\_GTE4 and fed into the IBERT IP, and all the remaining logic is done by the IBERT IP.

    *Translator's note:* in the code above, qsfp\_lpmode is assigned 0, not 1.

    After the above changes are complete, constrain the pins directly; the constraints of the control signals are shown in the figure below:

    ![Figure 8-16 Constraining the QSFP control signals](<RK_KU5P.assets/p149_img2.png>){#fig-8-16 width=92%}

    After the constraints are complete, generate the bit file directly.

## 8.5 Download and Verification {#ch8-s5}

Before downloading and verifying, first connect the QSFP module to the board, as shown in the figure below:

[]{#p150}

![Figure 8-17 Inserting the QSFP optical module](<RK_KU5P.assets/p150_img1.jpg>){#fig-8-17 width=67%}

Then connect the power supply and the JTAG interface, download the bitstream file to the development board, open the IBERT observation window and click auto connect, as shown in the figure below:

![Figure 8-18 Opening auto connect](<RK_KU5P.assets/p150_img2.png>){#fig-8-18 width=92%}

In the window that pops up, click "OK"; the Serial I/O Links window then shows the operating status of the GTY interfaces, as shown in the figure below:

![Figure 8-19 Serial I/O Links window](<RK_KU5P.assets/p150_img3.jpg>){#fig-8-19 width=92%}

If some channels are not connected, this can be fixed by clicking TX Reset and RX Reset on the right:

[]{#p151}

![Figure 8-20 Adjusting unconnected channels](<RK_KU5P.assets/p151_img1.png>){#fig-8-20 width=92%}

Because the Serial I/O Links window is rather long, I folded the whole graphical interface a little when taking the screenshot. You can see that it has a great many columns; we only need to focus on the following:

Erros (*sic*; "Errors"): this column shows whether the current communication has errors; "0E0" means the communication is correct.

BERT Reset: resets the IP. Sometimes the test shows errors in the Erros column because the link was unstable at the start; we can reset the IP and observe again.

TX Pattern/ RX Pattern: the type of PRBS data generated.

RX PLL Status/ TX PLL Status: these two columns show the state of the reference clock. The IBERT test can only be carried out when both columns show "Locked"; otherwise there is a problem with the reference clock.

In the Serial I/O Links window we can see that the Erros column of the current test shows "0E0", which means the communication has no errors. To evaluate the communication performance further, we can also open the eye diagram of the optical port, as shown below:

![Figure 8-21 Opening the eye diagram](<RK_KU5P.assets/p151_img2.png>){#fig-8-21 width=92%}

![Figure 8-22 Eye diagram of optical port A](<RK_KU5P.assets/p151_img3.png>){#fig-8-22 width=92%}

In general, the bluer an area of the eye diagram, the smaller the BER, meaning that the bit error rate in that area is lower or there are practically no bit errors. The redder the color, the higher the bit error rate in that area. Generally speaking, the wider the eye of the eye diagram is open, the better the data transmission signal.

[]{#p152}

# Chapter 9. Installing the PCIe Driver on Windows {#ch9}

PCI Express (peripheral component interconnect express), PCIe for short, is a high-speed serial computer expansion bus standard. It is the third-generation high-performance I/O bus used to interconnect peripheral devices in applications such as computing and communication platforms. It was proposed by Intel in 2001, when it was called "3GIO", and was intended to replace the two previous generations of bus standards. The first generation of buses includes ISA, EISA, VESA and the Micro Channel bus, while the second generation includes PCI, AGP and PCI-X.

## 9.1 Introduction to the PCIe Bus {#ch9-s1}

The PCI Express bus inherits the most useful features of the second-generation bus architecture and adopts new developments in computer architecture. For example, PCI Express uses the same usage model and load-store communication model as PCI and PCI-X. However, unlike the shared parallel architecture of the PCI bus, the PCI Express bus uses high-speed serial transmission, which supports higher frequencies, and the connected devices no longer share the bus bandwidth as they do on the PCI bus. In addition, the PCI Express bus introduces some new features, such as a flow control mechanism, quality of service management (QoS), hot-plug support, data integrity and a new error handling mechanism. Moreover, the PCI Express bus stays compatible with the PCI bus at the system software level, which minimizes the difficulty of porting system software from the original PCI bus architecture to the PCI Express bus architecture.

PCI Express can be used as the bus that interconnects all peripheral I/O devices in mobile devices, desktop computers, workstations, servers, embedded computing and communication platforms. The figure below is the block diagram of a computer motherboard that I once used. You can see that, besides the graphics card GPU using the PCIe bus, the CPU and the south bridge also communicate over the PCIe bus.

[]{#p153}

![Figure 9-1 PCIe in a computer motherboard](<RK_KU5P.assets/p153_img1.png>){#fig-9-1 width=58%}

The south bridge transfers the data of USB peripherals, SATA hard disks, M.2 drives and PCIe expansion slots to the CPU over the PCIe bus, which shows how fast its transfer rate and how large its bandwidth are. [Figure 9-2](#fig-9-2) shows the transfer rates of the different PCIe versions. Taking the PCIe 2.0 version (Gen 2.0) proposed in 2006 as an example, its transfer rate reaches 5GT/s, and this is only its one-direction, single-lane transfer rate; that is, the one-direction single-lane bandwidth of PCIe is 500MB/s (for the bandwidth calculation see [9.3 PCIe Bandwidth Calculation](#ch9-s3)). The PCIe bus is a full-duplex bus that supports up to 32 lanes; taking 32 lanes as an example, its one-direction bandwidth is as high as 32\*500MB/s=16GB/s.

![Figure 9-2 Transfer rates of the different PCIe versions](<RK_KU5P.assets/p153_img2.png>){#fig-9-2 width=89%}

[]{#p154}

The PCIe bus is widely used in real engineering practice, mainly in fiber optics, PCIe data acquisition cards, FPGA accelerator cards, storage subsystems and all other places that need high-speed data exchange with the host.

## 9.2 PCIe Bus Architecture {#ch9-s2}

Now that we know what the PCIe bus is, let us take a brief look at its architecture. There are two reasons why it is only a brief look rather than a detailed introduction. First, as a high-speed bus, the PCIe bus has a rather complex architecture, and a detailed introduction is not possible in the space available. Second, the PCIe IP provided by Xilinx exposes an AXI interface to the outside and encapsulates the PCIe bus protocol architecture, which simplifies PCIe development, especially with the XDMA IP used in this chapter.

Similar to the OSI model of Ethernet, the PCIe bus architecture is a layered protocol architecture divided into the transaction layer (Transaction Layer), the data link layer (Data Link Layer) and the physical layer (Physical Layer). Each of these layers is divided into two parts: one part processes outbound information (to be sent), and the other processes inbound information (received).

![Figure 9-3 PCIe layered architecture and packets](<RK_KU5P.assets/p154_img1.png>){#fig-9-3 width=92%}

In the PCIe architecture, packets are used to pass information between devices. Packets are formed in the transaction layer and the data link layer to carry information from the sending device to the receiving device.

### Transaction layer {.unnumbered .unlisted}

The main job of the transaction layer is to assemble and disassemble transaction layer packets, TLPs (Transaction Layer Packet). The transaction layer receives data from the core layer of the PCIe device and encapsulates it into TLPs. TLPs are used to convey transactions, such as reads and writes, and to determine the type of event. The transaction layer is also responsible for managing credit-based flow control of TLPs. Every request packet that requires a response packet is implemented as a split transaction. Every packet has a unique identifier that allows the response packet to be directed to the correct originator. The packet format supports different forms of addressing, depending on the type of transaction (memory, I/O, configuration and message). Packets may also have attributes such as No Snoop, Relaxed Ordering and ID-based ordering (IDO). The transaction layer supports four address spaces: the three PCI address spaces (memory, I/O and configuration) plus a message space. The specification uses the message space to support all the sideband signals of earlier PCI, such as interrupts and power-management requests, as in-band message transactions.

### Data link layer {.unnumbered .unlisted}

The data link layer acts as the intermediate stage between the transaction layer and the physical layer. Its main jobs include link management and data integrity, including error detection and error correction. The transmitting side of the data link layer accepts the TLPs assembled by the transaction layer, calculates and applies the data protection code and the TLP sequence number, and submits them to the physical layer for transmission on the link. []{#p155}The receiving data link layer is responsible for checking the integrity of the received TLPs and submitting them to the transaction layer for further processing. When a TLP error is detected, this layer is responsible for requesting retransmission of the TLP until the information is received correctly or the link is determined to have failed. The data link layer also generates and consumes packets used for link management functions. To distinguish these packets from those used by the transaction layer (TLPs), the term "data link layer packet (DLLP)" is used when referring to packets generated and consumed in the data link layer.

### Physical layer {.unnumbered .unlisted}

The physical layer of the PCIe bus provides the transmission medium for data communication between PCIe devices and a reliable physical environment for data transfer. The physical layer includes all the circuitry for interface operation, including drivers and input buffers, parallel-to-serial and serial-to-parallel conversion, PLLs and impedance-matching circuits. It also includes the logic functions related to interface initialization and maintenance. The physical layer exchanges information with the data link layer in an implementation-specific format. This layer is responsible for converting the information received from the data link layer into an appropriate serialized format and transmitting it over the PCI Express link at a frequency and width compatible with the device connected to the other end of the link.

The physical layer is the most important part of the PCIe architecture and also the hardest to implement (this layer is transparent to the user, and you do not need to care about it when developing PCIe programs). The physical layer of the PCIe bus defines the LTSSM (Link Training and Status State Machine), which the PCIe link uses to manage the link state and to perform link training, link recovery and power management.

The PCIe bus uses point-to-point connections: only one device can be connected at each end of a PCIe link, and the two devices are each other's data transmitter and data receiver. Because PCIe supports full-duplex communication, both the transmitter and the receiver contain TX (transmit logic) and RX (receive logic).

A data path (Lane) of the physical link of the PCIe bus contains two pairs of differential signals, made up of 4 signal lines in total. The TX of the transmitter and the RX of the receiver are connected by one differential pair; this link is called the transmit link of the transmitter and is also the receive link of the receiver. The RX of the transmitter and the TX of the receiver are connected by the other differential pair; this link is called the receive link of the transmitter and is also the transmit link of the receiver. A PCIe link can consist of several Lanes.

At present a PCIe link can support 1, 2, 4, 8, 12, 16 and 32 Lanes, that is, PCIe links of ×1, ×2, ×4, ×8, ×12, ×16 and ×32 width. The bus frequency used on each Lane depends on the version of the PCIe bus.

## 9.3 PCIe Bandwidth Calculation {#ch9-s3}

Different PCIe bus specifications define different bus frequencies and link encoding schemes, as shown in the table below:

```{=typst}
#[
#show figure: set block(breakable: true)
#show figure.where(kind: table): set figure.caption(position: top)
#set text(hyphenate: false)
#set par(justify: false)
#figure(
  kind: table,
  caption: [Table 9-1 Relationship between the PCIe bus specification, bus frequency and encoding],
  table(
    columns: (12%, 18%, 14%, 15%, 20%, 21%),
    stroke: 0.5pt,
    align: center + horizon,
    table.header([PCIe version], [Encoding], [Bus frequency], [Transfer rate], [Single-Lane peak bandwidth (x1)], [Dual-Lane peak bandwidth (x2)]),
    [1.x], [8/10b encoding], [2.5GHz], [2.5GT/s], [250MB/s], [500MB/s],
    [2.x], [8/10b encoding], [5GHz], [5GT/s], [500MB/s], [1GB/s],
    [3.0], [128/130b encoding], [8GHz], [8GT/s], [984.6MB/s], [1.969GB/s],
    [4.0], [128/130b encoding], [16GHz], [16GT/s], [1.969GB/s], [3.938GB/s],
    [5.0], [128/130b encoding], [32GHz], [32or25GT/s], [3.9or3.08GB/s], [7.8or6.16GB/s],
  ),
) <tbl-9-1>
]
```

GT/s — Giga transation (*sic*; "transfers") per second (giga-transfers per second), i.e. the number of transfers per second. It mainly describes the rate attribute of the physical-layer communication protocol and need not be tied to the link width and so on.

Gbps — Giga bits per second (gigabits per second). There is no fixed conversion ratio between GT/s and Gbps; it depends on the line encoding scheme.

[]{#p156}

The transfer rate is given in transfers per second, GT/s, rather than in bits per second, Gbps, because the transfers include overhead bits that provide no additional throughput. For example, PCIe 1.x and PCIe 2.x use the 8b/10b encoding scheme, which takes up 20% (2/10) of the raw channel bandwidth.

On the PCIe bus, GT/s is used to calculate the peak bandwidth of a PCIe link, that is, its maximum throughput. The formula is as follows:

Throughput = transfer rate \* line encoding scheme

For example, the PCIe 2.0 protocol has a transfer rate of 5.0GT/s, i.e. 5G bits are transferred per second on each Lane; but this does not mean that each Lane of the PCIe 2.0 protocol supports a rate of 5Gbps, because the physical-layer protocol of PCIe 2.0 uses the 8b/10b encoding scheme. That is, for every 8 bits transferred, 10 bits have to be sent, and the extra 2 bits carry no information meaningful to the upper layers. Therefore each Lane of the PCIe 2.0 protocol supports a bandwidth of 5GT/s\*8/10=4Gbps=500MB/s.

Likewise, the PCIe 3.0 protocol has a transfer rate of 8.0GT/s, i.e. each Lane supports transferring 8G bits per second, and the physical-layer protocol of PCIe 3.0 uses the 128b/130b line encoding scheme. That is, for every 128 bits transferred, 130 bits have to be sent. Therefore each Lane of the PCIe 3.0 protocol supports a bandwidth of 8GT/s \* 28/130 (*sic*; 128/130) = 7.877Gbps = 984.6MB/s.

Taking a PCIe 3.0 x8 channel as an example, the usable bandwidth of x8 is 7.877Gbps \* 8 = 63Gbps = 7.88GB/s.

## 9.4 XDMA Overview {#ch9-s4}

For the KU5 series FPGA chips, Xilinx provides 3 PCIe-related IPs, as shown in the figure below:

![Figure 9-4 The 3 PCIe-related IPs](<RK_KU5P.assets/p156_img1.png>){#fig-9-4 width=92%}

As the figure above shows, DMA/Bridge Subsystem for PCI Express provides both an AXI4 interface and an AXI4-stream interface, and Queue DMA Subsystem for PCI Express also provides both an AXI4 interface and an AXI4-stream interface. The user-side interface of the UltraScale+ Integrated Block(PCIE4) for PCI Express IP is an AXI4-stream interface. Apart from the different interfaces, how do these three PCIe IPs provided by Xilinx differ?

Below I explain the differences between these three PCIe IPs based on what I have learned about the IPs themselves.

The UltraScale+ Integrated Block(PCIE4) for PCI Express IP is the most basic PCIe IP. It implements the physical layer, link layer and transaction layer of PCIe and presents to the user TLP packets defined on an AXI4-stream interface. Its block diagram is as follows:

[]{#p157}

![Figure 9-5 Block diagram and interfaces of the UltraScale+ Integrated Block(PCIE4) for PCI Express IP](<RK_KU5P.assets/p157_img1.png>){#fig-9-5 width=63%}

This IP leaves most of the development work to the user. To send data to the host, the user has to assemble MEM\_WR transaction packets in logic and send them to the AXI4-stream interface; likewise, to get data from the host, the user has to send a MEM\_RD transaction packet, then receive the COMPLETE transaction packet and extract the data from it. Using this IP core requires a clear understanding of the PCIe protocol, especially of the TLP packet format.

Queue DMA Subsystem for PCI Express (QDMA) is designed to implement high-performance DMA using the concept of multiple queues, for use together with the PCI Express 3.x Integrated Block. It differs from DMA/Bridge Subsystem for PCI Express in that the latter uses multiple AMD (*sic*) card-to-host (C2H) and host-to-card (H2C) channels. It is not described further here; if you are interested, see the official manual PG302.

[]{#p158}

![Figure 9-6 AXI Bridge for PCI Express Gen3 Subsystem architecture (*sic*; the figure shows the QDMA architecture)](<RK_KU5P.assets/p158_img1.png>){#fig-9-6 width=92%}

DMA/Bridge Subsystem for PCI Express, also called XDMA, has the architecture shown in [Figure 9-7](#fig-9-7). Compared with the previous IP, this IP not only does the packet assembly and disassembly of the transaction layer but also adds a complete DMA engine. Although it uses the most resources of the three, it is also the easiest of the three IPs to develop with: you can use this IP to develop PCIe even without knowing anything about the PCIe bus protocol. In addition, Xilinx also provides drivers for this IP for the Windows and Linux operating systems, which saves FPGA engineers the trouble of writing their own system drivers for testing, so this IP was welcomed by FPGA engineers as soon as it was released.

Of course, everything has two sides. Although XDMA is simple and easy to use, it also has its limitations, mainly in two respects:

-   As the DMA in its name suggests, XDMA is suited to bulk data transfer scenarios, not to small-data scenarios.

-   XDMA can only be used for PCIe endpoint devices, not for a Root Port, whereas the other two IPs can be used both for endpoint devices and for a Root Port.

PCIe endpoint devices include PCIe video capture cards, graphics cards and so on. Put simply, a PCIe endpoint device has only a PCIe gold-finger edge connector and no PCIe slot, whereas a Root Port has PCIe slots into which PCIe endpoint devices can be plugged. Since most PCIe application development is for PCIe endpoints, the second limitation actually matters little.

[]{#p159}

![Figure 9-7 XDMA IP system block diagram](<RK_KU5P.assets/p159_img1.png>){#fig-9-7 width=92%}

*Translator's note:* in [Figure 9-7](#fig-9-7) the second configuration port is labelled "Config Master (AXI4-Lite Slave)" as in the source figure; the text below describes it as the AXI4-Lite Slave configuration interface.

XDMA's full name is Xilinx DMA/Bridge Subsystem for PCI Express, literally the Xilinx DMA/Bridge subsystem for PCI Express (PCIe). XDMA implements a high-performance, configurable Scatter Gather DMA that can be used with the PCI Express 2.1 and 3.x integrated blocks.

XDMA generally uses the AXI4 interface. The AXI4 interface can be added to the system bus interconnect and is suited to asynchronous transfer of large amounts of data, and XDMA is usually used together with BRAM or DDR memory. The AXI4-Stream interface is suited to low-latency streaming data transfer.

XDMA allows data to be moved between host memory and the DMA subsystem. It does this by operating on "descriptors" that contain information about the source, destination and amount of the data to be transferred. These direct memory transfers can be used both for host-to-card (Host to Card, H2C) transfers and for card-to-host (Card to Host, C2H) transfers. The DMA can be configured to have one AXI4 Master interface shared by all channels, or to provide one AXI4 Stream interface for each enabled channel. Memory transfers are specified per channel by linked lists of descriptors, which the DMA fetches from host memory and processes. Events such as descriptor completion and errors are signalled by interrupts. XDMA also provides up to 16 user interrupt lines that generate interrupts to the host.

The host can access the user logic directly through the following two interfaces:

1.  AXI4-Lite Master configuration interface: this port is a fixed 32-bit port used for non-performance-critical access to user configuration and status registers.

2.  AXI Memory Mapped Master CQ bypass (Bypass) port: this port has the same width as the DMA channel datapath and is intended for high-bandwidth access to user memory, as may be needed in applications such as peer-to-peer transfers.

The user logic can access the XDMA internal configuration and status registers through the AXI4-Lite Slave configuration interface. Requests mastered on this interface are not forwarded to PCI Express.

[]{#p160}

The XDMA core architecture supports a wide range of computing and communication target applications, with emphasis on performance, cost, scalability, feature extensibility and mission-critical reliability. Typical applications include:

-   Data communication networks

-   Telecommunication networks

-   Broadband wired and wireless applications

-   Network interface cards

-   Chip-to-chip and backplane interface cards

-   Server add-in cards for various applications

## 9.5 XDMA Driver Installation {#ch9-s5}

To improve the PCIe interrupt response, a function that clears the interrupt register is added to the interrupt event dispatch function in the xdma.lib library of the driver.

```c
VOID EvtUserInterruptDpc(IN WDFINTERRUPT interrupt, IN WDFOBJECT device)
// Deferred interrupt service handler
{
    UNREFERENCED_PARAMETER(device);
    IRQ_CONTEXT* irq = GetIrqContext(interrupt);
    EXPECT(irq != NULL);
    XDMA_EVENT* userEvent = &irq->xdma->userEvents[irq->eventId];
    EXPECT(userEvent != NULL);

    // message id and event id are same
    if (userEvent->work != NULL) {
        TraceInfo(DBG_IRQ, "event_%d executing work handler", irq->eventId);
        userEvent->work(irq->eventId, userEvent->userData);
    }

    // reenable interrupt


    WdfInterruptAcquireLock(interrupt);
    PUCHAR writeAddr = (PUCHAR)irq->xdma->bar[irq->xdma->userBarIdx];
    volatile ULONG irq_req = BIT_N(irq->eventId);
    WRITE_REGISTER_BUFFER_ULONG((volatile ULONG*)writeAddr, (PULONG)&irq_req, 1);
    irq->regs->userIntEnableW1S = BIT_N(irq->eventId);
    WdfInterruptReleaseLock(interrupt);
}
```

*Translator's note:* the original shows the code above as a Visual Studio screenshot of lines 509-533 of the driver source, with lines 528-530 boxed.

[]{#p161}

```c
VOID EvtInterruptDpc(IN WDFINTERRUPT interrupt, IN WDFOBJECT device)
// Deferred interrupt service handler
{
    UNREFERENCED_PARAMETER(device);
    PIRQ_CONTEXT irq = GetIrqContext(interrupt);

    // dma engine interrupt pending?
    TraceVerbose(DBG_IRQ, "channelIrqPending=0x%08X", irq->channelIrqPending);
    for (UINT dir = H2C; dir < 2; dir++) { // 0=H2C, 1=C2H
        for (UINT channel = 0; channel < XDMA_MAX_NUM_CHANNELS; channel++) {
            XDMA_ENGINE* engine = &irq->xdma->engines[channel][dir];
            if (engine->enabled && (irq->channelIrqPending & engine->irqBitMask)) {
                TraceInfo(DBG_IRQ, "%s_%u servicing interrupt", DirectionToString(dir), channel);
                ASSERT(engine->work != NULL);
                engine->work(engine);
            }
        }
    }

    // user event interrupt pending?
    TraceVerbose(DBG_IRQ, "userIrqPending=0x%08X", irq->userIrqPending);
    for (UINT i = 0; i < XDMA_MAX_USER_IRQ; ++i) {
        XDMA_EVENT* userEvent = &irq->xdma->userEvents[i];
        if (irq->userIrqPending & BIT_N(i)) {
            if (userEvent->work != NULL) {
                userEvent->work(i, userEvent->userData);
            }
        }
    }

    // re-enable interrupts


    WdfInterruptAcquireLock(interrupt);
    irq->regs->channelIntEnableW1S = irq->channelIrqPending;
    irq->channelIrqPending = 0x0;

    // FIXME - Remove the user interrupt source condition before reenabling the user interrupt
    // This depends on user logic and how the interrupt has been triggered!
    // This reference driver puts the responsibility on the user-space application to remove the
    // user event interrupt source condition.
    PUCHAR writeAddr = (PUCHAR)irq->xdma->bar[irq->xdma->userBarIdx];
    WRITE_REGISTER_BUFFER_ULONG((volatile ULONG*)writeAddr, (PULONG)&irq->userIrqPending, 1);

    irq->regs->userIntEnableW1S = irq->userIrqPending;
    irq->userIrqPending = 0x0;
    WdfInterruptReleaseLock(interrupt);
    TraceVerbose(DBG_IRQ, "channel EN=0x%08X RQ=0x%08X PE=0x%08X",
                 irq->regs->channelIntEnable, irq->regs->channelIntRequest, irq->regs->channelIntPending);
    TraceVerbose(DBG_IRQ, "user EN=0x%08X RQ=0x%08X PE=0x%08X",
                 irq->regs->userIntEnable, irq->regs->userIntRequest, irq->regs->userIntPending);
```

[Figure 9-8 Adding the interrupt driver code (the original figure is a Visual Studio screenshot of lines 375-425 of the driver source; lines 416-418 are boxed)]{#fig-9-8}

The driver is compiled by default and can be used directly; of course, users can also try compiling the driver themselves. Compiling the XDMA driver source provided by Xilinx as is may fail because of WPP; WPP is a driver debugging feature, and users can try the compilation on their own.

**Note: when using this tutorial, use the driver provided with this tutorial, not the default driver, which may cause the computer to crash with a blue screen.**

Because the XDMA driver provided by Xilinx is not signed with a digital certificate but uses test signing, we also need to allow Windows to load test-signed drivers so that this driver can be installed; otherwise the XDMA driver cannot be installed. For how to allow Windows to load test-signed drivers, see MSDN; below we describe how to enable or disable the use of test-signed code in Windows.

Press the Win+x shortcut on the keyboard and, in the menu that pops up, select "Windows PowerShell (Admin)" to run PowerShell as administrator, as shown in [Figure 9-9](#fig-9-9):

[]{#p162}

![Figure 9-9 Running PowerShell as administrator](<RK_KU5P.assets/p162_img1.png>){#fig-9-9 width=31%}

In PowerShell, enter the following command to enable loading of test-signed code:

```
Bcdedit.exe -set TESTSIGNING ON
```

As shown in the figure below:

![Figure 9-10 Enabling loading of test-signed code](<RK_KU5P.assets/p162_img2.png>){#fig-9-10 width=51%}

After enabling loading of test-signed code in Windows, the computer must be restarted for the change to take effect. In addition, after the PCIe program has been downloaded, the computer also has to be restarted (a warm restart of the host) so that it can detect the PCIe device. After the restart, Windows enters test mode, and the XDMA driver can then be installed.

Although the driver files come in two versions, for Win10 and Win7, we use Win10 here as the example. Go to the x64\\XDMA\_Driver directory obtained by unpacking in the build folder of the recompiled code, right-click the XDMA.cer file and select "Install Certificate" in the menu that pops up, as shown in the figure below:

![Figure 9-11 Installing the certificate](<RK_KU5P.assets/p162_img3.png>){#fig-9-11 width=57%}

[]{#p163}

In the security warning that pops up, click the "Open" button, as shown in the figure below:

![Figure 9-12 Security warning](<RK_KU5P.assets/p163_img1.png>){#fig-9-12 width=77%}

This opens the Certificate Import Wizard, as shown in the figure below:

![Figure 9-13 Certificate Import Wizard](<RK_KU5P.assets/p163_img2.png>){#fig-9-13 width=57%}

If the certificate is only for your own use, the store location can be left at the default. Click the "Next" button to go to the Certificate Store page, as shown in the figure below:

[]{#p164}

![Figure 9-14 Certificate Store page](<RK_KU5P.assets/p164_img1.png>){#fig-9-14 width=59%}

Keep the default. Click the "Next" button to go to the summary page; after confirming that the information is correct, click the "Finish" button directly, as shown in the figure below:

![Figure 9-15 Summary page](<RK_KU5P.assets/p164_img2.png>){#fig-9-15 width=67%}

A window pops up saying that the certificate was imported successfully, as shown in the figure below:

[]{#p165}

![Figure 9-16 Certificate imported successfully window](<RK_KU5P.assets/p165_img1.png>){#fig-9-16 width=23%}

After the certificate has been installed, go to the XDMA\_Driver directory under the current directory, right-click the XDMA.inf file and select "Install" in the menu that pops up, as shown in the figure below:

![Figure 9-17 Installing the XDMA.inf file](<RK_KU5P.assets/p165_img2.png>){#fig-9-17 width=72%}

In the security warning window that pops up, click the "Open" button, as shown in the figure below:

![Figure 9-18 Security warning](<RK_KU5P.assets/p165_img3.png>){#fig-9-18 width=47%}

In the "Windows Security" dialog that pops up, select "Install this driver software anyway", as shown in the figure below:

![Figure 9-19 Windows Security](<RK_KU5P.assets/p165_img4.png>){#fig-9-19 width=56%}

[]{#p166}

A window pops up saying that the operation completed successfully; click the "OK" button, as shown in the figure below:

![Figure 9-20 Operation completed successfully window](<RK_KU5P.assets/p166_img1.png>){#fig-9-20 width=39%}

## 9.6 Detecting the XDMA Device {#ch9-s6}

After the driver has been installed and the image has been downloaded, click the "Scan for hardware changes" button in Device Manager, and Xilinx Drivers is displayed, as shown in the figure below:

![Figure 9-21 XDMA driver detected](<RK_KU5P.assets/p166_img2.png>){#fig-9-21 width=30%}

This completes the installation of the XDMA driver.

[]{#p167}

# Chapter 10. PCIe Communication Based on XDMA {#ch10}

This solution builds the FPGA project on the XDMA IP, and uses the driver and test program already compiled in "09 Compiling the PCIe Driver on Windows" ([Chapter 9](#ch9)) for the demonstration.

This solution serves as general tutorial content and suits all kinds of XILINX boards that support PCIe communication. The key point of the system demonstrated here is a purpose-written IP called xdmairq. It is used together with the driver to handle interrupts. xdmairq provides an AXI-Lite interface, and the host PC reads and writes the xdmairq registers by accessing the addresses of the user space. On the interrupt bits input on user\_irq\_req\_i, the IP registers the interrupt bit number and outputs it to the XDMA IP; when the driver on the host PC responds to the interrupt, it writes the uixdmairq register inside the interrupt handler to clear the interrupts that have been handled.

In addition, this solution uses AXI-BRAM to demonstrate read/write access tests of the user space.

![Figure 10-1 Overall architecture](<RK_KU5P.assets/p167_img1.jpg>){#fig-10-1 width=92%}

The XDMA architecture and the driver were already described in detail in the previous chapter, so they are not described in detail here; the program design starts directly below.

## 10.1 Program Design {#ch10-s1}

1.  After creating a new project, create a Block Design.

    []{#p168}

    ![Figure 10-2 Creating a Block Design](<RK_KU5P.assets/p168_img1.png>){#fig-10-2 width=92%}

2.  Search for XDMA.

    ![Figure 10-3 Searching for XDMA](<RK_KU5P.assets/p168_img2.png>){#fig-10-3 width=92%}

3.  Configure the XDMA as follows.

    a.  Double-click the XDMA IP to configure it.

    b.  Mode: configuration mode; select the BASE configuration.

    c.  Lane Width: selects the number of PCIe lanes. For the KU5P it is 4 lanes. Each development board supports a different number of lanes; the more lanes, the faster the communication. Users must select the correct number of lanes according to the actual number of lanes in the hardware.

    d.  Max Link Speed: select 8.0GT/s, i.e. PCIe 3.0. For UltraScale or UltraScale+ FPGAs, PCIe 3.0 can be selected for a higher speed.

    e.  Reference Clock: 100MHZ, reference clock 100M.

    f.  DMA Interface Option: select the AXI4 interface.

    g.  AXI Data Width: 128bit, i.e. the AXI4 data bus width is 128bit.

    h.  AXI Clock: 250M, i.e. the AXI4 interface clock is 250MHZ.

    i.  Set DMA Interface option to AXI Memory Mapped mode.

    []{#p169}

    ![Figure 10-4 Basic XDMA configuration](<RK_KU5P.assets/p169_img1.png>){#fig-10-4 width=92%}

4.  PCIe ID configuration: the default configuration can be selected here. The default device type is Simple communication controllers.

    ![Figure 10-5 The PCIe ID page stays unchanged](<RK_KU5P.assets/p169_img2.png>){#fig-10-5 width=92%}

5.  PCIe BAR configuration. The settings here are fairly important. First enable PCIE to AXI Lite Master Interface, so that the host side can access the user-logic-side registers or other AXI4-Lite bus devices through PCIe. For the mapped space, select 1M; of course, users can also define the size according to their actual needs.

    PCIE to AXI Translation: this setting is fairly important. Normally, the PCIe BAR address on the host side differs from the address on the user logic side; this setting performs the translation from the BAR address to the AXI address. For example, if the BAR address on the host side is 0 and the translation inside the IP is set to 0x44A00000, then a host access to BAR address 0 is translated to the AXI-Lite bus address 0x44A00000.

    []{#p170}

    PCIE to DMA Interface: select 64bit Enable. DMA Bypass is not used for now.

    ![Figure 10-6 Configuring the PCIe BARs](<RK_KU5P.assets/p170_img1.png>){#fig-10-6 width=92%}

6.  PCIe interrupt configuration.

    a.  User Interrupts: user interrupts. XDMA provides 16 interrupt lines to the user logic; here you can configure how many interrupt lines are used.

    b.  Legacy Interrupt: XDMA supports Legacy interrupts; we do not select them here.

    c.  MSI Capabilities: select MSI interrupt support, with support for 4 interrupt message vectors.

        Note: only one of MSI interrupts and MSI-X interrupts can be selected, otherwise an error is reported. If MSI interrupts are selected, Legacy interrupts can also be selected, if MSI-X interrupts are selected, MSI must be deselected and Legacy must also be set to None. For the 7 series this IP has this problem; if the UltraScale series is used, all of them can be selected.

    d.  MSI-X Capabilities: not selected.

    e.  Miscellaneous: select Extended Tag Field.

    f.  Link Status Register: select Enable Slot Clock Configuration.

    []{#p171}

    ![Figure 10-7 Configuring the PCIe interrupts](<RK_KU5P.assets/p171_img1.png>){#fig-10-7 width=92%}

7.  Configure the DMA-related settings.

    Number of DMA Read Channel (H2C) and Number of DMA Write Channel (C2H): the numbers of channels. For PCIe 3.0 at most 4 can be selected, i.e. XDMA can provide up to four independent write channels and four independent read channels. Independent channels are very useful in real applications: as long as the bandwidth allows, one PCIe link can implement several different transfer functions that do not affect each other. Here we select 4.

    Number of Request IDs for Read (Write) channel: this sets the maximum number of outstanding requests allowed for each channel; keep the default.

    ![Figure 10-8 Configuring the PCIe DMA](<RK_KU5P.assets/p171_img2.png>){#fig-10-8 width=92%}

8.  After the configuration is complete, add a Utility Buffer module to convert the 100M differential reference clock into a single-ended 100M clock, as shown in the figure below:

    []{#p172}

    ![Figure 10-9 Selecting IBUFDSGTE](<RK_KU5P.assets/p172_img1.png>){#fig-10-9 width=92%}

9.  Then connect the GT signal of the generated module to the GT clock interface of the XDMA, connect the DIV clock to the SYSCLK interface, and bring out the differential clock, the reset signal and the PCIe interface, as shown in the figure below:

    ![Figure 10-10 Completed clock connections](<RK_KU5P.assets/p172_img2.png>){#fig-10-10 width=92%}

10. Add the DMA IP from the Source folder to Vivado, as shown in the figure below:

    []{#p173}

    ![Figure 10-11 Adding an IP repository in the project settings](<RK_KU5P.assets/p173_img1.png>){#fig-10-11 width=92%}

    ![Figure 10-12 Adding the DMA IP to the project](<RK_KU5P.assets/p173_img2.png>){#fig-10-12 width=85%}

11. Because the PC and the FPGA do not work in the same clock domain, DDR or BRAM is needed to buffer the data being sent, so a MIG controller is added as the data buffer.

    For the MIG IP configuration, refer to [Chapter 6](#ch6); only its AXI data width needs to be changed, as shown in the figure below:

    ![Figure 10-13 Changing the AXI Data Width](<RK_KU5P.assets/p173_img3.png>){#fig-10-13 width=92%}

    At the same time, the MIG IP outputs a 100Mhz clock that serves as the ILA capture clock, as shown in the figure below:

    []{#p174}

    ![Figure 10-14 Outputting a 100M CLK](<RK_KU5P.assets/p174_img1.png>){#fig-10-14 width=92%}

12. The complete BD connection diagram is as follows:

    ![Figure 10-15 Complete BD connections](<RK_KU5P.assets/p174_img2.png>){#fig-10-15 width=92%}

13. Complete the address assignment. Here the address of the DDR attached to M\_AXI must be assigned starting from 0 (for Windows systems it must be 0). M\_AXI is the interface that performs the DMA operations. The BRAM and the uixdmairq interrupt control unit attached to M\_AXI\_LITE are mapped into the user BAR address space; this address is the one we set earlier in the XDMA IP. By default, the address of the uixdmairq interrupt control unit must match the user BAR address space set in the XDMA, i.e. 0x44A0\_0000 in the figure below. The address space of the BRAM is 0x44A01\_0000 (*sic*; the figure shows 0x44A1\_0000).

    ![Figure 10-16 Assigning addresses](<RK_KU5P.assets/p174_img3.png>){#fig-10-16 width=92%}

14. []{#p175}After the address assignment is complete, find the BD file of design\_1 in the Sources pane, right-click it and select Generate Output Products to generate the output products, as shown in the figure below:

    ![Figure 10-17 Right-click Generate Output Products to generate the output products](<RK_KU5P.assets/p175_img1.png>){#fig-10-17 width=38%}

15. After the output generation has finished, generate the top level, as shown in the figure below:

    ![Figure 10-18 Generating the top level](<RK_KU5P.assets/p175_img2.png>){#fig-10-18 width=74%}

16. Add the following interrupt test code:

    ```verilog
    module pcie_top
    (
    output          C0_DDR4_act_n,
    output [16:0]   C0_DDR4_adr,
    output [1 :0]   C0_DDR4_ba,
    output [0 :0]   C0_DDR4_bg,
    output [0 :0]   C0_DDR4_ck_c,
    output [0 :0]   C0_DDR4_ck_t,
    ```

    []{#p176}

    ```verilog
    output [0 :0]   C0_DDR4_cke,
    output [0 :0]   C0_DDR4_cs_n,
    inout  [3 :0]   C0_DDR4_dm_n,
    inout  [31:0]   C0_DDR4_dq,
    inout  [3 :0]   C0_DDR4_dqs_c,
    inout  [3 :0]   C0_DDR4_dqs_t,
    output [0 :0]   C0_DDR4_odt,
    output          C0_DDR4_reset_n,
    input           sysclk_clk_n,
    input           sysclk_clk_p,

    input  [3 :0]   pcie_mgt_rxn,
    input  [3 :0]   pcie_mgt_rxp,
    output [3 :0]   pcie_mgt_txn,
    output [3 :0]   pcie_mgt_txp,
    input  [0 :0]   pcie_ref_clk_n,
    input  [0 :0]   pcie_ref_clk_p,
    input           pcie_rst_n
        );

    wire axi_aclk;
    wire user_irq_en_o;
    reg  [21:0]timer_cnt;
    reg  timer_r1,timer_r2;
    reg [1:0]int_p;
    reg [3:0]user_irq_req_i;
    wire inter = !timer_r2 && timer_r1;

    always @(posedge axi_aclk)begin
        if(user_irq_en_o == 1'b0)begin
                timer_cnt <= 22'd0;
        end
        else begin
                timer_cnt <= timer_cnt + 1'b1;
        end
    end

    always @(posedge axi_aclk)begin
        if(user_irq_en_o == 1'b0)begin
                timer_r1 <= 1'd0;
                timer_r2 <= 1'd0;
        end
    ```

    []{#p177}

    ```verilog
        else begin
                timer_r1 <= timer_cnt[20];
                timer_r2 <= timer_r1;
        end
    end

    always @(posedge axi_aclk)begin
        if(user_irq_en_o == 1'b0)begin
                int_p[1:0]  <= 4'd0;
                user_irq_req_i <= 4'd0;
        end
        else begin
            if(inter)  int_p <= int_p + 1'b1;
            user_irq_req_i <= 4'd0;
            user_irq_req_i[int_p] <= 1'b1;
        end
    end

    design_1_wrapper design_1_wrapper_u0
    (
        //DDR PIN
        .C0_DDR4_0_act_n            (C0_DDR4_act_n  ),
        .C0_DDR4_0_adr              (C0_DDR4_adr    ),
        .C0_DDR4_0_ba               (C0_DDR4_ba     ),
        .C0_DDR4_0_bg               (C0_DDR4_bg     ),
        .C0_DDR4_0_ck_c             (C0_DDR4_ck_c   ),
        .C0_DDR4_0_ck_t             (C0_DDR4_ck_t   ),
        .C0_DDR4_0_cke              (C0_DDR4_cke    ),
        .C0_DDR4_0_cs_n             (C0_DDR4_cs_n   ),
        .C0_DDR4_0_dm_n             (C0_DDR4_dm_n   ),
        .C0_DDR4_0_dq               (C0_DDR4_dq     ),
        .C0_DDR4_0_dqs_c            (C0_DDR4_dqs_c  ),
        .C0_DDR4_0_dqs_t            (C0_DDR4_dqs_t  ),
        .C0_DDR4_0_odt              (C0_DDR4_odt    ),
        .C0_DDR4_0_reset_n          (C0_DDR4_reset_n),

        //200M System clk
        .sys_clk_clk_n              (sysclk_clk_n   ),
        .sys_clk_clk_p              (sysclk_clk_p   ),

        //PCIE Pin
        .diff_clock_rtl_0_clk_n     (pcie_ref_clk_n ),
    ```

    <!-- continues on p178 -->

    []{#p178}

    ```verilog
        .diff_clock_rtl_0_clk_p     (pcie_ref_clk_p ),
        .pcie_7x_mgt_rtl_0_rxn      (pcie_mgt_rxn   ),
        .pcie_7x_mgt_rtl_0_rxp      (pcie_mgt_rxp   ),
        .pcie_7x_mgt_rtl_0_txn      (pcie_mgt_txn   ),
        .pcie_7x_mgt_rtl_0_txp      (pcie_mgt_txp   ),
        .pcie_rst_n                 (pcie_rst_n     ),
        .axi_aclk                   (axi_aclk       ),
        .user_irq_en_o              (user_irq_en_o  ),
        .user_irq_req_i_0           (user_irq_req_i )
    );
    ```

This completes the basic PCIE test program.

## 10.2 Pin and Timing Constraints {#ch10-s2}

1.  After the BD logic design is complete and its output products have been generated, add the pin and timing constraints. The constraints include the pin assignments and the constraints for flash programming (burning to Flash). Under the source directory, find Constrants (*sic*: Constraints), right-click it and choose Add Sources to add a constraints file. On the first page of the dialog that opens, the first option is selected by default; it adds a constraints file:

    ![Figure 10-19 Creating a constraints file](<RK_KU5P.assets/p178_img1.png>){#fig-10-19 width=64%}

2.  Click NETX (*sic*: Next) to go to the next page.

    []{#p179}

    ![Figure 10-20 Clicking Next](<RK_KU5P.assets/p179_img1.png>){#fig-10-20 width=92%}

3.  On the second page, choose Create File to create a new file:

    ![Figure 10-21 Creating a new constraint](<RK_KU5P.assets/p179_img2.png>){#fig-10-21 width=92%}

4.  In the dialog that pops up, enter the name of the constraints file to create, Phy\_pin, and click OK:

    []{#p180}

    ![Figure 10-22 Changing the name and location of the constraint](<RK_KU5P.assets/p180_img1.png>){#fig-10-22 width=91%}

    Because the constraints are kept in separate files, only the physical constraints are described here; the timing and debug constraints are written in the same way and are not covered further here.

5.  If the names in your BD match those of the example project, you can copy the constraints directly from the constraints folder; if they do not match, write your own constraints with the constraints file as a reference. **One timing constraint needs special attention: the PCIE reference clock must be constrained. If this reference clock is not constrained, the host cannot detect the PCIE device. The timing constraint is as follows:**

    ```tcl
    create_clock -period 10.000 -name pcie_ref_clk -waveform {0.000 5.000}
    [get_ports {pcie_ref_clk_p[0]}]
    ```

    ![Figure 10-23 Constraining the PCIE 100M reference clock](<RK_KU5P.assets/p180_img2.png>){#fig-10-23 width=92%}

    **Remember: it must be constrained, otherwise the XDMA device will never be detected!!!**

## 10.3 Hardware Detection {#ch10-s3}

Many readers have no desktop PC to test with, and neither does the author. The author does, however, have a laptop with Thunderbolt 4 (note: you must confirm with the laptop manufacturer that the port is Thunderbolt 4; TYPE-C USB 3.2 and 3.0 ports look very similar to Thunderbolt 4, but a Thunderbolt 4 port carries the Thunderbolt symbol), so a Thunderbolt-to-PCIE dock can be used. In the author's own tests, all of the Xiaoyaojun docks work properly for testing (buying a Xiaoyao B dock is enough for testing).

The Xiaoyaojun dock can supply power, so you can plug the KU5P into the Xiaoyaojun dock, power the dock, download the bit file to the FPGA, then plug one end of the Thunderbolt cable into the dock and the other end into the computer; after a short wait, the PCIE device can be found in Device Manager.

The above is the procedure for downloading the bit file to the FPGA. If you program it into the Flash instead, it is recommended to power the dock first, then insert the board and program the Flash, restart the board, and only then plug in the Thunderbolt cable.

Limited by the dock's bandwidth, the dock's data rate is only 0.6--0.7 times the measured speed. The complete device connection is shown in the figure below:

[]{#p181}

![Figure 10-24 KU5P plugged into the dock](<RK_KU5P.assets/p181_img1.jpg>){#fig-10-24 width=92%}

After the FPGA has started, Windows Device Manager on the computer looks as shown in the figure below:

![Figure 10-25 Xilinx DMA detected in Windows Device Manager](<RK_KU5P.assets/p181_img2.jpg>){#fig-10-25 width=92%}

Once the device has been detected, the ILA shows that the reset signal sent by the RC device is currently captured as high, the DDR initialization signal is also high (*sic*: the original says "initialization device"), and the link up signal output by the XDMA is also high. This means the KU5P has been successfully recognized by the RC device as an EP device. The ILA waveform is as follows:

[]{#p182}

![Figure 10-26 ILA waveform of the key signals in the KU5P](<RK_KU5P.assets/p182_img1.png>){#fig-10-26 width=92%}

## 10.4 Application Testing {#ch10-s4}

Some APP programs were compiled in [Chapter 9](#ch9); they can be used to test whether the current design is correct, for example with a first XDMA read/write experiment. The test procedure is as follows:

### 10.4.1 xdma\_rw.exe Test {#ch10-s4-1}

Open the folder with the compiled files and type cmd in the address bar; a terminal opens as shown in the figure below:

![Figure 10-27 Typing CMD](<RK_KU5P.assets/p182_img2.png>){#fig-10-27 width=92%}

Open the folder with the compiled files and type cmd in the address bar; a terminal opens as shown in the figure below (*sic*: the sentence is repeated in the original):

![Figure 10-28 A terminal opens automatically](<RK_KU5P.assets/p182_img3.jpg>){#fig-10-28 width=92%}

This application operates all of the PCIE device nodes. Simply type xdma\_rw.exe in the terminal to see the help message that tells the user how to use the program, as shown in the figure below:

[]{#p183}

![Figure 10-29 Output describing how to use this APP](<RK_KU5P.assets/p183_img1.png>){#fig-10-29 width=92%}

The parameters are explained as follows:

#### DEVNODE {.unnumbered .unlisted}

control is the control channel, used to control the XDMA registers. For lack of time, the author has not studied in depth how the control channel sets the XDMA registers.

event\_\* is an interrupt event, where \* is the number of the interrupt the event belongs to.

user is the user space; the data goes over the AXI4-LITE interface.

h2c\_\* means host to card: the PC sends DMA data to the board, where \* is the channel number. Usually only channel 0 is used; the data goes over the AXI4-FULL channel.

c2h\_\* means card to host: the board sends data to the PC, where \* is the channel number. Usually only channel 0 is used; the data goes over the AXI4-FULL channel.

#### ADDR (Key point) {.unnumbered .unlisted}

**The read/write address offset. For the DMA channels the addresses all start at 0, but for PS DDR memory, reads and writes of PS DDR must start at an offset of at least 20MB.**

**For user reads and writes, the offset address is the IP address of the axi-lite interface minus the PCIE to AXI Translation address configured in the XDMA IP.**

**Because the driver's interrupt handling has been modified, the PCIE to AXI Translation must match the default uixdmairq address. The other AXI-LITE interface peripherals are then mapped after it.**

[]{#p184}

![Figure 10-30 Must match the PCIE offset address](<RK_KU5P.assets/p184_img1.png>){#fig-10-30 width=92%}

#### OPTION {.unnumbered .unlisted}

a  set the memory alignment

b  open a binary file

f  read or write a file

l  data length

v  more verbose output

#### DATA {.unnumbered .unlisted}

Decimal or hexadecimal numbers, which must be separated by spaces:

17 34 51 68

0x10 0x22 0x33 0x44

(*sic*: decimal 17 is 0x11, not 0x10.)

### 10.4.2 DMA Bulk Data Read/Write Test {#ch10-s4-2}

DMA transfers are what we use most; they use the h2c or c2h channels.

There is a datafile4k.bin file in the current directory, so let us test transferring this file to the FPGA's DDR and then reading it back out.

Enter the command in the terminal:

```
xdma_rw.exe h2c_0 write 0x0000000 -b -f datafile4K.bin -l 4096
```

This means: use the h2c\_0 device to read the file datafile4k.bin in binary form and write it to DDR memory address 0x0000000, with a length of 4096 bytes, as shown in the figure below:

[]{#p185}

![Figure 10-31 Writing the binary test file to the PCIE device](<RK_KU5P.assets/p185_img1.png>){#fig-10-31 width=92%}

Then use the following command to read the written binary file back out:

```
xdma_rw.exe c2h_0 read 0x0000000 -b -f datafile4K_receiver.bin -l 4096
```

The data read out is shown in the figure below:

![Figure 10-32 Reading the binary test file back from the PCIE device](<RK_KU5P.assets/p185_img2.png>){#fig-10-32 width=92%}

Next, you can use the Bcompare (Beyond Compare) software to check whether the data in the two files contains any errors. The comparison result is shown in the figure below:

![Figure 10-33 Comparing the written and read binary files with Bcompare](<RK_KU5P.assets/p185_img3.jpg>){#fig-10-33 width=86%}

[]{#p186}

The Bcompare check shows that the two binary files are identical, which means the transfer function works correctly.

### 10.4.3 User Channel Read/Write Test {#ch10-s4-3}

Write 2 data words through the AXI-LITE interface into the BRAM attached to the AXI-LITE interface; enter the following command in the terminal:

```
xdma_rw.exe user write 0x10000 0x10 0x22
```

(*sic*: the screenshot below shows the command with 0x11 0x22.)

![Figure 10-34 Writing two data words into the BRAM](<RK_KU5P.assets/p186_img1.png>){#fig-10-34 width=92%}

Read 2 data words through the AXI-LITE interface from (*sic*: "into" in the original) the BRAM attached to the AXI-LITE interface; enter the following command in the terminal:

```
xdma_rw.exe user read 0x10000 -l 2
```

![Figure 10-35 Reading two data words from the BRAM](<RK_KU5P.assets/p186_img2.png>){#fig-10-35 width=92%}

[]{#p187}

### 10.4.4 PCIE Speed Test {#ch10-s4-4}

Note: the test program can only be opened when the KU5P development board is plugged in. The program has already been packaged with QT and can be used for testing directly. After plugging in the development board, open the test program, as shown in the figure below:

![Figure 10-36 Opening the PCIE test software](<RK_KU5P.assets/p187_img1.jpg>){#fig-10-36 width=92%}

Then click the two test icons below to test the read and write speed of the current device. The author tested through a dock; compared with plugging the board directly into the motherboard, the PCIE read/write speed suffers a loss and is only about 60--70% of that obtained in the motherboard. The test result is shown in the figure below:

![Figure 10-37 PCIE read/write speed test](<RK_KU5P.assets/p187_img2.jpg>){#fig-10-37 width=92%}

This completes the test of the communication method of the XDMA-based PCIE solution.

[]{#p188}

# Chapter 11. Host-PC PCIe Memory Read/Write Experiment {#ch11}

Reading and writing the FPGA-side Memory means reading and writing the FPGA-side storage; the storage can be BRAM or DDR memory. In the previous chapter the FPGA-side storage was built with DDR 4, so in this chapter the host PC reads and writes the FPGA-side DDR and reads and writes the BRAM on the BAR side.

If readers still have some doubts about the reading and writing between the host PC and the FPGA described earlier, the content of this lesson will make it easier for you to understand what an operation on the BAR address space is and what an operation on the board's DDR memory address space is. Once you have mastered how to read and write the BAR address space and operate on the DMA memory address space through XDMA, all the fundamental designs based on XMDA (*sic*: XDMA) become "so easy"!

## 11.1 Program Design {#ch11-s1}

The FPGA code directly reuses the BD code from Chapter 10 without modification. The BD connections are shown in the figure below:

![Figure 11-1 BD connections on the FPGA side](<RK_KU5P.assets/p188_img1.png>){#fig-11-1 width=92%}

## 11.2 Host-PC Code {#ch11-s2}

In the code below, on\_TestDDR\_clicked is (*sic*: "is above is" in the original) the test of the DDR or BRAM on the AXI4 interface. on\_TestBAR\_clicked is the test of the user BAR space.

```cpp
void MainWindow::on_TestDDR_clicked()
{
    unsigned int buf1[1024];
    unsigned int buf2[1024];
    unsigned int i=0;

    unsigned int error_cnt =0;

    for(i=0;i<1024;i++)
```

[]{#p189}

```cpp
    {
        buf1[i]=i;
    }

    h2c_transfer(0,1024*4,(unsigned char *)buf1);

    c2h_transfer(0,1024*4,(unsigned char *)buf2);

    for(i=0;i<1024;i++)
    {
        if(buf1[i] != buf2[i])
            error_cnt++;
    }
    if(error_cnt)
    {
        QString str  =  QString("%1 %2").arg("DDR bad data = ").arg(error_cnt);
        ui->labelDDRPASS->setText(str);
    }
    else
    {
        m_pass1++;
        QString str  =  QString("%1 %2").arg("DDR PASS Times = ").arg(m_pass1);
        ui->labelDDRPASS->setText(str);
    }

}

void MainWindow::on_TestBAR_clicked()
{
    unsigned int val;
    unsigned int i=0;

    unsigned int error_cnt =0;

    for(i=0;i<1024;i++)
    {
        user_write(0x10000+i*4,4,(unsigned char *)&i);
    }

    for(i=0;i<1024;i++)
```

[]{#p190}

```cpp
    {
        user_read(0x10000+i*4,4,(unsigned char *)&val);
        if(i!= val)
            error_cnt++;
    }

    if(error_cnt)
    {
        QString str  =  QString("%1 %2").arg("BRAM bad data = ").arg(error_cnt);
        ui->labelBARPASS->setText(str);
    }
    else
    {
        m_pass2++;
        QString str  =  QString("%1 %2").arg("BRAM PASS Times = ").arg(m_pass2);
        ui->labelBARPASS->setText(str);
    }

}
```

## 11.3 Host-PC Test {#ch11-s3}

The host-PC program is provided with this chapter (*sic*: "in the this chapter" in the original). Double-click to open the host-PC software pcie\_memory\_rw.exe, as shown in the figure below:

![Figure 11-2 Host-PC software after opening](<RK_KU5P.assets/p190_img1.jpg>){#fig-11-2 width=52%}

[]{#p191}

This host-PC software is used in the same way as a serial-port host-PC tool. The data to be sent can be entered in the Send Window; after entering it, click the "Send Data" button to send the data to the FPGA-side Memory, which in this experiment is the DDR 4 in the FPGA.

After the data has been sent, the host-PC software automatically reads back from the FPGA side the content just written to the Memory and displays it in the Receive Window. For example, enter in the Send Window: RIGUKE KU5P read/write test.

![Figure 11-3 Result of the Memory read/write](<RK_KU5P.assets/p191_img1.jpg>){#fig-11-3 width=82%}

You can click the "Clear Receive" button to clear the data in the Receive Window. As can be seen, this host-PC software implements a loopback of PCIe reads and writes to the FPGA-side Memory.

This completes the experiment.

[]{#p192}

# Chapter 12. Host-PC PCIe GPIO Control {#ch12}

The previous chapter explained the use of the M\_AXI interface of the XDMA IP core; this chapter explains the use of the M\_AXI\_LITE interface. As the name suggests, a PCIe GPIO control card uses PCIe to control GPIO peripherals. GPIO peripherals such as keys and LEDs are particularly well suited to M\_AXI\_LITE, an interface intended for lightweight data-transfer scenarios.

## 12.1 Introduction {#ch12-s1}

The XDMA IP core has two commonly used AXI interfaces: the M\_AXI interface and the M\_AXI\_LITE interface. The previous experiments were all based on the M\_AXI interface, which is used for high-performance, high-bandwidth data transfer, so the M\_AXI interface ultimately connects to the FPGA-side memory, such as the DDR 4 we use, through the AXI Connect high-performance interconnect IP.

The M\_AXI\_LITE interface is the AXI Lite Master interface, a simplified version of the AXI interface used for communication with small amounts of data, generally for lightweight data-transfer scenarios such as configuring peripheral registers.

In the earlier projects, the M\_AXI\_LITE interface was connected through the AXI interconnect IP to the BRAM and to the custom DMA IP, but in this chapter this has to be modified: the M\_AXI\_LITE interface is connected to the LED and Button IPs of the board, whose address space is mapped into the BAR space. The PCIE host PC directly accesses them to control the LEDs and read the key states.

## 12.2 FPGA Program Design {#ch12-s2}

![Figure 12-1 BD connection diagram on the FPGA side](<RK_KU5P.assets/p192_img1.jpg>){#fig-12-1 width=92%}

The DDR connected at the top is actually not used. Here we use 2 AXI GPIOs, which define 2 LED outputs and 2 BTN button inputs respectively. Everyone should be quite familiar with AXI-GPIO by now, as it was operated on ZYNQ before, and it is very simple. First we map the IP address space of the AXI-GPIOs into the BAR space, so that these IPs can be accessed and controlled directly.

[]{#p193}

First (*sic*: "Preferred" in the original) comes the address space allocation of the XDMA:

![Figure 12-2 XDMA address space allocation](<RK_KU5P.assets/p193_img1.png>){#fig-12-2 width=92%}

![Figure 12-3 Assigning the addresses of the peripherals](<RK_KU5P.assets/p193_img2.jpg>){#fig-12-3 width=79%}

## 12.3 Host-PC Test {#ch12-s3}

The QT program in this section is extremely simple: we designed some check boxes in the interface for (*sic*: "to" in place of "used for" in the original) displaying the states of the LEDs and Keys. The program is fairly simple. After the bitstream has been downloaded and the board has been connected to PCIE through Thunderbolt, the ILA shows that the initialization of both the XDMA and the MIG has completed, as shown in the figure below:

![Figure 12-4 XDMA and MIG status (*sic*: stray "ssss" after the caption in the original)](<RK_KU5P.assets/p193_img3.png>){#fig-12-4 width=92%}

Double-click to open the host-PC software; the interface is shown in the figure below:

![Figure 12-5 Host-PC software after opening](<RK_KU5P.assets/p193_img4.png>){#fig-12-5 width=42%}

Because the FPGA-side program only implements 2 LEDs, and the keys are not easy to press on the dock, this host-PC program []{#p194}only tests turning the LEDs on and off. When LED0 is clicked, you can see that the LED on the KU5P is lit; the host-PC software is shown in the figure below:

![Figure 12-6 Checking LED0](<RK_KU5P.assets/p194_img1.png>){#fig-12-6 width=42%}

At this point the corresponding LED3 on the KU5P development board is lit, as shown in the figure below:

![Figure 12-7 LED3 lit](<RK_KU5P.assets/p194_img2.jpg>){#fig-12-7 width=38%}

Clicking the check box for LED0 in the host-PC interface again turns off the bulb for LED0 in the host-PC interface, and the corresponding LED3 on the development board also goes out.

[]{#p195}

# Chapter 13. 4K HDMI Daughter Card Display Based on MIPI {#ch13}

## 13.1 Introduction {#ch13-s1}

The MIPI Alliance, i.e. the Mobile Industry Processor Interface Alliance, has drawn up a complete set of interface standards that standardise the interfaces of mobile devices, such as cameras and displays. The interface used for camera capture is called CSI, and the one used for displays is called DSI. Since we are dealing with a camera, what we need to learn is the CSI interface. The CSI interface is further divided into the physical layer (D-PHY) and the protocol layer (CSI-2).

### 13.1.1 MIPI Physical Layer (D-PHY) {#ch13-s1-1}

The figure below shows the structure of the physical layer. Dp/Dn is a differential interface. The interface has an LP (Low Power) part, which, as the name suggests, is the low-power mode; it can put the interface into the Sleep state or switch states, with a voltage swing of 1.2V. HS (high speed) is the high-speed interface, mainly used for image transfer, with a voltage swing of 200mV. The main job of the D-PHY is to switch between the modes and to convert the data from serial to parallel.

![Figure 13-1 Structure of the MIPI physical layer](<RK_KU5P.assets/p195_img1.jpg>){#fig-13-1 width=59%}

### 13.1.2 MIPI Protocol Layer (CSI-2) {#ch13-s1-2}

The figure below shows the structure of the protocol layer. CSI-2 has to parse the protocol of the parallel data coming from the D-PHY, including reordering the bits and parsing the long-packet and short-packet data, to extract the image data.

[]{#p196}

![Figure 13-2 Structure of the MIPI protocol layer](<RK_KU5P.assets/p196_img1.png>){#fig-13-2 width=91%}

Very important in the CSI-2 protocol layer are the short packets and the long packets. Short packets can be used to indicate the start of a frame, the line number and so on, for image synchronisation. The format is as follows:

![Figure 13-3 MIPI short-packet transmission](<RK_KU5P.assets/p196_img2.jpg>){#fig-13-3 width=58%}

Long packets are mainly used to transfer image data and specify the image format, such as RGB888/RGB565/RAW10, []{#p197}which can be specified through the Data ID. The format is as follows:

![Figure 13-4 MIPI long-packet data transmission](<RK_KU5P.assets/p197_img1.png>){#fig-13-4 width=92%}

Only a brief introduction to the MIPI protocol is given here. Users who are interested in the MIPI protocol and the transfer process can look up the relevant material and study it on their own. This is only a simple test of the display path using an IMX415 sensor together with the RK FH4511.

## 13.2 Program Design {#ch13-s2}

Since the KU5P is a pure-FPGA logic device with no integrated ARM hard core, configuring the IIC interfaces of external chips with FPGA logic is rather cumbersome. Therefore, this time the IIC interface configuration of the sensor, the retimer chip and so on is all done with the Xilinx MicroBlaze soft-core processor, which performs simple IIC configuration and allows the configuration function to be implemented quickly.

Also, to implement the function quickly, this experiment uses Block Design directly for the design.

### 13.2.1 Micro Blaze Soft-Core Processor Configuration {#ch13-s2-1}

1.  In the Block Design, search for the Micro Blaze soft-core processor and add the Micro Blaze soft-core processor, as shown in the figure below:

    []{#p198}

    ![Figure 13-5 Adding the Micro Blaze soft-core IP](<RK_KU5P.assets/p198_img1.png>){#fig-13-5 width=92%}

2.  Configure the Micro Blaze soft-core processor IP; the configuration is shown in the figures below:

    ![Figure 13-6 Micro Blaze soft-core processor configuration, page 1](<RK_KU5P.assets/p198_img2.png>){#fig-13-6 width=69%}

    ![Figure 13-7 Micro Blaze soft-core processor configuration, page 2](<RK_KU5P.assets/p198_img3.png>){#fig-13-7 width=69%}

3.  []{#p199}Enable the data cache interface of the Micro Blaze soft-core processor, as shown in the figure below:

    ![Figure 13-8 Micro Blaze soft-core processor Cache configuration](<RK_KU5P.assets/p199_img1.png>){#fig-13-8 width=92%}

4.  The Debug interface is configured as shown in the figure below:

    ![Figure 13-9 Micro Blaze soft-core processor Debug interface configuration](<RK_KU5P.assets/p199_img2.png>){#fig-13-9 width=92%}

5.  []{#p200}Enable the data communication bus interfaces, as shown in the figure below:

    ![Figure 13-10 Micro Blaze soft-core processor data bus interface configuration](<RK_KU5P.assets/p200_img1.png>){#fig-13-10 width=92%}

6.  Search for and add the AXI Interrupt Controller IP; its basic configuration is shown in the figure below:

    ![Figure 13-11 AXI Interrupt Controller IP configuration, Basic page](<RK_KU5P.assets/p200_img2.png>){#fig-13-11 width=92%}

7.  []{#p201}Configure the advanced functions of the AXI Interrupt Controller IP, and set the clocks to 100 MHz; the configuration is shown in the figures below:

    ![Figure 13-12 AXI Interrupt Controller IP configuration, Advanced page](<RK_KU5P.assets/p201_img1.png>){#fig-13-12 width=92%}

    ![Figure 13-13 Clock configuration](<RK_KU5P.assets/p201_img2.png>){#fig-13-13 width=92%}

8.  []{#p202}Search for the keyword MicroBlaze Debug and add the Debug module; its configuration is shown in the figure below:

    ![Figure 13-14 Debug module configuration](<RK_KU5P.assets/p202_img1.png>){#fig-13-14 width=92%}

9.  Next, the RAM module of the MB soft-core processor has to be configured. Since we only use the MB soft-core processor as a configuration processor, this RAM can be fairly small. We can add the IPs shown in the figure below to the BD and then configure the RAM size, as shown in the figure below:

    ![Figure 13-15 Adding a dual-port BRAM as the RAM of the MB processor](<RK_KU5P.assets/p202_img2.png>){#fig-13-15 width=92%}

10. []{#p203}The dual-port BRAM configuration is shown in the figures below:

    ![Figure 13-16 Configuring a true dual-port RAM](<RK_KU5P.assets/p203_img1.png>){#fig-13-16 width=92%}

    ![Figure 13-17 Set the read/write width of port A to 32 bit, set it to Write First, and enable the EN pin](<RK_KU5P.assets/p203_img2.png>){#fig-13-17 width=92%}

    []{#p204}

    ![Figure 13-18 Set the read/write width of port B to 32 bit, set it to Write First, and enable the EN pin](<RK_KU5P.assets/p204_img1.png>){#fig-13-18 width=92%}

11. Configure the BRAM controller; the IP configuration is shown in the figure below:

    ![Figure 13-19 BRAM controller configuration](<RK_KU5P.assets/p204_img2.png>){#fig-13-19 width=92%}

12. []{#p205}Configure the byte-order reversal IP; its configuration is shown in the figure below:

    ![Figure 13-20 LMB byte-order change](<RK_KU5P.assets/p205_img1.png>){#fig-13-20 width=92%}

13. When the configuration is complete, connect the IPs as in [Figure 13-15](#fig-13-15), then select these 5 IPs, right-click and choose Create Hierarchy to make them a new hierarchy, and change its name, as shown in the figure below:

    ![Figure 13-21 Adding a new hierarchy](<RK_KU5P.assets/p205_img2.png>){#fig-13-21 width=50%}

    This completes the creation of the MB RAM; all that remains is to connect this RAM to the MB processor.

14. []{#p206}The above completes the creation and configuration of the basic MB processor; next the MB processor has to be connected to its peripherals. The connection diagram is shown in the figure below:

    ![Figure 13-22 Connecting the MB processor peripherals](<RK_KU5P.assets/p206_img1.png>){#fig-13-22 width=92%}

    [Figure 13-22](#fig-13-22) above mainly connects the Debug module, the interrupt controller module and the RAM module; together these form the minimal running system of the MB processor.

### 13.2.2 MIPI Receive System Configuration {#ch13-s2-2}

MIPI signalling mainly uses LP levels and HS levels, and the swings of these two levels are not the same. In earlier 7-series FPGAs, MIPI levels were mainly converted to LVDS levels with a resistor network, but U+ (UltraScale+) series FPGAs support MIPI levels directly, which directly reduces the difficulty of the hardware design.

This time a Sony IMX415 sensor camera is used. It is a 4-lane MIPI-interface sensor capable of 4K pixel resolution; the camera used this time is the ALIENTEK IMX415 MIPI camera.

1.  The MIPI RX system is configured for RAW10 reception with 4 lanes; the IP configuration is shown in the figure below:

    ![Figure 13-23 Configuring the MIPI DPHY interface rate](<RK_KU5P.assets/p206_img2.png>){#fig-13-23 width=88%}

2.  []{#p207}Select the shared logic.

    ![Figure 13-24 Configuring the shared logic](<RK_KU5P.assets/p207_img1.png>){#fig-13-24 width=92%}

3.  Configure the pins according to the schematic; the pin configuration is shown in the figure below:

    ![Figure 13-25 Configuring the MIPI clock and data lane pins](<RK_KU5P.assets/p207_img2.png>){#fig-13-25 width=92%}

    The MIPI receive IP needs relatively little configuration; basically only this information has to be set.

4.  Bring out the MIPI clock and data lanes, as shown in the figure below:

    ![Figure 13-26 Bringing out the key pins](<RK_KU5P.assets/p207_img3.png>){#fig-13-26 width=92%}

    Name the pins: mipi\_phy\_if\_0.

5.  Since the MIPI RX IP receives and decodes the data in RAW10 format, the resulting image is basically unviewable, so ISP processing is needed to convert the RAW10 image received by the IP into RGB888 form, []{#p208}which makes it easy to show on a monitor. Because some of the ISP code is self-written rather than taken directly from IPs, this code first has to be added to the project. The steps for adding the code are the same as for adding code normally and are not described further here; simply add the example design folder `\Source\01_IP_core\RTL_IP` to the project.

    Note that the AWB module uses a divider for the AWB processing, so the divider in this module has to be configured by yourself; if this divider is configured incorrectly, the colours of the final output image will also be wrong. The divider configuration is as follows:

    ![Figure 13-27 Divider configuration](<RK_KU5P.assets/p208_img1.png>){#fig-13-27 width=92%}

    ![Figure 13-28 Configuring non-blocking mode](<RK_KU5P.assets/p208_img2.png>){#fig-13-28 width=92%}

6.  []{#p209}Since the divider has a fairly large latency, some BRAM is needed to delay the data. The BRAM (*sic*: "BARM" in the original) configuration is shown in the figures below:

    ![Figure 13-29 Configuring a simple dual-port BRAM](<RK_KU5P.assets/p209_img1.png>){#fig-13-29 width=92%}

    ![Figure 13-30 Configuring the width and depth of port A](<RK_KU5P.assets/p209_img2.png>){#fig-13-30 width=92%}

    ![Figure 13-31 Configuring the width and depth of port B](<RK_KU5P.assets/p209_img3.png>){#fig-13-31 width=92%}

7.  The ISP code has been added to the project above; next the code only has to be added to the BD: right-click directly on an empty area, choose add module, and then select all the Verilog files, as shown in the figure below:

    []{#p210}

    ![Figure 13-32 Adding the ISP modules](<RK_KU5P.assets/p210_img1.png>){#fig-13-32 width=54%}

8.  The added ISP modules include the crop, AWB and BLC modules; the Sensor Demosaic module and the gamma correction module directly use Xilinx IPs. The Sensor Demosaic module is configured as follows:

    ![Figure 13-33 Configuring the Sensor Demosaic IP module](<RK_KU5P.assets/p210_img2.png>){#fig-13-33 width=92%}

9.  []{#p211}The gamma correction IP is configured as follows:

    ![Figure 13-34 Configuring the Gamma LUT IP module](<RK_KU5P.assets/p211_img1.png>){#fig-13-34 width=92%}

10. Connect the key signals of the data stream output by MIPI RX to the ISP modules; the connection diagram is shown in the figure below:

    ![Figure 13-35 Connecting the ISP modules](<RK_KU5P.assets/p211_img2.png>){#fig-13-35 width=92%}

    Note that the clock output by the MIPI RX PHY module is 300M, while your own modules default to 100M; this has to be changed after the connections are made. To change it, click the port, find CFG (the CONFIG group) in the left part of the BD, and change 100M to 300M, as shown in the figure below:

    ![Figure 13-36 Changing the ISP clock frequency](<RK_KU5P.assets/p211_img3.png>){#fig-13-36 width=92%}

    Here the clock is changed for one module as an example; if other modules report a clock mismatch, change them yourself.

11. After the RAW10 image from the sensor has been processed, the data width has to be converted to RGB888 form, i.e. add the AXI4 Stream Subset Converter IP, which performs the data conversion. The IP is configured as follows:

    []{#p212}

    ![Figure 13-37 Configuring the AXI4 Stream Subset Converter IP](<RK_KU5P.assets/p212_img1.png>){#fig-13-37 width=92%}

    The byte order output by the IP in [Figure 13-37](#fig-13-37) is in RBG format, which means that for the RGB888 output format the byte order would need to be reversed; however, the byte order has already been handled in the ISP modules before, so the byte order does not need to be reversed here.

    Take the upper 8 bits of each pixel:

    `tdata[119:112],tdata[109:102],tdata[99:92],tdata[89:82],tdata[79:72],tdata[69:62],` `tdata[59:52],tdata[49:42],tdata[39:32],tdata[29:22],tdata[19:12],tdata[9:2]`

12. After the data width conversion is done, the data has to be transferred to DDR4 through the VDMA. The VDMA is configured as follows:

    ![Figure 13-38 VDMA configuration](<RK_KU5P.assets/p212_img2.png>){#fig-13-38 width=92%}

    []{#p213}

    ![Figure 13-39 VDMA configuration](<RK_KU5P.assets/p213_img1.jpg>){#fig-13-39 width=92%}

13. Configure the DDR4; the DDR4 configuration is as follows:

    ![Figure 13-40 Configuring the DDR4 operating frequency, reference clock and DDR part number](<RK_KU5P.assets/p213_img2.jpg>){#fig-13-40 width=92%}

    []{#p214}

    ![Figure 13-41 Configuring the bit width of the DDR4 AXI4 interface](<RK_KU5P.assets/p214_img1.png>){#fig-13-41 width=92%}

    ![Figure 13-42 DDR outputs 100M and 300M clocks as system clocks](<RK_KU5P.assets/p214_img2.png>){#fig-13-42 width=92%}

    The DDR part is now basically configured. It serves as a buffer for the system: the video data is buffered into DDR and then sent to the HDMI interface through the VDMA.

14. Connect the VDMA to the DDR interface through a Smart Connect; the connection diagram is shown in the figure below:

    []{#p215}

    ![Figure 13-43 Connection diagram of the VDMA and the DDR](<RK_KU5P.assets/p215_img1.png>){#fig-13-43 width=92%}

    After the connections are made, remember to make the DDR interface and the DDR reference clock external, so that they can be connected to external modules. At this point the MIPI receive system is basically configured; next, the configuration and connection of the HDMI display part is completed.

### 13.2.3 HDMI Display System Configuration {#ch13-s2-3}

1.  The frame rate and resolution of the video stream are 4K\@60Hz; calculation gives a pixel clock of 600MHz. Implementing this as a global clock in the FPGA is very difficult and not really realistic, so this function is basically implemented with the FPGA's GT transceiver resources. The current MIPI system is set to 4 PPC, i.e. 4 pixels are processed per clock. So search for the HDMI 1.4/2.0 SubSystem IP in the BD and configure the IP; the IP configuration is shown in the figure below:

    ![Figure 13-44 Configuring the HDMI 1.4/2.0 SubSystem IP](<RK_KU5P.assets/p215_img2.png>){#fig-13-44 width=92%}

2.  []{#p216}Configure the FIFO depth

    ![Figure 13-45 Configuring the FIFO depth of the HDMI 1.4/2.0 SubSystem IP](<RK_KU5P.assets/p216_img1.png>){#fig-13-45 width=92%}

3.  Configure the Example Design; set it to HDMI TX

    ![Figure 13-46 Configuring the Example Design of the HDMI 1.4/2.0 SubSystem IP](<RK_KU5P.assets/p216_img2.png>){#fig-13-46 width=92%}

4.  Configuring only the HDMI 1.4/2.0 SubSystem IP is not enough to transmit; a GT transceiver also has to be configured as the physical PHY layer of the HDMI. Search for Video PHY Controller and configure it as shown in the figure below:

    []{#p217}

    ![Figure 13-47 Configuring the reference clock and the driving bank of the PHY-layer GT transceiver](<RK_KU5P.assets/p217_img1.png>){#fig-13-47 width=85%}

    Since we have enabled only the HDMI TX port, only HDMI TX needs to be turned on. The TX reference clock is provided by the daughter card: the clock generator chip on the daughter card provides the reference clock for the GT bank, and the exact clock frequency is configured by the MB software.

    From the RK FH1159 daughter card schematic and the KU5P schematic it can be seen that the TX bank is bank 226, while the reference clock input from the daughter card is in bank 227, so the clock selection is SouthRefCLK0. All of this depends on the hardware design; for this part of the configuration refer to the hardware design, it is not described further here.

The HDMI part is now basically configured; all that remains is to connect the SubSystem IP to the GT PHY layer. The whole connection is shown in the figure below:

![Figure 13-48 Connecting the key pins of the two systems](<RK_KU5P.assets/p217_img2.png>){#fig-13-48 width=64%}

[]{#p218}

### 13.2.4 PLL Chip and Retimer Chip Configuration {#ch13-s2-4}

The retimer chip and the clock generator chip on the RK FH1159 both have to be configured over IIC before they work properly, so several AXI IIC modules have to be added; the MB soft-core processor can then be used to configure the peripheral chips, as shown in the figure below:

![Figure 13-49 Adding the AXI IIC, AXI GPIO and AXI Uart modules](<RK_KU5P.assets/p218_img1.png>){#fig-13-49 width=38%}

1.  Configure the IIC parameters for the IMX415. Note this setting for IIC\_IMX415: set the delay to 8.

    The IMX415 IIC module configuration is shown in the figure below:

    ![Figure 13-50 IMX415 AXI IIC IP configuration](<RK_KU5P.assets/p218_img2.png>){#fig-13-50 width=88%}

2.  The PLL chip and the DP159 chip share the same IIC bus; the configuration of these 2 chips can be changed according to their addresses. The AXI IIC configuration is shown in the figure below:

    []{#p219}

    ![Figure 13-51 Configuring the DP159 chip](<RK_KU5P.assets/p219_img1.png>){#fig-13-51 width=92%}

3.  For the transmit enable of the DP159 chip, and since the IMX415 also has GPIO pins, an AXI GPIO is used directly to output the signals to the external chips, configured directly as outputs. The IP configuration is shown in the figure below:

    ![Figure 13-52 Configuring the IMX415 GPIO pins](<RK_KU5P.assets/p219_img2.png>){#fig-13-52 width=92%}

    []{#p220}

    ![Figure 13-53 Configuring the DP159 TX EN pin](<RK_KU5P.assets/p220_img1.png>){#fig-13-53 width=92%}

4.  Finally, since some logs have to be printed during start-up, an AXI Uart has to be attached so that the log output can be viewed during debugging. The AXI Uart configuration is shown in the figure below:

    ![Figure 13-54 Configuring the AXI Uart](<RK_KU5P.assets/p220_img2.png>){#fig-13-54 width=92%}

That is basically all of the peripheral configuration. What follows is connecting the peripherals to the MB processor, so that they can be conveniently configured by the MB processor.

[]{#p221}

### 13.2.5 Connecting the Key Signals and Compiling the Vivado Project {#ch13-s2-5}

The DDR outputs a 100M clock and a 300M clock: one of them is the driving clock of the system AXI Lite bus, and the other is the pixel clock. The MIPI system needs a 200M clock as its reference clock, so an MMCM with 2 output clocks has to be added: the input clock is the 100M clock, one output is the 200M reference clock, and one output is a 37.125M clock, used as the IMX415 clock. The MMCM configuration is shown in the figures below:

![Figure 13-55 Configuring the 100M clock input](<RK_KU5P.assets/p221_img1.png>){#fig-13-55 width=92%}

![Figure 13-56 Configuring the 200M and 37.125M clocks](<RK_KU5P.assets/p221_img2.jpg>){#fig-13-56 width=92%}

The 100M input clock is provided by the DDR4 output; the 200M clock goes on one side to the MIPI DPHY CLK and on the other side is output to the IMX415 (*sic*: per [Figure 13-57](#fig-13-57), the 200M clock goes to the MIPI DPHY CLK and the 37.125M clock to the IMX415). The connection is shown in the figure below:

[]{#p222}

![Figure 13-57 Connecting the MIPI reference clock and the IMX415 clock](<RK_KU5P.assets/p222_img1.png>){#fig-13-57 width=92%}

Add a Smart Connect module as the interconnect module to the peripherals: its one Slave port is connected to the MB processor, and it has 12 output Master ports, which configure the AXI Lite ports of the individual peripherals.

![Figure 13-58 Connecting the configuration ports](<RK_KU5P.assets/p222_img2.png>){#fig-13-58 width=92%}

The first 5 ports mainly interact with the external ports; the remaining 7 ports configure the MIPI and ISP module ports. The connection is shown in the figure below:

[]{#p223}

![Figure 13-59 Connecting the internal ports](<RK_KU5P.assets/p223_img1.png>){#fig-13-59 width=92%}

Of these, port 6 configures the MB interrupt controller (*sic*: the original says "terminal controller"), port 7 configures the MIPI receive system, port 8 configures the Sensor Demosaic, port 9 configures the Gamma Lut, port 10 configures the HDMI 1.4/2.0 SubSystem IP, and port 11 configures the Video PHY Controller. These AXI Lite ports are connected through the AXI port matrix, so that the MB processor can conveniently configure them.

The other resets can be connected by referring to the example project: mainly, synchronous reset modules are added that bring the uirst output by the DDR into the synchronous clock domain of each module. This part is not explained in detail; for the design of the reset signals refer directly to the example project.

Also, since the Video PHY uses a GT transceiver, a Ref clk clock has to be provided to this module. This part is fairly simple: just add a differential-to-single-ended GT clock module. The configuration of this module is shown in the figures below:

![Figure 13-60 Configuring IBUFDSGTE](<RK_KU5P.assets/p223_img2.png>){#fig-13-60 width=92%}

[]{#p224}

![Figure 13-61 Configuring BUFG GT](<RK_KU5P.assets/p224_img1.png>){#fig-13-61 width=92%}

These two modules are the same; they only convert the reference clock into a single-ended signal for use by the Video PHY Controller module. The system connection is shown in the figure below:

![Figure 13-62 Connecting the GT reference clock](<RK_KU5P.assets/p224_img2.png>){#fig-13-62 width=92%}

The whole display system is now basically configured. For the wiring of the BD, readers need to inspect the connections themselves; how to configure the key parts of the whole system has been explained.

Finally, assign addresses to the module peripherals used in the BD. If the automatically assigned addresses do not match the addresses below, the device addresses in the Vitis Demo have to be changed accordingly. The address assignment is shown in the figure below:

[]{#p225}

![Figure 13-63 Address assignment](<RK_KU5P.assets/p225_img1.png>){#fig-13-63 width=92%}

After the addresses are assigned, check whether the current design has any problems; if it does, fix them according to the reported messages. They are mainly clock-domain problems; other problems are rare.

Once the check passes, create the design top level and wait for Vivado to compile it. When compilation is finished, add this module to your own TOP level. The whole code is shown below:

```verilog
module IMX415_FH1159_TOP
(
  //DDR interface
  input             C0_SYS_CLK_0_clk_n  ,
  input             C0_SYS_CLK_0_clk_p  ,
  output            ddr4_rtl_0_act_n    ,
  output    [16:0]  ddr4_rtl_0_adr      ,
  output    [1:0]   ddr4_rtl_0_ba       ,
  output    [0:0]   ddr4_rtl_0_bg       ,
  output    [0:0]   ddr4_rtl_0_ck_c     ,
  output    [0:0]   ddr4_rtl_0_ck_t     ,
  output    [0:0]   ddr4_rtl_0_cke      ,
  output    [0:0]   ddr4_rtl_0_cs_n     ,
  inout     [3:0]   ddr4_rtl_0_dm_n     ,
  inout     [31:0]  ddr4_rtl_0_dq       ,
  inout     [3:0]   ddr4_rtl_0_dqs_c    ,
  inout     [3:0]   ddr4_rtl_0_dqs_t    ,
  output    [0:0]   ddr4_rtl_0_odt      ,
  output            ddr4_rtl_0_reset_n  ,

  //MIPI interface
```

<!-- continues on p226 -->

[]{#p226}

```verilog
  input             mipi_phy_if_0_clk_n ,
  input             mipi_phy_if_0_clk_p ,

  input     [3:0]   mipi_phy_if_0_data_n,
  input     [3:0]   mipi_phy_if_0_data_p,

  output            IMX_415_CLK         ,
  output [1:0]      IMX_GPIO_tri_o      ,

  //HDMI interface
  input             TX_REFCLK_N_IN      ,
  input             TX_REFCLK_P_IN      ,

  output    [3:0]   HDMI_TX_DAT_N_OUT   ,
  output    [3:0]   HDMI_TX_DAT_P_OUT   ,

  input             IDT_8T49N241_LOL_IN ,

  output            TX_EN_OUT           ,
  input             TX_HPD_IN           ,

  //CFG interface
  output            PLL_RST             ,

  inout             iic_dp159_scl_io    ,
  inout             iic_dp159_sda_io    ,

  inout             TX_DDC_OUT_scl_io   ,
  inout             TX_DDC_OUT_sda_io   ,

  inout             IIC_IMX415_scl_io   ,
  inout             IIC_IMX415_sda_io   ,

  input             uart_rtl_0_rxd      ,
  output            uart_rtl_0_txd
);

design_1_wrapper design_1_wrapper_u0
(
    .C0_SYS_CLK_0_clk_n     ( C0_SYS_CLK_0_clk_n    ),
    .C0_SYS_CLK_0_clk_p     ( C0_SYS_CLK_0_clk_p    ),
    .HDMI_TX_DAT_N_OUT      ( HDMI_TX_DAT_N_OUT     ),
```

[]{#p227}

```verilog
    .HDMI_TX_DAT_P_OUT      ( HDMI_TX_DAT_P_OUT     ),
    .IDT_8T49N241_LOL_IN    ( IDT_8T49N241_LOL_IN   ),
    .IIC_IMX415_scl_io      ( IIC_IMX415_scl_io     ),
    .IIC_IMX415_sda_io      ( IIC_IMX415_sda_io     ),
    .IMX_GPIO_tri_o         ( IMX_GPIO_tri_o        ),
    .IMX_415_CLK            ( IMX_415_CLK           ),
    .PLL_RST                ( PLL_RST               ),
    .TX_DDC_OUT_scl_io      ( TX_DDC_OUT_scl_io     ),
    .TX_DDC_OUT_sda_io      ( TX_DDC_OUT_sda_io     ),
    .TX_EN_OUT              ( TX_EN_OUT             ),
    .TX_HPD_IN              ( TX_HPD_IN             ),
    .TX_REFCLK_N_IN         ( TX_REFCLK_N_IN        ),
    .TX_REFCLK_P_IN         ( TX_REFCLK_P_IN        ),
    .ddr4_rtl_0_act_n       ( ddr4_rtl_0_act_n      ),
    .ddr4_rtl_0_adr         ( ddr4_rtl_0_adr        ),
    .ddr4_rtl_0_ba          ( ddr4_rtl_0_ba         ),
    .ddr4_rtl_0_bg          ( ddr4_rtl_0_bg         ),
    .ddr4_rtl_0_ck_c        ( ddr4_rtl_0_ck_c       ),
    .ddr4_rtl_0_ck_t        ( ddr4_rtl_0_ck_t       ),
    .ddr4_rtl_0_cke         ( ddr4_rtl_0_cke        ),
    .ddr4_rtl_0_cs_n        ( ddr4_rtl_0_cs_n       ),
    .ddr4_rtl_0_dm_n        ( ddr4_rtl_0_dm_n       ),
    .ddr4_rtl_0_dq          ( ddr4_rtl_0_dq         ),
    .ddr4_rtl_0_dqs_c       ( ddr4_rtl_0_dqs_c      ),
    .ddr4_rtl_0_dqs_t       ( ddr4_rtl_0_dqs_t      ),
    .ddr4_rtl_0_odt         ( ddr4_rtl_0_odt        ),
    .ddr4_rtl_0_reset_n     ( ddr4_rtl_0_reset_n    ),
    .iic_dp159_scl_io       ( iic_dp159_scl_io      ),
    .iic_dp159_sda_io       ( iic_dp159_sda_io      ),
    .mipi_phy_if_0_clk_n    ( mipi_phy_if_0_clk_n   ),
    .mipi_phy_if_0_clk_p    ( mipi_phy_if_0_clk_p   ),
    .mipi_phy_if_0_data_n   ( mipi_phy_if_0_data_n  ),
    .mipi_phy_if_0_data_p   ( mipi_phy_if_0_data_p  ),
    .uart_rtl_0_rxd         ( uart_rtl_0_rxd        ),
    .uart_rtl_0_txd         ( uart_rtl_0_txd        )
);
endmodule
```

Once it has been brought out to the top level in this way, assign the pins. It is recommended to keep the names the same as in the example design, so that the pin constraints of the example design can be copied quickly. After the constraints are done, the bit file can be generated directly; bit file generation is shown in the figure below:

[]{#p228}

![Figure 13-64 Compiling the Vivado project](<RK_KU5P.assets/p228_img1.png>){#fig-13-64 width=92%}

At this point the whole Vivado project is basically configured.

### 13.2.6 Launching the Vitis Project and Compiling {#ch13-s2-6}

Vitis development for MB is the same as for ZYNQ: import the XSA that contains the BitStream, launch Vitis, and then configure the peripheral registers through Vitis.

1.  After creating a new hardware platform and a new System, a Platform is added. Once the Platform has been added, right-click the Platform and select Import Source, as shown in the figure below:

    ![Figure 13-65 Selecting Import Source](<RK_KU5P.assets/p228_img2.png>){#fig-13-65 width=78%}

2.  []{#p229}In the window that pops up, select the example design's \\13\_IMX415\_FH1159\\Vitis\\Source folder, as shown in the figure below:

    ![Figure 13-66 Selecting the Source folder of the Vitis Demo](<RK_KU5P.assets/p229_img1.png>){#fig-13-66 width=72%}

    The folder contains two items, one of which is the API functions for the VDMA; add both of them. After they are added, it looks as shown in the figure below:

    ![Figure 13-67 Functions added](<RK_KU5P.assets/p229_img2.png>){#fig-13-67 width=65%}

3.  []{#p230}Then right-click the Platform and select Build Project, as shown in the figure below:

    ![Figure 13-68 Compiling the code](<RK_KU5P.assets/p230_img1.png>){#fig-13-68 width=71%}

    Once the project is compiled it can be downloaded directly to the FPGA; the finished compilation is shown in the figure below:

    ![Figure 13-69 Vitis project compiled](<RK_KU5P.assets/p230_img2.jpg>){#fig-13-69 width=92%}

If you are interested, you can look through this code. It mainly configures the IMX415 Sensor, the PLL chip and the DP159 chip, e.g. the resolution and refresh rate of the current HDMI output.

[]{#p231}

## 13.3 MicroBlaze Soft-Core Flash Programming {#ch13-s3}

When an ordinary FPGA project is programmed into flash, the Flash usually only needs to hold the FPGA's hardware configuration data. After power-up the FPGA reads the Bitstream from the Flash, and once the logic is configured the hardware logic starts running. A MicroBlaze project, however, differs from an ordinary FPGA project. MicroBlaze is a soft-core CPU built from the FPGA's logic resources, so a complete MicroBlaze system usually consists of two parts:

| **Content** | **Corresponding file** | **Purpose** |
|----------|----------|----------------|
| FPGA hardware logic | Bit | Contains the hardware structure: the MicroBlaze processor, peripherals, etc. |
| MicroBlaze software program | Elf | The software code that MicroBlaze has to execute after power-up |

Therefore, when programming a MicroBlaze project into flash, it is not enough to check whether the FPGA logic loads successfully; you also need to make sure that MicroBlaze can fetch the correct software program after power-up.

If an ordinary Bit file is simply converted into a Bin or Mcs file and burned into the Flash, the FPGA itself may well configure normally, but MicroBlaze will not necessarily run its software program. A typical symptom: the FPGA finishes configuration, but the MicroBlaze program does not execute, or an old version of the program is still executed.

The flash-programming flow of a MicroBlaze project therefore needs a separate description. The key points to confirm are:

1.  Whether the Bit file currently in use already contains the corresponding elf program;

2.  If the program runs in BRAM, whether the ELF has already been merged into the bitstream;

3.  If the program boots from Flash or DDR, whether the program storage address and boot method have been planned correctly;

4.  Whether the finally generated Bin or Mcs meets the requirements of both FPGA configuration and MicroBlaze software boot.

So flash programming of a MicroBlaze project is not simply "burning the FPGA logic"; it has to guarantee both "correct hardware configuration" and "a bootable software program".

### 13.3.1 Bit File Compilation Settings {#ch13-s3-1}

The RK\_KU5P board boots from SPI Flash in quad (four-wire) mode, so when generating the Bitstream the FPGA configuration boot interface has to be set to SPIx4 mode. The following setting can be added to the constraint file:

```tcl
set_property BITSTREAM.CONFIG.SPI_BUSWIDTH 4 [current_design]
```

This constraint specifies that the FPGA uses a 4-bit data bus width when booting from SPI Flash, matching the board's actual Flash boot mode. The constraints are written as follows:

![Figure 13-70 Constraining the Flash boot speed and the SPI SPI 4-wire mode (sic)](<RK_KU5P.assets/p231_img1.png>){#fig-13-70 width=92%}

Once the above constraints have been added, compile once first and export the Elf file; after the binding, another compilation is needed.

### 13.3.2 Binding the elf File to the bit File {#ch13-s3-2}

1.  After opening Vivado, click Tools → Associate ELF Files in the menu bar. A window pops up which normally has two parts, as shown in the figure below:

    []{#p232}

    ![Figure 13-71 Binding the ELF and the Bit file](<RK_KU5P.assets/p232_img1.png>){#fig-13-71 width=74%}

2.  Bind the ELF file under Design Sources. In [Figure 13-72](#fig-13-72), click the three dots on the right and select the location of the ELF file. In the previous step I had already copied the ELF file into a separate folder, so that location can be selected, as shown in the figure below:

    ![Figure 13-72 Selecting the ELF file](<RK_KU5P.assets/p232_img2.png>){#fig-13-72 width=85%}

    []{#p233}

    ![Figure 13-73 Adding the ELF file](<RK_KU5P.assets/p233_img1.png>){#fig-13-73 width=90%}

    After Design Sources has been filled in this way, there is also Simulation Sources below it; adding it is optional. This project adds it. After adding, generate the Bitstream once more, and the ELF and the Bit file are bound.

### 13.3.3 Generating a Bin File for Flash Programming {#ch13-s3-3}

Once the Bit file has been generated it still cannot be used directly for flash programming; it first has to be converted into a Bin file that the configuration Flash understands. The conversion is done with Vivado's write\_cfgmem command, for example:

```tcl
write_cfgmem -force -format bin -interface SPIx4 -size 32 \
    -loadbit "up 0x00000000 $bit_file" \
    -file $bin_file
```

This command packs the Bit file specified by \$bit\_file in the SPIx4 interface format, starting at Flash address 0x00000000, and outputs it as the Bin file specified by \$bin\_file. In a real project you only need to change \$bit\_file and \$bin\_file according to the Bit file path and the Bin file save path.

For example, this project keeps the Bit file and the Bin file together in the Build directory. First define the input Bit file path and the output Bin file path:

```tcl
set build_dir "D:/FPGA_Demo/KU5P_DEMO/13_IMX415_FH1159/Build"
set bit_file "$build_dir/IMX415_FH1159_TOP_spi4.bit"
set bin_file "$build_dir/IMX415_FH1159_TOP_spi4_boot.bin"
```

Then use the write\_cfgmem command to convert the Bit file into the Bin file needed for flash programming:

```tcl
write_cfgmem -force -format bin -interface SPIx4 -size 32 \
    -loadbit "up 0x00000000 $bit_file" \
    -file $bin_file
```

The commands above mean: pack IMX415\_FH1159\_TOP\_spi4.bit in the SPIx4 interface format starting at Flash address 0x00000000, finally producing the file IMX415\_FH1159\_TOP\_spi4\_boot.bin. This Bin file is the file used later when programming the Flash from Vivado.

[]{#p234}

Once it has been generated, select this Bin file in the Vivado Hardware Manager and program it into the external Flash. After programming, the design can boot from the Flash.

## 13.4 Verification on the Board {#ch13-s4}

1.  Insert the RK FH1159 into the FMC slot of the RK KU5P (align it and push it in), and connect the ALIENTEK IMX415 module to the PCB with a reversed FPC cable. The connection is shown in the figure below:

    ![Figure 13-74 Connecting the Sensor and the HDMI module](<RK_KU5P.assets/p234_img1.jpg>){#fig-13-74 width=61%}

    Note: because the FPC cable supplied by ALIENTEK is rather short, you can plug in the FPC ribbon cable first, connect the Sensor, and then insert the FMC module; otherwise assembling and disassembling is too much hassle.

    Note: on the Sensor module the blue side of the ribbon cable faces outwards; on the FPGA end the blue part of the cable faces down. Just lock the cable in place.

2.  []{#p235}After connecting the Sensor and the HDMI monitor, power up the KU5P and, in Vitis, click as shown in the figure below to download the code into the FPGA.

    ![Figure 13-75 Downloading the code to the FPGA](<RK_KU5P.assets/p235_img1.png>){#fig-13-75 width=92%}

3.  After the progress bar completes, the serial output can be seen in the serial port tool. The output is as follows:

    ![Figure 13-76 Output in the serial port tool](<RK_KU5P.assets/p235_img2.png>){#fig-13-76 width=57%}

    From [Figure 13-76](#fig-13-76) it can be seen that the current HDMI display system is configured for 4K30Hz with a pixel clock of 297Mhz, which shows that the HDMI module is working normally.

    []{#p236}

    Since the final experiment uses a 4K60Hz display, a parameter can be changed in the Vitis Main function to make it output 4K60Hz. The function is modified as shown in the figure below:

    ![Figure 13-77 Changing the display frame rate](<RK_KU5P.assets/p236_img1.png>){#fig-13-77 width=92%}

4.  After the terminal output has finished, wait a moment and the HDMI monitor displays the image normally. The result is shown in the figure below:

    ![Figure 13-78 Display result on the HDMI monitor](<RK_KU5P.assets/p236_img2.jpg>){#fig-13-78 width=92%}

    *Note (translation): the only Chinese text in this photo is on third-party product packaging in the room behind the monitor (boxes marked "365", a "Face" tissue box, cartons). It is too small and blurred to read reliably and is unrelated to the experiment.*

    []{#p237}

    ![Figure 13-79 Sensor outputs 4K60hz, the HDMI monitor displays normally](<RK_KU5P.assets/p237_img1.jpg>){#fig-13-79 width=92%}

    *Note (translation): the monitor's on-screen menu has been overpainted in English (Other; Source: HDMI; Mute: Off; Volume: 16; Free Sync: Off; 3840X2160 60HZ). The Chinese text on the packaging in the background (boxes marked "365", cartons) is too small and blurred to read reliably and is unrelated to the experiment.*

At this point, the system that receives 4-Lane Sensor data over the MIPI protocol and displays it boots normally. The colours of the current image are normal with no obvious colour cast, and the overall image is quite fine-grained.

If you want to further verify flash programming of the MicroBlaze soft-core program, it is recommended to first complete basic functional tests in non-flashed mode, and only after confirming that the system runs normally carry out the flash-programming test.
