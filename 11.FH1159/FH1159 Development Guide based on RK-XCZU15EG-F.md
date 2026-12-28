---
title: "FH1159 Development Guide based on RK-XCZU15EG-F"
lang: en
---

[]{#p1}

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date     | Description     |
|---------|----------|-----------------|
| V0.1    | 2024.2.1 | Initial release |

[]{#p3}

*Original page 3 contained the table of contents. It is replaced by the generated Contents at the start of
this document (also available as PDF bookmarks).*

[]{#p4}

# Chapter 1. HDMI Loopback Test {#ch1}

## 1.1 Module Introduction {#ch1-s1}

### Module overview {.unnumbered .unlisted}

The FH1159 is an FMC module that supports HDMI input and output up to 4K\@60 Hz. It can be used to feed a
4K\@60 Hz video source into an FPGA and to output the 4K\@60 Hz result of video algorithm processing. It
mainly uses the high-speed transceivers in the FPGA to perform HDMI encoding/decoding; external chips perform
the level conversion for output/input.

![Module photo](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p4_img1.jpg>){#fig-module-photo width=80%}

The HDMI output chip is the TI SN65DP159, which converts CML levels to HDMI TMDS levels and also increases
the signal drive strength. The HDMI input chip is the TI TMDS181IRGZT, a TMDS retimer chip with a clock and
data recovery (CDR) circuit between the HDMI input port and the output port, supporting data rates up to
6 Gbps. The clock chip is the 8T49N241; its reference clock comes from the clock of the HDMI input.

## 1.2 Vivado Project {#ch1-s2}

This design is based on the example design of the HDMI 1.4/2.0 Subsystem IP provided by Xilinx. The points
to note during the design process are briefly described below.

1.  This design uses a pure Block Design (hereinafter "BD") for graphical design. The advantage of this
    design method is that the corresponding logic functions can be implemented without writing RTL code; the
    disadvantage is that it is rather complex for beginners who are not familiar with FPGA design.

2.  []{#p5}IP core settings: the board used in this design is the RK-XCZU15EG-F. When designing the BD, the ARM
    cores must be configured first; some of the important settings are shown below:

    a.  In this design the frame rate and resolution of the video stream are 4K\@60 Hz, which gives a
        calculated pixel clock of 600 MHz. Implementing such a global clock in an FPGA is very difficult and not
        really practical. Therefore an "area for speed" strategy is used: one clock cycle processes several pixels,
        which lowers the pixel clock. For example, in the UltraScale+ family the global clock can reach 300 MHz, so
        it is enough to set the IP to 2 PPC (pixels per clock); 7-series FPGAs only reach about 200 MHz, so they must
        be set to 4 PPC. The pixel clock is then 150 MHz, which meets the design requirements without causing timing
        closure failures. In the figure below, pl0_clk is the AXI-Lite configuration clock and pl1_clk is the pixel
        clock of the video stream.

        ![Clock configuration that the ARM (PS) provides to the FPGA](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p5_img1.png>){#fig-ps-clocks width=92%}

    b.  The configuration of the core IP of this design follows; only some points to note are explained here:

        - **TX/RX Ref Clock Selection:** selects the reference clock of the GT. Configure it according to where the
          reference clock is located on your own board.
        - **Number of pixels per clock on Video Interface:** sets how many pixels are processed per clock. Select
          2 PPC for the UltraScale+ (U+) family and 4 PPC for the 7 series.

        []{#p6}

        ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p6_img1.png>){width=92%}

## 1.3 Vitis Project {#ch1-s3}

Then open Vitis and build. The files used here need almost no modification; when porting to a different
board, you only need to change the device IDs of some IPs. After that you can set up the run configuration.

[]{#p7}

![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p7_img1.png>){width=92%}

## 1.4 On-board Test {#ch1-s4}

Open a serial terminal tool and prepare a signal source that supports 4K\@60 Hz (a laptop or graphics card).
Connect it to the HDMI IN of the daughter card, connect HDMI OUT to a 4K monitor, download the program to the
FPGA, and watch both the output of the serial terminal and the monitor. After a while, once the link has been
established, the following can be observed:

1.  The serial port prints the link information.

    []{#p8}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p8_img1.png>){width=92%}

2.  With the laptop's video output and the 4K monitor connected, the laptop screen is mirrored onto the
    monitor.

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p8_img2.jpg>){width=92%}

3.  Opening the display information shows the device name "XILINX HDMI", which is determined by the EDID.
    The highest selectable resolution is 3840x2160 and the maximum frame rate is 60 fps.

    []{#p9}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p9_img1.jpg>){width=92%}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p9_img2.jpg>){width=92%}

[]{#p10}

# Chapter 2. HDMI Transmit Test {#ch2}

## 2.1 Vivado Project {#ch2-s1}

In the [previous section](#ch1) ([](#ch1){.pageref}) we completed the HDMI
loopback test. In real applications, however, the video source usually comes from a camera sensor, so the
receive module is not needed. This section shows how to test with a standalone HDMI transmit module.

The IP cores that need to be modified are briefly described below; readers who want to study them in depth
can do so on their own, so they are not covered in detail here:

1.  Disable the receive channel of the Video PHY Controller as shown in the figure below; leave everything
    else unchanged.

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p10_img1.png>){width=92%}

2.  Add the video_frame_crc module; everything else is basically the same as in the
    [previous section](#ch1-s2).

    []{#p11}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p11_img1.png>){width=76%}

## 2.2 Vitis Project {#ch2-s2}

Open Vitis and build using the method of the [previous section](#ch1-s3)
([](#ch1-s3){.pageref}). If you want to update the hardware platform (hw), follow these steps:

1.  Right-click hw and select "Update Hardware Specification".

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p11_img2.png>){width=73%}

2.  Select the location of the .xsa file:

    []{#p12}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p12_img1.png>){width=92%}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p12_img2.png>){width=92%}

3.  Run "Clean Project" to complete the hardware platform update, then build the whole application project:

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p12_img3.png>){width=69%}

    []{#p13}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p13_img1.png>){width=79%}

4.  Finally, set up the program download configuration:

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p13_img2.png>){width=92%}

    []{#p14}

    ![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p14_img1.png>){width=92%}

## 2.3 On-board Test {#ch2-s3}

Connect the PS serial port, and connect the HDMI output to a monitor. The monitor now shows the TPG color-bar
test pattern:

![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p14_img2.jpg>){width=92%}

[]{#p15}

![](<FH1159 Development Guide based on RK-XCZU15EG-F.assets/p15_img1.png>){width=92%}
