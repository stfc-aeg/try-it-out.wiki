# RiscV Softcore Synthesis, Simulation and Programming
## Background
There are many RiscV softcores available, each with fairly different aims and licensing models.

Examples:
- [[#NeoRV32]]

## NeoRV32
GitHub Page: (https://github.com/stnolting/neorv32)

NeoRV32 is a great fantastically well-documented example of a modular 32-bit RiscV processor.
It is designed to be 'ready-to-go' as both a standalone MCU or as part of a larger SoC design.

Its extensive documentation includes details on core synthesis with differen optional modules, RiscV toolchain configuration, simulation, adaptation to hardware platforms, bootloading and programming.

See also this [article from Adafruit](https://blog.adafruit.com/2021/06/23/neorv32-a-customizable-risc-v-soc-riscv-fpga/).

It has also been designed to fit in a Lattice iCE40 UltraPlus 5k FPGA, for which there are many popular (and cheap) hobby-level FPGA development kits.
For example, the [Upduino V3](https://github.com/tinyvision-ai-inc/UPduino-v3.0) I will be using.

### System Diagram
![[https://raw.githubusercontent.com/stnolting/neorv32/master/docs/figures/neorv32_processor.png]]
Note the white optional modules.

### Licensing

### Setting up the RiscV Toolchain
The documentation for NeoRV32 has a section on toolchain setup [here](https://stnolting.github.io/neorv32/ug/#_toolchain_setup).
The author provides a pre-compiled version of the toolchain linked on this page, but I came across issues when trying to compile myself with these instructions:
- Refer to the [riscv instructions on toolchain setup](https://github.com/riscv/riscv-gnu-toolchain) for debugging issues
- Despite specifying `bash
--with-arch=rv32i –-with-abi=ilp32` as in the above guide, the toolchain when compiled did not include 32-bit tools
	- If you are using a linux system that you use `make linux`, not just `make`. This fixed the issue for me.
- Ensure you have permissions to build the toolchain in the directory you are targeting *before* you start the build
- `mips nios2 powerpc riscv glibc requires the A extensionmake: *** [Makefile:327: stamps/build-glibc-linux-rv32i-ilp32] Error 1`

## Simulation
Simulation: [riscv/riscv-isa-sim](https://github.com/riscv/riscv-isa-sim)

## Programming
https://inst.eecs.berkeley.edu/~cs250/fa10/handouts/tut3-riscv.pdf
### Programming in C

### Programming in Ada
See page on Ada: [[Ada!]]

It is possible to run Ada code on a RiscV core.
Adacore's own blog has a tutorial on running [Ada code on a PicoRV32](https://blog.adacore.com/ada-on-fpgas-with-picorv32) RiscV core synthesized on the inexpensive hobbyist TinyFPGA-BX platform.

PicoRV32: [cliffwolf/picorv32](https://github.com/cliffordwolf/picorv32/)