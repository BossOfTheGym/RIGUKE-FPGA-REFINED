# fmcadda_9643_9122_sinewave_demo_for_zu19eg_fmc2.zip - localization notes

Vivado 2023.1 project `fmcadda_9643_9122_demo`: sine-wave demo for the FL4322 FMC ADC/DAC card
(AD9643 ADC, AD9122 DAC, AD9516 clock generator) on a ZU19EG board, FMC2 connector.

## What was changed

Only the comments of these 5 Verilog sources were translated from Chinese to English
(folder `fmcadda_9643_9122_sinewave_demo_for_zu19eg/fmcadda_9643_9122_demo.srcs/sources_1/new/`):

| File | Translated comment lines |
|---|---|
| ad9122_spi_wr_config.v | 1 |
| ad9516_spi_wr_config.v | 4 |
| ad9643_spi_wr_config.v | 4 |
| spi_wr_rd_single.v | 3 |
| top.v | 36 |

- The files were converted from GBK to UTF-8 (no BOM). Code, line count and line endings are unchanged;
  only comment text differs.
- Two translated comments carry an inline "(sic: ...)" note where the code contradicts the original comment:
  `ad9643_spi_wr_config.v` (the comment names the AD9434, but the module configures the AD9643) and
  `top.v` (the comment says the upper bits are padded with 0, but the code feeds `{w_dds_data, w_dds_data}`).
- The original (Chinese) sources are in the original (Chinese) distribution.

## What was removed

Files that Vivado generates again were removed from this archive. The bitstream, the sources, the IP configurations
and the ILA captures were kept. See `REGENERATE.md` inside the archive. All kept files except the five sources above
are byte-identical to the original archive.
