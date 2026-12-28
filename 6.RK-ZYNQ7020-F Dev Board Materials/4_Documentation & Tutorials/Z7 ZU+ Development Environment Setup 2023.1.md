---
title: "Z7 ZU+ Development Environment Setup"
lang: en
---

[]{#p1}

*(Page 1 of the original is the cover page: "Z7 ZU+ Development Environment Setup". The title is used as the document title above.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.06.10 | Initial release |

[]{#p3}

*(Page 3 of the original holds the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

[]{#p4}

# Chapter 1. Vivado 2023.1 Installation {#ch1}

## 1.1 Download {#ch1-s1}

[Download link](https://china.xilinx.com/support/download/index.html/content/xilinx/zh/downloadNav/vitis/2023-1.html) (Ctrl+left-click). The installer is also included in the provided Baidu Netdisk link. Select the unified installer version; you can download it after logging in.

![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p4_img1.png>){width=92%}

## 1.2 Installation {#ch1-s2}

1.  Extract the target archive

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p4_img2.png>){width=92%}

2.  Double-click the xsetup.exe file

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p4_img3.png>){width=92%}

3.  []{#p5}Click Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p5_img1.png>){width=92%}

4.  Vitis is selected by default; click Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p5_img2.png>){width=92%}

5.  []{#p6}Click Next (users with limited disk space can customise "Devices for Custom Platforms")

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p6_img1.png>){width=92%}

6.  Tick all the "I Agree" boxes, then click Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p6_img2.png>){width=92%}

7.  []{#p7}Click Next (the default installation directory can be changed; the path must not contain Chinese characters)

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p7_img1.png>){width=92%}

8.  Installation summary: check it, then click Install

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p7_img2.png>){width=92%}

9.  []{#p8}During installation, driver installation dialogs pop up; click OK on each in turn

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p8_img1.png>){width=92%}

10. The installation is now complete

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p8_img2.png>){width=92%}

[]{#p9}

# Chapter 2. VMware Installation {#ch2}

Reference: [VMware17 free download, virtual machine VMware Workstation 17 Pro V17.5.2 latest full Chinese version (with permanent key + tutorial) - Script House (jb51.net)](https://www.jb51.net/softs/855354.html#downintro2) (Chinese-language site)

# Chapter 3. Creating & Configuring the Virtual Machine {#ch3}

## 3.1 Creating a New Virtual Machine {#ch3-s1}

1.  Click File > New Virtual Machine

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p9_img1.png>){width=48%}

2.  Click Next

    []{#p10}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p10_img1.png>){width=82%}

3.  Select "I will install the operating system later", then Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p10_img2.png>){width=82%}

4.  []{#p11}Guest operating system: Linux, Version: Ubuntu, then Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p11_img1.png>){width=82%}

5.  Choose the virtual machine name and location yourself, then Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p11_img2.png>){width=82%}

6.  []{#p12}Maximum disk size: 300 GB, then Next

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p12_img1.png>){width=82%}

7.  Click Customize Hardware (number of processors: 1; number of cores: select as many as the CPU has; memory size: half of the host's memory size)

    []{#p13}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p13_img1.png>){width=82%}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p13_img2.png>){width=71%}

    Click Close

8.  []{#p14}Click Finish

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p14_img1.png>){width=82%}

9.  Click VM → Settings

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p14_img2.png>){width=84%}

    []{#p15}

    Click CD/DVD (SATA) → Use ISO image file → Browse, and select the downloaded Ubuntu image file

    Click OK

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p15_img1.png>){width=92%}

10. Power on the virtual machine

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p15_img2.png>){width=92%}

11. Select Chinese (Simplified) → Install Ubuntu

    []{#p16}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p16_img1.jpg>){width=92%}

12. Click Continue

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p16_img2.png>){width=81%}

13. []{#p17}Click Continue

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p17_img1.png>){width=81%}

14. Install Now

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p17_img2.png>){width=77%}

15. []{#p18}Fill in the following information as you like (keeping it the same as shown is recommended), then Continue

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p18_img1.jpg>){width=77%}

16. After the installation has finished, shut down the guest

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p18_img2.png>){width=49%}

17. Click Edit virtual machine settings

    []{#p19}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p19_img1.png>){width=92%}

18. Click CD/DVD (SATA) and select Use physical drive; the Ubuntu image can now be deleted

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p19_img2.png>){width=92%}

[]{#p20}

## 3.2 Adding a Network Adapter {#ch3-s2}

A development board usually has two Gigabit Ethernet ports, one on the PS side and one on the PL side, and they generally cannot be on the same subnet. The PC therefore needs two network adapters: the virtual machine can use one of them for Internet access, and the other acts as the DHCP host that assigns an address to the development board. The development board can then connect one of its Ethernet ports to the router and the other directly to the PC.

1.  Click Edit virtual machine settings

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p20_img1.png>){width=92%}

