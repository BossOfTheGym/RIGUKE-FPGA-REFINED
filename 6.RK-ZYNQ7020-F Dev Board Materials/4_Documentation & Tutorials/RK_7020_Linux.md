---
title: "RK-ZYNQ7020-F Linux Development Tutorial"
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
} else { "" }
#let plain(c) = if type(c) != content { "" } else if c.has("text") { c.text } else if c.has("children") {
  c.children.map(plain).join("") } else if c.has("body") { plain(c.body) } else if c == [ ] { " " } else { "" }
// "(12) Linux": a step label standing alone, stays with its text
#let label-like(c) = { let t = plain(c); t != none and t.len() < 60 and t.match(regex("^\\(\\d+\\)[^.:;!?]*$")) != none }
#show par: it => {
  if it.body.func() == box and it.body.body.func() == image { align(center, it.body.body) }
  else if tail(it.body).trim().ends-with(":") or label-like(it.body) { block(sticky: true, it) } else { it }
}
```

[]{#p1}

*(Page 1 of the original is the cover page: "RK-XC7Z020 Linux Development Tutorial". This document uses the full board name in its title.)*

[]{#p2}

Table: Document change log {#tbl-changelog}

| Version | Date | Description |
|:---|:---|:---|
| V0.1 | 2025.04.04 | Initial release |
| V0.2 | 2026.05.17 | Corrected descriptions in the document |

[]{#p3}

[]{#p4}

*(Pages 3–4 of the original hold the table of contents. It is omitted here, because the Contents and PDF bookmarks are generated from the headings.)*

# Chapter 1. RK 7020 Linux Tutorial Environment Setup {#ch1}

[]{#p5}

This part of the RK 7020 Linux tutorial mainly covers the Ubuntu system: how to install the Ubuntu operating system in a virtual machine, how to set it up after installation, basic operations, and so on. Before starting embedded development proper, you need to learn how to use Ubuntu. Ubuntu is a very large system, and a whole book would not be enough to explain it in detail, so this document is only an introduction; it is enough to master the basic skills needed for ZYNQ Linux development. If you want to study Ubuntu in depth, refer to other books, such as the classic *VBird's Linux Private Kitchen* (*Niaoge de Linux Sifangcai*). That book uses the CentOS operating system, but its content is fully applicable to Ubuntu.

Important: this tutorial uses the 64-bit Ubuntu 22.04.5 LTS operating system (ubuntu-22.04.5-desktop-amd64). Other versions may cause unpredictable errors, so please use the same version and do not upgrade the system.

Vivado and Vitis are both version 2023.1, and PetaLinux is also version 2023.1; the Vivado, Vitis and PetaLinux versions must match. If you use a different version, you need to change the versions of Vivado, Vitis and PetaLinux yourself.

PetaLinux is not a special Linux kernel but a set of tools for configuring the development environment. It reduces the work of configuring U-Boot, the Linux kernel and the root file system, and can configure the related software automatically from the hardware information exported by Vivado.

Note in particular that PetaLinux has strict requirements for the system version and settings. If you use another operating system version and run into problems, please search online for a solution yourself.

The installation in this chapter follows the official Xilinx document UG1144 (<https://docs.xilinx.com/r/en-US/ug1144-petalinux-tools-reference-guide/Overview>). If the installation fails when following this tutorial, refer to Xilinx UG1144.

## 1.1 Installing the VMware Virtual Machine Software {#ch1-s1}

The RK7020 Linux tutorial is mainly about embedded Linux development, which generally requires a host running Linux to compile the Linux U-Boot or the Linux kernel. This usually means switching between Windows and Linux; if both are installed on a physical machine, you can only boot into one of the two systems at a time. The most convenient approach is therefore to install virtual machine software on a Windows computer and then install Linux in the virtual machine.

1.  This tutorial uses VMware Workstation as the virtual machine software. The author uses VMware Workstation Pro 15; if you use Windows 11, you can download VMware Workstation Pro 16 or later. VMware Workstation can be downloaded from the VMware website: [Fusion and Workstation | VMware](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion). The latest version at the time of writing is VMware Workstation Pro 17. Download the Windows version, as shown in the figure below:

    []{#p6}

    ![Figure 1-1 Downloading VMware from the official website](<RK_7020_Linux.assets/p6_img1.jpg>){#fig-1-1 width=92%}

    On May 14, 2024, VMware released the latest versions of its desktop virtualization platforms, Workstation Pro 17.5.2 and Fusion Pro 13.5.2, and announced that both products are completely free for personal use. VMware can now be installed and used free of charge, without activating it with a key or paying any fee.

    The following uses the installation of VMware 15 Pro as an example to set up the virtual machine environment. Other versions can be installed in a similar way.

2.  VMware Workstation is installed like any ordinary software. Double-click the downloaded exe file to open the installer, as shown in the figure below:

    ![Figure 1-2 VMware installer](<RK_7020_Linux.assets/p6_img2.png>){#fig-1-2 width=80%}

3.  Click "Next" in [Figure 1-2](#fig-1-2) to go to the step shown in [Figure 1-3](#fig-1-3):

    []{#p7}

    ![Figure 1-3 VMware license terms](<RK_7020_Linux.assets/p7_img1.png>){#fig-1-3 width=80%}

4.  First select "I accept the terms in the License Agreement" in [Figure 1-3](#fig-1-3), then click "Next" to go to the step shown in [Figure 1-4](#fig-1-4):

    ![Figure 1-4 Selecting the installation path](<RK_7020_Linux.assets/p7_img2.png>){#fig-1-4 width=80%}

5.  Select the software installation path in the figure above: click the "Change" button and choose a suitable path according to your needs. The installation path is shown in the figure below:

    []{#p8}

    ![Figure 1-5 Installation path](<RK_7020_Linux.assets/p8_img1.png>){#fig-1-5 width=80%}

6.  After choosing the path, click the "OK" button in [Figure 1-5](#fig-1-5) to return to the screen shown in [Figure 1-4](#fig-1-4), then click "Next" in [Figure 1-4](#fig-1-4) to go to the screen shown in [Figure 1-6](#fig-1-6):

    ![Figure 1-6 Update check screen](<RK_7020_Linux.assets/p8_img2.png>){#fig-1-6 width=80%}

7.  [Figure 1-6](#fig-1-6) has two check boxes, both selected by default. We recommend clearing them! Then click the "Next" button to go to the screen shown in the figure below.

    []{#p9}

    ![Figure 1-7 Shortcut settings](<RK_7020_Linux.assets/p9_img1.png>){#fig-1-7 width=80%}

8.  [Figure 1-7](#fig-1-7) has two options. Select both, so that the VMware icon appears in the Start menu and on the desktop after installation. Then click "Next" to go to the screen in [Figure 1-8](#fig-1-8).

    ![Figure 1-8 Installation confirmation screen](<RK_7020_Linux.assets/p9_img2.png>){#fig-1-8 width=80%}

9.  The installation parameters were set in the previous steps. If no changes are needed (sic: the original says "if changes are needed"; to change settings, click "Back"), click the "Install" button in [Figure 1-8](#fig-1-8) to start installing VMware. The installation process is shown in the figure below:

    []{#p10}

    ![Figure 1-9 Installation in progress](<RK_7020_Linux.assets/p10_img1.png>){#fig-1-9 width=80%}

10. [Figure 1-9](#fig-1-9) shows the installation process. Wait a few minutes for it to finish; the message shown in [Figure 1-10](#fig-1-10) then appears:

    ![Figure 1-10 Installation complete](<RK_7020_Linux.assets/p10_img2.png>){#fig-1-10 width=80%}

11. Click the "Finish" button in [Figure 1-10](#fig-1-10) to complete the VMware installation. The VMware Workstation Pro icon then appears on the desktop, as shown in the figure below:

    []{#p11}

    ![Figure 1-11 VMware desktop icon](<RK_7020_Linux.assets/p11_img1.png>){#fig-1-11 width=19%}

12. Double-click the icon in [Figure 1-11](#fig-1-11) to open VMware. The dialog box shown in the figure below appears; select personal use:

    ![Figure 1-12 Selecting personal use](<RK_7020_Linux.assets/p11_img2.png>){#fig-1-12 width=64%}

13. Click the "Continue" button in [Figure 1-12](#fig-1-12). VMware now opens, with the interface shown in the figure below:

    ![Figure 1-13 VMware Workstation main window](<RK_7020_Linux.assets/p11_img3.png>){#fig-1-13 width=92%}

[]{#p12}

The VMware virtual machine software is now installed.

## 1.2 Creating an Ubuntu Virtual Machine {#ch1-s2}

1.  With VMware installed, we can create a virtual machine in it. Open VMware and select File → New Virtual Machine, as shown in [Figure 1-14](#fig-1-14):

    ![Figure 1-14 New virtual machine](<RK_7020_Linux.assets/p12_img1.png>){#fig-1-14 width=89%}

2.  The New Virtual Machine Wizard shown in [Figure 1-15](#fig-1-15) opens:

    ![Figure 1-15 New Virtual Machine Wizard](<RK_7020_Linux.assets/p12_img2.png>){#fig-1-15 width=74%}

3.  Select the location of the Ubuntu ISO, then click Next:

    []{#p13}

    ![Figure 1-16 Selecting the location of the Ubuntu ISO image](<RK_7020_Linux.assets/p13_img1.png>){#fig-1-16 width=74%}

4.  Then enter the user name and password, as shown in the figure below:

    ![Figure 1-17 Entering the Ubuntu user name and password](<RK_7020_Linux.assets/p13_img2.png>){#fig-1-17 width=82%}

5.  []{#p14}Select the installation location of the virtual machine, as shown in the figure below:

    ![Figure 1-18 Selecting the installation location of the Ubuntu virtual machine](<RK_7020_Linux.assets/p14_img1.png>){#fig-1-18 width=81%}

6.  Set the maximum disk size to 300 GB (sic: the screenshot shows 400 GB). Software will be installed in the virtual machine, so reserve plenty of space. You can choose a suitable size according to your own hard disk space; 300 GB or more is recommended. This is shown in the figure below:

    ![Figure 1-19 Allocating disk space to the virtual machine](<RK_7020_Linux.assets/p14_img2.png>){#fig-1-19 width=75%}

7.  []{#p15}You can change the memory size, processor cores and network adapter options as needed. Select NAT mode for the network connection. We recommend setting the memory to 4 GB, otherwise compilation will fail. Customize the hardware as shown in the figure below:

    ![Figure 1-20 Customizing the hardware of the Ubuntu virtual machine](<RK_7020_Linux.assets/p15_img1.png>){#fig-1-20 width=83%}

    **Important:** this virtual machine should preferably have 16 GB of memory. With 4 GB, the PetaLinux project may fail to compile; 4 GB is used above only as an example for the installation tutorial. Because of this pitfall the author had to compile several times, and finally switched to a physical machine for PetaLinux compilation because of the memory problem.

8.  Click Finish to start installing Ubuntu, and enter the system once installation is complete. The installed system is shown in the figure below:

    ![Figure 1-21 Ubuntu installed in the virtual machine](<RK_7020_Linux.assets/p15_img2.jpg>){#fig-1-21 width=80%}

9.  []{#p16}After installation the system is in English. You can change the system language to "Chinese" under "Region & Language" in "Settings". The result of changing the language is shown in the figure below:

    ![Figure 1-22 Interface after the language change](<RK_7020_Linux.assets/p16_img1.jpg>){#fig-1-22 width=82%}

    *Translator's note: the original author switched the interface to Chinese. This step is optional; the interface text in the screenshots of this document is shown in English.*

10. To make later software installation easier, set up the software source. Open the applications menu and search for "Software & Updates", as shown in the figure below:

    ![Figure 1-23 Searching for Software & Updates](<RK_7020_Linux.assets/p16_img2.png>){#fig-1-23 width=92%}

11. []{#p17}Under "Download from", select "Other...", as shown in the figure below:

    ![Figure 1-24 Changing the software source](<RK_7020_Linux.assets/p17_img1.png>){#fig-1-24 width=88%}

12. Click "Select Best Server" to test for the fastest server, then click "Choose Server". These operations require the virtual machine to have Internet access.

    ![Figure 1-25 Selecting the best server](<RK_7020_Linux.assets/p17_img2.png>){#fig-1-25 width=92%}

13. []{#p18}Enter the password to complete the software source change, as shown in the figure below:

    ![Figure 1-26 Changing the software source](<RK_7020_Linux.assets/p18_img1.jpg>){#fig-1-26 width=92%}

14. Set bash as the default sh. Open a terminal and enter the following command, as shown in the figure below:

    Command:

    ```bash
    sudo dpkg-reconfigure dash
    ```

    ![Figure 1-27 Entering the command in the terminal](<RK_7020_Linux.assets/p18_img2.png>){#fig-1-27 width=92%}

15. []{#p19}Change the default shell from dash to bash by selecting "No", as shown in the figure below (sic: the original text and caption say "set dash as the default dash"):

    ![Figure 1-28 Changing the default shell from dash to bash](<RK_7020_Linux.assets/p19_img1.png>){#fig-1-28 width=92%}

## 1.3 Installing PetaLinux {#ch1-s3}

1.  Note first that the PetaLinux (2023.1) installation package is rather large, about 3.18 GB. If your connection is too slow or you do not want to spend time downloading it, the PetaLinux installation package is provided in the materials supplied with the development board and can be used directly. Its path is "RK-ZYNQ7020-F Development Board Cloud Drive Materials → 7. Development Software → Petalinux → petalinux-v2023.1-05012318-installer.run". If you want to download it yourself, go to the Xilinx website: [Download](https://china.xilinx.com/support/download/index.html/content/xilinx/zh/downloadNav/embedded-design-tools/archive.html), as shown in the figure below (note: you must register a Xilinx account and log in to download):

    ![Figure 1-29 Downloading the PetaLinux installation package from the official website](<RK_7020_Linux.assets/p19_img2.jpg>){#fig-1-29 width=92%}

2.  []{#p20}When the download is complete you have the PetaLinux installation file petalinux-v2023.1-05012318-installer.run, as shown in the figure below:

    ![Figure 1-30 PetaLinux installation package](<RK_7020_Linux.assets/p20_img1.png>){#fig-1-30 width=92%}

3.  Before installing PetaLinux, some required software and dependency libraries must be installed in Ubuntu, so make sure that Ubuntu has Internet access. Open the Ubuntu Terminal and run the following command (**this is a single command; do not split it into several separate commands**):

    Command:

    ```bash
    sudo apt-get install iproute2 gawk python3 python build-essential gcc git make \
      net-tools libncurses5-dev tftpd zlib1g-dev libssl-dev flex bison libselinux1 \
      gnupg wget git-core diffstat chrpath socat xterm autoconf libtool tar unzip \
      texinfo zlib1g-dev gcc-multilib automake zlib1g:i386 screen pax gzip cpio \
      python3-pip python3-pexpect xz-utils debianutils iputils-ping python3-git \
      python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3
    ```

    The result is shown in the figure below:

    ![Figure 1-31 Command output](<RK_7020_Linux.assets/p20_img2.png>){#fig-1-31 width=92%}

4.  Besides installing the dependency libraries with the command above, you can also install them with the plnx-env-setup.sh script provided by Xilinx. The script can be downloaded from the [Widget](https://adaptivesupport.amd.com/s/article/73296?language=en_US) page, as shown in the figure below:

    ![Figure 1-32 Installing the dependency libraries with the script](<RK_7020_Linux.assets/p20_img3.png>){#fig-1-32 width=92%}

5.  []{#p21}Copy the downloaded script to the Ubuntu virtual machine, open the Ubuntu Terminal and enter the following command to run the script:

    Command:

    ```bash
    sudo ./plnx-env-setup.sh
    ```

    ![Figure 1-33 Installing the required dependency libraries and software in Ubuntu](<RK_7020_Linux.assets/p21_img1.png>){#fig-1-33 width=75%}

    Wait about 1 to 2 minutes for the software and libraries to be installed before going on to the next step. The completed installation is shown in the figure below:

    ![Figure 1-34 Installing the libraries with the script](<RK_7020_Linux.assets/p21_img2.png>){#fig-1-34 width=69%}

6.  []{#p22}Next, consider where to install PetaLinux. As PetaLinux is a very large tool, we put it under the /opt directory. Create a dedicated PetaLinux folder under /opt, such as /opt/pkg/petalinux/2023.1 (sic: the commands below use /opt/pkg/petalinux), by entering the following commands in the terminal:

    Command:

    ```bash
    sudo chown -R $USER:$USER /opt
    mkdir -p /opt/pkg/petalinux
    ```

    The chown command changes the owner and group of the /opt directory to the current user name. For example, the author's Ubuntu user name is riguke, so the chown command is equivalent to `sudo chown -R riguke:riguke /opt`. The mkdir command then creates the installation directory. Now install PetaLinux in /opt/pkg/petalinux: open a terminal in the directory containing the installation package and enter the following command:

    Command:

    ```bash
    ./petalinux-v2023.1-05012318-installer.run -d /opt/pkg/petalinux
    ```

    ![Figure 1-35 Installing PetaLinux](<RK_7020_Linux.assets/p22_img1.png>){#fig-1-35 width=92%}

    After running the command, wait a while until "Press Enter to display the license agreements" appears, as shown in the figure below:

    ![Figure 1-36 Press Enter to display the license agreements](<RK_7020_Linux.assets/p22_img2.png>){#fig-1-36 width=92%}

    The message asks us to press Enter to display the software license agreements. Press the Enter key on the keyboard; the agreement is displayed as follows:

    []{#p23}

    ![Figure 1-37 License agreement text](<RK_7020_Linux.assets/p23_img1.png>){#fig-1-37 width=84%}

    You can read the text if you are interested; we will not go through it here. Press the Q key to exit. Back at the previous screen, a prompt appears asking whether we accept the Xilinx End User License Agreement.

    ![Figure 1-38 Xilinx End User License Agreement](<RK_7020_Linux.assets/p23_img2.png>){#fig-1-38 width=92%}

    There is obviously no choice here: you must accept, otherwise the installation cannot continue. Type y and press Enter to accept. Besides the Xilinx End User License Agreement there is one more agreement to accept, displayed next in the terminal; again, type Y and press Enter to accept it.

    ![Figure 1-39 Third Party End User License Agreement](<RK_7020_Linux.assets/p23_img3.png>){#fig-1-39 width=92%}

    Once all agreements are accepted, the PetaLinux installer continues until installation is complete. Then go to the installation directory; its contents are shown in the figure below:

    []{#p24}

    ![Figure 1-40 Contents of the PetaLinux installation directory](<RK_7020_Linux.assets/p24_img1.png>){#fig-1-40 width=92%}

7.  Before using the PetaLinux tools, you need to run the settings.sh script in the PetaLinux installation directory to set up the PetaLinux working environment. The settings.sh script is for bash; there is also settings.csh for the C shell, as shown in the figure below:

    ![Figure 1-41 The settings.sh script file](<RK_7020_Linux.assets/p24_img2.png>){#fig-1-41 width=92%}

8.  bash is normally the default login shell, so source the settings.sh script to configure the runtime environment that PetaLinux needs. The command is as follows (sic: the original text has `setting.sh`; the screenshot shows `settings.sh`):

    Command:

    ```bash
    source settings.sh
    ```

    Note that this command takes effect only in the current terminal; this step must be repeated whenever a new terminal is opened. The result is shown in the figure below:

    ![Figure 1-42 Running the settings.sh script](<RK_7020_Linux.assets/p24_img3.png>){#fig-1-42 width=92%}

    Next, verify that the working environment has been set. Enter the following command in the terminal (sic: the original text repeats `source setting.sh` here; the command is taken from the screenshot):

    Command:

    ```bash
    echo $PETALINUX
    ```

    ![Figure 1-43 Displaying the PETALINUX variable](<RK_7020_Linux.assets/p24_img4.png>){#fig-1-43 width=92%}

    The PetaLinux installation directory is displayed, which shows that the working environment has been set. The PetaLinux tools can now be used.

    The environment variables must be set every time a terminal is opened to use PetaLinux. For convenience, define an alias for the command that sets them. This is very simple; enter the following command in the terminal:

    []{#p25}

    Command:

    ```bash
    echo "alias sptl='source $PETALINUX/settings.sh'" >> ~/.bashrc
    ```

    From now on, after opening a terminal, just enter sptl to set the PetaLinux environment variables, without typing the long path. To remember it, think of sptl as "Source PetaLinux" environment variables. A reminder: when using Linux, make good use of aliases, but do not overuse them.

With the steps above, the PetaLinux environment is basically configured, and PetaLinux can be used for embedded development.

## 1.4 Installing the NFS Service Software {#ch1-s4}

NFS (Network File System) is a technology developed by Sun and introduced in 1984. It allows different machines running different operating systems to share files with each other over a network. NFS was designed from the start for use between different systems, so its communication protocol is independent of the host and operating system.

NFS consists of a server and clients. To use remote files, the mount command is all that is needed to mount the file system of the remote NFS server under the local file system; working with remote files is then no different from working with local files. The files or directories shared by the NFS server are recorded in the /etc/exports file.

NFS is used frequently in embedded Linux development. The target system usually acts as the NFS client and the Linux host as the NFS server. On the target system, the NFS shared directory of the server is mounted locally, so files on the server can be run directly. NFS is very useful for debugging system driver modules and applications. Linux also supports an NFS root file system and can boot directly from a remote NFS root, which is also very useful for tailoring and integrating embedded Linux root file systems.

1.  Install the NFS server with the following command:

    Command:

    ```bash
    sudo apt-get install nfs-kernel-server
    ```

    ![Figure 1-44 Installing the NFS server in the terminal](<RK_7020_Linux.assets/p25_img1.jpg>){#fig-1-44 width=81%}

2.  []{#p26}Create a work directory as an NFS working directory. Cross-compiled programs can later be placed in this directory, and the development board can easily access the files shared in it.

    ![Figure 1-45 Creating an NFS server working directory](<RK_7020_Linux.assets/p26_img1.png>){#fig-1-45 width=92%}

3.  Use the following command to edit the /etc/exports file and configure the NFS service path.

    Command:

    ```bash
    sudo gedit /etc/exports
    ```

    ![Figure 1-46 Editing the /etc/exports file](<RK_7020_Linux.assets/p26_img2.jpg>){#fig-1-46 width=80%}

4.  Add the following line at the end of the opened file to configure the /home/riguke/work directory as an NFS working directory (sic: the original text omits the space before `*`; the screenshot shows it, and it is required):

    ```text
    /home/riguke/work *(rw,sync,no_root_squash,no_subtree_check)
    ```

    ![Figure 1-47 Configuring the work directory as the NFS working directory](<RK_7020_Linux.assets/p26_img3.png>){#fig-1-47 width=92%}

    /home/riguke/work is the NFS directory just created, that is, the output of the pwd command. The \* means that access is allowed from all network segments, rw grants read and write permission, sync means that files are written to storage synchronously, and no\_root\_squash sets the permissions of NFS client users of the shared directory: if the client uses the root user, the client has root permissions for that shared directory.

5.  Run the following command to restart the rpcbind service. NFS is an RPC program; before it is used, its ports must be mapped, which is done through rpcbind.

    Command:

    ```bash
    sudo /etc/init.d/rpcbind restart
    ```

    ![Figure 1-48 Restarting the rpcbind service](<RK_7020_Linux.assets/p26_img4.jpg>){#fig-1-48 width=82%}

6.  []{#p27}Run the following command to restart the NFS service:

    Command:

    ```bash
    sudo /etc/init.d/nfs-kernel-server restart
    ```

    ![Figure 1-49 Restarting the NFS service](<RK_7020_Linux.assets/p27_img1.jpg>){#fig-1-49 width=82%}

7.  Check the directories exported by the NFS server:

    Command:

    ```bash
    showmount -e
    ```

    ![Figure 1-50 Checking the directories exported by the NFS server](<RK_7020_Linux.assets/p27_img2.jpg>){#fig-1-50 width=80%}

8.  Mount NFS with the following command, which mounts the NFS working path at /mnt on the local machine:

    Command:

    ```bash
    sudo mount -t nfs 127.0.0.1:/home/riguke/work /mnt
    ```

    ![Figure 1-51 Mounting the NFS working path at /mnt on the local machine](<RK_7020_Linux.assets/p27_img3.jpg>){#fig-1-51 width=79%}

9.  Go to /mnt and create a test directory to check the setup. The test folder also appears in the /home/work directory (sic: /home/riguke/work).

    Command:

    ```bash
    cd /mnt
    mkdir test
    ```

    ![Figure 1-52 Testing the NFS server](<RK_7020_Linux.assets/p27_img4.jpg>){#fig-1-52 width=92%}

[]{#p28}

# Chapter 2. PetaLinux Design Flow {#ch2}

The PetaLinux tools provide everything needed to customize, build and deploy embedded Linux solutions on Xilinx processing systems. The solution is designed to increase design productivity and works with the Xilinx hardware design tools to simplify the development of Linux systems for the Zynq SoC. This chapter takes the customization of a Linux system with PetaLinux as an example, walks through the PetaLinux design flow in practice, and shows how PetaLinux simplifies Linux system development.

## 2.1 Overview of the Zynq-7000 Embedded Software Stack {#ch2-s1}

To build and run Linux on the Zynq-7000 SoC, you first need a basic understanding of its embedded software stack, shown in [Figure 2-1](#fig-2-1):

![Figure 2-1 Zynq-7000 embedded software stack](<RK_7020_Linux.assets/p28_img1.png>){#fig-2-1 width=33%}

Booting the processor system is a two-stage process. The first stage is an internal BootROM, which stores the stage-0 boot code. The BootROM executes on CPU 0, while CPU 1 executes the wait for event (WFE) instruction. The BootROM also configures the necessary peripherals so that it can start fetching the first stage boot loader (FSBL) boot code from one of the boot devices. The programmable logic (PL) is not configured by the BootROM. The second stage is the FSBL boot code. It is usually stored in flash memory or on an SD card, or it can be downloaded through JTAG. The BootROM code copies the FSBL boot code from the selected non-volatile memory to the on-chip memory (OCM). The size of the FSBL loaded into the OCM is limited to 192 KB. Once the FSBL starts executing, the full 256 KB is available. There is also an optional second stage boot loader, which is designed by the user. A common second stage boot loader is U-Boot.

### FSBL {.unnumbered .unlisted}

The first stage boot loader (FSBL) of the Zynq-7000 configures the FPGA with the hardware bitstream (if one exists) and loads the operating system (OS) image or the second stage boot loader image from non-volatile memory (NAND/SD/eMMC/QSPI) into memory (DDR/OCM). It supports multiple partitions, and each partition can be a code image, a bitstream or generic data. If required, each of these partitions can be authenticated and/or decrypted.

### U-Boot {.unnumbered .unlisted}

U-Boot, short for Universal Boot Loader, is an open-source primary boot loader used in embedded devices to boot the device's operating system kernel, and it is frequently used in the Linux community. Xilinx uses U-Boot as the second stage boot loader in Zynq-7000 devices.

[]{#p29}

### Linux {.unnumbered .unlisted}

Linux, in full GNU/Linux, is a free-to-use and freely distributed UNIX-like operating system, and it is the focus of this development guide.

That was a brief introduction to the Zynq-7000 embedded software stack. If it was not entirely clear, do not worry; here is a short summary. After the Zynq-7000 is powered on, the BootROM first performs the initial startup of the Zynq device, then loads the FSBL into the OCM and starts it. Once running, the FSBL loads U-Boot into the DDR and starts U-Boot. Once running, U-Boot loads the Linux system image into the DDR and starts Linux. At this point the startup of the whole Linux system is complete.

This, then, is the software stack that has to be built in order to run a Linux system on the Zynq-7000. Building all of it by hand, piece by piece, would be an enormous amount of work. Fortunately, Xilinx provides the PetaLinux development tools, which make it quick and easy to build this software stack and so speed up the use and development of Linux.

## 2.2 Overview of the PetaLinux Tools Design Flow {#ch2-s2}

The PetaLinux tools generally follow a sequential design flow model, as shown in the following table:

| Design Flow Step | Tool/Workflow |
|:-------------------------------------|:---------------------------------------------|
| Hardware Platform Creation | Vivado |
| Create PetaLinux Project | `petalinux-create -t project` |
| Initialize PetaLinux Project | `petalinux-config --get-hw-description` |
| Configure System-Level Options | `petalinux-config` |
| Create User Components | `petalinux-create -t COMPONENT` |
| Configure the Linux Kernel | `petalinux-config -c kernel` |
| Configure the Root Filesystem | `petalinux-config -c rootfs` |
| Build the System | `petalinux-build` |
| Package for Deploying the System | `petalinux-package` |
| Boot the System for Testing | `petalinux-boot` |

: Table 2-1 PetaLinux design flow

As the table shows, once the hardware platform has been built in Vivado, a Linux system can be customized with just a few commands, which is extremely convenient.

Note that you do not have to go through every step of this flow in order each time; perform only the steps your use case requires. The usual design flow is as follows:

1.  Create the hardware platform in Vivado and obtain the xsa file;

2.  Run `source <petalinux installation path>/settings.sh` to set up the PetaLinux working environment;

3.  Create a PetaLinux project with `petalinux-create -t project`;

4.  Use `petalinux-config --get-hw-description` to import the xsa file into the PetaLinux project and configure the project;

5.  Use `petalinux-config -c kernel` to configure the Linux kernel;

6.  Use `petalinux-config -c rootfs` to configure the Linux root file system;

7.  Configure the device tree files;

8.  Use `petalinux-build` to build the whole project;

9.  Use `petalinux-package --boot` to create the BOOT.BIN boot file;

10. Prepare an SD boot card and deploy BOOT.BIN, image.ub and the root file system to it;

11. Insert the SD card into the development board and set the boot mode of the board to SD card boot;

12. []{#p30}Connect the serial cable to the development board and power it on; the boot messages are printed in the serial terminal on the host PC; log in to the Linux system.

## 2.3 Customizing a Linux System with PetaLinux {#ch2-s3}

We now take the customization of a Linux system as an example to practise the PetaLinux design flow and see how convenient PetaLinux makes Linux system development.

In *RK\_7020\_Vitis* we created many Vivado projects, so you should already be very familiar with creating them. To save time, we use one common configuration here, with Uart, QSPI, USB, Ethernet and SD Card enabled on the ZYNQ7020, and get to know PetaLinux through these basic peripherals. The enabled ZYNQ 7020 peripherals are shown in [Figure 2-2](#fig-2-2):

![Figure 2-2 Peripherals enabled on the ZYNQ 7020](<RK_7020_Linux.assets/p30_img1.png>){#fig-2-2 width=92%}

The Vivado project used to configure the PetaLinux project is the same as the one in the Vitis tutorial. A TCL file is provided so that the peripherals can be configured quickly.

After creating the project, export the XSA file, which is used to create the PetaLinux project. Note that this project contains only PS-side peripherals, so do not select "include bitstream" in the export options.

The exported files are shown in the figure below:

![Figure 2-3 Vivado project directory](<RK_7020_Linux.assets/p30_img2.png>){#fig-2-3 width=92%}

This directory contains a file named design\_1\_wrapper.xsa. It holds the hardware platform information of the Vivado project, and PetaLinux uses this information to configure the FSBL, U-Boot, the kernel and so on.

Copy this file to the Ubuntu system. For example, the author created a directory named petalinux\_prj in the user's home directory in Ubuntu, and inside it a directory 01\_petalinux\_base/hardware to hold the design\_1\_wrapper.xsa file. Copy design\_1\_wrapper.xsa to the 01\_petalinux\_base/hardware directory, as shown in [Figure 2-4](#fig-2-4):

[]{#p31}

![Figure 2-4 Copying the xsa file to the 01\_petalinux\_base/hardware directory](<RK_7020_Linux.assets/p31_img1.png>){#fig-2-4 width=92%}

With the XSA file copied to Ubuntu, we can go on to create the PetaLinux project:

1.  **Create the PetaLinux project**

    Go to the 01\_petalinux\_base folder and enter the following command in the terminal:

    Command:

    ```bash
    petalinux-create -t project --template zynq -n petalinux
    ```

    ![Figure 2-5 Creating the PetaLinux project in the terminal](<RK_7020_Linux.assets/p31_img2.png>){#fig-2-5 width=92%}

    ![Figure 2-6 Project created](<RK_7020_Linux.assets/p31_img3.png>){#fig-2-6 width=77%}

2.  The first configuration of a PetaLinux project imports the xsa file into the project. The PetaLinux tools parse the xsa file and open a configuration window. Enter the following command in the terminal to configure the PetaLinux project:

    []{#p32}

    Command:

    ```bash
    petalinux-config --get-hw-description ../hardware/
    ```

    That is, enter the petalinux project folder and configure the PetaLinux project. The folder after the `petalinux-config --get-hw-description` command is the location in the Ubuntu system to which we copied design\_1\_wrapper.xsa. If the Vivado project is modified later and the xsa file is regenerated, you can run `petalinux-config --get-hw-description <location of the xsa file>` again to reconfigure the PetaLinux project.

    The result is shown in [Figure 2-7](#fig-2-7):

    ![Figure 2-7 PetaLinux project configuration window](<RK_7020_Linux.assets/p32_img1.png>){#fig-2-7 width=83%}

    Note that this window cannot be operated with the mouse, only with the keyboard. The English text at the top of the screen is a brief set of instructions. It is used as follows:

    Use the "↑" and "↓" keys to select the menu to configure and press "Enter" to open the submenu. The first letter of each menu item, highlighted in blue, is its hotkey; pressing the key for the highlighted letter quickly selects that menu item. With an item selected, press "Y" to write the corresponding option to the configuration file; the mark in front of the item changes to `< * >`. Press "N" to leave the corresponding code out of the build. Press "M" to build the corresponding code as a module; the mark in front of the item changes to `< M >`. Press "Esc" twice to exit, i.e. to return to the previous level. Press "?" to view the help for the menu. Press "/" to open the search box, where you can enter the text to search for.

3.  First move to "Linux Components Selection" with the down arrow key, then press "Enter" to open the submenu. Its contents are shown in [Figure 2-8](#fig-2-8):

    []{#p33}

    ![Figure 2-8 Linux Components Selection submenu](<RK_7020_Linux.assets/p33_img1.jpg>){#fig-2-8 width=66%}

    In the figure above, the "\*" in brackets means that the option is enabled. The second and third items (sic: the first and second items in the figure) mean that the fsbl.elf file used in the program persistence experiment of the Vitis tutorial is generated automatically and that ps\_init is updated automatically. The two options below them configure the sources of u-boot and linux-kernel.

    Note that with the default links the files are downloaded from GitHub. If your network connection is not very good, it is recommended to download the packages to the local machine; the procedure is described in the [next section](#ch2-s4).

4.  In the configuration screen, use the up and down arrow keys to move the blue bar to "Auto Config Settings" and press Enter to open it. The "Auto Config Settings" menu mainly selects whether automatic device tree configuration is enabled. We use the default configuration here, nothing needs to be changed, so we will not go into it. The configuration is shown in [Figure 2-9](#fig-2-9):

    ![Figure 2-9 Auto Config Settings submenu](<RK_7020_Linux.assets/p33_img2.png>){#fig-2-9 width=61%}

5.  []{#p34}The contents of the "Subsystem AUTO Hardware Settings" submenu are shown in [Figure 2-10](#fig-2-10):

    ![Figure 2-10 Subsystem AUTO Hardware Settings submenu](<RK_7020_Linux.assets/p34_img1.jpg>){#fig-2-10 width=75%}

    If you open the peripheral submenus in this screen, you will find that default settings are already in place. They are configured automatically from the information in the xsa file, so there is basically no need to configure anything by hand.

    ![Figure 2-11 Configuring the serial port](<RK_7020_Linux.assets/p34_img2.jpg>){#fig-2-11 width=64%}

6.  Return to the main screen (press "Esc" twice). "DTG Settings", the FSBL configuration menu "FSBL Configuration", the FPGA manager menu "FPGA Manager", the u-boot configuration menu "u-boot Configuration" and the Linux configuration menu "Linux Configuration" can generally be left at their defaults.

7.  []{#p35}Open the "Image Packaging Configuration" submenu, shown in [Figure 2-12](#fig-2-12):

    ![Figure 2-12 Image Packaging Configuration submenu](<RK_7020_Linux.assets/p35_img1.jpg>){#fig-2-12 width=77%}

    The first option sets the type of the root file system. The default is INITRD, which is generally fine. To run an Ubuntu or Debian root file system, it must be set to EXT4(SD/eMMC/SATA/USB); to boot with an NFS mount, it must be set to NFS.

    Note: with an INITRD root file system, the Linux system is brand new and unmodified after every restart. In other words, all changes made after booting are lost when the power is turned off, and the next boot again uses the original, unmodified root file system. Selecting "EXT4" lets you place the root file system in an ext4 partition of the SD card or eMMC, so that changes made after booting are not lost at power-off. How to place the root file system in an ext4 partition of the SD card is explained later. In this chapter we start with the simpler INITRD type.

    This screen also has the "Copy final images to tftpboot" option. If a folder named tftpboot is created in the root directory of Ubuntu, the relevant files are copied to the /tftpboot directory automatically after the project generates the images.

    Back in the main screen, "Firmware Version Configuration" can be used to change the host name and product name of the customized Linux system. By default they are the same as the name of the PetaLinux project and can be changed if necessary. "Yocto Settings" contains the Yocto-related settings; they are not covered here and can generally be left at their defaults.

    Press the right arrow key to move to "Save" at the bottom and press "Enter" to open the screen for saving the configuration file, shown in [Figure 2-13](#fig-2-13):

    []{#p36}

    ![Figure 2-13 Saving the configuration file](<RK_7020_Linux.assets/p36_img1.jpg>){#fig-2-13 width=73%}

    Press "Enter" again to confirm and return directly to the main screen. The configuration changes are now complete. Finally, press "Esc" twice to exit the configuration window; the PetaLinux tools start configuring the project automatically.

8.  This step may take a few minutes, because PetaLinux parses the xsa file according to `Auto Config Settings --->` and `Subsystem AUTO Hardware Settings --->` to obtain the hardware information needed to update the device tree, the U-Boot configuration files and the kernel configuration files. After a while the configuration of the PetaLinux project is complete, as shown in [Figure 2-14](#fig-2-14):

    ![Figure 2-14 PetaLinux project configuration complete](<RK_7020_Linux.assets/p36_img2.jpg>){#fig-2-14 width=75%}

    Note: the command used for the first configuration is not the one shown in [Figure 2-14](#fig-2-14). The command in the figure is for a project that has already been configured; use it to enter the PetaLinux configuration again.

[]{#p37}

## 2.4 Setting Up Offline Builds {#ch2-s4}

By default, PetaLinux needs a network connection to download some resources when building a project. If the connection is poor, the build can be very slow or even fail. To solve this problem, you can download two offline resource packages in advance and then set up PetaLinux for offline builds.

The two packages are located in the supplied materials under "RK-ZYNQ7020-F Development Board Cloud Drive Materials → 7. Development Software → Petalinux". The offline build packages can also be obtained from the Xilinx website: on the [Downloads](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/archive.html) page, download the two files marked with red boxes in [Figure 2-15](#fig-2-15). Be sure to download the files that match your PetaLinux version. We use PetaLinux 2023.1, so find and download these two files under the 2023.1 tab.

![Figure 2-15 Downloading the offline resource packages from the official website](<RK_7020_Linux.assets/p37_img1.png>){#fig-2-15 width=91%}

1.  Copy the resource packages to Linux and extract them. Here they are extracted to /home/riguke/off\_bag, as shown in [Figure 2-16](#fig-2-16):

    ![Figure 2-16 Extracting the official offline packages](<RK_7020_Linux.assets/p37_img2.jpg>){#fig-2-16 width=87%}

2.  Open a terminal in the PetaLinux project and enter the command:

    Command:

    ```bash
    petalinux-config
    ```

    []{#p38}

    The following configuration screen opens:

    ![Figure 2-17 Entering petalinux-config](<RK_7020_Linux.assets/p38_img1.jpg>){#fig-2-17 width=79%}

3.  Select `Yocto Settings --->` at the bottom.

    ![Figure 2-18 Selecting Yocto Settings](<RK_7020_Linux.assets/p38_img2.png>){#fig-2-18 width=77%}

4.  []{#p39}In the `Yocto Settings --->` screen, deselect "Enable Network sstate feeds" and select "Enable BB NO NETWORK", so that the settings look as in [Figure 2-19](#fig-2-19):

    ![Figure 2-19 Settings changed to build without the network](<RK_7020_Linux.assets/p39_img1.png>){#fig-2-19 width=73%}

5.  Set the path of the "sstate\_arm" package: select `Local sstate feeds settings --->`.

    ![Figure 2-20 Setting the path of the "sstate\_arm" package](<RK_7020_Linux.assets/p39_img2.jpg>){#fig-2-20 width=73%}

    []{#p40}

    In the next screen, simply press Enter.

    ![Figure 2-21 Selecting the location of the sstate package](<RK_7020_Linux.assets/p40_img1.jpg>){#fig-2-21 width=78%}

    Then, in the pop-up window, enter the path of the extracted "arm" package. Note: the first part of the path, **/home/riguke/off\_bag/** (shown in red in the original), is the path on our own computer and must match your environment.

    The path to enter is:

    ```text
    /home/riguke/off_bag/sstate_arm_2023.1_05010539/arm
    ```

    When the path is set, press Enter to select `< Ok >`.

    ![Figure 2-22 Entering the location of the sstate package](<RK_7020_Linux.assets/p40_img2.png>){#fig-2-22 width=80%}

    The contents of this path are shown in the figure below:

    []{#p41}

    ![Figure 2-23 Contents of the sstate package](<RK_7020_Linux.assets/p41_img1.jpg>){#fig-2-23 width=92%}

6.  Set the path of the "downloads" package: first select `< Exit >` to return to the screen shown in the figure below, then select `Add pre-mirror url --->`.

    ![Figure 2-24 Selecting the location of the downloads files](<RK_7020_Linux.assets/p41_img2.jpg>){#fig-2-24 width=78%}

    Change the existing path in this option to:

    ```text
    file:///home/riguke/off_bag/downloads_2023.1_05010539//downloads
    ```

    []{#p42}

    Pay attention to the path and its format, then select `< Ok >`. (sic: the screenshot shows the path ending in "downloadsa"; the correct ending is "downloads")

    ![Figure 2-25 Entering the location of the downloads offline package](<RK_7020_Linux.assets/p42_img1.jpg>){#fig-2-25 width=80%}

    The contents of this path are shown in [Figure 2-26](#fig-2-26):

    ![Figure 2-26 Contents of the downloads offline package](<RK_7020_Linux.assets/p42_img2.png>){#fig-2-26 width=92%}

7.  []{#p43}Select `< Save >`, then select `< Exit >` to leave the configuration screen.

    ![Figure 2-27 Local offline packages configured successfully](<RK_7020_Linux.assets/p43_img1.jpg>){#fig-2-27 width=80%}

## 2.5 Setting Up Local Kernel and U-Boot Source Code {#ch2-s5}

The sources of U-Boot and the Linux kernel can be configured under Linux Components Selection; press Enter to open the next selection screen. By default, U-Boot and the Linux kernel are downloaded from GitHub, which requires the Linux host to be connected to the Internet. For this experiment the corresponding kernel has been downloaded to the local machine. Xilinx provides ported versions of the kernel source code and the U-Boot source code, which can be downloaded from the Xilinx GitHub page: [GitHub - Xilinx/linux-xlnx: The official Linux kernel from Xilinx](https://github.com/Xilinx/linux-xlnx). The supplied materials contain a modified kernel source code, and **the later chapters of this Linux tutorial all require the kernel source code from our materials.**

If you need to modify the kernel or U-Boot source code, you can set the project to use local kernel and U-Boot source code.

Note: (1) always use the version that matches your PetaLinux version; (2) if several PetaLinux projects need to use local source code, each project needs its own separate copy of the kernel and U-Boot source code; otherwise, modifying the source code in one PetaLinux project affects the others.

![Figure 2-28 Linux kernel source code on GitHub](<RK_7020_Linux.assets/p43_img2.png>){#fig-2-28 width=90%}

[]{#p44}

![Figure 2-29 U-Boot source code on GitHub](<RK_7020_Linux.assets/p44_img1.png>){#fig-2-29 width=92%}

The resource package we provide also contains the Xilinx kernel source code and U-Boot source code, which can be used directly.

1.  Copy the kernel source code and the U-Boot source code to the virtual machine and extract them. Here they are extracted to /home/riguke/off\_bag, as shown in [Figure 2-30](#fig-2-30):

    ![Figure 2-30 Linux kernel and U-Boot source code](<RK_7020_Linux.assets/p44_img2.jpg>){#fig-2-30 width=92%}

2.  Open a terminal in the PetaLinux project and enter the command:

    Command:

    ```bash
    petalinux-config
    ```

    The following configuration screen opens:

    ![Figure 2-31 Entering the PetaLinux configuration](<RK_7020_Linux.assets/p44_img3.png>){#fig-2-31 width=74%}

3.  []{#p45}Set the path of the kernel source code: select `Linux Components Selection --->`.

    ![Figure 2-32 Selecting `Linux Components Selection --->`](<RK_7020_Linux.assets/p45_img1.jpg>){#fig-2-32 width=81%}

    Then select `linux-kernel (linux-xlnx) --->`.

    ![Figure 2-33 Selecting `linux-kernel (linux-xlnx) --->`](<RK_7020_Linux.assets/p45_img2.jpg>){#fig-2-33 width=79%}

    In the next screen, select `( ) ext-local-src` at the bottom.

    []{#p46}

    ![Figure 2-34 Selecting `( ) ext-local-src`](<RK_7020_Linux.assets/p46_img1.jpg>){#fig-2-34 width=81%}

    An additional line then appears at the bottom of the previous screen. Press Enter to select it.

    ![Figure 2-35 Selecting the Linux kernel path](<RK_7020_Linux.assets/p46_img2.png>){#fig-2-35 width=79%}

    The kernel source path can now be set. Select the `External linux-kernel local source path` option (sic: the option name is missing in the original) and enter the kernel source path:

    ```text
    /home/riguke/off_bag/linux-xlnx-xlnx_rebase_v6.1_LTS_2023.1
    ```

    ![Figure 2-36 Selecting the first path](<RK_7020_Linux.assets/p46_img3.jpg>){#fig-2-36 width=79%}

    []{#p47}

    ![Figure 2-37 Entering the Linux kernel path](<RK_7020_Linux.assets/p47_img1.jpg>){#fig-2-37 width=80%}

    Then select Ok.

    ![Figure 2-38 Confirming the Linux kernel path](<RK_7020_Linux.assets/p47_img2.jpg>){#fig-2-38 width=80%}

    Then select `< Save >` to save the settings. (If you do not need to use the U-Boot source code, select `< Exit >` to leave the configuration screen.)

4.  Set the path of the U-Boot source code: continuing from the previous steps, select `< Exit >` to return to the screen shown in the figure below and select `u-boot (u-boot-xlnx) --->`.

    []{#p48}

    ![Figure 2-39 Selecting the u-boot path](<RK_7020_Linux.assets/p48_img1.jpg>){#fig-2-39 width=79%}

    Select `( ) ext-local-src`.

    ![Figure 2-40 Changing the u-boot path](<RK_7020_Linux.assets/p48_img2.jpg>){#fig-2-40 width=82%}

    Then select the additional line `External u-boot local source settings --->`.

    ![Figure 2-41 Additional line for the u-boot path](<RK_7020_Linux.assets/p48_img3.jpg>){#fig-2-41 width=75%}

    Select `() External u-boot local source path` and set the U-Boot source path (sic: the original text prints "/home riguke"; corrected here according to [Figure 2-42](#fig-2-42)):

    ```text
    /home/riguke/off_bag/u-boot-xlnx-xlnx_rebase_v2023.01_2023.1
    ```

    []{#p49}

    ![Figure 2-42 Entering the u-boot path](<RK_7020_Linux.assets/p49_img1.jpg>){#fig-2-42 width=70%}

    ![Figure 2-43 Confirming the entered path](<RK_7020_Linux.assets/p49_img2.jpg>){#fig-2-43 width=72%}

    Then select `< Save >` followed by `< Exit >` to leave the configuration screen.

    ![Figure 2-44 Paths configured successfully](<RK_7020_Linux.assets/p49_img3.png>){#fig-2-44 width=57%}

[]{#p50}

## 2.6 Modifying the Device Tree and Building the PetaLinux Project {#ch2-s6}

We will not introduce the concept of the device tree here. The concept originates from the Linux kernel, although it is now used in U-Boot as well. If you need to configure the device tree, you can edit the following file in the current PetaLinux project directory:

```text
project-spec/meta-user/recipes-bsp/device-tree/files/system-user.dtsi
```

![Figure 2-45 Device tree file](<RK_7020_Linux.assets/p50_img1.jpg>){#fig-2-45 width=92%}

1.  In the folder path in the figure above, "Home/peta\_prj\_linuxPsBase" is the path we created with the mkdir command; the path from "petalinux" onwards and the files in it were generated by the petalinux-create command. The directory `project-spec/meta-user/recipes-bsp/device-tree/files` in the PetaLinux project holds the custom device tree files that PetaLinux generated for us. We can edit these two device tree files to suit our needs, either both of them or just one. In this tutorial we choose to edit system-user.dtsi. Double-click the file to open it and change it to the following:

    ```dts
    /include/ "system-conf.dtsi"
    / {
    };

    &sdhci0 {
          u-boot,dm-pre-reloc;
          status = "okay";
    };
    ```

    ![Figure 2-46 Writing the device tree](<RK_7020_Linux.assets/p50_img2.png>){#fig-2-46 width=92%}

2.  Enter the following command to build the PetaLinux project:

    Command:

    ```bash
    petalinux-build
    ```

    Note: if offline builds have not been set up, the Ubuntu system must have a network connection for this step, because PetaLinux needs to download some source code from GitHub. The start of the build is shown in [Figure 2-47](#fig-2-47):

    []{#p51}

    ![Figure 2-47 Starting the PetaLinux project build](<RK_7020_Linux.assets/p51_img1.jpg>){#fig-2-47 width=76%}

    When the build is complete, the terminal looks as shown in [Figure 2-48](#fig-2-48):

    ![Figure 2-48 PetaLinux project built successfully](<RK_7020_Linux.assets/p51_img2.jpg>){#fig-2-48 width=75%}

[]{#p52}

## 2.7 Generating the BOOT File {#ch2-s7}

PetaLinux provides the petalinux-package command to package a PetaLinux project into a format suitable for deployment. The `petalinux-package --boot` command generates a bootable image that can be used directly with Zynq family devices (including Zynq-7000 and Zynq UltraScale+ MPSoC) or with MicroBlaze-based FPGA designs. For Zynq family devices, the bootable format is BOOT.BIN, which can be booted from an SD card. For MicroBlaze-based designs, the default format is an MCS PROM file, suitable for programming with Vivado or another PROM programmer.

The ZYNQ boot file BOOT.BIN generally contains the FSBL file, the bitstream file and the U-Boot file.

1.  Open a terminal and use the following command to go to the output directory of the PetaLinux build above (sic: the original prints "peatlinux" in this path; corrected here according to the screenshots):

    Command:

    ```bash
    cd petalinux_prj/01_ZYNQ7020_Petalinux/petalinux/images/linux/
    ```

    ![Figure 2-49 Entering the output directory of the PetaLinux build](<RK_7020_Linux.assets/p52_img1.jpg>){#fig-2-49 width=81%}

2.  Use the `petalinux-package --boot` command to package the BOOT.bin file. The `--u-boot` parameter includes all u-boot dependencies in BOOT.bin. `--fpga` includes the bit file in BOOT.bin (**note: if your xsa file does not contain a bitstream, do not add this parameter**). `--fsbl` includes the fsbl file in BOOT.bin. `--force` forces generation and overwrites a previously generated BOOT.BIN. **Note that the parameters in this command all start with two hyphens.**

    ![Figure 2-50 Packaging failed because there is no FPGA bit file](<RK_7020_Linux.assets/p52_img2.jpg>){#fig-2-50 width=81%}

    []{#p53}

    ![Figure 2-51 Packaging successful](<RK_7020_Linux.assets/p53_img1.jpg>){#fig-2-51 width=77%}

3.  Go to the output directory of the PetaLinux project build. You can see the three files in the red boxes: BOOT.bin is the file we have just generated, and the other two were generated by the `petalinux-build` command.

    ![Figure 2-52 Generated Linux images](<RK_7020_Linux.assets/p53_img2.png>){#fig-2-52 width=92%}

[]{#p54}

## 2.8 Running Linux {#ch2-s8}

1.  Format the SD card as FAT32.

    ![Figure 2-53 Formatting the SD card](<RK_7020_Linux.assets/p54_img1.png>){#fig-2-53 width=50%}

2.  Copy the three files obtained earlier, BOOT.bin, boot.scr and image.ub, to the SD card formatted in the previous step, then eject the SD card.

    ![Figure 2-54 Copying the files to the SD card](<RK_7020_Linux.assets/p54_img2.jpg>){#fig-2-54 width=92%}

3.  Insert the SD card into the board and set the board to boot from the SD card.

    []{#p55}

    ![Figure 2-55 Setting the ZYNQ 7020 to boot from the SD card](<RK_7020_Linux.assets/p55_img1.jpg>){#fig-2-55 width=77%}

4.  Connect the serial cable to the "PS\_UART" port of the development board, open a serial terminal tool and power on the board. The serial port displays the following:

    ![Figure 2-56 PetaLinux booting on the ZYNQ7020](<RK_7020_Linux.assets/p55_img2.png>){#fig-2-56 width=92%}

5.  In the serial terminal tool, enter the user name root and the password root to log in to the Linux system on the board. (The root file system created by PetaLinux is of the RAM type by default, so it cannot save files or settings; after a restart it returns to its initial state.)

    PetaLinux 2023.1 requires you to define your own user name and password, which you can set as you prefer. For convenience, both the user name and the password are set to root here.

    []{#p56}

    ![Figure 2-57 Logged in to the ZYNQ Linux system](<RK_7020_Linux.assets/p56_img1.png>){#fig-2-57 width=84%}

Because only the SD card was added to the device tree, there is no directly visible effect; this only shows that we have entered the Linux system. That does not matter, as we will continue to learn how to use PetaLinux in what follows.

## 2.9 Summary of the PetaLinux Workflow {#ch2-s9}

### PetaLinux working environment {.unnumbered .unlisted}

- Install the PetaLinux software

- "/bin/sh" must be bash; the system default may be dash, in which case it must be changed

- A PetaLinux project cannot be created in a **shared folder**

- Before using PetaLinux commands, set the PetaLinux environment variables: `source <path-to-installed-PetaLinux>/settings.sh`

### Create a PetaLinux project {.unnumbered .unlisted}

- `petalinux-create --type project --template <CPU_TYPE> --name <PROJECT_NAME>`

- `<CPU_TYPE>` can be zynqMP, zynq or microblaze

- `<PROJECT_NAME>` is the project name

### Import the hardware information {.unnumbered .unlisted}

1.  Open a terminal in the PetaLinux project directory

2.  Use `petalinux-config --get-hw-description <HARDWARE>`, where `<HARDWARE>` is the directory containing the xsa file

### Configure the PetaLinux project {.unnumbered .unlisted}

`petalinux-config` configures the whole PetaLinux project. To configure U-Boot, the kernel, the rootfs and so on, use the following commands respectively:

- `petalinux-config -c u-boot`

- `petalinux-config -c kernel`

- `petalinux-config -c rootfs`

### Build the PetaLinux project {.unnumbered .unlisted}

`petalinux-build`

### Modify the PetaLinux configuration manually (these configuration files can be copied directly to other projects) {.unnumbered .unlisted}

- The directory `<plnx-proj-root>/project-spec/meta-user` holds the various files that can be configured manually

- The file `<plnx-proj-root>/project-spec/meta-user/recipes-bsp/u-boot/files/platform-top.h` is used to modify the u-boot configuration

[]{#p57}

- The files "system-user.dtsi" and "pl-custom.dtsi" in `<plnx-proj-root>/project-spec/meta-user/recipes-bsp/device-tree/files/` are used to customize the device tree

- The path `<plnx-proj-root>/project-spec/meta-user/recipes-kernel/linux/linux-xlnx/` holds the kernel configuration

- The path `<plnx-proj-root>/project-spec/meta-user/project-spec/meta-user/recipes-apps/` holds the apps (sic: "project-spec/meta-user" is repeated in the original)

### Clean PetaLinux {.unnumbered .unlisted}

If the PetaLinux build runs into problems, especially if it fails or keeps hanging after some settings have been changed, try the command `petalinux-build -x mrproper -f` to clean the previous build results.

## 2.10 Creating and Using BSP Packages {#ch2-s10}

With PetaLinux BSP packages we can quickly and easily provide our verified PetaLinux projects to others, or use PetaLinux projects verified by others. You only need to know two commands, one for creating and one for using a BSP package.

### Create a BSP package {.unnumbered .unlisted}

The following command creates a BSP package of the PetaLinux project in the current path of the open terminal (sic: the original prints "./peatlinux/"; corrected here according to the project name):

Command:

```bash
petalinux-package --bsp -p ./petalinux/ --output chapter1.bsp
```

The path after the `-p` parameter is the top-level path of the PetaLinux project and depends on the project name.

The `--output` parameter is followed by the name of the BSP package.

![Figure 2-58 Packaging the PetaLinux project as a BSP](<RK_7020_Linux.assets/p57_img1.jpg>){#fig-2-58 width=92%}

### Use a BSP package {.unnumbered .unlisted}

The following command creates a PetaLinux project from the BSP package in the current path of the open terminal:

Command:

```bash
petalinux-create -t project -n petalinux_bsp -s ./chapter1.bsp
```

The `-n` parameter is followed by the name of the PetaLinux project.

The `-s` parameter is followed by the path of the BSP package to use.

[]{#p58}

![Figure 2-59 BSP project restored from the BSP package](<RK_7020_Linux.assets/p58_img1.jpg>){#fig-2-59 width=92%}

The directory of the project created from the BSP package is shown in [Figure 2-60](#fig-2-60):

![Figure 2-60 Directory of the BSP project](<RK_7020_Linux.assets/p58_img2.png>){#fig-2-60 width=92%}

A PetaLinux project generates a large number of files during the build and takes up a lot of disk space. After a successful build, you can therefore package it directly as a BSP package, which saves a great deal of disk space. If the project from which the BSP package was made builds successfully, a project created from that BSP package can also be built directly.

[]{#p59}

# Chapter 3. Adding a Boot-Time Autostart Script {#ch3}

When PetaLinux is used to create Linux, the default root file system is of the ramdisk type. A file system of this type is read-only: any change made to it is lost after the system is restarted. This chapter explains how to add the user's applications and data files to such a file system, and how to start a user application automatically at boot.

## 3.1 Preparation {#ch3-s1}

Create a new PetaLinux project as described in the previous chapter. The hardware environment is still the one created in Vivado in the previous chapter, so it is not described again here.

After the build has finished, open a terminal in the project directory, as shown in the figure below:

![Figure 3-1 The autostart project has been built](<RK_7020_Linux.assets/p59_img1.jpg>){#fig-3-1 width=92%}

## 3.2 The Autostart Script {#ch3-s2}

1.  Enter the command below to create an application named "autostart" from the "install" template.

    Command:

    ```bash
    petalinux-create -t apps --template install --name autostart --enable
    ```

    When the application has been created, the path of its files is displayed, as shown in the red box in the figure below.

    []{#p60}

    ![Figure 3-2 Creating the app project](<RK_7020_Linux.assets/p60_img1.jpg>){#fig-3-2 width=82%}

2.  Go to the directory of the application just created. Its contents are shown in the figure below:

    ![Figure 3-3 Files in the app project directory](<RK_7020_Linux.assets/p60_img2.png>){#fig-3-3 width=92%}

3.  Open the autostart file in the files folder shown in the figure above (**not the .bb file in the figure above**). This is a script file that originally prints the string "Hello Petalinux World". Change it to the following:

    ```bash
    #!/bin/sh
    echo "Hello RK XC7Z020!"
    USERHOOK_SD0=/media/sd-mmcblk0p1/autostart.sh
    USERHOOK_SD1=/media/sd-mmcblk1p1/autostart.sh
    if [ -f $USERHOOK_SD0 ]; then
    sh $USERHOOK_SD0 &
    fi
    if [ -f $USERHOOK_SD1 ]; then
    sh $USERHOOK_SD1 &
    fi
    ```

    The script first prints "Hello RK XC7Z020". It then checks whether an "autostart.sh" script exists in the first partition of the SD card or the eMMC, and runs it if it does.

    []{#p61}

    ![Figure 3-4 Writing the script](<RK_7020_Linux.assets/p61_img1.png>){#fig-3-4 width=92%}

4.  Go back to the parent directory and edit the autostart.bb file as follows:

    ```bash
    #
    #This file is the autostart recipe.
    #
    SUMMARY = "Simple autostart application"
    SECTION = "PETALINUX/apps"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"
    SRC_URI = "file://autostart \
              "
    S = "${WORKDIR}"
    inherit update-rc.d
    INITSCRIPT_NAME = "autostart"
    INITSCRIPT_PARAMS = "start 99 5 ."
    do_install() {
        install -d ${D}${sysconfdir}/init.d
        install -m 0755 ${S}/autostart ${D}${sysconfdir}/init.d/autostart
    }
    FILES_${PN} += "${sysconfdir}/*"
    ```

    Its main job is to copy autostart to the init.d directory of the root file system and then set the permissions to 0755. `FILES_${PN} += "${sysconfdir}/*"` specifies which files or directories are to be packed into the final generated package (`${PN}`).

    []{#p62}

    ![Figure 3-5 Copying autostart to the root file system](<RK_7020_Linux.assets/p62_img1.jpg>){#fig-3-5 width=92%}

5.  Then enter the command in the terminal to rebuild the PetaLinux project:

    ![Figure 3-6 Rebuilding the PetaLinux project](<RK_7020_Linux.assets/p62_img2.jpg>){#fig-3-6 width=81%}

    []{#p63}

    ![Figure 3-7 The PetaLinux project has been built successfully](<RK_7020_Linux.assets/p63_img1.jpg>){#fig-3-7 width=81%}

6.  Next, package BOOT.bin with the command below.

    Command:

    ```bash
    petalinux-package --boot --u-boot --fsbl --force
    ```

    ![Figure 3-8 Boot.bin has been packaged successfully](<RK_7020_Linux.assets/p63_img2.jpg>){#fig-3-8 width=77%}

7.  Copy the three files BOOT.bin, boot.scr and image.ub to an SD card formatted as FAT. Connect the serial port and boot the development board from this SD card. The result is shown below.

    []{#p64}

    ![Figure 3-9 Automatic startup](<RK_7020_Linux.assets/p64_img1.png>){#fig-3-9 width=92%}

    As you can see, "Hello RK 1XC7Z020" (sic: the figure shows "Hello RK XC7Z020!") is printed after the system starts.

[]{#p65}

# Chapter 4. Developing Linux Applications with Vitis {#ch4}

In the previous chapter we learned how to use the basic peripherals on a Linux system built with PetaLinux. In this chapter, a "Hello World" project serves as an example of how to develop Linux applications with Vitis and how to run them on the Linux system built with PetaLinux. The application is run over the NFS service set up in [Section 1.4](#ch1-s4).

## 4.1 Creating a Vitis-Based Linux Platform Project {#ch4-s1}

1.  Create a new folder named 02\_Linux\_app in the /home/riguke/petalinux\_prj directory. It will serve as the Vitis workspace:

    ![Figure 4-1 Creating the Linux\_app working directory](<RK_7020_Linux.assets/p65_img1.png>){#fig-4-1 width=92%}

2.  Set the Vitis environment variables and run Vitis.

    Command:

    ```bash
    source /home/riguke/Xilinx/Vitis/2023.1/settings64.sh
    vitis
    ```

    ![Figure 4-2 Creating a Vitis project](<RK_7020_Linux.assets/p65_img2.png>){#fig-4-2 width=73%}

3.  Select /home/riguke/petalinux\_prj/03\_Linux\_app as the workspace (sic: the folder created in step 1 is named 02\_Linux\_app).

    []{#p66}

    ![Figure 4-3 Selecting the workspace path](<RK_7020_Linux.assets/p66_img1.png>){#fig-4-3 width=75%}

4.  Click the X next to "Welcome" to close the welcome page.

    ![Figure 4-4 Closing the welcome page](<RK_7020_Linux.assets/p66_img2.png>){#fig-4-4 width=79%}

5.  Right-click an empty area in Explorer and select "New → Project…".

    ![Figure 4-5 Creating a new project](<RK_7020_Linux.assets/p66_img3.png>){#fig-4-5 width=83%}

6.  Select "C Project", i.e. a C language project, and click "Next".

    []{#p67}

    ![Figure 4-6 Selecting a C language project](<RK_7020_Linux.assets/p67_img1.png>){#fig-4-6 width=74%}

7.  Enter "hello\_world" as the project name, select "Vitis ARM v8 32 Bit Linux Executable" in the Others folder as the project type, and then click "Finish".

    ![Figure 4-7 Changing the project name and selecting the compiler](<RK_7020_Linux.assets/p67_img2.jpg>){#fig-4-7 width=79%}

8.  If the message below pops up, click "No".

    ![Figure 4-8 Selecting "No" in the pop-up message](<RK_7020_Linux.assets/p67_img3.jpg>){#fig-4-8 width=60%}

9.  []{#p68}Right-click hello\_world in the "Explorer" window and select "New \> File".

    ![Figure 4-9 Selecting "New \> File"](<RK_7020_Linux.assets/p68_img1.jpg>){#fig-4-9 width=74%}

10. In the window that pops up, enter the file name after "File name:". Here it is "main.c". Then click "Finish".

    ![Figure 4-10 Entering the file name](<RK_7020_Linux.assets/p68_img2.png>){#fig-4-10 width=68%}

11. Edit the main.c file and write a simple print program:

    ```c
    #include<stdio.h>
    #include<stdlib.h>
    int main()
    {
        printf("hello world! Hello riguke xc7z020!!\n");
        return 0;
    }
    ```

    []{#p69}

    ![Figure 4-11 Writing a simple print program](<RK_7020_Linux.assets/p69_img1.jpg>){#fig-4-11 width=60%}

12. Right-click the "hello\_world" directory and select "Build Project" to build the project.

    ![Figure 4-12 Building the project](<RK_7020_Linux.assets/p69_img2.jpg>){#fig-4-12 width=51%}

13. Copy the elf file generated by the Vitis build to the work folder created earlier, so that the development board can run the result through the NFS server.

    ![Figure 4-13 Copying the generated elf file to the work directory](<RK_7020_Linux.assets/p69_img3.png>){#fig-4-13 width=92%}

[]{#p70}

## 4.2 Using Ethernet {#ch4-s2}

The RK ZYNQ 7020 development board has two Gigabit Ethernet ports, PS\_ETH and PL\_ETH. The PS\_ETH port uses the IO resources of the PS side and the PL\_ETH port uses the IO resources of the PL side, so here they are also called the PS port and the PL port respectively.

The cables connected to these ports must be Gigabit Ethernet cables, such as CAT-5E or CAT-6. In actual tests the author found CAT-5E cables to be unstable, so CAT-6 cables are recommended for testing.

Connect the RK ZYNQ 7020 to MobaXterm through the serial port and wait for PetaLinux to start. Then enter the following command to list all network devices in the system, as shown in the figure below.

Command:

```bash
ifconfig -a
```

![Figure 4-14 Viewing all network devices](<RK_7020_Linux.assets/p70_img1.png>){#fig-4-14 width=83%}

[Figure 4-14](#fig-4-14) shows all network devices currently in the system. eth0 is the PS port of the development board. The PL port was not enabled when the minimal PetaLinux system was configured, so the PS network interface is the only one present. You can also use the ifconfig command without any options to view the network devices that are currently active (up), as shown in the figure below:

[]{#p71}

![Figure 4-15 Viewing the network devices that are currently up](<RK_7020_Linux.assets/p71_img1.png>){#fig-4-15 width=92%}

eth0 in the figure above is the PS port of the development board. The ifconfig command can be used to bring the corresponding port down or up. The commands for the PS port are as follows.

Command:

```bash
ifconfig eth0 down #bring eth0 (PS port) down
ifconfig eth0 up   #bring eth0 (PS port) up
```

Only the PS port has been configured, so the commands for the PL port are not entered here. They are the same as for the PS port; only the name has to be changed.

If you use the ip command, the corresponding commands are as follows.

Command:

```bash
ip link set eth0 down  #bring eth0 (PS port) down
ip link set eth0 up    #bring eth0 (PS port) up
```

When the PS port is used below, only the PS port needs to be up. Likewise, when the PL port is used, the PS port must be brought down and only the PL port brought up. In the rest of this chapter the author uses the PS port as the example; the PL port is used in the same way.

### 4.2.1 Internet Connection Test (with a Router) {#ch4-s2-1}

Before testing, **use an Ethernet cable to connect the PS port of the development board to a router with Internet access**. If you do not have such a router, skip this subsection and go to the next one, because accessing the Internet requires a router that is online.

1.  Run the command below to bring up the PS port of the development board.

    Command:

    ```bash
    ifconfig eth0 up   #bring eth0 (PS port) up
    ip link show up
    ```

    ![Figure 4-16 Bringing up the PS port](<RK_7020_Linux.assets/p71_img2.png>){#fig-4-16 width=92%}

2.  []{#p72}Next, an IP address has to be assigned to the PS port. Use the udhcpc command to obtain an IP address dynamically from the DHCP server, as shown below:

    ![Figure 4-17 Obtaining an IP address dynamically](<RK_7020_Linux.assets/p72_img1.png>){#fig-4-17 width=92%}

    [Figure 4-17](#fig-4-17) shows that the IP address obtained dynamically by the PS port is 192.168.31.193. With the IP address in place, the next step is to test whether the development board can access the Internet, that is, whether its PS port works properly and can connect to the external network. First make sure, of course, that the router connected to the PS port can itself access the Internet. The ping command can be used to test whether the network connection between the development board and another host works.

    The ping command is based on ICMP (Internet Control Message Protocol). When ping is run, the local host sends an ICMP echo request message to the target host and waits for the target host to return an ICMP reply. ICMP requires the target host to return an ICMP reply to the local host after receiving the message, so if the local host receives the reply from the target host, the network and the connection between the two hosts are working properly.

    For example, run the ping command in the serial terminal to test whether the network connection between the development board (local host) and the Baidu server www.baidu.com (target host) works, as shown below.

    Command:

    ```bash
    ping -c 10 www.baidu.com  #test the connection between the board and the Baidu server
    ```

    ![Figure 4-18 Running the ping command](<RK_7020_Linux.assets/p72_img2.png>){#fig-4-18 width=92%}

    The figure above shows that the development board sent 10 echo requests to the Baidu server host (IP address: 110.242.70.57) and received a reply (64 bytes of data) each time, with no data lost. This means that the network and the connection between the development board and the Baidu server host are OK, and therefore that the development board is connected to the Internet.

The Internet connection test for the PL port is done in the same way.

[]{#p73}

### 4.2.2 Direct PC Connection Test (without a Router) {#ch4-s2-2}

During development, the PC and the development board often need to access each other. This can be done through a router, since devices connected to the same router can access each other. If there is no router, **you can also use an Ethernet cable to connect the PS port or PL port of the development board directly to the Ethernet port of the PC**. This is a direct PC connection; the Internet cannot be accessed this way. The author uses the PS port as the example and connects the PS port of the development board to the Ethernet port of the PC with an Ethernet cable.

1.  After connecting the cable, set the IP address of the PC's Ethernet interface. The author uses a physical Linux machine, so the IP address is set on that machine first. The author's PC IP address settings are shown in the figure below:

    ![Figure 4-19 Setting the IPv4 address in Ubuntu](<RK_7020_Linux.assets/p73_img1.jpg>){#fig-4-19 width=64%}

2.  When this is done, bring up the PS port in the serial terminal in the same way as in the previous section, so the steps are not repeated here. Run the command below to set the static IP address of the eth0 port of the development board to 192.168.1.10.

    Command:

    ```bash
    ifconfig eth0 192.168.1.10 netmask 255.255.255.0
    ```

    The IP addresses of the development board and the PC are now in the same network segment. Next, run a ping test to see whether the development board and the PC can ping each other.

    First ping the PC from the development board.

    Command:

    ```bash
    ping -c4 192.168.1.1
    ```

    ![Figure 4-20 Result of pinging the PC from the development board](<RK_7020_Linux.assets/p73_img2.png>){#fig-4-20 width=92%}

    If the PC cannot be pinged, turn off its firewall and try again.

3.  Ping the development board from the PC. First open a terminal in Ubuntu, then enter the following command.

    Command:

    ```bash
    ping -c4 192.168.1.10
    ```

    The result is as follows:

    []{#p74}

    ![Figure 4-21 Result of pinging the development board from the PC](<RK_7020_Linux.assets/p74_img1.jpg>){#fig-4-21 width=81%}

    If the development board and the PC can ping each other, communication between them is basically fine.

4.  If you use an Ubuntu virtual machine, its IP address can be set to the one shown in [Figure 4-19](#fig-4-19).

    First ping the Ubuntu virtual machine from the development board; the command is the same as in step 2. The ping result is the same as in the experiment above. If the ping fails, click "Edit → Virtual Network Editor" in the menu bar of the virtual machine and check whether Vmnet0 is bridged to the Ethernet adapter, as shown in the figure below:

    ![Figure 4-22 Vmnet0 bridged to the Ethernet adapter](<RK_7020_Linux.assets/p74_img2.png>){#fig-4-22 width=66%}

[]{#p75}

## 4.3 Running the Application over an NFS Share {#ch4-s3}

In this experiment the development board is connected directly to the PC with an Ethernet cable, so the IP address of the development board has to be configured.

1.  Plug the Ethernet cable into the development board (PS ETH1), connect it directly to the PC, power on the board and mount the NFS share of the Linux host. Here 192.168.1.1 is the host address, /home/riguke/work is the NFS directory and /mnt is the directory on the development board. The host and the development board must be in the same network segment.

    Command:

    ```bash
    mount -t nfs -o nolock 192.168.1.1:/home/riguke/work /mnt
    ```

    Note: the part `192.168.1.1:/home/riguke/work` (shown in red in the original) must match the IP address of your own PC host and your NFS server, i.e. your own development environment.

    In [Section 4.1](#ch4-s1) the generated elf file was copied to the NFS server directory, so the development board has to mount the NFS server over the Ethernet cable.

    ![Figure 4-23 Mounting the host NFS server on the development board](<RK_7020_Linux.assets/p75_img1.png>){#fig-4-23 width=92%}

2.  Go to the /mnt directory and run hello\_world.elf. You can see that Hello World! Hellow riguke xc7z022!! is printed (sic: the figure shows "hello world! hello riguke xc7z020!!").

    Command:

    ```bash
    cd /mnt
    ./hello.elf
    ```

    (sic: the file is named hello\_world.elf in the text and in the figure)

    ![Figure 4-24 Result of running the Vitis app on the development board](<RK_7020_Linux.assets/p75_img2.png>){#fig-4-24 width=92%}

[]{#p76}

# Chapter 5. Cross-Compiling the "Hello World" Program {#ch5}

The PetaLinux tools used in the previous experiments include a Linux cross-compilation toolchain, which can be used to compile U-Boot, the kernel and Linux applications.

In PetaLinux versions before 2019.1, the Linux cross-compilation toolchain for ARM could be used directly after the PetaLinux working environment variables were set. In later versions, including the one we are using, setting the environment variables only gives you the bare-metal cross-compilation toolchain, not the Linux one. This chapter therefore uses the setup of a cross-compilation development environment as an example to explain how to obtain the Linux cross-compilation toolchain.

## 5.1 The PetaLinux Cross-Compilation Toolchain {#ch5-s1}

Cross-compilation is an important branch in the development of compilation technology. Put simply, cross-compilation means generating, on one platform, executable code for another platform. The platform here has two aspects: the processor architecture and the operating system it runs.

Normally, a program is compiled on one computer and then distributed to the other computers on which it will be used. When the host system (the system running the compiler) and the target system (the system on which the generated program will run) are incompatible, the process is called cross-compilation. The increasingly wide use of embedded systems and the demand for them have driven the development of cross-compilation technology. Development for non-x86 embedded systems is generally done on an x86 PC platform, and this way of development is cross-compilation. The applications in embedded systems are all obtained by cross-compilation.

We build with the PetaLinux tools, so the PetaLinux tools evidently include a cross-compilation toolchain. After setting up the PetaLinux working environment, type "arm" and press the TAB key twice. The tools and commands in the current environment that start with "arm" are displayed, including the cross-compilation tools and commands, as shown in the figure below:

![Figure 5-1 Tools and commands starting with "arm"](<RK_7020_Linux.assets/p76_img1.png>){#fig-5-1 width=83%}

Those starting with "arm" are the ARM cross-compilation toolchains. The ones displayed are only the "none" type, i.e. bare-metal cross-compilation toolchains, which cannot compile Linux. So what does a cross-compilation toolchain for Linux look like? See the figure below:

[]{#p77}

![Figure 5-2 Linux cross-compilation toolchain](<RK_7020_Linux.assets/p77_img1.jpg>){#fig-5-2 width=81%}

To compile the Linux kernel or a Linux application, we can use arm-xilinx-linux-gnueabi-gcc from this toolchain. But if it is not available after the PetaLinux working environment is set up, how does PetaLinux build a Linux system? In fact, PetaLinux compiles and generates a Linux cross-compilation toolchain while building the Linux system, and then uses it to build the system. You can find traces of it by running `find . -name "arm-xilinx-linux-gnueabi-gcc"` in the PetaLinux project. However, the Linux cross-compilation toolchain generated during this build is inconvenient to use, and its completeness cannot be guaranteed either, since we do not know what PetaLinux does with these intermediate components after the build. So how can we obtain a practical Linux compilation toolchain? This is the focus of this chapter: with a Linux cross-compilation toolchain we no longer depend on PetaLinux and can compile with the toolchain directly, which is quick and convenient.

To obtain the Linux cross-compilation toolchain, build an SDK with PetaLinux and then install it. The SDK, or software development kit, is closely tied to the root file system built by PetaLinux. It contains not only the root file system built by PetaLinux, various libraries and header files, but also the Linux cross-compilation toolchain, which is used to compile the Linux kernel and Linux applications so that they can run on the ZYNQ development board.

## 5.2 Building the Root File System and the SDK {#ch5-s2}

Once the root file system has been customized, it can be built with the following command.

Command:

```bash
petalinux-build -c rootfs
```

[]{#p78}

![Figure 5-3 Building the root file system](<RK_7020_Linux.assets/p78_img1.png>){#fig-5-3 width=87%}

The root file system generated by the PetaLinux project is located in the images/linux/ directory. Next, build the SDK by entering the following command.

Command:

```bash
petalinux-build --sdk
```

This command builds the SDK and deploys it as images/linux/sdk.sh in the current PetaLinux project. The error shown in the figure below may occur during the build:

![Figure 5-4 Network access disabled error](<RK_7020_Linux.assets/p78_img2.png>){#fig-5-4 width=87%}

The cause of the error is that the qt3d package is missing and the project is not allowed to download it from the network. To solve this, run the "petalinux-config" command, enter the "Yocto Settings" page and disable "BB\_NO\_NETWORK", as shown in the figure below:

[]{#p79}

![Figure 5-5 Disabling BB\_NO\_NETWORK](<RK_7020_Linux.assets/p79_img1.png>){#fig-5-5 width=82%}

Save the configuration, exit and continue building the SDK.

Note: if your computer freezes while the SDK is being built, it is recommended to change the number of threads of the virtual machine to 4.

If the following error is reported during the build (sic: no error is shown in the original), it is recommended to increase the memory of the virtual machine to 12 GB or more. The SDK file that has been built successfully is located in the images/linux directory of the project and is named sdk.sh, as shown in the figure below:

![Figure 5-6 SDK file](<RK_7020_Linux.assets/p79_img2.png>){#fig-5-6 width=92%}

Note: building the SDK takes up a lot of disk space, so we recommend using the prebuilt SDK file we provide. Its path is "RK-ZYNQ7020-F Development Board Cloud Drive Materials → 7. Development Software → Petalinux → sdk.sh".

[Figure 5-6](#fig-5-6) shows that the SDK file is a script file. It has to be executed before the SDK can be used, i.e. the SDK has to be installed. If you get a "no permission" message, grant permissions to the script file before installing.

Command:

```bash
sudo chmod 777 ./sdk.sh
./sdk.sh
```

If you use the sdk.sh file provided on the cloud drive, first copy it to the Ubuntu system, then run sdk.sh to install it.

[]{#p80}

The default installation path is /opt/petalinux/2023.1. To install to another directory, enter the corresponding path. Here the author keeps the default: press Enter to continue, and when prompted to confirm the path, press Enter to confirm. The result is shown in the figure below:

![Figure 5-7 Setting the SDK installation path](<RK_7020_Linux.assets/p80_img1.png>){#fig-5-7 width=80%}

When the installation is complete, a message says that before using the SDK in a new terminal you must first run the command below to set the corresponding environment variables. The "." has the same meaning as source.

```bash
. /opt/petalinux/2023.1/environment-setup-cortexa9t2hf-neon-xilinx-linux-gnueabi
```

![Figure 5-8 Setting the environment variables before using the SDK](<RK_7020_Linux.assets/p80_img2.png>){#fig-5-8 width=83%}

## 5.3 The Cross-Compilation Toolchain in the SDK {#ch5-s3}

After the installation, go to the installation directory /opt/petalinux/2023 (sic: /opt/petalinux/2023.1). It contains some files and folders, as shown in the figure below:

[]{#p81}

![Figure 5-9 SDK installation directory](<RK_7020_Linux.assets/p81_img1.jpg>){#fig-5-9 width=81%}

This directory contains the environment variable configuration file `environment-setup-cortexa9t2hf-neon-xilinx-linux-gnueabi`. It must be run with source each time before use, for example as follows.

Command:

```bash
source environment-setup-cortexa9t2hf-neon-xilinx-linux-gnueabi
```

After the SDK environment variables have been configured, type arm in the terminal and press the TAB key twice to view the cross-compilation commands. If the configuration was successful, the following information is displayed, which means that the environment variables have been set correctly:

![Figure 5-10 Viewing the cross-compilation toolchain](<RK_7020_Linux.assets/p81_img2.png>){#fig-5-10 width=83%}

Enter the following command to find the location of the cross-compilation tool.

Command:

```bash
whereis arm-xilinx-linux-gnueabi-gcc
```

The result is shown in the figure below:

![Figure 5-11 Finding the location of the cross-compilation tool](<RK_7020_Linux.assets/p81_img3.jpg>){#fig-5-11 width=80%}

We now have the Linux cross-compilation toolchain. We no longer need PetaLinux and can use this toolchain directly to compile U-Boot, the Linux kernel and Linux applications.

Note: if you do not want to set the SDK environment variables manually each time, enter the following command in the terminal.

Command:

```bash
echo '. /opt/petalinux/2023.1/environment-setup-cortexa9t2hf-neon-xilinx-linux-gnueabi' \
  | tee -a ~/.bashrc
