# sdrsharp-plutosdr-0.5.4 - third-party plugin (kept unchanged)

## Download
**Release page: https://github.com/Manawyrm/sdrsharp-plutosdr/releases/tag/v0.5.4** (opened 2026-12-19)

## What it is
The PlutoSDR front-end plugin for the SDR# (SDRSharp) receiver software, by Tobias Maedel
("Manawyrm"). It lets SDR# receive through an ADALM-PLUTO or another AD9361-based device reached
over libiio (default URI ip:192.168.2.1), which is why it is included as a reference for the
AD9361 FMC card. The plugin shows "Version 0.5.4"; its assembly/file version is 1.0.1.0
("PlutoSDR Plugin for SDR#", Copyright Tobias Maedel 2017-2019).

## Files (all third-party binaries, kept byte-identical)
| File | What it is | Version (read from the file) |
|---|---|---|
| SDRSharp.PlutoSDR.dll | the SDR# plugin (.NET) | 1.0.1.0; UI "Version 0.5.4" |
| libiio.dll | Analog Devices libiio (IIO device access) | product version 0.14-gfa82974 |
| libiio-sharp.dll | .NET binding for libiio | 0.17.0.0 |
| libad9361.dll | Analog Devices libad9361-iio (AD9361 helper library) | no version resource |
| libusb-1.0.dll | libusb (USB access) | 1.0.21.11156 |
| libserialport-0.dll | sigrok libserialport | no version resource |
| libxml2.dll | libxml2 (XML parser) | no version resource |
| msvcr120.dll | Microsoft Visual C++ 2013 C runtime | 12.00.21005.1 |
| README-FrontEnds.xml.txt | installation hint (English) | - |

README-FrontEnds.xml.txt says: add
`<add key="PlutoSDR" value="SDRSharp.PlutoSDR.PlutoSDRIO,SDRSharp.PlutoSDR" />` to the
frontendPlugins section of SDR#'s FrontEnds.xml (not Plugins.xml). The neighbouring
sdrsharp-x86-noskin folder already contains this line and identical copies of all nine files.

## Why it is kept unchanged
Third-party compiled programs and libraries; no Chinese text. Kept byte-identical to the original
(Chinese) distribution.

## Upstream
VERIFIED: https://github.com/Manawyrm/sdrsharp-plutosdr/releases/tag/v0.5.4
("Release Version 0.5.4", 2019-02-05). The release asset sdrsharp-plutosdr-0.5.4.zip was
downloaded on 2026-12-11 and its 9 files are byte-identical (SHA-1) to the 9 files in this folder.