2.  Click Add, select Network Adapter, then click Finish

    []{#p21}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p21_img1.png>){width=86%}

3.  For Network Adapter 2, select Bridged mode

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p21_img2.png>){width=70%}

4.  []{#p22}Click Edit and select Virtual Network Editor

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p22_img1.png>){width=53%}

5.  Click Change Settings

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p22_img2.png>){width=92%}

6.  []{#p23}Check that the bridged-mode virtual network adapter is bridged to the host network adapter used for the direct connection to the development board

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p23_img1.png>){width=77%}

7.  After powering on the virtual machine, install net-tools so that the `ifconfig` command can be used to view network adapter information

    ```
    sudo apt install net-tools
    ```

    Then use the `ifconfig` command to view the information of all network adapters

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p23_img2.png>){width=92%}

[]{#p24}

## 3.3 Changing the Virtual Machine's Package Sources {#ch3-s3}

The default system package sources of the Ubuntu system downloaded from the official website point to servers abroad, and the network path from China to abroad is often not very smooth. The source server address therefore needs to be redirected to a domestic (China) mirror server, so that installing libraries or software gives a better download experience.

1.  Press the Ctrl+Alt+T shortcut to open a terminal

2.  Back up the sources file

    ```
    sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
    ```

3.  Edit the sources file (vim is not installed yet, so use the gedit command for now)

    ```
    sudo gedit /etc/apt/sources.list
    ```

4.  Delete all of its content, copy the Aliyun mirror sources into the file, save with Ctrl+S, then close it

    ```
    deb http://mirrors.aliyun.com/ubuntu/ jammy main restricted universe multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ jammy main restricted universe multiverse
    deb http://mirrors.aliyun.com/ubuntu/ jammy-security main restricted universe multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ jammy-security main restricted universe multiverse
    deb http://mirrors.aliyun.com/ubuntu/ jammy-updates main restricted universe multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ jammy-updates main restricted universe multiverse
    deb http://mirrors.aliyun.com/ubuntu/ jammy-proposed main restricted universe multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ jammy-proposed main restricted universe multiverse
    deb http://mirrors.aliyun.com/ubuntu/ jammy-backports main restricted universe multiverse
    deb-src http://mirrors.aliyun.com/ubuntu/ jammy-backports main restricted universe multiverse
    ```

5.  Update the sources and the software

    ```
    #Update the list of packages provided by the software sources
    sudo apt-get update
    #Upgrade the software
    sudo apt-get -y upgrade
    ```

[]{#p25}

## 3.4 Vim Installation {#ch3-s4}

Vim is the most basic text editor on Linux and Unix systems. As one of the most popular text editors today (sic: the source says "text compilers"), it not only has powerful text-editing features but also offers a high degree of customizability.

1.  ```
    sudo apt-get install vim-nox
    ```

2.  Enter y

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p25_img1.jpg>){width=92%}

## 3.5 TFTP Installation {#ch3-s5}

TFTP (Trivial File Transfer Protocol) is a lightweight file transfer protocol based on UDP. It supports cross-platform transfer of small files, and transfers are fast. When we modify the Linux kernel frequently, after BOOT we can use the TFTP command to download the Linux kernel from the virtual machine over the network and run it in memory.

1.  Install

    ```
    sudo apt-get install xinetd
    sudo apt-get install tftp tftpd
    ```

2.  Create the tftpboot folder

    It is recommended to create the tftpboot folder in the root directory, because the default directory of petalinux-config→Image Packaging Configuration→tftpboot directory is /tftpboot

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p25_img2.png>){width=92%}

    ```
    sudo -s
    mkdir -p /tftpboot
    chgrp rk /tftpboot
    chown rk /tftpboot
    exit
    ```

    []{#p26}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p26_img1.png>){width=92%}

3.  Configure

    ```
    sudo vim /etc/xinetd.d/tftp
    service tftp
    {
        socket_type    = dgram
        protocol       = udp
        wait           = yes
        user           = root
        server         = /usr/sbin/in.tftpd
        server_args    = -s /tftpboot/
        disable        = no
        per_source     = 11
        cps            = 100 2
        flags          = IPv4
    }
    ```

4.  Restart the service

    ```
    sudo /etc/init.d/xinetd restart
    ```

[]{#p27}

## 3.6 DHCP Installation {#ch3-s6}

1.  Configure the network adapter in the virtual machine that is bridged to the adapter directly connected to the development board as the DHCP host. First use ifconfig to check the network adapter names

    Here ens33 is the NFS network adapter (already assigned an address by the router), and ens37 is the network adapter used for the DHCP host

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p27_img1.png>){width=92%}

2.  Install DHCP and add the network adapter port for the DHCP service

    Install the DHCP service with this command:

    ```
    sudo apt-get install isc-dhcp-server
    ```

    After the installation completes, modify the dhcp3-server file (sic: the file opened below is isc-dhcp-server):

    ```
    sudo vim /etc/default/isc-dhcp-server
    ```

    Add ens37 to `INTERFACESv4=`

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p27_img2.png>){width=92%}

    Save and exit

