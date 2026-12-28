---
title: "RK-XCZU15EG Linux Development Tutorial"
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

| Version | Date       | Description     |
|---------|------------|-----------------|
| V0.1    | 2024.09.01 | Initial release |

[]{#p3}

*Original pages 3–4 contained the table of contents. It is replaced by the generated Contents at the start of this document (also available as PDF bookmarks).*

[]{#p4}

[]{#p5}

# Chapter 1. Customizing a Linux System with PetaLinux {#ch1}

Special reminder: the environment used in this tutorial was set up according to the tutorial "Xilinx Development Environment Installation Tutorial". Please set up your development environment according to that tutorial first. (Upgrade VMware to the latest version if possible. Ubuntu 16 is compatible with Vivado 2017, and Ubuntu 18 is compatible with Vivado 2020; please use Ubuntu 18 if at all possible.) This tutorial uses Ubuntu 18.

This chapter follows the official Xilinx tutorial "ug1144-petalinux-tools-reference-guide" and uses PetaLinux to build a basic Linux system.

## 1.1 Creating a PetaLinux Project {#ch1-s1}

1.  In the user's home directory, right-click and open a terminal, then create a working directory from the terminal. "\~" stands for the user's home directory; for example, if our user name is "hpeng", "\~" is equivalent to the path "/home/hpeng". The peta\_prj directory holds all PetaLinux projects, the linuxPsBase directory holds the PetaLinux project used in this chapter, and the hardware directory holds the hardware description file needed by the PetaLinux project of this chapter.

    Command:

    ```sh
    mkdir -p /opt/pkg/petalinux/2020.2
    ```

    (sic: the screenshot below shows the command actually used, `mkdir -p ~/peta_prj/linuxPsBase/hardware`)

    ![](<RK_15EG_Linux.assets/p5_img1.png>){width=92%}

    The folders for the PetaLinux project are then created in this path, as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p5_img2.png>){width=92%}

2.  Copy the file with the xsa extension exported from the Vivado project (that is, the hardware description file mentioned in step 1) to the hardware folder just created. (The xsa file is generated in the ps\_hello project of the Vitis source code package.)

    ![](<RK_15EG_Linux.assets/p5_img3.png>){width=92%}

3.  Go to the directory that holds the PetaLinux project (the one from step 1).

    Command:

    ```sh
    cd ~/Peat_Prj/linuxPsBase/
    ```

    ![](<RK_15EG_Linux.assets/p5_img4.png>){width=92%}

4.  Set the PetaLinux environment variables by running the command below. (The environment variables are valid only in the terminal that is currently open. All later PetaLinux-related commands must be entered in this terminal; if you close it, you have to run this command again.)

    []{#p6}

    Command:

    ```sh
    source /opt/pkg/petalinux/2020.2/settings.sh
    ```

    ![](<RK_15EG_Linux.assets/p6_img1.png>){width=92%}

5.  Use the "petalinux-create" command to create the PetaLinux project. The "-t" parameter specifies the type of item to create; here we are creating a project, so it is followed by "project". "-n" sets the project name to "petalinux", and the "--template" parameter creates the project from the "zynqMP" template.

    Command:

    ```sh
    petalinux-create -t project -n petalinux --template zynqMP
    ```

    ![](<RK_15EG_Linux.assets/p6_img2.png>){width=92%}

    The created project is shown below:

    ![](<RK_15EG_Linux.assets/p6_img3.png>){width=92%}

6.  Use the following command to go to the PetaLinux project directory.

    Command:

    ```sh
    cd ~/Peat_Prj/linuxPsBase/peatlinux/
    ```

    (sic: the project directory is named "peatlinux" here and in the screenshots, because the project in the screenshots was created with `-n peatlinux`)

    ![](<RK_15EG_Linux.assets/p6_img4.png>){width=92%}

7.  Use the "petalinux-config" command with the "--get-hw-description" parameter to configure the hardware information of the PetaLinux project. The "--get-hw-description" parameter is followed by the path of our hardware description file (the xsa file), that is, the path created in step 1. The two dots in "../hardware/" refer to the parent of the current working directory; in the current step it is equivalent to "\~/peta\_prj/linuxPsBase/hardware". Note: the hardware information directory (here "../hardware/") must contain one and only one xsa file.

    []{#p7}

    Command:

    ```sh
    petalinux-config --get-hw-description ../hardware/
    ```

    ![](<RK_15EG_Linux.assets/p7_img1.png>){width=92%}

    When this command has finished, the configuration screen shown below appears:

    ![](<RK_15EG_Linux.assets/p7_img2.png>){width=85%}

8.  In the configuration screen, use the up and down arrow keys to move the blue bar to "Auto Config Settings" and press Enter to open it. In the same way, use the arrow keys and the Enter key to select "Device tree autoconfig", "kernel autoconfig" and "u-boot autoconfig" in this screen, and press "Y" to enable each of them; a "\*" in front of an option shows that it is selected. Then use the left and right arrow keys to select "Save" in the menu at the bottom, and select "Exit" several times until you leave the configuration screen.

    ![](<RK_15EG_Linux.assets/p7_img3.png>){width=91%}

9.  After leaving the configuration screen, wait for the configuration to complete.

    []{#p8}

    ![](<RK_15EG_Linux.assets/p8_img1.png>){width=92%}

## 1.2 Setting Up Offline Builds {#ch1-s2}

By default, PetaLinux needs a network connection to download some resources when building a project. If the connection is poor, the build can be very slow or even fail. To solve this problem, you can download two offline resource packages in advance and then set up PetaLinux for offline builds.

The two resource packages are provided in the supplied files and can be used directly.

![](<RK_15EG_Linux.assets/p8_img2.png>){width=92%}

The two offline resource packages can also be obtained from the Xilinx website: <https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/embedded-design-tools/archive.html>. Download the two files marked with red boxes in the figure below. Be sure to download the files that match your PetaLinux version. We use PetaLinux 2020.2, so find and download these two files under the 2020.2 tab.

![](<RK_15EG_Linux.assets/p8_img3.png>){width=92%}

[]{#p9}

![](<RK_15EG_Linux.assets/p9_img1.png>){width=75%}

1.  Copy the resource packages to the virtual machine and extract them. Here they are extracted to /home/Downloads/petalinux\_offline\_pkg (sic: that is, \~/Downloads/petalinux\_offline\_pkg, as in the screenshot and the paths below).

    ![](<RK_15EG_Linux.assets/p9_img2.png>){width=92%}

2.  Open a terminal in the PetaLinux project and enter the command:

    Command:

    ```sh
    petalinux-config
    ```

    ![](<RK_15EG_Linux.assets/p9_img3.png>){width=92%}

    The following configuration screen opens:

    []{#p10}

    ![](<RK_15EG_Linux.assets/p10_img1.png>){width=74%}

3.  Select `Yocto Settings --->` at the bottom.

    ![](<RK_15EG_Linux.assets/p10_img2.png>){width=92%}

4.  In the `Yocto Settings --->` screen, deselect "Enable Network sstate feeds" and select "Enable BB NO NETWORK" (sic: the option name is missing in the original text; taken from the screenshot), so that the settings look as in the figure below:

    ![](<RK_15EG_Linux.assets/p10_img3.png>){width=92%}

5.  []{#p11}Set the path of the "sstate\_aarch64" package: select `Local sstate feeds settings --->`.

    ![](<RK_15EG_Linux.assets/p11_img1.png>){width=92%}

    In the next screen, simply press Enter.

    ![](<RK_15EG_Linux.assets/p11_img2.jpg>){width=78%}

    Then, in the pop-up window, enter the path of the extracted "sstate\_aarch64" package. Note: the part shown in red is the path on our own computer and must match your environment.

    The path to enter is:

    ```text
    /home/hpeng/Downloads/petalinux_offline_pkg/sstate_aarch64_2020.2/aarch64
    ```

    When the path is set, press Enter to select `< ok >`.

    ![](<RK_15EG_Linux.assets/p11_img3.png>){width=92%}

    []{#p12}

    The contents of this path are shown in the figure below:

    ![](<RK_15EG_Linux.assets/p12_img1.png>){width=92%}

6.  Set the path of the "downloads" package: first select `< Exit >` to return to the screen shown in the figure below, then select `Add pre-mirror url --->`.

    ![](<RK_15EG_Linux.assets/p12_img2.png>){width=92%}

    Change the existing path in this option to:

    ```text
    file:///home/hpeng/Downloads/petalinux_offline_pkg/downloads_2020.2/downloads
    ```

    Pay attention to the path and its format, then select `< ok >`.

    ![](<RK_15EG_Linux.assets/p12_img3.png>){width=92%}

    The contents of this path are shown in the figure below:

    []{#p13}

    ![](<RK_15EG_Linux.assets/p13_img1.png>){width=92%}

7.  Select `< Save >`, then select `< Exit >` to leave the configuration screen.

    ![](<RK_15EG_Linux.assets/p13_img2.png>){width=92%}

## 1.3 Setting Up Local Kernel and U-Boot Source Code {#ch1-s3}

If you need to modify the kernel or U-Boot source code, you can set the project to use local kernel and U-Boot source code.

Xilinx provides ported versions of the kernel source code and the U-Boot source code, which can be downloaded from the Xilinx GitHub page: <https://github.com/Xilinx>.

Note: ① always use the version that matches your PetaLinux version; ② if several PetaLinux projects need to use local source code, each PetaLinux project needs its own separate copy of the kernel and U-Boot source code; otherwise, modifying the source code in one PetaLinux project affects the others.

[]{#p14}

![](<RK_15EG_Linux.assets/p14_img1.jpg>){width=70%}

The resource package we provide also contains the Xilinx kernel source code and U-Boot source code, which can be used directly.

1.  Copy the kernel source code and the U-Boot source code to the virtual machine and extract them. Here they are extracted to /home/Downloads/petalinux\_offline\_pkg, as shown in the figures below:

    ![](<RK_15EG_Linux.assets/p14_img2.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p14_img3.jpg>){width=92%}

    []{#p15}

    ![](<RK_15EG_Linux.assets/p15_img1.jpg>){width=92%}

2.  Open a terminal in the PetaLinux project and enter the command:

    Command:

    ```sh
    petalinux-config
    ```

    ![](<RK_15EG_Linux.assets/p15_img2.png>){width=92%}

    The following configuration screen opens:

    ![](<RK_15EG_Linux.assets/p15_img3.png>){width=92%}

3.  Set the path of the kernel source code: select `Linux Components Selection --->`.

    []{#p16}

    ![](<RK_15EG_Linux.assets/p16_img1.png>){width=92%}

    Then select `linux-kernel (linux-xlnx) --->` at the bottom.

    ![](<RK_15EG_Linux.assets/p16_img2.png>){width=92%}

    In the next screen, select `( ) ext-local-src` at the bottom.

    ![](<RK_15EG_Linux.assets/p16_img3.jpg>){width=92%}

    An additional line then appears at the bottom of the previous screen. Press Enter to select it.

    []{#p17}

    ![](<RK_15EG_Linux.assets/p17_img1.png>){width=92%}

    The kernel source path can now be set. Select the `() External linux-kernel local source path` option (sic: the option name is missing in the original text; taken from the screenshot) and enter the kernel source path:

    ```text
    /home/hpeng/Downloads/petalinux_offline_pkg/linux-xlnx-xilinx-v2020.2
    ```

    ![](<RK_15EG_Linux.assets/p17_img2.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p17_img3.png>){width=92%}

    Then select Ok.

    []{#p18}

    ![](<RK_15EG_Linux.assets/p18_img1.png>){width=92%}

    Then select `< Save >` to save the settings. (If you do not need to use the U-Boot source code, select `< Exit >` to leave the configuration screen.)

4.  Set the path of the U-Boot source code: continuing from the previous steps, select `< Exit >` to return to the screen shown in the figure below and select `u-boot(u-boot-xlnx) --->`.

    ![](<RK_15EG_Linux.assets/p18_img2.png>){width=92%}

    Select `( ) ext-local-src`.

    ![](<RK_15EG_Linux.assets/p18_img3.png>){width=92%}

    Then select the additional line `External u-boot local source settings --->`.

    []{#p19}

    ![](<RK_15EG_Linux.assets/p19_img1.png>){width=92%}

    Select `() External u-boot local source path` and set the U-Boot source path:

    ```text
    /home/hpeng/Downloads/petalinux_offline_pkg/u-boot-xlnx-xilinx-v2020.2
    ```

    ![](<RK_15EG_Linux.assets/p19_img2.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p19_img3.png>){width=92%}

    Then select `< Save >` followed by `< Exit >` to leave the configuration screen.

    []{#p20}

    ![](<RK_15EG_Linux.assets/p20_img1.png>){width=92%}

## 1.4 Modifying the Device Tree and Building the PetaLinux Project {#ch1-s4}

![](<RK_15EG_Linux.assets/p20_img2.png>){width=92%}

1.  In the folder path in the figure above, "Home/peta\_prj\_linuxPsBase" is the path we created with the mkdir command; the path from "petalinux" onwards and the files in it were generated by the petalinux-create command. Go to the path /home/hpeng/peta\_prj/linuxPsBase/petalinux/project-spec/meta-user/recipes-bsp/device-tree/files. The two files with the dtsi extension in it are custom device tree files that PetaLinux generated for us. We can edit these two device tree files to suit our needs, either both of them or just one. In this tutorial we choose to edit system-user.dtsi. Double-click the file to open it and change it to the following:

    ```dts
    /include/ "system-conf.dtsi"
    / {
    };
    /* SD */
    &sdhci1 {
    disable-wp;
    no-1-8-v;
    };
    /* USB */
    &dwc3_0 {
    status = "okay";
    dr_mode = "host";
    };
    ```

    []{#p21}

    ![](<RK_15EG_Linux.assets/p21_img1.png>){width=92%}

2.  Enter the following command to build the PetaLinux project:

    Command:

    ```sh
    petalinux-build
    ```

    Note: if offline builds have not been set up, the Ubuntu system must have a network connection for this step, because PetaLinux needs to download some source code from GitHub. The start of the build is shown in the figure below:

    ![](<RK_15EG_Linux.assets/p21_img2.png>){width=92%}

    When the build is complete, the terminal looks as shown in the figure below:

    []{#p22}

    ![](<RK_15EG_Linux.assets/p22_img1.png>){width=92%}

## 1.5 Generating the BOOT File {#ch1-s5}

1.  Open a terminal and use the following command to go to the output directory of the PetaLinux build above.

    Command:

    ```sh
    cd Peat_Prj/linuxPsBase/peatlinux/images/linux/
    ```

    ![](<RK_15EG_Linux.assets/p22_img2.png>){width=92%}

2.  Use the `petalinux-package --boot` command to package the BOOT.bin file. The `--u-boot` parameter includes all u-boot dependencies in BOOT.bin. `--fpga` includes the bit file in BOOT.bin (note: if your xsa file does not contain a bitstream, do not add this parameter). `--fsbl` includes the fsbl file in BOOT.bin. `--force` forces generation and overwrites a previously generated BOOT.BIN. Note that the parameters in this command all start with two hyphens.

    []{#p23}

    ![](<RK_15EG_Linux.assets/p23_img1.png>){width=92%}

3.  Go to the output directory of the PetaLinux project build. You can see the three files in the red boxes: BOOT.bin is the file we have just generated, and the other two were generated by the `petalinux-build` command.

    ![](<RK_15EG_Linux.assets/p23_img2.png>){width=92%}

## 1.6 Running Linux {#ch1-s6}

1.  Format the SD card as FAT32.

2.  Copy the three files obtained earlier, BOOT.bin, boot.scr and image.ub, to the SD card formatted in the previous step, then eject the SD card.

    []{#p24}

    ![](<RK_15EG_Linux.assets/p24_img1.png>){width=92%}

3.  Insert the SD card into the board.

    ![](<RK_15EG_Linux.assets/p24_img2.jpg>){width=82%}

4.  Set the board to SD card boot mode.

5.  Connect the serial cable to the "PS\_UART" port of the development board, open a serial terminal tool and power on the board. The serial port displays the following:

    ![](<RK_15EG_Linux.assets/p24_img3.png>){width=92%}

6.  []{#p25}In the serial terminal tool, enter the user name root and the password root to log in to the Linux system on the board. (The root file system created by PetaLinux is of the RAM type by default, so the file system cannot save files or settings; after a restart it returns to its initial state.)

    ![](<RK_15EG_Linux.assets/p25_img1.png>){width=92%}

## 1.7 Summary of the PetaLinux Workflow {#ch1-s7}

### PetaLinux working environment {.unnumbered .unlisted}

- Install the PetaLinux software

- "/bin/sh" must be bash; the system default may be dash, in which case it must be changed

- A PetaLinux project cannot be created in a shared folder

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

[]{#p26}

### Build the PetaLinux project {.unnumbered .unlisted}

`petalinux-build`

### Modify the PetaLinux configuration manually (these configuration files can be copied directly to other projects) {.unnumbered .unlisted}

- The directory `<plnx-proj-root>/project-spec/meta-user` holds the various files that can be configured manually

- The file `<plnx-proj-root>/project-spec/meta-user/recipes-bsp/u-boot/files/platform-top.h` is used to modify the u-boot configuration

- The files "system-user.dtsi" and "pl-custom.dtsi" in `<plnx-proj-root>/project-spec/meta-user/recipes-bsp/device-tree/files/` are used to customize the device tree

- The path `<plnx-proj-root>/project-spec/meta-user/recipes-kernel/linux/linux-xlnx/` holds the kernel configuration

- The path `<plnx-proj-root>/project-spec/meta-user/project-spec/meta-user/recipes-apps/` holds the apps (sic: "project-spec/meta-user" is repeated in the original)

### Clean PetaLinux {.unnumbered .unlisted}

If the PetaLinux build runs into problems, especially if it fails or keeps hanging after some settings have been changed, try the command `petalinux-build -x mrproper -f` to clean the previous build results.

## 1.8 Creating and Using BSP Packages {#ch1-s8}

With PetaLinux BSP packages we can quickly and easily provide our verified PetaLinux projects to others, or use PetaLinux projects verified by others. You only need to know two commands, one for creating and one for using a BSP package.

### Create a BSP package {.unnumbered .unlisted}

The following command creates a BSP package of the PetaLinux project in the current path of the open terminal:

Command:

```sh
petalinux-package --bsp -p ./peatlinux/ --output chapter1.bsp
```

The path after the `-p` parameter is the top-level path of the PetaLinux project and depends on the project name.

The `--output` parameter is followed by the name of the BSP package.

![](<RK_15EG_Linux.assets/p26_img1.png>){width=79%}

[]{#p27}

### Use a BSP package {.unnumbered .unlisted}

The following command creates a PetaLinux project from the BSP package in the current path of the open terminal:

Command:

```sh
petalinux-create -t project -n petalinux_bsp -s ./chapter1.bsp
```

The `-n` parameter is followed by the name of the PetaLinux project.

The `-s` parameter is followed by the path of the BSP package to use.

![](<RK_15EG_Linux.assets/p27_img1.png>){width=92%}

![](<RK_15EG_Linux.assets/p27_img2.png>){width=92%}

Note: if the project from which the BSP package was made builds successfully, a project created from that BSP package can also be built directly.

[]{#p28}

# Chapter 2. Adding a Boot-Time Autostart Script and User Files {#ch2}

When PetaLinux is used to create Linux, the default root file system is of the ramdisk type. A file system of this type is read-only: any change made to it is lost after the system is restarted. This chapter explains how to add the user's applications and data files to such a file system, and how to start a user application automatically at boot.

## 2.1 Preparation {#ch2-s1}

Use the PetaLinux project made in [Chapter 1](#ch1). Open a terminal in the project path and set the environment variables.

![](<RK_15EG_Linux.assets/p28_img1.png>){width=82%}

## 2.2 The Autostart Script {#ch2-s2}

1.  Enter the command below to create an application named "autostart" from the "install" template:

    Command:

    ```sh
    petalinux-create -t apps --template install --name autostart --enable
    ```

    ![](<RK_15EG_Linux.assets/p28_img2.png>){width=84%}

    []{#p29}

    When the application has been created, the path of its files is displayed, as shown in the red box in the figure above.

2.  Go to the directory of the application just created. Its contents are shown in the figure below:

    ![](<RK_15EG_Linux.assets/p29_img1.png>){width=92%}

3.  Open the autostart file in the files folder (not the .bb file in the figure above). This is a script file that originally prints the string "Hello Petalinux World". Change it to the following:

    ```sh
    #!/bin/sh
    echo "Hello RK 15EG World"
    USERHOOK_SD0=/media/sd-mmcblk0p1/autostart.sh
    USERHOOK_SD1=/media/sd-mmcblk1p1/autostart.sh
    if [ -f $USERHOOK_SD0 ]; then
    sh $USERHOOK_SD0 &
    fi
    if [ -f $USERHOOK_SD1 ]; then
    sh $USERHOOK_SD1 &
    fi
    ```

    The script first prints "Hello RK 15EG World". It then checks whether an "autostart.sh" script exists in the first partition of the SD card or the eMMC, and runs it if it does.

    ![](<RK_15EG_Linux.assets/p29_img2.png>){width=92%}

4.  Go back to the parent directory and edit the autostart.bb file as follows:

    ```bitbake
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
    RDEPENDS_${PN}_append += "bash"
    ```

    []{#p30}

    Its main job is to copy autostart to the init.d directory of the root file system and then set the permissions to 0755. `RDEPENDS_${PN}_append += "bash"` means that it depends on bash.

    ![](<RK_15EG_Linux.assets/p30_img1.png>){width=92%}

5.  Enter the command in the terminal to rebuild the PetaLinux project:

    []{#p31}

    ![](<RK_15EG_Linux.assets/p31_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p31_img2.png>){width=92%}

    Package BOOT.bin with the command below:

    Command:

    ```sh
    petalinux-package --boot --u-boot --fsbl --force
    ```

    []{#p32}

    ![](<RK_15EG_Linux.assets/p32_img1.png>){width=92%}

6.  Copy the three files BOOT.bin, boot.scr and image.ub to an SD card formatted as FAT. Also add an "autostart.sh" file to the SD card with the following contents:

    ```sh
    #!/bin/sh
    echo "chapter2 auto start test!!!\n"
    ```

    Then open a terminal in the SD card folder and use the following command to change the permissions of the "autostart.sh" file:

    ```sh
    chmod +x ./autostart.sh
    ```

    ![](<RK_15EG_Linux.assets/p32_img2.jpg>){width=92%}

7.  Eject the SD card, connect the serial port and boot the development board from this SD card. The result is shown below.

    []{#p33}

    ![](<RK_15EG_Linux.assets/p33_img1.png>){width=92%}

    As you can see, after the system starts it first prints "Hello RK 15EG World" and then outputs what is printed by the script we added to the SD card. We can modify the script added to the SD card and put custom content in it; this custom content is not reset when the system restarts.

[]{#p34}

# Chapter 3. The "hello world" Program {#ch3}

## 3.1 Program Code {#ch3-s1}

1.  Create a directory "app\_helloworld" in the path "/home/hpeng/peta\_prj/linuxPsBase" to hold the application of this chapter, as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p34_img1.png>){width=79%}

2.  Open a terminal in the app\_helloworld directory and use the following command:

    Command:

    ```sh
    touch main.c
    ```

    ![](<RK_15EG_Linux.assets/p34_img2.png>){width=92%}

3.  Edit the main.c file, enter the following contents and save it.

    ```c
    #include <stdio.h>
    int main(void)
    {
    printf("hello world\r\n");
    return 0;
    }
    ```

## 3.2 Compiling the Program for the Host {#ch3-s2}

1.  Use the following command in the terminal to compile the program. An executable file named "helloworld" is generated in the path "/home/hpeng/peta\_prj/linuxPsBase/app\_helloworld".

    Command:

    ```sh
    gcc -o helloworld main.c
    ```

    []{#p35}

    ![](<RK_15EG_Linux.assets/p35_img1.png>){width=92%}

2.  Enter the following command in the terminal to run the program directly. The message "hello world" is printed, which shows that the program runs correctly on the computer.

    ![](<RK_15EG_Linux.assets/p35_img2.png>){width=92%}

## 3.3 Cross-Compiling the ARM Program {#ch3-s3}

We have just used the "gcc" compiler to build a program that runs on the PC. However, the program ultimately has to run on the board, so we need to compile it with the ARM cross-compiler before it can run on the board.

Before cross-compiling, install the cross-compiler as described in chapter 10.4 of the ALIENTEK P5 development board tutorial, and use it as described in chapter 10.6.

1.  Use the following command to cross-compile the program and generate an executable for the board named "zynq\_app".

    []{#p36}

    Command:

    ```sh
    $CC main.c -o zynq_app
    ```

    ![](<RK_15EG_Linux.assets/p36_img1.png>){width=92%}

2.  Boot the development board with the Linux system customized with PetaLinux in [Chapter 1](#ch1), and copy the executable helloworld (sic: the screenshot shows zynq\_app) to the SD card as well.

    ![](<RK_15EG_Linux.assets/p36_img2.jpg>){width=92%}

3.  Connect the serial port, set the board to boot from the SD card and power it on.

4.  Enter the user name and password to log in to the Linux system. Because the autostart script was set up in [Chapter 2](#ch2), the Linux system runs it automatically after you enter the user name and password.

    ![](<RK_15EG_Linux.assets/p36_img3.png>){width=92%}

5.  Use the following command to find the path of the "zynq\_app" program.

    Command:

    ```sh
    find / -name zynq_app
    ```

    ![](<RK_15EG_Linux.assets/p36_img4.png>){width=61%}

6.  Run the program. The message "hello world" is printed, which shows that the program runs correctly on the board.

    Command:

    ```sh
    /media/sd-mmcblk1p1/zynq_app
    ```

    ![](<RK_15EG_Linux.assets/p36_img5.png>){width=67%}

[]{#p37}

# Chapter 4. NFS Service {#ch4}

During Linux driver development we can use NFS to mount the root file system, and write the root file system to the eMMC or NAND once development is complete. We therefore first need to install and start the NFS service in Ubuntu, using the following commands.

1.  Install the NFS service:

    Command:

    ```sh
    sudo apt install nfs-kernel-server
    ```

    ![](<RK_15EG_Linux.assets/p37_img1.png>){width=77%}

2.  Wait for the installation to complete. When it has finished, create a folder named "nfs" in the user's home directory:

    Command:

    ```sh
    mkdir /home/hpeng/nfs
    ```

    ![](<RK_15EG_Linux.assets/p37_img2.png>){width=69%}

3.  []{#p38}NFS must be configured before use. The directories that NFS allows to be mounted and their permissions are defined in the file /etc/exports. Use the following command to open the NFS configuration file /etc/exports:

    Command:

    ```sh
    sudo vi /etc/exports
    ```

    After opening /etc/exports, add the following at the end:

    ```text
    /home/hpeng/nfs *(rw,sync,no_root_squash)
    ```

    /home/hpeng/workspace/nfs (sic: /home/hpeng/nfs) is the NFS directory just created, that is, the output of the pwd command above. The \* means that access is allowed from all network segments, rw grants read and write permission, sync means that files are written to storage synchronously, and no\_root\_squash sets the permissions of NFS client users of the shared directory: if the client uses the root user, the client has root permissions for that shared directory.

    After the line has been added, /etc/exports looks as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p38_img1.png>){width=92%}

4.  Restart the NFS service:

    Command:

    ```sh
    sudo /etc/init.d/nfs-kernel-server restart
    ```

    ![](<RK_15EG_Linux.assets/p38_img2.png>){width=92%}

5.  Check the directories exported by the NFS server:

    Command:

    ```sh
    showmount -e
    ```

    ![](<RK_15EG_Linux.assets/p38_img3.png>){width=78%}

[]{#p39}

# Chapter 5. Controlling the LED with GPIO {#ch5}

## 5.1 The Device Tree Generated Automatically by PetaLinux {#ch5-s1}

The Linux kernel code already contains many drivers. We need to associate these drivers with the hardware on our board so that devices we can use are created in the system. The device tree is what we use to associate our devices with the drivers. When the Linux system is customized with the PetaLinux tools, PetaLinux automatically generates a number of device tree files after the build with "petalinux-bulid" (sic: `petalinux-build`). They are located in the path "components/plnx\_workspace/device-tree/device-tree" (sic: the path is missing in the original text; taken from the screenshot) of the PetaLinux project, as shown in the figure below:

![](<RK_15EG_Linux.assets/p39_img1.png>){width=92%}

Note: changes made to the files here have no effect.

"zynqmp.dtsi" is the device tree of the PS side, and "pl.dtsi" is the device tree of the PL side. (The xsa hardware description file used here contains no bitstream, that is, nothing is set up on the PL side in the Vivado project, so no "pl.dtsi" file was generated.) Open the zynqmp.dtsi file; in it you can find the GPIO device tree node of the PS side, as shown in the figure below:

![](<RK_15EG_Linux.assets/p39_img2.png>){width=92%}

[]{#p40}

## 5.2 The User-Modifiable Device Tree in PetaLinux {#ch5-s2}

If you need to modify the device tree, you can edit either of the two files "system-user.dtsi" and "pl-custom.dtsi" in the path "project-spec/meta-user/recipes-bsp/device-tree/files" of the PetaLinux project.

![](<RK_15EG_Linux.assets/p40_img1.png>){width=92%}

In this chapter we use GPIO. Because PetaLinux has already generated the GPIO device tree node of the PS side correctly, we do not need to make any changes here.

## 5.3 Creating the Project {#ch5-s3}

1.  Create a directory "app\_gpioled" in the path "/home/hpeng/peta\_prj/linuxPsBase" to hold the application of this chapter, as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p40_img2.jpg>){width=82%}

2.  Open a terminal in the path "/home/hpeng/peta\_prj/linuxPsBase/app\_gpioled" and use the following command to create a file named "gpio\_test.c":

    Command:

    ```sh
    touch gpio_test.c
    ```

    ![](<RK_15EG_Linux.assets/p40_img3.png>){width=88%}

    []{#p41}

    Edit this file and add the following code to it:

    ```c
    #include<stdio.h>
    #include<stdlib.h>
    #include<unistd.h>
    #include<fcntl.h>
    #include<stdbool.h>
    #define PS_LED_BASE 338
    #define PS_LED_INDEX 35
    #define PS_LED_ADDR (PS_LED_BASE+PS_LED_INDEX)
    void led_ctl_init(void)
    {
        int lGpioFd;
        char lCache[100];
        lGpioFd = open("/sys/class/gpio/export", O_WRONLY);
        if(lGpioFd < 0)
            {
                printf("open export fail\n");
                return;
        }
        int len = sprintf(lCache, "%d", PS_LED_ADDR);
        write(lGpioFd, lCache, len+1);
        close(lGpioFd);
        sprintf(lCache, "/sys/class/gpio/gpio%d/direction", PS_LED_ADDR);
        lGpioFd = open(lCache, O_RDWR);
        if (lGpioFd < 0)
        {
            printf("open direction fail\n");
            return;
        }
        write(lGpioFd, "out", 4);
        close(lGpioFd);
    }
    void led_ctl_on(bool isON)
    {
        int lGpioFd;
        char lCache[100];
        sprintf(lCache, "/sys/class/gpio/gpio%d/value", PS_LED_ADDR);
        lGpioFd = open(lCache, O_RDWR);
        if (lGpioFd < 0)
            {
                printf("open value fail\n");
                return;
            }
        if(isON)
            {
                write(lGpioFd, "1", 2);
            }
        else
            {
                write(lGpioFd, "0", 2);
            }
        close(lGpioFd);
    }
    int main()
    {
        led_ctl_init();
        printf("================start led ctrl==============\n");
        while(1)
        {
            led_ctl_on(true);
            printf("on\r\n");
            usleep(500000);
            led_ctl_on(false);
            printf("off\r\n");
            usleep(500000);
        }
        return 0;
    }
    ```

    []{#p42}

    (sic: this listing sets `PS_LED_INDEX` to 35, that is, MIO35; the description in [Section 5.4](#ch5-s4) and its screenshot use 26, that is, MIO26. Both pins drive a PS LED.)

    In the code, the main job of the "led\_ctl\_init()" function is to export the GPIO pin and initialize it as an output pin. The "led\_ctl\_on()" function drives the pin high or low to switch the LED on and off.

3.  Use the following command to set the environment variables and compile the code:

    Command:

    ```sh
    $CC gpio_test.c -o gpio_test
    ```

    []{#p43}

    ![](<RK_15EG_Linux.assets/p43_img1.png>){width=92%}

## 5.4 Running the Program {#ch5-s4}

1.  Boot the development board with the Linux system customized with PetaLinux in [Chapter 1](#ch1), and copy the executable gpio\_test to the SD card as well.

    ![](<RK_15EG_Linux.assets/p43_img2.png>){width=92%}

2.  Boot the development board from this SD card and enter the user name and password to log in to the system.

    ![](<RK_15EG_Linux.assets/p43_img3.png>){width=83%}

3.  View the GPIO-related device nodes as follows:

    Command:

    ```sh
    ls /sys/class/gpio/
    ```

    ![](<RK_15EG_Linux.assets/p43_img4.png>){width=83%}

    Here gpiochip338 is the GPIO controller of the PS side. 338 is also the starting number of the GPIO numbering; this starting value is determined by the Vivado project.

4.  The following command shows the pin label information, from which you can tell which GPIO group the GPIO controller controls.

    Command:

    ```sh
    cat /sys/class/gpio/gpiochip338/label
    ```

    ![](<RK_15EG_Linux.assets/p43_img5.png>){width=84%}

5.  The schematic shows that PS\_LED is connected to the pins MIO26 and MIO35. The example uses MIO26 for the demonstration.

    []{#p44}

    ![](<RK_15EG_Linux.assets/p44_img1.png>){width=92%}

6.  MIO 26 means that the offset of this pin within this GPIO group is 26, so the number we need to operate on is 338+26, which corresponds to the macro definitions in the code:

    ![](<RK_15EG_Linux.assets/p44_img2.png>){width=92%}

7.  Use the following command to find the path of the "gpio\_test" program.

    Command:

    ```sh
    find / -name gpio_test
    ```

    ![](<RK_15EG_Linux.assets/p44_img3.png>){width=60%}

8.  Run the "gpio\_test" program. The terminal starts printing messages, and PS\_LED starts blinking.

    ![](<RK_15EG_Linux.assets/p44_img4.png>){width=75%}

[]{#p45}

# Chapter 6. Qt and OpenCV Cross-Compilation Development Environment {#ch6}

Qt is a cross-platform C++ framework for developing graphical user interface applications; you can simply think of it as a library for graphics development. If we use the Qt library to develop applications with a user interface for the board, the Qt library has to be cross-compiled. OpenCV is a well-known video processing library, and many applications need the OpenCV library.

In the past, the Qt and OpenCV libraries had to be downloaded as source code and compiled by yourself, which was very troublesome. This chapter explains how to configure the OpenCV and Qt development environment with PetaLinux. This also shows the advantage of the PetaLinux development environment: a very complex problem can be solved with simple configuration.

## 6.1 Configuring the Root File System {#ch6-s1}

1.  Open a terminal in the PetaLinux project made or used in [Chapter 1](#ch1) or [Chapter 2](#ch2) of this tutorial and set the PetaLinux environment variables.

    ![](<RK_15EG_Linux.assets/p45_img1.png>){width=92%}

2.  Run the PetaLinux command to configure the rootfs:

    Command:

    ```sh
    petalinux-config -c rootfs
    ```

    []{#p46}

    ![](<RK_15EG_Linux.assets/p46_img1.png>){width=92%}

3.  Select Filesystem Packages → misc → gdb → gdb and gdbserver. gdb can be used to debug applications, and gdbserver allows applications to be debugged remotely over the network.

    ![](<RK_15EG_Linux.assets/p46_img2.png>){width=92%}

4.  Select Petalinux Package Groups → packagegroup-petalinux-matchbox to configure the matchbox desktop. Matchbox is a simple Linux desktop management system.

    []{#p47}

    ![](<RK_15EG_Linux.assets/p47_img1.png>){width=92%}

5.  Select Petalinux Package Groups → packagegroup-petalinux-opencv to configure the OpenCV library. The dev and dbg versions below it are not selected here; this does not affect running programs, and selecting them makes the file system very large.

    ![](<RK_15EG_Linux.assets/p47_img2.png>){width=92%}

6.  Select Petalinux Package Groups → packagegroup-petalinux-qt to configure the Qt library.

    ![](<RK_15EG_Linux.assets/p47_img3.png>){width=92%}

7.  Select Petalinux Package Groups → packagegroup-petalinux-v4lutils to configure the v4l tools. This is mainly a small video configuration tool for Linux that may be needed for video development.

    []{#p48}

    ![](<RK_15EG_Linux.assets/p48_img1.png>){width=92%}

8.  Select Petalinux Package Groups → packagegroup-petalinux-x11 to configure the X11 libraries.

    ![](<RK_15EG_Linux.assets/p48_img2.png>){width=92%}

9.  Select Filesystem Packages → libs → libmali-xlnx to configure the GPU library.

    ![](<RK_15EG_Linux.assets/p48_img3.png>){width=92%}

10. Select `< Save >` to save the configuration, then select `< Exit >` to leave the configuration screen, and build the PetaLinux project.

    []{#p49}

    ![](<RK_15EG_Linux.assets/p49_img1.png>){width=92%}

11. Package BOOT.bin.

    Command:

    ```sh
    petalinux-package --boot --u-boot --fsbl --force
    ```

12. Before building the SDK, the PetaLinux project must be allowed to access the network, and the virtual machine must be able to connect to the Internet. Use the "petalinux-config" command, go to the `Yocto Settings --->` screen (sic: the option name is missing in the original text; taken from the screenshot) and configure it as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p49_img2.png>){width=92%}

    Once the SDK has been built, this "allow online builds" setting can be changed back to the previous offline build state.

13. Use the following command to build the SDK.

    Command:

    ```sh
    petalinux-build --sdk
    ```

    []{#p50}

    ![](<RK_15EG_Linux.assets/p50_img1.png>){width=92%}

    If you encounter this error:

    ![](<RK_15EG_Linux.assets/p50_img2.jpg>){width=92%}

    restart the virtual machine and build the SDK again; that solves it. If your network connection is poor, you can also use the sdk.sh that we have built.

## 6.2 Installing the SDK {#ch6-s2}

1.  The generated sdk.sh file can be found in the "images/linux" path of the PetaLinux project. This file is fairly large and contains the cross-compiler, the root file system, various libraries and header files, so it is very useful. If you only do Linux application development, the sdk.sh file is all you need, and you can work without PetaLinux and Vitis.

    []{#p51}

    ![](<RK_15EG_Linux.assets/p51_img1.jpg>){width=92%}

2.  Run the SDK installer. It tells us that the default installation location is /opt/petalinux/2020.2; press Enter and then enter Y to install it in the default directory. When the installation is complete, use the command given in the prompt

    Command:

    ```sh
    source /opt/petalinux/2020.2/environment-setup-aarch64-xilinx-linux
    ```

    and the SDK is ready to use. The completed installation is shown in the figure below:

    ![](<RK_15EG_Linux.assets/p51_img2.png>){width=92%}

## 6.3 Setting Up the Qt Creator Cross-Compilation Environment {#ch6-s3}

1.  Run Qt Creator. If you cannot find the application shortcut, search for it.

    []{#p52}

    ![](<RK_15EG_Linux.assets/p52_img1.jpg>){width=92%}

2.  Click "Tools → Options". The window that opens is shown below.

    ![](<RK_15EG_Linux.assets/p52_img2.png>){width=92%}

3.  On the "Qt Versions" tab of the "Build & Run" option, click "Add...".

    ![](<RK_15EG_Linux.assets/p52_img3.png>){width=92%}

4.  Select the qmake file generated by the SDK build above; the path is "/opt/petalinux/2020.2/sysroots/x86\_64-petalinux-linux/usr/bin/qmake".

    []{#p53}

    ![](<RK_15EG_Linux.assets/p53_img1.png>){width=92%}

    After adding qmake, keep the default name unchanged.

5.  On the "Compilers" tab, click "Add..." and select "GCC → C".

    ![](<RK_15EG_Linux.assets/p53_img2.png>){width=92%}

6.  Change "Name" to "zynqMP\_GCC" and set "Compiler path" to "/opt/petalinux/2020.2/sysroots/x86\_64-petalinux-linux/usr/bin/aarch64-xilinx-linux/aarch64-xilinx-linux-gcc".

    []{#p54}

    ![](<RK_15EG_Linux.assets/p54_img1.png>){width=92%}

7.  On the "Compilers" tab, click "Add..." and select "GCC → C++". Change "Name" to "zynqMP\_C++" and set the path to "/opt/petalinux/2020.1/sysroots/x86\_64-petalinux-linux/usr/bin/aarch64-xilinx-linux/aarch64-xilinx-linux-g++" (sic: 2020.1; the SDK in this tutorial is installed in /opt/petalinux/2020.2).

    ![](<RK_15EG_Linux.assets/p54_img2.png>){width=92%}

8.  Click "Apply" to update the information.

    []{#p55}

    ![](<RK_15EG_Linux.assets/p55_img1.png>){width=92%}

9.  Select "Debuggers" and click "Add" to add a debugger. Change its name to "zynqMP\_gdb", set the path to "/opt/petalinux/2020.2/sysroots/x86\_64-petalinux-linux/usr/bin/aarch64-xilinx-linux/aarch64-xilinx-linux-gdb" and click "Apply".

    ![](<RK_15EG_Linux.assets/p55_img2.png>){width=92%}

10. On the "Kits" tab, click "Add" to add a new kit. Change "Name" to "zynqMP", set "Device type" to "Generic Linux Device", "Compiler C" to "zynqMP\_GCC", "Compiler C++" to "zynqMP\_C++", "Debugger" to "zynqMP\_gdb" and "Qt version" to "Qt 5.13.2(System)".

    []{#p56}

    ![](<RK_15EG_Linux.assets/p56_img1.png>){width=92%}

11. Click OK to finish configuring the kits.

## 6.4 Creating a Qt Test Project {#ch6-s4}

1.  Click File → New File or Project.

    ![](<RK_15EG_Linux.assets/p56_img2.png>){width=92%}

2.  For the project template, select "Application" → "Qt Widgets Application", then click "Choose...".

    ![](<RK_15EG_Linux.assets/p56_img3.png>){width=92%}

3.  Change Name to qt\_test; for the path, this experiment uses "/home/hpeng/work".

    []{#p57}

    ![](<RK_15EG_Linux.assets/p57_img1.png>){width=92%}

4.  Kit selection: select the zynqMP kit here.

    ![](<RK_15EG_Linux.assets/p57_img2.png>){width=92%}

5.  []{#p58}Click Next to continue.

    ![](<RK_15EG_Linux.assets/p58_img1.png>){width=92%}

6.  Click Finish to complete the project wizard.

    ![](<RK_15EG_Linux.assets/p58_img2.png>){width=92%}

7.  Double-click the mainwindow.ui file.

    ![](<RK_15EG_Linux.assets/p58_img3.png>){width=92%}

8.  []{#p59}Drag a Push Button onto the main window.

    ![](<RK_15EG_Linux.assets/p59_img1.png>){width=92%}

9.  Double-click the text to change the button text; drag the blue dots on the border to stretch the button.

    ![](<RK_15EG_Linux.assets/p59_img2.png>){width=92%}

10. []{#p60}Click the hammer icon at the bottom left to build the program.

    ![](<RK_15EG_Linux.assets/p60_img1.png>){width=92%}

11. In the build-qt\_test-ZYNQMP-Debug directory you can see that a file named qt\_test has been generated. This file is to be run on the board.

    ![](<RK_15EG_Linux.assets/p60_img2.png>){width=92%}

## 6.5 Running the Cross-Compiled Qt Program {#ch6-s5}

1.  Copy the BOOT.bin, boot.scr and image.ub obtained in [Section 6.1](#ch6-s1) to the SD card, and copy the executable qt\_test to the SD card as well.

    []{#p61}

    ![](<RK_15EG_Linux.assets/p61_img1.jpg>){width=92%}

2.  Connect the serial cable and the DP cable, boot the board and enter the user name and password to log in to the system.

    ![](<RK_15EG_Linux.assets/p61_img2.png>){width=92%}

    The monitor shows a simple matchbox desktop.

    ![](<RK_15EG_Linux.assets/p61_img3.jpg>){width=83%}

3.  Enter the following command in the serial terminal to set the environment variable for running the Qt library. (If X11 has not been configured, use the environment variable `export QT_QPA_PLATFORM=linuxfb`.)

    Command:

    ```sh
    export DISPLAY=:0.0
    ```

    ![](<RK_15EG_Linux.assets/p61_img4.png>){width=93%}

4.  []{#p62}Run the qt\_test program. The Qt program appears on the display.

    Command:

    ```sh
    /media/sd-mmcblk1p1/qt_test
    ```

    ![](<RK_15EG_Linux.assets/p62_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p62_img2.jpg>){width=84%}

5.  Press Ctrl + C on the keyboard in the serial terminal to stop the program.

[]{#p63}

# Chapter 7. Developing Linux Applications with Vitis {#ch7}

In this chapter we use the Vitis software in the Ubuntu environment to create a Linux application and then run it on the development board. This experiment needs the Linux runtime environment prepared in the chapter "[Qt and OpenCV Cross-Compilation Development Environment](#ch6)".

## 7.1 Creating a Linux Application with Vitis {#ch7-s1}

1.  Create a directory linux\_app in /home/hpeng/work to serve as the SDK workspace.

    ![](<RK_15EG_Linux.assets/p63_img1.png>){width=92%}

2.  Open a terminal in any directory and use the following commands to set the Vivado environment variables and run Vitis.

    Command:

    ```sh
    source /opt/Xilinx/Vivado/2020.2/settings64.sh
    vitis&
    ```

    ![](<RK_15EG_Linux.assets/p63_img2.png>){width=84%}

3.  Enter "/home/hpeng/work/linux\_app" for "workspace", then click the "launch" button at the bottom right.

    []{#p64}

    ![](<RK_15EG_Linux.assets/p64_img1.png>){width=92%}

4.  Click the X next to "Welcome" to close the welcome screen.

    ![](<RK_15EG_Linux.assets/p64_img2.png>){width=92%}

5.  []{#p65}Right-click an empty area of Explorer and select "New → Project…".

    ![](<RK_15EG_Linux.assets/p65_img1.png>){width=92%}

6.  Select "C Project", that is, a C language project, and click "Next".

    ![](<RK_15EG_Linux.assets/p65_img2.png>){width=92%}

7.  []{#p66}Enter "hello" as the project name, select "Xilinx ARM v8 Linux Executable" in the Others folder as the project type, then click "Finish".

    ![](<RK_15EG_Linux.assets/p66_img1.png>){width=70%}

8.  []{#p67}In this screen, simply click the "Finish" button.

    ![](<RK_15EG_Linux.assets/p67_img1.png>){width=61%}

9.  If the following message pops up, click "No".

    ![](<RK_15EG_Linux.assets/p67_img2.png>){width=92%}

10. Right-click in the "Explorer" window and select "New \> File".

    []{#p68}

    ![](<RK_15EG_Linux.assets/p68_img1.png>){width=85%}

    In the window that opens, enter the file name after "File name:"; here it is named "main.c". Then click "Finish".

    []{#p69}

    ![](<RK_15EG_Linux.assets/p69_img1.png>){width=75%}

11. Edit the main.c file and write a simple print statement:

    ```c
    #include<stdio.h>
    #include<stdlib.h>
    int main()
    {
    printf("hello RK 15EG!\n");
    return 0;
    }
    ```

12. Right-click the "hello" directory and select "Build Project" to build the project.

    []{#p70}

    ![](<RK_15EG_Linux.assets/p70_img1.png>){width=92%}

## 7.2 Running over an NFS Share {#ch7-s2}

1.  Boot the system from the SD card made in the chapter "[Qt and OpenCV Cross-Compilation Development Environment](#ch6)". Connect the serial cable to the development board and an Ethernet cable from the router to the PS\_ETH port of the board (the router must support automatic IP assignment), then power on. Mount the NFS share of the Linux host: 192.168.1.1 is the host address and must be changed to match your setup, /home/hpeng/nfs is the NFS shared directory, and /mnt is the mount path on the development board. The host and the development board must be on the same network segment. (Take special care that the parts shown in red match your actual setup.)

    Command:

    ```sh
    mount -t nfs -o nolock 192.168.0.1:/home/hpeng/nfs /mnt
    ```

    (sic: the text gives the host address as 192.168.1.1, and the screenshot below uses 192.168.1.1)

    ![](<RK_15EG_Linux.assets/p70_img2.png>){width=92%}

2.  Go to the "/mnt" directory and run hello.elf; "hello RK 15EG!" is printed.

    ![](<RK_15EG_Linux.assets/p70_img3.png>){width=49%}

[]{#p71}

# Chapter 8. SD Card Root File System {#ch8}

The default root file system type of PetaLinux is INITRAMFS, which cannot save files or settings. This chapter describes how to mount the root file system from the SD card to make an on-board Linux system that can save files and settings.

## 8.1 PetaLinux Configuration {#ch8-s1}

1.  In the PetaLinux project made in the chapter "[Qt and OpenCV Cross-Compilation Development Environment](#ch6)", open a terminal, set the environment variables, and run the command below to configure PetaLinux. If you do not build on the previous tutorials but create your own PetaLinux project, take particular care to add the device tree nodes from [Section 1.4](#ch1-s4) to the device tree.

    Command:

    ```sh
    petalinux-config
    ```

    ![](<RK_15EG_Linux.assets/p71_img1.png>){width=80%}

2.  Go to the `Image Packaging Configuration ---> Root filesystem type` option and select EXT(SD/eMMC/QSPI/SATA/USB).

    ![](<RK_15EG_Linux.assets/p71_img2.png>){width=92%}

3.  []{#p72}Select the "Device node of SD device" option to set the path of the root file system. This is crucial: if it is entered incorrectly, Linux cannot boot. mmcblk stands for the SD card and the eMMC. The default value here is "mmcblk0p2", the second partition of the first MMC device. If you use the Vivado project named "ps\_hello" as in this tutorial, our SD card is the second MMC device, so enter /dev/mmcblk1p2 here.

    ![](<RK_15EG_Linux.assets/p72_img1.png>){width=92%}

4.  (Note: in the chapter "[Qt and OpenCV Cross-Compilation Development Environment](#ch6)", this PetaLinux project was set to allow online builds in order to build the SDK. If necessary, remember to restore the offline build settings.) Then save the settings, leave the configuration screen, build the PetaLinux system and package BOOT.bin.

## 8.2 Creating the SD Card File System {#ch8-s2}

Creating the SD card file system erases the contents of the SD card, so make a backup first.

### 8.2.1 Repartitioning the SD Card {#ch8-s2-1}

1.  Insert the development board's SD card into a card reader, then plug the reader into a USB port of the computer. If the card reader is not connected to the Linux virtual machine, use the method shown in the figure below.

    ![](<RK_15EG_Linux.assets/p72_img2.jpg>){width=87%}

2.  []{#p73}Type disk in the Ubuntu search box; the Disks icon appears.

    ![](<RK_15EG_Linux.assets/p73_img1.jpg>){width=92%}

3.  Click the Disks icon and the "Disks" window opens. The SD card here has already been partitioned and has a partition named FAT, but whatever the existing partitioning of the SD card, it must be repartitioned here.

    ![](<RK_15EG_Linux.assets/p73_img2.png>){width=80%}

4.  []{#p74}Click the delete partition icon below each partition to delete all partitions.

    ![](<RK_15EG_Linux.assets/p74_img1.png>){width=91%}

    ![](<RK_15EG_Linux.assets/p74_img2.png>){width=92%}

5.  Click the add partition icon to add the first partition. In this experiment it is 5 GB in size, formatted as FAT and named FAT; it holds the ZYNQ boot file BOOT.bin, the kernel file and the device tree.

    []{#p75}

    ![](<RK_15EG_Linux.assets/p75_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p75_img2.png>){width=87%}

    ![](<RK_15EG_Linux.assets/p75_img3.jpg>){width=73%}

6.  []{#p76}Create the second partition, which holds the root file system. Format it as EXT4 and name it EXT.

    ![](<RK_15EG_Linux.assets/p76_img1.png>){width=88%}

    ![](<RK_15EG_Linux.assets/p76_img2.png>){width=87%}

7.  When the partitions have been created, reinsert the SD card.

    []{#p77}

    ![](<RK_15EG_Linux.assets/p77_img1.png>){width=92%}

8.  The system mounts the partitions automatically and opens a window.

    ![](<RK_15EG_Linux.assets/p77_img2.png>){width=92%}

### 8.2.2 Making an SD Card That Boots Linux {#ch8-s2-2}

1.  Enter the extraction command below to extract the root file system to the EXT4 partition of the SD card. Note that the format of the extraction command must be exactly as in the tutorial. "/media/hpeng/EXT" (sic: /media/hpeng/EXT4 in the command and the screenshot) is the path of the EXT partition of the SD card in the current virtual machine environment; if you have not followed the tutorial exactly, it may differ, so change it to match your setup. For the PetaLinux project path "\<petalinuxpath\>", fill in the complete path in front of images yourself.

    Command:

    ```sh
    sudo tar -zxvf /home/hpeng/Peat_Prj/linuxPsBase/peatlinux/images/linux/rootfs.tar.gz -C /media/hpeng/EXT4
    ```

    []{#p78}

    ![](<RK_15EG_Linux.assets/p78_img1.jpg>){width=92%}

2.  Enter "sudo sync" in the command window to synchronize the cached data. The synchronization may take a fairly long time.

3.  Copy BOOT.bin, boot.scr and image.ub to the FAT partition of the SD card.

    ![](<RK_15EG_Linux.assets/p78_img2.jpg>){width=92%}

4.  Set the development board to boot from the SD card and boot the board. This system no longer loses applications and data when it is restarted.

    ![](<RK_15EG_Linux.assets/p78_img3.png>){width=92%}

[]{#p79}

# Chapter 9. Creating a Basic Vitis Acceleration Platform {#ch9}

Note: this tutorial requires proficiency with Vivado and PetaLinux, and it is recommended to learn OpenCL and HLS before trying Vitis acceleration.

This chapter follows the official Xilinx example: <https://github.com/Xilinx/Vitis-Tutorials/blob/2020.1/Vitis_Platform_Creation/Introduction/02-Edge-AI-ZCU104/step1.md#start-of-content>.

This chapter mainly describes how to customize a hardware and software platform that uses the FPGA on the PL side for acceleration. The Vivado project needs special handling before it can be used for acceleration. Acceleration requires an understanding of OpenCL and HLS.

## 9.1 Vivado Hardware Platform {#ch9-s1}

We modify the Vivado project named "ps\_hello" (either the one in the source code package of the "RK\_15EG\_Vitis tutorial" or the one in the source code package of this tutorial can be used).

1.  Open the Vivado project.

    ![](<RK_15EG_Linux.assets/p79_img1.png>){width=92%}

2.  Expand all paths in the Sources window, then double-click the "design\_1\_i:design\_1(design\_1.bd)" entry to open the design view.

    ![](<RK_15EG_Linux.assets/p79_img2.png>){width=82%}

3.  []{#p80}Double-click "zynq\_ultra\_ps\_e\_0" in the "Diagram" view to open the PS configuration window.

    ![](<RK_15EG_Linux.assets/p80_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p80_img2.png>){width=92%}

4.  Select the "PS-PL Configuration" tab, change the value after "General \> Interrupt \> PL to PS \> IRQ0\[0-7\]" to 1, then click OK.

    []{#p81}

    ![](<RK_15EG_Linux.assets/p81_img1.png>){width=92%}

5.  First delete the connections shown in the figure below: select a connection and press the "Del" key on the keyboard.

    ![](<RK_15EG_Linux.assets/p81_img2.png>){width=92%}

6.  Add a clock IP.

    ![](<RK_15EG_Linux.assets/p81_img3.png>){width=92%}

    Then double-click this IP to open its configuration window, configure it as shown in the figure below, and click the "OK" button.

    []{#p82}

    ![](<RK_15EG_Linux.assets/p82_img1.png>){width=92%}

7.  Add three "Processor System Reset" IPs.

    ![](<RK_15EG_Linux.assets/p82_img2.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p82_img3.png>){width=92%}

8.  []{#p83}Make the connections as shown in the figure below. (Note: the connections here must be exactly the same as in the figure; the pins of the three identical IPs and of the clock IP must be connected correctly.)

    ![](<RK_15EG_Linux.assets/p83_img1.png>){width=92%}

9.  Click "Window" in the menu bar and select the "Platform Setup" option. If this option is not available, select "General" in Settings and check the option shown in the figure below.

    ![](<RK_15EG_Linux.assets/p83_img2.png>){width=80%}

    []{#p84}

    ![](<RK_15EG_Linux.assets/p84_img1.png>){width=92%}

    The window then looks as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p84_img2.png>){width=92%}

    Scroll down to "clk\_wiz\_0" and double-click "clk\_out1", "clk\_out2" and "clk\_out3" in it to enable these clocks; the icons in front of them change from grey to blue.

    ![](<RK_15EG_Linux.assets/p84_img3.png>){width=92%}

    Then click "clk\_out2" and, in the "Source File Properties" window below, set "clk\_out2" as the default clock, as shown in the figure below:

    []{#p85}

    ![](<RK_15EG_Linux.assets/p85_img1.png>){width=92%}

    Change the ids of the three clocks as shown in the figures below: set the id of "clk\_out2" to 0, the id of "clk\_out1" to 1 and the id of "clk\_out3" to 2. Note: after changing an id number, be sure to press Enter to confirm it.

    ![](<RK_15EG_Linux.assets/p85_img2.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p85_img3.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p85_img4.png>){width=92%}

10. []{#p86}Add an interrupt controller IP.

    ![](<RK_15EG_Linux.assets/p86_img1.png>){width=57%}

    Then click "Run Connection Automation" to make the connections automatically.

    ![](<RK_15EG_Linux.assets/p86_img2.png>){width=92%}

    When this window opens, simply click OK.

    ![](<RK_15EG_Linux.assets/p86_img3.png>){width=92%}

    Then click the button that regenerates the layout; the result is shown in the figure below.

    []{#p87}

    ![](<RK_15EG_Linux.assets/p87_img1.png>){width=92%}

    Expand the "interrupt" pin of the interrupt controller IP.

    ![](<RK_15EG_Linux.assets/p87_img2.png>){width=45%}

    Connect the expanded "irq" pins as shown in the figure below, then regenerate the layout again.

    ![](<RK_15EG_Linux.assets/p87_img3.png>){width=92%}

11. Enter this command in the Tcl Console window at the bottom:

    Command:

    ```text
    set_property PFM.IRQ {intr {id 0 range 32}} [get_bd_cells /axi_intc_0]
    ```

    []{#p88}

    ![](<RK_15EG_Linux.assets/p88_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p88_img2.png>){width=92%}

12. Then return to the "Platform" window and enable the ports as shown in the figure below.

    ![](<RK_15EG_Linux.assets/p88_img3.png>){width=92%}

13. Change the "memport" of the two ports "S\_AXI\_HPC0\_FPD" and "S\_AXI\_HPC1\_FPD" to "S\_AXI\_HP".

    ![](<RK_15EG_Linux.assets/p88_img4.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p88_img5.png>){width=92%}

14. Enable "M01\_AXI" to "M08\_AXI" in "ps8\_0\_axi\_periph(AXI Interconnect2.1)", then press "Ctrl+S" to save the changes.

    []{#p89}

    ![](<RK_15EG_Linux.assets/p89_img1.png>){width=92%}

15. Click "Tools" in the menu bar and select the first option, "Validate Design".

    ![](<RK_15EG_Linux.assets/p89_img2.png>){width=92%}

    The window shown in the figure below opens. There is one warning, which can be ignored; click OK.

    []{#p90}

    ![](<RK_15EG_Linux.assets/p90_img1.png>){width=88%}

16. In the "Sources" window, right-click "design\_1\_i:design\_1(design\_1.bd)" and select the "Create HDL Wrapper" option.

    ![](<RK_15EG_Linux.assets/p90_img2.png>){width=53%}

    When the window below opens, simply click OK.

    ![](<RK_15EG_Linux.assets/p90_img3.png>){width=73%}

    []{#p91}

    The pop-up window below then opens. It shows the same warning, which can be ignored; simply click OK.

    ![](<RK_15EG_Linux.assets/p91_img1.png>){width=89%}

17. Click "Generate Block Design" in the menu on the left.

    ![](<RK_15EG_Linux.assets/p91_img2.png>){width=40%}

    The pop-up window shown in the figure below then opens. First select "Global", then click "Generate". When the completion message appears, again simply click OK and ignore the warnings.

    []{#p92}

    ![](<RK_15EG_Linux.assets/p92_img1.png>){width=60%}

18. Click "File \> Export \> Export Hardware" in the menu bar to export the hardware description file.

    ![](<RK_15EG_Linux.assets/p92_img2.png>){width=47%}

    []{#p93}

    When the window below opens, simply click "Next".

    ![](<RK_15EG_Linux.assets/p93_img1.png>){width=85%}

    ![](<RK_15EG_Linux.assets/p93_img2.png>){width=85%}

    []{#p94}

    ![](<RK_15EG_Linux.assets/p94_img1.png>){width=84%}

    In the next window, make the changes shown in the figure below and click "Next".

    ![](<RK_15EG_Linux.assets/p94_img2.png>){width=85%}

    []{#p95}

    ![](<RK_15EG_Linux.assets/p95_img1.png>){width=85%}

19. When the export is complete, the xsa file named "15eg\_base.xsa" can be found in the Vivado project path. You can now close the Vivado project.

    ![](<RK_15EG_Linux.assets/p95_img2.png>){width=92%}

## 9.2 Customizing the System with PetaLinux {#ch9-s2}

1.  Create a new path "/home/hpeng/peta\_prj/linux4acc" and create a new PetaLinux project in it.

    Command:

    ```sh
    petalinux-create -t project -n petalinux --template zynqMP
    ```

    []{#p96}

    ![](<RK_15EG_Linux.assets/p96_img1.png>){width=92%}

2.  Create a new "hardware" folder in the path "/home/hpeng/peta\_prj/linux4acc" and copy the ".xsa" hardware description file made in [Section 9.1](#ch9-s1) into it.

    ![](<RK_15EG_Linux.assets/p96_img2.png>){width=92%}

3.  Return to the terminal window, cd to the PetaLinux project path and set the hardware description file.

    Command:

    ```sh
    petalinux-config --get-hw-description ../hardware/
    ```

    ![](<RK_15EG_Linux.assets/p96_img3.png>){width=92%}

    When the configuration screen opens, set it to boot from the SD card, as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p96_img4.png>){width=92%}

    []{#p97}

    If necessary, set up offline builds as described in [Chapter 1](#ch1); this is not repeated here. Then save the configuration and leave the configuration screen.

4.  Go to the path "project-spec/meta-user/conf" of the PetaLinux project and open the "user-rootfsconfig" file.

    ![](<RK_15EG_Linux.assets/p97_img1.png>){width=92%}

    Change it to the following:

    ```text
    #Note: Mention Each package in individual line
    #These packages will get added into rootfs menu entry

    CONFIG_gpio-demo
    CONFIG_peekpoke

    #Packages for base XRT support:
    CONFIG_packagegroup-petalinux-xrt
    CONFIG_xrt-dev

    #Packages for easy system management
    CONFIG_dnf
    CONFIG_e2fsprogs-resize2fs
    CONFIG_parted

    #Packages for Vitis-AI dependencies support:
    CONFIG_packagegroup-petalinux-vitisai

    #Packages for natively building Vitis AI applications on target board:
    CONFIG_packagegroup-petalinux-self-hosted
    CONFIG_cmake
    CONFIG_packagegroup-petalinux-vitisai-dev
    #CONFIG_xrt-dev
    CONFIG_opencl-clhpp-dev
    CONFIG_opencl-headers-dev
    CONFIG_packagegroup-petalinux-opencv
    CONFIG_packagegroup-petalinux-opencv-dev

    #Packages for running Vitis-AI demo applications with GUI#
    CONFIG_mesa-megadriver
    CONFIG_packagegroup-petalinux-x11
    CONFIG_packagegroup-petalinux-v4lutils
    CONFIG_packagegroup-petalinux-matchbox
    ```

5.  []{#p98}Enter the following command in the console to configure the root file system.

    Command:

    ```sh
    petalinux-config -c rootfs
    ```

    Select all options in `user packages --->`.

    ![](<RK_15EG_Linux.assets/p98_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p98_img2.png>){width=92%}

    []{#p99}

    ![](<RK_15EG_Linux.assets/p99_img1.png>){width=92%}

6.  Configure `Image Features --->` as shown in the figure below.

    ![](<RK_15EG_Linux.assets/p99_img2.png>){width=92%}

    []{#p100}

    ![](<RK_15EG_Linux.assets/p100_img1.png>){width=92%}

7.  If the build fails later, select the two options in apps, save, exit and build again. (This step can be skipped for now.)

    ![](<RK_15EG_Linux.assets/p100_img2.png>){width=92%}

8.  Save and exit to the console.

9.  Enter the following command in the console to configure the kernel. It may take a while before the configuration screen appears.

    Command:

    ```sh
    petalinux-config -c kernel
    ```

    Deselect all options in `CPU Power Management --->`, as shown in the figures below:

    []{#p101}

    ![](<RK_15EG_Linux.assets/p101_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p101_img2.png>){width=92%}

    []{#p102}

    ![](<RK_15EG_Linux.assets/p102_img1.png>){width=92%}

    Then save and leave the configuration screen.

10. Open the path "project-spec/meta-user/recipes-bsp/device-tree/files" in the PetaLinux project and modify the device tree by editing the "system-user.dtsi" file in it as follows:

    ![](<RK_15EG_Linux.assets/p102_img2.png>){width=92%}

    ```dts
    /include/ "system-conf.dtsi"
    / {
          chosen {
               bootargs = "earlycon console=ttyPS0,115200 clk_ignore_unused root=/dev/mmcblk1p2 rw rootwait cma=512M";
          };
    };

    &amba {
        zyxclmm_drm {
              compatible = "xlnx,zocl";
              status = "okay";
              interrupt-parent = <&axi_intc_0>;
              interrupts = <0 4>, <1 4>, <2 4>, <3 4>,
                           <4 4>, <5 4>, <6 4>, <7 4>,
                           <8 4>, <9 4>, <10 4>, <11 4>,
                           <12 4>, <13 4>, <14 4>, <15 4>,
                           <16 4>, <17 4>, <18 4>, <19 4>,
                           <20 4>, <21 4>, <22 4>, <23 4>,
                           <24 4>, <25 4>, <26 4>, <27 4>,
                           <28 4>, <29 4>, <30 4>, <31 4>;
        };
    };

    &axi_intc_0 {
                xlnx,kind-of-intr = <0x0>;
                xlnx,num-intr-inputs = <0x20>;
                interrupt-parent = <&gic>;
                interrupts = <0 89 4>;
    };

    &sdhci1 {
             no-1-8-v;
             disable-wp;
    };
    ```

11. []{#p103}Use the following command to build the PetaLinux project.

    Command:

    ```sh
    petalinux-build
    ```

    ![](<RK_15EG_Linux.assets/p103_img1.png>){width=92%}

12. Build the SDK. Note that **the PetaLinux project must be allowed to build online**; the method is the same as for building the SDK in the chapter "[Qt and OpenCV Cross-Compilation Development Environment](#ch6)". **You can also use the SDK we have built, which is in the corresponding chapter directory of the source code package for this chapter. Note that it is not the same SDK as the one in the chapter "Qt and OpenCV Cross-Compilation Development Environment".**

    Command:

    ```sh
    petalinux-build --sdk
    ```

    []{#p104}

    ![](<RK_15EG_Linux.assets/p104_img1.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p104_img2.png>){width=92%}

13. Create a new folder named pfm in the PetaLinux project directory; we will install the SDK just built into this folder.

    []{#p105}

    ![](<RK_15EG_Linux.assets/p105_img1.jpg>){width=92%}

    Open a terminal in the "images/linux" path of the PetaLinux project and enter the following command to install the SDK.

    Command:

    ```sh
    ./sdk.sh -d ../../pfm/
    ```

    ![](<RK_15EG_Linux.assets/p105_img2.png>){width=92%}

14. Create two new folders, "image" and "root", in the pfm folder, as shown in the figure below.

    ![](<RK_15EG_Linux.assets/p105_img3.png>){width=92%}

    Copy the four .elf files in the "images/linux" path of the PetaLinux project to the root folder here.

    []{#p106}

    ![](<RK_15EG_Linux.assets/p106_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p106_img2.png>){width=92%}

    Rename "zynqmp\_fsbl.elf" among them to "fsbl.elf".

    ![](<RK_15EG_Linux.assets/p106_img3.jpg>){width=92%}

    Then create a new file "linux.bif" in the root folder.

    ![](<RK_15EG_Linux.assets/p106_img4.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p106_img5.png>){width=92%}

    Open this file and enter the following:

    ```text
    /* linux */
    the_ROM_image:
    {
       [fsbl_config] a53_x64
       [bootloader] <fsbl.elf>
       [pmufw_image] <pmufw.elf>
       [destination_device=pl] <bitstream>
       [destination_cpu=a53-0, exception_level=el-3, trustzone] <bl31.elf>
       [destination_cpu=a53-0, exception_level=el-2] <u-boot.elf>
    }
    ```

15. []{#p107}Copy "boot.scr" and "system.dtb" from the "images/linux" path of the PetaLinux project to the image folder.

    ![](<RK_15EG_Linux.assets/p107_img1.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p107_img2.png>){width=92%}

## 9.3 Creating the Acceleration Platform with Vitis {#ch9-s3}

1.  Open a terminal in the pfm directory and enter the command below to create a new Vitis project.

    Command:

    ```sh
    source /tools/Xilinx/Vitis/2020.2/settings64.sh && vitis -workspace wksp1
    ```

    (sic: the screenshot below uses /opt/Xilinx/Vitis/2020.2/settings64.sh; use the installation path of your own system)

    ![](<RK_15EG_Linux.assets/p107_img3.png>){width=92%}

2.  []{#p108}When the Vitis window opens, select "Create Platform Project" on the welcome page.

    ![](<RK_15EG_Linux.assets/p108_img1.png>){width=92%}

    In the window that opens, enter "15eg\_base" for "Project name", then click Next.

    ![](<RK_15EG_Linux.assets/p108_img2.png>){width=92%}

    In the next window, select the XSA file obtained from the Vivado project in this chapter. Some more options then appear in the window; change "Operating system" to "linux" and click the Finish button.

    ![](<RK_15EG_Linux.assets/p108_img3.png>){width=92%}

3.  The Vitis project then opens. Click the items in the window in the order shown in the figure below and select "Bif file".

    []{#p109}

    ![](<RK_15EG_Linux.assets/p109_img1.png>){width=92%}

    Select the newly created "linux.bif".

    ![](<RK_15EG_Linux.assets/p109_img2.png>){width=92%}

    Still in this window, select the path for "Boot Components Directory".

    ![](<RK_15EG_Linux.assets/p109_img3.png>){width=92%}

    Simply select the root path created earlier.

    ![](<RK_15EG_Linux.assets/p109_img4.png>){width=92%}

    Then select the image path.

    []{#p110}

    ![](<RK_15EG_Linux.assets/p110_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p110_img2.png>){width=92%}

4.  Click the hammer icon at the top left of Vitis to build the project.

    ![](<RK_15EG_Linux.assets/p110_img3.png>){width=91%}

    ![](<RK_15EG_Linux.assets/p110_img4.png>){width=92%}

## 9.4 Creating an Application to Test the Acceleration Platform {#ch9-s4}

1.  When the build has succeeded, select "File \> New \> Application Project…" in the menu bar to create an application to test the acceleration platform.

    ![](<RK_15EG_Linux.assets/p110_img5.png>){width=92%}

    When the window shown in the figure below opens, simply click Next.

    []{#p111}

    ![](<RK_15EG_Linux.assets/p111_img1.png>){width=88%}

2.  Nothing needs to be changed in the next window either; simply click Next. "15eg\_base\[custom\]" here is the acceleration platform just built.

    ![](<RK_15EG_Linux.assets/p111_img2.png>){width=92%}

3.  In the next window, enter the project name "hello\_world", then click Next.

    ![](<RK_15EG_Linux.assets/p111_img3.png>){width=92%}

4.  In the next window we need to select the two paths "Sysroot path" and "Kernel image", as shown in the figures below.

    ![](<RK_15EG_Linux.assets/p111_img4.png>){width=92%}

    []{#p112}

    ![](<RK_15EG_Linux.assets/p112_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p112_img2.png>){width=92%}

    When they are set, click Next.

5.  Next we need to select a project template, but the template we need is not available here. Click the "Vitis IDE Examples" button at the bottom left of the window, then click Download.

    ![](<RK_15EG_Linux.assets/p112_img3.png>){width=90%}

    ![](<RK_15EG_Linux.assets/p112_img4.png>){width=92%}

6.  When the download is complete, the content shown in the figure below appears; click OK. If the download fails in Vitis, you can also download the files manually from the link given next to it and put them in the path given there.

    []{#p113}

    ![](<RK_15EG_Linux.assets/p113_img1.png>){width=92%}

7.  The content of the "Vitis IDE Libraries…" button at the bottom left must be downloaded in the same way.

    ![](<RK_15EG_Linux.assets/p113_img2.png>){width=92%}

8.  The example selection window now also contains more examples. Select "Hello World(HLS C/C++ kernel)", then click "Finish".

    []{#p114}

    ![](<RK_15EG_Linux.assets/p114_img1.png>){width=89%}

9.  Select "hardware" in the drop-down menu next to the hammer icon to build the application.

    ![](<RK_15EG_Linux.assets/p114_img2.png>){width=65%}

10. When the build has succeeded, go to the path shown in the figure below and copy all the files in it to the FAT partition of the SD card.

    ![](<RK_15EG_Linux.assets/p114_img3.jpg>){width=92%}

11. Extract "rootfs.tar.gz" from the "images/linux" path of the PetaLinux project to the EXT partition of the SD card, using the method in the chapter "[SD Card Root File System](#ch8)".

    []{#p115}

    ![](<RK_15EG_Linux.assets/p115_img1.jpg>){width=92%}

## 9.5 Running the Program to Test Acceleration {#ch9-s5}

1.  Boot the development board with the SD card made in the previous step. When the system has started, enter the command below to go to the first partition of the SD card.

    Command:

    ```sh
    cd /media/sd-mmcblk1p1
    ```

    ![](<RK_15EG_Linux.assets/p115_img2.png>){width=90%}

2.  Before running the test program, set the environment variable with the following command.

    Command:

    ```sh
    export XILINX_XRT=/usr
    ```

    ![](<RK_15EG_Linux.assets/p115_img3.png>){width=82%}

3.  Use the following command to run the application.

    Command:

    ```sh
    ./hello_world vadd.xclbin
    ```

    []{#p116}

    ![](<RK_15EG_Linux.assets/p116_img1.png>){width=81%}

[]{#p117}

# Chapter 10. Booting Linux from QSPI Flash {#ch10}

1.  Create a new folder "linuxQflashStart" in the path "/home/hpeng/peta\_prj", open a terminal in this folder and use the command below to create a new PetaLinux project. Also create a hardware folder to hold the hardware description file (the Vivado project named ps\_hello is still used).

    Command:

    ```sh
    petalinux-create -t project -n petalinux --template zynqMP
    ```

    ![](<RK_15EG_Linux.assets/p117_img1.png>){width=79%}

    ![](<RK_15EG_Linux.assets/p117_img2.jpg>){width=81%}

    ![](<RK_15EG_Linux.assets/p117_img3.png>){width=82%}

2.  In the terminal, go to the petalinux folder and use the command below to configure the hardware description file of the PetaLinux project. Do not configure anything in the configuration screen that opens; simply exit.

    Command:

    ```sh
    petalinux-config --get-hw-description ../hardware/
    ```

    ![](<RK_15EG_Linux.assets/p117_img4.png>){width=79%}

3.  []{#p118}Use the petalinux-config command to configure the PetaLinux project. In the `Subsystem AUTO Hardware Settings ---> Advanced bootable images storage Settings ---> boot image settings ---> image storage media` screen, select primary flash.

    ![](<RK_15EG_Linux.assets/p118_img1.png>){width=92%}

4.  In the `Subsystem AUTO Hardware Settings ---> Advanced bootable images storage Settings ---> kernel image settings ---> image storage media` option, select primary flash.

    ![](<RK_15EG_Linux.assets/p118_img2.png>){width=92%}

5.  In `Subsystem AUTO Hardware Settings ---> Flash Settings`, change the partition sizes of the QSPI flash as shown in the figure below.

    []{#p119}

    ![](<RK_15EG_Linux.assets/p119_img1.png>){width=92%}

    - The boot partition holds the .bit file that describes the FPGA, u-boot, fsbl, the device tree .dtb and other files. The size of the boot partition must be larger than the total size of these files; change it to suit your situation.
    - The bootenv partition holds the u-boot environment variables; change it to suit your situation.
    - The kernel partition holds image.ub. It only needs to be larger than image.ub; change it to suit your situation.
    - The bootscr partition holds boot.scr. It only needs to be larger than boot.scr; change it to suit your situation.
    - Also note that the total size of all packaged files must not exceed the size of the flash.

6.  In `Image Packaging Configuration ---> Root filesystem type`, select INITRAMFS to use a RAM-type root file system, so that it can easily be packaged and written to the QSPI flash.

    ![](<RK_15EG_Linux.assets/p119_img2.png>){width=92%}

7.  Information such as the Host name can be changed in `Firmware Version Configuration --->`. Change it as needed; the tutorial leaves it unchanged.

    []{#p120}

    ![](<RK_15EG_Linux.assets/p120_img1.png>){width=92%}

8.  Set up offline builds as needed. The "Yocto Settings" screen is configured as follows. Save and leave the petalinux-config configuration screen.

    ![](<RK_15EG_Linux.assets/p120_img2.png>){width=92%}

9.  Use the `petalinux-config -c u-boot` command to configure u-boot. When the configuration screen opens, go to the `ARM architecture ---> Boot script offset` screen and set the offset address of the bootscr partition.

    Offset address = boot size + bootenv size + kernel size.

    0x1F10000 = 0xA00000 + 0x10000 + 0x1500000.

    []{#p121}

    ![](<RK_15EG_Linux.assets/p121_img1.png>){width=74%}

    When the setting is complete, save and leave the configuration screen.

10. Open project-spec/meta-user/recipes-bsp/u-boot/u-boot-zynq-scr.bbappend in the PetaLinux project path. Change the kernel offset address and the kernel size to match the settings in `Subsystem AUTO Hardware Settings ---> Flash Settings` of the petalinux-config command.

    ![](<RK_15EG_Linux.assets/p121_img2.png>){width=92%}

    []{#p122}

    ![](<RK_15EG_Linux.assets/p122_img1.png>){width=83%}

11. After saving, use the petalinux-build command to build the project.

12. When the build has succeeded, use the command below to generate BOOT.bin. The `--kernel` option includes the kernel in BOOT.bin. The `--add` option includes boot.scr in the image; note that boot.scr must be followed by the `--offset` option to set the offset address, which must match the setting in step 9. Because the Vivado project has no PL side, the parameters do not include `--fpga`.

    Command:

    ```sh
    petalinux-package --boot --fsbl ./images/linux/zynqmp_fsbl.elf --u-boot --kernel --add ./images/linux/boot.scr --offset 0x01F10000 --force
    ```

    (sic: the original prints an en dash in front of "kernel"; the option is `--kernel`)

    []{#p123}

    ![](<RK_15EG_Linux.assets/p123_img1.png>){width=92%}

13. Copy the BOOT.Bin and zynqmp\_fsbl.elf files from the image folder to the batch programming folder, and program BOOT.bin to the development board as described in the Vitis tutorial. Note: zynqmp\_fsbl.elf must be renamed to fsbl.elf for batch downloading to work; otherwise it can only be downloaded through Vitis.

    ![](<RK_15EG_Linux.assets/p123_img2.png>){width=66%}

14. Set the DIP switch on the development board to QSPI boot, then power on the development board. The final output is shown below:

    ![](<RK_15EG_Linux.assets/p123_img3.png>){width=92%}

[]{#p124}

# Chapter 11. Working with an NVMe SSD under Linux {#ch11}

Note: when using the SSD, do not touch its surface, to avoid electrostatic damage that would make the SSD unusable.

## 11.1 PetaLinux Configuration {#ch11-s1}

1.  Create a new PetaLinux project and configure it with the xsa file used in [Chapter 1](#ch1) (that is, the "ps\_hello" project from the source code package of the "Vitis Application Tutorial").

    ![](<RK_15EG_Linux.assets/p124_img1.png>){width=92%}

    Parse the XSA file and set the root file system to be mounted from the SD card (for the details, see "[Chapter 8. SD Card Root File System](#ch8)" of this tutorial).

    ![](<RK_15EG_Linux.assets/p124_img2.png>){width=92%}

    []{#p125}

    Modify the device tree.

    ![](<RK_15EG_Linux.assets/p125_img1.png>){width=89%}

    The device tree contents are:

    ```dts
    /include/ "system-conf.dtsi"
    / {
    };
    /* SD */
    &sdhci1 {
    disable-wp;
    no-1-8-v;
    };
    /* USB */
    &dwc3_0 {
    status = "okay";
    dr_mode = "host";
    };
    ```

2.  Configure the Linux kernel

    An SSD with an M.2 interface requires the kernel to load the PCIe and NVMe drivers. The PCIe driver is loaded by default; the NVMe driver still needs to be configured. Enter the command below in the PetaLinux project directory to open the kernel configuration screen.

    Command:

    ```sh
    petalinux-config -c kernel
    ```

    []{#p126}

    In Device Drivers, select NVME Support.

    ![](<RK_15EG_Linux.assets/p126_img1.png>){width=92%}

    Mark the NVM Express block device option with \*. Save and leave the configuration screen.

    ![](<RK_15EG_Linux.assets/p126_img2.png>){width=92%}

3.  Configure the root file system tools

    Using the SSD also requires file system creation tools. Use the command below to configure the file system and select the file system creation tools in it.

    Command:

    ```sh
    petalinux-config -c rootfs
    ```

    Go to Filesystem Packages--base--util-linux and select the options shown in the figures below.

    []{#p127}

    ![](<RK_15EG_Linux.assets/p127_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p127_img2.png>){width=92%}

    Go to Filesystem Packages--base--e2fsprogs and select e2fsprogs-mke2fs.

    []{#p128}

    ![](<RK_15EG_Linux.assets/p128_img1.png>){width=92%}

    Save and leave the configuration screen.

4.  Configure the root file system tools (sic: heading repeated from step 3; this step builds the project and prepares the SD card)

    Build the PetaLinux project, then package BOOT.bin. Copy image.ub, BOOT.bin and boot.scr from the image/linux path of the PetaLinux project to the FAT partition of the SD card. Extract rootfs.tar.gz to the EXT partition of the SD card; for the details, see "[Chapter 8. SD Card Root File System](#ch8)" of this tutorial.

    ![](<RK_15EG_Linux.assets/p128_img2.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p128_img3.png>){width=92%}

    []{#p129}

    ![](<RK_15EG_Linux.assets/p129_img1.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p129_img2.png>){width=92%}

## 11.2 Setting Up the Partition {#ch11-s2}

1.  Insert the SD card just made into the development board, then plug in the SSD and boot the board. Run the command below to check whether the SSD device has been loaded correctly.

    Command:

    ```sh
    ls /dev/nvme*
    ```

    ![](<RK_15EG_Linux.assets/p129_img3.png>){width=43%}

2.  Partition the SSD through /dev/nvme0n1.

    Command:

    ```sh
    fdisk /dev/nvme0n1
    ```

    ![](<RK_15EG_Linux.assets/p129_img4.png>){width=92%}

    Enter n to create a new partition and p to create a primary partition. In this experiment the partition number, first sector and last sector are all left at their defaults; simply press Enter.

    []{#p130}

    ![](<RK_15EG_Linux.assets/p130_img1.jpg>){width=92%}

3.  Enter wq to save the settings and exit.

    ![](<RK_15EG_Linux.assets/p130_img2.png>){width=62%}

4.  Use the command below to create the file system on the partition (format the partition).

    Command:

    ```sh
    mkfs -t ext4 /dev/nvme0n1p1
    ```

    ![](<RK_15EG_Linux.assets/p130_img3.jpg>){width=92%}

5.  Create a new folder and mount the partition with the mount command.

    Command:

    ```sh
    mkdir -p /run/media/nvme0n1p1
    mount /dev/nvme0n1p1 /run/media/nvme0n1p1
    ```

    ![](<RK_15EG_Linux.assets/p130_img4.jpg>){width=92%}

## 11.3 Read and Write Speed Tests {#ch11-s3}

Once the SSD has been formatted and mounted, the time and dd commands can be used to test the read and write speeds. (In newer Linux systems, use the time command to print the time and calculate the speed yourself.)

1.  cd to the mount path.

    Command:

    ```sh
    cd /run/media/nvme0n1p1
    ```

    ![](<RK_15EG_Linux.assets/p130_img5.png>){width=92%}

2.  Sequential write test

    Command:

    ```sh
    time dd if=/dev/zero of=./testfile1 bs=100k count=1310
    ```

    []{#p131}

    ![](<RK_15EG_Linux.assets/p131_img1.png>){width=92%}

    Write speed = (1310 \* 100 ) / 1024 / 0.497 = 257.4 M/s

3.  Sequential read test. Remember to clear the cache before the test.

    Command:

    ```sh
    echo 3 > /proc/sys/vm/drop_caches
    time dd if=./testfile1 of=/dev/null bs=100k
    ```

    ![](<RK_15EG_Linux.assets/p131_img2.png>){width=92%}

    Read speed = (1310 \* 100 ) / 1024 / 0.341 = 375.16 M/s

4.  Use the dd command to copy a file and test the combined read/write speed.

    Command:

    ```sh
    echo 3 > /proc/sys/vm/drop_caches
    time dd if=./testfile1 of=./testfile2 bs=100k
    ```

    ![](<RK_15EG_Linux.assets/p131_img3.png>){width=92%}

    Read/write speed = (1310 \* 100 ) / 1024 / 0.634 = 201.78 M/s

[]{#p132}

# Chapter 12. A Remotely Debuggable Hello World {#ch12}

## 12.1 Introduction to GDB {#ch12-s1}

GDB, the GNU Project debugger, allows you to see what is going on "inside" a program while it executes, or what a program was doing at the moment it crashed. Its main functions are:

1.  Start a program, specifying anything that might affect its behaviour, such as environment variables and run arguments

2.  Make the program stop under specified conditions

3.  Examine what has happened when the program has stopped, such as the register state and variable values

4.  Change various values manually while the program is running, which makes it easier to verify the program's functions

The GNU debugging tools under Linux are gdb and gdbserver. Together, gdb and gdbserver allow remote debugging of Linux applications on the target board. gdbserver is a very small application that runs on the target board; it monitors the execution of the process being debugged and communicates with gdb on the host computer over the network. Through gdb on the host computer, developers can enter commands to control the execution of the process on the target board and view the contents of memory and registers.

![](<RK_15EG_Linux.assets/p132_img1.png>){width=74%}

## 12.2 Introduction to Qt Creator {#ch12-s2}

Qt Creator is a cross-platform integrated development environment (IDE) that allows developers to create applications across desktop, mobile and embedded platforms.

What we usually call the Qt library is the library our desktop and other applications call; it is linked into our program. Qt Creator, on the other hand, is a tool that helps us develop applications. The two can therefore be regarded as completely different things.

## 12.3 Experiment Goals {#ch12-s3}

1.  Get to know Qt Creator projects

2.  Configure GDB in Qt Creator to connect to the board

3.  []{#p133}Move the executable target program to the board

4.  Pass arguments to the running program

## 12.4 Qt Creator Projects {#ch12-s4}

The project file of Qt Creator is xxx.pro. "QT=" in this file specifies the Qt library components to be used; if it is empty, the Qt library is not used.

## 12.5 Getting the IP Address of the Board {#ch12-s5}

1.  Insert the SD card with the Linux system into our development board and power it on.

2.  Check the IP address: the "ifconfig" command shows the IP address of the board. DHCP is enabled by default in the system. If DHCP is not available locally, the query result is as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p133_img1.png>){width=85%}

    In this case an IP address must be assigned manually with the command "iconfig eth0 192.168.1.45 netmask 255.255.255.0" (sic: `ifconfig`). Here we set the IP address of the board to 192.168.1.45.

## 12.6 Configuring GDB in Qt Creator to Connect to the Board {#ch12-s6}

1.  Open the Qt Creator settings (Tools--\>Options).

    []{#p134}

    ![](<RK_15EG_Linux.assets/p134_img1.png>){width=92%}

2.  Click the "Add…" button and select "Generic Linux Device".

    ![](<RK_15EG_Linux.assets/p134_img2.png>){width=92%}

3.  Set the parameters as follows. The IP address depends on the board's own IP address; change it to match your setup.

    []{#p135}

    ![](<RK_15EG_Linux.assets/p135_img1.png>){width=92%}

    The password is root by default and must be filled in.

4.  Click "Next" and "Finish". In the test that follows, the window shown below appears on success.

    ![](<RK_15EG_Linux.assets/p135_img2.png>){width=92%}

    If the test fails, check the network connection.

5.  Return to the "Device" settings and click "Apply" to complete this setting.

6.  Switch to the next settings page and configure it as follows.

    []{#p136}

    ![](<RK_15EG_Linux.assets/p136_img1.png>){width=92%}

7.  Click "OK" to complete the settings.

## 12.7 Running Hello World {#ch12-s7}

1.  Open the helloworld project, which is in the supplied source code package: drag the whole source code package into the virtual machine and open the .pro project in it, then click main.cpp under Sources to build it, and when this is done click the .pro file above.

    ![](<RK_15EG_Linux.assets/p136_img2.png>){width=92%}

2.  Build the application.

    ![](<RK_15EG_Linux.assets/p136_img3.png>){width=92%}

3.  Click the Run button of Qt Creator.

    []{#p137}

    ![](<RK_15EG_Linux.assets/p137_img1.png>){width=92%}

    The output printed on the right shows that the program has run and exited.

    - If the following error is reported, check whether the board is powered on and has booted into Linux, and whether the network is working.

      ![](<RK_15EG_Linux.assets/p137_img2.png>){width=92%}

    - If the following error is reported, clean the build results and build again.

      ![](<RK_15EG_Linux.assets/p137_img3.jpg>){width=92%}

4.  If we now look at the user directory "/home/root" of the board, we find an additional file named helloworld.

5.  Open the .pro file of the project.

    ![](<RK_15EG_Linux.assets/p137_img4.png>){width=92%}

    The red box shows the directory to which the program is automatically deployed when it is run. This explains why the file helloworld appeared in the "/home/root" directory of the development board's system.

## 12.8 Setting Run Arguments {#ch12-s8}

Sometimes a program needs some run arguments after its name. Below we describe how to add run arguments to a program during remote debugging.

1.  Open the settings shown below.

    []{#p138}

    ![](<RK_15EG_Linux.assets/p138_img1.png>){width=92%}

2.  Set a breakpoint at the if statement in the main function.

3.  Click the Debug button or press F5.

4.  The program has stopped at the breakpoint we set.

    ![](<RK_15EG_Linux.assets/p138_img2.jpg>){width=92%}

5.  Press F5 to continue. The printed output is as follows:

    ![](<RK_15EG_Linux.assets/p138_img3.png>){width=69%}

    The starting number after "hello world" has changed to 10, which shows that the argument we set has taken effect.

[]{#p139}

# Chapter 13. Booting the Kernel from QSPI Flash and Mounting the Root File System from eMMC {#ch13}

Our development board does not support booting directly from the eMMC, but we can use a scheme in which the board boots from the QSPI flash and then loads the kernel from the eMMC and mounts the root file system there. Loading the kernel and mounting the root file system from the eMMC is similar to doing so from the SD card, but unlike an SD card, the eMMC cannot simply be formatted on a PC with the system copied onto it. We therefore need to boot a system in some other way, create the eMMC partitions in that system, and copy and extract the kernel and the root file system to the eMMC.

## 13.1 Creating and Configuring the PetaLinux Project {#ch13-s1}

1.  Create a new folder "linuxQflashAndEmmc" in the path "/home/hpeng/peta\_prj".

    Command:

    ```sh
    petalinux-create -t project -n petalinux --template zynqMP
    ```

    ![](<RK_15EG_Linux.assets/p139_img1.jpg>){width=92%}

    Open a terminal in this folder and use the command above to create a new PetaLinux project. Also create a hardware folder to hold the hardware description file (the xsa file built from the Vivado project named ps\_hello in the "Vitis Application Tutorial").

    ![](<RK_15EG_Linux.assets/p139_img2.jpg>){width=92%}

2.  In the terminal, go to the PetaLinux project folder and use the command below to configure the hardware description file of the PetaLinux project. Do not configure anything in the configuration screen that opens; simply exit.

    Command:

    ```sh
    petalinux-config --get-hw-description ../hardware/
    ```

    []{#p140}

    ![](<RK_15EG_Linux.assets/p140_img1.png>){width=92%}

3.  In the `Subsystem AUTO Hardware Settings ---> Advanced bootable images storage Settings ---> boot image settings ---> image storage media` screen, select primary flash.

    Command:

    ```sh
    petalinux-config
    ```

    ![](<RK_15EG_Linux.assets/p140_img2.png>){width=92%}

4.  In the `Subsystem AUTO Hardware Settings ---> Advanced bootable images storage Settings ---> kernel image settings ---> image storage media` option, select primary sd.

    []{#p141}

    ![](<RK_15EG_Linux.assets/p141_img1.png>){width=92%}

5.  In `Subsystem AUTO Hardware Settings ---> Flash Settings`, change the partition sizes of the QSPI flash as shown in the figure below.

    ![](<RK_15EG_Linux.assets/p141_img2.png>){width=92%}

6.  []{#p142}In `Image Packaging Configuration ---> Root filesystem type`, select "EXT4".

    ![](<RK_15EG_Linux.assets/p142_img1.png>){width=92%}

7.  In the project of this tutorial the eMMC is mmc0. Because it only has to hold the file system, a single partition is enough, so we enter "/dev/mmcblk0p1" in the "Device node of SD device" option.

    ![](<RK_15EG_Linux.assets/p142_img2.png>){width=92%}

    *Translator's note: in this setup the root file system is actually selected by the bootargs added to boot.cmd.default.initrd in step 11 (`root=/dev/mmcblk0p2`), and in [Section 13.2](#ch13-s2) the eMMC is split into p1 (FAT, image.ub) and p2 (ext4, root file system).*

8.  []{#p143}Add "ext4" to the "Root filesystem formats" option.

    ![](<RK_15EG_Linux.assets/p143_img1.png>){width=92%}

9.  Set up offline builds as needed. The "Yocto Settings" screen is configured as follows. Then save the configuration and leave the configuration screen.

    ![](<RK_15EG_Linux.assets/p143_img2.png>){width=92%}

10. Use the `petalinux-config -c u-boot` command to configure u-boot. When the configuration screen opens, go to the `ARM architecture ---> Boot script offset` screen, set the offset address of the bootscr partition to 0xA10000, then save and exit.

    []{#p144}

    ![](<RK_15EG_Linux.assets/p144_img1.png>){width=92%}

11. Open the file "boot.cmd.default.initrd" in the path "/project-spec/meta-user/recipes-bsp/u-boot/u-boot-zynq-scr" of the PetaLinux project and add the following two lines, as shown in the figure below.

    ![](<RK_15EG_Linux.assets/p144_img2.png>){width=92%}

    ```sh
    setenv bootargs "earlycon console=ttyPS0,115200 clk_ignore_unused root=/dev/mmcblk0p2 rw rootwait"
    fatload mmc 0:1 0x10000000 image.ub && bootm 0x10000000
    ```

    ![](<RK_15EG_Linux.assets/p144_img3.png>){width=92%}

12. Modify the device tree.

    ```dts
    /include/ "system-conf.dtsi"
    / {
    };
    /* SD */
    &sdhci1 {
    disable-wp;
    no-1-8-v;
    };
    &sdhci0 {
    disable-wp;
    no-1-8-v;
    };
    /* USB */
    &dwc3_0 {
    status = "okay";
    dr_mode = "host";
    };
    ```

    []{#p145}

    ![](<RK_15EG_Linux.assets/p145_img1.png>){width=92%}

13. Build the PetaLinux project. When the build is complete, copy image.ub and rootfs.tar.gz from the image/linux path of the PetaLinux project to the NFS shared path.

    []{#p146}

    ![](<RK_15EG_Linux.assets/p146_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p146_img2.png>){width=92%}

14. Package BOOT.bin, which must contain u-boot, fsbl and boot.scr. Use the command below.

    Command:

    ```sh
    petalinux-package --boot --u-boot --add ./images/linux/boot.scr --offset 0xA10000 --load 0x20000000 --force
    ```

    (sic: the original prints dashes in front of "offset" and "force" that are not two hyphens; corrected according to the screenshot below)

    []{#p147}

    ![](<RK_15EG_Linux.assets/p147_img1.png>){width=92%}

15. Program BOOT.bin to the flash of the development board as described in the Vitis Application Tutorial. (After programming, leave it for now and continue with the steps below.)

## 13.2 Partitioning the eMMC and Creating the Root File System {#ch13-s2}

Boot the development board in some way other than from the QSPI flash; in this experiment the board is booted with the system made in "[Chapter 11. Working with an NVMe SSD under Linux](#ch11)" of this tutorial (copy BOOT.bin, image.ub and boot.scr of the Chapter 11 project to the FAT partition of the SD card, and extract rootfs.tar.gz to the EXT partition of the SD card). Then partition the eMMC.

1.  Use the command `fdisk /dev/mmcblk0` to set up the partitions. If partitions already exist, delete them with the d command.

    []{#p148}

    ![](<RK_15EG_Linux.assets/p148_img1.jpg>){width=92%}

2.  First enter n to create a new partition for the kernel. Keep the default partition number and first sector by simply pressing Enter, and enter +1G for the last sector.

    ![](<RK_15EG_Linux.assets/p148_img2.png>){width=92%}

3.  Then enter n again to create the second partition for the file system, keeping all the default settings.

    ![](<RK_15EG_Linux.assets/p148_img3.jpg>){width=92%}

4.  []{#p149}Then enter wq to save and leave the partition settings.

5.  Use the commands below to format the first partition of the eMMC as fat32 and the second partition as ext4.

    Command:

    ```sh
    mkfs.vfat /dev/mmcblk0p1
    mkfs.ext4 /dev/mmcblk0p2
    ```

    ![](<RK_15EG_Linux.assets/p149_img1.jpg>){width=92%}

6.  If the system does not mount the partitions automatically after they have been set up, mount the two eMMC partitions manually at /media/sd-mmcblk0p1 and /media/sd-mmcblk0p2. If these two folders do not exist, create them manually.

    Command:

    ```sh
    mkdir /media/sd-mmcblk0p1
    mkdir /media/sd-mmcblk0p2
    mount /dev/mmcblk0p1 /media/sd-mmcblk0p1/
    mount /dev/mmcblk0p2 /media/sd-mmcblk0p2/
    ```

    ![](<RK_15EG_Linux.assets/p149_img2.png>){width=92%}

7.  Mount the NFS shared path of the virtual machine (the command for mounting the shared path must be adapted to your setup). Copy image.ub from the shared path to /media/sd-mmcblk0p1.

    Command:

    ```sh
    mount -t nfs -o nolock 192.168.1.50:/home/hpeng/nfs /mnt
    cp /mnt/image.ub /media/sd-mmcblk0p1/
    ```

    ![](<RK_15EG_Linux.assets/p149_img3.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p149_img4.jpg>){width=92%}

8.  Use the commands below to extract rootfs.tar.gz from the shared path to /media/sd-mmcblk0p2.

    Command:

    ```sh
    tar -zxvf /mnt/rootfs.tar.gz -C /media/sd-mmcblk0p2/
    sync
    ```

    []{#p150}

    ![](<RK_15EG_Linux.assets/p150_img1.jpg>){width=92%}

    ![](<RK_15EG_Linux.assets/p150_img2.jpg>){width=85%}

## 13.3 QSPI Flash + eMMC Boot Test {#ch13-s3}

Set the development board to boot from the QSPI flash and power it on. The PS\_UART serial port shows that the system has booted successfully.

![](<RK_15EG_Linux.assets/p150_img3.jpg>){width=92%}

[]{#p151}

# Chapter 14. iperf3 and memtester Tests {#ch14}

## 14.1 iperf3 Test {#ch14-s1}

### 14.1.1 Introduction to iperf {#ch14-s1-1}

Iperf is a network performance test tool based on TCP/IP and UDP/IP. It can measure network bandwidth and network quality, and it can also provide statistics such as network latency jitter, packet loss rate and maximum transmission unit. From this information, network administrators can understand and assess network performance problems, locate network bottlenecks and resolve network faults.

For the TCP protocol, it mainly tests network bandwidth; it supports multiple threads and multiple connections between client and server, reports the MSS/MTU size, and supports user-defined TCP window sizes through socket buffers.

For the UDP protocol, it mainly allows a UDP data stream with a specified bandwidth to be set up; it can measure network jitter and lost packets, supports multicast tests, and supports multiple threads and multiple connections between client and server.

iperf can run on any IP network, including local Ethernet, Internet access and Wi-Fi networks. In terms of operating mode, iperf runs in server mode or client mode: the server side mainly listens for incoming test requests, and the client side mainly initiates connection sessions. To use iperf, you therefore need two machines, one running in server mode and the other in client mode.

### 14.1.2 Setting Up iperf in PetaLinux {#ch14-s1-2}

1.  The PetaLinux development environment actually contains the iperf package, but there is no corresponding configuration item in the rootfs menuconfig; it is hidden by default. Before using iperf3, you need to find out where the iperf package is located. It is usually under the path /opt/pkg/petalinux/components/yocto/source/aarch64/layers/meta-openembedded/meta-oe/recipes-benchmark/iperf3/iperf3\_3.2.bb, where you can check the package and the related configuration files.

2.  Add it to menuconfig: add the following to the file project path/project-spec/meta-user/conf/user-rootfsconfig:

    ```text
    CONFIG_iperf3
    ```

    The path is shown below:

    ![](<RK_15EG_Linux.assets/p151_img1.png>){width=92%}

    The added content is shown below:

    []{#p152}

    ![](<RK_15EG_Linux.assets/p152_img1.png>){width=92%}

3.  Run the `petalinux-config -c rootfs` configuration, select `user packages --> iperf3 -->` in the configuration screen, then save and exit, as shown in the figure below:

    ![](<RK_15EG_Linux.assets/p152_img2.png>){width=92%}

4.  Then build the project and copy the generated image files to the SD card. After booting the development board, use the development board as the server and Windows as the client. The test results are shown in the figures below:

    The test command is `iperf3 -s`; this command makes the development board the server side.

    It waits for a client to connect. The serial port output is as follows:

    ![](<RK_15EG_Linux.assets/p152_img3.png>){width=83%}

    Install iperf3 under Windows or Ubuntu and configure it as the client. The command depends mainly on the installation location, and the IP address is that of the development board. The command is:

    ```text
    D:\iperf-3.1.3-win64>iperf3.exe -c 127.0.0.1
    ```

    On the author's PC the command is as follows:

    ![](<RK_15EG_Linux.assets/p152_img4.png>){width=80%}

    The connection test then runs. The test results are as follows:

    []{#p153}

    ![](<RK_15EG_Linux.assets/p153_img1.png>){width=92%}

    ![](<RK_15EG_Linux.assets/p153_img2.png>){width=92%}

    In the same way, the development board can be used as the client and the PC as the server. The test results are shown below:

    ![](<RK_15EG_Linux.assets/p153_img3.jpg>){width=92%}

[]{#p154}

## 14.2 memtester Test {#ch14-s2}

### 14.2.1 Introduction to memtester {#ch14-s2-1}

memtester is a classic and widely used memory test tool. It is simple to use, easy to port and gives reliable results, and it supports 32-bit and 64-bit Unix-like systems (Unix, Linux, Android, iOS). The main functions supported by memtester are:

1.  Catching memory errors, and bad memory bits that stay high or low for a long time

2.  Support for multiple tests: random values, XOR comparison, XOR operations, multiplication, division and subtraction

3.  The start address of the memory to test, the memory size and the number of test runs can be specified

The PS side of the development board uses four Micron DDR4 chips, part number MT40A512M16LY-062E, with a total bus width of 64 bits (16 bit × 4) and a maximum operating speed of 1200 MHz (data rate 2400 Mbps). The total DDR size is 4 GB.

### 14.2.2 Setting Up memtester in PetaLinux {#ch14-s2-2}

1.  As with iperf3, the package for memtester exists in PetaLinux but is hidden. Before using memtester, the hidden package must be enabled; it can be used after the build.

2.  Add it to menuconfig: add the following to the file project path/project-spec/meta-user/conf/user-rootfsconfig:

    ```text
    CONFIG_memtester
    ```

    The path is shown below:

    ![](<RK_15EG_Linux.assets/p154_img1.png>){width=92%}

    Add the following content:

    ![](<RK_15EG_Linux.assets/p154_img2.png>){width=92%}

3.  Run the `petalinux-config -c rootfs` configuration, select `user packages --> memtester -->` in the configuration screen, then save and exit, as shown in the figure below:

    []{#p155}

    ![](<RK_15EG_Linux.assets/p155_img1.png>){width=92%}

4.  Then build the project and copy the generated image files to the SD card. Set the development board to boot from the SD card. Run the following command in the serial terminal to view the basic memory status of the system, as shown in the figure below:

    Command:

    ```sh
    cat /proc/meminfo
    ```

    []{#p156}

    ![](<RK_15EG_Linux.assets/p156_img1.png>){width=50%}

    This shows information about the memory usage of the development board. Many items are listed. MemTotal is the total usable memory size, but it is not the actual physical memory size: it does not include the memory occupied by the Linux kernel binary code or some memory reserved by the kernel. That is why the memory size shown by MemTotal (4029596 KB) is not equal to the actual physical size (4GB = 4\*1024\*1024 = 4,194,304 KB). MemFree is the amount of free memory available to the system.

5.  When memtester is used to test the system memory, the size of the memory to test and the number of test runs must be specified. Run the following command in the serial terminal to test 100M of memory once:

    []{#p157}

    Command:

    ```sh
    memtester 100M 1
    ```

    ![](<RK_15EG_Linux.assets/p157_img1.png>){width=86%}

    In "memtester 100M 1", 100M is the size of the memory space to test; B, K and G can also be used as units. 1 means that the test is run only once. Because the memory space tested here is fairly large, the test takes quite a long time, so please be patient. The figure above shows that all test items for the 100M memory space are OK.
