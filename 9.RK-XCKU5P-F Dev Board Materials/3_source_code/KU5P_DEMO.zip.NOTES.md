# KU5P_DEMO.zip (REFINED copy) - notes

## Lossy source characters (ruling R-D)

The vendor lost characters in some Chinese comments when the files were saved. In each case the last Chinese
character of the comment was replaced by a broken byte sequence: the Unicode replacement character U+FFFD
(or a truncated part of it) followed by one or more ASCII '?'. The sections below list each case, what the
source has, and how the translated comment handles it.

### 1. aq_axi_master.v (AXI master, DDR read/write)

- Zip: `3_source_code/KU5P_DEMO.zip` (PROCESSED and REFINED)
- Member: `06_DDR_AXI/Source/02_ddr/aq_axi_master.v`, port list, lines 72, 73, 74, 80, 82
- Source text: in each of these comments the last character was lost and saved as U+FFFD followed by an ASCII '?'.
  - L72 `WR_START`: "xie kai(shi)" -> "Write start"
  - L73 `WR_ADRS`: "xie di(zhi)" -> "Write address"
  - L74 `WR_LEN`: "xie shu ju chang(du)" -> "Write data length"
  - L80 `WR_DONE`: "xie wan(cheng)" -> "Write done"
  - L82 `RD_START`: "du kai(shi)" -> "Read start"
- Basis: each restored word is the only common completion of the 2-character term (kai shi = start, di zhi =
  address, chang du = length, wan cheng = done). Each one matches the port name and the code:
  - `WR_START` (input) starts the write FSM from `S_WR_IDLE`.
  - `WR_ADRS` (input) is latched into `reg_wr_adrs`, which drives `M_AXI_AWADDR`.
  - `WR_LEN` (input) is latched into `reg_wr_len`, the burst length counter.
  - `WR_DONE` (output) is `wr_state == S_WR_DONE`.
  - `RD_START` (input) starts the read FSM from `S_RD_IDLE`.
  The restoration is reliable. The translated comments are unchanged and no placeholder is used.

### 2. pice_top.v (PCIe XDMA top level), 2 copies

- Zip: `3_source_code/KU5P_DEMO.zip` (PROCESSED and REFINED)
- Members: `10_PCIE_XDMA/Source/00_Top/pice_top.v` and `11_PCIE_XDMA_rw_memory/Source/00_Top/pice_top.v`
  (byte-identical), line 7 (`Function:` header line)
- Source text: `V1.0:PCIE TOP ceng qu` followed by the bytes EF BF 3F 3F. This is a truncated U+FFFD plus two
  ASCII '?', and it makes the file invalid UTF-8 at that point. "ceng qu(dong)" = "layer driver".
- Basis: "qu dong" (driver) is the only common completion of "qu" in this context. Read together, "TOP ceng qu dong"
  means "top-layer driver", i.e. the top-level module. The file is the top-level module `pcie_top`, which instantiates
  `design_1_wrapper` (block design with PCIe and DDR4 ports) and adds user interrupt logic. The restoration is reliable.
- Translated text: `V1.0:PCIE TOP layer driver`. It is unchanged and no placeholder is used.

## Build and program files removed in REFINED

Build outputs, session logs and IDE caches were removed from this REFINED copy: see the `REGENERATE.md` of each project folder inside the zip. The compiled vendor programs were removed too (user ruling R-C, 2026-12-03): see the `*.REMOVED.md` notes in `10_PCIE_XDMA/Windows_APP/PCIE_Speed/` and `11_PCIE_XDMA_rw_memory/Windows_APP/` inside the zip. The PROCESSED copy keeps all of them unchanged.
