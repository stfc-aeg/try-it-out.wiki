# RiscV Softcore Synthesis, Simulation and Programming
## Background
There are many RiscV softcores available, each with fairly different aims and licensing models.

Examples:
- NeoRV32

## General Toolchain Information
The RiscV GNU toolchain is available at: (https://github.com/riscv/riscv-gnu-toolchain)

Its aim is to compile code to run on already synthesized RiscV cores.
It supports two modes:
- Generic ELF/Newlib, the default
- Linux

Using the toolchain is a two-step process of configuration (adapting the toolchain to suit the architecture of the RiscV core you are compiling for) followed by the compilation of the toolchain.
If the two do not match, the compiled binary may expect multiplication and division instructions to be handled by the processor, but if the required hardware is not present, it will not execute.

### Configuration
After cloning the repository, configuration is performed as a minimum as so:
```bash
$ ./configure --prefix=/opt/riscv
```

The prefix specifies where the toolchain will be installed to.
Since you may want to compile different toolchains for different architectures, a different prefix means they can exist on the same system.

Configuration typically peformed by configuring two things:
- System Architecture:
	```bash
	--with-arch=rv32i
	```
	- Base architecture is `rv32i` for 32-bit or `rv64i` for 64-bit
	- Additional extensions are appended. Standard extensions:
	
		| Letter | Extension                    |
		| ------ | ---------------------------- |
		| `a`    | Atomics (required for Linux) |
		| `m`    | Multiplication and Division  |
		| `f`    | Float                        |
		| `d`    | Double                       |
		| `g`    | General                             |
- System ABI (Application Binary Interface)
	```bash
	--with-abi=ilp32
	```
	
	| ABI                      | Description                                            |
	| ------------------------ | ------------------------------------------------------ |
	| `ilp32`                  | 32-bit soft-float                                      |
	| `ilp32d`                 | 32-bit hard-float                                      |
	| `ilp32f`                 | 32-bit single-precision in registers, double in memory |
	| `lp64`, `lp64d`, `lp64f` | Same as above, but 64-bit                              |

### Compilation of Toolchain
To build the generic newlib toolchain, simply run:
```bash
$ make
```

Alternatively, to build the more complex Linux toolchain:
```bash
$ make linux
```

Note that the Linux toolchain requires the `a` (atomics) extension to the architecture.

There should now be binaries in the `<prefix>/bin` folder.

### Using The Toolchain
To add the toolchain to the path, run (using the entered toolchain prefix):
```bash
$ export PATH="<prefix>/bin:$PATH"
```

TODO

## NeoRV32
GitHub Page: (https://github.com/stnolting/neorv32)

NeoRV32 is a great fantastically well-documented example of a modular 32-bit RiscV processor.
It is designed to be 'ready-to-go' as both a standalone MCU or as part of a larger SoC design.

Its extensive documentation includes details on core synthesis with differen optional modules, RiscV toolchain configuration, simulation, adaptation to hardware platforms, bootloading and programming.

See also this [article from Adafruit](https://blog.adafruit.com/2021/06/23/neorv32-a-customizable-risc-v-soc-riscv-fpga/).

It has also been designed to fit in a Lattice iCE40 UltraPlus 5k FPGA, for which there are many popular (and cheap) hobby-level FPGA development kits.
For example, the [Upduino V3](https://github.com/tinyvision-ai-inc/UPduino-v3.0) I will be using.

### System Diagram
[[https://raw.githubusercontent.com/stnolting/neorv32/master/docs/figures/neorv32_processor.png]]
Note the white optional modules.

### Licensing

### Setting up the RiscV Toolchain
The documentation for NeoRV32 has a section on toolchain setup [here](https://stnolting.github.io/neorv32/ug/#_toolchain_setup).
The author provides a pre-compiled version of the toolchain linked on this page, but I came across issues when trying to compile myself with these instructions:
- Refer to the [riscv instructions on toolchain setup](https://github.com/riscv/riscv-gnu-toolchain) for debugging issues
- Despite specifying `bash
--with-arch=rv32i –-with-abi=ilp32` as in the above guide, the toolchain when compiled did not include 32-bit tools
	- Try a clean, new prefix configuration and re-build. Make sure the options are exactly the same.
- The `make linux` command is used to build the Linux cross-compiler. Make sure you are using only `make` to build the newlib version.
- Ensure you have permissions to build the toolchain in the directory you are targeting *before* you start the build
- Requires x Extension Error:
	```
	mips nios2 powerpc riscv glibc requires the A extension
	make: *** [Makefile:327: stamps/build-glibc-linux-rv32i-ilp32] Error 1
	```
	- Errors like this indicate that an additional extension is required with the architecture, which is appended to the `--with-arch=rv32i`. See Toolchain Configuration.
	- Check you are not building the Linux toolchain if not desired, as this requires atomics (not necessarily needed for newlib)
	
The toolchain setup can be checked with `make check` in any of the examples in the neorv32 repo's `sw/example/` directory.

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