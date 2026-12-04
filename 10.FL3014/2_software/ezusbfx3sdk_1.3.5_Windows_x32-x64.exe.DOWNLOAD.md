# ezusbfx3sdk_1.3.5_Windows_x32-x64.exe - DOWNLOAD note

What: Cypress (now Infineon) EZ-USB FX3 SDK 1.3.5 installer for Windows (x32-x64).
It installs the FX3 firmware toolchain (Eclipse-based EZ USB Suite with ARM GCC), the FX3 firmware
libraries and examples, the GPIF II Designer, the USB drivers and the Cypress USB Suite host tools
(Control Center, Streamer).

- File (removed): 2_software/ezusbfx3sdk_1.3.5_Windows_x32-x64.exe
- Size: 412370768 bytes
- sha256: 9d50744df9705a9cc7fd160a234a22f811c3bd192cfb842648352c092f876927
- md5: a29c2c8d8e4351c91893560a8e7b1331

## Why it is needed
Prebuilt vendor installer, no source in this section. It is needed to build the FX3 firmware
(`gpif_ii_design/slfifosync`, see the `REGENERATE.md` next to it in 2_software/ZYNQ7020.zip,
ZYNQ7100.zip and ZYNQMP_15EG.zip) and to open the GPIF II designs (.cyfx). Its USB Control Center is
used to load the `slfifosync.img` firmware into the FX3.

## Why it was removed (2026-12-04)
- It is obtainable from the vendor (Infineon), the same file byte for byte (see verification below).
- At 393 MiB it is far above the GitHub limit of 100 MB per file.
- It is proprietary Infineon software distributed under the vendor's license; it is not ours to redistribute.

The unfiltered (PROCESSED) edition of this localization keeps the file (same path).

## Earlier duplicates (DEDUPE)
The same installer was also inside the three project archives. Those copies were removed in
REFINED (2026-12-03) and replaced by a `.DEDUPE.md` note, which now points to this note:
- 2_software/ZYNQ7020.zip!ZYNQ7020/software/ezusbfx3sdk_1.3.5_Windows_x32-x64.exe.DEDUPE.md
- 2_software/ZYNQ7100.zip!ZYNQ7100/software/ezusbfx3sdk_1.3.5_Windows_x32-x64.exe.DEDUPE.md
- 2_software/ZYNQMP_15EG.zip!ZYNQMP_15EG/software/ezusbfx3sdk_1.3.5_Windows_x32-x64.exe.DEDUPE.md

## Where to download
- Download page (Infineon Developer Center): https://softwaretools.infineon.com/tools/com.ifx.tb.tool.ezusbfx3sdk
  Under "Available versions": 1.3.5, released Oct 30, 2023, "Windows (x32-x64)" exe, 393 MB.
- Direct artifact URL (opens the myInfineon login first):
  https://softwaretools-hosting.infineon.com/packages/com.ifx.tb.tool.ezusbfx3sdk/versions/1.3.5/artifacts/ezusbfx3sdk_1.3.5_Windows_x32-x64.exe/download
- The download requires a free myInfineon account: without a session the artifact URL redirects to the
  "myInfineon Login" page (login or registration; sign-in with Google or LinkedIn is offered).
  The page itself and the version list can be viewed without login.
- Infineon SDK page (links to the download page above):
  https://www.infineon.com/design-resources/development-tools/sdk/usb-controllers-sdk/ez-usb-fx3-software-development-kit
- Original Cypress link (3_reference/Cypress Official FX3 Materials/Cypress Website Materials Link.txt):
  https://www.cypress.com/documentation/software-and-drivers/ez-usb-fx3-software-development-kit
  (redirects to the Infineon SDK page).
- Public tools archive: https://www.infineon.com/design-resources/development-tools/tools-archive/usb-ez-usb-fx3-archive
  offers only older SDK releases (cy_fx3_sdk v1.0.0, v1.1.0, v1.1.1, v1.2.2 as zip); 1.3.x is not there.

Status: VERIFIED 2026-12-04 - the installer was downloaded from the artifact URL above (with a
myInfineon login) on 2026-12-04; its size (412370768 bytes) and sha256 were compared with the removed
copy and are identical.

Not checked: md5 of the downloaded file (sha256 and size were compared); the installer was not run;
other platforms (macOS, Linux packages) and the 1.3.4 release listed on the same page were not downloaded.
