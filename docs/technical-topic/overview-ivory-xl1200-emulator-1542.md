---
id: 1542
url: https://unya.github.io/xl1200-emu/
title: Overview — Ivory XL1200 Emulator
domain: unya.github.io
source_date: '2026-11-30'
tags:
- emulator
- lisp
- c
- compilers
summary: This page presents an open-source emulator for the Symbolics XL1200 Lisp
  Machine, written in C11, that emulates the 40-bit tagged Ivory Rev 4A processor
  and boots unmodified Genera 8.3 firmware and software. It includes its own open-source
  Boot PROM, so users can run it without original Symbolics binaries, though physical
  Boot PROM dumps are also supported. Key highlights include a fast strict-W^X x86-64
  JIT reaching roughly 113–122 MIPS, FrameThrower graphics and paravirtualization
  features, cross-platform builds for Linux, Windows, and macOS, and extensive documentation.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# Overview — Ivory XL1200 Emulator

XL1200 Hardware Emulator
C11 · Ivory Rev 4A · Merlin-II (XL1200) board

Symbolics XL1200 Lisp Machine Emulator
======================================

A register-level emulator for the Symbolics XL1200 workstation and its
40-bit tagged Ivory Rev 4A VLSI processor, written in C11. It boots unmodified
Symbolics firmware and Genera 8.3 using either the included open-source
Boot PROM (`prom/`) or optional physical Boot PROM dumps
(`115988` + `115989` or combined `rom.dump`).

IMPORTANT

**No Symbolics Binaries Distributed** — This project ships emulator code,
an open-source Boot PROM (`prom/`), and documentation only.
Original Boot PROM dumps are **not** required: build the included Boot PROM
(`make -C prom`) to boot directly from a user-supplied Genera 8.3 distribution
CD-ROM (not OpenGenera) or FEPFS disk image. Physical `115988` + `115989`
dumps remain supported if you prefer to run the stock Symbolics Device PROM.

