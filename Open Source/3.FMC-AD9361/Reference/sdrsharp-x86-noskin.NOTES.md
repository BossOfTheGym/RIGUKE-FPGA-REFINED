# sdrsharp-x86-noskin - third-party program (kept unchanged)

## Download
**Official site: https://airspy.com/download/** (opened 2026-12-19). It offers only current SDR# builds.
Build 1.0.0.1716 from this folder was not found there. Whether a current build works with the PlutoSDR plugin was not checked.

## What it is
SDR# (SDRSharp), the Windows software-defined-radio receiver from Airspy (author Youssef Touil),
32-bit (x86) "noskin" build. Version read from SDRSharp.exe: file/product version **1.0.0.1716**
(product name "SDR#", "Copyright (c) Youssef TOUIL 2012"). It is included as a reference for
receiving with the AD9361 FMC card: the folder also contains the PlutoSDR front-end plugin
(SDRSharp.PlutoSDR.dll with libiio/libad9361, see sdrsharp-plutosdr-0.5.4.NOTES.md), and
FrontEnds.xml already registers it (`<add key="PlutoSDR" value="SDRSharp.PlutoSDR.PlutoSDRIO,SDRSharp.PlutoSDR" />`).

## Contents
58 files: SDRSharp.exe with its configuration (SDRSharp.exe.Config, FrontEnds.xml, Plugins.xml,
BandPlan.xml) and plugin DLLs (SDRSharp.*.dll: RTL-SDR, RTL-TCP, HackRF, FUNcube, SDR-IQ, SDR-IP,
SoftRock, Afedri, PlutoSDR, noise blanker, DNR, zoom FFT, ...); hardware libraries (airspy.dll,
airspyhf.dll, hackrf.dll, libusb-1.0.dll, libiio.dll, libad9361.dll, sdriq.dll, SRDLL.dll, ...);
companion tools (ADSBSpy.exe, AirspyCalibrate.exe, AstroSpy.exe, SpectrumSpy.exe, spyserver.exe,
spyserver_ping.exe, httpget.exe, unzip.exe, install-rtlsdr.bat); runtimes (msvcr100.dll,
msvcr120.dll, pthreadVCE2.dll, PortAudio.dll); LICENSE.txt ("SDRSHARP REFERENCE LICENSE").

The vendor share also had sdrsharp-x86-noskin.zip with the same 58 files. It was omitted, see
sdrsharp-x86-noskin.zip.DEDUPE.md.

The terms of use are in LICENSE.txt in the folder.

## Why it is kept unchanged
Third-party compiled programs, libraries and their configuration files; English user interface,
no Chinese text. Kept byte-identical to the original (Chinese) distribution.