3.  []{#p28}Add the address space definition

    ```
    sudo vim /etc/dhcp/dhcpd.conf
    ```

    Add the following at the end of the file:

    ```
    subnet 192.168.1.0 netmask 255.255.255.0 {
        range dynamic-bootp 192.168.1.100 192.168.1.199;
    }
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p28_img1.png>){width=92%}

4.  Restart the DHCP service

    ```
    sudo /etc/init.d/isc-dhcp-server restart
    ```

5.  Click Settings

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p28_img2.png>){width=63%}

6.  Click the settings button of ens37

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p28_img3.png>){width=92%}

7.  []{#p29}For IPv4, select Manual

    Address: 192.168.1.1\
    Netmask: 255.255.255.0\
    Gateway: 192.168.1.0

    Click Apply

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p29_img1.png>){width=92%}

[]{#p30}

## 3.7 NFS Installation {#ch3-s7}

During the Linux driver development stage we can use NFS to mount the root file system; after development is complete, the root file system is then flashed into the EMMC or NAND.

1.  Install the NFS service

    ```
    sudo apt-get install nfs-kernel-server rpcbind
    ```

2.  Create the nfs folder

    ```
    mkdir /home/rk/nfs
    ```

3.  Modify the nfs configuration file

    ```
    sudo vi /etc/exports
    ```

    Add at the end:

    ```
    /home/rk/nfs *(rw,sync,no_root_squash)
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p30_img1.png>){width=92%}

4.  Restart the NFS service

    ```
    sudo /etc/init.d/nfs-kernel-server restart
    ```

5.  Check the directories mounted on the nfs server

    ```
    showmount -e
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p30_img2.png>){width=92%}

[]{#p31}

# Chapter 4. PetaLinux Installation {#ch4}

## 4.1 Download {#ch4-s1}

1.  [PetaLinux download link](https://china.xilinx.com/support/download/index.html/content/xilinx/zh/downloadNav/embedded-design-tools/2023-1.html) (Ctrl+left-click; AMD/Xilinx China site, Chinese); it is also included in the Baidu Netdisk link provided

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p31_img1.png>){width=92%}

2.  Install the packages required by the PetaLinux build host: [script download link](https://support.xilinx.com/s/article/73296?language=zh_CN) (Ctrl+left-click; Chinese-language page); click to download it

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p31_img2.png>){width=92%}

## 4.2 Installation {#ch4-s2}

1.  Press Ctrl+Alt+T to open a terminal,

    enter the command:

    ```
    sudo dpkg-reconfigure dash
    ```

    Select "No" and press Enter to confirm

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p31_img3.png>){width=92%}

2.  Create a folder

    ```
    mkdir /home/rk/tools
    ```

3.  []{#p32}Copy petalinux-v2023.1-05012318-installer.run and plnx-env-setup.sh into this folder

4.  Run the script file

    Make the file executable:

    ```
    chmod +x ./tools/plnx-env-setup.sh
    ```

    Run the script:

    ```
    sudo ./tools/plnx-env-setup.sh
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p32_img1.png>){width=92%}

    An error appears: "Unable to locate package pylint3"; ignore it for now

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p32_img2.png>){width=92%}

5.  Create the PetaLinux installation directory

    ```
    sudo -s
    mkdir -p /opt/petalinux
    chown rk /opt/
    chgrp rk /opt/
    chgrp rk /opt/petalinux/
    chown rk /opt/petalinux/
    exit
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p32_img3.png>){width=92%}

6.  Make the file executable:

    ```
    chmod +x tools/petalinux-v2023.1-05012318-installer.run
    ```

7.  Start the installation

    ```
    ./tools/petalinux-v2023.1-05012318-installer.run -d /opt/petalinux/
    ```

8.  Press Enter to view the license agreement

    []{#p33}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p33_img1.png>){width=92%}

9.  Press q to exit the license agreement

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p33_img2.png>){width=92%}

10. Press y to accept the license agreement

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p33_img3.png>){width=92%}

11. Then a license pops up; press q to exit it, then press y to accept

    []{#p34}

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p34_img1.png>){width=92%}

12. Installation complete

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p34_img2.png>){width=92%}

13. Install libtinfo5

    ```
    sudo apt install libtinfo5
    ```

    Otherwise the following error appears during `petalinux_config` (sic: the tool is petalinux-config)

    ```
    ERROR: Failed to run gen-machineconf
    ERROR: Failed to generate plnxconf setup for project
    ```

    ![](<Z7 ZU+ Development Environment Setup 2023.1.assets/p34_img3.png>){width=85%}

[]{#p35}

# FAQ {#sec-faq .unnumbered}

## The mouse pointer is not displayed after opening the virtual machine {.unnumbered .unlisted}

Use Ctrl+Alt+T to open a terminal and move the mouse into the terminal window; the mouse pointer then becomes visible. No permanent solution has been found yet.
