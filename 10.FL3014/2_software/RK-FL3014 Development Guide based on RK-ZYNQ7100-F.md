---
title: "RK-FL3014 Development Guide based on RK-ZYNQ7100-F"
---

```{=typst}
#set figure(numbering: none)
```

[]{#p1}


[]{#p2}

Table: Document Change Log {#tbl-changelog}

| Version | Date | Description |
|----|-----|------------------------|
| V0.1 | 2024.11.30 | Initial release |
| V0.2 | 2025.03.18 | Added a description of the `slfifosync` example project path in section 5.1 |


[]{#p3}

*(Original table of contents omitted; the contents and PDF bookmarks of this document are generated from its headings.)*


[]{#p4}

# Chapter 1. Software Installation {#ch1}

To develop with the Cypress 3014 we need to install the FX3_SDK software. Download the installer from the provided materials and unpack it; the result looks like this:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p4_img1.png>){width=92%}

Double-click the exe shown above to start the installation:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p4_img2.png>){width=60%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p4_img3.png>){width=60%}


[]{#p5}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p5_img1.png>){width=56%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p5_img2.png>){width=57%}

On all of the license pages above select "I accept", then in the window below choose the installation directory; choose it according to your own needs:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p5_img3.png>){width=61%}

Wait while the FX3 SDK installs:


[]{#p6}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p6_img1.png>){width=61%}

When the installation finishes, exit the installer:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p6_img2.png>){width=61%}

After the FX3_SDK platform is installed, two applications are automatically added to the desktop, as shown below:

![Figure 1-1](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p6_img3.png>){#fig-1-1 width=37%}

If only GPIF_II_Designer is present, find EZ_USB_Suite in the Start menu, open its file location, and create a shortcut:


[]{#p7}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p7_img1.png>){width=59%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p7_img2.png>){width=36%}

The GPIF_II_Designer software is used to configure the GPIF_II interface; ezUsbSuite.exe is used to generate the USB 3.0 firmware image file.

To communicate with the PC, the PC must recognize our 3014, so we need to install a driver. Plug the 3014 into the FMC connector on the development board, power the development board, connect the daughter card to a USB port of the PC with the supplied USB cable (make sure the port is USB 3.0), and then open Device Manager.


[]{#p8}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p8_img1.png>){width=48%}

You can see an "FX3" device with a yellow exclamation mark:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p8_img2.png>){width=70%}

Right-click "FX3" and select "Update driver":

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p8_img3.png>){width=53%}

Select the option in the red box:


[]{#p9}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p9_img1.png>){width=92%}

Find the driver folder in the location where the FX3 SDK was just installed:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p9_img2.png>){width=90%}

This completes the FX3 driver installation; the PC can now recognize our 3014 and communicate with it:


[]{#p10}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p10_img1.png>){width=92%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p10_img2.png>){width=87%}

This completes the software installation. Next we move on to the development and test experiments.

[]{#p11}

# Chapter 2. Read/Write Loopback Test {#ch2}

## 2.1 USB 3.0 Overview {#ch2-s1}

### 2.1.1 History of USB {#ch2-s1-1}

Background and development: USB 3.0 was officially released in November 2008 by the USB 3.0 Promoter Group, initiated by Intel and other companies, and consumer products started to appear on the market in 2010. It was created to meet the ever-growing demand for faster data transfer to and from external devices, driven by high-speed applications such as HD video and high-capacity storage devices.

#### Main features {.unnumbered .unlisted}

High-speed transfer: the maximum transfer bandwidth of USB 3.0 is 5.0 Gbps, i.e. 500 MB/s, and the actual transfer rate is about 3.2 Gbps. This is a significant improvement over the 480 Mbps of USB 2.0 -- theoretically about 10 times faster -- and greatly shortens data transfer times. For example, a USB 3.0 flash drive can transfer 1 GB of data to a host in 15 seconds, whereas USB 2.0 needs 43 seconds.

Full-duplex communication: a full-duplex data transfer mode was introduced, using 5 lines: 2 for sending data, 2 for receiving data, and 1 ground line. This lets USB 3.0 read and write simultaneously at full speed. Compared with the half-duplex transfer of USB 2.0, data transfer is more efficient and better suits devices that need simultaneous data input and output, such as webcams and video capture devices.

Good compatibility: USB 3.0 remains backward compatible with USB 2.0 and USB 1.1 devices. Users can plug older USB devices into a USB 3.0 port; they will simply transfer data at USB 2.0 or USB 1.1 speed, which eases the transition when upgrading equipment.

Better power management: standby, sleep and suspend states are supported, and an interrupt-driven protocol is used; a device in standby consumes no power until an interrupt requests a data transfer. This gives better power savings, which is especially important for battery-powered mobile devices.

Improved device recognition: the host can recognize devices faster, and the USB 2.0 problem of not recognizing devices without a battery is solved; for example, a phone whose battery is dead can still be recognized by the host over USB 3.0 by slowly lowering the current.

## 2.2 Cypress 3014 Overview {#ch2-s2}

### 2.2.1 Introduction {#ch2-s2-1}

The Cypress EZ-USB FX3 is a next-generation USB 3.0 peripheral controller:

It has a fully configurable, parallel, general programmable interface, GPIF II, an enhanced version of the GPIF in the FX2LP. It can connect to many kinds of devices and interfaces seamlessly with many common interfaces.

It integrates USB 3.0 and USB 2.0 physical layers and a 32-bit microprocessor, giving strong data-processing capability; data transfer from GPIF II to the USB interface can reach 320 MBps.

Dual-role applications can be implemented with the integrated USB 2.0 OTG controller.

It has 512 KB of on-chip SRAM for storage.

It has interfaces for connecting serial peripherals.

Bundled tools and a software development kit help develop applications quickly. It is fully compliant with the USB 3.0 specification and backward compatible with USB 2.0, []{#p12}and also complies with the Battery Charging specification and the USB 2.0 OTG specification.

### 2.2.2 Internal Block Diagram {#ch2-s2-2}

The FX3 mainly acts as a bridge between a controller (FPGA, MCU, CPU, etc.) and the USB interface. Specifically, parallel data produced by the CPU can be transferred to the FX3 over the GPIF II interface; inside the FX3 the data is packed into packets that follow the USB 3.0 protocol and sent out through the standard USB interface. This way developers can transfer data smoothly to a host with a USB 3.0 interface (such as a PC) using the UVC protocol, without having to study the low-level architecture of the USB 3.0 protocol.

Inside the FX3 there is an ARM9 core, together with 512 KB of on-chip SRAM for code and data. After a program is written to it through the JTAG interface, the FX3 can be used as an ARM processor.

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p12_img1.png>){width=92%}

### 2.2.3 Boot Configuration {#ch2-s2-3}

```{=typst}
#block(breakable: false)[
```

Different boot modes can be selected with the DIP switch. Because the firmware is usually larger than 100 KB, and most EEPROMs are around 100-300 Kb, only the EEPROM boot mode is provided. The DIP switch settings for the boot modes are as follows:

| Boot mode | P2 | P1 | P0 |
|---|---|---|---|
| USB | F | 1 | 1 |
| SPI | 0 | F | 1 |

```{=typst}
]
```

### 2.2.4 GPIF_II Interface {#ch2-s2-4}

The GPIF_II interface is a high-performance general []{#p13}programmable interface integrated in the EZ-USB FX3 chip from Cypress. A detailed description follows.

#### Basic features {.unnumbered .unlisted}

Programmable state machine: GPIF_II is a programmable state machine. It can be used to flexibly design many kinds of interfaces for connecting external devices, can act as master or slave in industry-standard or proprietary interfaces, and supports high-bandwidth parallel and serial interfaces.

Multiple data bus widths: 8-bit, 16-bit, 24-bit and 32-bit parallel data buses are supported. The different widths meet different requirements for data volume and precision; for example, 8 bits can be chosen for simple control-signal transfers, and 32 bits for large data volumes such as images.

High interface frequency: the interface frequency can reach up to 100 MHz, enabling high-speed data transfer for applications with high transfer-rate requirements, such as high-speed data acquisition and video transmission.

Rich set of control pins: with a 32-bit data bus, 14 configurable control pins are supported, including strobe signals, enable signals and general-purpose I/O pins; with a 16-bit or 8-bit data bus, 16 configurable control pins are supported. All control pins can be configured as inputs, outputs or bidirectional pins, which increases the flexibility and versatility of the interface.

#### Functions and applications {.unnumbered .unlisted}

Data transfer: efficient data transfer between external devices and the FX3 chip. For example, an external processor or FPGA can perform single-cycle or burst accesses to the FIFO buffers inside the FX3 through the GPIF_II interface to read and write data.

![Figure 2-1 Block diagram of FPGA-to-PC communication through the Cypress chip](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p13_img1.png>){#fig-2-1 width=92%}

Connecting many kinds of external devices: various high-bandwidth external devices such as FPGAs, ASICs, image sensors and ADCs can be connected, which is widely used in data acquisition, industrial automation, medical imaging, video surveillance and other fields. For example, in a data acquisition system a sensor can quickly transfer the acquired data to the FX3 chip through the GPIF_II interface, and the FX3 chip then sends it to the PC over USB for processing.

Implementing different interface protocols: by programming the configuration, many common interface protocols can be implemented, such as slave FIFO interfaces (both asynchronous and synchronous slave FIFO), SRAM interfaces and multiplexed address/data bus interfaces, meeting the interface requirements of different systems.

#### Design and development {.unnumbered .unlisted}

Graphical design tool: the FX3 SDK provides the GPIF_II Designer tool, which supports graphical development, makes interface design and state-machine programming easier for engineers, and reduces development difficulty and development time.

Pin configuration and mapping: the interface pins must be configured and mapped properly to ensure that data, control and address signals are transferred correctly between the devices. For example, connect the GPIF_II control pins to the corresponding control []{#p14}signals of the external device, and connect the data bus pins to the data lines.

Timing design and control: precise timing design is the key to correct data transfer. Developers must design suitable read/write timing according to the specific application and the connected external device, so that data is transferred stably at specific moments such as the rising or falling clock edge, avoiding data conflicts and errors.

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p14_img1.jpg>){width=92%}

Next we go directly to the Slave_FIFO_Interface used by the 3014 module; the block diagram of its communication with the FPGA is shown below:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p14_img2.png>){width=92%}


[]{#p15}

| Signal | Direction | Function |
|---|---|--------------|
| SLCS# | Output | Cypress FIFO chip select; the 3014 FIFO can be read or written only while this signal is asserted; active low |
| PKTEND# | Output | Enable for writing short packets and zero-length packets to the FIFO; active low |
| FLAGA | Input | Empty/full flag of the FPGA-to-CYUSB3014 write FIFO |
| FLAGB | Input | Empty/full watermark flag of the FPGA-to-CYUSB3014 write FIFO |
| FLAGC | Input | Empty/full flag of the FPGA-to-CYUSB3014 read FIFO |
| FLAGD | Input | Empty/full watermark flag of the FPGA-to-CYUSB3014 read FIFO |
| A[1:0] | Output | Slave address bus |
| DQ[31:0] | Inout | USB bidirectional data bus |
| SLRD# | Output | Read request; active low |
| SLWR# | Output | Write request; active low |
| SLOE# | Output | Read/write enable: 0 = read FIFO, 1 = write FIFO |
| PCLK | Output | FIFO clock |

#### Synchronous FIFO read timing {.unnumbered .unlisted}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p15_img1.png>){width=92%}

1.  The FIFO address is stable and SLCS is asserted.

2.  SLOE is asserted. SLOE is only an output enable; its sole function is to drive the data bus.

3.  SLRD is asserted.


4.  []{#p16}The FIFO pointer is updated on the rising edge of PCLK while SLRD is asserted. This starts the transfer of data from the newly addressed location to the data bus. After the tco propagation delay (measured from the rising edge of PCLK), the new data value is available. N is the first data value read from the FIFO. To keep the data on the FIFO data bus, SLOE must also be asserted at the same time.

The same sequence of events is shown for a burst read.

Note: in burst mode, SLRD# and SLOE# remain asserted for the entire duration of the read. When SLOE# is asserted, the data bus is driven (with data from the previously addressed FIFO). On each subsequent rising edge of PCLK, while SLRD# is asserted, the FIFO pointer is incremented and the next data value is placed on the data bus.

#### Synchronous FIFO write timing {.unnumbered .unlisted}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p16_img1.png>){width=92%}


[]{#p17}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p17_img1.png>){width=56%}

#### Synchronous slave FIFO write sequence description {.unnumbered .unlisted}

1.  The FIFO address is stable and the SLCS# signal is asserted.

2.  The external master / peripheral outputs the data onto the data bus.

3.  SLWR# is asserted.

4.  While SLWR# is asserted, data is written to the FIFO on the rising edge of PCLK and the FIFO pointer is incremented.

5.  The FIFO flag is updated after a delay of tWFLG from the rising clock edge.

The same sequence of events is shown for a burst write.

Note: in burst mode, SLWR# and SLCS# remain asserted for the entire duration of writing all the required data values. In burst write mode, once SLWR# is asserted, the data on the FIFO data bus is written into the FIFO on every rising edge of PCLK. The FIFO pointer is updated on every rising edge of PCLK.

Short packets: a short packet can be committed to the USB host by using PKTEND#. The external device / processor should be designed to assert PKTEND# together with the last word of the input data and the SLWR# pulse corresponding to that word. The FIFOADDR lines must be held constant while PKTEND# is asserted.

Zero-length packets: by asserting only PKTEND# without asserting SLWR#, the external device / processor can signal the transfer of a zero-length packet (ZLP) to the EZ-USB FX3. SLCS# and the address must be driven as shown in the previous timing diagram.

Flag usage: the flag signals are monitored by the external processor for flow control. The flags are outputs of the EZ-USB FX3 and can be configured to show the empty / full / partial status of a dedicated thread or of the thread currently being addressed.

#### Synchronous slave FIFO timing parameters {.unnumbered .unlisted}


[]{#p18}

| Parameter | Description | Min | Max | Unit |
|---|---|---|---|---|
| Frequency | Interface clock frequency | - | 100 | MHz |
| tCYC | Clock period | 10 | - | ns |
| tCH | Clock high time | 4 | - | ns |
| tCL | Clock low time | 4 | - | ns |
| tRDS | SLRD# to CLK setup time | 2 | - | ns |
| tRDH | SLRD# to CLK hold time | 0.5 | - | ns |
| tWRS | SLWR# to CLK setup time | 2 | - | ns |
| tWRH | SLWR# to CLK hold time | 0.5 | - | ns |
| tCO | Clock to valid data | - | 8 | ns |
| tDS | Data input setup time | 2 | - | ns |
| tDH | CLK to data input hold time | 0.5 | - | ns |
| tAS | Address to CLK setup time | 2 | - | ns |
| tAH | CLK to address hold time | 0.5 | - | ns |
| tOELZ | SLOE# to data low-Z | 0 | - | ns |
| tCFLG | CLK to flag output propagation delay | - | 8 | ns |
| tOEZ | SLOE# deassert to data Hi-Z | - | 8 | ns |
| tPES | PKTEND# to CLK setup time | 2 | - | ns |
| tPEH | CLK to PKTEND# hold time | 0.5 | - | |
| tCDH | CLK to data output hold time | 2 | - | ns |

Note: three-cycle latency from ADDR to DATA/FLAGS.

## 2.3 Vivado Development {#ch2-s3}

In this section we implement the USB 3.0 read/write loopback speed test: first the data sent by the host PC application is written into a simple dual-port RAM, then the host application reads the data back out of the FIFO. Part of the code is shown below:

### Top-level module {.unnumbered .unlisted}

```verilog
assign pclk        = clk_100m_delay; //data-path (source-synchronous) clock, obtained by shifting the data clock by 180°
assign usb_data_in = usb_data;       //data input from USB
//tri-state control of USB receive/transmit: output when in the write-data state, high-impedance otherwise
assign usb_data = (state==P_WR_DATA) ? usb_data_out : {32{1'bz}};
always @(posedge clk_100m , negedge sys_rst_n)begin
    if(!sys_rst_n)
        fifo_data_count_reg <= 1'b0;
    else if(state==P_WR_ADDR )
       fifo_data_count_reg<= fifo_data_count;
    else
        fifo_data_count_reg<=fifo_data_count_reg;
end
//in the write state with write enabled, when the read-FIFO data counter is 0 or 1, assert the flag marking the last data word of a packet
always @(posedge clk_100m , negedge sys_rst_n)begin
    if(!sys_rst_n)
        pktend <= 1'b1;
    else if((fifo_data_count_reg>1)&&state==P_WR_DATA &&
(fifo_data_count==1||fifo_data_count==0) && (~slwr))
        pktend <= 1'b0;
```


[]{#p19}

```verilog
    else if((fifo_data_count_reg<=1)&&state==P_WR_DATA&&
(fifo_data_count==1||fifo_data_count==0))  //zero-length packet
        pktend <= 1'b0;
    else
        pktend <= 1'b1;
end
//all external input signals are registered twice to eliminate metastability
sync_signal #(
    .WIDTH (4 + 32), // width of the input and output signals
    .N     (2     ) // depth of synchronizer
)(
    .clk  (clk_100m) ,
    .in   (
        {
            flaga,
            flagb,
            flagc,
            flagd,
            usb_data_in
        }) ,
    .out  (
        {
            flaga_r,
            flagb_r,
            flagc_r,
            flagd_r,
            usb_data_in_r
        })
);
```

### Test data loopback module {.unnumbered .unlisted}

Read data becomes valid (active low) on the second rising clock edge after the read request takes effect, so we define a read request counter `slrd_cnt`. Once valid data has been read, a write enable signal `wr_en` is generated, and data is written into the FIFO only while the buffer is not empty, so that the buffer is not read empty.

```verilog
 assign fifo_wr_en = wr_en & flagc;//
 assign fifo_rd_en = tri_rd || (~slwr & pktend);//when read enable is pulsed now, or when writing the last data word, the FIFO read enable can be asserted
 //FIFO write enable signal
 always@(posedge clk_100m , negedge sys_rst_n )begin
     if(!sys_rst_n)begin
        slrd_cnt <= 3'd0;
        wr_en    <= 1'b0;
     end
     else if (~slrd)begin
```


[]{#p20}

```verilog
        if(slrd_cnt < 3)begin
            slrd_cnt <= slrd_cnt + 1'b1;
            wr_en    <= 1'b0;
        end
        else begin
            slrd_cnt <= slrd_cnt ;
            wr_en    <= 1'b1;
        end
     end
     else begin
        slrd_cnt <= 3'd0;
        wr_en    <= 1'b0;
     end
 end
 //generate the FIFO read enable signal
 always@(posedge clk_100m , negedge sys_rst_n )begin
     if(!sys_rst_n)
         tri_rd <= 1'b0;
     else if(tri_rd)     //the read-FIFO-data enable is asserted for one cycle only
         tri_rd <= 1'b0;
     else if( state== P_WR_ADDR)     //entering the write-address state
         tri_rd <= 1'b1;  //assert the read-FIFO-data enable
 end
```

### USB control module {.unnumbered .unlisted}

The slave FIFO is read and written by controlling the transitions of a state machine. From the transition conditions: when the read buffer is not empty, the machine enters the read-address state; once the read address has been set it goes to the read-data state, and when reading is finished it returns to the initial state. If the read buffer stays empty and the simple dual-port RAM inside the FPGA has received data sent by the host application, it goes to the write-slave-FIFO path: it first writes the address, waits for the address write to complete, and then enters the write-data state; when the slave FIFO is full or the data write is complete, it returns to the initial state.

```verilog
//reg define
reg  [2:0]  next_state ;
reg         rd_addr_done;      //read address done
reg         wr_addr_done;     //write address done
reg         wr_data_done;          //write data done
reg         rd_data_done;           //read data done

localparam  P_IDLE       =3'd1,   //initial state
            P_RD_ADDR    =3'd2,   //read-address state
            P_WR_ADDR    =3'd3,   //write-address state
            P_RD_DATA    =3'd4,   //read-data state
            P_WR_DATA    =3'd5 ;  //write-data state
//three-process state machine for the read/write test
always@(posedge clk_100m , negedge sys_rst_n)begin
```

[]{#p21}

```verilog
    if(!sys_rst_n)
        state <= P_IDLE;
    else
        state <= next_state;
end
always@(*)
begin
    case(state)
        P_IDLE    : next_state = flagc? P_RD_ADDR : (fifo_data_count > 0) ? P_WR_ADDR : P_IDLE;
        P_RD_ADDR : next_state = rd_addr_done? P_RD_DATA : P_RD_ADDR;
        P_WR_ADDR : next_state = wr_addr_done? P_WR_DATA : P_WR_ADDR;
        P_RD_DATA : next_state = rd_data_done ? P_IDLE   : P_RD_DATA;
        P_WR_DATA : next_state = wr_data_done||(~flagb) ? P_IDLE  : P_WR_DATA;
        default   : next_state = P_IDLE;
    endcase
end

always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
        sloe <= 1;
    else begin
        case(state)
            P_IDLE    : sloe <= 1;
            P_RD_ADDR : sloe <= 0;
            P_WR_ADDR : sloe <= 1;
            P_RD_DATA : sloe <= (~flagd && ~flagc) ? 1 : sloe;
            P_WR_DATA : sloe <= sloe;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)//if the read FIFO is empty, deassert slrd (set to 1); while not empty, keep reading
        slrd <= 1;
    else begin
        case(state)
            P_IDLE    : slrd <= 1;
            P_RD_ADDR : slrd <= slrd;
            P_WR_ADDR : slrd <= slrd;
            P_RD_DATA : slrd <= flagc ? 0 : (~flagd && ~flagc) ? 1 : slrd;
```


[]{#p22}

```verilog
            P_WR_DATA : slrd <= slrd;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)//controls the read/write address: 11 is the read FIFO address, 00 is the write FIFO address
        usb_addr <= 2'b00;
    else begin
        case(state)
            P_IDLE    : usb_addr <= 2'b00;
            P_RD_ADDR : usb_addr <= 2'b11;
            P_WR_ADDR : usb_addr <= 2'b00;
            P_RD_DATA : usb_addr <= usb_addr;
            P_WR_DATA : usb_addr <= usb_addr;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
        slcs <= 1;
    else begin
        case(state)//pull chip select low after entering the initial state
            P_IDLE    : slcs <= 0   ;
            P_RD_ADDR : slcs <= slcs;
            P_WR_ADDR : slcs <= slcs;
            P_RD_DATA : slcs <= slcs;
            P_WR_DATA : slcs <= slcs;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)//if this is the last byte of the write data, or the write FIFO is almost full, deassert slwr
        slwr <= 1;
    else begin
        case(state)
            P_IDLE    : slwr <= 1;
            P_RD_ADDR : slwr <= 1;
            P_WR_ADDR : slwr <= slwr;
            P_RD_DATA : slwr <= slwr;
```


[]{#p23}

```verilog
            P_WR_DATA : slwr <= (~flagb || ~pktend) ? 1 : (~wr_data_done) ? 0 : slwr;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
        rd_addr_done <= 0;
    else begin
        case(state)
            P_IDLE    : rd_addr_done <= 0;
            P_RD_ADDR : rd_addr_done <= 1;
            P_WR_ADDR : rd_addr_done <= rd_addr_done;
            P_RD_DATA : rd_addr_done <= rd_addr_done;
            P_WR_DATA : rd_addr_done <= rd_addr_done;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
        wr_addr_done <= 0;
    else begin
        case(state)
            P_IDLE    : wr_addr_done <= 0;
            P_RD_ADDR : wr_addr_done <= wr_addr_done;
            P_WR_ADDR : wr_addr_done <= 1;
            P_RD_DATA : wr_addr_done <= wr_addr_done;
            P_WR_DATA : wr_addr_done <= wr_addr_done;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)//when the read FIFO becomes empty, raise the done signal to end the read operation
        rd_data_done <= 0;
    else begin
        case(state)
            P_IDLE    : rd_data_done <= 0;
            P_RD_ADDR : rd_data_done <= rd_data_done;
            P_WR_ADDR : rd_data_done <= rd_data_done;
            P_RD_DATA : rd_data_done <= (~flagd && ~flagc) ? 1 : rd_data_done;
```


[]{#p24}

```verilog
            P_WR_DATA : rd_data_done <= rd_data_done;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
        wr_data_done <= 0;
    else begin
        case(state)//when the FIFO is almost full or this is the last byte of the transfer, raise wrdone to end the write
            P_IDLE    : wr_data_done <= 0;
            P_RD_ADDR : wr_data_done <= wr_data_done;
            P_WR_ADDR : wr_data_done <= wr_data_done;
            P_RD_DATA : wr_data_done <= wr_data_done;
            P_WR_DATA : wr_data_done <= (~flagb || ~pktend) ? 1 : wr_data_done;
        endcase
    end
end
```

## 2.4 Board Test {#ch2-s4}

Send 8 bytes of data on bulk (0x01) for verification, then click receive on bulk (0x86); the looped-back data is correct. If the number of bytes written is not a multiple of 4, the returned data is padded with zeros to a multiple of 4.


[]{#p25}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p25_img1.png>){width=87%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p25_img2.png>){width=88%}


[]{#p26}

# Chapter 3. USB 3.0 Download Speed Test {#ch3}

## 3.1 Vivado Development {#ch3-s1}

This section implements the USB 3.0 download (host-to-FPGA) speed test. The code is fairly simple, so the comments are enough to follow it.

Analysis of part of the code:

```verilog
localparam P_IDLE    = 1 ,//initialization
           P_RD_ADDR = 2 ,//write address
           P_RD_DATA = 3 ;//write data
wire [31:0] usb_data_in;     //data input from USB
wire        clk_100m;        //100MHZ clock
wire        clk_100m_delay;  //100MHZ clock shifted by 180 degrees
reg  [2:0]  state ;
reg  [2:0]  next_state ;
reg         rd_addr_done;   //write address done signal
reg         rd_data_done;      //write data done signal

wire        flaga_d;
wire        flagb_d;
wire        flagc_d;
wire        flagd_d;
wire [31:0] usb_data_in_d;


assign usb_int      = 1'b1;           //USB initialization signal
assign usb_reset    = 1'b1;
assign pclk         = clk_100m_delay; //source-synchronous data clock
assign pktend       = 1;

assign usb_data_in = usb_data;       //USB input data
sync_signal #(  //register stages to eliminate metastability
    .WIDTH (4 + 32), // data width
    .N     (2) // two register stages
)(
    .clk  (clk_100m) ,
    .in   (
        {
            flaga,
            flagb,
            flagc,
            flagd,
```


[]{#p27}

```verilog
            usb_data_in
        }) ,
    .out  (
        {
            flaga_d,
            flagb_d,
            flagc_d,
            flagd_d,
            usb_data_in_d
        })
);

//clk_100m is the data transfer clock; clk_100m_delay (clk_100m shifted by 180 degrees) is the source-synchronous data clock
clk_wiz_0 u_clk_wiz_0
 (
     .clk_out1    (clk_100m),
     .clk_out2(clk_100m_delay),
     .reset   (~sys_rst_n),
     .locked  (locked),
     .clk_in1(sys_clk)
);

   //three-process state machine for the write test
always@(posedge clk_100m , negedge sys_rst_n)begin
    if(!sys_rst_n)
        state <= P_IDLE;
    else
        state <= next_state;
end
always@(*)
begin
    case(state)//if the FIFO is not empty, start reading: jump from IDLE to the read-address state
        P_IDLE   :next_state <= flagc_d      ? P_RD_ADDR : P_IDLE;
        P_RD_ADDR:next_state <= rd_addr_done? P_RD_DATA : P_RD_ADDR ;
        P_RD_DATA:next_state <= rd_data_done? P_IDLE    : P_RD_DATA ;
        default  :next_state <= P_IDLE;
    endcase
end
always@(posedge clk_100m , negedge sys_rst_n )//raise the enable after reading data is complete
begin
    if(!sys_rst_n)
        sloe  <= 1'b1;
    else begin
```


[]{#p28}

```verilog
        case(state)
            P_IDLE   :sloe  <= 1'b1;
            P_RD_ADDR:sloe  <= 1'b0;
            P_RD_DATA:sloe  <= (~flagd_d && ~flagc_d) ? 1 : sloe;
            default  :sloe  <= sloe;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//in the read-data phase: if the FIFO is not empty, pull the read enable low; when it is read empty, end the read
begin
    if(!sys_rst_n)
        slrd  <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slrd  <= 1'b1;
            P_RD_ADDR:slrd  <= slrd;
            P_RD_DATA:slrd  <= flagc_d ? 0 : (~flagd_d && ~flagc_d) ? 1 : slrd;
            default  :slrd  <= slrd;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
      usb_addr <= 2'b00;
    else begin
        case(state)
            P_IDLE   :usb_addr <= 2'b00;
            P_RD_ADDR:usb_addr <= 2'b11;
            P_RD_DATA:usb_addr <= usb_addr;
            default  :usb_addr <= usb_addr;
        endcase
    end
end
always@(posedge clk_100m,negedge sys_rst_n)//pull chip select low when entering the initial state
begin
    if(!sys_rst_n)
       slcs <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slcs <= 1'b0;
            P_RD_ADDR:slcs <= slcs;
```


[]{#p29}

```verilog
            P_RD_DATA:slcs <= slcs;
            default  :slcs <= slcs;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//keep the write enable high (inactive) the whole time
begin
    if(!sys_rst_n)
      slwr <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slwr <= 1'b1;
            P_RD_ADDR:slwr <= 1'b1;
            P_RD_DATA:slwr <= slwr;
            default  :slwr <= slwr;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//raise done in the read-address phase
begin
    if(!sys_rst_n)
      rd_addr_done <= 0;
    else begin
        case(state)
            P_IDLE   :rd_addr_done <= 0;
            P_RD_ADDR:rd_addr_done <= 1;
            P_RD_DATA:rd_addr_done <= rd_addr_done;
            default  :rd_addr_done <= rd_addr_done;
        endcase
    end
end
always@(posedge clk_100m,negedge sys_rst_n)//raise done when the data in the FIFO is about to be read empty
begin
    if(!sys_rst_n)
      rd_data_done <= 0;
    else begin
        case(state)
            P_IDLE   :rd_data_done <= 0;
            P_RD_ADDR:rd_data_done <= rd_data_done;
            P_RD_DATA:rd_data_done <= (~flagd_d && ~flagc_d) ? 1 : rd_data_done;
            default  :rd_data_done <= rd_data_done;
        endcase
```


[]{#p30}

```verilog
    end
end
```

## 3.2 Board Test {#ch3-s2}

After downloading the bitstream, open the Control Center and Streamer applications. Once the bitstream is loaded, select the receive buffer and click DATA IN; the received data is shown in the figure below.

In Control Center, select that buffer and send data. The ILA trigger condition is now met, and you can observe that the received data matches the data sent:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p30_img1.png>){width=92%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p30_img2.png>){width=92%}

[]{#p31}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p31_img1.png>){width=62%}

Next, select the buffer and run the speed-test application: the receive rate is about 2.5 Gbps.

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p31_img2.png>){width=68%}


[]{#p32}

# Chapter 4. USB 3.0 Upload Speed Test {#ch4}

## 4.1 Vivado Development {#ch4-s1}

```verilog
localparam P_IDLE    = 1 ,//initialization
           P_WR_ADDR = 2 ,//write address
           P_WR_DATA = 3 ;//write data

wire        clk_100m;        //100MHZ clock
wire        clk_100m_delay;  //100MHZ clock shifted by 180 degrees
reg  [2:0]  state ;
reg  [2:0]  next_state ;
reg         wr_addr_done;   //write address done signal
reg         wr_data_done;      //write data done signal

reg  [31:0] usb_data_out;    //test data
wire        flaga_d;
wire        flagb_d;
wire        flagc_d;
wire        flagd_d;


assign usb_int      = 1'b1;           //USB initialization signal
assign usb_reset    = 1'b1;
assign pclk         = clk_100m_delay; //source-synchronous data clock
assign pktend       = 1;
//in the write-data state, drive the generated test data onto the USB data bus; otherwise high impedance
assign usb_data = (state==P_WR_DATA) ? usb_data_out : {32{1'bz}};
sync_signal #(
    .WIDTH (4), // width of the input and output signals
    .N     (2) // depth of synchronizer
)(
    .clk  (clk_100m) ,
    .in   (
        {
            flaga,
            flagb,
            flagc,
            flagd
        }) ,
    .out  (
        {
```


[]{#p33}

```verilog
            flaga_d,
            flagb_d,
            flagc_d,
            flagd_d
        })
);
//clk_100m is the data transfer clock; clk_100m_delay (clk_100m shifted by 180 degrees) is the source-synchronous data clock
clk_wiz_0 u_clk_wiz_0
 (
     .clk_out1    (clk_100m),
     .clk_out2(clk_100m_delay),
     .reset   (~sys_rst_n),
     .locked  (locked),
     .clk_in1(sys_clk));
//generate test data 0~1023
always@(posedge clk_100m , negedge sys_rst_n)begin
    if(!sys_rst_n)begin
        usb_data_out <= 32'd0;
    end else if(usb_data_out ==32'd1023)begin
        usb_data_out <= 32'd0;
    end else if(!slwr)begin
        usb_data_out <= usb_data_out + 1'b1;
    end else begin
        usb_data_out <= usb_data_out;
    end
end

   //three-process state machine for the write test
always@(posedge clk_100m , negedge sys_rst_n)begin
    if(!sys_rst_n)
        state <= P_IDLE;
    else
        state <= next_state;
end
always@(*)
begin
    case(state)//1. when the FIFO is not full, jump to write-address 2. after the address is written, enter write-data 3. when the data write is done or the almost-full flag is active, return to the initial state
        P_IDLE   :next_state <= flagb_d  ? P_WR_ADDR : P_IDLE    ;
        P_WR_ADDR:next_state <= wr_addr_done? P_WR_DATA : P_WR_ADDR ;
        P_WR_DATA:next_state <= (wr_data_done || (~flagb_d))? P_IDLE : P_WR_DATA ;
        default  :next_state <= P_IDLE;
```


[]{#p34}

```verilog
    endcase
end
always@(posedge clk_100m , negedge sys_rst_n )//output enable held high the whole time
begin
    if(!sys_rst_n)
        sloe  <= 1'b1;
    else begin
        case(state)
            P_IDLE   :sloe  <= 1'b1;
            P_WR_ADDR:sloe  <= 1'b1;
            P_WR_DATA:sloe  <= sloe;
            default  :sloe  <= sloe;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//read enable held high the whole time (inactive)
begin
    if(!sys_rst_n)
        slrd  <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slrd  <= 1'b1;
            P_WR_ADDR:slrd  <= slrd;
            P_WR_DATA:slrd  <= slrd;
            default  :slrd  <= slrd;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//always write to address 0
begin
    if(!sys_rst_n)
      usb_addr <= 2'b00;
    else begin
        case(state)
            P_IDLE   :usb_addr <= 2'b00;
            P_WR_ADDR:usb_addr <= 2'b00;
            P_WR_DATA:usb_addr <= usb_addr;
            default  :usb_addr <= usb_addr;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//pull chip select low after entering the initial state
begin
    if(!sys_rst_n)
```


[]{#p35}

```verilog
       slcs <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slcs <= 1'b0;
            P_WR_ADDR:slcs <= slcs;
            P_WR_DATA:slcs <= slcs;
            default  :slcs <= slcs;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//in the write-data state, if almost full or the last byte, raise the write enable to deassert it
begin
    if(!sys_rst_n)
      slwr <= 1'b1;
    else begin
        case(state)
            P_IDLE   :slwr <= 1'b1;
            P_WR_ADDR:slwr <= slwr;
            P_WR_DATA:slwr <= (~flagb_d || ~pktend) ? 1 : (~wr_data_done) ? 0 : slwr;
            default  :slwr <= slwr;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )
begin
    if(!sys_rst_n)
      wr_addr_done <= 0;
    else begin
        case(state)
            P_IDLE   :wr_addr_done <= 0;
            P_WR_ADDR:wr_addr_done <= 1;
            P_WR_DATA:wr_addr_done <= wr_addr_done;
            default  :wr_addr_done <= wr_addr_done;
        endcase
    end
end
always@(posedge clk_100m , negedge sys_rst_n )//synchronous with the write enable; indicates the data write is done
begin
    if(!sys_rst_n)
      wr_data_done <= 0;
    else begin
```


[]{#p36}

```verilog
        case(state)
            P_IDLE   :wr_data_done <= 0;
            P_WR_ADDR:wr_data_done <= wr_data_done;
            P_WR_DATA:wr_data_done <= (~flagb_d || ~pktend) ? 1 : wr_data_done;
            default  :wr_data_done <= wr_data_done;
        endcase
    end
end
```

## 4.2 Board Test {#ch4-s2}

In Control Center, select that buffer and send data. The ILA trigger condition is now met, and you can observe that the received data matches the data sent:

Next, select the buffer and run the speed-test application: the send rate is about 2.78 Gbps.

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p36_img1.png>){width=64%}

You can see that the data received by the host application is an incrementing sequence, as the design intends.


[]{#p37}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p37_img1.png>){width=92%}


[]{#p38}

# Chapter 5. USB 3.0 Firmware Design {#ch5}

## 5.1 Configuring the GPIF\_II Interface {#ch5-s1}

GPIF II Designer is a graphical tool from Cypress Semiconductor for configuring the GPIF II interface of the EZ-USB FX3 USB 3.0 device controller. A detailed introduction follows.

### Main functions {.unnumbered .unlisted}

Interface configuration: the GPIF II interface can be configured completely, including defining the I/O and control lines, selecting the bus width (e.g. 8, 16 or 32 bits), and setting the byte order, clocks and other parameters to meet different system requirements.

State machine design: an intuitive interface for designing the interface state machine. Using simple bubble diagrams and similar means, users can design the required interface in a short time and precisely define the data transfer and control flow.

Timing simulation and verification: a timing simulation window lets users verify that the interface timing matches expectations, ensuring correct data transfer between devices and avoiding data errors or system failures caused by timing problems.

### Features and advantages {.unnumbered .unlisted}

Graphical interface: intuitive, simple to operate and easy to learn; even users without a deep professional background can master it quickly, which lowers the barrier to development.

Flexibility and programmability: users can customize the interface to their own needs, either by choosing one of the five standard interfaces provided by Infineon or by creating their own GPIF II interface from scratch, covering a wide variety of applications and special requirements.

Efficient development: a state-machine-based approach and a simple three-step development flow let users finish GPIF interface development quickly and integrate it with the FX3, greatly shortening the development cycle and the time to market.

Code generation and integration: it generates C header files that integrate seamlessly with FX3 applications built on the FX3 API library, and it works with standard ARM tools, which makes further software development and system integration easier.

### Application scenarios {.unnumbered .unlisted}

Data acquisition and transfer: suitable for any system that needs high-speed data acquisition and transfer over USB 3.0, such as data acquisition equipment in industrial automation or signal acquisition modules in medical instruments; it enables fast, stable data transfer between processors such as FPGAs or ASICs and a PC.

Image processing and transfer: in machine vision, HD video capture and similar fields, it helps users quickly build a high-speed data channel between an image sensor and a PC, meeting the needs of real-time transfer of high-resolution, high-speed image data.

Storage device control: it can be used to configure USB 3.0 storage controllers for efficient data exchange with storage media and application processors, in applications such as server virtualization and embedded storage.

### Tutorial {.unnumbered .unlisted}

First, create a new folder in a fixed location to hold the configuration files.


[]{#p39}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p39_img1.png>){width=92%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p39_img2.png>){width=12%}

Double-click the application on the desktop. The window below opens; click sync\_slave\_fifo\_2bit (at the arrow) to create the synchronous FIFO example:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p39_img3.png>){width=92%}

Choose the directory for the example (we use the folder we just created), then click OK:


[]{#p40}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p40_img1.png>){width=85%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p40_img2.png>){width=37%}

The example window opens:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p40_img3.png>){width=92%}

The configuration parameters in detail:

1.  Select the peripherals supported by the FX3
2.  Byte order (endianness) of the transferred data
3.  Data bus width
4.  []{#p41}FLAGA function configuration
5.  FLAGB function configuration

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p41_img1.png>){width=35%}

Pins connecting the FX3 to the peripheral device:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p41_img2.png>){width=92%}

To configure more functions, the example has to be saved as an editable project, as follows: click File-&#8288;\>Save Project As Editable:


[]{#p42}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p42_img1.png>){width=54%}

Select the folder we just created as the directory, name the project "edit\_sync\_slave" and click Save:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p42_img2.png>){width=92%}

Then open our file in GPIF\_II\_DESIGNER, as follows:


[]{#p43}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p43_img1.png>){width=49%}

Select the "edit\_sync\_slave.cyfx" we just created and click Open:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p43_img2.png>){width=92%}

The tab on the right now offers more configurable settings:


[]{#p44}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p44_img1.png>){width=92%}

Then configure as follows: change the byte order to big-endian, set the data bus width to 32 bit, and set the number of flags to 4:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p44_img2.png>){width=92%}

Next, set the function of the flag signals: right-click FLAGA and click DMA Flag Settings:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p44_img3.png>){width=51%}

Then set each flag signal in turn as shown in the figures below:


[]{#p45}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p45_img1.png>){width=58%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p45_img2.png>){width=58%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p45_img3.png>){width=58%}


[]{#p46}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p46_img1.png>){width=59%}

Press Ctrl+S to save, then choose Build:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p46_img2.png>){width=69%}

Choose Yes:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p46_img3.png>){width=87%}

The build has now completed:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p46_img4.png>){width=70%}

A header file has been generated in this directory; it is the core of our configuration:


[]{#p47}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p47_img1.png>){width=92%}

Next, find the official example slfifosync in the directory where the Cypress development kit is installed. Copy it into our design, and copy the header file generated above into that folder:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p47_img2.png>){width=92%}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p47_img3.png>){width=92%}


[]{#p48}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p48_img1.png>){width=92%}

## 5.2 Generating the Firmware Image {#ch5-s2}

Double-click the application and select our workspace:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p48_img2.png>){width=92%}

Once the application has opened, import the example we just copied:


[]{#p49}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p49_img1.png>){width=34%}

Click Existing Projects into Workspace, then click Next:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p49_img2.png>){width=47%}

Select the directory containing the project we just copied:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p49_img3.png>){width=66%}


[]{#p50}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p50_img1.png>){width=43%}

Click Finish:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p50_img2.png>){width=51%}

Expand the project to see the file list below:

[]{#p51}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p51_img1.png>){width=27%}

Select Release at the top to generate the firmware image:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p51_img2.png>){width=58%}

When the build has finished, the generated firmware image can be found here:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p51_img3.png>){width=92%}


[]{#p52}

## 5.3 Flashing the Firmware {#ch5-s3}

We have now generated our image file. Next we need to program it into the flash, so that the firmware does not have to be loaded again at every power-up:

Open Control Center, and at the same time set the DIP switch to F11:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p52_img1.jpg>){width=68%}

Choose to program it into the flash:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p52_img2.png>){width=81%}

Locate the image we just generated and program it:


[]{#p53}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p53_img1.png>){width=72%}

This means programming is in progress:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p53_img2.png>){width=39%}

This means programming has completed:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p53_img3.png>){width=39%}

Set the daughter card's DIP switch to 0F1, as shown below:

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p53_img4.jpg>){width=71%}

Then power-cycle the development board. Control Center now recognizes BcdUSB as 03 20, which indicates the USB 3.0 protocol, meaning the firmware has started correctly:


[]{#p54}

![](<RK-FL3014 Development Guide based on RK-ZYNQ7100-F.assets/p54_img1.png>){width=63%}