[News (8)](#news)
[Quickstart & Build](#quickstart)[Read Documentation (61 pages)](./docs/)[Chip Datasheets (20 PDFs)](./docs/datasheets/)[Project History](./docs/history/)[Engineering Roadmap](./docs/roadmap/)[Source Repository (GitHub)](https://github.com/unya/xl1200-emu)

![Symbolics Genera 8.3 Lisp Listener running in ivory-xl1200](./assets/screenshots/genera-desktop.png)

Unmodified Genera 8.3 running on emulated XL1200 Merlin-II hardware (1084×840 trimmed console + passive LED bezel).

**Ivory Rev 4A emulated**Including floating point accelerator

**W^X x86-64 JIT (~113–122 MIPS)**Default on x86-64-v3+: basic-block JIT, AVX2 decode, pure-GPR ASM & C11

**Hot-Reload & 23 Suites**Stateless ABI v6 core (0 .data/.bss) + FrameThrower LLE + 4-pair lockstep

**Linux, Windows & macOS**SDL3 GUI + self-contained bundles (Linux, Windows, macOS arm64/x86\_64)

News
[All 8 entries →](./news/)

* 2026-12-15
  [Releases v0.12.1 & v0.12.2: FrameThrower CCU Boot, Live Hot-Reload & LLE Cursor-Trail Fixes](./news/2026-12-15-release-v0-12-1-framethrower-ccu-and-reload-fixes/)

  v0.12.1 fixes FrameThrower Mode-0 DP aperture decode for Genera 8.1.1 CCU boots and multi-card VME/JIT live hot-reload; v0.12.2 fixes a 1-pixel horizontal blue cursor trail in FrameThrower LLE caused by EXT1 Sync ISR local writes clobbering the RAS-WR FILL-MASK latch, and documents S-Geometry/S-Graphics dual-head requirements.
* 2026-12-13
  [Release v0.12: FrameThrower Microcode & FPU JIT — Faster Than Real 12 MHz Silicon](./news/2026-12-13-framethrower-lle-asq-tms34082-fpu/)

  Version 0.12 accelerates Symbolics FrameThrower low-level microcode and Texas Instruments TMS34082 FPU execution past real 12 MHz 4-board hardware using native planar VRAM, AVX2 drawing-processor kernels, opportunistic 4-board lockstep, and strict-W^X x86-64 JIT compilers with runtime-gated AVX-512VL.
* 2026-12-09
  [Release v0.10: Strict-W^X x86-64 JIT (6x Speedup), AVX-512 Retirement & Chaosnet Protocol Reference](./news/2026-12-09-x86-64-jit-and-cpu-acceleration/)

  Tagged version 0.10 (0.10.0): completed a multi-stage Genera 8.3 CPU optimization campaign taking real full-system workloads from 19.8–21.25 MIPS to ~113–122 MIPS (up to 6x faster) on Zen 4 — Waves 1–3 core/ASM/peripheral unblocks and x86-64-v3 AVX2 decode, Option A split I/D map cache and non-syncing VME VRAM, Option B 13 decode-time superinstructions, Option C strict-W^X basic-block x86-64 JIT with Wave 2 128 MiB 2 MiB THP slabs, jit\_l0[2048], and selective oldspace invalidation, plus empirical retirement of the AVX-512 CPU tier and cross-TU PHT SIMD probes — alongside the complete Genera 8.3 Chaosnet wire protocol and site bootstrap reference.
* 2026-12-07
  [Release v0.9 Updates: Diagnostic PROM & Differential Lockstep, macOS CI, Multi-Platform Release Bundles & FrameThrower/ISA Fixes](./news/2026-12-07-v0-9-diff-prom-macos-release-ci/)

  Updated v0.9 release build: added a clean-room Ivory Rev 4/4A Diagnostic PROM (prom/diag/) and parallel C-vs-ASM differential lockstep harness with COW-rewind bisection (test\_diff\_lockstep, 22/22 unit suites), automated GitHub Actions macOS CI (Apple Silicon arm64 + Intel x86\_64) and tag-triggered multi-platform Release CI producing self-contained unpack-and-run bundles (Linux .tar.gz/.run, Windows .zip, macOS arm64/x86\_64 .tar.gz), fixed FrameThrower HLE BITBLT/DRAW-TRIANGLE/DRAW-CIRCLE against Photon ASQ microcode with a live color-demo test harness, and fixed Ivory ENTRY apply-list pulls across DTP\_ELEMENT\_FORWARD cons cells.
* 2026-12-06
  [Release v0.9: Symbolics FrameThrower, Full Genera PV (IVPV + IVFB), 1.2G Layered-Products Builder & 56-Bit ASQ Disassembler](./news/2026-12-06-v0-9-framethrower-genera-pv-layered-installer-asq-disasm/)

  Tagged version 0.9 (0.9.0): completed Genera paravirtualization (IVPV Waves 2–3 uncaptured multi-head mouse, bidirectional VMA-page RPC + external sidecar proxy, path-jailed HOST: DMA filesystem, clipboard/time, and decoupled multi-head IVFB linear color), shipped Symbolics FrameThrower Milestones 4a–4c with configurable 4-board (32 MiB) / 1-board (8 MiB) auto-selection and --color-primary CCU console boot fixes, added a 1.2G complete patched + all-layered-products Genera 8.3 image builder (34 systems verified), confirmed Photon PCBA 170857 Weitek XL-8136/XL-8137 silicon with 3 archived datasheets, and added a 100%-coverage 56-bit FrameThrower ASQ microcode disassembler (ivasm disasm-asq).

[Browse all 8 news entries →](./news/)

Quickstart & Easy Build
Nix Flake · Linux x86\_64 · Windows x86\_64

### 1. Build Everything or Preview the Site (`Makefile`)

```
# Show all top-level targets & variables (auto-enters nix develop when outside a shell):
make

# Build local emulator, open-source Boot PROM, and static site:
make all                 # or individually: make emu / make prom / make site

# Run unit tests (C11 emulator, ivasm SBCL suite, human-prose lint):
make test

# Start live-reloading Hugo dev server at http://127.0.0.1:1313/:
make site-serve          # aliases: make serve, make dev (HUGO_PORT=8080 optional)

# Cross-platform & release bundles (Linux, Windows .zip, self-contained .run):
make windows             # MinGW-w64 Windows x86_64 + .zip
make linux-bundle        # self-contained Linux .tar.gz + .run (zero FUSE)
make dist-all            # build all distribution artifacts + Boot PROM
```

### 2. Boot with Included PROM (or Optional Original ROMs)

```
# Launch GUI (starts powered off; select prom/build/custom-rom.dump in Machine Setup):
./emu/build/ivory-xl1200 --config emu/xl1200.scm.example

# Boot directly from a Genera 8.3 CD-ROM or FEPFS disk (press any key in 3s for SCSI menu):
./emu/build/ivory-xl1200 --rom prom/build/custom-rom.dump \
  --disk-overlay disks/genera83.raw --cdrom genera-8-3.iso --autostart

# Boot with FrameThrower color console as primary head + IVPV paravirtualization:
./emu/build/ivory-xl1200 --rom prom/build/custom-rom.dump --disk-overlay disks/genera83.raw \
  --color framethrower --color-primary --vme-ivpv --pv-host-dir ./host-share --autostart

# Optional — boot original Symbolics Boot PROM dumps if you have them:
./emu/build/ivory-xl1200 --rom 115988-e.bin --rom-hi 115989-e.bin --autostart
./emu/build/ivory-xl1200 --rom rom.dump --autostart
```

Without Nix, install a C11 compiler, GNU `make`, `pkg-config`, `SDL3`, `libslirp`, and `glib-2.0`, plus `sbcl`/`ecl`/`clisp` for `prom/` and `hugo` for `site/` — then run the same top-level `make` targets directly (`USE_NIX=0`).

### Emulated Hardware & Workbench

* **CPU & Execution Tiers**: Strict-W^X basic-block x86-64 JIT (`IVORY_ACCEL=jit`, default on x86-64-v3+, `128 MiB` 2 MiB-aligned THP hugepage slabs, `jit_l0[2048]`, selective `0016`/`0017` oldspace invalidation), AVX2 page decode (`cpu_v3_avx2.c`), 2,048-page `IvoryDcache` with 13 decode-time superinstructions, split I/D map cache, pure-GPR x86-64-v3 ASM (`cpu_zen4_loop.S`), and portable C11 direct-threaded fallback (Zen 4 AVX-512 & cross-TU PHT SIMD probes retired after empirical profiling in favor of x86-64-v3 + inlined scalar PHT). Verified across `23` unit test suites and `4`-pair parallel lockstep (`test_diff_lockstep`) with COW-rewind bisection.
* **Motherboard & I/O**: Merlin-II C-Bus/B-Bus, sparse expansion RAM up to 776 MW, Cypress VIC068 VMEbus bridge, 82C54 PIT timers, Mostek MK48T02 2 KiB NVRAM/TOD clock, WD33C93A SCSI-2 (1,280-byte disks, ISO-9660 & `.CUE`/`.BIN` CD-ROM, SIMH `.tap` tape, sparse `.ovl` overlays), Intel 82586 Ethernet (`libslirp` NAT and Linux TAP/L2 bridge verified with IPv4/TCP, Chaosnet `0x0804`, and DECnet Phase IV `0x6003`, documented in [Chaosnet protocols & site bootstrap](./docs/chaosnet-protocols-and-site-bootstrap/)), Signetics SCN68562 DUSCC dual serial + Intel 8237A DMAC, and 1152×880 monochrome console + authentic XL1200 console beeper.
* **VME Color & Paravirtualization**: **Univision UDC-3400** (3× Bt458 RAMDACs + Intel 82786 GP/DP), **Symbolics FrameThrower** (Photon Rev 2 512 MiB segments, configurable 4-board 32 MiB secondary / 1-board 8 MiB `--color-primary` CCU via `--framethrower-boards`, BIT 1/8/16/32bpp scanout, default 41-opcode `*MAIN-QUEUE*` HLE on stock microcode with automatic switchover to accelerated **56-bit ASQ LLE** + opt-in **TI `TMS34082` FPU** via `--framethrower-mode auto|hle|lle`, `--framethrower-fpu`, `--framethrower-strict` — running faster than real 12 MHz 4-board silicon via native planar AVX2 DP, opportunistic 4-board lockstep, and strict-W^X x86-64 ASQ & FPU JITs with runtime inline `AVX-512VL`, plus `VFT0` v3 + `IvoryCheckpoint` COW rewind), and **`IVPV` + `IVFB`** paravirtualization (idle yield, uncaptured multi-head mouse + IRQ4, bidirectional VMA-page RPC + `--pv-rpc-socket` sidecar proxy, path-jailed `HOST:` DMA filesystem, clipboard/time, and 1–4 head linear color) paired with `lisp/xl1200-emu/`.
* **Workbench UI**: 28 px top menu bar, embedded 15 px / 18 px antialiased Inter font, 6 floating windows (`Machine Setup`, `Disk & Image Tools`, `Network & Serial`, `Debug & Snapshots`, `Video Recording`, `s7 Lisp REPL`), multi-head SDL3 & `--color-primary` CCU support, single-button `Bug Dump` (`.zip` diagnostic bundle incl. `color-screen.ppm`), and 9 switchable host keyboard maps.
* **Scripting, Auto-Install & Tooling**: Embedded `s7` Scheme `(define-machine ...)` profiles, cooperative `call/cc` automation, 1.2G complete patched + all-layered-products Genera 8.3 image builder (`scripts/build-complete-genera-image.sh`), COW checkpoints, sparse `.snap` v2 saves, live `AF_UNIX` / Win32 Named Pipe / TCP control, and `tools/ivasm/` (Ivory assembler/disassembler + 56-bit FrameThrower Weitek `XL-8136`/`XL-8137` ASQ disassembler `disasm-asq` + TI `TMS34082` FPU disassembler).

Screenshots
Click any image to inspect full resolution

![SDL3 and microui Machine Setup workbench (Disks and SCSI tab)](./assets/screenshots/workbench-setup.png)

**Machine Setup (Disks & SCSI)** — Configuration GUI for easy setup

![Video Recording floating workbench window for YUV4MPEG2 capture](./assets/screenshots/workbench-video-rec.png)

**Video Recording** — Configurable FPS, capture geometry, and live Stop REC indicator.

![XL1200 FEP 3.30 boot banner and FEP prompt](./assets/screenshots/fep-prompt.png)

**FEP 3.30 Cold Boot** — Authentic IFEP prom (v330) executing from physical Boot PROM dumps.

![Zmacs text editor running under Genera 8.3](./assets/screenshots/genera-zmacs.png)

**Genera 8.3 Zmacs** — Interactive Lisp editor running natively on the C11 core.

![Symbolics Document Examiner running under Genera 8.3](./assets/screenshots/genera-doc-examiner.png)

**Document Examiner** — Symbolics online documentation browser via CD-ROM / LMFS.

![Genera 8.3 Peek process monitor](./assets/screenshots/genera-peek.png)

**Genera Peek** — Live process table and scheduler running on emulated PIT timers.

Documentation Directory
[Browse all 61 pages →](./docs/)

### Start Here

* [Project History](./docs/history/)
* [Engineering Roadmap](./docs/roadmap/)
* [Symbolics Ivory / XL1200 Architecture & Developer Master Guide](./docs/developer_guide/)
* [Troubleshooting & Live Debug Guide](./docs/troubleshooting/)
* [Symbolics XL1200 (Genera 8.3) Keyboard & Mouse Reference](./docs/keyboard_reference/)
* [Fresh Installation of Symbolics Genera 8.3 from CD-ROM (ivory-xl1200)](./docs/genera-8.3-cdrom-install/)
* [XL1200 Boot PROM (prom/) & Custom IFEP Overlays](./docs/custom-boot-prom/)
* [Ivory Assembler & Disassembler (tools/ivasm/)](./docs/ivory-assembler/)
* [Symbolics XL1200 / Ivory Architecture & Documentation Index](./docs/architecture/)

### C11 Emulator

* [Symbolics XL1200 Emulator (emu/)](./docs/emulator/readme/)
* [Emulator Core Architecture, Hot-Reload ABI & Multi-Tier Acceleration](./docs/emulator/core-and-acceleration/)
* [Host Runtime, GUI Workbench, s7 Scripting, Live Debug IPC & Snapshots](./docs/emulator/gui-scripting-and-debug/)
* [C11 Emulator Peripherals & Host Backends](./docs/emulator/peripherals-and-backends/)

### Hardware Reference

* [Symbolics Ivory & Merlin-II Hardware Reference Manual (XL1200 & UX1200S)](./docs/hardware-reference/readme/)
* [Volume 1: Ivory Processor Data Types, Storage Formats & Architectural Registers](./docs/hardware-reference/01-cpu-data-types-and-registers/)
* [Volume 2: Ivory Instruction Set Architecture & Execution Semantics](./docs/hardware-reference/02-isa-and-execution-semantics/)
* [Volume 3: Virtual Memory, Paging, Merlin-II Physical Map & Garbage Collection](./docs/hardware-reference/03-virtual-memory-paging-and-gc/)
* [Volume 4 — Merlin-II Motherboard Core, Timers, Interrupts & VMEbus Architecture](./docs/hardware-reference/04-merlin-ii-core-and-vmebus/)
* [Volume 5 — Symbolics XL1200 / XL1201 Workstation Peripherals & Native I/O](./docs/hardware-reference/05-xl1200-workstation-peripherals/)
* [Volume 6: Symbolics UX1200S Embedded Architecture & SunOS Life-Support Protocol](./docs/hardware-reference/06-ux1200s-embedded-life-support/)
* [Volume 7 — VMEbus Color Graphics: Univision UDC-3400 & Symbolics FrameThrower (Photon + AVP)](./docs/hardware-reference/07-vme-color-graphics/)
* [Component Datasheets Archive (20 PDFs)](./docs/datasheets/)

### Plans & Roadmap Specs

* [CPU Acceleration Plan (x86-64-v3, W^X JIT & Universal 64-Bit)](./docs/cpu-acceleration-plan/) DONE
* [Portable Host I/O, MinGW-w64 & Wine CI, s7 Scripting & microui Workbench Plan](./docs/gui-scripting-windows-plan/) DONE
* [Symbolic Ivory Disassembler, Live Debugger & Profiler Plan](./docs/debugger-profiler-plan/) DONE
* [Multi-Architecture Common Lisp Assembler & Disassembler Plan (tools/ivasm/)](./docs/assembler-disassembler-plan/) DONE
* [XL1200 SCSI/CD-ROM Boot PROM & IFEP Overlay Plan (prom/)](./docs/custom-boot-prom-plan/) DONE
* [Memory Expansion Plan: Sparse RAM Backing & Merlin-II Expansion Memory Boards (> 8 MW via Boards #0–#2)](./docs/memory-expansion-plan/) DONE
* [Merlin-II VMEbus & VIC068 Bridge Plan (vme\_bus.c)](./docs/vme-bus-plan/) DONE
* [XL1200 Console Audio & Beeper Implementation Plan (sdl\_audio.c)](./docs/audio-plan/) DONE
* [XL1200 VME Paravirtual Board (IVPV) & Genera 8.3 Integration Plan](./docs/genera-pv/) DONE
* [Color Graphics Implementation Plan: VMEbus, Univision UDC-3400 & Symbolics FrameThrower](./docs/color-graphics-plan/) DONE
* [Genera 8.3 Unattended Auto-Installer & Complete Layered Products Guide](./docs/genera-autoinstall-plan/) DONE
* [Networking Plan: Chaosnet Bridge (cbridge), libslirp Mux, Real Interface Tapping (TAP / PCAP / veth) & Windows L2](./docs/networking-chaosnet-plan/) PARTIAL
* [Broader CPU/OS Portability, Acceleration Tiers & Release CI Plan](./docs/platforms-and-ci-plan/) PARTIAL
* [Multithreaded Peripherals & Asynchronous Host I/O Plan (Optional / Hypothetical)](./docs/multithreaded-io-plan/) TODO
