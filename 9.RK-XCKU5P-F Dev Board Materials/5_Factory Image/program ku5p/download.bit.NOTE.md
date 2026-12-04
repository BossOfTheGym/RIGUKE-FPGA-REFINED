# download.bit - factory image bitstream (kept)

- What: Vivado bitstream of the RK-XCKU5P-F factory image (project `image_ku5p`, top `design_1_wrapper`, part xcku5p-ffvb676-2-i).
- Size: 11224657 bytes. sha256: 9298ee62e07edbfefe7f2babf6105148b000170c173b8d5528be5875574346ff (md5 87563ce91646467f8e063f21866ee6e3, crc32 30a35d81).
- Purpose: flash the factory image to the on-board QSPI flash without building anything: run `program_qspi.bat` in this folder
  (calls `C:\Xilinx\Vitis\2023.1\bin\program_flash -f download.bit -offset 0 -flash_type mx25u51245g-spi-x1_x2_x4`; needs Vitis/Vivado Lab 2023.1 `program_flash` and a JTAG cable).
- Why kept: rule R14 (exception to R13, which removes compiled outputs built from included projects).
- Identity: byte-identical to `image_ku5p.zip!image_ku5p/image_ku5p.runs/impl_1/design_1_wrapper.bit` (crc32 30a35d81, 11224657 B, checked 2026-11-24); that copy was removed from the REFINED `image_ku5p.zip` (see its `image_ku5p/REGENERATE.md`).
- Contents: includes the MicroBlaze application `image_ku5p.elf` in BRAM - inferred from the shipped impl_1 run log ("Successfully populated the BRAM INIT strings from ... image_ku5p.elf") of the run whose output is byte-identical to this file; the bitstream itself was not decoded.
- Regenerate: open `image_ku5p.xpr` from `../image_ku5p.zip` in Vivado 2023.1 (IP repository: extracted `../IP Used by the Image/03_ip.zip`); build `image_ku5p.elf` in Vitis 2023.1 first (export hardware, build platform + application), then run synthesis, implementation, write_bitstream -> `image_ku5p.runs/impl_1/design_1_wrapper.bit`. Exact steps: `image_ku5p/REGENERATE.md` inside `../image_ku5p.zip`.
  Status: APPROXIMATE (rebuild not executed; a rebuild is not expected to be byte-identical).