```

Output:

```text
/opt/petalinux/2023.1/environment-setup-cortexa9t2hf-neon-xilinx-linux-gnueabi
```

With this setting, we can use the ARM cross-compiler directly without setting up the SDK working environment again.

[]{#p82}

## 5.4 Writing the "Hello World" Code {#ch5-s4}

Create a new PetaLinux project as described in the previous chapter. The hardware environment is still the one created in Vivado in the previous chapter, so it is not described again here.

Please note: if you want to copy the cross-compiled project directly into the project and run it there, you need to configure the PetaLinux root file system so that the Linux system starts automatically. The command for configuring the root file system is as follows.

Command:

```bash
petalinux-config -c rootfs
```

![Figure 5-12 Configuring the root file system](<RK_7020_Linux.assets/p82_img1.jpg>){#fig-5-12 width=92%}

If you do not want to enter a password each time Linux starts, enable the "serial-autologin-root" option in this menu, as shown in the figure below:

![Figure 5-13 Configuring automatic startup](<RK_7020_Linux.assets/p82_img2.jpg>){#fig-5-13 width=79%}

With this configuration the system logs in automatically. You no longer need to enter the user name and password manually, which makes debugging easier.

1.  Create a directory "app\_hello\_world" in the path "/home/riguke/petalinux\_prj/04\_hello\_world" to hold the application of this chapter, as shown in the figure below:

    []{#p83}

    ![Figure 5-14 Creating an app directory](<RK_7020_Linux.assets/p83_img1.png>){#fig-5-14 width=92%}

2.  Open a terminal in the app\_hello\_world directory and use the command below.

    Command:

    ```bash
    touch main.c
    ```

    ![Figure 5-15 Creating a main.c file](<RK_7020_Linux.assets/p83_img2.jpg>){#fig-5-15 width=87%}

3.  Edit the main.c file, enter the following code and save it.

    ```c
    #include <stdio.h>
    int main(void)
    {
        printf("hello world\r\n");
        return 0;
    }
    ```

    ![Figure 5-16 Writing the code in the main.c file](<RK_7020_Linux.assets/p83_img3.png>){#fig-5-16 width=92%}

4.  Compile the program in the terminal with the command below. An executable file named "helloworld" is generated in the path "home/riguke/petalinux\_prj/04\_hello\_world/app\_helloworld".

    Command:

    ```bash
    gcc -o helloworld main.c
    ```

    []{#p84}

    ![Figure 5-17 The executable file produced by compilation](<RK_7020_Linux.assets/p84_img1.jpg>){#fig-5-17 width=86%}

5.  Enter the command shown below in the terminal to run the program directly. The message "hello world" is printed, which means that the program has run correctly on the PC.

    ![Figure 5-18 Running the program in the terminal](<RK_7020_Linux.assets/p84_img2.jpg>){#fig-5-18 width=92%}

## 5.5 Cross-Compiling the ARM Program {#ch5-s5}

We have just used the "gcc" compiler to compile a program that runs on the PC. In the end, however, the program has to run on the board, and for that it must be compiled with the ARM cross-compiler. The cross-compiler has already been installed and its use explained above, so to cross-compile you only need to run the cross-compilation environment setup.

1.  Cross-compile the program with the command below to generate an executable for the board named "zynq\_app".

    Command:

    ```bash
    $CC main.c -o zynq_app
    ```

    []{#p85}

    ![Figure 5-19 Generating an APP that can run on ZYNQ](<RK_7020_Linux.assets/p85_img1.jpg>){#fig-5-19 width=92%}

2.  Copy the generated APP to the NFS server set up in [Section 1.4](#ch1-s4). Connect the serial port, set the board to boot from the SD card and power it on. Enter the user name and password to log in to the Linux system, mount the NFS server on the board, then go to the NFS server directory and run zynq\_app, as shown in the figure below:

    ![Figure 5-20 Running zynq\_app on the board](<RK_7020_Linux.assets/p85_img2.png>){#fig-5-20 width=92%}

3.  The APP above was run through the NFS server, with automatic login set in the PetaLinux configuration. Another way to run the APP is to copy the compiled APP file to the SD card, as shown in the figure below:

    ![Figure 5-21 Copying zynq\_app to the SD card](<RK_7020_Linux.assets/p85_img3.jpg>){#fig-5-21 width=92%}

4.  After the Linux system has started, use the command below to search for the path of the "zynq\_app" program.

    Command:

    ```bash
    find / -name zynq_app
    ```

    ![Figure 5-22 Finding the location of the APP](<RK_7020_Linux.assets/p85_img4.png>){#fig-5-22 width=92%}

5.  Run the program. The message "hello world!" is printed, which means that the program has run correctly on the board, as shown in the figure below:

    []{#p86}

    ![Figure 5-23 Running the APP on the board](<RK_7020_Linux.assets/p86_img1.png>){#fig-5-23 width=92%}

[]{#p87}

# Chapter 6. Controlling LEDs with GPIO {#ch6}

The Linux kernel provided by Xilinx already contains drivers for many modules, so these kernel drivers can be used directly. ZYNQ GPIO comes in two kinds: the GPIO built into the PS, and GPIO implemented in the PL, for which the Xilinx GPIO IP is added when the Vivado project is created. Most IP cores provided by Xilinx already have Linux drivers, and many of the default configurations work as they are; the AXI GPIO driver, for example, can be used without any further kernel configuration. In this chapter the GPIO built into the PS is used to drive an LED.

The drivers contained in the Linux kernel have to be associated with the hardware on our board before the system can create devices that we can use. The device tree is what associates devices with drivers. When a Linux system is customized with the PetaLinux tools, PetaLinux automatically generates several device tree files after a `petalinux-build` run. They are located in `components/plnx_workspace/device_tree/device_tree` (sic: the folder is named `device-tree` in the screenshot) under the PetaLinux project path, as shown below:

![Figure 6-1 PS device tree files](<RK_7020_Linux.assets/p87_img1.png>){#fig-6-1 width=81%}

**Note: editing the files in this folder has no effect.**

Here `zynq-7000.dtsi` is the device tree of the PS and `pl.dtsi` is the device tree of the PL. (The XSA hardware description file used here contains no bitstream, that is, nothing was configured for the PL in the Vivado project, so no `pl.dtsi` file was generated.) Open `zynq-7000.dtsi`; the device tree node of the PS GPIO can be found in this file, as shown below:

![Figure 6-2 PS LED device tree node](<RK_7020_Linux.assets/p87_img2.jpg>){#fig-6-2 width=51%}

[]{#p88}

If the device tree needs to be modified, edit the file `system-user.dtsi` in `project-spec/meta-user/recipes-bsp/device-tree/files` under the PetaLinux project path.

![Figure 6-3 The device tree file that can be modified](<RK_7020_Linux.assets/p88_img1.png>){#fig-6-3 width=92%}

For the GPIO used in this chapter, PetaLinux has already generated the PS GPIO device tree node correctly, so nothing needs to be modified here.

## 6.1 Switching the LED On and Off from the Shell {#ch6-s1}

1.  After the PetaLinux project has been built and the development board has booted, the GPIO number can be looked up with the commands below.

    Command:

    ```bash
    cd /sys/class/gpio
    ls
    cat gpiochip906/label
    ```

    ![Figure 6-4 Looking up the GPIO controller number on the board](<RK_7020_Linux.assets/p88_img2.png>){#fig-6-4 width=81%}

    The output of these commands shows that the current GPIO controller number is 906.

    This means that GPIO pin 0 starts at number 906 and the last pin is number 1023 (on ZYNQ-7000 there are 118 GPIO pins in total).

    The GPIO number is calculated as follows:

    GPIO number = base\_gpio + other\_gpio

    Here other\_gpio is the pin number of the PS LED. For example, one LED of the RK 7020 development board is connected to MIO 8, so its GPIO number is 906 + 8 = 914.

2.  Next, the LED on pin MIO 8 is driven from the console. Once the LED number is known, the procedure is:

    a.  Export the LED GPIO pin.

    b.  Read the direction and the value of the pin.

    c.  Set the pin as an output and write the value to it according to the control logic in the schematic.

    The command that exports the LED GPIO pin is as follows.

    Command:

    ```bash
    echo 914 > /sys/class/gpio/export
    ```

    Note: the number 914 in the command above is the GPIO number calculated from the schematic.

    ![Figure 6-5 Exporting the corresponding GPIO pin](<RK_7020_Linux.assets/p88_img3.png>){#fig-6-5 width=92%}

3.  []{#p89}First, list the files that belong to this pin.

    Command:

    ```bash
    ls /sys/class/gpio/gpio914/
    ```

    ![Figure 6-6 Listing the files of the current pin](<RK_7020_Linux.assets/p89_img1.png>){#fig-6-6 width=86%}

4.  Next, read whether the pin is currently an input or an output.

    Command:

    ```bash
    cat /sys/class/gpio/gpio914/direction
    ```

    ![Figure 6-7 Reading the direction of the current pin](<RK_7020_Linux.assets/p89_img2.png>){#fig-6-7 width=92%}

    The figure above shows that the pin is configured as an input.

5.  Then read the current value of the pin.

    Command:

    ```bash
    cat /sys/class/gpio/gpio914/value
    ```

    ![Figure 6-8 Reading the value of the current pin](<RK_7020_Linux.assets/p89_img3.png>){#fig-6-8 width=87%}

    The figure above shows that the current value of the pin is 0.

6.  Set the pin direction to output and set its value to 1.

    Command:

    ```bash
    echo out > /sys/class/gpio/gpio914/direction
    echo 1 > /sys/class/gpio/gpio914/value
    ```

    ![Figure 6-9 Setting the GPIO as an output and its value to 1](<RK_7020_Linux.assets/p89_img4.png>){#fig-6-9 width=92%}

    After these commands have been entered, PS LED1 on the RK7020 development board lights up, as shown below:

    []{#p90}

    ![Figure 6-10 The PS LED is lit](<RK_7020_Linux.assets/p90_img1.jpg>){#fig-6-10 width=64%}

    To switch the LED off, enter the command below.

    Command:

    ```bash
    echo 0 > /sys/class/gpio/gpio914/value
    ```

    The LED goes out after this command has been entered. The shell commands above can also be put into a script.

## 6.2 Switching the LED On and Off from C {#ch6-s2}

In embedded development, peripherals are controlled from C in most cases. The following is one way to switch the LED on and off from C.

1.  Create a new folder `led_driver_app` in `/home/riguke/petalinux_prj/05_LED_Driver` and create a file named `led_driver.c` in it with the command below.

    Command:

    ```bash
    touch led_driver.c
    ```

    ![Figure 6-11 Creating a C file named "led\_driver.c"](<RK_7020_Linux.assets/p90_img2.png>){#fig-6-11 width=92%}

2.  Write the code of the newly created `led_driver.c` file as follows:

    ```c
    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
    #include <fcntl.h>
    #include <stdbool.h>
    #include <string.h>

    #define PS_LED_BASE 906
    #define PS_LED_INDEX 8
    #define PS_LED_ADDR (PS_LED_BASE+PS_LED_INDEX)

    // Safe wrapper around write
    static int safe_write(int fd, const char *buf) {
        ssize_t ret = write(fd, buf, strlen(buf) + 1); // +1 to include the null terminator
        if (ret == -1) {
            perror("write error");
            return -1;
        }
        return 0;
    }

    void led_ctl_init(void) {
        int lGpioFd;
        char lCache[100];

        // Export the GPIO
        lGpioFd = open("/sys/class/gpio/export", O_WRONLY);
        if (lGpioFd < 0) {
            perror("open export fail");
            return;
        }

        int len = snprintf(lCache, sizeof(lCache), "%d", PS_LED_ADDR);
        if (safe_write(lGpioFd, lCache) < 0) {
            close(lGpioFd);
            return;
        }
        close(lGpioFd);

        // Set the direction
        snprintf(lCache, sizeof(lCache), "/sys/class/gpio/gpio%d/direction",
                 PS_LED_ADDR);
        lGpioFd = open(lCache, O_RDWR);
        if (lGpioFd < 0) {
            perror("open direction fail");
            return;
        }

        if (safe_write(lGpioFd, "out") < 0) {
            close(lGpioFd);
            return;
        }
        close(lGpioFd);
    }

    void led_ctl_on(bool isON) {
        int lGpioFd;
        char lCache[100];

        snprintf(lCache, sizeof(lCache), "/sys/class/gpio/gpio%d/value",
                 PS_LED_ADDR);
        lGpioFd = open(lCache, O_RDWR);
        if (lGpioFd < 0) {
            perror("open value fail");
            return;
        }

        if (safe_write(lGpioFd, isON ? "1" : "0") < 0) {
            close(lGpioFd);
            return;
        }
        close(lGpioFd);
    }

    int main() {
        led_ctl_init();
        printf("================start led ctrl==============\n");

        while (1) {
            led_ctl_on(true);
            printf("on\n");
            usleep(500000);

            led_ctl_on(false);
            printf("off\n");
            usleep(500000);
        }

        return 0;
    }
    ```

    []{#p91}

    (sic: the original listing has `PS_LED_BASE` 904; corrected here to 906 according to the example source code, [Figure 6-4](#fig-6-4) and [Figure 6-13](#fig-6-13).)

    []{#p92}

    In this code, the main job of `led_ctl_init()` is to export the GPIO pin and initialize it as an output. `led_ctl_on()` sets the pin high or low and so switches the LED on and off.

3.  []{#p93}The schematic of the RK7020 shows that the PS\_LED signals are connected to pins MIO 7 and MIO 8. The example uses MIO 8 for the demonstration.

    ![Figure 6-12 RK 7020 LED pins](<RK_7020_Linux.assets/p93_img1.png>){#fig-6-12 width=87%}

    MIO 8 means that the offset of this pin within the GPIO group is 8 (sic: "0" in the original). According to the GPIO number formula from [the previous section](#ch6-s1), the number to operate on is therefore 906+8 (sic: "904+8" in the original), which corresponds to the macro definitions in the code:

    ![Figure 6-13 Matching the GPIO number to the hardware](<RK_7020_Linux.assets/p93_img2.jpg>){#fig-6-13 width=92%}

4.  Following the tutorial on cross-compiling ARM programs in [Chapter 5](#ch5), first set up the cross-compilation environment, then cross-compile the C code above into a program that the ARM processor can run.

    Command:

    ```bash
    $CC led_driver.c -o zynq_led
    ```

    ![Figure 6-14 Compiling the C program into an application that runs on ARM](<RK_7020_Linux.assets/p93_img3.jpg>){#fig-6-14 width=77%}

5.  Run the compiled program over the NFS share as described in [Chapter 4](#ch4). The result is shown below:

    []{#p94}

    ![Figure 6-15 Terminal output](<RK_7020_Linux.assets/p94_img1.png>){#fig-6-15 width=70%}

    As the messages are printed in the terminal, PS LED 1 on the board can be seen blinking.

[]{#p95}

# Chapter 7. HDMI Display under PetaLinux {#ch7}

The previous tutorials gave a first experience of developing an embedded Linux system with PetaLinux, but the features used so far are only the tip of the iceberg; the power of PetaLinux has to be explored step by step. This experiment explains how to build Linux with a kernel of your own, so that many drivers can be added to the kernel, for example for HDMI display.

The development board has no HDMI interface chip; the encoding is done in the FPGA instead. **The author has added the driver for the HDMI encoder IP to the Linux kernel provided by Xilinx. Developers using other software versions, please note: this tutorial provides only the modified linux-xlnx-xlnx\_rebase\_v6.1\_LTS kernel. Modified versions of other kernels are not provided, nor is a description of the modifications.**

## 7.1 Creating the Vivado Project {#ch7-s1}

This tutorial uses the HDMI interface on the PL side. The Vivado projects in the previous chapters configured only the PS peripherals, whereas configuring HDMI in the PL is rather complex, so this chapter begins with a detailed description of the Vivado project configuration.

Besides the HDMI driver, this project also adds the PL keys and LEDs.

1.  First copy the HDMI encoder IP provided with the example of this chapter to the development environment. (Here the Vivado project is configured under Linux; a Windows project is the same, with almost no difference.)

    ![Figure 7-1 Copying the my\_ip folder to the directory](<RK_7020_Linux.assets/p95_img1.jpg>){#fig-7-1 width=92%}

    The contents of the folder in the figure above are shown below:

    ![Figure 7-2 Contents of the my\_ip folder](<RK_7020_Linux.assets/p95_img2.png>){#fig-7-2 width=92%}

    These custom IPs mainly add a synchronous clock and an IP that converts RGB to HDMI timing.

    On the Vivado start page, add the IP files under Tools → Settings → IP → Repository, as shown below:

    []{#p96}

    ![Figure 7-3 Adding the IP](<RK_7020_Linux.assets/p96_img1.png>){#fig-7-3 width=92%}

2.  First configure the ZYNQ peripherals, such as the UART, QSPI and DDR. This is done mainly according to the schematic; note that the peripherals must match the schematic. In this chapter UART0, USB, IIC and others are configured. The configured peripherals are as follows:

    ![Figure 7-4 Configuring the ZYNQ peripherals](<RK_7020_Linux.assets/p96_img2.jpg>){#fig-7-4 width=92%}

    Note that almost all of these peripherals are configured according to the schematic, but IIC 0 is used to communicate with the display, so this peripheral is configured in EMIO mode, as shown below:

    []{#p97}

    ![Figure 7-5 Configuring IIC 0 in EMIO mode](<RK_7020_Linux.assets/p97_img1.png>){#fig-7-5 width=92%}

    The other peripherals, such as DDR and Ethernet, are configured as in the Vitis tutorial, so they are not discussed further here. If in doubt, use the provided TCL file directly to restore the ZYNQ configuration quickly.

3.  Configure the clocks. The PS has to supply two clocks to the PL, one of 100 MHz and one of 150 MHz, so the configuration is as follows:

    ![Figure 7-6 Configuring the clocks output by the PS to the PL](<RK_7020_Linux.assets/p97_img2.png>){#fig-7-6 width=92%}

4.  Enable the GP and HP interfaces. The image data stream enters the PS DDR through the HP port, while the GP interface is used to configure the AXI Interface. The configuration is shown below:

    []{#p98}

    ![Figure 7-7 Enabling the GP and HP interfaces](<RK_7020_Linux.assets/p98_img1.png>){#fig-7-7 width=89%}

5.  Finally, enable the PL-to-PS interrupt interface, as shown below:

    ![Figure 7-8 Enabling the interrupt interface](<RK_7020_Linux.assets/p98_img2.png>){#fig-7-8 width=92%}

    ![Figure 7-9 The configured ZYNQ minimal system](<RK_7020_Linux.assets/p98_img3.png>){#fig-7-9 width=49%}

6.  []{#p99}Add the custom reference clock IP and the RGB-to-TMDS IP, as shown below:

    ![Figure 7-10 Searching for the RGB to DVI Video Encoder IP](<RK_7020_Linux.assets/p99_img1.png>){#fig-7-10 width=37%}

    ![Figure 7-11 Adding the RGB-to-DVI IP and the synchronous clock generator IP](<RK_7020_Linux.assets/p99_img2.png>){#fig-7-11 width=37%}

    The IPs added above are custom IPs and need no configuration.

7.  Add the Xilinx VDMA IP and configure it.

    ![Figure 7-12 Adding the VDMA IP](<RK_7020_Linux.assets/p99_img3.png>){#fig-7-12 width=37%}

    After the IP has been added, configure the VDMA as shown below:

    ![Figure 7-13 Basic settings of the VDMA](<RK_7020_Linux.assets/p99_img4.png>){#fig-7-13 width=85%}

    ![Figure 7-14 Configuring the VDMA](<RK_7020_Linux.assets/p99_img5.png>){#fig-7-14 width=87%}

8.  []{#p100}Add the video timing controller module.

    ![Figure 7-15 Adding the video timing controller IP](<RK_7020_Linux.assets/p100_img1.jpg>){#fig-7-15 width=36%}

    Only the first page of the IP needs to be configured; the other pages do not need to be changed, as shown below:

    ![Figure 7-16 Configuring the timing controller IP](<RK_7020_Linux.assets/p100_img2.png>){#fig-7-16 width=92%}

9.  []{#p101}Add the AXI4-Stream Subset Converter IP and configure it as follows:

    ![Figure 7-17 Adding and configuring the AXI4-Stream Subset Converter IP](<RK_7020_Linux.assets/p101_img1.png>){#fig-7-17 width=92%}

10. Add the AXI4-Stream to Video Out IP and configure it as follows:

    ![Figure 7-18 Adding and configuring the AXI4-Stream to Video Out IP](<RK_7020_Linux.assets/p101_img2.png>){#fig-7-18 width=92%}

11. Finally, add two AXI GPIO IPs to control the PL LEDs and keys. The RK 7020 has only two keys and two LEDs on the PL side, so the AXI GPIO width is set to 2. The key GPIO is set as an input and the LED GPIO as an output, as shown below:

    []{#p102}

    ![Figure 7-19 Key GPIO settings](<RK_7020_Linux.assets/p102_img1.png>){#fig-7-19 width=92%}

    ![Figure 7-20 LED GPIO settings](<RK_7020_Linux.assets/p102_img2.png>){#fig-7-20 width=92%}

12. The IPs are now basically configured, and the next step is to wire them up. Once the direction of the data flow is clear, this is fairly simple.

    Connect the RGB input of RGB to DVI to the output of AXI4-Stream to Video Out, as shown below:

    ![Figure 7-21 Connecting the output of AXI4-Stream to Video Out to the RGB input of RGB to DVI](<RK_7020_Linux.assets/p102_img3.png>){#fig-7-21 width=63%}

    []{#p103}

    After that, bring out the TMDS and HDMI\_OEN pins of RGB to DVI. The HDMI\_OEN pin is used for hot-plug detection and corresponds to HDMI\_HPD in the schematic.

    Then connect video\_in and vtiming\_in of AXI4-Stream to Video Out to the AXI4-Stream Subset Converter and the Video Timing Controller respectively, as shown below:

    ![Figure 7-22 Connecting the timing control and video control inputs](<RK_7020_Linux.assets/p103_img1.png>){#fig-7-22 width=66%}

    Then connect the AXI4-Stream Subset Converter to the VDMA module, as shown below:

    ![Figure 7-23 Connecting the AXI4-Stream Subset Converter to the VDMA module](<RK_7020_Linux.assets/p103_img2.png>){#fig-7-23 width=92%}

    Then connect the synchronous clock module to the clocks of the RGB to DVI module, as shown below:

    ![Figure 7-24 Connecting the clock and reset of the RGB to DVI module](<RK_7020_Linux.assets/p103_img3.png>){#fig-7-24 width=92%}

    []{#p104}

    The whole data flow is now connected. What remains is to connect the clock signals through the AXI Interconnect (sic: "AXI Internet" in the original) and the synchronous reset modules, which Vivado can do automatically. The complete diagram is shown below:

    ![Figure 7-25 Connection diagram of the whole system](<RK_7020_Linux.assets/p104_img1.png>){#fig-7-25 width=92%}

    Once everything is connected, add the pin constraints, which are not described here. After that, generate the bitstream and export the XSA; the option to include the bitstream must be selected when exporting the XSA.

## 7.2 PetaLinux Configuration {#ch7-s2}

This experiment is again a modification of the PetaLinux project from the previous experiments, so their content has to be mastered first.

1.  Create a new PetaLinux project from the XSA file exported in [the previous section](#ch7-s1) and enter the PetaLinux configuration, as shown below:

    ![Figure 7-26 Entering the PetaLinux configuration](<RK_7020_Linux.assets/p104_img2.png>){#fig-7-26 width=92%}

2.  Configure the paths of the offline build packages and so on. The procedure is the same as in the previous chapters and is not described in detail. If in doubt, refer to [Chapter 2](#ch2) for the complete project creation procedure.

[]{#p105}

## 7.3 Configuring the Linux Kernel {#ch7-s3}

1.  Run the following command to configure the Linux kernel.

    Command:

    ```bash
    petalinux-config -c kernel
    ```

    ![Figure 7-27 Configuring the Linux kernel](<RK_7020_Linux.assets/p105_img1.jpg>){#fig-7-27 width=92%}

    Entering the Linux kernel configuration usually takes a very long time; just wait.

    **Note:** be sure to configure the offline build packages before configuring the kernel. Otherwise it takes an extremely long time, and entering the kernel configuration may even fail.

    ![Figure 7-28 The Linux kernel configuration menu](<RK_7020_Linux.assets/p105_img2.png>){#fig-7-28 width=80%}

2.  In the window that opens, go to Device Drivers → Graphics support and select each of the following five items, as shown below:

    ```text
    Xilinx DRM KMS Driver
    Xilinx DRM KMS bridge
    Digilent DRM Driver
    Xilinx DRM PL display driver
    Xilinx DRM VTC Driver
    ```

    []{#p106}

    ![Figure 7-29 Selecting the Xilinx and Digilent DRM drivers](<RK_7020_Linux.assets/p106_img1.jpg>){#fig-7-29 width=76%}

    ![Figure 7-30 Configuring the HDMI driver](<RK_7020_Linux.assets/p106_img2.jpg>){#fig-7-30 width=76%}

3.  In Device Drivers → Graphics support → Frame buffer Devices, select "Support for frame buffer devices" and press y.

    []{#p107}

    ![Figure 7-31 Configuring the frame buffer](<RK_7020_Linux.assets/p107_img1.jpg>){#fig-7-31 width=92%}

4.  In Device Drivers → Graphics support → Console display driver support, select "Framebuffer Console support" and press y.

    ![Figure 7-32 Configuring the framebuffer console](<RK_7020_Linux.assets/p107_img2.jpg>){#fig-7-32 width=92%}

5.  In Device Drivers → Common Clock Framework, select "Digilent axi\_dynclk Driver" and press y.

    []{#p108}

    ![Figure 7-33 Configuring the clock](<RK_7020_Linux.assets/p108_img1.jpg>){#fig-7-33 width=84%}

6.  Save and exit.

    ![Figure 7-34 Kernel configured successfully](<RK_7020_Linux.assets/p108_img2.jpg>){#fig-7-34 width=83%}

[]{#p109}

## 7.4 Writing the Device Tree {#ch7-s4}

A device tree is formatted text that describes device information; its structure is similar to XML and JSON. Each driver requires different device tree nodes. Developers who have not worked with device trees before need time to get familiar with them and will master them gradually through repeated use.

1.  Open the file named `system-user.dtsi` in the PetaLinux project, as shown below:

    ![Figure 7-35 Opening the device tree](<RK_7020_Linux.assets/p109_img1.png>){#fig-7-35 width=92%}

2.  Set the contents of the device tree as follows:

    ```dts
    /include/ "system-conf.dtsi"

    / {
        model = "Zynq RIGUKE Development Board";
        compatible = "riguke,zynq", "xlnx,zynq-7000";
        aliases {
            ethernet0 = "&gem0";
            serial0 = "&uart0";
        };

        usb_phy0: usb_phy@0 {
            compatible = "ulpi-phy";
            #phy-cells = <0>;
            reg = <0xe0002000 0x1000>;
            view-port = <0x0170>;
            drv-vbus;
        };
    };

    &i2c0 {
        clock-frequency = <100000>;
    };

    &usb0 {
        dr_mode = "host";
        usb-phy = <&usb_phy0>;
    };

    &sdhci0 {
        u-boot,dm-pre-reloc;
    };

    &uart0 {
        u-boot,dm-pre-reloc;
    };

    &flash0 {
        compatible = "micron,m25p80", "w25q256", "spi-flash";
    };

    &gem0 {
        phy-handle = <&ethernet_phy>;
        ethernet_phy: ethernet-phy@1 {
            reg = <1>;
            device_type = "ethernet-phy";
        };
    };

    &amba_pl {
        digilent_hdmi {
            compatible = "digilent,hdmi";

            clocks = <&axi_dynclk_0>;
            clock-names = "clk";

            digilent,edid-i2c = <&i2c0>;
            digilent,fmax = <150000>;

            port@0 {
                #address-cells = <1>;
                #size-cells = <0>;

                hdmi_ep: endpoint {
                    remote-endpoint = <&pl_disp_ep>;
                };
            };
        };

        xlnx_pl_disp {
            compatible = "xlnx,pl-disp";
            dmas = <&axi_vdma_0 0>;
            dma-names = "dma0";

            xlnx,vformat = "RG24";
            xlnx,bridge = <&v_tc_0>;

            port@0 {
                reg = <0>;
                pl_disp_ep: endpoint {
                    remote-endpoint = <&hdmi_ep>;
                };
            };
        };
    };

    &axi_dynclk_0 {
        compatible = "dglnt,axi-dynclk";
        #clock-cells = <0>;
        clocks = <&clkc 15>;
    };

    &v_tc_0 {
        compatible = "xlnx,bridge-v-tc-6.1";
        xlnx,pixels-per-clock = <1>;
    };
    ```

    []{#p110}

    []{#p111}

    After modifying the device tree, build U-Boot, the kernel, the root file system, the device tree and so on.

3.  When the build is complete, go to the `images/linux` folder (sic: "image/linux" in the original) of the project and run the command below to generate the BOOT file. Mind the spaces and hyphens. This time PL resources are used, so pay attention to the packaging command.

    Command:

    ```bash
    petalinux-package --boot --fsbl --fpga --u-boot --force
    ```

    []{#p112}

    ![Figure 7-36 Output of packaging the project](<RK_7020_Linux.assets/p112_img1.jpg>){#fig-7-36 width=92%}

    ![Figure 7-37 The packaged output files](<RK_7020_Linux.assets/p112_img2.jpg>){#fig-7-37 width=92%}

## 7.5 Results {#ch7-s5}

Copy the files shown in [Figure 7-37](#fig-7-37) to the SD card, connect the HDMI interface of the RK 7020 to a display, and start the development board. After a while the display shows the following:

[]{#p113}

![Figure 7-38 Display output](<RK_7020_Linux.assets/p113_img1.jpg>){#fig-7-38 width=92%}

[]{#p114}

# Chapter 8. SD Card Root File System {#ch8}

In the previous tutorials we learned how to use PetaLinux to customize an embedded Linux system and how to drive an HDMI display. In this experiment we build a system whose root file system resides on the SD card. Creating a root file system is fairly complex and is not covered in this chapter; you can directly use the root file system generated by the PetaLinux project, or the ready-made Debian root file system.

Because the root file system is fairly large, it does not fit into the QSPI flash and can only be placed on the SD card or in the eMMC, so PetaLinux has to be configured accordingly.

This experiment is again a modification based on the Vivado project of the earlier HDMI experiment. The HDMI-related PetaLinux configuration is not repeated in this chapter; if anything is unclear, refer to the configuration in [Chapter 7](#ch7).

## 8.1 PetaLinux Configuration {#ch8-s1}

1.  Reconfigure PetaLinux with the following command:

    Command:

    ```bash
    petalinux-config
    ```

    ![Figure 8-1 Reconfiguring PetaLinux](<RK_7020_Linux.assets/p114_img1.jpg>){#fig-8-1 width=80%}

2.  In Image Packaging Configuration → Root filesystem type, select SD card (the "EXT4 (SD/eMMC/SATA/USB)" item in [Figure 8-2](#fig-8-2)) to place the root file system on the SD card.

    []{#p115}

    ![Figure 8-2 Configuring the root file system to reside on the SD card](<RK_7020_Linux.assets/p115_img1.jpg>){#fig-8-2 width=82%}

    When the configuration is finished, save and exit.

3.  Configure the Linux kernel. In Networking support → Wireless, first select "cfg80211 - wireless configuration API", then select "Generic IEEE 802.11 Networking Stack (mac80211)".

    ![Figure 8-3 Configuring the networking options](<RK_7020_Linux.assets/p115_img2.jpg>){#fig-8-3 width=79%}

4.  In Device Drivers → Network device support → Wireless LAN → Realtek rtlwifi family of devices, select "Realtek RTL8192CU/RTL8188CU USB Wireless Network Adapter".

    []{#p116}

    ![Figure 8-4 Configuring the USB network driver](<RK_7020_Linux.assets/p116_img1.jpg>){#fig-8-4 width=75%}

5.  Configure the USB camera driver. In Device Drivers → Multimedia support → Media drivers → Media USB Adapters, enable "USB Video Class (UVC)".

    ![Figure 8-5 Configuring the USB camera](<RK_7020_Linux.assets/p116_img2.jpg>){#fig-8-5 width=74%}

    []{#p117}

    When the configuration is finished, save and exit. Then, after modifying the device tree, build U-Boot, the kernel, the root file system, the device tree and so on.

6.  When the build is complete, go to the `image/linux` (sic: `images/linux`) folder of the project and run the command below to generate the BOOT file. Mind the spaces and hyphens. Since PL-side resources are used this time, pay attention to the packaging command, which is as follows:

    Command:

    ```bash
    petalinux-package --boot --fsbl --fpga --u-boot --force
    ```

    ![Figure 8-6 Project packaging output](<RK_7020_Linux.assets/p117_img1.jpg>){#fig-8-6 width=76%}

## 8.2 Creating the SD Card File System {#ch8-s2}

Creating the SD card file system destroys the contents of the SD card, so make a backup first.

1.  Insert the development board's SD card into a card reader, then plug the reader into a USB port of the computer. Once it is connected to Linux, type "disk" in the Ubuntu search box; the Disks icon appears, as shown in the figure below:

    ![Figure 8-7 Searching for Disks](<RK_7020_Linux.assets/p117_img2.jpg>){#fig-8-7 width=92%}

2.  Click the Disks icon to open the "Disks" window. In this experiment the SD card already has one partition, named FAT; here it has to be repartitioned.

    []{#p118}

    ![Figure 8-8 SD card partitions](<RK_7020_Linux.assets/p118_img1.png>){#fig-8-8 width=92%}

3.  Select each partition and click the delete partition icon below it, until all partitions are deleted.

    ![Figure 8-9 Deleting the SD card partitions](<RK_7020_Linux.assets/p118_img2.png>){#fig-8-9 width=92%}

    []{#p119}

    ![Figure 8-10 SD card after the partitions are deleted](<RK_7020_Linux.assets/p119_img1.png>){#fig-8-10 width=92%}

4.  Click the add partition icon to add the first partition. In this experiment enter 5 GB, with the format FAT. This partition stores the ZYNQ boot files BOOT.bin, image.ub and boot.scr, and is named FAT.

    ![Figure 8-11 Adding an SD card partition](<RK_7020_Linux.assets/p119_img2.png>){#fig-8-11 width=92%}

    ![Figure 8-12 Setting the FAT partition to 5 GB](<RK_7020_Linux.assets/p119_img3.png>){#fig-8-12 width=60%}

    []{#p120}

    ![Figure 8-13 Formatting the FAT partition](<RK_7020_Linux.assets/p120_img1.jpg>){#fig-8-13 width=92%}

5.  Create the second partition, which stores the root file system, with the format EXT4 and the name EXT.

    ![Figure 8-14 Adding the second partition](<RK_7020_Linux.assets/p120_img2.png>){#fig-8-14 width=92%}

    ![Figure 8-15 Size of the second partition](<RK_7020_Linux.assets/p120_img3.png>){#fig-8-15 width=59%}

    []{#p121}

    ![Figure 8-16 Formatting the EXT partition](<RK_7020_Linux.assets/p121_img1.jpg>){#fig-8-16 width=60%}

6.  After the partitions are created, reinsert the SD card. The system mounts the partitions automatically and a window pops up, as shown in the figure below:

    ![Figure 8-17 Partitions mounted automatically](<RK_7020_Linux.assets/p121_img2.png>){#fig-8-17 width=92%}

## 8.3 Synchronizing the Root File System to the EXT Partition of the SD Card {#ch8-s3}

### 8.3.1 Using the Root File System Generated by the PetaLinux Project {#ch8-s3-1}

1.  Enter the extraction command below to extract the root file system to the EXT4 partition of the SD card. **Note that the format of the extraction command must match the tutorial. "/media/riguke/EXT" is the path of the SD card's EXT partition in the current Linux environment; if you have not followed the tutorial exactly, yours may be different, so change it according to your actual situation. For the PetaLinux project path "\<petalinuxpath\>", you need to fill in the complete path that precedes your images directory.**

    []{#p122}

    Command:

    ```bash
    sudo tar -zxvf \
    /home/riguke/petalinux_prj/07_Debian/debian_system/images/linux/rootfs.tar.gz \
    -C /media/riguke/EXT/
    ```

    ![Figure 8-18 Synchronizing the root file system of the PetaLinux project to the EXT partition of the SD card](<RK_7020_Linux.assets/p122_img1.png>){#fig-8-18 width=92%}

2.  Enter `sudo sync` in the terminal window to flush the cached data to the card. The synchronization may take a fairly long time.

3.  Copy BOOT.bin, boot.scr and image.ub to the FAT partition of the SD card.

    ![Figure 8-19 Copying the boot images to the FAT partition](<RK_7020_Linux.assets/p122_img2.jpg>){#fig-8-19 width=92%}

4.  []{#p123}Set the development board to SD card boot mode, connect the terminal tool, and start the board. A normal boot looks as shown in the figure below:

    ![Figure 8-20 Normal boot](<RK_7020_Linux.assets/p123_img1.png>){#fig-8-20 width=92%}

    Since this is a brand-new system, there are no files in the current user's directory, so `ls` returns nothing. Do not take this as a sign that something is wrong; you can go to the root directory and have a look. The same applies to the later systems.

### 8.3.2 Using the Debian Root File System {#ch8-s3-2}

1.  First, clear the existing files from the SD card. For the FAT partition, deleting directly in the graphical interface is faster. The EXT partition has to be cleared with a command (make sure that the current path is in the EXT partition!!! It is recommended to right-click directly in the EXT partition and open a terminal there):

    Command:

    ```bash
    sudo rm -rf *
    ```

    ![Figure 8-21 Clearing the contents of the EXT partition](<RK_7020_Linux.assets/p123_img2.jpg>){#fig-8-21 width=89%}

2.  Copy the archive of the Debian root file system from the provided materials to the Linux host.

    ![Figure 8-22 Copying the Debian root file system to the Linux host](<RK_7020_Linux.assets/p123_img3.png>){#fig-8-22 width=92%}

3.  []{#p124}Enter the extraction command `sudo tar -xzvf debain_rootfs.tar.gz -C /media/riguke/EXT/` (sic: the file is named `debian_rootfs.tar.gz` in [Figure 8-22](#fig-8-22); use the actual name of your archive) to extract the file system. The path after the `-C` option is the path of the EXT partition. The extraction may take a few minutes. Pay attention to how the archive is extracted: `/media/riguke/EXT/` (shown in red in the original) is the location of the EXT partition of your own SD card. The result of the extraction is shown in the figure below:

    Command:

    ```bash
    sudo tar -xzvf debain_rootfs.tar.gz -C /media/riguke/EXT/
    ```

    ![Figure 8-23 Extracting the file system to the EXT partition of the SD card](<RK_7020_Linux.assets/p124_img1.jpg>){#fig-8-23 width=92%}

4.  Enter the `sync` command and wait for the system to synchronize the extracted files to the SD card. This takes a while; when the command prompt appears again in the command line, the synchronization is finished.

    ![Figure 8-24 Synchronizing the root file system](<RK_7020_Linux.assets/p124_img2.jpg>){#fig-8-24 width=77%}

5.  Copy BOOT.bin, iamge.ub (sic: image.ub) and boot.scr to the FAT32 partition (the first partition) of the SD card, set the development board to SD card boot mode, plug in an HDMI display, and start the board. The files were already copied in the previous section, so this copying can be skipped.

6.  When the SD card is ready, insert it into the SD card slot of the development board. Connect the USB serial cable and the HDMI display. After the development board is powered on, the Debian desktop appears on the HDMI display. In the serial terminal we can also watch the operating system boot: Linux starts after U-Boot has run. Account: root, password: root.

    []{#p125}

    ![Figure 8-25 Debian desktop](<RK_7020_Linux.assets/p125_img1.jpg>){#fig-8-25 width=92%}

    ![Figure 8-26 Terminal output](<RK_7020_Linux.assets/p125_img2.png>){#fig-8-26 width=92%}

[]{#p126}

# Chapter 9. Creating a Linux System That Boots from QSPI Flash {#ch9}

In all the previous tutorials Linux was booted from the SD card. This experiment explains how to use PetaLinux to create a Linux system that boots from QSPI flash.

A BSP package was created in the earlier HDMI tutorial, and we can use that project directly here. Later on, if you need to create a new project whose configuration differs little from that of an earlier one, you can simply reuse the earlier project. This avoids repeated compilation and speeds up the build.

To become familiar with the flow, we nevertheless configure the PetaLinux project from scratch here.

## 9.1 PetaLinux Configuration {#ch9-s1}

1.  After creating the new project, configure the PetaLinux project. In Subsystem AUTO Hardware Settings → Flash Settings → Primary Flash, select the flash device to be used.

    ![Figure 9-1 Selecting the flash device to be used](<RK_7020_Linux.assets/p126_img1.jpg>){#fig-9-1 width=80%}

2.  The QSPI flash partitions can be changed in Subsystem AUTO Hardware Settings → Flash Settings. Adjust the sizes as shown in the figure below. Note: the default **load address** of U-Boot is 0x9C0000.

    []{#p127}

    ![Figure 9-2 Partition settings of the QSPI flash](<RK_7020_Linux.assets/p127_img1.jpg>){#fig-9-2 width=79%}

    ![Figure 9-3 Configuring the space occupied by each file in the QSPI flash](<RK_7020_Linux.assets/p127_img2.png>){#fig-9-3 width=79%}

    Note: if qspi-kernel is missing, you can click name, enter the name, and configure the size.

    - The boot partition stores the .bit file that describes the FPGA, U-Boot, the FSBL, the device tree .dtb and other files. It must be larger than the total size of these files; change it according to the actual situation.
    - The bootenv partition stores the U-Boot environment variables; change it according to the actual situation.
    - The kernel partition stores image.ub. It only needs to be larger than image.ub; change it according to the actual situation.
    - The bootscr partition stores boot.scr. It only needs to be larger than boot.scr; change it according to the actual situation.
    - Also note that the total size of all packaged files must not exceed the size of the flash.

3.  []{#p128}In u-boot Configuration → u-boot script configuration → QSPI/OSPI image offsets, change the "QSPI/OSPI fit image offset" option shown in the figure below. Set the offset to 0x9D0000, which places the image after the boot.scr file. It must match the addresses from the previous step.

    ![Figure 9-4 Setting the image offset address](<RK_7020_Linux.assets/p128_img1.jpg>){#fig-9-4 width=81%}

4.  In Image Packaging Configuration → Root filesystem type, select INITRAMFS to use a RAM-based root file system, which makes it easy to package the system and program it into the QSPI flash.

    ![Figure 9-5 Setting a RAM-based root file system](<RK_7020_Linux.assets/p128_img2.png>){#fig-9-5 width=81%}

5.  In Firmware Version Configuration you can change the Host name and other information. Change it as needed; the tutorial keeps it as it is.

    []{#p129}

    ![Figure 9-6 Changing the Host name as needed](<RK_7020_Linux.assets/p129_img1.jpg>){#fig-9-6 width=79%}

6.  After the build succeeds, generate BOOT.bin with the command below. The `--kernel` option packs the kernel into BOOT.bin.

    Command:

    ```bash
    petalinux-package --boot --u-boot --kernel --fsbl --fpga --force
    ```

## 9.2 Downloading to Flash and Verifying the Linux Boot {#ch9-s2}

1.  After the build is complete, copy BOOT.BIN and Zynq\_fsbl.elf (sic: zynq\_fsbl.elf), shown in the figure below, from the Linux environment to Windows, and use Vitis to download them to the flash. If Vitis is installed in the Linux environment, you can also download them from there directly.

    ![Figure 9-7 Copying the files in the red boxes to Windows and downloading them with Vitis](<RK_7020_Linux.assets/p129_img2.jpg>){#fig-9-7 width=83%}

2.  []{#p130}Start Vitis, select the two copied files in it, and download them directly to the flash, as shown in the figures below:

    ![Figure 9-8 Selecting Program Flash in Vitis](<RK_7020_Linux.assets/p130_img1.png>){#fig-9-8 width=67%}

    ![Figure 9-9 Selecting the two files copied from the Linux environment](<RK_7020_Linux.assets/p130_img2.png>){#fig-9-9 width=92%}

    []{#p131}

    After selecting the files, simply click Program and wait for the download to finish.

3.  When the download is complete, switch the RK ZYNQ 7020 to flash boot and watch the boot messages in the terminal. They are as follows:

    ![Figure 9-10 Booting Linux from QSPI flash](<RK_7020_Linux.assets/p131_img1.png>){#fig-9-10 width=92%}

With the experiment above, the Linux system has been successfully booted from flash.

Note: you can also download the BIN and elf files to the flash with a Bat script, as described in the Vitis experiment tutorial.

[]{#p132}

# Chapter 10. Displaying the Linux Command Line on the On-board LCD with PetaLinux {#ch10}

The SPI LCD is connected to the PL side of the RK 7020, so the Vivado project has to be reconfigured first; once that is done, the PetaLinux project is configured. The Linux command line is then displayed on the on-board LCD screen.

## 10.1 Creating the Vivado Project {#ch10-s1}

1.  The Vivado project created here adds SPI ports on the PL side to the initial PS-only Vivado project, so the saved TCL file can be used directly to restore the ZYNQ configuration quickly, which saves a great deal of configuration time. The restored project is shown in [Figure 10-1](#fig-10-1):

    ![Figure 10-1 Restoring the ZYNQ configuration](<RK_7020_Linux.assets/p132_img1.jpg>){#fig-10-1 width=55%}

2.  The original ZYNQ configuration already includes the UART, SD card and other peripherals, so they are not described in detail here. Because the screen interface is connected to the PL pins of the ZYNQ, the SPI function is used through EMIO (that is, the PS SPI controller is used, but its internal connections are mapped to the GPIO pins of the PL). Under MIO Configuration, tick SPI 0 and select EMIO, as shown in [Figure 10-2](#fig-10-2):

    ![Figure 10-2 Setting SPI0 to EMIO mode](<RK_7020_Linux.assets/p132_img2.png>){#fig-10-2 width=80%}

3.  []{#p133}Besides SPI, the screen driver needs 3 additional GPIO pins to control the reset (RES), D/C and LED signals, so 3 GPIO pins are added here. Select EMIO GPIO as the GPIO resource and set Width to 3 (because there are 3 IO pins), as shown in [Figure 10-3](#fig-10-3):

    ![Figure 10-3 Setting the EMIO width to 3](<RK_7020_Linux.assets/p133_img1.png>){#fig-10-3 width=92%}

4.  The project does not need the AXI function for now, so it can be disabled first.

    ![Figure 10-4 Disabling the AXI function](<RK_7020_Linux.assets/p133_img2.jpg>){#fig-10-4 width=92%}

5.  []{#p134}After completing the steps above, click "Run Block Automation", as shown in [Figure 10-5](#fig-10-5).

    ![Figure 10-5 Run Block Automation](<RK_7020_Linux.assets/p134_img1.jpg>){#fig-10-5 width=48%}

6.  In the diagram above, do the following for each of the IO ports: right-click GPIO\_0 and SPI\_0 and select Make External to bring the ports out.

    ![Figure 10-6 Bringing out the ports](<RK_7020_Linux.assets/p134_img2.jpg>){#fig-10-6 width=64%}

7.  Finally, create the hardware description. The top-level Verilog file of the design is now visible; open it and look at the pin signals, as shown in [Figure 10-7](#fig-10-7):

    ![Figure 10-7 Top-level Verilog file](<RK_7020_Linux.assets/p134_img3.png>){#fig-10-7 width=92%}

8.  The pins inside the box are the SPI and GPIO pins that were defined. SPI\_0\_0\_io0\_io is the MISO signal of the SPI, SPI\_0\_0\_io1\_io is the MOSI signal, SPI\_0\_0\_sck\_io is the SPI clock signal, SPI\_0\_0\_ss\_io, SPI\_0\_0\_ss1\_io and SPI\_0\_0\_ss2\_io are the CS signals of the three SPI groups, and GPIO\_0\_0\_tri\_io is the 3 GPIOs just defined (reset, D/C and LED).

    Translator's note: the original appears to have MISO and MOSI swapped. The following steps delete SPI\_0\_0\_io1\_io and keep SPI\_0\_0\_io0\_io as the data output, so io0 is MOSI and io1 is MISO. In the screenshots the extra chip selects are named SPI\_0\_0\_ss1\_o and SPI\_0\_0\_ss2\_o, and GPIO\_0\_0\_tri\_io is declared as \[1:0\], whereas a width of 3 gives \[2:0\], as in [Figure 10-10](#fig-10-10).

9.  The SPI LCD screen uses only one CS, so the extra CS signals are deleted. The screen actually uses only three signals of the SPI: data SDA, clock SCL and CS. Therefore only MOSI (SDA), SCK (SCL) and CS (SS) need to be brought out. Delete the signals at the boxed positions in [Figure 10-8](#fig-10-8):

    []{#p135}

    ![Figure 10-8 Deleting some of the definitions in the top level](<RK_7020_Linux.assets/p135_img1.png>){#fig-10-8 width=57%}

10. The internal IOBUF must be deleted as well (otherwise an error is reported because the external pin is not used), as shown in [Figure 10-9](#fig-10-9):

    ![Figure 10-9 Deleting the IOBUF](<RK_7020_Linux.assets/p135_img2.jpg>){#fig-10-9 width=82%}

11. Modify the GPIO and SPI pin definitions as shown in the figure below, then save (if a window pops up, enter the constraint file name in it and save). The pin constraints are shown in [Figure 10-10](#fig-10-10):

    ![Figure 10-10 IO constraints](<RK_7020_Linux.assets/p135_img3.png>){#fig-10-10 width=92%}

    Wait for the BIT file to be generated, then export the XSA file.

## 10.2 Configuration in PetaLinux {#ch10-s2}

1.  Create a new PetaLinux project. The process is the same as before, so it is not repeated here. Only the offline build packages need to be configured; nothing else has to be changed.

2.  []{#p136}Configure the Linux kernel with the following command:

    Command:

    ```bash
    petalinux-config -c kernel
    ```

    The kernel configuration interface takes a long time to appear; wait for it to open.

3.  Select Device Drivers → Graphics support → Frame buffer Devices and make sure that Support for frame buffer devices is enabled, as shown in [Figure 10-11](#fig-10-11):

    ![Figure 10-11 Enabling Support for frame buffer devices](<RK_7020_Linux.assets/p136_img1.jpg>){#fig-10-11 width=92%}

4.  Select Device Drivers, highlight Staging drivers and press the Y key on the keyboard to enable it, then press Enter to open it.

    ![Figure 10-12 Entering Staging drivers](<RK_7020_Linux.assets/p136_img2.jpg>){#fig-10-12 width=73%}

5.  Highlight Support for small TFT LCD display modules, press the Y key on the keyboard to enable it, then press Enter to open it.

    []{#p137}

    ![Figure 10-13 Entering Support for small TFT LCD display modules](<RK_7020_Linux.assets/p137_img1.jpg>){#fig-10-13 width=92%}

6.  Highlight FB driver for the ST7789V LCD Controller and press the Y key on the keyboard to enable it.

    ![Figure 10-14 Selecting FB driver for the ST7789V LCD Controller](<RK_7020_Linux.assets/p137_img2.jpg>){#fig-10-14 width=73%}

7.  To display the Linux penguin logo at boot, select Graphics support under Device Drivers and press the Y key on the keyboard at Bootup logo to enable it, as shown in [Figure 10-15](#fig-10-15):

    []{#p138}

    ![Figure 10-15 Selecting the boot logo](<RK_7020_Linux.assets/p138_img1.jpg>){#fig-10-15 width=72%}

8.  Enable the framebuffer console (fbcon) module in the kernel. If it is not enabled, the penguin will never be displayed, even if /dev/fb0 works, the driver is loaded and penguin logo support is configured, because there is no mechanism to "map" the console output to the screen.

    The PetaLinux search function shows where the framebuffer option is located:

    ![Figure 10-16 Finding the location of the framebuffer option](<RK_7020_Linux.assets/p138_img2.jpg>){#fig-10-16 width=79%}

    []{#p139}

    ![Figure 10-17 Enabling Framebuffer Console support](<RK_7020_Linux.assets/p139_img1.jpg>){#fig-10-17 width=81%}

9.  Finally, exit and save the Linux kernel configuration.

## 10.3 Writing the Device Tree {#ch10-s3}

For the LCD to work properly, the LCD entries must be added to the device tree. The location of the device tree has been given many times in the earlier tutorials; if you are not familiar with it, please refer back to them, as it is not repeated here. Add the following content to the device tree:

```dts
/include/ "system-conf.dtsi"
/ {
};
#include <dt-bindings/gpio/gpio.h>
&spi0 {
    st7789v@0 {
        status = "okay";
        compatible = "sitronix,st7789v";
        reg = <0>;
        spi-max-frequency = <20000000>;
        rotate =< 270>;
        spi-cpol;
        spi-cpha;
        rgb;
        fps =< 30>;
        buswidth = <8>;
        reset-gpios= <&gpio0 55 GPIO_ACTIVE_LOW>;
        dc-gpios   = <&gpio0 54 GPIO_ACTIVE_HIGH>;
        width      = <172>;
        height     = <320>;
        debug      = <0>;
        };
};
```

[]{#p140}

![Figure 10-18 Writing the device tree](<RK_7020_Linux.assets/p140_img1.jpg>){#fig-10-18 width=92%}

Once the device tree is written, build the project and wait for the build to finish.

## 10.4 Testing Command-Line Output on the SPI LCD {#ch10-s4}

When the PetaLinux project has been built and packaged, copy the Linux system to the SD card and insert the card into the SD card slot of the RK ZYNQ 7020. Then set the ZYNQ to boot from the SD card. Once the device has fully started, the serial terminal prints the current log, as shown in [Figure 10-19](#fig-10-19):

![Figure 10-19 Log output on the serial terminal](<RK_7020_Linux.assets/p140_img2.png>){#fig-10-19 width=92%}

After about 20 seconds of booting, the screen displays the Linux penguin boot logo and then the terminal command line, as shown in the figures below:

[]{#p141}

![Figure 10-20 The SPI display showing the Linux logo](<RK_7020_Linux.assets/p141_img1.jpg>){#fig-10-20 width=73%}

![Figure 10-21 The SPI display showing the terminal command line](<RK_7020_Linux.assets/p141_img2.jpg>){#fig-10-21 width=75%}

The command line shown here and the one on the serial port are not linked, so commands entered on the command line through the PC serial port are not shown on this screen. (A keyboard can be plugged into the USB HOST port to enter and display commands, but this chapter does not cover that; you are welcome to try it yourself.)

[]{#p142}

# Chapter 11. USB HOST Experiment in PetaLinux {#ch11}

This chapter describes how to use the USB resources under PetaLinux to implement the USB HOST function, and finally to detect and read a USB flash drive.

As in the previous chapter, the project is first created in Vivado; after that, the USB HOST project is built and implemented in PetaLinux.

## 11.1 Creating the Vivado Project {#ch11-s1}

The earlier chapters configured a basic PetaLinux project, including the pins of the USB peripheral. When configuring this project, use the TCL file to restore the base project quickly, then check that the configured PS pins match the pins in the schematic. On the ZYNQ settings page in the Block Design, enable the USB 0 resource, as shown in [Figure 11-1](#fig-11-1):

![Figure 11-1 Enabling the USB 0 resource on the PS side](<RK_7020_Linux.assets/p142_img1.png>){#fig-11-1 width=92%}

The reset of the USB PHY is connected to pin MIO 13, so the MIO function of the ZYNQ must also be enabled here. In the USB 0 RESET option below, tick MIO 13 and select active-low as the reset polarity. (The I2C function is not used, so the I2C reset option is removed.) See [Figure 11-2](#fig-11-2):

![Figure 11-2 Setting the USB PHY reset](<RK_7020_Linux.assets/p142_img2.png>){#fig-11-2 width=81%}

The other AXI bus and reset functions are not used, so they can be removed. The configuration with the AXI bus and resets removed is shown in [Figure 11-3](#fig-11-3):

![Figure 11-3 The configured ZYNQ IP core](<RK_7020_Linux.assets/p142_img3.jpg>){#fig-11-3 width=73%}

[]{#p143}

After configuration, since no PL resources are used, the XSA file can be generated directly in Vivado without generating a bitstream. This procedure has been used many times in the earlier tutorials, so it is not described in detail here.

## 11.2 Configuration in PetaLinux {#ch11-s2}

1.  Create a new PetaLinux project. The process is the same as before, so it is not repeated here. Only the offline build packages need to be configured; nothing else has to be changed.

2.  Add the USB driver to the Linux kernel. Compared with the content on the Xilinx Wiki website, the kernel configuration already includes everything required for USB HOST by default, so no additional configuration is needed. According to the Xilinx Wiki, if USB HOST mode has to be configured, the kernel should be set up as shown in [Figure 11-4](#fig-11-4):

    ![Figure 11-4 USB device tree configuration recommended in the Xilinx Wiki (sic: the screenshot shows kernel configuration options)](<RK_7020_Linux.assets/p143_img1.png>){#fig-11-4 width=92%}

3.  In PetaLinux 2023.1, the USB device tree configuration in the Linux kernel is set by default, so this device tree does not need to be configured and can be left unchanged. You can, however, enter the Linux kernel configuration to check it, using the following command:

    Command:

    ```bash
    petalinux-config -c kernel
    ```

    The Linux kernel configuration interface takes a long time to appear; wait for it to open. Find the USB configuration in the Linux device tree and check whether it is configured. It is normally left at the default, and there is no need to check it carefully.

4.  After the Linux kernel is configured, the device tree has to be written, mainly the entries for the USB PHY and the serial port. The content of the device tree is as follows:

    ```dts
    /include/ "system-conf.dtsi"

    / {
        model = "Zynq RIGUKE Development Board";
        compatible = "riguke,zynq", "xlnx,zynq-7000";
        aliases {
            ethernet0 = "&gem0";
            serial0 = "&uart0";
        };

        usb_phy0: usb_phy@0 {
            compatible = "ulpi-phy";
            #phy-cells = <0>;
            reg = <0xe0002000 0x1000>;
            view-port = <0x0170>;
            drv-vbus;
        };
    };

    &uart0 {
        u-boot,dm-pre-reloc;
    };

    &usb0 {
        dr_mode = "host";
        usb-phy = <&usb_phy0>;
    };
    ```

    []{#p144}

    ![Figure 11-5 Writing the USB device tree](<RK_7020_Linux.assets/p144_img1.png>){#fig-11-5 width=92%}

    Note that the USB node must be written in the device tree and USB must be set to host mode in that node; otherwise the ZYNQ may fail to detect the device.

5.  After the device tree is written, build the whole PetaLinux project, package it, and copy the Linux project to the SD card. These operations were described in detail in the earlier chapters on basic PetaLinux operations; if anything is unclear, go back to them to see how it is done.

## 11.3 USB HOST Function Test {#ch11-s3}

The test uses a 64 GB USB flash drive (any size will do; use whatever drive you have). The drive must be formatted as FAT32, but Windows cannot directly format a 64 GB drive as FAT32, so the formatting is done under Linux. An 8 GB area of the drive is formatted as FAT32.

1.  Plug the USB flash drive into the Linux system and search for Disks in Linux. The connected USB flash drive is then found; its size is 64 GB, as shown in [Figure 11-6](#fig-11-6):

    []{#p145}

    ![Figure 11-6 The connected USB flash drive](<RK_7020_Linux.assets/p145_img1.jpg>){#fig-11-6 width=92%}

2.  Create an 8 GB partition on the USB flash drive and select the type of the partition, as shown in the figures below:

    ![Figure 11-7 Allocating an 8 GB partition](<RK_7020_Linux.assets/p145_img2.png>){#fig-11-7 width=60%}

    ![Figure 11-8 Selecting the name and type of the partition](<RK_7020_Linux.assets/p145_img3.jpg>){#fig-11-8 width=59%}

    []{#p146}

    ![Figure 11-9 Space allocation on the USB flash drive completed](<RK_7020_Linux.assets/p146_img1.png>){#fig-11-9 width=92%}

3.  Then create two txt files in this partition for the test. Nothing needs to be written in them; they are empty files, as shown in [Figure 11-10](#fig-11-10):

    ![Figure 11-10 Creating the empty files](<RK_7020_Linux.assets/p146_img2.png>){#fig-11-10 width=92%}

4.  Boot the RK ZYNQ 7020 from the SD card and wait until Linux has started and the serial output is complete. Then plug the USB flash drive into the USB HOST port of the RK ZYNQ 7020, as shown in [Figure 11-11](#fig-11-11):

    ![Figure 11-11 Plugging the USB flash drive into the development board](<RK_7020_Linux.assets/p146_img3.jpg>){#fig-11-11 width=78%}

    []{#p147}

    After the USB flash drive is plugged into the development board, the serial port prints the following information, as shown in [Figure 11-12](#fig-11-12):

    ![Figure 11-12 Information printed on the serial port](<RK_7020_Linux.assets/p147_img1.png>){#fig-11-12 width=92%}

    The output above shows that the USB flash drive has been detected and that there are no hardware-level messages. The Unknown lines at the bottom concern the mounted partition and do not affect this experiment.

5.  In the serial terminal software, enter `sudo fdisk -l` to view the information about the USB flash drive, as shown in [Figure 11-13](#fig-11-13):

    ![Figure 11-13 Viewing the information about the USB flash drive](<RK_7020_Linux.assets/p147_img2.png>){#fig-11-13 width=92%}

    You can also enter `df -h` to see that the USB flash drive /dev/sda1 is mounted at /run/media/FAT-sda1.

    ![Figure 11-14 Viewing the current mount directory of the USB flash drive](<RK_7020_Linux.assets/p147_img3.png>){#fig-11-14 width=92%}

6.  []{#p148}Using the location of the USB flash drive shown above, enter `cd /run/media/FAT-sda1` to open the drive; `cd /dev/sda1` also opens it. If you are told that you do not have permission, use root mode, as shown in [Figure 11-15](#fig-11-15):

    Translator's note: `cd /dev/sda1` does not work, because /dev/sda1 is a block device; the screenshot shows the reply "Not a directory". Use the mount directory.

    ![Figure 11-15 Entering the USB flash drive directory](<RK_7020_Linux.assets/p148_img1.jpg>){#fig-11-15 width=92%}

7.  Then enter `ls` in the USB flash drive directory to list its contents. The two TXT files created earlier are visible, as shown in [Figure 11-16](#fig-11-16):

    ![Figure 11-16 Entering the USB flash drive directory](<RK_7020_Linux.assets/p148_img2.png>){#fig-11-16 width=92%}

    As the figure above shows, the folder contains two files, 1.txt and 2.txt, which match the TXT files created earlier.

8.  Create a USB directory in the mnt folder with the following command:

    Command:

    ```bash
    mkdir -p /mnt/USB
    ```

    The command produces no output in the terminal; it simply creates a directory named USB in mnt, as shown in [Figure 11-17](#fig-11-17):

    ![Figure 11-17 Creating a directory named USB](<RK_7020_Linux.assets/p148_img3.png>){#fig-11-17 width=92%}

9.  Mount /dev/sda1, that is, the USB flash drive, to the /mnt/USB folder with the following command:

    Command:

    ```bash
    mount /dev/sda1 /mnt/USB
    ```

    ![Figure 11-18 Mounting the USB flash drive to the /mnt/USB folder](<RK_7020_Linux.assets/p148_img4.png>){#fig-11-18 width=92%}

10. []{#p149}List the mount directory with `ls`. The files 1.txt and 2.txt are present, which proves that the mount succeeded, as shown in [Figure 11-19](#fig-11-19):

    ![Figure 11-19 The files of the USB flash drive seen in the mount directory](<RK_7020_Linux.assets/p149_img1.png>){#fig-11-19 width=92%}

11. Unmount the drive with the `umount` command. After that, `ls` no longer shows the files of the USB flash drive, which means that it was unmounted successfully, as shown in [Figure 11-20](#fig-11-20):

    ![Figure 11-20 Unmounting the USB drive and verifying the directory contents](<RK_7020_Linux.assets/p149_img2.jpg>){#fig-11-20 width=92%}

This concludes the verification of the USB HOST function of the development board with a USB flash drive. USB HOST can also be used with peripherals such as a mouse or keyboard; if you are interested, you can explore how to use them yourself.
